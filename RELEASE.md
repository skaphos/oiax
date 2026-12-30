# Release process

Releases are automated; humans review and merge, automation versions,
tags, and publishes.

## How a release happens

1. **Release PR** (`.github/workflows/release-please.yml`): every push
   to `main` runs [release-please](https://github.com/googleapis/release-please)
   (`googleapis/release-please-action` v5.0.0, SHA-pinned in the workflow
   and configured by `release-please-config.json`), which maintains a
   release pull request that aggregates conventional commits into
   `CHANGELOG.md` and bumps `.release-please-manifest.json`.
   GitHub-release creation is
   skipped (`skip-github-release: true`) — GoReleaser owns that step.
2. **Immutable tag**: after the release PR merges, the same workflow
   pushes the corresponding full `vMAJOR.MINOR.PATCH` annotated tag (as
   `skaphos-release-bot[bot]`) and reconciles the
   `autorelease: pending`/`autorelease: tagged` labels.
3. **Publish** (`.github/workflows/release.yml`): the tag triggers
   GoReleaser, which builds the platform binaries (`.goreleaser.yaml`;
   version metadata injected into `internal/version` via ldflags),
   generates `checksums.txt`, and creates the GitHub release. The
   release body is the tag's own section extracted from `CHANGELOG.md`
   (passed to GoReleaser via `--release-notes`), so everything
   release-please classified — including **Migration Notes**
   (`migrate:` commits) and **Operator Notes** (`note:` commits, see
   CONTRIBUTING.md) — appears directly on the release page; a missing
   section degrades to the link-only footer rather than blocking
   publication. Only after publication succeeds,
   the workflow force-advances the floating `vMAJOR` Action tag to the
   release commit. A monotonicity guard prevents a rerun of an older
   release from moving the major tag backward. This follows GitHub's
   [recommended Action release-management
   model](https://docs.github.com/en/actions/how-tos/create-and-publish-actions/release-and-maintain-actions),
   where immutable semantic-version releases coexist with a current
   floating major tag.

The composite Action (`action.yml`) consumes those release artifacts: it
reads the version from `.release-please-manifest.json` at the Action ref,
downloads that binary for the runner platform, and verifies it against
`checksums.txt`. Consumers using `skaphos/oiax@v2` therefore receive the
newest published `v2.x.y` wrapper and binary together; consumers can set
the Action's `version` input to a full tag when they need an exact binary
within the same major. The Action rejects a cross-major override.

The v2.0.0 release established the `v2` Action tag. `v1` remains on the 1.x
release line; a major release never advances another major's floating tag.
Consumers must opt into v2 by changing their Action ref, or pin both their
Azure template and binary to v2.0.0. See
[Upgrading to v2](docs/guides/upgrading-v2.md).

## Version skew and migration review

Each release supports the immediately previous minor release as well as its
own line. The window stays fixed for patch releases. A major release also
supports the last minor of the preceding major. See the [version-skew
reference](docs/reference/version-skew.md) and [ADR
0023](docs/adr/0023-one-minor-version-skew.md) for the compatibility model.

The release reviewer records the following checklist on the release PR. Every
applicable item must pass.

1. Test the candidate against the latest patch of the previous minor. For a
   patch release, also test its same-line predecessor. Run both versions
   against one pinned common configuration in both orders and confirm core
   branch promotion and backflow during the rolling upgrade. Record exact
   versions and results on the release PR.
2. Unknown configuration keys and unsafe state fail strictly. Additive JSON
   plans remain accepted. The run produces no incompatible writes.
3. Disable notifications and drain in-flight runs before mixing versions.
   Re-enable them only with one active compatible binary version per graph.
   Never rewrite notification-ledger history.
4. For an opt-in feature, an option recognized by both versions as safe to
   skip may be omitted with a warning. An unsupported or unknown option must
   fail strictly. Show existing core work continuing on supported
   configuration. Roll out readers first and defer incompatible configuration
   and writes until every participant is ready. Test an incompatible opt-in,
   rollback to the named last safe rollback point, and forward-only recovery.
5. Apply this step when the release contains a breaking change. The notice
   names affected versions, branches, and surfaces, shows old and new behavior
   with before and after examples, and states the deprecation window. Narrowing
   the support window is a breaking change. Removals and other breaks are
   major-only and follow the deprecation window. Give concrete ordered
   migration, verification, rollback, and forward-recovery steps. Name the
   last safe rollback point. Put the operator summary in a `migrate:` commit
   and full detail in a `BREAKING CHANGE:` footer.
6. Verify that release-please generated notes include any migration or
   breaking-change details before publication. Any failed or missing item
   blocks release. The review stays manual even when checks are automated.

## Publishing to the GitHub Marketplace

Listing the Action on the [GitHub Marketplace](https://github.com/marketplace)
is separate from release automation and is a **manual, one-time** step.
GitHub exposes no API for the *Publish this Action to the GitHub Marketplace*
toggle, so neither release-please nor GoReleaser can set it. The listing only
adds discoverability: `skaphos/oiax@v2` resolves from tags and release assets
whether or not a listing exists.

The listing anchors to a **release** — you tick the checkbox on the release
form and choose the categories (primary **Deployment**, secondary
**Utilities**); the icon and colour come from `action.yml`'s `branding`.
Establishing the listing once is enough: it persists across later releases
and only needs re-publishing when you want to feature a newer version.

**Immutability interaction (load-bearing).** An immutable release is locked
at publish time and cannot be edited, so the Marketplace checkbox cannot be
added to it afterward — and disabling the repository's immutable-releases
setting does **not** unlock releases that were already published. Anchor the
listing to a release that is editable when you tick the box: either one
published while the immutable-releases setting is off, or one still in
**draft** (the checkbox is available on a draft, and immutability applies
only once the draft is published). If you draft the target release, publish
it promptly — `action.yml` downloads binaries from the release assets, which
are not publicly readable while the release is a draft.

## Required credentials

Release automation does not run on the default `GITHUB_TOKEN`:

| Input | Where | Purpose |
| --- | --- | --- |
| `vars.RELEASE_BOT_CLIENT_ID` | org/repo variable | GitHub App Client ID used to mint the release bot token (`skaphos-release-bot`). |
| `secrets.RELEASE_BOT_PRIVATE_KEY` | org/repo secret | Private key for that App. |

Both must be provisioned in GitHub before treating release automation as
operational — both release workflows fail without them. The release bot
must be allowed to create immutable `vMAJOR.MINOR.PATCH` tags and
force-update only the floating `vMAJOR` tags (for example `v1`).

## Governance

The platform support change in [ADR 0016](docs/adr/0016-linux-automation-support.md)
is a breaking support-policy change: production automation is supported on
Linux only. macOS/Windows artifacts remain published for best-effort local
use; retaining an artifact does not promise full integration support.
The implementation PR must retain its conventional-commit `!` marker and
`BREAKING CHANGE:` migration text when squash-merged so release-please
selects a major release. No manual manifest, changelog, or tag edits are needed.
See [the operator migration](docs/reference/platform-support.md#migration).

Release workflows, `release-please-config.json`,
`.release-please-manifest.json`, and this document are code-owner gated
(see `.github/CODEOWNERS`). Exit codes, the JSON
plan format, managed-request metadata, and `pkg/api` are compatibility
surfaces: breaking them requires a major-version discussion, not just a
release.

# Upgrading to v2

[Oiax v2.0.0](https://github.com/skaphos/oiax/releases/tag/v2.0.0) adds
optional managed-request notifications for Teams Workflows, Slack, and generic
HTTPS webhooks. It also makes Linux the supported platform for production
automation. That support-policy reduction is the breaking change recorded in
[ADR 0016](../adr/0016-linux-automation-support.md). For mixed-version rollout
guarantees and exact-pin sequencing, see the
[version-skew policy](../reference/version-skew.md).

The floating `@v1` to `@v2` examples below document the original v2.0 launch.
Current operators must use exact pins and move through adjacent lines in order.
The current sequence is `v1.3.x` to `v2.0.x` to `v2.1.x` to `v2.2.x`. Follow
the version-skew guide at every hop. A direct jump past that window and a direct
downgrade across it are unsupported.

## 1. Check the runner and keep the existing graph

Use Linux amd64/arm64 for automation, including standalone CLI jobs. Existing
Linux Action and Azure Pipelines users need no runner migration. Move native
macOS/Windows automation to Linux before upgrading; those binaries remain
available for best-effort local use. Keep Git 2.45 or newer and a full-history
checkout (`fetch-depth: 0` on GitHub, `fetchDepth: 0` on Azure).

Keep `apiVersion: oiax.skaphos.dev/v1` in `.oiax.yaml`. The release major is
not the configuration API version. Existing graph configuration, CLI arguments,
core exit codes, `planFormatVersion: 1`, and managed-request ownership markers
are unchanged. Notifications are optional: without `spec.notifications`, no
notification I/O occurs.

## 2. Upgrade the wrapper and binary together

### GitHub Action

For the original v2.0 launch, the change was `uses: skaphos/oiax@v1` to
`uses: skaphos/oiax@v2`:

```yaml
- uses: actions/checkout@v7
  with:
    fetch-depth: 0
- uses: skaphos/oiax@v2
  with:
    config: .oiax.yaml
    mode: plan
```

Retain your existing token setup, configuration ref, workflow triggers, and
concurrency settings. Use `mode: plan` for the initial inspection, then restore
`mode: reconcile` to apply the reviewed plan.

The `v2` tag follows published 2.x releases. Its manifest selects the matching
binary automatically; remove an old `version: v1.x.y` override or replace it
with an exact 2.x version. `@v1` stays on the 1.x line and cannot run a 2.x
binary via the `version` input. For an exact wrapper-and-binary pin, use
`skaphos/oiax@v2.X.Y` and omit `version`. See the
[Action guide](github-action.md) for the complete workflow.

### Azure Pipelines

Update both the `oiax` repository resource's `ref` and the template's `version`
parameter to the same release:

```yaml
resources:
  repositories:
    - repository: oiax
      type: github
      name: skaphos/oiax
      ref: refs/tags/v2.X.Y
      endpoint: <github-service-connection>

pool:
  vmImage: ubuntu-24.04

steps:
  - checkout: self
    fetchDepth: 0
    persistCredentials: true
  - template: templates/azure-pipelines/oiax.yml@oiax
    parameters:
      version: v2.X.Y
      mode: plan
      githubToken: $(OIAX_GITHUB_TOKEN)
```

This fragment assumes a GitHub-hosted repository. For Azure Repos, retain your
existing `azureDevOpsToken` and work-item configuration instead of `githubToken`.
The template cannot infer its release from its ref, so changing only one pin
is insufficient. See the [Azure guide](azure-pipelines.md) for full pipelines.

### Standalone CLI

Install a matching archive from a published `v2.X.Y` release and verify it
against that release's `checksums.txt`. Confirm `oiax version` reports the
selected release before adding notification policy. Production jobs must use
the Linux archive for their architecture.

Do not reach for `go install` to get 2.0.0. That release was published while
the module path still lacked its major-version suffix, so the proxy ignores
the tag and `go install github.com/skaphos/oiax/cmd/oiax@latest` resolves
**v1.3.0** — a downgrade with no error. The path is corrected to
`github.com/skaphos/oiax/v2` from the next release
([ADR 0017](../adr/0017-go-module-major-version-suffix.md)); until then the
archive is the only route to a 2.x binary. Whatever you install, confirm it
with `oiax version` rather than assuming.

## 3. Enable notifications separately

After upgrading every job that reads the graph, follow the
[notification setup guide](notifications.md). Older binaries do not understand
`spec.notifications`, so do not add it while v1 jobs still consume that pinned
configuration ref. On a push-triggered graph, each branch's own workflow is
one of those jobs; see
[upgrading the wrapper on every branch first](#push-triggered-graphs-upgrade-the-wrapper-on-every-branch-first).

- Bind endpoint variables through the runner's secret store; never commit
  webhook URLs or other credential values.
- Verify the existing forge credential can read and update the exact
  `refs/notes/oiax/notifications/v1/<graph-key>` ref. Do not broaden unrelated
  branch permissions.
- Run `validate` and `plan` against the intended pinned policy before enabling
  delivery with `reconcile`. A preview does not test receiver credentials.
- The first enabled reconcile establishes a cutoff; historical merges are not
  replayed. Merge alerts are the default; creation alerts are opt-in. Email
  remains a separate follow-up, not part of v2.0.0.

During adoption, confirm a new managed-request event reaches the intended
receiver and inspect subsequent runs for a saved delivery receipt. Live endpoint
acceptance was deferred to post-release adoption; passing unit/CI tests is not
evidence of recipient visibility. Ambiguous HTTP acceptance can still produce
duplicates; there is no exactly-once delivery guarantee.

### Push-triggered graphs: upgrade the wrapper on every branch first

When the Action runs `reconcile` on pushes to every graph branch, each branch
runs **its own copy** of the workflow, with its own `skaphos/oiax@…` pin, while
every run reads `.oiax.yaml` from the pinned default-branch ref. Each of those
per-branch copies is one of the "v1 jobs" above until the wrapper bump reaches
that branch.

If the wrapper bump and `spec.notifications` land on the default branch in the
same change, every push to another graph branch still runs v1 against v2-only
configuration and fails:

```
oiax: .oiax.yaml at ref origin/main: parse configuration: yaml: unmarshal errors:
  line 71: field notifications not found in type v1.PromotionGraphSpec
```

Only the default branch can reconcile, so the whole graph stalls. Upgrade in two
phases instead:

1. **Land only the wrapper bump.** At the original v2.0 launch this was
   `skaphos/oiax@v1` to `@v2`. Let promotion and backflow carry it to every
   graph branch. Confirm it arrived on each one, for example:

   ```sh
   git fetch origin
   for b in development test qa main; do
     echo "== $b"; git grep -n 'skaphos/oiax@' "origin/$b" -- .github/workflows
   done
   ```

2. **Only then add `spec.notifications`**, or any other v2-only configuration,
   on the default branch.

If you already hit the error, remove `spec.notifications` from the default
branch, which makes the other branches reconcile again. Finish phase 1, then add
it back.

If backflow halts on the wrapper-bump commit with a conflict, for example
because an unrelated edit touched the same workflow lines, resolve it by hand as
the [conflict playbook](backflow.md#when-a-replay-conflicts) describes. Keep
the `(cherry picked from commit …)` line in the replayed commit. Oiax 2.1.2 and
later still recognize it when a `Signed-off-by:` trailer follows it, as
`git cherry-pick -x -s` or a DCO hook writes. Older versions need it as the
last line.

## If you need to return to v1

This section describes rollback during the original `v1.3.x` to `v2.0.x`
launch. Current operators must step backward through adjacent exact pins under
the [version-skew rollback procedure](../reference/version-skew.md#rollback-and-forward-recovery).

Before returning to v1, remove `spec.notifications` from the pinned
configuration consumed by v1 jobs and drain older runs. Restore exact wrapper
and binary pins only after the shared configuration is readable by v1. Do not
delete or rewind the notification notes ledger. Leaving that ledger intact is
not a promise of duplicate-free replay after a downgrade. Review
[delivery recovery](notifications.md#delivery-and-recovery) before re-enabling
notifications. Pinning an older release does not create a new maintenance
commitment for that release line.

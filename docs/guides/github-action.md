# Deploying Oiax as a GitHub Action

The production model for Oiax is a GitHub Action: no daemon, no control
plane, just a workflow that reconciles your promotion graph when
environment branches move and on a schedule. The Action is a thin
composite wrapper around the release binary — it downloads a
checksum-verified `oiax`, prepares git refs, and runs it. No promotion
logic lives in YAML.

The composite Action supports Linux runners on x64 and ARM64. Linux is the
supported automation platform, including standalone `plan`/`reconcile` jobs.
Other operating systems retain best-effort local CLI binaries; see
[platform support and migration](../reference/platform-support.md).

## The complete workflow

Save this as `.github/workflows/oiax.yml` on your default branch:

```yaml
name: Oiax

on:
  push:
    branches: [development, test, qa, production-stage-1, main]
  pull_request:
    types: [closed]
  workflow_dispatch:
  schedule:
    - cron: "17 * * * *"

permissions:
  contents: write
  pull-requests: write

concurrency:
  group: oiax
  cancel-in-progress: false

jobs:
  reconcile:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0
      - uses: skaphos/oiax@v2
        with:
          config: .oiax.yaml
          mode: reconcile
```

The rest of this guide explains each part and why it is there.

## Inputs

| Input | Default | Meaning |
| --- | --- | --- |
| `mode` | `reconcile` | What to run: `validate`, `plan`, or `reconcile`. |
| `config` | `.oiax.yaml` | Path to the configuration file. |
| `config-ref` | *(empty)* | Ref to read configuration from. Empty means the repository default branch — the [pinned-ref](promotion-graphs.md#where-configuration-is-read-from) default. |
| `token` | `${{ github.token }}` | Token for forge API calls and pushing `oiax/` branches. **Change this** — see [Tokens](#tokens). |
| `trusted-authors` | *(empty)* | Comma-separated extra GitHub logins whose pull requests may be Oiax-managed. The token's own identity is always trusted; list a **previous** identity here when you change tokens — see [Changing the token identity](tokens.md#changing-the-token-identity). |
| `version` | Action ref's release | Optional exact binary override, e.g. `v2.X.Y` (replace with a published patched release). By default `@v2` reads the release manifest at that ref, so wrapper and binary advance together within v2. A cross-major override is rejected. |

Release automation advances the floating `v2` tag only after a full
`v2.x.y` release and its checksum-verified artifacts are published. A
consumer on `@v2` therefore receives compatible minor and patch updates;
set `version` only when you need to hold the binary at an exact release.

For an exact wrapper-and-binary pin, use `skaphos/oiax@v2.X.Y` and omit
`version`. Existing `@v1` users must explicitly change their Action ref to
`@v2`; setting `version: v2.X.Y` on `@v1` is rejected. See
[Upgrading to v2](upgrading-v2.md) before enabling notifications.

## `fetch-depth: 0` is not optional

`actions/checkout` defaults to a **shallow** clone (`fetch-depth: 1`). A
shallow clone has no merge base, which silently makes the merge-base,
patch-identity, and baseline rungs of Oiax's [equivalence
ladder](../architecture.md#the-equivalence-ladder) unreliable and produces
**spurious promotion pull requests** for content that is already promoted.

Set `fetch-depth: 0` so the full history is present. Under CI Oiax detects
a shallow clone and **refuses** — an unattended run must not open a wrong
PR before anyone reads a warning:

```
shallow clone detected: equivalence detection is degraded (merge-base, patch-identity and baseline rungs are unreliable) and would produce spurious promotion requests; refusing under CI. Fetch full history: set fetch-depth: 0 on actions/checkout (fetchDepth: 0 on Azure Pipelines)
```

Run locally (no CI host detected) the same shallow clone only warns and
proceeds, since you can see the log:

```
shallow clone detected: equivalence detection is degraded (merge-base, patch-identity and baseline rungs are unreliable), which can produce spurious promotion requests; set fetch-depth: 0 on actions/checkout for correct results
```

The Action deliberately does **not** un-shallow for you — a shallow
checkout stays shallow and the run refuses, because only a full-history
checkout yields correct results.

Under the hood the Action also fetches every branch head into
`refs/remotes/origin/*` and runs `git remote set-head origin --auto`, so
every graph branch is resolvable and the default-branch config-ref
resolves without you setting `config-ref`. You do not need to do anything
for this; it is why a multi-branch graph reconciles correctly on the
first run.

## Turn off "Automatically delete head branches"

One repository setting is worth changing before your first promotion
merges. Oiax opens every promotion request *from* a long-lived graph
branch, so **Settings -> General -> "Automatically delete head branches"**
deletes a graph branch the moment you merge a promotion — and every later
reconcile fails on it.

A branch-deletion ruleset does not reliably prevent this, because the
deletion runs as the merging user and a bypass role skips the rule
silently. Oiax warns when it sees the setting enabled. See [Turn OFF
automatic source-branch
deletion](operating.md#turn-off-automatic-source-branch-deletion) for the
full explanation and the recovery procedure.

## Keep Issues enabled when you use backflow

Durable backflow-conflict artifacts are GitHub issues. If the
repository has the Issues feature switched off (**Settings -> General ->
Features -> Issues**), a backflow conflict still halts with exit 3 but
Oiax cannot leave the durable record pointing at the failing commit —
the details survive only in the run log, and Oiax warns on every plan.
See [Keep Issues
enabled](operating.md#keep-issues-enabled-github-backflow-only).

## Large repositories: partial clone

For most repositories `fetch-depth: 0` costs seconds and needs no
thought. When a repository is large enough that the full clone dominates
the job's runtime, keep the full history but defer blob download with a
**blobless partial clone**:

```yaml
- uses: actions/checkout@v7
  with:
    fetch-depth: 0
    filter: blob:none
```

A partial clone is **not** a shallow clone. The entire commit graph is
present, so everything that made `fetch-depth: 0` mandatory still holds:
merge bases resolve, the reachability and baseline rungs of the
[equivalence ladder](../architecture.md#the-equivalence-ladder) are
exact, backflow branch names stay deterministic, and no shallow-clone
warning fires. Tree objects are included too, so tree-level comparison
is local. What moves is **file content**: blobs download lazily, so the
operations that read them — the patch-identity rung, and the cherry-pick
replay during [backflow](backflow.md) — fetch blobs on demand in the
middle of the run.

The trade is bandwidth at checkout for latency during evaluation:

- Every edge pays something, whichever rung settles it. Oiax computes
  patch-ids for each promotion edge up front — before the ladder picks a
  rung — so a blobless clone defers that blob download to evaluation
  time rather than avoiding it. The saving is on history the run never
  looks at, not on the edges themselves.
- A backflow edge with a long tail of unreturned commits triggers an
  on-demand fetch per patch it inspects or replays — many small fetches
  where a full clone paid one large one. If your reconciles are
  backflow-heavy, measure both configurations before committing.

Do **not** reach for a depth-limited fetch (`fetch-depth: 1` or any
finite depth) as the optimization — that is exactly the shallow
degradation the warning above exists to catch.

## Triggers

Oiax is event-driven with scheduled repair. Events are only *hints to
reconcile* — the model stays correct when they are duplicated, reordered,
missed, or concurrent — so pick triggers that cover the ways your graph
moves:

- **`push` to the environment branches** — the primary trigger. **This
  list must mirror the branches in your graph.** Workflow triggers cannot
  read `.oiax.yaml`, so if you add a branch to the graph, add it here too.
- **`pull_request: [closed]`** — reconcile right after a promotion PR
  merges, so the next edge is evaluated immediately.
- **`workflow_dispatch`** — a manual "reconcile now" button.
- **`schedule`** — periodic repair that catches anything the events
  missed. Any cron cadence works; hourly is a reasonable default.

## Permissions

Oiax needs to read and write pull requests and push `oiax/` branches:

```yaml
permissions:
  contents: write        # push oiax/backflow/* branches
  pull-requests: write   # create, update, comment on, close managed requests
```

Grant these at the workflow (or job) level, following least privilege —
do not widen beyond what Oiax uses. Write access lets Oiax open and
refresh requests and push `oiax/` branches; it never lets Oiax merge,
approve, or force-push your long-lived branches. Configure the promotion
targets themselves in [Operating — branch protection and required
checks](operating.md#branch-protection-and-required-checks).

## Concurrency

```yaml
concurrency:
  group: oiax
  cancel-in-progress: false
```

This only reduces wasted duplicate runs. **Correctness never depends on
it** — Oiax resolves concurrency without locks (the forge rejects
duplicate promotion requests, and backflow branch names are
deterministic), so overlapping runs converge rather than collide. Use
`cancel-in-progress: false` so a repair run is not cancelled midway.

A queued run, or a re-run of an earlier run, plans against each branch's
fetched tip, not the commit the run was started for: the Action fetches
every branch into `origin/*` before Oiax runs, and Oiax reads
`origin/<branch>` in preference to the checked-out head. When the two
differ, the log says `planning against the fetched origin tip …`, which
explains why a re-run's numbers differ from the original run's.

## Tokens

This is the one setup step that trips everyone up.

Pull requests created with the default `GITHUB_TOKEN` **do not start
`on: pull_request` checks automatically**. GitHub queues workflow runs
for the `opened`, `synchronize`, and `reopened` events in an
approval-required state. Under branch protection, unattended promotion
stalls until a user with write access approves those runs. See GitHub's
[workflow-trigger documentation](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow#triggering-a-workflow-from-a-workflow).
Oiax emits a conservative warning when it sees this identity:

```
created pull request is authored by github-actions[bot]; on: pull_request workflows will not run for it. Configure a GitHub App installation token so managed requests get CI.
```

The unattended fix is a **GitHub App installation token**. It is worth
doing before you rely on Oiax in production. The full walkthrough —
creating the App, wiring `actions/create-github-app-token`, and the
fine-grained-PAT fallback — is in **[Set up a token that triggers
CI](tokens.md)**.

## Choosing a mode

- **`reconcile`** — the steady-state mode. Plan and apply.
- **`plan`** — observe and print the plan without applying. Useful in a
  read-only "what would Oiax do?" job, or to gate on Oiax's
  [exit codes](../reference/configuration.md#exit-codes) with
  `--detailed-exitcode` (via the CLI).
- **`validate`** — semantic configuration check only. Handy as a fast PR
  check on changes to `.oiax.yaml` itself.

The Action rejects any other `mode` value up front.

## Step summary and annotations

When it runs under Actions, Oiax:

- appends a Markdown table of the plan to the job's **step summary**
  (`$GITHUB_STEP_SUMMARY`), so the run page shows what it did at a glance;
- surfaces warnings and errors as workflow **annotations** (`::warning::`
  / `::error::` on stderr), so they appear inline in the run;
- when a backflow replay conflicts, appends one **Backflow conflict**
  section per conflicting edge after the plan table, and emits one
  warning per edge whose last words point at the steps: the conflict
  issue's address, or this run's summary when no issue could be kept.
  See [When a replay conflicts](backflow.md#when-a-replay-conflicts).

Machine output (`-o json`) always goes to stdout uncorrupted; annotations
and logs go to stderr. Every log line, annotation or not, has CI command
sequences (`::`, `##vso[`, `##[`) from untrusted text such as commit
subjects or forge errors broken, so they cannot inject a workflow command.
The conflict sections share the step summary's 1 MiB limit with the plan
table; when they would not fit, later sections are shortened, and when
none fits, no section is written and the warnings point at the backflow
guide instead.

## Auditable sign-off on promotions

If your change process requires each promotion to be an auditable
record — SOX/ITGC-style controls, ticket references, an explicit
approver justification — you do not need anything beyond the PRs Oiax
already opens. Managed request titles and bodies are templatable:
Oiax fills in the mechanical facts (edge, environments, commit list,
source head) and your template supplies the scaffold the reviewer
completes before approving, so **merging the PR is the sign-off** and
the PR body is the change record. Set it up before your first
production promotion so the record exists from day one; see
[Governance change-record templates](governance-templates.md).

## Next steps

- [Set up a token that triggers CI](tokens.md) — do this next.
- [Governance change-record templates](governance-templates.md) — if
  promotions need an auditable change record with sign-off.
- [Operating Oiax day to day](operating.md) — reading plans, reviewing
  managed PRs, handling divergence.
- [Troubleshooting](troubleshooting.md) — if a run does something
  unexpected.

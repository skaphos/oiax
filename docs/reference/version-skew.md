# Version skew and rolling upgrades

Each release must work with the latest patch of the previous minor line during
a rolling upgrade. For example, `2.2.x` pairs with `2.1.x`. Across the last
major boundary the adjacent lines were `1.3.x` and `2.0.x`. Patches do not shift
the window. This policy applies from adoption, without changing the behavior of
shipped binaries.

This guarantee keeps core branch promotion and backflow working when every run
uses one pinned configuration accepted by both lines. Its scope is rolling
upgrades. Strict parsing, trust checks, ref safety, existing compatibility
guarantees, and release-specific backport commitments retain their own rules.
See [ADR 0023](../adr/0023-one-minor-version-skew.md).

The binary release major and configuration `apiVersion` are separate. Oiax v2
continues to use `apiVersion: oiax.skaphos.dev/v1`.

## Rolling upgrade recipe

1. Inventory every workflow, schedule, manual trigger, and queued job that can
   read the graph. Record the oldest actual binary pin. Copies on every graph
   branch count.
2. Prefer exact release pins during the rollout. Pin the GitHub Action as
   `skaphos/oiax@v2.X.Y`. Pin both the Azure template ref and its `version`
   parameter to `v2.X.Y`.
3. When both versions understand the entire `spec.notifications` block, disable
   every destination. If either version rejects the block, including v1, remove
   the optional block. Merge that config-only change first, then wait for active
   runs to finish and cancel queued jobs that can start an older binary. A graph
   may have only one active binary version processing notifications. See the
   [guide](../guides/notifications.md#operating-assumptions-runner-clocks-and-one-version-per-graph).
4. Keep the pinned shared configuration within the syntax accepted by both
   release lines. Resolve its exact commit and run `validate` with an exact
   binary from each line.
5. Serialize reconcile runs while versions are mixed. Propagate a pin-only
   change through normal branch promotion and backflow, or update each job
   directly. Core branch promotion and backflow remain operating. Confirm every
   branch and trigger reports the intended version.
6. Upgrade all readers before activating an incompatible writer. Confirm no
   active or queued job can start the older binary.
7. Validate the new config with the target binary, then run `plan` against the
   intended pinned ref. Activate the config change after reviewing that plan.
   Re-enable notifications only after every participant uses the same
   compatible binary version.

This example checks the common baseline with two exact binaries and one exact
config commit.

```sh
set -eu

OIAX_OLD=/opt/oiax/v2.1.2/oiax
OIAX_NEW=/opt/oiax/v2.2.0/oiax
OIAX_CONFIG_COMMIT=$(git rev-parse --verify 'origin/main^{commit}')

"$OIAX_OLD" validate --config-ref "$OIAX_CONFIG_COMMIT"
"$OIAX_NEW" validate --config-ref "$OIAX_CONFIG_COMMIT"
```

Replace `origin/main` and the example binary paths with the actual pins fetched
from a trusted remote.

`validate` needs no forge or notification credentials and performs no forge or
delivery I/O. It proves config acceptance by each binary. It does not prove
notification ledger compatibility.

## More than one minor behind

Move through adjacent supported windows in release order. A deployment on
`1.3.x` reaches `2.2.x` through `2.0.x`, then `2.1.x`, then `2.2.x`. At each hop,
use the shared config accepted by both lines, drain active runs, upgrade all
pins, verify core operation, and then continue. Do not skip directly to a line
outside the supported window.

## Rollback and forward recovery

The last safe rollback point is after the common config passes both validators
and before any incompatible config or durable state is written. Before changing
binary pins, record the exact known-good pins and the shared config commit. To
roll back at that point, drain active runs, cancel queued runs with changed
pins, and restore the known-good config content as a new reviewed descendant of
the pinned ref. Restore the recorded exact binary pins in every job, then resume
serialized reconciliation. Keep trust checks, ref protections, and every other
safety control enabled throughout recovery.

If an older binary rejects an optional shared configuration field, remove the
field only when removal preserves the intended safety policy. Let core
reconciliation recover, then finish the binary rollout before adding the field
again. A fail-closed option that protects trust, ref safety, or another security
boundary stays enabled. Pause the affected old workflow and move forward to a
supporting binary.

If a new durable state is already written and the older line cannot read it,
move forward to a supporting binary or disable the optional subsystem according
to its recovery guide. Never delete or rewind `refs/notes/oiax/` history.

Notification config demonstrates the required ordering. Oiax `v1.3.0` and
`v1.3.1` both reject `spec.notifications` even when every destination is
disabled. The `v1.3.1` release only improves the error. Oiax `v2.1.2` and
`v2.2.0` accept the field. Remove the block while any v1 workflow remains, then
add it again after every workflow runs a compatible v2 release.

Notification processing allows one active binary version per graph. Storage
keeps one active ledger version at
`refs/notes/oiax/notifications/v1/<graph-key>`. When both versions understand
the entire notifications block, disabling every destination lets mixed versions
continue core work during the rollout. Restore `enabled: true` only for
destinations that were enabled before the rollout. When either version rejects
the block, including v1, remove the optional block while versions are mixed and
add it back after the rollout. Neither path makes a ledger containing newer
states readable or authorizes a notes rewrite. Follow the
[notification recovery guide](../guides/notifications.md#delivery-and-recovery)
for ledger-specific recovery.

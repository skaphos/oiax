# 0021 — Use forge time for notification admission

- Status: proposed
- Date: 2026-11-07
- Revised: 2026-12-30
- Decider: Oiax repository maintainer
- Scope: notification subscription cutoffs and discovery scan bounds under clock skew

## Context

[Issue 97](https://github.com/skaphos/oiax/issues/97) originally reported an
undocumented clock assumption in notification admission. The
[notification
guide](../guides/notifications.md#operating-assumptions-runner-clocks-and-one-version-per-graph)
now documents the shipped assumption. Oiax compares forge event times with
subscription cutoffs and scan bounds derived from the runner clock. A leading
runner can exclude an otherwise eligible event. A trailing runner can propose
an interval whose start follows its end.

The shipped implementation supplies `time.Now().UTC()` to the pure notification
reducers. New subscriptions and scan bounds use that runner time. Forge
`created_at` and `merged_at` values remain the event occurrence times. Two narrow
precision rules also apply. `EarliestAdmissibleTime` starts discovery one second
before the earliest active subscription cutoff. A whole-second
`request-created` timestamp can use pre-POST evidence from the same second to
prove admission.

The ledger is strictly decoded through nested delivery data, leases, messages,
subscriptions, scans, and revision overrides. [ADR 0023](0023-one-minor-version-skew.md)
requires one active notification binary and ledger version per graph. This
proposal retains both rules.

Successful notification processing still depends on synchronized runner clocks.
A claim uses a 120-second lease written by one runner and evaluated by others.
Retries, pacing, attempts, and receipts also compare runner times. Notification
admission has the separate need to compare with forge timestamps.

## Options considered

- Keep runner time and document synchronization. A leading runner can still
  exclude events silently.
- Subtract a fixed interval from each cutoff. This protects only the chosen
  tolerance and intentionally admits older events.
- Use forge time for new cutoffs and scan bounds, with runner time when no usable
  sample exists. This aligns admission with forge event timestamps.
- Loosen ledger decoding and preserve unknown delivery members as raw JSON. This
  does not repair historical incompatibility. An older writer can preserve a
  `lastStatus` value while recording a later attempt, leaving that value stale.
  Unknown state can also change admission or delivery decisions.

## Decision

Propose forge-referenced notification admission from the `Date` header on the
successful authenticated repository identity response. An authorization,
identity, or transport error remains an identity failure. It never grants a
clock fallback.

For a successful identity response, Oiax parses `Date` according to
[RFC 9110 §6.6.1](https://www.rfc-editor.org/rfc/rfc9110#section-6.6.1). The
per-invocation estimate is the parsed server `Date` plus monotonic elapsed time
since local receipt. The header estimates message origination at whole-second
resolution. Network latency, server rounding, and intermediary handling create
uncertainty in either direction near an admission boundary.

If the successful response has a missing or malformed `Date`, the invocation
uses runner UTC and emits a warning. The warning does not imply clock agreement.
Identity and authorization failures do not use this fallback.

The clock policy applies to these operations.

- New subscription cutoffs use the current estimate.
- New scan interval end bounds use the estimate.
- Read-only preview uses the same clock policy as reconciliation. A separate
  invocation need not produce an identical interval.
- An audited revision reset uses the estimate for subscriptions created by the
  newly accepted policy.

Oiax subtracts no fixed interval from either clock. Activation creates no
intentional historical replay, preserving FR-012 in the
[notification
specification](../../specs/001-promotion-notifications/spec.md#functional-requirements).
Sampling uncertainty can still admit an event just before true activation or
miss one just after it.

The one-second discovery lookback and same-second `request-created` proof remain
unchanged precision rules. Origin proof and public `observedAt` remain unchanged.
The future-creation eligibility check uses the scan end's time basis,
independent of the original runner-based `observedAt`.

Existing cutoffs and frozen scan bounds remain unchanged across clock sources.
If a new interval would end before its preserved start, notification work for
that interval is deferred with a diagnostic. When clock disagreement prevents
evaluation of an observed event, the scan does not advance past that event. The
cursor is neither rewound nor advanced past undiscovered time. Core branch
promotion and backflow retain their result and exit status.

Event `occurredAt` remains the forge fact. Leases, retries, pacing, attempts, and
receipts retain synchronized runner UTC. This ADR adds no threshold or duration.

Unknown fields still reject the complete ledger. Its schema, notes namespace,
append-only rules, and field meanings do not change. For an upgrade, operators
suspend notifications, drain old runs, deploy readers before enabling new
writers, and resume with one compatible version per graph only after every
participant can read the existing state. Core branch promotion and backflow may
continue during this rollout.

Rollback also suspends and drains first. A ledger containing `lastStatus`, newer
skip reasons, or `revisionOverrides` requires a supporting binary. Disabling
notifications does not restore readability. Field deletion, notes rewrite, and
live mixed-version recovery remain unsupported.

This is a proposal for future behavior. Current releases retain their shipped
runner-clock admission behavior until an implementation is merged and released.

## Consequences

- New admission state normally shares the forge event timestamp domain.
- The approximate sample can admit or miss an event near the boundary.
- A missing or malformed `Date` leaves runner-skew risk visible through a
  warning.
- A clock inversion can defer discovery until a valid interval is possible.
- Runner synchronization remains necessary for safe lease and retry behavior.
- Strict decoding and graph-wide cutovers pause notification work during
  upgrades and preserve fail-closed compatibility.

## Links

- Extends [ADR 0014](0014-notification-delivery-ledger.md) and supersedes
  neither its state model nor its append-only rules.
- Retains the namespace authority in
  [ADR 0015](0015-oiax-owned-notes-namespace.md).
- Retains the coordinated state rules in
  [ADR 0018](0018-notification-terminal-outcome-rollout.md) and
  [ADR 0019](0019-audited-notification-revision-recovery.md).
- Follows the single-version notification policy in
  [ADR 0023](0023-one-minor-version-skew.md).
- [Version-skew operator guide](../reference/version-skew.md).
- [Issue 97](https://github.com/skaphos/oiax/issues/97).
- Current implementation anchors include the
  [ledger codec](../../internal/notification/store/codec.go),
  [admission logic](../../internal/notification/creation.go),
  [notification runtime](../../internal/reconcile/notification_runtime.go), and
  [observation loop](../../internal/reconcile/notification_observe.go).

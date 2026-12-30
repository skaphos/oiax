# 0023 — Support one minor release of version skew

- Status: accepted (maintainer decision on 2026-12-30, repository publication remains PR-based)
- Date: 2026-12-30
- Decider: Oiax repository maintainer
- Scope: compatibility between Oiax release lines during rolling upgrades

## Context

Oiax workflows can exist on every branch in a promotion graph. Each workflow
reads configuration from one pinned ref under ADR 0003. A change can therefore
upgrade the workflow on `main` while older workflows still run from other graph
branches against the same `main` configuration. Branch promotion and backflow
must continue during that rollout.

Strict configuration decoding and trusted managed-request identity are safety
boundaries. The notification ledger also has one active version and append-only
history under ADRs 0015, 0018, and 0019. Compatibility cannot depend on unknown
fields being ignored, trust checks being relaxed, or notes history being
rewritten.

Issues [#97](https://github.com/skaphos/oiax/issues/97),
[#129](https://github.com/skaphos/oiax/issues/129), and
[#148](https://github.com/skaphos/oiax/issues/148) require a bounded release
policy and practical migration guidance.

## Options considered

- Support only identical release lines. This simplifies testing and forces a
  graph-wide cutover that branch promotion cannot complete atomically.
- Support one preceding minor line. This gives operators a bounded rolling
  upgrade path and keeps the test matrix finite.
- Support every release in a major line. This permits long-lived mixed fleets
  and turns additive config and state changes into an open-ended backport
  commitment.

## Decision

Each release must work with the latest patch of the previous minor line during
a rolling upgrade. For example, `2.2.x` pairs with `2.1.x`. Across the last
major boundary the adjacent lines were `1.3.x` and `2.0.x`. Patches do not shift
the window. This policy applies from adoption, without changing the behavior of
shipped binaries.

The guarantee covers core branch promotion and backflow when both versions read
one pinned configuration that both accept. Existing guarantees for exit codes,
plan data, managed-request identity, configuration, Git safety, and forge
ownership remain in force. This policy provides rolling-upgrade compatibility.
Feature backports and maintenance for every patch in the preceding line remain
outside its scope.

Breaking changes must identify the affected contract and provide migration and
recovery steps in the release material. The release review defined in
[RELEASE.md](../../RELEASE.md#version-skew-and-migration-review) must verify the
current and preceding minor lines before publication.

Deploy readers before enabling writers that use a new format. Default behavior
must keep the shared configuration and durable state readable by both versions.
An older binary may skip an explicitly recognized optional feature with a
warning when doing so preserves safety. Otherwise defer activation until every
participant supports it. Unknown configuration keys and unsafe state still fail
closed.

The release major and the configuration `apiVersion` are independent. A v2
binary can continue to read `oiax.skaphos.dev/v1`. Configuration API changes
require their own explicit decision.

Notification operation retains one active binary version per graph and one
active ledger version at `refs/notes/oiax/notifications/v1/<graph-key>`.
Notification processing is disabled while binary versions are mixed. Rolling
upgrades must follow the ledger reader and writer rules. Notes history is never
deleted or rewound to recover from skew.

## Consequences

- Operators can upgrade graph branches incrementally while core branch
  promotion and backflow continue.
- Maintainers must test adjacent minor lines and document every incompatible
  activation before release.
- Additive syntax or durable state can require a staged rollout even when the
  feature is optional.
- Deployments more than one minor behind need sequential hops through supported
  windows.
- Already published binaries retain their shipped behavior and fixes.

## Links

- [Version-skew operator guide](../reference/version-skew.md)
- [ADR 0003](0003-pinned-configuration-ref.md)
- [ADR 0005](0005-config-api-v1.md)
- [ADR 0013](0013-notification-configuration-contract.md)
- [ADR 0018](0018-notification-terminal-outcome-rollout.md)
- [ADR 0019](0019-audited-notification-revision-recovery.md)

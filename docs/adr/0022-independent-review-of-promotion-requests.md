# 0022 — Enforce independent review of promotion requests with a required check

- Status: proposed
- Date: 2026-11-06
- Revision: 2026-12-30
- Decider: Oiax repository maintainer
- Scope: approval evidence on managed promotion requests, issue #113

## Context

Organizations use Oiax under SOX change management, where the person who
authored a change must not approve its release. [ADR 0011](0011-templatable-request-text.md)
made the promotion request the auditable change record and left approval in the
forge.

That split has a gap. Oiax opens the request, so the forge sees a bot as its
author. The live source branch can contain changes from many people, any of whom
can approve the request. GitHub and Azure DevOps settings can exclude the request
creator or a recent pusher, but neither setting expresses the required control
over every person who originated the promoted changes.

A required check is target-branch policy, not edge policy. A result attached only
to a commit can also be reused accidentally when one head SHA appears in several
requests. A green result can remain visible after an approval or access change,
including while its writer is unavailable. The design must solve those limits
before this proposal can be accepted.

## Options considered

- Rely on last-pusher settings and CODEOWNERS. This remains useful but excludes
  too few originators.
- Assign each request to one contributor. A request has one creator and Oiax
  would need that person's credential.
- Publish a required result and trust its last observed state. This expresses the
  rule but leaves stale success and shared-SHA ambiguity in the merge path.
- Publish request-bound evidence and require independent merge-time enforcement.
  This adds infrastructure but can fail closed across state changes and outages.

## Decision

Propose the fourth option as an opt-in capability with working check name
`oiax/independent-review`. Oiax would evaluate and publish evidence. A trusted
deployment-owned enforcement component outside Oiax would revalidate the control
at merge time. Oiax would not approve or merge requests, edit repository policy,
or change protection settings.

### Supported topology

The operator would opt in a protected target branch and every configured
promotion edge entering that target. Edge-by-edge activation on the same target
would be rejected. Activation would also require proof that every request class
allowed to merge into the target is covered and that a result is isolated to one
exact request, head, base, policy revision, and evidence revision.

The initial supported shape would allow only managed promotion requests into the
protected target, with all inbound promotion edges governed. A target accepting
unmanaged requests or backflow requests would be unsupported until the provider
integration can enforce those request classes without Oiax writing success for
them. Fanout, multiple requests sharing a head SHA, and any provider policy that
can satisfy one request with another request's result would be rejected unless
tests prove unique result isolation. Oiax would never publish blanket success for
unmanaged or backflow requests and would never edit them.

### Change origin and landing proof

Evaluation would first prove the full effective change set between the exact
observed base and head, including the prospective merge result before merge when
the provider can supply or prove it. A provider that cannot prove that result
would be unsupported. Every changed path and hunk would require contributor
evidence. Evaluation would never prune this set using the editable managed-request
`sourceHead`, a promotion baseline, or the ordinary content-equivalence ladder.
Those mechanisms answer promotion divergence, not review attribution. Missing or
inconsistent change-set proof would block the result.

For each change-bearing commit in that full set, provider lookup would produce
candidates only.
[GitHub commit-associated pull requests](https://docs.github.com/en/rest/commits/commits#list-pull-requests-associated-with-a-commit)
and the Azure DevOps
[pull request query](https://learn.microsoft.com/en-us/rest/api/azure/devops/git/pull-request-query/get?view=azure-devops-rest-7.1),
including commit and `lastMergeCommit` matches, would not establish provenance by
themselves.

Evaluation would verify one unique completed landing request in the same
repository with the expected target and a provable relationship to the commit.
GitHub proof would require merged state, the expected base, and a verified
`merge_commit_sha`. Azure proof would require completed status, the expected
target, and a verified `lastMergeCommit`.

For an ordinary merge, attribution would verify the merge parents and the landed
commit range. For squash, it would use the landing request's complete original
commit list. For rebase, it would verify the ordered mapping from every original
commit to the rewritten landed sequence. Titles, similar patches, and branch
names would never substitute for landing proof. Evaluation would collect the
landing request author, original commit authors, and co-authors. If the landing
request is itself an Oiax-managed promotion request, attribution would recurse
through its verified upstream landing requests until the original changes are
reached. Cycles, incomplete history, ambiguous candidates, unverifiable rewrites,
and direct pushes would fail closed. A person who only merged the request would
not become an originator on that basis.

Recursion would also follow every upstream managed backflow return. It would
verify the replayed sequence, any conflict-resolution content, and the original
downstream landing request for each returned change, then include that request's
contributors. A backflow marker, cherry-pick trailer, or automation identity
would identify an intermediary only. It would not replace original contributor
proof. Unverifiable replay or conflict-resolution attribution would fail closed.

### Canonical people and eligible approvals

The deployment owner would maintain a trusted directory that maps one person to
provider-scoped immutable identities. Entries would use GitHub numeric user IDs,
Azure identity GUIDs, and only aliases whose ownership has been verified. Git
names and email addresses would be attribution inputs, not canonical identities.
Author fields and verified aliases could only add people to the exclusion set.
They could not prove that the set is complete. Every effective change would need
independent authenticated contributor evidence from a trusted upstream
attribution control. A commit signature alone, or proof that someone owns an
alias, would be insufficient. The same person would count once across aliases.
Unknown identities, conflicting mappings, or an alias mapped to more than one
person would fail evaluation.

Trusted Oiax intermediary service identities would be authenticated and
registered separately from human identities, following the managed-request
provenance boundary in [ADR 0020](0020-managed-request-author-provenance.md).
Recursion would pass through such an identity without mapping the bot to a
person. Any content added by Oiax or other automation, including replay conflict
resolution, would need authenticated evidence for its responsible human
contributors or would fail closed. Bots and service identities would never be
eligible approvers.

An eligible approver would have an approval proven current for the exact head,
would not be an originator, and would have repository write access or direct
membership in the configured approver group. The proposed stable
`approverGroup` syntax would be
`github:team:<organization-id>/<team-id>` for immutable numeric GitHub IDs and
`azure:group:<identity-guid>` for an Azure group identity GUID. Display names,
slugs, and nested-group membership would not qualify. Evaluation would use a
fresh direct-membership snapshot. Rename would not change identity. Deletion,
removal, an unreadable group, a provider mismatch, or duplicate or conflicting
directory records would fail closed.

`requiredApprovals` would be a required positive integer. A passing result would
need at least that many distinct eligible humans after canonical identity
deduplication. An approver group would only broaden eligibility and would never
waive independence, freshness, or the configured count. An approval would count
only for the current provider head or iteration. Activation would require a
verified vote-reset-on-push policy where the provider does not bind votes to that
revision. A provider configuration without either guarantee would be unsupported.

### Merge-time enforcement and invalidation

A published success would be advisory until the external enforcer independently
revalidated it under a cryptographic or provider-authenticated binding to the
exact request, head, base, policy revision, and evidence revision. Immediately
before merge, the enforcer would obtain authoritative fresh reads for approvals,
approval dismissal, repository write rights, group membership, person mappings,
base and head revisions, and active policy. Events would trigger prompt
reevaluation but would never be authoritative.

Approval revocation, dismissed reviews, loss of write rights, group removal,
identity-directory changes, base movement, head movement, policy changes, and
evidence replacement would invalidate success. The enforcer would prevent a race
between final validation and merge with a non-bypassable provider policy gate on
every normal merge path. A compare-and-set on a SHA alone would be insufficient
because approval and authorization can change without moving the SHA. The
deployment would have to prove atomicity for all invalidating state, including
revocations, through live disposable-provider tests before claiming support. No
deployment is presumed to meet this requirement. An outage, changed binding,
stale green result, or post-validation race would block merge even when the
visible check remained green. A provider or topology without proven merge-time
enforcement would be unsupported.

### Audit evidence

Every result change, including failure and revocation, would append an
authenticated, tamper-evident, write-once record to an external operator-managed
audit store. The record would bind the request, head, base, policy, inputs,
canonical originators, counted approvals, group and access qualification, result,
predecessor, and writer identity. Retention would cover the period approved by
the SOX control owner.

Writers would use an ordered sequence with compare-and-set and an idempotency key.
Concurrent duplicate evaluations would converge on one record. A stale write,
sequence gap, authentication failure, or unavailable evidence store would
prevent a passing result. Each result change would receive a unique, durable
on-request receipt that resolves to the accepted record. A failed audit or receipt
write would leave durable recovery work. Ordered reconciliation would complete
that write before publishing any later result and would never retain or rely on
an earlier success. This proposal grants no new Git notes authority and does not
use `refs/notes/oiax/` for review evidence.

### Compatibility and rollout

Configuration and provider contracts would be additive and versioned. The
capability would default off. Following [ADR 0023](0023-one-minor-version-skew.md),
deployments would first roll out readers that recognize the new behavior without
exposing new syntax to older readers. They would then deploy writers and the
external enforcer before enabling one fully supported target. A safe rollback to
the prior version would be demonstrated before any incompatible syntax, evidence,
or policy activation. Mixed versions would not activate the control. An older
participant would skip the disabled feature safely. It would never read new
syntax or publish a compatibility success.

## Consequences

- Independent review could be enforced against original contributors across
  rewritten history rather than only the request creator or recent pusher.
- The merge boundary would remain closed when Oiax, the enforcer, a provider, or
  the audit store is unavailable.
- The supported topology would initially be narrow. Repositories that accept
  unmanaged or backflow requests into the same target could not opt in.
- Identity mapping, recursive provenance, fresh authorization reads, and external
  audit storage would become load-bearing operational responsibilities.
- Oiax's boundary would remain unchanged. It would create and observe its managed
  requests and publish evidence, but would not approve, merge, or mutate policy.
- The control would not make a repository SOX compliant. Bypass monitoring,
  credential protection, access review, retention approval, and control-owner
  review would remain organizational duties.

## Acceptance requirements

Before this ADR can be accepted, provider owners and the SOX control owner must
review the design and recorded test evidence. Contract tests may use faithful
provider doubles. Atomic merge enforcement and every invalidation race must be
tested in live disposable GitHub and Azure DevOps repositories before either
provider is described as supported. Until those runs exist, this ADR makes no
claim of live-provider verification.

Required cases include all of the following.

- Merge, squash, and rebase landings resolve one unique original contributor set.
- The exact head and base merged diff is fully attributed even when `sourceHead`
  or the equivalence ladder would otherwise classify part of it as represented.
- Ambiguous associated requests, direct pushes, missing history, recursive
  provenance gaps, unknown identities, and conflicting aliases fail closed.
- Nested promotion and backflow chains reach original downstream landing request
  contributors, including replay and conflict-resolution content.
- Self-declared authors, verified aliases, and signatures only add exclusions.
  Missing authenticated upstream contributor evidence blocks the result.
- A contributor forging a known person's email on another person's request does
  not transfer attribution. Authenticated evidence must place the actual
  contributor in the originator exclusion set or evaluation must block.
- Authenticated Oiax service identities remain separate from humans. Automation
  content without verified responsible humans fails, and bots cannot approve.
- Group rename preserves identity, while deletion, direct-member removal, nested
  membership alone, and unreadable membership fail closed.
- The configured positive approval count uses distinct canonical humans. Group
  membership only broadens eligibility, and stale votes cannot survive a push.
- Approval revocation, write-access loss, mapping changes, base or head movement,
  and policy revision invalidate success.
- A stale green result cannot merge while the Oiax writer or external enforcer is
  unavailable.
- A state change between validation and merge is rejected by the binding or
  compare-and-set mechanism.
- Fanout and shared-head requests cannot consume each other's results. Providers
  without unique request isolation reject the topology.
- Unmanaged and backflow requests receive no Oiax success and remain untouched.
- Concurrent evaluation deduplicates one ordered audit record. Stale writes,
  audit outage, and missing receipt persistence prevent success. Every success,
  failure, and revocation gets a durable request receipt, and recovery orders a
  failed write before any later result without relying on stale success.
- Adjacent-minor mixed-version rollout remains disabled until every reader,
  writer, and enforcer supports the contract, and rollback is proven before new
  syntax reaches any older reader.

## Links

- [ADR 0011](0011-templatable-request-text.md)
- [ADR 0015](0015-oiax-owned-notes-namespace.md)
- [ADR 0020](0020-managed-request-author-provenance.md)
- [ADR 0023](0023-one-minor-version-skew.md)
- [GitHub rules for protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [Azure DevOps branch policies](https://learn.microsoft.com/en-us/azure/devops/repos/git/branch-policies?view=azure-devops)

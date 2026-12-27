# Risk floor paths

> Who reads this: whoever declares a repo's risk-floor paths, and whoever asks "does this diff need a human?"
> When: at repo setup, and when a diff touches a path listed here.

**SDLC Framework Version**: 7.0.0
**Status**: ACTIVE
**Owner**: @dttai71
**Consumer**: product repos declaring risk-floor paths; the risk-floor review gate
**Review by**: 2027-03-26

*Shortens:* the argument about whether a small-looking diff needs a human. The path answers it.

## What it is

A fixed list of path patterns that always get the highest verification, whichever person, model
or agent wrote the change. It is a **path classification**, not a score: it computes no index,
and a model's confidence in its own output is not evidence here. It feeds `change_harm` in
[`tiers`](tiers.md): `effective_control = max(service_tier, change_harm)`.

## Paths that are never downgraded

| Path pattern | Why |
|---|---|
| `migrations/` | irreversible schema change; a bad migration can corrupt or lose data |
| `auth/` | authentication; a defect can let anyone in or lock everyone out |
| `tenant/` | tenant isolation; a defect can leak one tenant's data to another |
| `permissions/` | authorization; a defect can grant access that should be denied |
| `billing/` · `payment/` | directly moves or represents money |
| `infra/` | infrastructure and deployment config; a defect can take production down |
| `secrets/` | credentials and keys; a leak is not reversible by a patch |
| `.github/workflows/` | CI definitions hold the pipeline's credentials and run the gates themselves; one edit can switch a gate off without anyone noticing. On another code host, a repo adds its CI definition path in `projects.yaml` |

Also on the floor wherever they appear (not path-bound): IAM configuration, production config,
destructive SQL (`DROP`, or `DELETE` / `TRUNCATE` without a scoping `WHERE`), and the files that grant
exceptions to a gate — the approvers file and `.secret-allowlist`: whoever can edit an exception can
switch the gate off. Exception and approver files belong to the *gate files* class, which has its own code owner; the full
definition is in one place ([`review-and-ci-evidence.md`](review-and-ci-evidence.md#human-approvals-by-change-level)).

A repo **adds** its own paths in the policy repo's `projects.yaml` ([`adoption`](../adoption/adoption.md)).
It does not remove any of the paths above.

## Rule

A diff touching any path on the floor needs human review by an approver who is not the author
or the author's operator ([`gates`](gates.md#approver-independence)), plus independent re-derivation of any headline
number in it. A model review may add evidence, never replace that human: the change-level
contract is in [`review-and-ci-evidence.md`](review-and-ci-evidence.md#engineering-authorization-contract). This floor sits **below** model routing: routing decides who does the work; the
floor decides the minimum verification the work gets.

In a solo organization that human is a **named outside approver**, declared in the governance
record. No solo equivalent and no AI review replaces this human ([`tiers`](tiers.md#solo-vs-small-team-is-a-measured-state)).

## Recorded independence exception

When the only available approver for a floor change, or for a High (irreversible-tier) change, is
also the operator, the organization **MAY** declare an exception; its scope may cover both, under
the same controls. Outside a valid exception, a High change with no independent human fails closed. It is a **reduced-independence path, distinct from a compliant approval**, and is
**never** counted as compliance with the floor; it is accepted with its residual risk.

- **Granted in advance** by a named authority, in a protected governance record (on the floor,
  under a ruleset), with its scope (repositories and floor classes), reason, expiry, residual risk
  and the evidence it rests on. The authority is someone other than the operator where such a
  person exists; where the operator is the organization's top authority, the grant is still made
  in advance and outside any change it covers. Names and deadlines live there, never in SEF.
- **One independent sign-off per grant:** the PR that creates, widens or extends an exception needs,
  before merge, the approval at its head of the named second human (the post-merge reviewer) as
  well as the granting authority's. This is per grant, not per use.
- **Never self-granted or self-extended:** a change the exception covers cannot create, widen or
  extend it. An expired exception, a change outside its scope, or an overdue post-merge review
  **blocks** the merge.
- **Accepted only by** the human-approval gate, for floor paths and High changes in its scope. Every other required
  check (CI on the head, secret scan, security check, AI reviews) still applies unchanged.
- **Before merge, all of:** the approval at the head SHA ([`review-and-ci-evidence.md`](review-and-ci-evidence.md)),
  and two AI review passes, both bound to that head, both returning **PASS**, from **distinct model
  families verified from trusted evidence** (the resolved family recorded by CI). A missing pass, an
  error, or any blocking finding ⇒ no merge.
- **After merge:** a named second human reviews every change made under the exception within a declared deadline. This
  is a detective control, not independence.
- **Marked on each use:** `independence: reduced (exception <id>)` on the change, so uses can be counted.
- **Ends** at its expiry, and on the reversal conditions the declaration names (for example a floor
  incident traced to a marked change, or a missed post-merge review). From then on, the changes it
  covered need an independent human before merge.

## Not in scope

- Which model or agent may do which work: that is the tier's lane policy (`tiers.yaml`).
- Scoring the "quality" of AI-written code: v7 keeps no such index.

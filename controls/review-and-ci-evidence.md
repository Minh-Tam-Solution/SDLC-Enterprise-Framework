# Review and CI evidence

> Who reads this: whoever approves, merges or automates the merge of a change written by a person or an agent.
> When: when setting up review rules for a repo, before approving a change, and before trusting a green check.

**SDLC Framework Version**: 7.0.0
**Status**: ACTIVE
**Owner**: framework maintainers
**Consumer**: reviewers and approvers; maintainers of merge rules and product CI
**Review by**: 2027-03-26

*Shortens:* the argument about how closely a change must be read, review rounds that do not converge, and the gap between "a check was green" and "this exact change was tested".

Tiers and `change_harm` live in [`tiers.md`](tiers.md); the paths in [`risk-floor-paths.md`](risk-floor-paths.md); approver independence in [`gates.md`](gates.md#approver-independence); what a good test is in [`standards/testing.md`](../standards/testing.md). This page says how a review tier is assigned and what CI evidence an approval may rely on. MUST / SHOULD carry their RFC 2119 meaning.

## Engineering authorization contract

This is the one place SEF states what authorizes a change. Other pages and adopting repos point here instead of restating it.

> SEF defines the minimum verification and independent-review requirements for each change risk level. Organization-specific approval authority is declared through the active governance decision and enforced by the code host and execution systems. A cross-vendor AI review is engineering judgment, not deterministic proof. Trusted CI validates the evidence and execution conditions. A change must not be declared merge-ready unless the effective policy and all applicable required controls have passed.

- Who may approve is not decided here; SEF fixes what must be proven and how independent the review must be. The change levels are in [Human approvals by change level](#human-approvals-by-change-level); the claim states and minimum evidence in [`standards/testing.md`](../standards/testing.md#prove-before-claim); who decides at which level in [`standards/collaboration.md`](../standards/collaboration.md#escalation).
- Merge authorization is not production authorization ([`tiers.md`](tiers.md#merge-and-production-authorization)).

## Revision approval

This is the one revision-approval rule; other pages point here.

- **MUST** count an approval only for the full head SHA it was submitted on, only if it was submitted after that head was pushed, and only if it comes from an eligible approver ([`gates.md`](gates.md#approver-independence)). The review artifact, the CI evidence and the approval name the same SHA, and that SHA is the merge head. A new head voids every approval; there is no carry-over. The code host enforces this (dismiss stale approvals on push; require approval of the most recent push), and tooling also checks each approval's `submitted_at` against the latest push event of that head. A missing timestamp or missing push evidence blocks the merge.
  *Why:* otherwise a reviewer approves diff A and diff B is merged. An approval submitted before its head existed was given on other code, even when the host shows it against the new head.
- **MUST** request a human approval only when the head's other required checks (content checks and the AI reviews) are green on that head. Approval at the head is never its own prerequisite.
  *Why:* a fix forced by a late red check makes a new head, which voids the approval and costs the approver a second read.

### Merge freshness by repo class

«Require the branch to be up to date» turns every sibling merge into a new head, and a new head voids every approval. That is right where the base can change what the diff does, and churn where it cannot. A repo's class is declared with its tier (`projects.yaml`, [`adoption`](../adoption/adoption.md)), never by the PR.

| Repo class and change | Up to date before merge | After a branch update |
|---|---|---|
| a code repo; or a change touching a [risk-floor](risk-floor-paths.md) path, in any repo | required | approval again, because the head is new. The churn is accepted: the base can change what the diff does |
| a docs or governance repo that squash-merges, for content off the floor | not required, once the precondition below holds | a branch update is not required, so the approved head H need not change. If H changes for any reason, including an update, a fresh approval is needed ([Revision approval](#revision-approval)) |

- **MUST**, before «up to date» is dropped, switch the repo's ruleset to **squash-only** merges. This changes a gate file and is approved like one. Until the ruleset shows squash-only, «up to date» stays required, and the post-merge check refuses any merge commit with more than one parent.
- **MUST** record three SHAs: **H**, recorded at approval; **B**, the main SHA taken from the atomic merge event (the merge tool's or the host's record of that merge); **M**, the squash commit, recorded after the merge. B is never inferred from M. The record is `{H, B, M, result}`.
- **MUST** check after the merge, for squash merges only: `M~1 == B`; `tree(M) == tree(merge-of(B, H))`, the expected tree computed from B and H (for example `git merge-tree --write-tree B H`); and CI green on M. A conflict, or no recorded B, fails the check. Tree equality proves that the integration result equals the reviewed change applied to B; it says nothing about a merge commit, which the precondition above refuses.
- **MUST** undo a failed check by reverting M through a PR under the same rules (approval at its head, the same checks), never by a push to main. The change returns to review.
- *Accepted cost:* a content interaction between two separately approved texts is caught after the merge, not before. The tree check proves the content is what was reviewed; it does not prove that two texts read well together.
  *Why:* on content PRs, re-approval after a branch update was the main source of approval churn, and it bought nothing the tree check does not prove.

## Review tiers by reversibility

Two review tiers per change, decided by what a mistake would cost to undo:

| Review tier | A change is in it when it touches | Review |
|---|---|---|
| **irreversible** | money or ledger code · migrations and production data · authentication, authorization and security controls · anything external-facing (messages to people outside the team, public interfaces, published content) · the risk floor | one change, one approval, at its head SHA |
| **reversible** | everything else: a revert restores the previous state | may be approved in a batch, recorded per change |

- **MUST** assign the tier by machine from the paths the diff touches, using the repo's declared path classes (risk floor plus its own additions). An author's or agent's label may raise the tier, never lower it.
  *Why:* a self-declared tier is set by the party with the most reason to set it low; a path cannot be talked down.
- **MUST** treat an unclassifiable diff (the classifier failed, a path list is missing) as irreversible and report "cannot measure".
  *Why:* a classifier that fails open sends the riskiest changes down the cheapest lane ([`gates.md`](gates.md), G2).
- **MAY** approve reversible changes in a batch, but **MUST** record the approval per change at its own head SHA. Irreversible changes **MUST NOT** be batch-approved.
  *Why:* batching saves reviewer time where a revert is cheap; a per-change record keeps each merge traceable to a decision on the code that was merged.
- **SHOULD** measure the time each change waits for approval, per tier ([`ai-engineering/agent-operations.md`](../ai-engineering/agent-operations.md#observability)).
  *Why:* heavyweight approval slows delivery without lowering the change fail rate (DORA); a tier whose queue grows is a sign to move work to automated checks, not to approve faster.

## CI is the oracle

An agent's report that tests pass is a claim. The evidence is a check-run the agent cannot edit.

- **MUST** accept only check-runs whose head SHA equals the full head SHA of the change being merged. A green run on an earlier commit, on another branch, or reported in a comment does not count.
  *Why:* a pass belongs to a commit, not to a pull request; matching on a short or stale SHA accepts tests of different code.
- **MUST** treat a required check that is missing, pending or skipped as "cannot measure", never as a pass.
  *Why:* absence of a red result is not a green result ([`gates.md`](gates.md), G1).
- **SHOULD** run required checks on the change as it will land: up to date with the base branch, or through a merge queue that tests the change on top of the latest base and the changes ahead of it. Where «up to date» may be dropped is set by [merge freshness by repo class](#merge-freshness-by-repo-class).
  *Why:* two changes that pass alone can fail together.
- **MUST** show fail-first evidence for every bug fix (its test fails before the fix and passes after) and for new behaviour on the irreversible tier; **SHOULD** elsewhere. CI runs the new or changed test files against the **base source** and expects red, then against the head and expects green; both are check-runs on the full SHAs. A claim written only in the review is not evidence; on the reversible tier, until CI runs it, the output of the same test command on both SHAs is. The base run is classified by what failed, test by test (table below). A collection or import error must not mask other tests: every other new or changed test still has to show red on B and green on H.
  *Why:* a test that was never red has not been shown to detect the defect it claims to cover, and a red caused by a broken setup proves nothing about the defect.

  | Base result | Meaning | Blocks |
  |---|---|---|
  | the test runs and an assertion fails as expected | fail-first shown | no |
  | the test passes on the base | fail-first not shown | yes where the MUST applies; flagged elsewhere |
  | import failure of a module the change adds | decided **per test**: allowed only for a test whose base failure, in the CI log, is an import of a module whose path is absent at B and present at H. That test gets the label `fail-first N/A: new module` with the path; it never counts as fail-first evidence (a bug fix still needs one test that was red), and the reviewer checks that the module is new and the head run is green. Any other case falls to the next row, and the MUST applies ([`standards/testing.md`](../standards/testing.md#agents-and-tests)) | not by itself |
  | any other import, build, fixture or infrastructure error | cannot measure (exit `1`) | yes where the MUST applies; flagged elsewhere |

- **MUST** flag, by machine, a diff that touches test files and lowers the number of collected tests or adds skip, expected-failure or focus markers. The change then needs an independent review and a written reason ([`standards/testing.md`](../standards/testing.md#agents-and-tests)).
  *Why:* agents optimise for a passing run; removing the test that fails is the cheapest way to get one.

## Review goal and metrics

The goal of review is to **minimise the human time spent per change without raising reverts or incidents**. A rule that adds human time must show it lowers one of the guardrails; a rule that removes human time must show the guardrails did not rise.

| Kind | Metric | Read as |
|---|---|---|
| cost | human approvals per change (median, p95) | per review level, below |
| cost | human review comments per change | per review level |
| cost | time a change waits on a person (first request to last approval) | per review level ([`agent-operations.md`](../ai-engineering/agent-operations.md#observability)) |
| guardrail | revert rate: merged changes reverted or rolled back within 14 days | per review level |
| guardrail | incident rate: incidents attributed to a merged change | per review level |

- **SHOULD** record each approval, its reviewer identity and its head SHA by machine, so the cost metrics come from the code host, not from memory.
- **MUST** read a cost drop next to the guardrails for the same period. Fewer approvals with more reverts is not an improvement.

## Human approvals by change level

The level belongs to the **change**, never to its author: an agent's change and a senior engineer's change on the same paths get the same level. The levels refine the two review tiers above; they are not a second taxonomy. Map them onto whatever classification the repo already uses, and never below what its service tier requires ([`tiers.md`](tiers.md)).

These approvals are **merge authorization** only. Production authorization is a separate control point with its own checks, and a merge approval does not grant it ([`tiers.md`](tiers.md#merge-and-production-authorization)).

| Level | Review tier | The change is | Human approvals at merge |
|---|---|---|---|
| **Low** | reversible | docs; internal-only code; additive code behind a flag whose flip is itself a reviewed change | 0, once a security check from the repo's declared set (at least the secret scan, plus SAST where the language has one) and the repo's other declared checks are all green on the head SHA. A missing secret scan, a missing SAST where the language has one, or a missing declared set is cannot measure (exit `1`) |
| **Medium** | reversible | any other reversible change, including additive code behind a flag that can be flipped without review | 0 humans + a cross-vendor review bound to the head SHA, produced by trusted CI (check presence and SHA binding `MACHINE`, absent or skipped blocks; verdict `REVIEW` under the [Rule Contract](rule-contract.md), never `MACHINE`); 1 human until activated, see below |
| **High** | irreversible | anything in the irreversible tier | 2; where the organisation has only one independent human (neither the author nor the operator): that human + a blocking security check + a review by a model from another model family, recorded as an exception on the change. For this case the cross-family evidence (the resolved family recorded by CI in the check-run) is **required, not advisory**: missing ⇒ the merge blocks. With no independent human, the change merges only under a valid [recorded independence exception](risk-floor-paths.md#recorded-independence-exception) whose scope covers it; otherwise it fails closed and does not merge. The blocking security check applies in every case |

- **Activation condition for Medium = 0 humans.** It stays off in a repository until the code host enforces it, its negative tests have passed, and the result is recorded for that repository: the review cannot be produced or spoofed by the change; a skipped, neutral or errored review does not satisfy it; a risk-floor change still needs a human code owner; a verdict other than pass (blocking findings, `insufficient_evidence`, or an error) blocks the merge, and the author or the merging agent may not override it. Only a new head with a new review clears it, or a human approval at that head (the change then counts as human-approved). Until then Medium keeps 1 human approval. Low, and High with the risk floor (a human code owner), are unchanged.
- **The risk floor keeps a human code owner, in three classes.** The *technical floor* (authentication, authorization, tenant isolation, secrets, migrations and destructive SQL, deploy, environment, and other CI definitions), the *money floor* (money paths), and the *gate files*: the files that decide what a check refuses, who may approve or which exceptions hold (CI definitions that approve, scan for secrets or decide whether a change may merge; hooks and policy; the change classifier; the merge tool; the approvers and exceptions lists; the pinned version of a shared gate set; branch rules on the code host; files that instruct agents). SEF fixes that each class needs a human code owner who is not the author; which people sit in each class is declared by the active governance decision and generated into the repo's code-owner file, never written here or by hand ([`risk-floor-paths.md`](risk-floor-paths.md)). A change needs an approval for every class it touches; one person may cover several classes only where the governance decision names them in each. A file can be in more than one class. Owners, approvers, exceptions and the rules that classify a change are read from the base branch, never from the change, so a change cannot lower its own level or widen its own approval. A list of approvers widened for ordinary code never widens who approves gate files.
  *Why:* a review is only a control if the change cannot write it and its absence blocks the merge; a model's verdict is judgment, so it never stands alone on the risk floor.
- **Model family.** Where a review must come from another vendor or model, independence is judged by model family: the model behind any alias, router or reseller. Two aliases of one family are one reviewer. With no reviewer from another family, the change stays pending; its level is never lowered to fit.
- **MUST** start strict and loosen a level only with measured evidence from the metrics above (a period of baseline numbers, the guardrails flat). Loosening is a recorded decision.
- **MUST NOT** count an agent's approval as a human approval, whatever account it uses ([`gates.md`](gates.md#approver-independence)).
- Approvals bind to the head as stated in [Revision approval](#revision-approval): a new head needs a new approval, and nothing carries over. A branch update in a docs or governance repo is handled by [merge freshness by repo class](#merge-freshness-by-repo-class).

### Content changes

Policy, SOP and register text: a word can change who may do what, so such text is not «docs» in the Low row above.

- **MUST** compute the class **server-side** from the diff. **Mechanical** means the machine proves the diff is whitespace, links, renames or formatting only, and that the text means the same; anything it cannot prove is content. In policy, SOP and register files a changed link, rename or whitespace counts as content unless the machine proves it semantically equivalent.
- **MUST** give content one review by a **different role**: a reviewer who is not the author, not the author's operator, and not a session sharing the author's context, working in a fresh context ([`context-and-hats.md`](../ai-engineering/context-and-hats.md) «Reviewer = fresh context»).
- **MUST** treat text that grants approval or authorization as High; the risk floor applies.
- The author may raise the class, never lower it.
  *Why:* an author-declared «mechanical» edit is set by the party with the most reason to set it low, and a rule rewritten in prose changes behaviour as surely as code.

## Converging a review

A review that never ends spends the time the levels were meant to save.

- **MUST** label every finding **Important** (blocks merge: a defect, a security issue, a broken contract), **Nit** (style, naming, optional) or **Pre-existing** (present on the base; not attributed to the change, tracked separately). Only Important blocks.
- **MUST** close every review thread with a reason: fixed (with the commit), disputed (with the argument), intentional, or out of scope (with a tracking link).
- **MUST NOT** repeat a finding already posted on the change. Name the **class** of the bug when it can recur elsewhere, so the fix covers the class, not one line.
- **SHOULD** review only the new diff after round 2.
- **MUST** stop after 3 rounds with Important findings still open and reconsider the approach (split, redesign, or close), rather than start round 4.

## Evaluating the AI reviewer

An AI reviewer is a measured instrument, not a trusted one.

- **SHOULD** turn every revert and incident into an evaluation case: the change that caused it, and the finding a reviewer should have raised.
- **MUST** re-score the reviewer against the evaluation set whenever its prompts, tools or model change, and compare with the previous score before switching.
- **SHOULD** measure noise by the author's response to each finding (fixed / disputed / intentional / dismissed), and by running the reviewer on known-clean changes, where every Important finding is a false positive.

## Circuit breaker

An extension beyond the source below, which lists automatic tightening as not yet built there.

- **SHOULD** raise the level automatically (more approvals, or Low → Medium) when the revert or incident rate of a level rises above a declared threshold over a declared window, and lower it back only when the rate has recovered for the same window.
- The threshold, window and current state are visible to everyone who merges; a change of state is recorded like any other decision.

## Checklist

- [ ] The review level comes from the change's paths, not from the author.
- [ ] Human approvals match the level; no agent approval counted as human.
- [ ] Every approval is on the current full head SHA and was submitted after that head was pushed; nothing is carried over ([Revision approval](#revision-approval)).
- [ ] Findings are labelled Important / Nit / Pre-existing; only Important blocks; every thread closed with a reason.
- [ ] At most 3 rounds; after round 2 only the new diff is reviewed.
- [ ] Approvals per change, wait time, revert rate and incident rate are recorded per level.
- [ ] Reverts and incidents feed the reviewer's evaluation set; the reviewer is re-scored on every prompt, tool or model change.

## Candidate rules

Each enters at `ADVISORY` through [`practices/lessons-to-rules.md`](../practices/lessons-to-rules.md).

| Candidate | Command idea |
|---|---|
| review tier from paths | classify the diff's paths against the declared path classes; unknown ⇒ irreversible, exit `1` |
| approval on head | the latest approval by an eligible approver was given on the current full head SHA, and its `submitted_at` is after that head was pushed |
| check on head | every required check-run for the full head SHA is `success`; missing or pending ⇒ exit `1` |
| fail-first | run the changed test files against the base source (expect an assertion red) and on head (expect green); classify the base result as in [CI is the oracle](#ci-is-the-oracle) |
| test count | collected tests on head ≥ on base, and no new skip or focus markers, unless the change carries an independent review |
| review level | Low / Medium / High from paths; human approvals on the head SHA ≥ the level's count |
| review metrics | approvals, comments and wait time per change, revert and incident rate, per level |
| open thread | no unresolved Important finding on the head SHA |
| circuit breaker | revert or incident rate above threshold for the window ⇒ level raised |

## Sources

Current practice, each opened on the date shown:

- GitHub Docs — Available rules for rulesets (dismiss stale approvals when new commits are pushed; require approval of the most recent reviewable push; required status checks pass on the commits being merged, strict mode up to date with base) — <https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets> (accessed 2026-10-08)
- GitHub Docs — Managing a merge queue (required checks pass when applied to the latest target branch and the changes ahead in the queue) — <https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue> (accessed 2026-10-08)
- GitHub Docs — REST API, check runs (list check runs for a commit ref) — <https://docs.github.com/en/rest/checks/runs> (accessed 2026-10-08)
- Addy Osmani, Morgan Westlee Lunt, Qing Wang — Solving code review at Anthropic, claude.dev blog, 2026-10-15 (review goal and metrics, risk-based approval counts, convergence and finding labels, reviewer evaluation; lists automatic tightening as not yet built) — cited from a reviewed summary on 2026-10-17
- DORA — Streamlining change approval (no evidence that formal external review lowers change fail rates; peer review in the development platform; automated checks) — <https://dora.dev/capabilities/streamlining-change-approval/> (accessed 2026-10-08)

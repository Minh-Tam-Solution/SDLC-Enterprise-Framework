# SDLC Enterprise Framework — CHANGELOG

**Framework**: SDLC Enterprise Framework 7.1.2-alpha
**Last Updated**: October 21, 2026 (v6.x and earlier history moved to archive)
**Status**: ACTIVE
**Owner**: @dttai71
**Consumer**: adopters choosing or pinning a release; maintainers writing release notes
**Review by**: 2026-12-26

Full version history for v6.5.0 and earlier lives in
[`archive/v6/CHANGELOG-v6.md`](archive/v6/CHANGELOG-v6.md), unmodified. This keeps the live
tree small; it does not hide anything — the repository is public, so the archive folder and git
history remain readable.

## Unreleased

- EXPERIMENT ended: EGM S1 (spec review mode in `sdlc-cross-review`) and S2 (advisory rule DOC-3, `scripts/check-doc-cites.sh`) are **dropped**: not exercised by their 2026-12-01 review date, no evidence of value (no repo registered DOC-3, no PR used spec review mode). Removed: the experiment file, the skill section, the DOC-3 rule row, the script and their pointers in `controls/gates.md`, `scripts/README.md`, `ai-engineering/context-and-hats.md`, `standards/documentation.md`; `controls/experiments-register.md` logs the decision. The text stays in git history at `0d4abdb`. Adopter impact: the `sdlc-cross-review` skill loses its spec review section; no adopter registered DOC-3.

- Engineering authorization contract, follow-up: activation of Medium = 0 humans also needs the enforcement result recorded per repository; the risk floor's two human-owner classes (technical; money and policy) are named generically in the contract, with no person. `tiers.md` (cross-vendor review) and `ai-engineering/context-and-hats.md` (AI review is evidence) now point to the contract instead of restating the verdict and blocking rules. Adopter impact: none; no script or rule row changes.

- `controls/rule-contract.md` §2: one line states that a `REVIEW` check flags by default, but blocks where the engineering authorization contract binds it to merge (the activated Medium-level cross-vendor review); presence and SHA binding stay `MACHINE`. This removes a reading conflict between §2 («flags, does not block») and the contract. Adopter impact: none until a repository activates Medium = 0 humans; no script or rule row changes.

- Engineering authorization contract, stated once in `controls/review-and-ci-evidence.md`; `tiers.md`, `risk-floor-paths.md`, `standards/testing.md` (new "Prove Before Claim": claim states, evidence by change type, `insufficient_evidence`) and `standards/collaboration.md` (new "Escalation") point to it. The Medium change level moves from 1 human to 0 humans plus a cross-vendor review bound to the head SHA, produced by trusted CI (check presence and SHA binding `MACHINE`, verdict `REVIEW`), **only in a repository where the code host enforces it and its negative tests have passed**; until then Medium keeps 1 human. Low and High (a human code owner on the risk floor) are unchanged. Adopter impact: none until a repository activates the Medium row; no script or rule row changes (`controls/rule-contract.md` untouched).

- Merge authorization and production authorization are two control points, stated once in `controls/tiers.md` ("Merge and production authorization"); `controls/review-and-ci-evidence.md` points to it. This removes a disagreement: the ENTERPRISE row said a risk-floor diff "merges freely", while the change-level table asks for High approvals at merge. Adopter impact: a risk-floor diff in an ENTERPRISE repo now needs its change-level approvals at merge as well as the approved tag at deploy; a merge approval never counts as production authorization, and the same human is not asked twice for the same SHA and scope. No script or rule row changes.

- Rule DOC-1 (doc count, ADVISORY, deadline 2026-10-25) removed from the rule register. It was past its deadline with a count above zero, so `check-rules.sh --block` (C21-4) was red on main. Since 2026-09-26 it has had no hard ceiling: the count was a smell nobody acted on. `check-doc-count.sh` stays as a tool. Source: the CEO, 03/11/2026, choice box in the @ceo SCB session (the options were written by @ceo SCB): «B: xoá dòng DOC-1».
- EXPERIMENT (`controls/experiment-egm-spec-review-and-drift.md`): spec review mode in `sdlc-cross-review` (S1) and advisory rule DOC-3 `scripts/check-doc-cites.sh` (S2), from a study of google/elephant-goldfish-model. Adopter impact: none unless a repo registers DOC-3; nothing blocks.
- SEF 7.2 PR3 (revision approval, Tier 2): `controls/review-and-ci-evidence.md` gains one «Revision approval» rule (an approval counts only on the full head SHA it was submitted on, submitted after that head was pushed, by an eligible approver; a new head voids every approval; no carry-over), replacing three statements that disagreed (the byte-identical carry-over is deleted). New «Merge freshness by repo class»: code repos and any risk-floor change keep «up to date»; a docs or governance repo that squash-merges may drop it for off-floor content, only after its ruleset is squash-only, with the post-merge checks `M~1 == B` and `tree(M) == tree(merge-of(B, H))`, CI on M, and a revert PR on failure. Fail-first runs the changed tests against the base source in CI, with the base result classified (`fail-first N/A: new module` is a label, never evidence). Low needs a declared, non-empty check set. `tiers.md` autonomy cells point to the change-level contract, and scope authorization is separated from revision approval (also in `standards/collaboration.md`). Adopter impact: an approval carried over after a rebase no longer counts, and an approval without push-event evidence for its head blocks; STANDARD and PROFESSIONAL merges need the change level's approvals (Medium keeps 1 human until activated); fail-first evidence in a review comment alone no longer satisfies the irreversible tier, and `N/A: new module` is decided per test, needs CI evidence of an import of a module absent on the base, and never excuses the other changed tests; a Low merge needs a security check from the repo's declared set (at least the secret scan, plus SAST where the language has one) and the repo's other declared checks green on the head; a docs repo may drop «up to date» only after its ruleset is squash-only, must record H, B and M and run the post-merge checks, and must undo a failed check by a revert PR, never a push to main. No script or rule row changes.

## v7.1.2-alpha — 2026-10-21

v7.1.1-alpha was released in-tree on 2026-10-08 (#64, `fdb4f28`) but never tagged. v7.1.2-alpha
supersedes it as the first tag after `v7.1.0-alpha`; the v7.1.1-alpha section below stays as
written. Adopters pinning from `v7.1.0-alpha` get everything in both sections.

- #64 — release of v7.1.1-alpha in-tree (README release line, CHANGELOG section). Adopter impact: none beyond the v7.1.1-alpha entries below.
- #65 — review goal, approvals by change level, convergence, AI-reviewer evaluation, circuit breaker in `controls/review-and-ci-evidence.md`. Adopter impact: guidance and candidate rules only; nothing enters the register, no gate changes.
- #66 — stable AC ids `AC-<spec>-<n>` in the SPEC template, tests cite the AC id, advisory G1 missed-flows list in `sdlc-gate-check`. Adopter impact: new SPECs get an AC id column; no mandatory RTM, no minimum AC count, no new gate.

| Change | Detail |
|---|---|
| Review method | `controls/review-and-ci-evidence.md` gains: review goal (minimise human time per change without raising reverts or incidents) and its metrics; human approvals by change level (Low 0 / Medium 1 / High 2, mapped onto the existing reversible/irreversible tiers, set by the change not the author, start strict and loosen only on evidence, agent approval never counts as human, approval carries over only for a byte-identical diff with a clean merge tree); convergence (Important / Nit / Pre-existing, only Important blocks, every thread closed with a reason, no repeated findings, at most 3 rounds); reverts and incidents as the AI reviewer's evaluation set; a circuit breaker that raises the level when revert or incident rates rise (an extension). Source: "Solving code review at Anthropic", claude.dev, 2026-10-15. Guidance and candidate rules only; nothing enters the register |
| Acceptance-criteria ids | `templates/project/SPEC-template.md` gains an AC id column (`AC-<spec>-<n>`, never renumbered, retired ids kept); `standards/testing.md`: a test cites the AC id it covers; `skills/sdlc-gate-check/SKILL.md`: an advisory list of commonly missed flows for stage gate G1. No mandatory RTM, no minimum AC count, no new ID scheme. Pattern adapted from OpenBA-Kit (MIT), own text |

## v7.1.1-alpha — 2026-10-08

| Change | Detail |
|---|---|
| Pinning sentence made canonical | `adoption/adoption.md` § Policy repo pattern: "Humans select a reviewed release tag; automation records and enforces the resolved full commit SHA." Policy-repo files reference it instead of writing a second pinning rule. Wording only; no rule or gate changed |
| Review and CI evidence | new `controls/review-and-ci-evidence.md`: review tier by reversibility, assigned by machine from paths (money or ledger, migrations and production data, auth and security, external-facing ⇒ irreversible; unclassifiable ⇒ irreversible), never self-declared; approval bound to the exact head SHA; batch approval only for the reversible tier, recorded per change at its SHA. CI as the oracle: only check-runs on the full head SHA count, missing or pending is "cannot measure", fail-first evidence, a test-touching diff must not lower the test count or add skips without independent review. Candidate rules only; nothing enters the register |
| Agent operations | new `ai-engineering/agent-operations.md`: agent identity (own least-privilege identity, short-lived tokens, agent-only branches, server-side enforcement, a block means stop and report), parallelism (parallel reads, one writer per task, claim before work, one worktree each, no shared stash), secrets (machine masking, count-and-location detectors, rotate first, no lethal trifecta), observability (sent vs received, fail closed on missing config, merged ≠ deployed ≠ used, approval wait time), minimal context files (one study's finding labelled as such; incident-paid rules keep a pointer), transfer loop with measurable step-back criteria and a monthly review. Public sources opened 2026-10-08. Guidance only |
| New rule DEC-1 (ADVISORY, PRODUCT_CI) | `ai-engineering/context-and-hats.md` § Decisions code consumes: a model judgment that code consumes is a closed enum with `insufficient_evidence` as a choosable option, never prose, never a yes/no gate, never MACHINE, and may only raise scrutiny. `scripts/check-decision-contract.py` checks `*.decision.json` declarations for the mandatory empty-state acceptance case and a positive control; `--run` runs them. Sample `scripts/fixtures/pr-risk.decision.json`. Nothing passed before fails: the row counts, it does not block |

## Version 7.1.0-alpha — 2026-09-28 (65 commits since `v7.0.0-alpha`: four engineering standards, agent-identity and vendor-radar guidance, spec/sprint/decision harvest, SECRET-1 and MIG-1)

MINOR: every renamed script, workflow and file keeps the old name working with a deprecation
notice until 2026-12-31 (`Deprecate in a MINOR, remove in a later MAJOR`,
[`policies/artifact-lifecycle.md`](policies/artifact-lifecycle.md)). The two rules that entered
directly at MACHINE (SECRET-1, DOC-2) both measured **0** on landing — nothing that passed before
now fails — and each cites its `rule-contract.md` § Entering-at-MACHINE exception (irreversible
harm; same-rule replacement). No item in this range meets the MAJOR bar ("a rule's meaning changes
so that a repo which passed now fails").

| Change | Detail |
|---|---|
| Script | `scripts/check-rules-v7.sh` → `scripts/check-rules.sh`; label `gate=check-rules` |
| Workflows | `v7-gate.yml` → `version-declared.yml` · `v7-rules-gate.yml` → `rules.yml` · `v7-gates-product.yml` → `product-gates.yml` (reusable; callers pinned to a SHA keep working, re-pins use the new file name) |
| Rule-table heading | `## Rules v7` → `## Rule register`. The old heading, and the older Vietnamese one, are still read with a deprecation notice until 2026-12-31. Not `## Rules`: the deadline gate scans every `.md`, and `MIGRATION-MAP.md` already has a `## Rules` section |
| Policy-repo file | `rules-v7.md` → `rules.md` (old name read until 2026-12-31) |
| Titles | old file numbers and "v7" removed from H1 titles and from three headings (headings are link anchors) |
| New rule NAME-1 (ADVISORY) | `scripts/rule-no-version-in-names.sh` counts version numbers in live file and folder names and in Markdown headings; first count 3, all in `DEPRECATION-POLICY.md` |
| New rule DOC-2 (MACHINE) | `scripts/check-doc-ownership.sh`: every live doc names an **Owner**, a **Consumer** and a **Review by** date that has not passed. All 19 live docs filled in; count 0 on landing. Entered at MACHINE by a recorded exception (CEO, 2026-09-26): it replaces a gate that already blocked, so there is no gap; the exception is written into `practices/lessons-to-rules.md` |
| Doc count no longer blocks | DOC-1 keeps the >40 warning; the >60 hard ceiling is removed. `count=` now reports docs over the threshold (was the total, which the deadline gate would have read as 19 violations on 2026-10-25) |
| New `policies/` | `policies/artifact-lifecycle.md` replaces `DEPRECATION-POLICY.md` (v6.3, still marked ACTIVE; now archived): status decided by validity and a successor, not by age or version; statuses, transitions, deletion only for harmful content, archive payload never edited |
| Archive navigation | `archive/README.md` and `archive/INDEX.md` are living navigation and were corrected (`10-Archive`, `v7/`, "≤30 docs", removed shims); every other file in `archive/` stays byte-identical |
| Lifecycle | a product covers the ten questions in proportion to risk; a change revisits only the questions it affects; evidence (README, issue, ADR, PR, CI run, deploy record) rather than a document per stage; one line states a "no" |
| Contradiction removed | "archived documents gain a header" (standards) contradicted "archive is not edited"; archived files are now never edited, successors live in `MIGRATION-MAP.md` |
| CONTRIBUTING | 7-pillar review criteria, `CONTENT-MAP.md` and pillar scopes replaced by the folder-per-kind taxonomy; DCO stated as it is (external contributors; not checked by CI) |
| SECURITY | supported versions 7.x; release tags stated as annotated, not GPG-signed (the earlier "signed" claim was not true); normative folders updated |
| CHANGELOG header | company name and role titles removed (vendor-neutral public repo) |
| Four engineering standards | `standards/testing.md`, `standards/security.md`, `standards/change-and-deployment.md`, `standards/observability.md` — harvested from 45 archived sources (one `MIGRATION-MAP.md` row each) plus current practice with public sources (NIST, OWASP, OpenSSF, SLSA, DORA, SRE literature, OpenTelemetry). Each lists candidate rules for the ladder |
| Zero-mock replaced | "no test doubles, ever" becomes: prefer real code; fakes verified against the real thing; risk-floor behaviour always through real code; "temporary" doubles expire |
| Stage 07 from STANDARD | operating a service with real users now requires the stage-07 minimum (uptime check, error logs someone reads); it was optional for STANDARD |
| Auto-rollback signal | automatic rollback reads the new release's own liveness and readiness, not shared dependencies — a database blip no longer rolls back good code |
| Delivery numbers | the deploy log feeds five numbers, adding deployment frequency, recovery time and rework rate (`planned` / `unplanned(<incident>)`) |
| Rule SECRET-1 (MACHINE) | `scripts/rule-no-new-secrets.sh`: blocks secret-shaped values in lines a change adds (private keys and issuer-prefixed credential formats); old findings are dated debt in `.secret-allowlist`; `--all` reports the tree. Tree count on landing: 0 (positive control planted). Second recorded exception to the ladder: irreversible harm, narrow scope |
| Rule MIG-1 (ADVISORY, PRODUCT_CI) | `scripts/check-migration-class.sh`: classifies migrations expand/contract from their statements (SQL and migration-framework calls); an expand label on a contract migration is counted, `--enforce` turns it red. Tried on eight real migrations from an adopting repo: the three cited in the burn case are classified contract; five recent ones also contract (conservative) — the noise the ADVISORY step measures |
| Rollback rule | deploy log `migration` is `none`, `expand` or `contract` as classified by the machine; automatic rollback after `none` or `expand` only |
| Risk floor | `.github/workflows/` added: CI definitions hold the pipeline's credentials and run the gates themselves. A consumer that counts the floor names now reads 9 |
| CI | the rules workflow fetches full history so SECRET-1 can diff against the merge-base |
| MIG-1: per operation, and decides nothing yet | classification is per operation **and its arguments** (Python migrations read with the Python parser, upgrade path only; SQL per statement and per `ALTER TABLE` action): a column added NOT NULL without a default, any added constraint, foreign key or unique index is contract; inserted rows are unknown; unrecognised is unknown, never expand. While MIG-1 is ADVISORY, **any deploy with a migration follows the human runbook**; automatic rollback only with no migration. Red cases for the two reproduced false-expands (a foreign key added in SQL; an Alembic file mixing a nullable and a required column) and for Django required fields and column-level foreign keys. On 60 real migrations from four adopting repos: 32 contract, 20 unknown, 8 expand — each of the 8 read by hand and correct after one fix (a column-level foreign key) |
| SECRET-1: exemptions harder than violations | `.secret-allowlist` is read from the base commit (an exemption added with the secret does not count); an entry missing owner or reason, expiring beyond 90 days, or already expired makes the gate **red** — on base or in the change — so no far-dated entry waits to become valid; false positives only; the file is on the risk floor. Scope stated: the row protects this repo; adopters register the command at PRODUCT_CI |
| Exception contract | `controls/rule-contract.md` § Entering at MACHINE directly: (a) a **same-rule** replacement (same invariant, equal or narrower scope, fail-closed no weaker), or (b) irreversible harm with six conditions. DOC-2 is recorded as a one-time exception, not a precedent |
| Header schema | five required fields — SDLC Framework Version, Status, Owner, Consumer, Review by; `Version` optional; no `Last updated`. DOC-2 now checks Status, ignores example headers inside code blocks, and the live docs carry Status; `ARCHIVED` is not a live status |
| Softened | testing: red-before-green evidence instead of commit order; deleting or weakening a test needs independent review and a reason (not a ban); the retry limit moved to agent policy (`ai-engineering/context-and-hats.md`). Change: no board / windows / freezes is the default with a written exception; "backup first" became "prove recoverability" |
| README | "target ≤30 docs" and "gates start ADVISORY" corrected to match DOC-2 and the exception contract |
| Core methodology | `core/systems-thinking.md` (four levels below an event, contributing factors not a root cause, leverage order, measures get gamed, Cynefin, the ironies of automation) and `core/design-thinking.md` (deciding what to build is the bottleneck, evidence by strength, riskiest assumptions, test with real users) — both lenses, ADVISORY. Ship-useful folded into `core/constitution.md` § Demand before surface. 13 new MIGRATION-MAP rows; 16 external sources re-opened and title-checked |
| Standards batch 3 | `standards/documentation.md` § One home per fact (one authoritative home, derived files generated and diffed, state written once, one writer per fenced section; zone and authority machinery retired); `standards/integration-and-data.md` (the contract is the source, additive-only compatibility, tolerant readers, one owning system per data set, outbox, idempotent consumers); `standards/collaboration.md` (hand-over finished when the receiver confirms, four task endings `DONE` · `DONE_WITH_CONCERNS` · `BLOCKED` · `NEEDS_DECISION`, decision records with a source, roles for one to a few people); `standards/security.md` § Data classes and model access (`public` · `internal` · `confidential` · `restricted` · `no-ai`, separate from model quality). 12 new MIGRATION-MAP rows, 3 rows extended; 22 external sources opened and re-opened. Candidate rules only; nothing enters the rule register |
| Migration map split | `MIGRATION-MAP.md` stays the entry point (rules, outcome vocabulary, path map, index, unreviewed-source check); its 80 harvest rows moved unchanged, except link paths, into `migration-map/core.md` · `controls-and-policies.md` · `standards.md` · `templates.md`, filed by the folder of each row's first live successor. The entry point was at 147 of 150 lines |
| Five-user rule scoped | `core/design-thinking.md`: "about five users per round" is a heuristic for formative usability tests with comparable users, not a sampling rule; measuring needs about twenty |
| Harvest batch 4 | Plan before code in `ai-engineering/context-and-hats.md` (risk triggers a plan, not size; a person settles the plan on the risk floor; an independent reviewer checks the diff against it); the person who runs an agent answers for it in `standards/collaboration.md`; tools built by people who do not write code in `standards/security.md` (control follows what the tool touches; own identity, owner and inventory); diagrams in `standards/documentation.md` (text in the repository, level, title, key, labels). Five v6 sources, five MIGRATION-MAP rows, new `migration-map/ai-engineering.md`; 10 external sources opened. Candidate rules only |
| Skills home and rule SKILL-1 (ADVISORY) | the seven generic `sdlc-*` agent skills now have their single source in `skills/` (imported byte-for-byte from the repository that held them, then given the five header fields, a "Find SEF" that reads the checkout the skill ships in, and two citation fixes). `skills/README.md` says what they are: non-normative, the cited SEF file is the authority. `scripts/check-skill-citations.sh` counts cited SEF paths, sections and links that do not resolve in the same commit, and skill folders without a loadable `SKILL.md`; count 0 on landing, deadline 2026-10-27 |
| Harvest batch 5 | `ai-engineering/context-and-hats.md`: what earns a line in the always-loaded context file (not what the code reveals, not a linter's job), a rule the agent keeps breaking moves to a hook or check, and a new section on briefing an agent (the brief ends in a check the agent can run); v6's 60-line figure traced to its source (a convention, not a measurement). `policies/artifact-lifecycle.md` § Releases: the public interface is named, semantic versioning bumps by what a consumer can break on, "no breaking changes" is tested by the path-map check. Five `migration-map/` rows |
| Harvest batch 6 | `standards/documentation.md` § Writing a spec (new section): size follows the decision, non-goals named, a behaviour gets a Given / When / Then scenario while a limit is a number with its measurement, RFC 2119 words mean what the RFC says and only in capitals, open questions written down; the plan stays out of the spec. `templates/project/SPEC-template.md` gains out of scope, a measured-limit row and open questions. `standards/project-structure.md` § Planning files: forecast from what was finished, the goal is fixed while the list may move, every item ends in a state, few retrospective actions with an owner; new § Sources. `templates/project/current-sprint.md` adds the `carried over` state. Ten `migration-map/` rows (AI-human collaboration and its folder index, SPEC-0001/0002/0004/0005, three example specs, the sprint-planning guide). No new rule, no new document |
| Harvest batch 7 | `standards/security.md` § Agents: a tool server connected to an agent holds its own short-lived, project-scoped, revocable credential, accepts only tokens issued for it (no passthrough), and a local one runs with the user's privileges; outside contributions come from a fork. `standards/collaboration.md`: work only on one machine is not handed over. `core/lifecycle.md`: common reasons a stage gate is sent back. Four `migration-map/` rows (two case studies, two training modules; one RETIRED). Guidance only, no new rule |
| Harvest batch 8 | `standards/collaboration.md` § Decisions: what earns an ADR (structure, dependency, interface, quality attribute, construction technique; not a choice inside existing boundaries), one decision per ADR with detail in a spec, an ADR written after the change says so, review reads the diff against accepted ADRs. `controls/gates.md`: v6's "only hard enforcement works" lesson answered by gate rule G4. Eight `migration-map/` rows: training modules 01, 02, 07 and 10, the training package, two case studies and the case-study index (two RETIRED). No new rule, no new document |
| Harvest batch 9 | `practices/lessons-to-rules.md` § Vendor radar: tools that shape the workflow change under you — keeping up with them is the adoption kit's job; a tool feature enters the framework only once it is a de-facto standard (several independent vendors or an open specification, evidence cited); a claim about tool behaviour names the version it was verified on (burn case: a sub-agent model override taught as current after the tool changed; a branch read through one of two protection mechanisms); new § Sources. Contradiction resolved: the radar's monthly cadence and single owner, which the framework itself set, are removed; one line says cadence, owner and review records live in the adoption kit. Ten `migration-map/` rows: the rest of the v6 specification standard (`README.md`, `DESIGN_DECISIONS.md`, the front-matter schema, all SUPERSEDED) and seven v6 AI-tools-landscape files (three RETIRED tool profiles, the capability matrix, the trend watch, the folder and best-practices indexes). No new rule, no new document |

## Layout change — 2026-09-26 (in tag `v7.0.0-alpha`): layout by kind of document; stages, project structure, documentation standards restored

| Change | Detail |
|---|---|
| No version and no numbers in top-level paths | `v7/` split by kind of document: `core/` (constitution, lifecycle), `controls/` (rule contract, tiers, gates, risk-floor paths), `standards/` (project structure, documentation), `ai-engineering/` (context and hats), `adoption/`, `practices/` (lessons to rules). File-name numbers dropped; reading order is in the README. `templates/` → `templates/agent/` + `templates/project/`; `10-Archive/` → `archive/`. The version lives in each file's field, git tags and here |
| Restored, shortened | `core/lifecycle.md` (ten stages, stage gates G0.1–G4, exit evidence and signer by tier), `standards/project-structure.md` (`docs/00–09` as the **recommended** layout; root and planning files per tier), `standards/documentation.md` (file names, document header, separate spec and ADR front-matter schemas — issue #17, source-file header — issue #18) |
| Project templates | `templates/project/`: docs tree command, current sprint, sprint index, roadmap, ADR, spec |
| Archive rule | archived files are no longer edited; successors are recorded in `MIGRATION-MAP.md` (outcome per source: adopted, partially adopted, superseded, retired, historical only) |
| Consumers | pinned SHAs keep working; re-pins use the new paths, e.g. `controls/risk-floor-paths.md` (was `v7/risk-floor-paths.md`) |
| Shims removed early | `05-Templates-Tools/07-Scripts/kiem-luat-v7.sh` and `kiem-nghiem-phien-ban.sh` (announced for removal 2026-12-31) are removed: no CI, script or repo calls them; call `scripts/check-rules-v7.sh` and `scripts/check-version-declared.sh`. No file name outside `archive/` is in Vietnamese |

## Version 7.0.0-alpha — 2026-09-25 (second generation: v6.x archived, core rewritten)

| Change | Detail |
|---|---|
| v6.x archived | 189 live files move to `10-Archive/v6/` unmodified, with legacy notes; target ≤30 live docs |
| Core rewritten | `v7/00`–`06` + new root README: four assets, three rule classes, tiers by risk of the artefact (not team size), gate contract (exit 0/1/2 + label + selftest), adoption, lessons-to-rules |
| Doc-count gate | `scripts/check-doc-count.sh` — live docs >40 advisory, >60 blocks |
| Naming | English only; kebab-case files; verb-first scripts (`check-*`, `rule-*`); each doc ≤150 lines ([CONTRIBUTING](CONTRIBUTING.md#naming--size)) |

### Archived first (11 items — v7 archive lot 1, 2026-09-25)

Each item below was tied to a governance engine, index, or config that has since been retired
or gone stale with zero readers.

- `03-AI-GOVERNANCE/08-Governance-Decision-Matrix.md` → `10-Archive/by-topic/ai-governance-v7-retired/` — described a retired governance engine; routed on the now-dropped Vibecoding Index, which conflicted with SPEC-0001's own definition.
- `03-AI-GOVERNANCE/09-Governance-Metrics.md` → same — KPIs on the same retired engine's state machine; none of its ~60 figures ship with a reproducible command.
- `03-AI-GOVERNANCE/14-AGENTIC-MATURITY-MODEL.md` → same — L0–L3 ladder scores manual artifact creation that mainstream AI CLIs now provide natively, and its L1–L3 labels now collide with v7's own orchestration-tier naming.
- `03-AI-GOVERNANCE/17-AGENTIC-OS-PATTERNS.md` → same — validation record for patterns "verified" by a reference platform that is now retired (0 requests in 33 days).
- `03-AI-GOVERNANCE/18-LLM-MODEL-STRATEGY.md` → same — 2 of 3 listed fallback models don't exist on the current host; cascade is now implemented at the gateway layer, not in this doc.
- `03-AI-GOVERNANCE/19-FEDERATED-PLATFORM-STANDARD.md` → same — 2 of the 4 named platforms are retired and a third closed its SDLC lane.
- `03-AI-GOVERNANCE/20-EVIDENCE-INTEGRATION-STANDARD.md` → same — API contract of a retired product (no running container); v7 evidence is git + CI logs only.
- `02-Core-Methodology/Governance-Compliance/gates.yaml` → same — frozen at 6.2.0 for 7 months, 0 scripts in this repo's `git log` history ever read it.
- `02-Core-Methodology/Governance-Compliance/anti-vibecoding.yaml` → same — same staleness as `gates.yaml`; replaced by `.github/workflows/v7-rules-gate.yml` + `scripts/check-rules-v7.sh`.
- `05-Templates-Tools/07-Scripts/compliance_sdlc_scanner.py` → `10-Archive/scripts/` — fails on every execution path (crash with no arguments; wrong filename with arguments); no CI or script calls it.
- `05-Templates-Tools/07-Scripts/migrate-legacy-to-archive.sh` → same — targets the `{stage}/99-Legacy/` scheme this repo's own `10-Archive/README.md` retired 2026-04-28.

### Added (archive lot 1)

- `03-AI-GOVERNANCE/risk-floor-paths.md` — generic, tool-agnostic risk-floor path list (`migrations/`, `auth/`, `tenant/`, `permissions/`, `billing/`, `payment/`, `infra/`, `secrets/`), extracted from `08-Governance-Decision-Matrix.md`'s Risk Classification table before that file was archived.

### v7 follow-ups (archive lot 2, 2026-09-26)

| Change | Detail |
|---|---|
| Risk floor live again | `risk-floor-paths.md` → `v7/risk-floor-paths.md`, linked from `v7/02` and `v7/05` |
| Archive lot 2 | the four v6.3.1 Python tools (`check_doc_headers.py`, `compliance_sdlc_validator.py`, `compliance_design_thinking_validator.py`, `quickstart_solo_setup.py`) → `10-Archive/v6/scripts/`; no v7 gate or CI ran them, two named internal products |
| Rule C21-5 | `check-version-declared.sh` is a Rules v7 row, `ADVISORY`, `deadline=2026-10-09`; it prints `count=<undeclared>` before its label |
| Approver independence | `check-pr-approver.sh` reads `bot:<login> operated_by=<human>` lines; an approval by the author's operator does not count; a listed bot with no operator ⇒ `1` |
| Website | the v6 site stays at its last deployment; v7 adds no site |

---


# Current sprint

**SDLC Framework Version**: 7.0.0
**Status**: ACTIVE
**Owner**: <role or handle>
**Consumer**: <who reads it, and when>
**Review by**: YYYY-MM-DD

## Sprint <N> — <goal in one sentence>

- Dates: YYYY-MM-DD → YYYY-MM-DD
- Tier: <LITE | STANDARD | PROFESSIONAL | ENTERPRISE>

## Committed

| ID | Item | P | Floor | Files | Proof | Issue | Stage | Owner | State |
|---|---|---|---|---|---|---|---|---|---|
| T1 | <what> | [P] | no | `<path>`, `<dir>/` | `<test command or test path>` | #<n> | 04 | <handle> | todo · doing · done · carried over (reason) · dropped (reason) |

<Task line format, so an agent can pick up one row without reading the whole sprint:
`ID` unique in the table (letters, digits, an optional letter: `T1`, `R5`, `9b`) ·
`P` = `[P]` when the row is safe to run in parallel with every other `[P]` row (their Files do not overlap; a trailing `/` covers everything under it), otherwise `-` ·
`Floor` = `yes` when a listed file is on the risk floor ([`risk-floor-paths.md`](../../controls/risk-floor-paths.md)), otherwise `no` ·
`Files` = backticked paths or globs, comma-separated, or `none (<reason>)` ·
`Proof` = the test that proves the row, in backticks, or `review only (<reason>)` when no test can.
`[P]` only says the written Files do not overlap, not that the rows are independent in meaning. Source: MTS-DevKit Sprint 2 row R5 (GitHub spec-kit `tasks` pattern); checker `gates/check-task-lines.py` (MTS-DevKit #255), which reads tables whose first header cell is `ID`.>

## Stage gates this sprint

| Stage | Exit or re-open | Evidence (path, PR or check) |
|---|---|---|
| 02 | exited G2 | `docs/02-design/01-ADRs/ADR-00N-….md`, PR #<n> |

## Decisions

- <decision> — ADR-<n> or PR #<n>

## Open risks and missing evidence

- <what is not yet proven, and what would prove it>

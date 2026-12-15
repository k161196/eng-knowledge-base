# Flow N: <name>

Links back to: Solution Doc §N (https://trackkapp.atlassian.net/wiki/spaces/~/pages/44630027)

## 1. Scope
What changes, what doesn't. File:line of every touched function.

## 2. API Contract
- Joi schema = single source of truth (strict: every field `.required()` or explicitly `.optional()`, no `.unknown(true)`)
- TS request/response types generated FROM the Joi schema (`joi-to-typescript` or equivalent) — never hand-duplicated
- OpenAPI spec generated from the same Joi schema — CI diff-checks it against the last committed spec so a contract change can't land silently
- Table: field | type | required | source (client/derived) | validation rule
- Every error variant: HTTP status + error code + when it fires

## 3. State/Data changes
DB migration diff, new/changed columns, enum changes.

## 4. Test Cases (plain-text table)
| ID | Scenario | Input | Expected | Type (unit/property/mutation/integration/live/formal) |
Each row maps 1:1 to a test below.

## 5. Test Files
Runnable files matching table IDs (`flowN.TC01.spec.ts`).
Coverage gate: 99% lines/branches, scoped to files touched by this flow only (diff-coverage, not repo-wide).

## 6. Property tests — fast-check
Pure-logic functions in this flow (queue math, retry/backoff, status transitions, basket-grouping) get a fast-check property test alongside the example-based unit tests. List which functions qualify; if none, say so explicitly rather than skip silently.

## 7. Mutation testing — Stryker
Run Stryker scoped to this flow's changed files. Target: mutation score ≥ threshold (set per flow, start at 80%) — line coverage alone doesn't prove the tests assert anything real.

## 8. Static analysis beyond lint
- `ts-prune` — no new dead exports introduced by this flow
- `madge --circular` — no new circular deps (relevant near scheduler/repository layering)
- `depcheck` — no new unused deps
- ESLint strict + no-comments rule, `tsconfig strict: true`, no `any`/`@ts-ignore` on touched files

## 9. Golden/snapshot tests on Symphony payloads
Freeze the exact request body this flow sends to Symphony today. Any future change to the outgoing payload must show as a deliberate snapshot diff in review, not silent drift (this is how we'd have caught the GTT field-gap earlier).

## 10. Idempotency / replay tests
For anything the scheduler can retry or Symphony can receive twice (resubmission, double-release, duplicate webhook): fast-check-generated "retry N times" / "replay same event N times" sequences, asserting no double-submission / no state corruption.

## 11. TLA+ model (only flows 2, 3, 9 — scheduler/queue state machine)
Model the state machine (QUEUED → SUBMITTING → terminal states, concurrent retry/release). Design-time check, run once per change to the state machine, not part of CI loop. N/A for flows without concurrent state.

## 12. Live verification script
Token-gen CLI (`scripts/get-test-token.ts --phone <n> --otp <code>`, OTP still supplied by human per our standing boundary) + a runner that calls the **live prod server directly — no UAT/sandbox exists**, so every live test must:
- Use Firoz's test account, minimum size (1 share / smallest lot)
- Place → inspect → cancel/reverse immediately (same pattern as the Flow 8 GTT live test)
- Be logged in this section exactly (endpoint, payload, response) so it's a repeatable, reviewable script, not a one-off manual call

## 13. Contract fuzzing against Symphony (live server only)
Same live-server constraint as §12 — no sandbox to fuzz against safely, so fuzzing here means: a fixed, reviewed set of edge-case payloads (missing-optional-field combos, boundary values), each run once, each immediately cancelled/reversed. Not continuous/automated fuzzing — a deliberate, bounded, reviewed batch, re-run only when Symphony's contract is suspected to have changed.

## 14. Verification loop (order of execution)
unit → property (fast-check) → mutation (Stryker) → static analysis → golden/snapshot → idempotency/replay → integration (live script) → TLA+ (if applicable) → manual Plannotator review.
Agent runs this loop and reports pass/fail per stage before handing back; human validates the same loop's output, not raw code.

## 15. Rollout
Flag, migration order, backward-compat window.

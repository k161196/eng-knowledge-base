# Flow 2: Retry a queued order (scheduler)

Links back to: Solution Doc §2 (https://trackkapp.atlassian.net/wiki/spaces/~/pages/44630027)

Jira: **ENG-851** (story, under epic ENG-846). No branch cut yet for this flow — this is a plan-first document per current instruction, no code written or proposed.

**Branch/design note**: `main` (checked out at `ENG-847-amo-flow-1-session-resolution`) has no scheduler, no `SUBMITTING` status, and no retry logic today — Flow 1 added only `session: "AMO_BATCH_GAP"` tagging (`src/utils/marketCalendarCheck.utils.ts`) and a plain insert, `createQueuedAmoOrder` (`src/repositories/order.repositories.ts:608-666`). STG has an independently-evolved, already-tested engine (different file layout: `src/schedulers/amoOrderQueueScheduler.ts`, `src/utils/market.utils.ts`) that is **not merged** — same reasoning as Flow 1: reconciling would mean resolving real divergence, not a mechanical merge. This plan describes building the equivalent piece **fresh on `main`**, reusing STG's validated logic/shape, not its diff — and, in two places (the SUBMITTING mutex and retry-tolerance scope), deliberately improves on what STG actually ships today, because the parent Solution Doc's own text for this flow describes a stronger design than STG's current code, and that's the brief this plan is grounded against.

**Incidental finding, not part of this plan's dependency chain**: a git worktree unrelated to this ticket, `.claude/worktrees/ENG-723-mixpanel-s2s-order-rejected-cancelled` (branch `ENG-723-mixpanel-s2s-order-rejected-cancelled-stg`, inside the same `main` checkout), already contains a near-identical `src/schedulers/amoOrderQueueScheduler.ts` (137 lines) — same shape as STG's, plus one addition (a `fillOrderSegment` call after `confirmQueuedAmoOrder`, tagged `ENG-621`). Its commit message (`0a4ebbc7`) claims to "close AMO scheduler double-submit race," but the function compared does **not** show `retryQueuedOrder` calling `markAmoOrderSubmitting` before the Symphony POST — so whatever that commit actually fixed isn't visible in the one function read. Treated here as corroborating-but-unverified prior art only (independent convergence on the same overall design), not as something this plan depends on, merges, or re-reads further — it's an unrelated, uncommitted, parked branch, out of this flow's scope.

## 1. Scope

Builds the piece Flow 1 explicitly deferred: a background job that resubmits `QUEUED` AMO rows to Symphony once the broker's real AMO window opens, with a mutex against double-submission, a crash-recovery reclaim, retry tolerance wide enough to survive Symphony's own BOD-restart gap, and cache invalidation on every terminal transition.

New, to be built on `main` (nothing below exists there today — confirmed absent by direct read/grep):

- `src/schedulers/amoOrderQueueScheduler.ts` (new) — modeled on STG's file of the same name, with one structural change (§16).
- `src/repositories/order.repositories.ts` (extended) — new functions `getQueuedAmoOrders`, `reclaimStaleSubmittingAmoOrders`, `markAmoOrderSubmitting` (STG has this, but only wired to the inline path — here it must also be callable, and called, from the scheduler), `confirmQueuedAmoOrder`, `markAmoOrderSubmissionFailed`.
- `src/utils/marketCalendarCheck.utils.ts` (extended) — a `checkMarketOpenWithAmo`-equivalent function, ported from STG's `src/utils/market.utils.ts:311-378` shape but built against `main`'s own constants (`AMO_START_TIME`/`AMO_STOP_TIME`, `marketCalendarCheck.utils.ts:73-74`), since no such function exists on `main` today (confirmed absent).
- `src/index.ts` — register `startAmoOrderQueueScheduler()` inside `start()`, alongside the other 8 schedulers already started there (`src/index.ts:56-64`).

Out of scope, explicitly: Flow 4's own cache-invalidation implementation (only coordinate on the key, §17); Flow 1's confirmed `AMO_START_TIME` bug (15:40 in code vs real 15:26, owned by Flow 1); Symphony's exact EOD-start/BOD-complete times (ops-only knowledge, not in code, per Flow 1 doc §19 — this flow's retry tolerance is designed to tolerate that gap without needing to know its exact bounds, §16); any new HTTP endpoint (this flow has none — see §2).

## 2. Scheduler design (replaces "API Contract" — no HTTP entrypoint)

**Trigger**: `node-cron` (already a dependency: `package.json:76` `"node-cron": "^4.2.1"`, `package.json:17` `@types/node-cron`), `cron.schedule("*/2 * * * *", ..., { timezone: "Asia/Kolkata" })` — matches STG's cadence (`amoOrderQueueScheduler.ts:125-134`) and `main`'s existing timezone convention (every scheduler on `main`, e.g. `tokenCleanupScheduler.ts:123-125`, passes `{ timezone: 'Asia/Kolkata' }`).

**Concurrency guard — reuse `main`'s existing pattern, not STG's**: STG uses a Redis NX lock (`redisSetNxToken`/`redisDelIfOwner`, `LOCK_KEY = "cron:amo_order_queue_scheduler:lock"`, `LOCK_TTL_SECONDS = 110`, `amoOrderQueueScheduler.ts:16-17,79-83,121`). `main`'s six existing schedulers (`tokenCleanupScheduler.ts:39-42`, same shape in `vendorTokenCheckScheduler.ts`, `encryptKeyScheduler.ts`) instead guard with a PM2-instance-0 check: `if (process.env.NODE_APP_INSTANCE && process.env.NODE_APP_INSTANCE !== '0') return;`. Per the task's own instruction to reuse the idiomatic pattern already established here, this plan proposes the PM2-instance-0 guard for consistency with every other scheduler in this file family — **open question, flagged not guessed**: this only works if `main`'s production deployment actually runs under PM2 with `NODE_APP_INSTANCE` set; if it doesn't (e.g. straight Node process, or a non-PM2 orchestrator with multiple replicas), the guard is a no-op and the Redis-lock primitive (`src/utils/redis.ts:126` `redisSetNxToken`, `:137` `redisDelIfOwner` — confirmed already present on `main` too, unused today) would need to be added instead. Needs an ops/deploy-topology confirmation before implementation, not assumed.

**Observability**: wrap each run in `insertCronLog`/`updateCronLog` (`src/models/cronLog.model.ts:16,20`, Mongo `cron_logs` collection) — the pattern every other `main` scheduler already uses (`tokenCleanupScheduler.ts:56-69,115,121`) — rather than STG's plain `logger.info` calls.

**Per-tick algorithm** (STG's shape, `amoOrderQueueScheduler.ts:28-123`, adapted):
1. Reclaim stale `SUBMITTING` rows: `reclaimStaleSubmittingAmoOrders(300)` — exact STG shape, `order.repositories.ts:786-814`: `WHERE order_status='SUBMITTING' AND is_amo=true AND updated_at < NOW() - INTERVAL 300 SECOND`, bulk `UPDATE ... SET order_status='QUEUED'` + one `tk_orders_logs` row per reclaimed id (`event_type: "AMO_ORDER_RECLAIMED_STALE_SUBMITTING"`). 300s matches the parent doc's stated 5-minute window exactly, and STG's own comment (`amoOrderQueueScheduler.ts:20-23`) justifies it as "a wide safety margin over" the 30s Symphony timeout (confirmed: `timeout: 30000` at `amoOrderQueueScheduler.ts:53` STG, and `orderController.ts:632-644` on `main`'s inline path) plus the DB write.
2. Page through `QUEUED` rows: `getQueuedAmoOrders(200, afterId)` — STG shape, `order.repositories.ts:889-906`: `WHERE order_status='QUEUED' AND is_amo=true AND id > afterId ORDER BY id ASC LIMIT 200`, joined to `tk_orders_logs` on `request_uuid` (with an explicit collation cast, `COLLATE utf8mb4_unicode_ci`, documented at `order.repositories.ts:892-896` as a workaround for a real prod `utf8mb4_0900_ai_ci` vs `utf8mb4_unicode_ci` mismatch — carry this cast over verbatim, it's a proven prod fix, not stylistic) to pull `raw_payload`. Keyset-paginated on `id`, looped until a short page returns.
3. For each row, the **mutex-acquiring** step (§16): attempt `markAmoOrderSubmitting(row.id)` as an atomic conditional update (`WHERE id=? AND order_status='QUEUED'`, check affected-row count === 1); if 0 rows affected, another process already claimed it — skip, no error. This is the one structural addition over STG's literal code (§16).
4. Gate on market window: call the new `checkMarketOpenWithAmo`-equivalent; if `session !== "AMO"` (still `AMO_BATCH_GAP`, market open, or pre-open freeze), revert the row back to `QUEUED` (cheap, no Symphony call attempted) and continue to the next row — STG's version checks this *before* acquiring any mutex (`amoOrderQueueScheduler.ts:32-36`); this plan checks it right after acquiring the mutex, immediately releasing it, to close the small window where two rows could otherwise both read a stale "not yet AMO window" market status concurrently (low-value gap, noted for completeness, not asserted as a real previously-observed bug).
5. Fetch a fresh Symphony token, POST to `${SYMPHONY_BASE_URL}/orders` with the row's frozen `raw_payload`, `timeout: 30000`, same `httpsAgent` main's `orderController.ts` already constructs.
6. Resolve the outcome via the retry-tolerance classifier (§16): success → `confirmQueuedAmoOrder` + cache invalidation (§17); validation failure → `markAmoOrderSubmissionFailed` + cache invalidation (§17); non-validation failure → **leave the row at `SUBMITTING`**, do nothing else this tick — step 1's reclaim picks it back up to `QUEUED` on a later tick once the stale window passes (§16 explains why this, not an immediate revert, is the safe default).

## 3. State/Data changes

No migration. `order_status` on `tk_orders` is free-text everywhere already (no SQL ENUM anywhere in the tracked `migrations/` directory defines it — confirmed by grep; the one `order_status` ENUM hit found, `migrations/20260706000000_create_tk_ipodeltadownload.sql:25`, is an unrelated IPO table) — STG's own `SUBMITTING`/`SUBMISSION_FAILED`/`CONFIRM_FAILED` values were added the same way, as plain new string literals, with zero accompanying migration.

New status literals this flow introduces on `main`: `SUBMITTING` (transient mutex state), `SUBMISSION_FAILED` (terminal, non-recoverable without manual intervention), `CONFIRM_FAILED` (terminal, rare — only when the DB write confirming a successful Symphony submission itself fails, STG's fallback path at `order.repositories.ts:844-849`, which exists specifically so a row that *did* reach Symphony successfully stops being re-selected by `getQueuedAmoOrders` and never gets double-submitted).

No new column for staleness detection — reuse the existing `updated_at` column, stamped explicitly (not left to an assumed trigger) inside `markAmoOrderSubmitting`, exactly as STG does (`order.repositories.ts:743-759`, comment at line ~746 explains why it's explicit). No `tk_orders`/`tk_orders_logs` `CREATE TABLE` migration is tracked in this repo at all (base schema predates the migrations folder) — confirmed, not guessed, by listing the 35 tracked migration files and finding none targeting these tables.

`src/utils/orderAdmission.ts:3-5` (`TERMINAL_ORDER_STATUSES = ["CANCELLED","REJECTED","FILLED"]`, `PENDING_AMO_SQL`) was considered for reuse in step 2's row-selection query — **checked and rejected**: that constant models Symphony's own exchange-side terminal states for a different consumer (`orderArchiveJob.ts`, deciding what's safe to archive), not this flow's local `QUEUED`/`SUBMITTING` bookkeeping; `getQueuedAmoOrders` needs an exact `order_status='QUEUED'` match, not a "not yet terminal" filter, so it's simpler and more correct to write that condition directly rather than force-fit an unrelated constant.

## 4. Test Cases

| ID | Scenario | Input | Expected | Type |
|---|---|---|---|---|
| TC01 | Tick skips rows outside the AMO window | `QUEUED` row, `checkMarketOpenWithAmo` returns `session:"AMO_BATCH_GAP"` | row reverted to `QUEUED` (mutex released), no Symphony call made | unit |
| TC02 | Tick submits a row inside the AMO window, success | `QUEUED` row, Symphony returns `AppOrderID` | row → `SUBMITTING` → terminal status from `apiData.result.OrderStatus` (or `PLACED` fallback), `tk_orders_logs` gets `AMO_ORDER_CONFIRMED`, cache invalidated | unit |
| TC03 | Symphony 404 (BOD/EOD batch gap signal) | axios error, `status===404` | row left at `SUBMITTING`, no terminal write this tick, picked up by reclaim later | unit |
| TC04 | **Widened retry tolerance** — connection-refused/timeout (BOD-restart gap) | axios error, no `error.response` at all | treated as non-validation failure — row left `SUBMITTING`, NOT marked `SUBMISSION_FAILED` (regression test for the exact bug the parent doc names) | unit |
| TC05 | Validation failure (bad payload Symphony rejects outright) | axios error, response status in the validation range (§16) | row → `SUBMISSION_FAILED` immediately, cache invalidated | unit |
| TC06 | Mutex: two ticks race the same row | two concurrent `markAmoOrderSubmitting(id)` calls | exactly one affects a row (conditional `WHERE order_status='QUEUED'`), the other is a no-op, only one Symphony POST fires | unit/property |
| TC07 | Reclaim window boundary | `SUBMITTING` row, `updated_at` at 299s vs 301s old | 299s → not reclaimed; 301s → reclaimed to `QUEUED` | unit |
| TC08 | Reclaim does not touch genuinely in-flight rows | `SUBMITTING` row, `updated_at` 10s old | not reclaimed | unit |
| TC09 | Pagination correctness | > 200 `QUEUED` rows | all pages fetched via keyset cursor, no row skipped/duplicated | unit |
| TC10 | `CONFIRM_FAILED` fallback | `confirmQueuedAmoOrder`'s transaction throws | row set to `CONFIRM_FAILED` directly (outside the failed transaction), stops reappearing in `getQueuedAmoOrders` | unit |
| TC11 | Cache invalidation fires on both terminal paths | one row resolves to confirm, one to submission-failed | both call the Flow-4-owned invalidation for that `clientID`'s key exactly once each | unit |
| TC12 | Scheduler integration, full tick | DB has a mix of `QUEUED`/`SUBMITTING`/terminal rows, mocked Symphony responses | each row ends in the expected state, logs recorded, `cron_logs` entry written | integration |
| TC13 | Live: queue + observe real tick resolve it | Firoz account, minimum size, during the real AMO_BATCH_GAP → AMO transition | row transitions `QUEUED` → `SUBMITTING` → terminal on schedule, then cancelled immediately | live — not yet run |

## 5. Test Files

- `src/tests/amoOrderQueueScheduler.test.ts` (new) — TC01-TC12, matching `main`'s established test style: no Jest, `node:assert/strict`, `Module._load` monkey-patch mocking (same pattern as `src/tests/marketCutoffControllers.test.ts:9,49-62`, which already has one AMO test, `testAmoBatchGapQueuesInsteadOfRejecting` at line 307, as a direct template), picked up automatically by `package.json:35`'s `for f in src/tests/*.test.ts` runner.
- `src/tests/_amoSchedulerLive.ts` (new, underscore-prefixed per the existing convention for manual/ad-hoc scripts excluded from the `*.test.ts` glob, e.g. `src/tests/_prodCasRun.ts`) — TC13.

Coverage gate: 99% lines/branches on the new scheduler file and the new repository functions, scoped to this flow's diff only.

## 6. Property tests — fast-check

Two pure-logic candidates, consistent with the template's "queue math, retry/backoff, status transitions" callout:

- **The retry-tolerance classifier** (§16) — a pure function `classifyFailure(error) -> "retryable" | "terminal"`. Property: for any axios-error-shaped input generated across the space of `{no response, 5xx, 429, 404, 4xx validation-range, ECONNABORTED/ETIMEDOUT}`, exactly the validation-range 4xx (excluding 404 and 429) classifies `"terminal"`; everything else classifies `"retryable"`. This is the single highest-value property in this flow, mirroring how Flow 1's highest-value property was the AMO_BATCH_GAP boundary.
- **The mutex compare-and-swap**, modeled as a pure reducer over `(currentStatus, attemptedBy)` pairs — property: for any sequence of concurrent `markAmoOrderSubmitting` attempts against one row, at most one succeeds in moving `QUEUED → SUBMITTING`.

## 7. Mutation testing — Stryker

Scope to the new scheduler file, the new repository functions, and the retry classifier. Threshold 80%. Must explicitly cover: the 300-second reclaim boundary (`<` vs `<=` mutants, same class of bug Flow 1's Stryker note flagged for its own time boundaries), and the validation-vs-non-validation status-code boundary in the classifier (§16) — these are exactly the off-by-one/off-by-status-code mutations line coverage alone would miss.

## 8. Static analysis beyond lint

- Apply the `typescript-best-practices` skill's rules to every new/touched file, as an explicit step (per Flow 1's precedent of calling this out, not assuming a clean `tsc --noEmit` covers it).
- `ts-prune` — no new dead exports expected (every new repository function is called by the scheduler).
- `madge --circular` — relevant here specifically: the new scheduler imports the repository layer, which must not import back into the scheduler or controller layer; check for a new cycle through `checkMarketOpenWithAmo`'s placement in `marketCalendarCheck.utils.ts` (already imported by both `orderController.ts` and the new scheduler).
- `depcheck` — N/A, no new dependency (`node-cron` already present).
- No `any`/`@ts-ignore` on touched files — the row shape returned by `getQueuedAmoOrders` (STG types it inline as `{ id, clientId, exchangeSegment, rawPayload: any }`, `amoOrderQueueScheduler.ts:28`) should get a named interface on `main` rather than carrying over STG's inline `any` for `rawPayload`.

## 9. Golden/snapshot tests on Symphony payloads

Freeze the exact `raw_payload` read back from `tk_orders_logs` and re-POSTed to Symphony by the scheduler — this must be byte-identical to what `createQueuedAmoOrder` originally froze at queue time (Flow 1's own golden-test target, `order.repositories.ts:608-666`), not reconstructed or re-derived. A snapshot diff here would mean the retry path is sending something different from what the user originally submitted, which is exactly the class of silent-drift bug this test category exists to catch.

## 10. Idempotency / replay tests

This is the central concern of this flow. Two separate mechanisms, tested separately:

- **Mutex replay**: fast-check-generated N concurrent `markAmoOrderSubmitting(id)` calls against the same row (TC06) — assert exactly one Symphony POST fires, regardless of N or interleaving.
- **Reclaim replay**: fast-check-generated sequences of "mark SUBMITTING → wait > 300s → reclaim → retry" repeated M times without a definitive Symphony response ever arriving (simulating a persistently slow/unreachable Symphony) — assert the row cycles `QUEUED ⇄ SUBMITTING` cleanly and never reaches a terminal state on an ambiguous outcome alone.

**Residual risk, flagged explicitly rather than claimed solved**: the reclaim window reduces but does not eliminate double-submission risk from a genuine Symphony-side timeout where the order was actually accepted but the acknowledgement was lost — `main`'s own `toCancelFailure` (`src/utils/orderErrors.ts:140-145`) already documents this exact ambiguity for the cancel path ("the cancel may still have gone through"). The real fix would be querying Symphony's own order state by a client-supplied order reference before ever resubmitting a row coming out of reclaim — **not built here**, proposed as a follow-up once Symphony's lookup-by-reference contract is confirmed (not yet seen, needs ops/API-doc check), tracked as an open question rather than silently accepted as solved.

## 11. TLA+ model

**Applicable here** (this is one of flows 2/3/9 per the parent doc's own callout). State machine, one row of `tk_orders`:

- States: `QUEUED`, `SUBMITTING`, `CONFIRMED` (terminal), `SUBMISSION_FAILED` (terminal), `CONFIRM_FAILED` (terminal).
- Actions: `AcquireMutex` (`QUEUED → SUBMITTING`, only enabled if current state is `QUEUED`, models the conditional `UPDATE`), `Reclaim` (`SUBMITTING → QUEUED`, only enabled if `now - updated_at > 300s`), `ResolveSuccess` (`SUBMITTING → CONFIRMED`), `ResolveValidationFailure` (`SUBMITTING → SUBMISSION_FAILED`), `ResolveNonValidationFailure` (`SUBMITTING → SUBMITTING`, i.e. a no-op that leaves the row for `Reclaim` to pick up later — modeled as a distinct action so the spec can assert it never directly produces a terminal state).
- Safety invariant to check: **no two concurrent `AcquireMutex` actions ever both succeed on the same row** (the double-submit guarantee) — this is the direct formalization of "SUBMITTING is a mutex."
- Liveness property to check: every row that enters `QUEUED` eventually reaches a terminal state, given the fairness assumption that `checkMarketOpenWithAmo` eventually reports `session:"AMO"` for that row's segment (i.e. the model should NOT claim liveness unconditionally — a row queued on a day the market never opens for that segment is a real, acceptable non-termination, not a bug).
- Design-time check only, run once when this state machine is actually implemented, not part of the CI loop — consistent with the template.

## 12. Live verification script

No new HTTP entrypoint exists for this flow (§2), so "live verification" means: queue a real minimum-size AMO order via Flow 1's existing mechanism, then **observe** (not trigger) this flow's scheduler resolve it on its own schedule — the scheduler cannot be invoked on-demand against prod without either waiting for its real cron tick or adding a manual-trigger escape hatch, which is not proposed here (no code).

Steps:
1. Reuse Flow 1's OTP-automation pattern exactly as designed there — `scripts/get-test-token.ts --phone <n>` reading the OTP from `tk_user_otp` rather than a human-provided code. That script is itself still only a design in Flow 1's doc, not yet implemented; this flow's live script depends on it existing first. The actual DB-read pattern already exists and works today at `src/tests/_prodCasRun.ts:108-118` (`SELECT otp FROM tk_user_otp WHERE user_id = ? AND id > ? ORDER BY id DESC LIMIT 1` against `mysqlDbReader`, currently keyed off a hardcoded test user rather than a dynamic phone lookup) — cited as the pattern to reuse, not redesigned here.
2. Place a 1-share order via `POST https://prod-api.trackk.in/api/v1/order/order-entry` (route confirmed: `src/routes/orderRoutes.ts:19` + `src/routes/v1/index.ts:63`) during a real `AMO_BATCH_GAP` window, confirming the `202 AMO_ORDER_QUEUED` response Flow 1 already defines.
3. Poll `tk_orders` for that row's `order_status`, logged at each check (timestamp, status), from just before the real AMO window opens through its resolution — expect `QUEUED → SUBMITTING → <terminal>` within one 2-minute tick of the window opening.
4. Immediately cancel/reverse the resulting live order — same pattern as Flow 1's own live test and the project's standing Flow 8 GTT precedent.
5. Not run yet (TC13) — this is a plan, no code or live calls made this round.

## 13. Contract fuzzing against Symphony (live server only)

This flow's scheduler POSTs to the exact same `${SYMPHONY_BASE_URL}/orders` endpoint, with the exact same frozen payload shape, that Flow 1's inline path already calls and already scoped for fuzzing in Flow 1's own doc §13. There is no new Symphony contract surface here — the scheduler resubmits, it doesn't construct a new request shape. **Deferred to Flow 1's existing fuzzing scope rather than duplicated here** — cross-referenced, not re-designed.

## 14. Verification loop

unit (TC01-TC11) → property (fast-check, §6) → mutation (Stryker, §7) → static analysis (§8) → golden/snapshot (§9) → idempotency/replay (§10) → integration (TC12) → TLA+ model check (§11, design-time, before implementation) → live (TC13, manual trigger only, depends on Flow 1's OTP script existing) → manual Plannotator review.

Status: nothing implemented yet — this round is plan-only, per current instruction. Every item above is "to be built," not "built and pending verification."

## 15. Rollout

No feature flag needed beyond what already gates Flow 1 (`ENABLE_AMO`, `ENABLE_MARKET_CLOSE_CHECK`) — this scheduler only ever acts on rows Flow 1's own gated path created. No migration (§3). Rollout order: this flow cannot usefully ship before Flow 1 is live (there must be `QUEUED` rows for it to act on) — sequencing dependency, not a flag. Scheduler should ship with a kill switch of its own kind already in use elsewhere in this codebase (e.g. an env-var gate like the PM2-instance check already provides a natural "only one instance runs it" control) so it can be disabled without a deploy if the retry logic misbehaves in prod — exact mechanism (new env var vs reusing an existing flag) not decided here, flagged as an implementation-time decision.

## 16. Retry-tolerance widening — the core design delta from STG

STG's shipped scheduler (`amoOrderQueueScheduler.ts:62-69`) is **404-only**:
```
const statusCode = error?.response?.status;
if (statusCode === 404) {
  return; // still inside Symphony's BOD/EOD gap — leave QUEUED
}
...
await orderRepository.markAmoOrderSubmissionFailed(row.id, ...);
```
Any other error — timeout, `ECONNREFUSED`, 5xx, any 4xx other than 404 — falls straight to `markAmoOrderSubmissionFailed`, a terminal state, on STG today. The parent Solution Doc's text for this flow names exactly this as the bug to fix: "a real restart looks like a timeout/connection-refused, not a 404, and today that gets marked permanently failed instead of retried." Flow 1's own doc (§19) independently corroborates the mechanism: Symphony's server restarts at 07:00, with EOD/BOD processing making its API unavailable for an unknown-but-real span around that time — exactly the kind of failure that would surface as a connection error, not a 404.

**Proposed classifier**, built on `main`'s own existing error-shape vocabulary (`src/utils/orderErrors.ts`) rather than invented fresh:
- **Validation failure (terminal)**: an HTTP response *was* received, with a status indicating Symphony evaluated and rejected the payload itself — proposed as the 4xx range excluding 404 (reserved, same as STG, as the "still mid-batch-gap" sentinel) and excluding 429 (rate limit — transient, not a payload problem). **Not yet independently confirmed against Symphony's actual documented error taxonomy** — flagged explicitly as "not yet seen, needs live/ops check," not asserted as settled. `toOrderFailure` (`src/utils/orderErrors.ts:92-107`) already treats 429 as its own special case and passes every other status through generically — this classifier's boundary should be checked against whatever internal doc or support thread originally justified that function's shape, if one exists.
- **Non-validation failure (retryable)**: no response at all (`ECONNABORTED`/`ETIMEDOUT`/connection refused/DNS — `main`'s `toCancelFailure`, `orderErrors.ts:140-145`, already treats exactly this shape as a distinct, ambiguous-outcome case for a different order action, confirming this is an established category in this codebase, not a new one), any 5xx, 429, and 404. On this path the row is **left at `SUBMITTING`**, not reverted to `QUEUED` immediately, for the reason in §10: an ambiguous failure (timeout) can't be told apart from "actually succeeded, response lost" at this point, so the 5-minute reclaim window acts as a deliberate cooldown before retrying, not just crash recovery.

**Ceiling stated plainly**: a genuinely transient failure (e.g., a real 5xx blip) now waits up to ~7 minutes (one 2-minute tick + the 5-minute reclaim) before its next retry attempt, instead of retrying on the very next tick. Upgrade path, if that latency matters: distinguish "definitely never left this process" errors (e.g. a connection refused before any bytes were sent) for an immediate revert to `QUEUED`, skipping the reclaim wait — not built here, not needed unless the extra latency is shown to matter.

No retry-count cap or backoff — matches STG exactly (confirmed no retry-count/backoff logic anywhere in STG's AMO code): a `QUEUED` row is retried every 2 minutes, indefinitely, for as long as the market window logic reports `session:"AMO"`, until a definitive terminal outcome. This is intentional, not an oversight — an AMO row only exists because the broker hasn't stored it yet; there's no natural "give up" point short of the broker's own window closing.

**Open item added per round-2 validation — the PRD's named funds-shortfall-at-release case isn't traced against this classifier.** PRD §9: "re-verify available balance at release... reject any shortfall AMOs at release." This is the single most product-critical outcome the classifier has to get right, and it isn't in the open-questions list above: if Symphony signals insufficient-funds-at-release as, say, a `200` with an error code in the response body (common for broker APIs) rather than a non-2xx HTTP status, the classifier as designed would misclassify a real, deliberate rejection as success. **This must be confirmed against Symphony's actual response shape for this specific case before the classifier boundary is finalized** — not inferred from the generic validation-4xx range above. This is also the release-time counterpart to Flow 6's placement-time fund-check (ENG-855): Flow 6's `estimated_fund_requirement` is the natural basis for whatever hard check this flow ends up performing at release, so the two should be designed together, not independently.

**Duplicate-submission guard on confirm tap (PRD §9) — explicitly not solved by this flow's mutex, flagged as a separate dependency.** This flow's `markAmoOrderSubmitting` mutex only guards re-submission of an *existing* `QUEUED` row — it cannot prevent two initial inserts from a double-tapped confirm button, since each insert creates its own row with its own `request_uuid`. Confirmed: `orderIdempotencyGuard` (`src/middleware/orderIdempotencyMiddleware.ts`) exists and is wired on `/basket-order` but not on `/order-entry` (the actual AMO placement route); the Amount First confirm screen (the PRD's own primary flow) has no frontend debounce today, unlike `ladder_controller.dart`'s `_isPlacingOrder` pattern. Tracked as a dependency on Flow 1 (which owns `/order-entry`), not solved here.

**Retry/Rejection pre-fill data (PRD §9's "one-tap Retry that reopens the order pre-filled") — open question, not yet confirmed buildable.** `raw_payload` (frozen at queue time, §9 golden-test target) is the Symphony-bound external API payload shape, not necessarily a shape the app's order-entry screen can parse back into pre-filled fields. Whether this round-trips cleanly, or whether the existing orderbook-read columns on `tk_orders` are the right source instead, is unconfirmed — flag as open, needs resolution before Flow 3's retry UX (which depends on this) can be finalized.

**Flat AMO window assumption, stated explicitly (not a gap in this flow — scope boundary).** This flow's `checkMarketOpenWithAmo`-equivalent assumes a single flat `AMO_START_TIME`/`AMO_STOP_TIME` pair for its release-side re-check (whether `session === "AMO"` right now) — it does not model per-order-type/CAS-eligible entry cutoffs (PRD §6's table). That differentiation is Flow 1's entry-side concern only (tracked there as an open gap); a row that has already reached `QUEUED` has already passed entry-side cutoff checks, so this flow correctly doesn't need to re-derive them.

**Figma cross-reference — a fixed, communicated cancel-cutoff may be expected, distinct from this flow's reactive mutex.** The Figma dev-ready mockups include a designer annotation: *"Near the cancel cutoff, if the pre-open lock applies: add 'You can cancel until 9:08 AM' so a late attempt doesn't fail by surprise."* This is a UX suggestion, not confirmed final copy, but it implies product wants to communicate a deterministic "last chance to cancel" time rather than relying solely on a reactive `409 ORDER_SUBMITTING` once this flow's scheduler has already picked a row up. This flow's own tick cadence (every 2 minutes, triggered once `session === "AMO"`) doesn't guarantee a fixed pickup time, so a literal "9:08 AM" guarantee isn't directly derivable from this design as-is — flagged for Flow 3/Flow 5 to resolve with product, not decided here.

## 17. Cache invalidation coordination with Flow 4

Parent doc requirement: "Every terminal transition invalidates the order-book cache (flow 4) — both the accept and the submission-failed paths." STG itself does **not** do this (confirmed: no `redisDel`/invalidation call anywhere near `confirmQueuedAmoOrder` or `markAmoOrderSubmissionFailed` in STG; it relies entirely on a 30-second TTL on the cached orderbook read, `orderbookRead.service.ts:160,169` STG / confirmed same TTL on `main`'s equivalent). This flow's build on `main` must add the call STG never had, per the parent doc's explicit text.

Cache key found, two candidates, confirmed exact values by direct read (not guessed):
- STG's own orderbook-read cache: `` `orderbook:base:${clientID}` `` (STG `src/services/orderbookRead.service.ts:15`) — this is an **exact match** for the shorthand key named in this flow's brief (`orderbook:base:{clientID}`).
- `main`'s equivalent file differs: `` `orderbook:base:${istToday()}:${clientID}` `` (`main` `src/services/orderbookRead.service.ts:26`) — an extra date component inserted, presumably because `main`'s version evolved separately. A second, unrelated key also exists on `main`, `` `orderbook:${clientID}:${userID}` `` (`orderController.ts:1233`), different prefix, not used by any AMO-adjacent code path.

This flow's two terminal-transition points (`confirmQueuedAmoOrder`'s success path, `markAmoOrderSubmissionFailed`) should each call whatever invalidation function Flow 4 ends up exposing, targeting the `clientID` on the resolved row — not redesigned here per the task's instruction to coordinate, not redesign. **Open question to resolve with Flow 4's author, not guessed here**: which of the two existing key shapes (date-scoped or not) Flow 4's cache actually targets on `main`, since that determines the exact invalidation call this flow needs to make.

## 18. Concurrency/locking pattern decision

Covered inline in §2 — restated here as a standalone decision record since it's the one place this plan deliberately diverges from STG's literal mechanism (Redis NX lock) in favor of `main`'s own established idiom (PM2-instance-0 guard), for consistency with the other 6+ schedulers already in `src/schedulers/` on this branch, with the explicit caveat that this substitution is only valid if `main`'s actual deployment topology matches what every other scheduler there already assumes (PM2-managed, `NODE_APP_INSTANCE` set) — not independently verified this round, flagged as an ops question.

## 19. Example operational trace (no HTTP request/response — scheduler-only flow)

Since this flow adds no endpoint, there's no curl example to give. Instead, the equivalent "example" is the DB-state trace a reviewer/ops engineer would watch during the live verification run (§12):

```
15:35:00 IST — tk_orders row inserted by Flow 1's path:
  { id: 48213, client_id: "TF30117", order_status: "QUEUED", is_amo: true, request_uuid: "TKK-..." }

15:40:02 IST — scheduler tick fires (*/2 * * * *), AMO window now open:
  markAmoOrderSubmitting(48213) → order_status: "SUBMITTING", updated_at: 15:40:02
  tk_orders_logs insert: { event_type: "AMO_ORDER_SUBMITTING", order_status: "SUBMITTING" }

15:40:03 IST — POST https://prod-api.trackk.in (Symphony) /orders, timeout 30000
  → 200, { result: { AppOrderID: "1100...", OrderStatus: "PLACED" } }

15:40:03 IST — confirmQueuedAmoOrder(48213, "1100...", apiData):
  order_status: "PLACED", app_order_id: "1100...", broker_response_at: 15:40:03
  tk_orders_logs insert: { event_type: "AMO_ORDER_CONFIRMED" }
  cache invalidation call for clientID "TF30117" (§17)
```

Counter-example (the bug this flow fixes, widened retry):
```
07:02:14 IST (next day, inside Symphony's BOD restart gap) — scheduler tick fires:
  markAmoOrderSubmitting(48213) → "SUBMITTING"
  POST /orders → ECONNREFUSED (Symphony mid-restart, no response at all)
  classifyFailure(error) → "retryable" (non-validation, §16)
  row left at "SUBMITTING" — NOT marked SUBMISSION_FAILED

07:07:14 IST — reclaim (5 min later): order_status reverts to "QUEUED"
07:08:xx IST — next eligible tick retries once BOD completes and Symphony responds normally
```

## 20. Open questions summary

Consolidated from above, nothing here is guessed in the plan itself — each is stated as unresolved:
- Exact Symphony status-code boundary for "validation failure" vs "non-validation failure" (§16) — needs a live/ops check against Symphony's documented error contract.
- Which orderbook cache key Flow 4 actually targets on `main` (date-scoped or not) (§17) — needs coordination with Flow 4's author.
- Whether `main`'s production deployment actually runs under PM2 with `NODE_APP_INSTANCE` set, validating reuse of the existing scheduler-concurrency pattern (§2, §18) — needs an ops confirmation.
- Whether Symphony exposes any order-lookup-by-client-reference call that could close the residual double-submit risk on ambiguous timeouts (§10) — not yet seen, needs an API-doc/ops check, not assumed absent or present.

# Flow 10: Price-band / suspended-delisted wiring into AMO release

**Title correction added per round-2 validation.** Everything in §1-§18 below builds symbol-ban/suspension/delisting wiring only — the document's title and Jira link promised "price-band" too, but PRD §9's separate "Price band / circuit limits: warn on Limit prices far outside expected band" requirement was never actually designed here; the original §1 "Out of scope" line incorrectly waved it off as "a separate, pre-existing gap not introduced or touched by AMO." That's wrong — PRD §9 lists it in the same AMO-specific validation bullet list as the suspended/delisted check this flow does build, and no existing price-band-warning UX exists anywhere in the app to point to instead (checked: `amount_first_buy_screen.dart`/`amount_first_sizing.dart` only use `price_band_high/low` to cap a pre-fill amount, never to warn). **§1a below is the real, previously-missing price-band design**; everything else in this document keeps its original scope (symbol eligibility + 404-ambiguity).

Links back to: Solution Doc §10 (https://trackkapp.atlassian.net/wiki/spaces/~/pages/44630027)

Jira: ENG-859 (story). Backend repo: `tk_frontend_trading_api`, `main` branch (checked out at `ENG-847-amo-flow-1-session-resolution`).

**Branch note (corrected per task brief):** the grounding brief's `markAmoOrderSubmissionFailed`, `amoOrderQueueScheduler.ts:30-74`, and `checkMarketOpenWithAmo` are STG names/line-refs. `main` has no scheduler at all yet — only Flow 1's plain insert, `createQueuedAmoOrder` (`src/repositories/order.repositories.ts:608-665`), which writes a `QUEUED` row and nothing else. Flow 2 (sibling, in progress this sprint, same branch family) is building the release scheduler on `main` from scratch; it does not exist to inspect yet. Every scheduler-side citation below is therefore sourced from the **STG reference checkout** (read-only, design reference only — confirmed this is an independently-evolved branch per Flow 1's doc, not something that will be merged as-is) and is explicitly labeled STG. Every claim about `main`'s current order-placement/queueing code is sourced from `main` directly and labeled `main`.

## 1. Scope

This flow does not build the scheduler (Flow 2 owns that) and does not build a new Symphony integration. It designs, as a contract for Flow 2 to implement against:
- (a) a pre-submission `BAN_SYMBOL` consult step that Flow 2's `retryQueuedOrder` must call before re-POSTing a queued AMO order's `rawPayload`, with a typed `SUBMISSION_FAILED` reason shape (replacing today's free-string reason).
- (b) a concrete proposal for resolving the 404-ambiguity risk (Symphony's BOD/EOD-gap 404 vs. a hypothetical banned/delisted-symbol 404), split into what needs Symphony-vendor confirmation and what's buildable locally today without it.

**Confirmed, grounded in `main`, that no local symbol-eligibility check exists anywhere in the queue-or-submit path:**
- `src/contracts/order.contract.ts:5-19` (`MakeOrderEntryRequest`) and its Joi schema `MakeOrderEntrySchema` (same file, from `clientID` through `isAMO`) — no symbol/instrument-state field, no eligibility validation of any kind.
- `src/repositories/order.repositories.ts:608-665` (`createQueuedAmoOrder`) — builds the `tk_orders`/`tk_orders_logs` insert straight from `orderRequest` and `externalPayload`; no symbol lookup, no eligibility branch.
- `src/controllers/orderController.ts:556-606` (`makeOrderEntry`'s `queueAsAmo` branch) — only checks `checkMarketOpenFromFile`'s `session === "AMO_BATCH_GAP"` (timing), never the symbol.
- STG `src/schedulers/amoOrderQueueScheduler.ts:28-71` (`retryQueuedOrder`) — re-checks only `checkMarketOpenWithAmo(...).session === "AMO"` (timing again), then POSTs `row.rawPayload` verbatim; no symbol check.

**Confirmed, grounded in `main`, that `BAN_SYMBOL` exists and is genuinely decoupled from the order flow** — re-verified directly rather than assumed to have transferred from STG unchanged (the brief's instruction):
- `src/repositories/symbol.repositories.ts:8` (`BAN_SYMBOL_TTL = 86400` — 24h) and `:12` (`BAN_SYMBOL = \`${SYMPHONY_BASE_URL}/instruments/bansymbol\``), fetched and Redis-cached under the single global key `symbols:banned` (`:17-20`) by `symbolRepository.banSymbol` (`:16-45`), authenticated via a fixed service token (`getValidSymphonyToken(CLIENTID3)`, `:32`) — not per-order-client.
- Only consumer: `src/services/symbol.service.ts:4-13` → `src/controllers/symbolController.ts:21-33` → `GET /banSymbol` (`src/routes/symbolRoutes.ts:14`), a plain pass-through display endpoint (`return apiResponse.result(res, responseData.result, ...)`, `symbolController.ts:30`).
- Full-repo grep for `BAN_SYMBOL`, `banSymbol`, `bansymbol` across `src/**/*.ts` (excluding a stale, unrelated `.claude/worktrees/` checkout of a different, already-merged branch) turns up only the four files above — never imported by `order.repositories.ts`, `orderController.ts`, or anything scheduler-shaped. Confirmed, not assumed.
- **Not verified, flagged as an open question (§19):** `symbolRepository.banSymbol`'s response shape (what Symphony's `/instruments/bansymbol` actually returns — keyed by `exchangeInstrumentID`? `tradingSymbol`? an exchange-specific code?) is nowhere parsed in this codebase — it's returned as an opaque blob straight to the display endpoint. No fixture, no test, no type exists for it. This must be confirmed (either from Symphony's API docs or one live read-only call) before the pre-check's matching predicate can be built.

**Confirmed, grounded in `main`, re the error catalog claim:**
- `CIRCUIT_LIMIT` exists at `migrations/20261123000000_create_tk_order_error_catalog.sql:69` (`'CIRCUIT_LIMIT', 'contains', 'Check Circuit Limit', ...`), exactly as the brief states.
- Also found, directly adjacent and directly relevant to this flow (not called out in the brief, surfaced by reading the full file): `SECURITY_NOT_ALLOWED` (`:44`, code `16387`, *"This stock isn't available for trading in this market"*), `INSTRUMENT_STATE` (`:65`, pattern `TRANSACTION NOT ALLOWED IN CURRENT INSTRUMENT STATE`), `AMO_STOPPED` (`:74`). These three plus `CIRCUIT_LIMIT` are the catalog's existing closest analogues to "symbol not tradable" — all are **downstream error-labeling only**: consumed exclusively by `resolveOrderErrorMessage` (`src/utils/orderErrorMessages.ts:31-37`, matching via `matches()` at `:21-29`, rules loaded with a 5-minute in-process cache by `getOrderErrorRules`, `:42-62`), which is called only at **read time**, to turn a stored rejection reason into display copy — `order.repositories.ts:126` (`CancelRejectReason` on orderbook read) and `orderbookRead.service.ts:86`. Confirmed: not a pre-submission guard anywhere, and not wired into the AMO path at all today. This is a reusable pattern, not just a confirming data point — see §16.

**Confirmed, grounded in `main`, the `SUBMISSION_FAILED` status precedent:** `main` has no `markAmoOrderSubmissionFailed` function (that's an STG-only repository method, `STG:src/repositories/order.repositories.ts:861-883`). `main`'s only `SUBMISSION_FAILED` writes are two inline, duplicated statements in the **live-submission** path (not the AMO queue path, since no queue-release exists on `main` yet): `orderController.ts:916` (Symphony call threw, non-timeout) and `orderController.ts:922` (200 response but no `AppOrderID`). Both set `order_status` only — no `tk_orders_logs` row, no reason persisted. This is the precedent Flow 2's scheduler will extend; Flow 2 should centralize it into one function rather than copy the inline-and-duplicated `main` pattern — STG already did this centralization (`markAmoOrderSubmissionFailed`), which is the right shape to build on, just with the reason made structured (§16) instead of STG's current free string.

**Out of scope:** building Flow 2's scheduler itself (sibling, in progress); building the symbol-eligibility check for the *live, non-AMO* order path (that specific check — for regular, same-day intraday/delivery orders that never queue — is a separate, pre-existing gap not introduced or touched by AMO, out of this flow). **Correction: price-band warnings for AMO orders are NOT out of scope — see §1a.** The earlier version of this line incorrectly grouped PRD §9's AMO-specific price-band requirement with the unrelated non-AMO gap; they are different things and only the non-AMO one is genuinely out of scope here.

## 1a. Price-band warning (new section, round-2 validation — the actual PRD §9 requirement this flow previously missed)

**This is a soft warning at placement time, not a hard reject — distinct in kind from the symbol-eligibility hard-reject §1-§18 build.** PRD §9: "warn on Limit prices far outside expected band." Unlike suspension/delisting (where Symphony itself will refuse the order — a hard, release-time gate), a Limit price far from the circuit band is something the **user chose**; the correct behavior is to tell them before they confirm, not to silently reject at release. This is conceptually closer to Flow 6's non-blocking fund-check nudge than to this document's own `checkAmoSymbolEligibility` hard gate.

**Design, proportionate to the gap (no existing reuse target found):**
- At AMO order-entry time (same request Flow 1's `makeOrderEntry`/`queueAsAmo` branch handles), for `orderType: "LIMIT"` only, compare `limitPrice` against the instrument's `price_band_high`/`price_band_low` (already fetched for the pre-fill-capping use in `amount_first_sizing.dart` — confirmed these values are already available to the backend via the same instrument-metadata lookup, not a new data source).
- If `limitPrice` falls outside that band by more than a threshold (exact tolerance not decided here — a product/ops call, same category as Flow 10's own §19 item 4), add a warning field to the `202 AMO_ORDER_QUEUED` response, additive-only, same non-blocking pattern as Flow 6's `fundCheck` object — e.g. `priceBandWarning: { limitPrice, bandHigh, bandLow, message }`, absent when the price is within band. The order still queues regardless; AMO's own existing band/circuit re-validation at actual exchange submission (unchanged, exists independent of this flow) remains the real backstop.
- This does **not** touch `checkAmoSymbolEligibility` or the `SUBMISSION_FAILED` hard-reject path built in §1-§18 — those stay scoped to symbol ban/suspension/delisting only, confirmed correct as designed.

**Open items, same as the rest of this document's honesty standard:** exact tolerance threshold (product decision); whether this warning needs its own feature flag or rides `ENABLE_AMO_FUND_CHECK`-style flag from Flow 6 (not decided); whether the frontend has any existing "Limit price far from LTP" dialog for non-AMO orders this could visually reuse (checked, none found — this would be new UI, flagged to whoever picks this up, not designed here since this document's own standing instruction is plan/API-contract only, not UI).

## 2. API Contract

No public HTTP contract changes. `GET /banSymbol` stays byte-for-byte unchanged (still just a display pass-through). This flow's "contract" is an **internal module contract** two things must honor: the pre-submission check Flow 2's scheduler calls, and the structured reason `markAmoOrderSubmissionFailed` persists.

**New internal function — `checkAmoSymbolEligibility`** (proposed location: `src/repositories/symbol.repositories.ts`, alongside the existing `banSymbol`):

```ts
interface AmoSymbolEligibilityCheck {
  exchangeSegment: string;
  exchangeInstrumentID: number;
  tradingSymbol?: string; // best-effort, may be null per the existing contract gap (Flow 1 §2)
}

interface AmoSymbolEligibilityResult {
  eligible: boolean;
  reason?: "SYMBOL_BANNED" | "BAN_LIST_UNAVAILABLE";
  matchedOn?: string; // which field/value in the ban list matched, for the stored detail
}

async function checkAmoSymbolEligibility(
  input: AmoSymbolEligibilityCheck,
  banList: unknown, // the raw banSymbol() response, shape TBD per §1's open question
): Promise<AmoSymbolEligibilityResult>
```

Pure function (list in, verdict out) — the actual Redis/HTTP fetch stays in `symbolRepository.banSymbol`, called **once per scheduler tick** (not once per row — see §16), and the list passed in. `BAN_LIST_UNAVAILABLE` is a distinct, non-fatal verdict (fail-open to the existing 404/live-submit path) if Symphony's ban endpoint itself errors — this flow must not make the entire AMO release pipeline depend on `/instruments/bansymbol` being up.

**Changed internal shape — `markAmoOrderSubmissionFailed`'s reason** (currently `(orderId: number, reason: string)`, STG `order.repositories.ts:861`, free string into `raw_response: JSON.stringify({ reason })` at `:875`):

```ts
type AmoSubmissionFailureReason =
  | "SYMBOL_BANNED"                    // new, this flow — pre-check short-circuit
  | "SYMPHONY_404_AMBIGUOUS_ESCALATED" // new, this flow — §17
  | "SYMPHONY_RESPONSE_MISSING_ORDER_ID" // existing behavior, now coded
  | "SYMPHONY_REJECTED";               // existing behavior (any other non-404 axios error), now coded

async function markAmoOrderSubmissionFailed(
  orderId: number,
  reason: { code: AmoSubmissionFailureReason; detail: string },
): Promise<void>
```

`detail` keeps today's free-text message (Symphony's raw error / "Symphony response missing AppOrderID") for debugging; `code` is the new, stable, matchable field. `raw_response` stays a JSON text column — this is a payload-shape change, not a DB schema change (§3). Confirmed via repo-wide grep that `raw_response` is **write-only** in this codebase (every one of its ~15 occurrences across `main` and STG is a `JSON.stringify(...)` assignment; none is read back) — safe to change its JSON shape without a code-side reader to update. Not confirmed: whether an external admin/support tool outside this repo parses `raw_response.reason` as a bare string — flagged, needs a quick check with whoever owns that tooling before cutover, not assumed safe.

**Cross-referenced in `api-contract-changes.md` — confirms this flow's asynchronous, release-time framing is the correct one.** An earlier draft of the consolidated frontend contract doc had incorrectly modeled symbol-ban rejection as a synchronous `400` at order-entry call time; that's been corrected to match this flow's actual design: `checkAmoSymbolEligibility` runs only at scheduler release/retry time (Flow 2), never synchronously inside `makeOrderEntry`/`queueAsAmo` — an AMO order always gets `202 AMO_ORDER_QUEUED` regardless of symbol eligibility, and a banned symbol only surfaces later as `order_status: "SUBMISSION_FAILED"` on an orderbook read, with `SYMBOL_BANNED` added as a new row in `tk_order_error_catalog` for that read-time display.

| Field | Type | Required | Source | Validation |
|---|---|---|---|---|
| `AmoSymbolEligibilityCheck.exchangeSegment` | string | Y | `tk_orders.exchange_segment` (stored at queue time) | — |
| `AmoSymbolEligibilityCheck.exchangeInstrumentID` | number | Y | `tk_orders.exchange_instrument_id` | — |
| `AmoSymbolEligibilityCheck.tradingSymbol` | string | N | `tk_orders.trading_symbol` (nullable, Flow 1 §2 gap) | — |
| `AmoSymbolEligibilityResult.eligible` | boolean | Y | derived | — |
| `AmoSymbolEligibilityResult.reason` | enum | N (present only when `!eligible`) | derived | one of the two listed above |
| `markAmoOrderSubmissionFailed.reason.code` | enum | Y | derived at call site | one of the four listed above |
| `markAmoOrderSubmissionFailed.reason.detail` | string | Y | Symphony's raw message or a locally-composed string | — |

## 3. State/Data changes

No `tk_orders`/`tk_orders_logs` column changes for fix (a) — `order_status = "SUBMISSION_FAILED"` already exists as a free-text value (used today, `main:orderController.ts:916,922`); this flow just adds a new way to reach it and a new `raw_response.reason` shape (payload, not schema).

For fix (b)'s local-escalation design (§17), two options, trade-off stated rather than silently picked:
- **No-migration option (default, recommended to start):** count recent `AMO_SCHEDULER_404_RETRY` log rows per order from `tk_orders_logs` (new `event_type` value, no new column — `tk_orders_logs` already holds arbitrary `event_type` strings). Simpler to ship, slightly more expensive to query at scale (an aggregate query per row per tick instead of a stored counter read).
- **Migration option (upgrade path if the above proves slow once AMO queue volume grows):** add `tk_orders.amo_404_retry_count INT NOT NULL DEFAULT 0`, incremented in place. Flagged, not built now — picking the no-migration option first is the YAGNI call here; this is the stated ceiling and upgrade path, not a decision to revisit speculatively.

## 4. Test Cases

| ID | Scenario | Input | Expected | Type |
|---|---|---|---|---|
| TC01 | Ban list has an exact `exchangeInstrumentID` match | banned list contains the row's instrument ID | `eligible: false, reason: "SYMBOL_BANNED"` | unit |
| TC02 | Ban list has no match | banned list, row's instrument ID absent | `eligible: true` | unit |
| TC03 | Ban list empty/null (fetch failed) | `banList` is `null`/empty array | `eligible: true, reason: "BAN_LIST_UNAVAILABLE"` (fail-open) | unit |
| TC04 | Ban list keyed differently than expected | malformed/unexpected shape (§1 open question) | function degrades to `BAN_LIST_UNAVAILABLE` rather than throwing | unit |
| TC05 | Scheduler short-circuits on banned symbol | queued row whose instrument is on the fetched list | Symphony `/orders` is never called; `markAmoOrderSubmissionFailed(id, {code:"SYMBOL_BANNED", ...})` called once | integration (Flow 2 scheduler, this flow's contract) |
| TC06 | Scheduler proceeds normally on eligible symbol | queued row not on the list | existing `retryQueuedOrder` behavior unchanged (POSTs as today) | integration |
| TC07 | Ban list fetched once per tick, not per row | a page of N queued rows | `symbolRepository.banSymbol` called exactly once for the whole page | unit/integration |
| TC08 | 404 within normal BOD/EOD gap, below escalation threshold | 1st-Nth-1 consecutive 404 | row stays `QUEUED`, no `SUBMISSION_FAILED` | unit (classifier) |
| TC09 | 404 past escalation threshold | Nth consecutive 404, still inside confirmed `AMO` session | `markAmoOrderSubmissionFailed(id, {code:"SYMPHONY_404_AMBIGUOUS_ESCALATED", ...})` | unit (classifier) — **the fast-check target, §6** |
| TC10 | Escalation counter resets on success | a prior 404 streak, then a successful submit | counter not consulted again (row already terminal via `confirmQueuedAmoOrder`) | unit |
| TC11 | Non-404 Symphony error (existing behavior, now coded) | axios error, status != 404 | `markAmoOrderSubmissionFailed(id, {code:"SYMPHONY_REJECTED", detail: <raw message>})` | unit |
| TC12 | 200 but missing `AppOrderID` (existing behavior, now coded) | Symphony 200, no `result.AppOrderID` | `markAmoOrderSubmissionFailed(id, {code:"SYMPHONY_RESPONSE_MISSING_ORDER_ID", ...})` | unit |
| TC13 | Golden: real `CIRCUIT_LIMIT`/`INSTRUMENT_STATE`/`SECURITY_NOT_ALLOWED` catalog patterns don't get misclassified as 404-ambiguous | Symphony rejection bodies matching those three catalog patterns | classified as `SYMPHONY_REJECTED`, never `SYMBOL_BANNED` or the escalated code (those are 200/4xx-non-404, not 404) | golden/unit |
| TC14 | `resolveOrderErrorMessage` continues to render `SUBMISSION_FAILED` reasons for orderbook display | a `SUBMISSION_FAILED` row with `raw_response.reason.detail` matching a catalog pattern | existing `order.repositories.ts:126`/`orderbookRead.service.ts:86` path renders the catalog's `user_message`, unaffected by the `code`/`detail` restructuring | integration |
| TC15 | Idempotent re-tick | scheduler tick runs twice for the same already-`SUBMISSION_FAILED` row (e.g. after a crash/retry) | second tick is a no-op — row no longer in the `QUEUED` page query (Flow 2's existing `getQueuedAmoOrders` already filters by status) | integration |
| TC16 | Leader-lock already prevents concurrent double-processing | two scheduler instances tick concurrently | STG's existing `redisSetNxToken(LOCK_KEY, ...)` (`amoOrderQueueScheduler.ts:79-84`) means only one runs the ban-check/escalation logic per tick — **confirmed pre-existing, this flow adds no new concurrency risk** | regression check, not new test |
| TC17 | Live: `GET /instruments/bansymbol` shape confirmation | real call via `symbolRepository.banSymbol`, read-only | confirms the actual response shape (§1 open question) — **prerequisite to building TC01-04 for real, not just against a guessed fixture** | live — must run before implementation, not after |

## 5. Test Files

- `src/tests/amoSymbolEligibility.test.ts` (new) — TC01-04, TC07
- `src/tests/amoOrderQueueScheduler.test.ts` (new, Flow 2's file — this flow contributes TC05-06, TC08-12 as cases into it once Flow 2's scheduler exists)
- `src/tests/orderErrorMessages.test.ts` (existing, `main`) — extend with TC13-14
- Still needed before any of this is buildable for real: TC17 (live shape confirmation) — everything else is designed against an assumed shape until that lands.

Coverage gate: 99% lines/branches on `checkAmoSymbolEligibility` and the escalation-classifier function, scoped to this flow's diff (not repo-wide, not Flow 2's unrelated scheduler plumbing).

## 6. Property tests — fast-check

Two pure-logic candidates, both called out explicitly per the instructions to property-test the 404-ambiguity classifier:

1. **`checkAmoSymbolEligibility`**: for any generated ban list (array of arbitrary instrument identifiers, including the empty list and malformed entries) and any generated `AmoSymbolEligibilityCheck`, the result is `eligible:false` iff the generated instrument genuinely appears in the generated list under whichever key the real shape turns out to use (§17 locks this down post-TC17) — and never throws.
2. **The 404-escalation classifier** (`main` has nothing to touch yet, so this is a spec for Flow 2's eventual function, written against now): for any sequence of ticks with a generated mix of `404` and non-404 outcomes, the classifier escalates to `SYMPHONY_404_AMBIGUOUS_ESCALATED` if and only if the **most recent N ticks, with N the configured threshold, were all 404 while `session === "AMO"`** — property: monotonic (adding one more 404 past the threshold never un-escalates; a single success anywhere in the window resets the streak to zero, confirmed by generating sequences with an interleaved success and asserting the counter restarts from that point).

## 7. Mutation testing — Stryker

Scope to `checkAmoSymbolEligibility` and the escalation classifier once built. Threshold 80%. Must explicitly cover the **off-by-one on the escalation threshold** (`>=` vs `>` on the consecutive-404 count) — exactly the kind of boundary mutation that caused the real bug class this whole Solution Doc section is about (a silent "stays QUEUED forever" failure mode).

## 8. Static analysis beyond lint

- Apply the `typescript-best-practices` skill's rules to every touched file.
- `checkAmoSymbolEligibility`'s `banList: unknown` parameter stays `unknown`, not `any`, until TC17 confirms the real shape — narrowed with a type guard at that point, not assumed.
- `ts-prune` — no new dead exports expected (`checkAmoSymbolEligibility` is consumed by Flow 2's scheduler).
- `madge --circular` — check `symbol.repositories.ts` → scheduler import doesn't create a cycle back through `order.repositories.ts` (both currently import independent utilities; worth a check once Flow 2's scheduler actually imports `symbolRepository`, since today nothing in the order path imports anything from `symbol.repositories.ts`).
- `depcheck` — N/A, no new deps.

## 9. Golden/snapshot tests on Symphony payloads

This is the strongest golden-test candidate in this flow, called out explicitly: freeze a fixed set of Symphony `/orders` response/error shapes and assert the classifier's verdict on each, so any future drift in Symphony's error shape shows as a reviewed snapshot diff instead of a silent misclassification:
- A genuine BOD/EOD-gap 404 (today's only observed 404 cause) → stays `QUEUED`.
- A hypothetical banned/delisted-symbol 404 (shape **unconfirmed** — this is exactly the ambiguity §17 is about; golden-tested against a placeholder shape now, replaced once/if Symphony's integration owner confirms a real one).
- The four existing catalog patterns most adjacent to this flow (`CIRCUIT_LIMIT`, `INSTRUMENT_STATE`, `SECURITY_NOT_ALLOWED`, `AMO_STOPPED` — `migrations/20261123000000_create_tk_order_error_catalog.sql:69,65,44,74`) as non-404 rejection bodies → `SYMPHONY_REJECTED`, catalog still renders the right `user_message` at read time.
- A 200 response missing `AppOrderID` → `SYMPHONY_RESPONSE_MISSING_ORDER_ID`.

## 10. Idempotency / replay tests

The scheduler's existing leader lock (STG `amoOrderQueueScheduler.ts:79-84`) already prevents concurrent double-processing of the same row (TC16, not a new risk this flow introduces). The new concern specific to this flow: the 404-streak counter must not be corrupted by a scheduler restart mid-streak. With the no-migration, log-row-counting design (§3), this is naturally idempotent — counting existing `tk_orders_logs` rows survives a process restart for free, unlike an in-memory counter would. fast-check test: generate scheduler "restart" points mid-sequence and assert the counted streak is identical to the same sequence run without a restart.

## 11. TLA+ model — applicability note

N/A to model standalone. This flow adds two transitions to the state machine Flow 2 owns and should model (`QUEUED → SUBMITTING → {CONFIRMED | CONFIRM_FAILED | SUBMISSION_FAILED}`, plus the existing stale-`SUBMITTING` reclaim, STG `order.repositories.ts:786-815`): a new `QUEUED → SUBMISSION_FAILED` edge taken pre-submission (banned symbol, no Symphony call made at all) and a new `QUEUED → SUBMISSION_FAILED` edge taken after N consecutive 404s (as opposed to the existing `QUEUED → QUEUED` self-loop on an ordinary 404). Recommend amending Flow 2's TLA+ model with these two edges when it's built, rather than this flow building a separate model for a two-edge addition.

## 12. Live verification script

Two different live-verification needs, with different constraints:

- **Fix (a)'s ban-list shape (TC17):** read-only, no order placement needed or wanted — call `symbolRepository.banSymbol` (or `GET /banSymbol` directly) against prod, inspect the real response shape, confirm the matching key. This is safe to run as often as needed; it's the existing display endpoint, unchanged.
- **Fix (a)'s actual block behavior:** genuinely hard to live-test safely — it would require a real AMO order queued against a symbol **currently on Symphony's ban list**, which by definition isn't a symbol anyone should be placing a test order on. Recommend: do **not** attempt a live "place against a banned symbol" test. Verify the classifier purely via TC01-04 (unit) plus TC17 (confirms the real list shape those units should assume) — the live/place-and-cancel pattern from Flow 1 (§12, Firoz's account) doesn't apply here because the whole point is to never submit in this case.
- **Fix (b)'s escalation timing:** also impractical to synthesize live — it depends on reproducing an actual multi-tick BOD/EOD gap window overnight. Recommend a staging-only passive observation during a real overnight AMO cycle once Flow 2's scheduler exists (watch real 404 streaks and confirm the threshold doesn't false-positive against the normal gap), rather than a scripted live test.

## 13. Contract fuzzing against Symphony response shapes

Different in kind from Flow 1's live-only fuzzing, and worth calling out as a genuine strength of this flow: the fuzz target here is a **pure local classifier function**, not a live network call, so fuzzing is not constrained by "no sandbox exists." Generate malformed/edge-case Symphony response and error-body shapes (missing `result`, missing `AppOrderID` but `result` present, non-JSON error bodies, status codes adjacent to 404 like 400/403/410, deeply nested or truncated error messages) and run them through the classifier repeatedly in CI — no live server touched, no cancellation/reversal needed, safe to run continuously (unlike Flow 1's §13, which is a bounded manual batch against live Symphony).

## 14. Verification loop (order of execution)

unit (TC01-04, TC08-12) → property (fast-check, §6) → mutation (Stryker, §7) → static analysis (§8) → golden/snapshot (§9) → idempotency/replay (§10) → contract fuzzing (§13, can run in CI, not gated on live access) → integration (TC05-07, TC13-16, inside Flow 2's scheduler once it exists) → live (TC17, read-only, run first since it unblocks the "assumed shape" caveat on everything above it) → manual Plannotator review.

Status: nothing implemented yet (plan-only per instructions). TC17 is the one item that should run **before** implementation starts, not as part of the usual post-build loop, since the ban-list shape is currently unverified and several unit tests above are written against a placeholder shape.

## 15. Rollout

New env flag: `AMO_SYMBOL_BAN_CHECK_ENABLED` (default `false` until TC17 confirms the shape and the matching predicate is built against something real, not a guess) — lets this be killed independently of `ENABLE_AMO`/`ENABLE_MARKET_CLOSE_CHECK` if the ban-list matching turns out to have false positives blocking legitimate queued orders. No DB migration for fix (a). Fix (b)'s escalation threshold (`N` consecutive 404s) ships as a plain constant initially (same pattern as STG's existing `STALE_SUBMITTING_RECLAIM_SECONDS`, `amoOrderQueueScheduler.ts:24`) — move to `tk_market_config` later only if it needs to vary without a deploy (consistent with Flow 1 §19's broader note that these timing constants belong in that table eventually). No migration for the no-migration counter option (§3); the column-based upgrade path, if ever taken, is additive only.

## 16. Design — BAN_SYMBOL pre-submission consult (fix a)

**Where it plugs in:** inside Flow 2's `retryQueuedOrder`, after the existing timing gate (`checkMarketOpenWithAmo(...).session === "AMO"`, STG `amoOrderQueueScheduler.ts:32-36`) and before the `axios.post` to `/orders` (`:50-54`). A banned symbol never reaches Symphony at all under this design — cleaner than relying on Symphony's error shape, per the Solution Doc's own recommendation.

**Fetch once per tick, not per row:** `processQueuedAmoOrders` already pages through rows (STG `:97-115`). The ban list should be fetched once at the top of each tick (one `symbolRepository.banSymbol` call, which is itself Redis-cached 24h, `symbol.repositories.ts:8,39`) and passed into `checkAmoSymbolEligibility` for every row in that tick's pages — avoids N redundant cache reads per tick for a list that doesn't change intra-tick.

**Cache-staleness risk, named explicitly:** the 24h TTL (`symbol.repositories.ts:8`) means a symbol banned mid-afternoon could still read as "not banned" from a cache populated that morning, for up to 24h. Given this flow's whole premise is the overnight 4pm-queue-to-9am-release gap, this isn't negligible. Two options: (1) the scheduler's ban check always does a cache-bypassing fetch (cheap — it's once per 2-minute tick during the AMO window, not per-order), or (2) reduce `BAN_SYMBOL_TTL` for all consumers. Recommend (1) — adding a `forceRefresh` parameter to `symbolRepository.banSymbol` used only by the scheduler's call site, leaving the display endpoint's existing 24h-cached behavior untouched (smallest diff, no regression risk to the unrelated `GET /banSymbol` consumer).

**Reusing the error-catalog pattern instead of inventing a new one:** `resolveOrderErrorMessage`/`OrderErrorRule` (`src/utils/orderErrorMessages.ts`) already does "match a reason against a rules table, get back a user-facing message," with a 5-minute cache and three match types (`contains`/`code`/`regex`). Rather than building a separate mapper for turning `SYMBOL_BANNED`/`SYMPHONY_404_AMBIGUOUS_ESCALATED` into orderbook-display copy, add catalog rows for these new codes (new `match_type` could key on the structured `code` directly rather than pattern-matching free text, since this flow controls the `code` value at write time) and let the existing read-time path (`order.repositories.ts:126`, `orderbookRead.service.ts:86`) render them — no new display mechanism needed (YAGNI).

## 17. Design — resolving the 404-ambiguity risk (fix b)

**What needs Symphony-vendor confirmation (not buildable locally):** ask Symphony's integration owner whether a banned/suspended/delisted-instrument order rejection returns a **distinct** signal from the plain BOD/EOD-gap 404 — a different HTTP status (e.g. 400/403/410), a distinct error code in the body, or anything else that doesn't collide with "still restarting." If such a signal exists, it should become the primary classifier input and the escalation counter below becomes a pure safety net instead of the primary mechanism. This is the right fix if available — it resolves the ambiguity instantly instead of after a timeout window, and the Solution Doc explicitly calls this out as needing vendor confirmation, not a code-only fix.

**What's buildable locally today, without waiting on that confirmation:** a consecutive-404-count escalation, bounded by Flow 1 §19's own timing reference table. Symphony's BOD completes somewhere in a ~07:10-07:45 range (review-stated, not in code, per Flow 1 §19), and `AMO_STOP_TIME` is `08:58`. So any 404 occurring while `session === "AMO"` (i.e. after Symphony's own AMO-acceptance window has genuinely opened, STG's existing gate) that **persists past a conservative number of ticks** is no longer plausibly "still in BOD/EOD startup" — it's something else, and should stop looking identical to a timing retry. Concrete threshold proposal: 5 consecutive 404 ticks at the existing 2-minute cadence (`cron.schedule("*/2 * * * *")`, `amoOrderQueueScheduler.ts:128`) = 10 minutes — chosen as comfortably past the stated BOD-complete range's upper bound once the `session === "AMO"` gate has already confirmed the window is open, not a guess at an arbitrary round number. This value is a constant to tune, not a hardcoded assumption to trust blindly — flagged in §15 as the thing to move to config if it needs retuning without a deploy.

**Interaction between the two:** if Symphony later provides a real disambiguating signal, the escalation counter stays as a secondary safety net (handles cases the vendor signal itself might miss or mis-report) rather than being removed — cheap to keep, and it's the only one of the two fixes that ships without depending on an external party's timeline.

## 18. Example request/response

No new HTTP endpoint is added by this flow; the existing `GET /banSymbol` is unchanged. Shown here for completeness, since it's the data source the new internal check depends on:

```bash
curl -X GET https://stag-api.trackk.in/banSymbol \
  -H "Authorization: Bearer <jwt>"
```
Response shape today: **unverified** (§1, §12 TC17) — passed straight through from Symphony as `responseData.result` (`symbolController.ts:30`), with no type or fixture anywhere in this codebase to show here honestly instead of inventing one.

**Internal classifier call, once built (not an HTTP contract — shown for the contract reviewer, per the "strict typed req/resp" bar):**
```ts
const banList = await symbolRepository.banSymbol(/* forceRefresh */ true);
const verdict = await checkAmoSymbolEligibility(
  { exchangeSegment: row.exchangeSegment, exchangeInstrumentID: row.exchangeInstrumentID, tradingSymbol: row.tradingSymbol },
  banList,
);
if (!verdict.eligible) {
  await orderRepository.markAmoOrderSubmissionFailed(row.id, {
    code: "SYMBOL_BANNED",
    detail: `Instrument ${row.exchangeInstrumentID} matched ban list entry: ${verdict.matchedOn}`,
  });
  return; // Symphony /orders is never called
}
```

**Frontend reality check (per the brief's "skip unless something jumps out" instruction — something did):** checked `trackk_new` (`trading-stag` branch). `order_response_parser.dart:36-52` shows the app today only ever surfaces the backend's raw `message`/`CancelRejectReason` string verbatim on a rejection — no special-cased UI for suspended/delisted/circuit-limit/price-band, and `grep -rn "SUBMISSION_FAILED"` across that repo returns nothing. This confirms there is no existing app-side handling to preserve or break: whatever `user_message` the error-catalog mapping (§16) produces for `SYMBOL_BANNED`/`SYMPHONY_404_AMBIGUOUS_ESCALATED` will simply be the first message the app has ever shown for these cases, surfaced through the same generic path it already uses for every other rejection reason today. No frontend work is implied or scoped by this finding — noted per the brief's instruction, not proposed as new scope.

## 19. Open questions summary

1. **Needs Symphony-vendor confirmation:** does a banned/suspended/delisted-instrument rejection carry a distinct signal from the BOD/EOD-gap 404 (§17)? This is the one item genuinely outside this team's control.
2. **Needs one live, read-only call (TC17):** the actual shape of `/instruments/bansymbol`'s response — blocks building `checkAmoSymbolEligibility`'s real matching predicate; every unit test above is written against a placeholder shape until this lands.
3. **Needs a quick confirmation, not a blocker:** whether any tool outside this repo reads `tk_orders_logs.raw_response` and expects `reason` as a bare string rather than the new `{code, detail}` shape (§2) — grep inside this repo found no reader, but that only covers this repo.
4. **Product/ops decision, not engineering:** the exact escalation threshold (5 ticks / 10 minutes proposed, §17) and whether `AMO_SYMBOL_BAN_CHECK_ENABLED` rolls out gated or straight to `true` once TC17 lands.
5. **Added round-2 — analytics mapping gap, not yet solved by this document or Flow 2:** this flow's `AmoSubmissionFailureReason` codes (`SYMBOL_BANNED`, `SYMPHONY_404_AMBIGUOUS_ESCALATED`, etc.) are currently consumed only by `resolveOrderErrorMessage` for orderbook read-time display — they never reach the PRD §11 analytics pipeline (`order_placement_failed`'s coded `reason` property: `market_closed`/`insufficient_funds`/`price_band`/…). The frontend's `order_placement_failed` event (`order_failure_details.dart`) is populated synchronously from the live placement HTTP response — an AMO release failure happens asynchronously, hours later, with no HTTP response to hook an event off of. Neither this flow nor Flow 2 (as currently designed) proposes a mechanism to fire this analytics event at release time. A backend-side server-to-server Mixpanel track call (precedent: `src/jobs/giftEligibilityReconcileJob.ts`) is the likely shape, fired from wherever Flow 2's scheduler reaches a terminal `SUBMISSION_FAILED`/`CONFIRM_FAILED` state, with an explicit mapping table from this flow's `AmoSubmissionFailureReason` codes to PRD §11's vocabulary. Flagged as an open dependency on Flow 2, not solved here.
6. **Added round-2 — §12's live-test curl path doesn't match the route cited elsewhere in this document.** Minor, fix before Plannotator review: use the actual registered route (confirmed `POST /api/order/basket-order`, `orderRoutes.ts:20` + `index.ts:81`) consistently.
7. **Added round-2 — Gold & Silver (PRD §5) is not addressed by this flow.** Confirmed silent, same as Flow 9 — noted here so the gap is tracked from both documents that were checked for it, not just one.

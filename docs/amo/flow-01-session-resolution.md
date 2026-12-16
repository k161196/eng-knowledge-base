# Flow 1: Session resolution / placement

Links back to: Solution Doc §1 (https://trackkapp.atlassian.net/wiki/spaces/~/pages/44630027)

Jira: ENG-847 (story, under epic ENG-846). Branch: `ENG-847-amo-flow-1-session-resolution`, cut from `origin/main`.

**Branch note (corrected):** `main` had no Trackk-side AMO queue at all before this branch — `isAMO` on main only let a request through to Symphony's own broker-side AMO storage during a hardcoded window; there was no `QUEUED` status, no queueing repository function, no release scheduler. The STG branch has an *independently evolved*, structurally different AMO design (different file layout, different function names, `checkMarketOpenWithAmo`/`resolveMarketSession`/`tryQueueAmoOrder`) that was **not merged** — reconciling the two would mean resolving 16 real conflicts across overlapping CAS/session logic that evolved separately on each branch. This plan was rewritten to describe what's actually implemented **fresh on `main`**, grounded in `main`'s real files (`marketCalendarCheck.utils.ts`, `orderController.ts`, `order.repositories.ts`), not the STG design. The function names/line numbers below are from `main`, not STG.

## 1. Scope

Decides, at single-order placement time, whether the request falls in: regular open hours, the broker's AMO storage window (existing `session:"AMO"` behavior, unchanged), the AMO_BATCH_GAP (new — the ~10 minute window between market close and the broker's AMO storage window opening, and the equivalent CAS post-close hold), or genuinely closed (pre-open freeze / holiday / weekend — unchanged, still a hard reject). AMO_BATCH_GAP now queues instead of rejecting.

Touched functions (all on `main`):
- `src/utils/marketCalendarCheck.utils.ts:179` — `checkMarketOpenFromFile(orderContext, now)` — now tags the batch-gap case with `session: "AMO_BATCH_GAP"` instead of a plain `isOpen:false`
- `src/controllers/orderController.ts:533` — `makeOrderEntry` — branches into queueing when `session === "AMO_BATCH_GAP"`, else unchanged (live submit or hard reject)
- `src/repositories/order.repositories.ts` (new) — `createQueuedAmoOrder(orderRequest, requestUuid, externalPayload)`

**Also in scope per review feedback, not yet implemented — see §16**: the app-facing `GET /api/v1/market/session` endpoint (`src/controllers/marketSessionController.ts` → `src/utils/marketSession.utils.ts`) has **no AMO concept at all** — a completely separate session model from the order-placement check above, and it currently shows plain `CLOSED` through the entire AMO_BATCH_GAP and broker-AMO-window stretch (15:30 today through 09:00 the next trading day). An app user placing an AMO order during this flow's queueing window sees the app's own session banner say the market is just "closed", with no indication their order queued or when it'll reach the exchange. Flagged by review as part of Flow 1's scope — design and open question in §16, not yet implemented pending a decision on a status-semantics regression risk found while investigating it.

**Out of scope, explicitly not this flow:** releasing/submitting queued orders at market open (Flow 2 — no scheduler exists yet, a queued row currently has nothing that submits it).

**Gaps added per round-2 validation (PRD + Figma cross-check), not yet implemented:**

- **AMO window does not vary by order type or CAS-eligibility, and PRD §6 requires it to.** PRD's table gives different AMO-entry cutoffs by order type and CAS-eligibility (Delivery market 15:30/15:36 non-CAS/CAS, Delivery limit 15:30/15:38, Intraday 15:15/15:15). `main`'s code has exactly one global `AMO_START_TIME`/`AMO_STOP_TIME` pair (§1 above) with no CAS or order-type branching at the AMO-acceptance boundary itself — confirmed `isCasStock`/`isCasStockInMaster` (`casContext.utils.ts`) is wired only into the existing CAS closing-auction cutoff, never into `isInAmoWindow`. This needs new `tk_market_config` keys per CAS/order-type before this flow is PRD-complete — tracked here as an explicit, unimplemented scope item, not just a numeric bug (the 15:26-vs-15:40 `AMO_START_TIME` error above is a separate, second bug layered on top of this one).
- **"AMO scheduled" notification (PRD §10) never fires today.** `notifyFromApiResponse` (`src/utils/notification.utils.ts`, enum includes `order-placed`) is called from every other `makeOrderEntry` success path, but the `queueAsAmo` branch (`orderController.ts:603-611`) returns at line 611 **before** reaching it — confirmed by direct read. Queuing an AMO order today fires zero in-app notification, despite PRD §10 requiring one ("AMO scheduled — in-app"). Fix: call `notifyFromApiResponse` (or an AMO-specific variant) before returning from the `queueAsAmo` branch, using the existing `order-placed`-shaped mechanism rather than inventing a new one. (Release-time notifications — executed/partially executed/rejected/cancelled — are Flow 2's responsibility via the existing `postbackRepository.ts` `NOTIFY_STATUSES` pipeline, not this flow's.)
- **Gold & Silver order screens (PRD §5 scope) are untested, not unsupported.** Gold/Silver order placement (`lib/features/gold_etf/utils/gold_etf_invest.dart`) routes through the same shared Amount First/Classic widgets and the same `/order-entry` endpoint this flow already intercepts, keyed by `exchangeSegment`/`productType` generically — there is no equity-only gate in `checkMarketOpenFromFile`. This flow's engine almost certainly already covers Gold/Silver AMO by construction, but nobody has written a test confirming it. Add one explicit test case (a Gold/Silver-segment `isAMO:true` request queues correctly) rather than leaving this as an untested assumption — see TC19.

**Resolved (was "critical finding, needs confirmation" in earlier revisions) — confirmed with evidence, not guessed**: review attached a screenshot of the actual live RMS automation config (the system that runs the broker's own "Start/Stop Storing AMO"/"Place AMO" rules), saved at [`assets/rms-amo-automation-config.png`](assets/rms-amo-automation-config.png). It shows, verbatim, per segment:
- **Start Storing AMO** — BSECM, NSECM, BSEFO, NSEFO — all at **15:26:00** (3:26:00 PM)
- **Stop Storing AMO** — BSEFO, BSECM, NSEFO, NSECM — all at **08:58:00** (matches `AMO_STOP_TIME` exactly — correct, no change needed)
- **Place AMO** (stored AMOs sent to exchange) — NSECM, NSEFO, BSECM, BSEFO — all at **09:00:00** (matches the existing code comment exactly — correct)
- Same screenshot also shows MIS auto-square-off/pre-auto-square-off automation at 15:14/15:15/16:00 for Cash and Derivative segments, corroborating `CUTOFF_INTRADAY_SQUARE_OFF="15:14"`.

**This means `AMO_START_TIME = "15:40"` in `marketCalendarCheck.utils.ts:73` is confirmed wrong — the real, configured value is `15:26`, a 14-minute discrepancy.** Every order placed with `isAMO:true` between 15:26 and 15:40 today is being needlessly queued by this flow's new `AMO_BATCH_GAP` logic (or, before this flow, flatly rejected) when the broker would in fact have accepted it directly. **This is now a confirmed bug to fix, not an open question** — tracked for the next code-work session on this branch (not fixed in this round per the current "plan first, no code" instruction). `AMO_STOP_TIME`/`09:00` release time both check out as already correct.

**Also surfaced by review — a second, unrelated timing gap**: Symphony's own EOD (End of Day) processing must finish before 07:00, the Symphony server restarts at 07:00, and BOD (Beginning of Day) processing runs after that — **during this EOD-to-BOD window, Symphony's API does not work at all**, independent of the AMO acceptance window. This has no current representation anywhere in this codebase (not in `marketCalendarCheck.utils.ts`, not in `marketSession.utils.ts`). It matters most for **Flow 2** (the not-yet-built release scheduler) — a naive "release queued orders at market open" job could try to submit right as Symphony is mid-restart. Noted here since it surfaced in this flow's review, owned by Flow 2's plan.

## 2. API Contract

Schema: `src/contracts/order.contract.ts:23` — `MakeOrderEntrySchema` (interface `MakeOrderEntryRequest`, lines 5-19).

| Field | Type | Required | Source | Validation |
|---|---|---|---|---|
| clientID | string | Y | client | — |
| userID | string | N (schema) | client, optional | **Now validated, not silently discarded** — if sent, must equal `clientID` or the request is rejected `400 VALIDATION_FAILED "userID must match clientID"` (implemented). Server always writes `userID = clientID` downstream regardless. |
| exchangeSegment | string | Y | client | — |
| exchangeInstrumentID | number | Y | client | — |
| productType | string | Y | client | — |
| orderType | string | Y | client | — |
| orderSide | string | Y | client | — |
| timeInForce | string | Y | client | — |
| disclosedQuantity | number | Y | client | min 0 |
| orderQuantity | number | Y | client | positive |
| limitPrice | number | Y | client | min 0 |
| stopPrice | number | Y | client | — |
| tradeType | string | N | client | enum: amount-first, classic, quick_trade, ladder, basket, position, other |
| selection_id | number | N | client | — |
| isAMO | boolean | N (schema) | client, honoured only when `ENABLE_AMO=true` (`resolveAmo`, `orderController.ts:73`) | When the flag is off, a client-sent `isAMO` is silently ignored (normalized to `false`) — **this stays silent by design**, it's a feature flag, not a caller error, so it must not reject requests from clients that defensively always send `isAMO`. |
| tradingSymbol | — | — | **not in the contract type at all**, despite being read by `order.repositories.ts` (`placeOrder`, and the new `createQueuedAmoOrder`) — a pre-existing gap, found while removing `any` from the new repository function's signature. Not fixed here (would touch the shared contract, out of this flow's diff); flagged for the contract-hardening follow-up. |

**Decision on §2's original "throw on overwrite" question**: two different fields, two different answers.
- `userID`: now hard-validated — a mismatch is a client bug (there's no legitimate reason for it to differ from `clientID`), so it 400s rather than silently overwriting.
- `isAMO`: stays silent when `ENABLE_AMO=false` — this is a feature-flag gate, not a data-integrity check, and erroring here would break any client that always sends `isAMO` defensively while the feature is rolling out.

**New field proposed, not yet implemented — idempotency key (§10)**: `idempotencyKey?: string`, optional now, to become required once the app version that sends it is the enforced minimum (gate TBD, see §10).

Responses:
- `202 AMO_ORDER_QUEUED` — `orderController.ts` (new) — when `session === "AMO_BATCH_GAP"`
- `400 marketBlockedResponse` — unchanged — when `!market.isOpen` and not the batch gap (CLOSED / pre-open freeze / holiday / weekend)
- `400 VALIDATION_FAILED "userID must match clientID"` — new
- Live-submission responses — unchanged existing Symphony pass-through

**Contract finalized against frontend review (confirmed in `api-contract-changes.md`, same decision applies here) — minimal diff over today's shape, not a new wrapper:**
- The queued (`202`) response keeps the exact same `payload.result` shape the app already parses (`{AppOrderID, OrderStatus}`), just with `AppOrderID: null` and `OrderStatus: "AMO_ORDER_QUEUED"` — the app's existing `data.result.AppOrderID`/`OrderStatus` read path needs no new branching.
- `requestUuid` is added as a sibling field on `payload` (next to `result`, not inside it), and is sent on **every** order-entry response — live (regular hours, live AMO window) and queued alike — not only the queued path. Every order gets a `requestUuid` at request time regardless of outcome.
- See §20 below for the corrected example bodies for all three outcomes.

## 3. State/Data changes

None — `tk_orders`/`tk_orders_logs` columns unchanged (`order_status` is a free-text column already holding non-enumerated values like `"PLACED"`, `"MODIFIED"`; `"QUEUED"` is just a new value in it, not a schema change). `is_amo` column already existed, already used by `PENDING_AMO_SQL`/orderbook visibility logic (`src/utils/orderAdmission.ts`), unaffected.

**Added per round-2 validation — internal status → PRD user-facing label mapping.** PRD §8 and the Figma dev-ready mockups both define exactly six user-facing order states: Scheduled / Pending / Executed / Partially executed / Rejected / Cancelled. This flow introduces exactly one new internal value and nothing in this doc previously stated how it maps:

| Internal `order_status` | PRD/Figma user-facing label | Owning flow |
|---|---|---|
| `QUEUED` | **Scheduled** | this flow |
| `SUBMITTING` | **Scheduled** (still, until resolved — not a distinct user-facing state) | Flow 2 |
| any live broker status (`OPEN`, `TRIGGERED`, `PARTIAL`...) | **Pending** / **Partially executed** | existing, unchanged |
| `FILLED` | **Executed** | existing, unchanged |
| `SUBMISSION_FAILED`, `CONFIRM_FAILED`, broker `REJECTED` | **Rejected** | Flow 2 |
| `CANCELLED` | **Cancelled** | existing, unchanged |

This mapping lives logically at the orderbook-read/frontend-status-badge layer (Flow 4's scope, not a new field this flow writes), stated here because `QUEUED` is the value this flow introduces and no other document defined its label. Partial-fill handling for an AMO order *after* it reaches the broker (PRD's "Partially executed") is not special — once `confirmQueuedAmoOrder` (Flow 2) writes the broker's initial ack, subsequent fills flow through the existing, unmodified postback pipeline (`postbackRepository.ts`) exactly like any non-AMO order; nothing in this flow or Flow 2 needs to model partial fills specially.

## 4. Test Cases

Grounded in the actual constants in `marketCalendarCheck.utils.ts` (not memory): `MARKET_OPEN_TIME="09:15"`, `CUTOFF_DEFAULT="15:30"` (CNC/delivery, and anything unmatched), `CUTOFF_INTRADAY="15:10"` (MIS, any segment), `CUTOFF_FNO="15:30"` (NRML on a derivative segment: NSEFO/BSEFO/MCXFO/NCDEX/NSECD/BSECD), `CUTOFF_POSITION_CONVERSION="15:10"`, `CUTOFF_INTRADAY_SQUARE_OFF="15:14"`, `AMO_START_TIME="15:40"` (**confirmed wrong — see §1, real value is 15:26**), `AMO_STOP_TIME="08:58"` (confirmed correct).

| ID | Scenario | Input | Expected | Type |
|---|---|---|---|---|
| TC01 | Regular hours, non-FNO (CNC) | NSECM/CNC, `now` 15:11 | `isOpen:true` | unit |
| TC02 | Regular hours, FNO (NRML) | NSEFO/NRML, `now` 15:11 | `isOpen:true` | unit |
| TC03 | MIS cutoff passed, market still open | NSEFO/MIS, `now` 15:11 | `isOpen:false`, MIS-specific message, no AMO session tag | unit |
| TC04 | Non-FNO default cutoff (15:30) passed, before AMO gap | NSECM/CNC, `now` 15:29 | `isOpen:true` | unit |
| TC05 | **AMO_BATCH_GAP start** — just after close, isAMO requested | NSECM/CNC, `isAMO:true`, `now` 15:31 | `isOpen:false`, `session:"AMO_BATCH_GAP"` | unit (implemented, `amoBatchGap.test.ts`) |
| TC06 | AMO_BATCH_GAP end boundary (15:39 vs 15:40) | `isAMO:true`, `now` 15:39 vs 15:40 | 15:39 → `AMO_BATCH_GAP`; 15:40 → `isOpen:true, session:"AMO"` | unit (implemented) |
| TC07 | Same gap, `isAMO` not requested | `now` 15:31, no `isAMO` | `isOpen:false`, no session tag (unchanged CLOSED) | unit (implemented) |
| TC08 | MIS cutoff gap (15:10) is not mistaken for the AMO gap | NSEFO/MIS, `isAMO:true`, `now` 15:11 | no session tag — `cutoff.label` is set so the AMO_BATCH_GAP condition must not fire | unit (implemented) |
| TC09 | Pre-open freeze (08:58-09:15) is not the batch gap | `isAMO:true`, `now` 09:00 | `isOpen:false`, no session tag | unit (implemented) |
| TC10 | CAS post-close hold | CAS-eligible stock, `isAMO:true`, during `cas.timings` hold | `isOpen:false`, `session:"AMO_BATCH_GAP"` | unit — **not yet added**, only the non-CAS gap is covered by the current test |
| TC11 | Holiday / weekend, isAMO requested | any `now` on a holiday or weekend, `isAMO:true` | **Corrected per review — this was wrong in the previous revision of this doc.** `isInAmoWindow()`'s `!isTradingDay(now)` check means AMO is accepted *all day, immediately* (`isOpen:true, session:"AMO"`) on a non-trading day — never queued, confirmed by the code's own comment (`marketCalendarCheck.utils.ts:71`: "Non-trading days are AMO all day"). | unit — **not yet added as its own assertion**, only implicitly true from the code path; needs an explicit test |
| TC12 | **Boundary race**: order sent client-side at 15:29:59, received server-side at 15:30:00+ | server `now` is what's evaluated, not client intent | server's receipt time decides the outcome — a request that was "sent before close" but arrives after is treated as post-close, same as any other request at that server time; this is existing, correct, time-of-receipt semantics, not a special case to special-case | unit — **not yet added**, flagged by review (§6) as worth an explicit test so the behavior is asserted, not just incidental |
| TC13 | Controller: AMO_BATCH_GAP → queue + respond 202 | place order during batch gap | `tk_orders` row `order_status="QUEUED"`, response `202 AMO_ORDER_QUEUED` | integration (implemented, `marketCutoffControllers.test.ts`) |
| TC14 | Controller: plain CLOSED (no session tag) → still rejects, not queued | market check returns `isOpen:false` with no session | `400 MARKET_CLOSED`, nothing queued | integration (implemented) |
| TC15 | Controller: `userID` mismatch rejected before queueing | `userID` ≠ `clientID`, batch-gap session | `400 VALIDATION_FAILED`, nothing queued | integration (implemented) |
| TC16 | Controller: `userID` matching `clientID` is accepted | `userID === clientID`, batch-gap session | queues normally | integration (implemented) |
| TC17 | `createQueuedAmoOrder` insert shape | any valid queued request | `app_order_id` stays null, `order_status="QUEUED"`, mirrored `tk_orders_logs` row with `event_type="AMO_ORDER_QUEUED"` | integration — **not yet added** as its own direct repository test (currently only exercised indirectly through TC13 via a mock) |
| TC18 | Live: place during AMO_BATCH_GAP on prod, minimal size | 1-share order, Firoz account | 202 queued | live — not yet run |
| TC19 | Gold/Silver-segment AMO queues correctly (added round-2 validation) | Gold ETF symbol, `isAMO:true`, `now` in AMO_BATCH_GAP | queues via the same `createQueuedAmoOrder` path as any equity order, `202 AMO_ORDER_QUEUED` | integration — **not yet added**, currently an untested assumption |

## 5. Test Files

- `src/tests/amoBatchGap.test.ts` (new) — TC05-TC09
- `src/tests/marketCutoffControllers.test.ts` (extended) — TC13-TC16
- Still needed: TC10 (CAS variant of the gap), TC12 (boundary-race assertion), TC17 (direct repository test, not just through the controller mock), TC18 (live), TC19 (Gold/Silver segment coverage)

Coverage gate: 99% lines/branches on the touched blocks of `marketCalendarCheck.utils.ts`, `orderController.ts` (`makeOrderEntry`), and the new `createQueuedAmoOrder` — scoped to this diff.

## 6. Property tests — fast-check

`checkMarketOpenFromFile` is the candidate: a pure function of `(orderContext, now)` → `MarketStatus`. Property: for any `now` across a generated multi-week window **that includes the real `MARKET_HOLIDAYS` map and `SPECIAL_SESSIONS` entries** (per review feedback — a generator that only covers ordinary trading days would miss exactly the dates where this logic is most likely to break), the returned `session` must be exactly one of `{undefined, "AMO", "AMO_BATCH_GAP", <special session type>}`, and the day's windows (pre-open freeze, open, MIS/FNO/default cutoffs, AMO_BATCH_GAP, AMO) must partition the day with no gap and no overlap.

**Transition edge case (review feedback)**: explicitly generate `now` values straddling 15:30 (market close) and 15:40 (AMO start) at second-level granularity, asserting the three-way split (open → AMO_BATCH_GAP → AMO) is exact and monotonic — this is the single highest-value property given the whole point of this flow is that boundary.

## 7. Mutation testing — Stryker

Scope to `marketCalendarCheck.utils.ts` and the `makeOrderEntry` queueing block. Threshold 80%. Must explicitly cover the **non-AMO to AMO window transition** raised by review: an order whose request lands exactly at the 15:30/15:40 boundaries (both the market-close cutoff and the AMO-start time) — these are exactly the off-by-one mutations (`<` vs `<=`) Stryker is good at catching and line coverage isn't.

## 8. Static analysis beyond lint

- Apply the `typescript-best-practices` skill's rules to every touched file (not just run `tsc --noEmit`) — per review feedback this needs to be an explicit step, not assumed from a clean type-check.
- **100% types status**: `createQueuedAmoOrder`'s signature was `any`-typed in the first draft; tightened to `MakeOrderEntryRequest & { userID: string; tradingSymbol?: string }` and `Record<string, unknown>` for the payload. The `tradingSymbol` addition surfaced the pre-existing contract gap noted in §2 — `tradingSymbol` isn't declared on `MakeOrderEntryRequest` at all even though multiple repository functions read it off the request object.
- `ts-prune` — no new dead exports expected
- `madge --circular` — no new imports introduced
- `depcheck` — N/A

## 9. Golden/snapshot tests on Symphony payloads

Freeze `externalPayload` as written into `tk_orders_logs.raw_payload` by `createQueuedAmoOrder` — any future change to what gets frozen at queue time should show as a snapshot diff.

## 10. Idempotency / replay tests

**Gap confirmed real** (review double-checked this isn't just a documentation claim): `request_uuid` is the only per-request identifier and nothing on the write path checks for an existing row with the same `request_uuid` before inserting — a client retry (timeout + resend) creates a second `QUEUED` row for the same intended order.

**Design proposed per review feedback**: introduce a client-supplied `idempotencyKey` on the contract (§2), used as the dedupe key — `createQueuedAmoOrder` checks for an existing row with the same key before inserting (same `INSERT ... ON CONFLICT` pattern `placeOrder` already uses for `app_order_id`, just keyed on `idempotencyKey` instead). Rollout: optional field now (older app versions keep today's behavior — no dedupe, documented as a known gap for them), **enforced (required) once a minimum app version is set** — the exact version gate is a product/mobile-team decision, not an engineering one, and isn't set yet.

fast-check test once built: generate N replays of the same `idempotencyKey` within a short window, assert exactly one `QUEUED` row results.

**Added per round-2 validation — this is PRD §9's "duplicate-submission guard on confirm tap," not a hypothetical.** Confirmed: `orderIdempotencyGuard` (`src/middleware/orderIdempotencyMiddleware.ts`), a request-level dedupe-by-`x-request-id` middleware, already exists and is already wired on `/basket-order` (`orderRoutes.ts:20`) — but **not** on `/order-entry` (`orderRoutes.ts:19`), the exact route this flow's AMO queueing lives on. Frontend-side, a reusable in-flight-request guard pattern already exists too: `lib/features/order_ladder/controllers/ladder_controller.dart:84,742-747` (`_isPlacingOrder` flag). But the Amount First screen — the PRD's own primary flow, and the one its §2 usage data is measured against — has no equivalent guard (`amount_first_order_controller.dart`, no `isSubmitting`/debounce found). Figma's dev-ready mockups confirm this is an acknowledged, designed-for case, not an edge case being waved off: a distinct "Amount first order screen cases" frame is explicitly titled *"when another order is being placed."* **Fix recommendation**: wire `orderIdempotencyGuard` onto `/order-entry` (same pattern as `/basket-order`) as part of this flow or as an explicit prerequisite to it, and flag the Amount First screen's missing frontend debounce to the app team — the backend `idempotencyKey` design above is the durable fix for timeout+retry; the existing middleware is a cheaper near-term stopgap for the common double-tap case specifically.

## 11. TLA+ model

N/A for this flow — no concurrent state machine here (that's flows 2/3/9). Session resolution is a pure, single-threaded time-window function.

## 12. Live verification script

Two-step OTP flow, confirmed working this session on both environments:
- Prod: `POST https://prod-api.trackk.in/kyc/v2/auth/verify_mobile_number` → `200` (confirmed live)
- Staging: `POST https://stag-api.trackk.in/kyc/v2/auth/verify_mobile_number` → `200` (confirmed live; the direct backend host `stag-backendkyc.trackk.in` is not reachable this way — the gateway host is the right path, mirroring prod's `prod-api.trackk.in` pattern)
- Second leg (`get_mobile_verification`, needs the OTP code) — not run yet.

**Design revised per review item 4**: earlier revisions of this doc had the script take an OTP typed in by a human, following this project's general stance of not extracting live credentials itself. Review's explicit instruction for *this test script specifically* is the opposite — "otp read form db no user provide it, its test so it should not failt for it" — i.e. a test-automation script that depends on a human watching for an SMS and pasting a code is exactly the kind of flaky-test-infra this review is pushing back on, and it's scoped to a known test account (Firoz), not a real user. Revised design: `scripts/get-test-token.ts --phone <n>` (no `--otp` argument) — it triggers `verify_mobile_number`, then reads the OTP itself from `tk_user_otp` (table confirmed by review) on `trackk_prod_db` (prod) / `trackk_stag_db` (staging) by phone number, most-recent row, and feeds it straight into `get_mobile_verification`. Not yet implemented (plan-only per current instruction to not write code); when built, it should use read-only DB credentials scoped to that one table if available, and the query should be `SELECT otp FROM tk_user_otp WHERE phone = ? ORDER BY created_at DESC LIMIT 1` or whatever the real schema calls these columns (unverified — schema not yet read).

Runner calls `POST /api/v1/order/order-entry` directly (corrected path — confirmed via `src/routes/orderRoutes.ts:19` + `src/routes/v1/index.ts:63`; no UAT exists — prod and staging are the only two real environments), Firoz's account, 1-share order, during an actual AMO_BATCH_GAP window, then cancels the resulting `QUEUED` row. Not run yet (TC18).

## 13. Contract fuzzing against Symphony (live server only)

**Corrected per review** (was originally marked N/A here, incorrectly): this flow's `makeOrderEntry` **does** call Symphony synchronously on its live-submission branch (unchanged from today, outside the AMO_BATCH_GAP case) — so contract fuzzing against the live `/orders` endpoint is in scope here, not deferred to Flow 2. **Flow 2 is the separate, not-yet-built release scheduler** — the piece that will submit a *queued* row to Symphony later, which doesn't exist yet, so there's nothing to fuzz there until it's built. Fuzzing plan: same live-server-only constraint as §12 (no sandbox) — a fixed, reviewed set of edge-case payloads, each placed with minimum size and immediately cancelled, same pattern as the Flow 8 GTT live test earlier in this project.

## 14. Verification loop

unit (TC01-TC12, TC10/TC12 still to add) → property (fast-check, §6) → mutation (Stryker, §7) → static analysis incl. typescript-best-practices (§8) → golden/snapshot (§9) → idempotency/replay (§10, pending the contract field) → integration (TC13-TC17) → contract fuzzing against live Symphony (§13) → live (TC18, manual trigger only) → manual Plannotator review.

Status: unit + integration for the core session/queueing logic are done and passing (`amoBatchGap.test.ts`, `marketCutoffControllers.test.ts` extensions); everything else in the loop is still pending.

## 15. Rollout

No flag needed for the queueing change itself — it only activates on the `ENABLE_AMO=true` + `ENABLE_MARKET_CLOSE_CHECK` paths that already exist. No migration. The idempotency-key field (§10) needs its own app-version gate, separately decided.

## 16. Market session API — AMO contract (review items 1, 5)

`GET /api/v1/market/session` (`marketSessionController.ts` → `marketSession.utils.ts`) is a second, **completely separate** session model from the one this flow changes — built later (TKK-811), deliberately not sharing code with `marketCalendarCheck.utils.ts` yet, and it has no AMO concept at all today.

**Confirmed this round: no app consumes this endpoint at all.** A full search of the mobile app (`trackk_new`, `trading-stag` branch) for `market/session`, `MarketSessionResponse`-shaped models, `currentSession`, `nextSession`, `orderWindow` found nothing — the app has never called this endpoint. (No separate web-app repo was found among this org's local checkouts to also check; treat "no known consumer" as strong, not absolute.) This matters directly for review item 2 ("won't break old frontend contract") — it substantially lowers the stakes of the regression risk found in the previous round, since there's no confirmed live consumer of the `status`/`sessions` fields today.

**Design superseded**: the previous revision proposed modifying `sessionsForNormalDay`'s existing session list, which risked silently changing the `UPCOMING`→`CLOSED` status semantics. **Replacing that with a purely additive design instead**, which sidesteps the regression question entirely rather than resolving it by committee: add a new, optional, top-level field to `MarketSessionResponse` — `amo` — without touching `today`/`status`/`currentSession`/`sessions`/`nextSession` at all. An old app version (or any future client) that doesn't know about this field simply never sees it; nothing existing changes shape or meaning.

**Proposed contract** (request unchanged):

Request: `GET /api/v1/market/session?exchange=NSE&segment=EQUITY&exchangeInstrumentID=2885` (all existing params, unchanged).

Response — existing fields unchanged, new additive field:
```json
{
  "serverTime": "...",
  "timezone": "Asia/Kolkata",
  "exchange": "NSE",
  "segment": "EQUITY",
  "today": { "...": "unchanged" },
  "nextSession": { "...": "unchanged" },
  "nextTradingDay": { "...": "unchanged" },
  "orderWindow": { "...": "unchanged, CAS-only, as today" },
  "amo": {
    "isAcceptingAmoNow": true,
    "state": "AMO",
    "batchGapWindow": { "startAt": "2026-12-15T15:30:00+05:30", "endAt": "2026-12-15T15:40:00+05:30" },
    "amoWindow": { "startAt": "2026-12-15T15:40:00+05:30", "endAt": "2026-12-16T08:58:00+05:30" },
    "nextTransitionAt": "2026-12-16T08:58:00+05:30",
    "cas": {
      "appliesToday": true,
      "sessionStart": "2026-12-15T15:30:00+05:30",
      "referencePriceEnd": "2026-12-15T15:31:00+05:30",
      "marketOrderCutoff": "2026-12-15T15:36:00+05:30",
      "limitOrderCutoff": "2026-12-15T15:37:50+05:30",
      "postCloseStart": "2026-12-15T15:50:00+05:30"
    },
    "brokerMaintenance": {
      "note": "Symphony EOD must finish before serverRestartAt; BOD runs after it. API is unavailable for the whole span — exact EOD-start and BOD-complete times are ops-only knowledge, not in code, so this is deliberately incomplete rather than guessed.",
      "serverRestartAt": "2026-12-16T07:00:00+05:30",
      "eodCompleteBy": "2026-12-16T07:00:00+05:30",
      "bodCompleteBy": null
    }
  }
}
```
- `state`: one of `"OPEN_MARKET" | "AMO_BATCH_GAP" | "AMO" | "PRE_OPEN_FREEZE"` — a dedicated enum for the AMO lens, not reusing `MarketStatusValue`, so it can't collide with or be confused for the existing `status` field's meaning.
- `isAcceptingAmoNow`: convenience boolean — true for `AMO` (broker storing immediately), false for `AMO_BATCH_GAP` (would queue) and `PRE_OPEN_FREEZE`.
- `batchGapWindow`/`amoWindow`: today's instances of the two windows, for the app to render "orders placed now will be sent to the exchange at 09:00" style copy.
- `cas`: per review item 1, shown in full here even though it's CAS-day-specific (`appliesToday:false` and the rest omitted/null on a non-CAS day) — mirrors the existing `orderWindow` field's data (§16 above), surfaced again inside `amo` so a client only reading this block gets the complete picture without cross-referencing `orderWindow`.
- `brokerMaintenance`: per review item 2 — exposes what's known (the 07:00 restart) and is explicit about what isn't (exact EOD-start/BOD-complete) rather than fabricating placeholder times. This block is informational for Flow 2's own scheduler logic/dashboards, not something the order-placement app necessarily needs to render to users.
- On holiday/weekend, `state` is always `"AMO"` with `isAcceptingAmoNow:true` all day, matching the corrected TC11 behavior.

**Still open**: this is a proposed contract for discussion, not yet implemented. Needs: (a) sign-off that the additive approach is acceptable instead of resolving the `UPCOMING` question, (b) whether `amo` should be entirely absent from the response when `ENABLE_AMO=false` (mirroring the order-placement feature flag) or always present with `isAcceptingAmoNow:false`.

## 17. Frontend contract reality check (review item 6)

Checked the actual mobile app (`trackk_new`, `trading-stag` branch, pulled to latest `origin/trading-stag` this round), not just the backend's Joi schema — this corrects a few assumptions made earlier in this doc and surfaces one major scope gap.

**Order-placement request, as the app actually builds it** (`lib/core/trading/data/order_payload_builder.dart:19-36`): `clientID, exchangeSegment, exchangeInstrumentID, productType, orderType, orderSide, timeInForce, disclosedQuantity (hardcoded 0), orderQuantity, limitPrice, stopPrice, userID, tradeType, selection_id`.
- `userID`: **confirmed always sent equal to `clientID`** (`_client`, the same value) — this directly validates the §2 mismatch-rejection decision: the app has never sent, and structurally cannot send, a differing `userID`. The new 400 cannot break any current app version.
- `isAMO`: **not sent at all** in the main order-ticket flow — only exists (hardcoded `false`, with an explicit "not a thing this app places" comment) on a separate basket-order screen. AMO is entirely unexposed to users today; this backend change alone does not make AMO usable by anyone until the app adds a way to request it.
- `tradingSymbol`: **not sent** — the app only ever sends `exchangeInstrumentID`. The §2 contract gap (repository code reading an undeclared `tradingSymbol` field) is backend-internal (probably populated server-side via instrument lookup elsewhere), not a client-contract mismatch.

**Order-placement response, as the app actually parses it** (`lib/core/trading/data/order_response_parser.dart`): reads `success`/`status`, `message`, and digs `data.result` for `AppOrderID`/`OrderStatus`/`CancelRejectReason`. **It never inspects the HTTP status code at all** — only `response.data`'s shape. A `202 AMO_ORDER_QUEUED` response is a **wholly new shape the app has zero handling for today** — it would not crash, but it would not recognize "queued" as anything other than an unexpected/absent-`success` response. **This is the real scope gap review item 6 was checking for**: shipping this backend flow does not give any user an AMO experience — the app needs new request fields (a way to ask for AMO) and new response handling (to recognize and display a queued state) before this is end-to-end usable. That app-side work is not part of this backend flow and isn't scoped/estimated here.

**Endpoint path correction**: the app calls `POST $tradingApiBaseUrl/api/v1/order/order-entry` (`lib/core/network/api_constant.dart:429`), not `/api/order/make-order-entry` as earlier drafts of this doc assumed — corrected throughout.

## 18. App-version gating mechanism (review item 2)

The app already has a real force-update mechanism independent of feature flags: `ForceUpdateConfig` (`lib/features/force_update/models/force_update_config.dart`) carries `minBuild`/`latestBuild`/`forceUpdate`/`killSwitch`, compared against the app's own build number to produce a `ForceUpdateAction` (`none|optional|force|killSwitch`). This is the mechanism a backend-required-field rollout (the idempotency key, §10; or any future AMO request field) should gate against — "required once app build ≥ N" — rather than inventing a new gating concept. The exact `minBuild` value for any specific field is a product/mobile-team call, not decided here; this section just confirms the mechanism exists and where it lives.

Separately, `RemoteConfigService` (Firebase Remote Config) exists for boolean feature flags (not version-keyed) — not the right tool for "require field X once on version Y," but potentially useful for a simple "is AMO ordering enabled for this user" kill switch independent of build number.

## 19. Timings reference (review item 1) — for a future market-config table

Consolidating every timing this flow and its neighbors depend on, grounded in actual code/config (not memory), as the basis for a `tk_market_config`-style config table if/when these move off hardcoded constants:

Sorted by time of day, ascending:

| Timing | Value | Source | Segment/product scope |
|---|---|---|---|
| **Symphony EOD (End of Day) must complete by** | **before 07:00 — review's stated deadline; exact EOD-start time not in code, ops-only knowledge** | review, not in code | all — relevant to Flow 2's release-scheduler timing, not this flow |
| **Symphony server restart** | **07:00 — review's stated time** | review, not in code | all |
| **Symphony BOD (Beginning of Day) runs** | **starts after the 07:00 restart, takes roughly 10-45 minutes (review's stated range) — exact BOD-complete time still not fixed/in code, this is just the known range; this is when Symphony's API is unavailable, from (EOD start, unknown) through (BOD complete, ~07:10-07:45)** | review, not in code | all — Flow 2's release-at-open scheduler must not run inside this window, and should treat 07:45 as the safe floor, not 07:10, given the range |
| Broker stops storing AMOs (pre-open freeze starts) | 08:58 | `:74` (`AMO_STOP_TIME`) | all |
| Stored AMOs sent to exchange | 09:00 | comment, `:70-72` | all |
| Pre-open: order entry period (unrestricted) | 09:00-09:05 | exchange rule (review), not in this codebase | all — entry/modification/cancellation for both limit and market orders |
| Pre-open: order entry period (limit only) | 09:05-09:10 | exchange rule (review), not in this codebase | all — entry/modification/cancellation for limit orders only; no modify/cancel for market orders; last 2 min (09:08-09:10) have a system-driven random closure |
| Pre-open: order matching & trade confirmation | 09:10-09:12 | exchange rule (review), not in this codebase | all — no new order entry; opening (equilibrium) price determination, order matching, trade confirmation |
| Pre-open: buffer period | 09:12-09:15 | exchange rule (review), not in this codebase | all — transition from pre-open to Continuous Trading Session; no order activity |
| Market open (Continuous Trading Session starts) | 09:15 | `marketCalendarCheck.utils.ts:61` (`MARKET_OPEN_TIME`) | all |
| MIS intraday cutoff | 15:10 | `:63` (`CUTOFF_INTRADAY`) | MIS, any segment |
| Position-conversion cutoff | 15:10 | `:65` | conversions |
| MIS square-off cutoff | 15:14 | `:68` | MIS square-off |
| **AMO batch-gap end / broker starts storing** | **15:40 in code — confirmed wrong by the live RMS config screenshot (review item, this round): real value is 15:26, for BSECM/NSECM/BSEFO/NSEFO alike — note this now sorts *before* market close below, see the note under this table** | `:73` (`AMO_START_TIME`) | all — confirmed genuinely global, not segment/product-varying (verified this round: no `AMO_START_TIME_FNO` or similar exists anywhere, and the RMS screenshot shows the same 15:26 across all 4 segments) |
| Default close (CNC/delivery) | 15:30 | `:62` (`CUTOFF_DEFAULT`) | all, unless overridden below |
| FNO (NRML on a derivative segment) cutoff | 15:30 | `:64` (`CUTOFF_FNO`) | NRML + {NSEFO,BSEFO,MCXFO,NCDEX,NSECD,BSECD} |
| **AMO batch-gap start** (= market close) | 15:30 | same as default close | all, when `isAMO` |
| CAS session start | 15:30 | `tk_market_config.cas_start` / `casTimings.fallback.ts:12` | NSECM/BSECM + CNC only (`CAS_SEGMENTS`, `casContext.utils.ts`) |
| CAS reference-price end / CAS order entry opens | 15:31 | `cas_reference_end` | same |
| CAS market-order cutoff | 15:36 | `cas_market_end` | same |
| CAS limit-order cutoff | 15:37:50 | `cas_limit_end` | same |
| CAS post-close start (AMO stays blocked before this on CAS days) | 15:50 | `cas_post_close_start` | same |

**Sorting this chronologically surfaces something the unsorted version hid**: the corrected AMO start (15:26) now sorts *before* "AMO batch-gap start" (15:30, = market close). That's not a table-ordering quirk — it means the real broker behavior is "start storing AMOs at 15:26, four minutes *before* the market even closes," which doesn't fit this flow's current two-stage model (market open → AMO_BATCH_GAP → broker storing) at all if 15:26 is correct. This is a direct, visible consequence of the still-open 15:26 fix (see above) — flagging it here since the sort is what made it obvious, not re-deriving the fix itself again.

**Confirmed (review item 8): the AMO window itself does not vary by segment, product, or order type** — it's one global pair of constants (modulo the 15:26 correction above). The only timing that *is* segment/product-scoped today is CAS (cash-equity + CNC only), and within CAS the only variation is market-vs-limit order type (two different cutoffs), not segment. CAS timings already live in a DB table (`tk_market_config`, 60s cache, `casContext.utils.ts`/`marketConfig.repositories.ts`) — the natural template to extend if the AMO window itself is ever made DB-configurable instead of the current hardcoded constants.

### Exchange pre-open session structure (review, now merged into the main table above)

Review supplied the NSE/BSE-mandated pre-open session structure for 09:00-09:15 — this is exchange rule, not this codebase's own config — and asked for it to live in the main timings table rather than a separate one, so it's now the 4 "Pre-open: ..." rows above, in chronological position between "Stored AMOs sent to exchange" (09:00) and "Market open" (09:15).

**Gap this surfaces, not yet resolved**: this codebase's AMO/order-placement logic doesn't model any of this — it only knows "closed until 09:15" for the whole 08:58-09:15 stretch (and separately, `AMO_STOP_TIME=08:58` governs when the broker stops accepting new *AMO* submissions, a different concern from whether the *exchange's own* pre-open session would accept a live order at say 09:02). Whether Trackk's product actually wants to support live pre-open-session order entry (09:00-09:10, with the limit/market distinction above) is a separate, larger product question beyond this flow's scope — noting it here as a found gap, not proposing to build it in this plan.

**Note (review): these timings — the 4 pre-open sub-phases above, plus the corrected AMO start (15:26), AMO stop (08:58), and AMO release (09:00) — all need to go into the `tk_market_config` table** (the same table that already holds the 6 CAS keys), not stay as hardcoded constants in `marketCalendarCheck.utils.ts`. This makes the config table the single place ops/RMS-alignment changes get made, instead of a code deploy. Not built in this round (plan-first per current instruction) — tracked as a concrete follow-up: new `tk_market_config` keys (e.g. `amo_start`, `amo_stop`, `amo_place_at`, `preopen_entry_both_end`, `preopen_entry_limit_end`, `preopen_matching_end`) plus swapping the hardcoded constants in `marketCalendarCheck.utils.ts` for reads through the same `casContext.utils.ts`-style cached-config-provider pattern already used for CAS.

**Confirmed precisely (review item 3): yes, 15:30-15:31 closes new order entry for everyone, not just CAS stocks** — traced directly in `evaluateCas` (`casWindow.utils.ts:117-122`): once `casZoneStarted` (now ≥ `cas_start` 15:30), a **non-CAS stock is blocked with reason `"CLOSED"`** immediately (line 119: `if (!input.isCasStock) return blocked("CLOSED", input)`) — consistent with the ordinary `CUTOFF_DEFAULT`/`CUTOFF_FNO` (both also 15:30) already having closed everyone else at the same instant. A **CAS-eligible stock is blocked with reason `"AUCTION_STARTING"`** specifically until `cas_reference_end` (15:31) (line 120: `if (now.isBefore(at(today, timings.referenceEnd))) return blocked("AUCTION_STARTING", input)`) — the reference-price calculation blackout. Two different code paths, two different reasons, same practical result: no new order entry for any stock in that one minute.

## 20. Example request/response (review item 3)

**Queued (AMO_BATCH_GAP, e.g. 15:35 IST):**
```bash
curl -X POST https://stag-api.trackk.in/api/v1/order/order-entry \
  -H "Authorization: Bearer <jwt>" -H "Content-Type: application/json" \
  -d '{
    "clientID": "TF30117",
    "exchangeSegment": "NSECM",
    "exchangeInstrumentID": 2885,
    "productType": "CNC",
    "orderType": "LIMIT",
    "orderSide": "BUY",
    "timeInForce": "DAY",
    "disclosedQuantity": 0,
    "orderQuantity": 1,
    "limitPrice": 1400,
    "stopPrice": 0,
    "isAMO": true
  }'
```
```json
{
  "payload": {
    "result": { "AppOrderID": null, "OrderStatus": "AMO_ORDER_QUEUED" },
    "instrumentType": "NSECM",
    "requestUuid": "TKK-a1b2c3"
  },
  "code": "AMO_ORDER_QUEUED",
  "success": true,
  "message": "Your after-market order has been queued and will be sent to the exchange when the broker resumes storing AMOs."
}
```
HTTP `202`. **Corrected per frontend review (see `api-contract-changes.md`):** the earlier revision of this example showed `payload: { requestUuid }` only, with no `result` field at all — that was too divergent from today's shape and would have forced new app-side branching. The `payload.result` wrapper stays exactly as today, just with `AppOrderID: null` and the new `OrderStatus` value; `requestUuid` is an additive sibling.

**Rejected — userID mismatch:**
```bash
curl -X POST https://stag-api.trackk.in/api/v1/order/order-entry \
  -H "Authorization: Bearer <jwt>" -H "Content-Type: application/json" \
  -d '{ "clientID": "TF30117", "userID": "someone-else", "...": "..." }'
```
```json
{ "payload": null, "code": "VALIDATION_FAILED", "success": false, "message": "userID must match clientID" }
```
HTTP `400`.

**Live submission (market open, or live AMO window with Symphony reachable — both unchanged from today, `isAMO` omitted/`false`/`true`):** same Symphony pass-through as today (`payload.result.AppOrderID`/`OrderStatus` unchanged), with one addition confirmed by frontend review: `requestUuid` is now sent here too, as a sibling on `payload`, same as the queued case above — not only on the queued path:
```json
{ "payload": { "result": { "AppOrderID": "1100000012345678", "OrderStatus": "PLACED" }, "instrumentType": "NSECM", "requestUuid": "TKK-a1b2c3" }, "code": "SUCCESS", "success": true, "message": "Order placed." }
```
HTTP `200`.

**Market session API — the other API this flow changes (§16), e.g. 15:35 IST, same AMO_BATCH_GAP moment as the first example above:**
```bash
curl -X GET "https://stag-api.trackk.in/api/v1/market/session?exchange=NSE&segment=EQUITY&exchangeInstrumentID=2885" \
  -H "Authorization: Bearer <jwt>"
```
```json
{
  "serverTime": "2026-12-15T15:35:00+05:30",
  "timezone": "Asia/Kolkata",
  "exchange": "NSE",
  "segment": "EQUITY",
  "today": { "...": "unchanged" },
  "nextSession": { "...": "unchanged" },
  "nextTradingDay": { "...": "unchanged" },
  "orderWindow": { "...": "unchanged, CAS-only, as today" },
  "amo": {
    "isAcceptingAmoNow": false,
    "state": "AMO_BATCH_GAP",
    "batchGapWindow": { "startAt": "2026-12-15T15:30:00+05:30", "endAt": "2026-12-15T15:40:00+05:30" },
    "amoWindow": { "startAt": "2026-12-15T15:40:00+05:30", "endAt": "2026-12-16T08:58:00+05:30" },
    "nextTransitionAt": "2026-12-15T15:40:00+05:30",
    "cas": {
      "appliesToday": true,
      "sessionStart": "2026-12-15T15:30:00+05:30",
      "referencePriceEnd": "2026-12-15T15:31:00+05:30",
      "marketOrderCutoff": "2026-12-15T15:36:00+05:30",
      "limitOrderCutoff": "2026-12-15T15:37:50+05:30",
      "postCloseStart": "2026-12-15T15:50:00+05:30"
    },
    "brokerMaintenance": {
      "note": "Symphony EOD must finish before serverRestartAt; BOD runs after it. API is unavailable for the whole span — exact EOD-start and BOD-complete times are ops-only knowledge, not in code, so this is deliberately incomplete rather than guessed.",
      "serverRestartAt": "2026-12-16T07:00:00+05:30",
      "eodCompleteBy": "2026-12-16T07:00:00+05:30",
      "bodCompleteBy": null
    }
  }
}
```
HTTP `200` — this is the same additive `amo` field proposed in §16, shown here mid-request/response (as review item 3 asked for every changed API, not just order-placement) rather than just as a standalone contract example. Request shape is entirely unchanged from today; only the new `amo` block is added to the response, so an old client that doesn't read it sees no difference.

## 21. Database verification needed (review item 7)

Review asked to check the `clientID`/`userID` combination against real data before trusting the mismatch-rejection decision (§2) is safe. §17 found the mobile app always sends them equal, which covers the known client — but historical DB rows could still reflect something else (an old app version, a direct API caller, a backfill). Per this project's standing boundary, I don't query production data myself; the following read-only, aggregate-only (no PII rows returned) query would confirm it, for a human to run:

```sql
SELECT COUNT(*) AS mismatch_count, COUNT(DISTINCT client_id) AS distinct_clients_affected
FROM tk_orders
WHERE user_id IS NOT NULL AND user_id != client_id;
```

If `mismatch_count` is 0 (expected, given §17), the new validation is safe to ship as a hard rejection. If not, those rows need a look before this validation goes live — it would start rejecting a request shape that evidently already exists somewhere.

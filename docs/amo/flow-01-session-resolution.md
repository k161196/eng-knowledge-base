# Flow 1: Session resolution / placement

Links back to: Solution Doc §1 (https://trackkapp.atlassian.net/wiki/spaces/~/pages/44630027)

Jira: ENG-847 (story, under epic ENG-846). Branch: `ENG-847-amo-flow-1-session-resolution`, cut from `origin/main`.

**Branch note:** `main` had no Trackk-side AMO queue before this branch — `isAMO` only let a request through to Symphony's own broker-side AMO storage during a hardcoded window; no `QUEUED` status, no queueing repository, no release scheduler. STG has an *independently evolved*, structurally different AMO design (different files/names: `checkMarketOpenWithAmo`/`resolveMarketSession`/`tryQueueAmoOrder`) that was **not merged** — reconciling would mean resolving 16 real conflicts. This plan describes what's built **fresh on `main`** (`marketCalendarCheck.utils.ts`, `orderController.ts`, `order.repositories.ts`). All names/lines below are `main`, not STG.

## 1. Scope

```text
checkMarketOpenFromFile(orderContext, now)
  regular open hours                 → isOpen:true
  broker AMO storage window           → isOpen:true, session:"AMO"        (existing, unchanged)
  AMO_BATCH_GAP (new)                 → isOpen:false, session:"AMO_BATCH_GAP" → queues (new)
  pre-open freeze (08:58-09:15)       → isOpen:false                       (hard reject, unchanged)
  holiday / weekend                   → isOpen:true, session:"AMO"         (accepted all day — see correction below)
```

AMO_BATCH_GAP is the new ~10 minute window between market close and the broker's AMO storage window opening (plus the equivalent CAS post-close hold) — it now queues instead of rejecting.

**Correction — holiday/weekend is not a hard reject.** An earlier revision grouped holiday/weekend with pre-open freeze as "hard reject" — wrong. `isInAmoWindow()`'s `!isTradingDay(now)` check (`marketCalendarCheck.utils.ts:71`, comment: "Non-trading days are AMO all day") and TC11 confirm a non-trading day accepts `isAMO:true` immediately, all day — never queued, never rejected. The only genuinely-rejected closed state here is pre-open freeze.

**Touched files:**
```text
src/
├── utils/marketCalendarCheck.utils.ts:179   checkMarketOpenFromFile()     — tags AMO_BATCH_GAP; §1a extends boundary by productType/orderType/CAS
├── controllers/orderController.ts:533       makeOrderEntry()              — branches to queue on AMO_BATCH_GAP; §1b adds notification call
├── repositories/order.repositories.ts (new) createQueuedAmoOrder()
└── repositories/marketConfig.repositories.ts (extended)  new tk_market_config keys, §1a
```

### 1a. Instrument/order-type-aware AMO boundary — in scope, not a gap

PRD §6 requires the AMO boundary to vary by order type/CAS-eligibility (Delivery market 15:30/15:36 non-CAS/CAS, Delivery limit 15:30/15:38, Intraday 15:15/15:15). `main` has one global `AMO_START_TIME`/`AMO_STOP_TIME` pair — `isCasStock`/`isCasStockInMaster` (`casContext.utils.ts`) is wired only into the CAS closing-auction cutoff, never into `isInAmoWindow`.

**Rule to build:**

| Order type | AMO-eligible after |
|---|---|
| Non-F&O (cash-equity) delivery, CNC | Market close, 15:30 (pending 15:26-vs-15:30/15:40 RMS reconciliation, §1-gaps below) |
| F&O (NRML) — limit and market | CAS window ends (not plain market close) |
| MIS (intraday) | The existing 15:10 `CUTOFF_INTRADAY` — already correct, no new cutoff needed |

**Design:** new `tk_market_config` keys per CAS/order-type (e.g. `amo_start_non_fno`, `amo_start_fno` reusing existing `cas_*` keys for "after CAS"), read through the same cached-config-provider pattern `casContext.utils.ts` already uses — not hardcoded constants.

**Open contradiction to reconcile before build:** this gates F&O (NRML) AMO on CAS, but `CAS_SEGMENTS` today scopes CAS to cash-equity CNC only (NSECM/BSECM), not derivatives. Either CAS's segment scope needs reconsidering for this purpose, or "after CAS" for F&O means something distinct from the existing `tk_market_config` CAS fields. Design decision needed before implementation — tracked here, not deferred.

Supersedes §19's older "confirmed genuinely global" note (kept there, marked superseded, for history).

### 1b. "AMO scheduled" notification — in scope, not a gap

```diff
 makeOrderEntry (orderController.ts:603-611, queueAsAmo branch)
   createQueuedAmoOrder(...)
+  notifyFromApiResponse(...)   // or an AMO-specific variant — same order-placed-shaped mechanism
   return 202 AMO_ORDER_QUEUED
```

`notifyFromApiResponse` (`notification.utils.ts`, enum includes `order-placed`) fires on every other `makeOrderEntry` success path, but `queueAsAmo` returns at line 611 before reaching it — confirmed by direct read. PRD §10 requires an "AMO scheduled — in-app" notification; today it fires zero. (Release-time notifications — executed/rejected/cancelled — stay Flow 2's responsibility via `postbackRepository.ts`'s `NOTIFY_STATUSES`, not this flow's.)

### 1c. Gold & Silver AMO test coverage — in scope, not a gap

Gold/Silver order placement (`gold_etf_invest.dart`) routes through the same Amount First/Classic widgets and the same `/order-entry` endpoint, keyed generically by `exchangeSegment`/`productType` — no equity-only gate exists in `checkMarketOpenFromFile`. This engine almost certainly already covers Gold/Silver AMO by construction, but it's untested. **To build:** TC19 — Gold/Silver-segment `isAMO:true` request queues correctly (§4).

### Also in scope — market/session has no AMO concept

`GET /api/v1/market/session` shows plain `CLOSED` through the whole AMO_BATCH_GAP + broker-AMO-window stretch (15:30 → next day 09:00) — an app user queueing an order during this window sees no indication it queued or when it reaches the exchange. Design + open question: §16.

**Out of scope:** releasing/submitting queued orders at market open (Flow 2 — no scheduler exists yet).

### Remaining gaps — config/data correctness issues, not new build scope

| Finding | Status |
|---|---|
| Live RMS automation config screenshot (`assets/rms-amo-automation-config.png`) shows **Start Storing AMO = 15:26:00** (BSECM/NSECM/BSEFO/NSEFO), **Stop Storing AMO = 08:58:00** (matches `AMO_STOP_TIME`, correct), **Place AMO = 09:00:00** (matches code comment, correct); MIS auto-square-off automation at 15:14/15:15/16:00 corroborates `CUTOFF_INTRADAY_SQUARE_OFF="15:14"` | Resolved — confirmed with evidence |
| `AMO_START_TIME = "15:40"` in `marketCalendarCheck.utils.ts:73` is **confirmed wrong** — real value is `15:26`, a 14-minute discrepancy. Orders placed `isAMO:true` 15:26-15:40 today are needlessly queued/rejected when the broker would accept them directly. | **Confirmed bug, not fixed this round** (plan-first instruction) — tracked for next code session |
| Symphony's own EOD must finish before 07:00 (server restart), BOD runs after — API unavailable the whole span, independent of the AMO window. No representation anywhere in this codebase today. | Matters most for **Flow 2**'s release scheduler (don't submit mid-restart) — owned by Flow 2's plan |

## 2. API Contract

Schema: `src/contracts/order.contract.ts:23` — `MakeOrderEntrySchema` (`MakeOrderEntryRequest`, lines 5-19).

| Field | Type | Required | Source | Validation |
|---|---|---|---|---|
| clientID | string | Y | client | — |
| userID | string | N (schema) | client, optional | **Now hard-validated** — if sent, must equal `clientID` or `400 VALIDATION_FAILED "userID must match clientID"`. Server always writes `userID = clientID` downstream regardless. |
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
| isAMO | boolean | N (schema) | client, honoured only when `ENABLE_AMO=true` (`resolveAmo`, `orderController.ts:73`) | Flag off → silently normalized to `false` by design (feature flag, not a caller error) |
| tradingSymbol | — | — | **not in the contract type** despite being read by `order.repositories.ts` — pre-existing gap, flagged for contract-hardening follow-up, not fixed here |

**Decision on `userID` vs. `isAMO` overwrite behavior** — two different fields, two different answers:
- `userID`: hard-validated — a mismatch is a client bug, 400s rather than silently overwriting.
- `isAMO`: stays silent when `ENABLE_AMO=false` — a feature-flag gate, not a data-integrity check; erroring would break clients that defensively always send `isAMO`.

**Proposed, not yet implemented — idempotency key (§10):** `idempotencyKey?: string`, optional now → required once a minimum app version is enforced (gate TBD, §10/§18).

**Responses:**
- `202 AMO_ORDER_QUEUED` — new — when `session === "AMO_BATCH_GAP"`
- `400 marketBlockedResponse` — unchanged — `!market.isOpen` and not the batch gap
- `400 VALIDATION_FAILED "userID must match clientID"` — new
- Live-submission responses — unchanged Symphony pass-through

**Response shape, corrected 2026-12-16 (matches `api-contract-changes.md`):**

```diff
 Live submission (regular hours / live AMO window) — unchanged:
   data: { result: { AppOrderID, ClientID }, instrumentType }
+  data.requestUuid                              // new sibling, sent on every outcome

 Queued (202 AMO_ORDER_QUEUED) — new field on result, not a drop-in merge:
   data: { result: { AppOrderID: null }, instrumentType }
+  data.result.OrderStatus = "AMO_ORDER_QUEUED"  // new field, app needs new branching to read it
+  data.requestUuid
+  data.fundCheck / data.priceBandWarning        // optional, Flows 6/10
```

`requestUuid` is sent on **every** order-entry response, live or queued — every order gets one at request time regardless of outcome. See §20 for full example bodies.

## 3. State/Data changes

None to schema — `order_status` is already a free-text column (`"QUEUED"` is just a new value, not a migration). `is_amo` column already existed, already used by `PENDING_AMO_SQL`/`orderAdmission.ts`, unaffected.

**Internal status → PRD user-facing label mapping** (PRD §8 / Figma define six states: Scheduled / Pending / Executed / Partially executed / Rejected / Cancelled):

| Internal `order_status` | User-facing label | Owning flow |
|---|---|---|
| `QUEUED` | **Scheduled** | this flow |
| `SUBMITTING` | **Scheduled** (not distinct yet) | Flow 2 |
| `OPEN`/`TRIGGERED`/`PARTIAL` (live broker) | **Pending** / **Partially executed** | existing |
| `FILLED` | **Executed** | existing |
| `SUBMISSION_FAILED`, `CONFIRM_FAILED`, broker `REJECTED` | **Rejected** | Flow 2 |
| `CANCELLED` | **Cancelled** | existing |

Mapping lives at the orderbook-read/status-badge layer (Flow 4), stated here since `QUEUED` is this flow's new value. Partial fills after an AMO order reaches the broker aren't special — `confirmQueuedAmoOrder` (Flow 2) writes the initial ack, then the existing unmodified `postbackRepository.ts` pipeline handles fills exactly like any non-AMO order.

## 4. Test Cases

Constants (`marketCalendarCheck.utils.ts`): `MARKET_OPEN_TIME="09:15"`, `CUTOFF_DEFAULT="15:30"` (CNC/delivery + unmatched), `CUTOFF_INTRADAY="15:10"` (MIS), `CUTOFF_FNO="15:30"` (NRML on derivative segments), `CUTOFF_POSITION_CONVERSION="15:10"`, `CUTOFF_INTRADAY_SQUARE_OFF="15:14"`, `AMO_START_TIME="15:40"` (**confirmed wrong, §1 — real 15:26**), `AMO_STOP_TIME="08:58"` (confirmed correct).

| ID | Scenario | Input | Expected | Type |
|---|---|---|---|---|
| TC01 | Regular hours, non-FNO (CNC) | NSECM/CNC, `now` 15:11 | `isOpen:true` | unit |
| TC02 | Regular hours, FNO (NRML) | NSEFO/NRML, `now` 15:11 | `isOpen:true` | unit |
| TC03 | MIS cutoff passed, market still open | NSEFO/MIS, `now` 15:11 | `isOpen:false`, MIS message, no AMO tag | unit |
| TC04 | Non-FNO default cutoff (15:30) passed, before AMO gap | NSECM/CNC, `now` 15:29 | `isOpen:true` | unit |
| TC05 | **AMO_BATCH_GAP start** | NSECM/CNC, `isAMO:true`, `now` 15:31 | `isOpen:false`, `session:"AMO_BATCH_GAP"` | unit — implemented (`amoBatchGap.test.ts`) |
| TC06 | AMO_BATCH_GAP end boundary (15:39 vs 15:40) | `isAMO:true` | 15:39 → `AMO_BATCH_GAP`; 15:40 → `AMO` | unit — implemented |
| TC07 | Same gap, `isAMO` not requested | `now` 15:31, no `isAMO` | `isOpen:false`, no session tag | unit — implemented |
| TC08 | MIS cutoff gap not mistaken for AMO gap | NSEFO/MIS, `isAMO:true`, `now` 15:11 | no session tag | unit — implemented |
| TC09 | Pre-open freeze (08:58-09:15) ≠ batch gap | `isAMO:true`, `now` 09:00 | `isOpen:false`, no session tag | unit — implemented |
| TC10 | CAS post-close hold | CAS stock, `isAMO:true`, during `cas.timings` hold | `isOpen:false`, `session:"AMO_BATCH_GAP"` | unit — **not yet added**, only non-CAS gap covered |
| TC11 | Holiday/weekend, isAMO requested | any `now`, `isAMO:true` | `isOpen:true, session:"AMO"` all day, never queued — matches `:71` comment | unit — **not yet added as explicit assertion** |
| TC12 | **Boundary race**: sent 15:29:59, received 15:30:00+ | — | server receipt time decides, not client intent — existing correct semantics | unit — **not yet added** |
| TC13 | Controller: AMO_BATCH_GAP → queue + 202 | place during batch gap | `order_status="QUEUED"`, `202 AMO_ORDER_QUEUED` | integration — implemented |
| TC14 | Controller: plain CLOSED → still rejects | `isOpen:false`, no session | `400 MARKET_CLOSED`, nothing queued | integration — implemented |
| TC15 | Controller: `userID` mismatch rejected before queueing | `userID` ≠ `clientID`, batch-gap | `400 VALIDATION_FAILED`, nothing queued | integration — implemented |
| TC16 | Controller: `userID` === `clientID` accepted | batch-gap | queues normally | integration — implemented |
| TC17 | `createQueuedAmoOrder` insert shape | any valid queued request | `app_order_id` null, `order_status="QUEUED"`, mirrored `tk_orders_logs` row (`event_type="AMO_ORDER_QUEUED"`) | integration — **not yet added** as direct repository test |
| TC18 | Live: place during AMO_BATCH_GAP on prod, minimal size | 1-share order, Firoz account | 202 queued | live — not yet run |
| TC19 | Gold/Silver-segment AMO queues correctly | Gold ETF, `isAMO:true`, AMO_BATCH_GAP | `202 AMO_ORDER_QUEUED` via same path | integration — **not yet added**, see §1c |

## 5. Test Files

- `src/tests/amoBatchGap.test.ts` (new) — TC05-TC09
- `src/tests/marketCutoffControllers.test.ts` (extended) — TC13-TC16
- Still needed: TC10, TC12, TC17, TC18, TC19

Coverage gate: 99% lines/branches on touched blocks of `marketCalendarCheck.utils.ts`, `orderController.ts` (`makeOrderEntry`), `createQueuedAmoOrder` — scoped to this diff.

## 6. Property tests — fast-check

`checkMarketOpenFromFile` is a pure function `(orderContext, now) → MarketStatus`. Property: for `now` across a multi-week window **including real `MARKET_HOLIDAYS`/`SPECIAL_SESSIONS`** (not just ordinary trading days), `session` must be exactly one of `{undefined, "AMO", "AMO_BATCH_GAP", <special>}`, and the day's windows must partition it with no gap/overlap.

**Highest-value property:** generate `now` straddling 15:30 (close) and 15:40 (AMO start) at second-level granularity, asserting the three-way split (open → AMO_BATCH_GAP → AMO) is exact and monotonic.

## 7. Mutation testing — Stryker

Scope: `marketCalendarCheck.utils.ts` + `makeOrderEntry` queueing block. Threshold 80%. Must cover the 15:30/15:40 boundary transitions — exactly the off-by-one (`<` vs `<=`) mutations line coverage misses.

## 8. Static analysis beyond lint

- Apply `typescript-best-practices` skill rules to every touched file, not just `tsc --noEmit`.
- **100% types**: `createQueuedAmoOrder` tightened from `any` to `MakeOrderEntryRequest & { userID: string; tradingSymbol?: string }` + `Record<string, unknown>` payload — surfaced the pre-existing `tradingSymbol` contract gap (§2).
- `ts-prune` — no new dead exports expected. `madge --circular` — no new imports. `depcheck` — N/A.

## 9. Golden/snapshot tests on Symphony payloads

Freeze `externalPayload` as written into `tk_orders_logs.raw_payload` by `createQueuedAmoOrder` — future changes to what's frozen at queue time show as a snapshot diff.

## 10. Idempotency / replay tests

**Gap confirmed real:** `request_uuid` is the only per-request identifier; nothing checks for an existing row with the same one before inserting — a client retry (timeout + resend) creates a second `QUEUED` row.

**Design:** client-supplied `idempotencyKey` (§2) as dedupe key — `createQueuedAmoOrder` checks before inserting (same `INSERT ... ON CONFLICT` pattern `placeOrder` uses for `app_order_id`, keyed on `idempotencyKey`). Optional now (older app versions: no dedupe, known gap) → required once a minimum app version is set (product/mobile call, not decided, §18).

fast-check once built: N replays of the same `idempotencyKey` in a short window → exactly one `QUEUED` row.

**This is PRD §9's "duplicate-submission guard on confirm tap," confirmed, not hypothetical:**

```text
orderIdempotencyGuard (orderIdempotencyMiddleware.ts)  — dedupe-by-x-request-id
  /basket-order   ✓ wired (orderRoutes.ts:20)
  /order-entry    ✗ NOT wired (orderRoutes.ts:19) — exactly this flow's AMO queueing route

Frontend in-flight guard
  order_ladder/ladder_controller.dart   ✓ _isPlacingOrder flag exists
  amount_first_order_controller.dart    ✗ no isSubmitting/debounce — PRD's own primary flow
```

Figma dev-ready mockups confirm this is a designed-for case ("Amount first order screen cases" → "when another order is being placed"), not waved off. **Fix:** wire `orderIdempotencyGuard` onto `/order-entry` (same pattern as `/basket-order`) as part of this flow or an explicit prerequisite; flag Amount First's missing debounce to the app team. The backend `idempotencyKey` is the durable fix for timeout+retry; the middleware is the cheaper near-term stopgap for double-tap.

## 11. TLA+ model

N/A — no concurrent state machine here (that's flows 2/3/9). Session resolution is a pure, single-threaded time-window function.

## 12. Live verification script

Two-step OTP flow, confirmed working this session on both environments:
- Prod: `POST https://prod-api.trackk.in/kyc/v2/auth/verify_mobile_number` → `200`
- Staging: `POST https://stag-api.trackk.in/kyc/v2/auth/verify_mobile_number` → `200` (gateway host, not the direct backend host)
- Second leg (`get_mobile_verification`) — not run yet.

**Design:** no human-typed OTP (reviewer: "otp read from db, no user provide it, its test so it should not fail for it") — scoped to a known test account (Firoz), not a real user:

```text
scripts/get-test-token.ts --phone <n>
  verify_mobile_number
  SELECT otp FROM tk_user_otp WHERE phone = ? ORDER BY created_at DESC LIMIT 1   // read-only, scoped creds; schema unverified
  get_mobile_verification(otp)
```

Not yet implemented (plan-only). Runner calls `POST /api/v1/order/order-entry` (confirmed path: `orderRoutes.ts:19` + `v1/index.ts:63`), Firoz's account, 1-share order during an actual AMO_BATCH_GAP window, then cancels the resulting `QUEUED` row. Not run yet (TC18).

## 13. Contract fuzzing against Symphony (live server only)

**Corrected** (was marked N/A): `makeOrderEntry`'s live-submission branch **does** call Symphony synchronously (unchanged, outside AMO_BATCH_GAP) — in scope here. Flow 2 is the separate not-yet-built release scheduler; nothing to fuzz there until it exists. Plan: live-server-only, fixed reviewed edge-case payloads, minimum size, immediately cancelled — same pattern as the Flow 8 GTT live test.

## 14. Verification loop

```text
unit (TC01-12) → property (§6) → mutation (§7) → static analysis incl. typescript-best-practices (§8)
  → golden/snapshot (§9) → idempotency/replay (§10, pending contract field) → integration (TC13-17)
  → contract fuzzing vs. live Symphony (§13) → live (TC18, manual) → manual Plannotator review
```

Status: unit + integration for core session/queueing logic done and passing. Everything else pending.

## 15. Rollout

No flag for the queueing change itself — activates on existing `ENABLE_AMO=true` + `ENABLE_MARKET_CLOSE_CHECK` paths. No migration. Idempotency-key field (§10) needs its own app-version gate, separately decided.

## 16. Market session API — AMO contract

`GET /api/v1/market/session` (`marketSessionController.ts` → `marketSession.utils.ts`) is a **completely separate** session model (built later, TKK-811), not sharing code with `marketCalendarCheck.utils.ts`, no AMO concept today.

**Confirmed: no app consumes this endpoint at all.** Full search of `trackk_new` (`trading-stag`) for `market/session`, `MarketSessionResponse`, `currentSession`, `nextSession`, `orderWindow` found nothing. (No separate web-app repo found to also check — treat "no known consumer" as strong, not absolute.) Lowers the stakes of the regression risk below, since nothing live consumes `status`/`sessions` today.

**Design:** purely additive — new optional top-level `amo` field on `MarketSessionResponse`, touching nothing else (`today`/`status`/`currentSession`/`sessions`/`nextSession` untouched). An old client that doesn't know the field simply never sees it. (Supersedes an earlier design that modified `sessionsForNormalDay`'s existing list, which risked silently changing `UPCOMING`→`CLOSED` semantics.)

**Superseded design.** The single global `amo` block above (one `batchGapWindow`/`amoWindow` pair for the whole instrument) couldn't express §1a's per-order-type AMO boundary (MIS vs CNC delivery vs F&O NRML), nor the full EOD→BOD→pre-open→MIS→CAS→AMO daily timeline product asked to relay. Replaced by `systemWindows` below (finalized 2026-12-16).

**Design:** one unified, chronological, **time-of-day** (not date-stamped) map of every phase in the trading day, keyed by phase id. "Time-of-day" because these are configured daily recurring cutoffs, not instance timestamps — no `date`/timezone-qualified value, just `HH:mm:ss` (IST implied), the same as the rest of this config. Each phase carries per-order-type `place`/`modify`/`cancel`/`amoEligible` flags (`"ALL"` shorthand when LIMIT and MARKET don't diverge for that phase) plus optional user-facing `message`. Purely additive — replaces nothing in `today`/`status`/`currentSession`/`sessions`/`nextSession`/`orderWindow`.

**Proposed contract** (request unchanged: `GET /api/v1/market/session?exchange=NSE&segment=EQUITY&exchangeInstrumentID=2885`):

```diff
 {
   "serverTime": "...", "timezone": "Asia/Kolkata", "exchange": "NSE", "segment": "EQUITY",
   "today": { "...": "unchanged" },
   "nextSession": { "...": "unchanged" },
   "nextTradingDay": { "...": "unchanged" },
   "orderWindow": { "...": "unchanged, CAS-only, as today" },
+  "systemWindows": {
+    "EOD_PROCESSING": { "start": null, "end": "06:45:00" },
+    "SERVER_RESTART": { "at": "07:00:00" },
+    "BOD_PROCESSING": { "start": "07:03:00", "end": "07:45:00" },
+    "AMO_STOP": { "at": "08:58:00" },
+
+    "PRE_OPEN_UNRESTRICTED": { "start": "09:00:00", "end": "09:05:00",
+      "orderTypes": { "LIMIT": { "place": true, "modify": true, "cancel": true, "amoEligible": false },
+                       "MARKET": { "place": true, "modify": true, "cancel": true, "amoEligible": false } } },
+    "PRE_OPEN_LIMIT_ONLY": { "start": "09:05:00", "end": "09:10:00",
+      "orderTypes": { "LIMIT": { "place": true, "modify": true, "cancel": true, "amoEligible": false },
+                       "MARKET": { "place": false, "modify": false, "cancel": false, "amoEligible": false } } },
+    "PRE_OPEN_MATCHING": { "start": "09:10:00", "end": "09:12:00",
+      "orderTypes": { "ALL": { "place": false, "modify": false, "cancel": false, "amoEligible": false } } },
+    "PRE_OPEN_BUFFER": { "start": "09:12:00", "end": "09:15:00",
+      "orderTypes": { "ALL": { "place": false, "modify": false, "cancel": false, "amoEligible": false } } },
+
+    "NORMAL_SESSION": { "start": "09:15:00", "end": "15:30:00", "productType": "CNC",
+      "orderTypes": { "ALL": { "place": true, "modify": true, "cancel": true, "amoEligible": false } } },
+
+    "MIS_OPEN": { "start": "09:15:00", "end": "15:14:00", "productType": "MIS",
+      "orderTypes": { "ALL": { "place": true, "modify": true, "cancel": true, "amoEligible": false } } },
+    "MIS_SQUAREOFF_PENDING": { "start": "15:14:00", "end": "15:15:00", "productType": "MIS",
+      "orderTypes": { "ALL": { "place": false, "modify": false, "cancel": false, "amoEligible": false } } },
+    "MIS_SQUARED_OFF": { "start": "15:15:00", "end": null, "productType": "MIS",
+      "orderTypes": { "ALL": { "place": false, "modify": false, "cancel": false, "amoEligible": true } } },
+
+    "NON_FNO_CLOSED": { "start": "15:30:00", "end": null, "productType": "CNC",
+      "orderTypes": { "ALL": { "place": false, "modify": false, "cancel": false, "amoEligible": true } } },
+
+    "CAS_AUCTION_STARTING": { "start": "15:30:00", "end": "15:30:59", "segment": "FNO",
+      "orderTypes": { "ALL": { "place": false, "modify": false, "cancel": false, "amoEligible": false } },
+      "message": "Closing auction is starting. You can place orders from 3:31 PM" },
+    "CAS_MARKET_AND_LIMIT": { "start": "15:31:00", "end": "15:36:00", "segment": "FNO",
+      "orderTypes": { "ALL": { "place": true, "modify": true, "cancel": true, "amoEligible": false } } },
+    "CAS_LIMIT_ONLY": { "start": "15:36:00", "end": "15:37:50", "segment": "FNO",
+      "orderTypes": {
+        "LIMIT":  { "place": true,  "modify": true,  "cancel": true,  "amoEligible": false },
+        "MARKET": { "place": false, "modify": false, "cancel": false, "amoEligible": true, "message": "Market order closed" }
+      } },
+    "CAS_CLOSED": { "start": "15:37:50", "end": null, "segment": "FNO",
+      "orderTypes": { "ALL": { "place": false, "modify": false, "cancel": false, "amoEligible": true, "message": "Market is closed" } } }
+  },
+  "modifyRestrictions": {
+    "limitToMarketDuringCas": true,
+    "marketOrderModifyBlockedAfter": "15:36:00"
+  }
 }
```

- Keyed by phase id (object, not array) — frontend does `systemWindows.CAS_CLOSED` directly, no `.find()`.
- `"ALL"` is shorthand for LIMIT/MARKET not diverging within that phase. The one phase where they do diverge is `CAS_LIMIT_ONLY`: limit stays live-tradeable (not AMO) while market is already AMO-eligible in the same slot — that's why the flags are per-order-type, not per-phase.
- `amoEligible:true` only appears at phases that are the **terminal, fully-closed-for-the-day** state for that scope (`MIS_SQUARED_OFF`, `NON_FNO_CLOSED`, `CAS_CLOSED`) — not at every momentary block. Mid-session blocks (`PRE_OPEN_MATCHING`/`BUFFER`, `CAS_AUCTION_STARTING`, `CAS_LIMIT_ONLY`'s blocked market leg before full close) are "blocked, try again shortly," not AMO, because the segment is still live or about to resume.
- Pre-open orders (`PRE_OPEN_UNRESTRICTED`/`PRE_OPEN_LIMIT_ONLY`, 09:00-09:10) **can** be cancelled — supersedes an earlier draft answer of "never."
- MIS cutoff corrected to 15:14 placement-stop / 15:15 cancellation (code's `CUTOFF_INTRADAY=15:10` is itself a bug, tracked separately — not fixed by this schema).
- `EOD_PROCESSING.start` is `null` — exact EOD-start time isn't in code, ops-only knowledge (same caveat as §19's timings table).
- `modifyRestrictions`: the two CAS-specific modify rejections (limit→market during CAS; modifying a market order after 15:36) don't fit the per-window shape cleanly, kept as a small sibling block instead of forcing them into `systemWindows`.

**Resolved (previously "Still open"):** (a) the additive approach shipped as-is — `systemWindows` is a new top-level field, nothing else touched; the `UPCOMING` question remains separately open but doesn't block this. (b) `systemWindows`/`modifyRestrictions` are **absent entirely** when `ENABLE_AMO=false` (test-covered), not present-with-`amoEligible:false`.

**Implemented and shipped (2026-12-16).** Every timing in `systemWindows` is DB-backed via `tk_market_config`, not hardcoded — "all DB, in-code fallback only" per explicit instruction. New files, mirroring the existing CAS timings pattern (fallback const → parser → TTL-cached provider → repository query) rather than generalizing `casTimings.utils.ts`, which is held to the CAS strict/100%-coverage bar and isn't CAS config:

```text
src/
├── utils/
│   ├── systemWindowsTimings.fallback.ts   # SystemWindowsTimings type + SYSTEM_WINDOWS_TIMINGS_FALLBACK (code-side default only)
│   ├── systemWindowsTimings.utils.ts      # parser + 60s TTL-cached provider (mirrors casTimings.utils.ts)
│   ├── systemWindowsContext.utils.ts      # loadSystemWindowsTimings() (mirrors casContext.utils.ts's loadCasTimings)
│   └── marketSession.utils.ts             # buildSystemWindows(systemTimings, casSessions) — no literals, all fields from systemTimings/casSessions.timings
├── repositories/
│   └── marketConfig.repositories.ts       # + readSystemWindowsConfigRows (13-key IN-list query)
└── controllers/
    └── marketSessionController.ts          # awaits loadSystemWindowsTimings() alongside loadCasTimings(), threads both through
```

13 new `tk_market_config` keys (seeded in staging via `scripts/seed-amo-market-config.ts`, reusing the 3 pre-open keys already seeded earlier this session): `eod_complete_by`, `broker_restart_at`, `bod_start`, `bod_complete_by`, `amo_stop`, `preopen_start`, `preopen_entry_both_end`, `preopen_entry_limit_end`, `preopen_matching_end`, `preopen_end`, `normal_session_end`, `mis_cutoff`, `mis_squareoff_end`. The two leftover keys from the superseded single-`amo`-block design (`amo_start`, `amo_place_at`) are no longer read by any code path and were deleted from staging.

CAS phase boundaries (`CAS_AUCTION_STARTING`/`CAS_MARKET_AND_LIMIT`/`CAS_LIMIT_ONLY`/`CAS_CLOSED`) reuse the existing `CasTimings` config already wired through `casContext.utils.ts` — no new CAS config needed, `CAS_AUCTION_STARTING`'s end is `minusOneSecond(cas.referenceEnd)`.

**Verified:** `marketSessionAmo.test.ts` (rewritten — asserts `systemWindows` is identical regardless of `now`, checks every phase's `place`/`modify`/`cancel`/`amoEligible`, the `CAS_LIMIT_ONLY` LIMIT/MARKET split, and that custom `SystemWindowsTimings`/`CasTimings` input actually changes the output, not just the fallback) and `marketSessionCas.test.ts` (regression) both pass; full `tsc --noEmit` clean (only the two pre-existing unrelated `@aws-sdk/client-secrets-manager` errors). Live-verified against a running `ENABLE_AMO=true` staging-env server — `curl GET /api/v1/market/session?exchange=NSE&segment=EQUITY&exchangeInstrumentID=2885` returns `systemWindows`/`modifyRestrictions` matching the seeded staging DB values exactly, confirming the DB → provider → controller → response path end-to-end.

**Still open:** message copy strings (`"Closing auction is starting..."`, `"Market order closed"`, `"Market is closed"`) are still code constants, not DB-driven — scoped as product copy, not timing config, per the original ask; flag if that should also move to DB.

## 17. Frontend contract reality check

Checked the actual mobile app (`trackk_new`, `trading-stag`, latest `origin/trading-stag`), not just the backend's Joi schema.

**Order-placement request, as the app actually builds it** (`order_payload_builder.dart:19-36`): `clientID, exchangeSegment, exchangeInstrumentID, productType, orderType, orderSide, timeInForce, disclosedQuantity (hardcoded 0), orderQuantity, limitPrice, stopPrice, userID, tradeType, selection_id`.

| Field | App reality | Implication |
|---|---|---|
| `userID` | Always sent equal to `clientID` (`_client`) | Validates §2's mismatch-rejection — the app structurally cannot trigger the new 400 |
| `isAMO` | **Not sent at all** in the main order-ticket flow — only exists (hardcoded `false`, "not a thing this app places" comment) on the basket-order screen | AMO is entirely unexposed to users today; this backend change alone doesn't make it usable |
| `tradingSymbol` | Not sent — app only sends `exchangeInstrumentID` | §2's gap is backend-internal, not a client-contract mismatch |

**Order-placement response, as the app actually parses it** (`order_response_parser.dart`): reads `success`/`status`, `message`, digs `data.result` for `AppOrderID`/`OrderStatus`/`CancelRejectReason` — **never inspects HTTP status code**, only `response.data`'s shape.

**Real scope gap:** a `202 AMO_ORDER_QUEUED` response is a wholly new shape the app has zero handling for — won't crash, but won't recognize "queued" as anything but unexpected/absent-`success`. Shipping this backend flow does **not** give any user an AMO experience: the app needs new request fields (ask for AMO) and new response handling (recognize/display queued state) first. That app-side work isn't part of this backend flow and isn't scoped here.

**Endpoint path correction:** app calls `POST $tradingApiBaseUrl/api/v1/order/order-entry` (`api_constant.dart:429`), not `/api/order/make-order-entry` as earlier drafts assumed.

## 18. App-version gating mechanism

```text
ForceUpdateConfig (force_update_config.dart)
  minBuild / latestBuild / forceUpdate / killSwitch → ForceUpdateAction (none|optional|force|killSwitch)
```

This is the mechanism a backend-required-field rollout (idempotency key §10; any future AMO request field) should gate against — "required once app build ≥ N" — rather than inventing a new concept. Exact `minBuild` is a product/mobile call, not decided here.

Separately, `RemoteConfigService` (Firebase Remote Config) exists for boolean, non-version-keyed flags — not the right tool for "require field X once on version Y," but useful for a simple AMO-enabled kill switch independent of build number.

## 19. Timings reference — for a future market-config table

Every timing this flow and its neighbors depend on, grounded in actual code/config, sorted chronologically:

| Timing | Value | Source | Scope |
|---|---|---|---|
| Symphony EOD must complete by | before 07:00 (review-stated; exact start not in code) | review, not in code | all — Flow 2 timing |
| Symphony server restart | 07:00 (review-stated) | review, not in code | all |
| Symphony BOD runs | starts after 07:00, ~10-45 min (review-stated range); API unavailable (EOD start, unknown) → (BOD complete, ~07:10-07:45) | review, not in code | all — Flow 2 scheduler must not run in this window; treat 07:45 as the safe floor |
| Broker stops storing AMOs (pre-open freeze starts) | 08:58 | `:74` `AMO_STOP_TIME` | all |
| Stored AMOs sent to exchange | 09:00 | comment `:70-72` | all |
| Pre-open: entry (unrestricted) | 09:00-09:05 | exchange rule | all |
| Pre-open: entry (limit only) | 09:05-09:10 | exchange rule | all — last 2 min random closure |
| Pre-open: matching & trade confirmation | 09:10-09:12 | exchange rule | all — no new entry |
| Pre-open: buffer | 09:12-09:15 | exchange rule | all — no order activity |
| Market open | 09:15 | `:61` `MARKET_OPEN_TIME` | all |
| MIS intraday cutoff | 15:10 | `:63` `CUTOFF_INTRADAY` | MIS, any segment |
| Position-conversion cutoff | 15:10 | `:65` | conversions |
| MIS square-off cutoff | 15:14 | `:68` | MIS square-off |
| **AMO batch-gap end / broker starts storing** | **15:40 in code — confirmed wrong, real value 15:26** (sorts *before* market close, see note below) | `:73` `AMO_START_TIME` | all per code — **superseded, see note below** |
| Default close (CNC/delivery) | 15:30 | `:62` `CUTOFF_DEFAULT` | all, unless overridden |
| FNO (NRML, derivative segment) cutoff | 15:30 | `:64` `CUTOFF_FNO` | NRML + {NSEFO,BSEFO,MCXFO,NCDEX,NSECD,BSECD} |
| **AMO batch-gap start** (= market close) | 15:30 | same as default close | all, when `isAMO` |
| CAS session start | 15:30 | `cas_start` | NSECM/BSECM + CNC only |
| CAS reference-price end / order entry opens | 15:31 | `cas_reference_end` | same |
| CAS market-order cutoff | 15:36 | `cas_market_end` | same |
| CAS limit-order cutoff | 15:37:50 | `cas_limit_end` | same |
| CAS post-close start (AMO blocked before this on CAS days) | 15:50 | `cas_post_close_start` | same |

**Sort order surfaces a real issue:** the corrected AMO start (15:26) sorts *before* market close (15:30) — meaning the broker starts storing AMOs four minutes *before* the market even closes, which doesn't fit the current two-stage model (open → AMO_BATCH_GAP → storing) if 15:26 is correct. Direct consequence of the still-open 15:26 fix, not a new finding.

**Superseded, kept for history only:** this table previously stated "the AMO window itself does not vary by segment, product, or order type — one global pair of constants." A later review round corrected this — see §1a for the real rule (non-F&O delivery after 15:30; F&O limit/market after CAS; MIS after the existing 15:10 cutoff) and its open CAS-segment-scope contradiction. CAS timings already live in `tk_market_config` (60s cache) — the template to extend once §1a's design is settled.

**Pre-open session structure** (09:00-09:15, exchange-mandated, merged into the table above as the 4 "Pre-open: ..." rows): this codebase's AMO/order-placement logic doesn't model any of it today — it only knows "closed until 09:15" for the whole 08:58-09:15 stretch. Whether Trackk wants to support live pre-open-session order entry is a separate, larger product question, not this flow's scope.

**Follow-up, not built this round:** all of the above (pre-open sub-phases, corrected AMO start/stop/release) should move into `tk_market_config` (alongside the existing 6 CAS keys) instead of staying hardcoded — new keys (`amo_start`, `amo_stop`, `amo_place_at`, `preopen_entry_both_end`, `preopen_entry_limit_end`, `preopen_matching_end`) read through the same cached-config-provider pattern as CAS.

**Confirmed precisely: 15:30-15:31 closes new order entry for everyone, not just CAS stocks** — traced in `evaluateCas` (`casWindow.utils.ts:117-122`): once `casZoneStarted` (≥15:30), a non-CAS stock is blocked `"CLOSED"` immediately; a CAS-eligible stock is blocked `"AUCTION_STARTING"` until `cas_reference_end` (15:31). Two code paths, two reasons, same practical result: no new order entry for any stock in that one minute.

## 20. Example request/response

**Queued (AMO_BATCH_GAP, e.g. 15:35 IST):**
```bash
curl -X POST https://stag-api.trackk.in/api/v1/order/order-entry \
  -H "Authorization: Bearer <jwt>" -H "Content-Type: application/json" \
  -d '{
    "clientID": "TF30117", "exchangeSegment": "NSECM", "exchangeInstrumentID": 2885,
    "productType": "CNC", "orderType": "LIMIT", "orderSide": "BUY", "timeInForce": "DAY",
    "disclosedQuantity": 0, "orderQuantity": 1, "limitPrice": 1400, "stopPrice": 0, "isAMO": true
  }'
```
```json
{
  "data": {
    "result": { "AppOrderID": null, "OrderStatus": "AMO_ORDER_QUEUED" },
    "instrumentType": "NSECM",
    "requestUuid": "TKK-a1b2c3"
  },
  "code": "AMO_ORDER_QUEUED",
  "success": true,
  "message": "Your after-market order has been queued and will be sent to the exchange when the broker resumes storing AMOs."
}
```
HTTP `202`. The `data.result` wrapper stays exactly as today, just with `AppOrderID: null` and the new `OrderStatus` value; `requestUuid` is an additive sibling (corrected from an earlier draft that wrongly showed `payload: { requestUuid }` with no `result` at all).

**Rejected — userID mismatch:**
```bash
curl -X POST https://stag-api.trackk.in/api/v1/order/order-entry \
  -H "Authorization: Bearer <jwt>" -H "Content-Type: application/json" \
  -d '{ "clientID": "TF30117", "userID": "someone-else", "...": "..." }'
```
```json
{ "data": null, "code": "VALIDATION_FAILED", "success": false, "message": "userID must match clientID" }
```
HTTP `400`.

**Live submission (market open, or live AMO window with Symphony reachable — unchanged except `requestUuid`):**
```json
{ "data": { "result": { "AppOrderID": "1100000012345678", "ClientID": "TF30117" }, "instrumentType": "NSECM", "requestUuid": "TKK-a1b2c3" }, "code": "SUCCESS", "success": true }
```
HTTP `200`. No `OrderStatus` field, no top-level `message` (confirmed at `orderController.ts:686`, no message arg passed); `requestUuid` is the only addition vs. today.

**Market session API (§16), same AMO_BATCH_GAP moment, e.g. 15:35 IST:**
```bash
curl -X GET "https://stag-api.trackk.in/api/v1/market/session?exchange=NSE&segment=EQUITY&exchangeInstrumentID=2885" \
  -H "Authorization: Bearer <jwt>"
```
```json
{
  "serverTime": "2026-12-15T15:35:00+05:30", "timezone": "Asia/Kolkata", "exchange": "NSE", "segment": "EQUITY",
  "today": { "...": "unchanged" }, "nextSession": { "...": "unchanged" }, "nextTradingDay": { "...": "unchanged" },
  "orderWindow": { "...": "unchanged, CAS-only, as today" },
  "amo": {
    "isAcceptingAmoNow": false,
    "state": "AMO_BATCH_GAP",
    "batchGapWindow": { "startAt": "2026-12-15T15:30:00+05:30", "endAt": "2026-12-15T15:40:00+05:30" },
    "amoWindow": { "startAt": "2026-12-15T15:40:00+05:30", "endAt": "2026-12-16T08:58:00+05:30" },
    "nextTransitionAt": "2026-12-15T15:40:00+05:30",
    "cas": {
      "appliesToday": true, "sessionStart": "2026-12-15T15:30:00+05:30", "referencePriceEnd": "2026-12-15T15:31:00+05:30",
      "marketOrderCutoff": "2026-12-15T15:36:00+05:30", "limitOrderCutoff": "2026-12-15T15:37:50+05:30", "postCloseStart": "2026-12-15T15:50:00+05:30"
    },
    "brokerMaintenance": {
      "note": "Symphony EOD must finish before serverRestartAt; BOD runs after it. API is unavailable for the whole span — exact EOD-start and BOD-complete times are ops-only knowledge, not in code.",
      "serverRestartAt": "2026-12-16T07:00:00+05:30", "eodCompleteBy": "2026-12-16T07:00:00+05:30", "bodCompleteBy": null
    }
  }
}
```
HTTP `200` — the same additive `amo` field from §16. Request shape unchanged; an old client that doesn't read `amo` sees no difference.

**Caveat — this is NOT a generalized, one-size-fits-all example.** The request here carries no `productType`/`orderType`, only `exchange`/`segment`/`exchangeInstrumentID` — the `amo` block shown is at best correct for one instrument-type/order-type combination (e.g. non-F&O CNC delivery). A different order type on the *same* instrument (MIS, or F&O NRML) would have a different real AMO boundary per §1a's corrected rule, and this contract as drafted has no way to return that distinction. Same open question as §16, restated here since it's easy to misread this JSON as a universal answer. Not resolved in this round.

## 21. Database verification needed

Need to confirm the `clientID`/`userID` mismatch-rejection decision (§2) is safe against real data — §17 found the app always sends them equal, but historical DB rows could reflect something else (an old app version, a direct API caller, a backfill). Per this project's standing boundary, I don't query production data myself — read-only, aggregate-only (no PII rows) query for a human to run:

```sql
SELECT COUNT(*) AS mismatch_count, COUNT(DISTINCT client_id) AS distinct_clients_affected
FROM tk_orders
WHERE user_id IS NOT NULL AND user_id != client_id;
```

If `mismatch_count` is 0 (expected, given §17), the new validation is safe to ship as a hard rejection. If not, those rows need a look before this goes live.

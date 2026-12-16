# AMO — API Contract: End-to-End Order Flow (for Frontend)

Epic: **ENG-846**. One flow, start to finish, with the exact request/response body for every call. Status per call: **shipped** (Flow 1, live today) or **proposed** (Flows 2–10, not built yet — plan only).

All real routes below were verified directly against `tk_frontend_trading_api` route files, not assumed.

**Open, not resolved by this doc — host/path prefix mismatch.** Every curl example below uses `https://api.trackk.in/api/v1/...`. The app's actual configured base URLs are `https://prod-api.trackk.in/trading/api/v1/...` (prod) and `https://stag-api.trackk.in/trading/api/v1/...` (staging), per frontend's field-name check. This repo's Express route files only define the path after the gateway (`/order-entry`, `/market/session`, etc.) — the host and `/trading` segment are added by infra/gateway config outside this repo, so it can't be confirmed from here. Needs confirming with whoever owns the API gateway before frontend builds against these URLs as written.

**Open, not resolved by this doc — zero client-side consumption today.** Checked against the actual Flutter app (`trackk_new`, `trading-stag` branch): `isAMO` is hardcoded `false` in the request builder (`lib/models/order_placement_models.dart:55`, with an explicit comment that nothing may set it true) and there is no code anywhere in `lib/` referencing `requestUuid`, `fundCheck`, `priceBandWarning`, `AMO_ORDER_QUEUED`, `QUEUED`/`SUBMITTING` statuses, or `GET market/session`. The order-entry response parser (`order_response_parser.dart:56-59`) would classify a queued-AMO response (`AppOrderID` empty, `action == place`) as `OrderStatusUnknown`, not a success. "Shipped, Flow 1" below means shipped on the backend only — the app cannot trigger or display any of it yet.

**Status: corrections pending re-approval (2026-12-16).** The "approved, safe to build against" status below was wrong — frontend (@Nidhi) checked this doc against live production captures and real app-parser code and found several "confirmed against real code" claims here did not match reality. Re-verified directly against this repo's `userController.ts`/`user.services.ts`, `orderbookRead.service.ts`, and `api-response.ts`; corrections below are confirmed, not just reported. Flow docs (`flow-01`, `flow-04`, `flow-06`, `flow-09`, `flow-10`) are synced to this contract's structure but not to these corrections yet.

```mermaid
sequenceDiagram
    participant App
    participant API as Backend
    participant Sched as Scheduler (Flow 2, proposed)
    participant Broker as Symphony

    App->>API: POST /order-entry (isAMO:true, outside market hours)
    API-->>App: 202 AMO_ORDER_QUEUED (+fundCheck, +priceBandWarning)
    App->>API: GET /api/v1/market/session
    API-->>App: amo{} status block
    App->>API: GET /get-orderbook
    API-->>App: order_status: QUEUED / SUBMITTING
    App->>API: DELETE /cancel-order or PUT /modify-order (requestUuid)
    API-->>App: 200 / 409 ORDER_SUBMITTING
    Note over Sched,Broker: AMO window opens next trading day
    Sched->>Broker: resubmit queued order
    Broker-->>Sched: filled / rejected
```

---

## 1. Place an order outside market hours

**`POST /api/v1/order/order-entry`** — shipped (Flow 1). URL unchanged from today.

```bash
curl -X POST https://api.trackk.in/api/v1/order/order-entry \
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
    "orderQuantity": 50,
    "limitPrice": 1400,
    "stopPrice": 0,
    "isAMO": true
  }'
```

**Request body — every field already exists today** (`MakeOrderEntryRequest`). The only thing new is sending `isAMO: true` outside market hours instead of getting rejected — `isAMO` itself is an existing field too, previously only honored inside the broker's own live AMO window.

**This same request produces one of three distinct outcomes depending on when it lands — they are not three versions of the same shape, keep them separate:**

**Naming correction, confirmed against real code (`src/utilities/api-response.ts`, `ApiResponse.result`) — every example below uses `data` as the outer wrapper key, matching the app's existing parser exactly. An earlier draft of this doc used `payload` throughout, which does not match what the app actually receives or reads — that was a bug in this doc, not a proposed rename. `ApiResponse.result(res, data, status, code, success, message)` always serializes to `res.json({ data, success, code, message })`, confirmed at every call site below.**

**Correction (frontend field-name check, confirmed against `userController.ts`/`user.services.ts` pattern — `orderController.ts:686` passes `{ result: data?.result, instrumentType }` straight through with no `message` argument):** a successful order today has **no `OrderStatus`** in `data.result` (Symphony returns `AppOrderID` + `ClientID` only) and **no top-level `message`** (the param is optional and nothing is passed on this path, so the key serializes as `undefined`/absent). The examples below were wrong on both points — fixed:

**(a) Regular market hours — same `data.result` shape as today (`AppOrderID`, `ClientID`, no `OrderStatus`); `requestUuid` is a new additive sibling (every order gets a `requestUuid` at request time regardless of outcome, so it's sent here too, not just on the queued path). No top-level `message` on success today — not added by this flow:**
```json
{ "data": { "result": { "AppOrderID": "1100000012345678", "ClientID": "TF30117" }, "instrumentType": "NSECM", "requestUuid": "TKK-a1b2c3" }, "code": "SUCCESS", "success": true }
```
HTTP `200`. Confirmed at `orderController.ts:686`: `apiResponse.result(res, { result: data?.result, instrumentType }, ...)`.

**(b) Live AMO window, Symphony reachable (today 15:40 → next-day 08:58) — same addition. The broker is called inline, right now, same as always — `AppOrderID` is still returned, `requestUuid` is additionally sent alongside it:**
```json
{ "data": { "result": { "AppOrderID": "1100000012345678", "ClientID": "TF30117" }, "instrumentType": "NSECM", "requestUuid": "TKK-a1b2c3" }, "code": "SUCCESS", "success": true }
```
HTTP `200`. Same shape as (a) — the app does not need to branch on this case at all.

**(c) `AMO_BATCH_GAP` (today 15:30–15:40) — the new, third case. No inline Symphony call happens at all; the order is queued for the scheduler to submit later, so there is no broker order id yet. Correction: since (a)/(b) have no `OrderStatus` field today (see above), `OrderStatus` is a genuinely new field on `data.result` in this case, not a new value on an existing field — the app's parser needs to add handling for it, it is not a drop-in. `AppOrderID:null` plus `requestUuid`/`fundCheck`/`priceBandWarning` added as siblings. Confirmed at `orderController.ts:612`: `apiResponse.result(res, { requestUuid }, ...)` is today's actual queued call — this flow extends that same `data` object with `result`/`fundCheck`/`priceBandWarning`:**
```json
{
  "data": {
    "result": { "AppOrderID": null, "OrderStatus": "AMO_ORDER_QUEUED" },
    "instrumentType": "NSECM",
    "requestUuid": "TKK-a1b2c3",
    "fundCheck": {
      "status": "LIKELY_INSUFFICIENT",
      "estimatedRequired": 70000,
      "otherQueuedRequired": 15000,
      "available": 60000,
      "shortfall": 25000,
      "message": "This order plus your other queued after-market orders may exceed your available balance by about ₹25,000. We'll still try to place it."
    },
    "priceBandWarning": {
      "limitPrice": 1400,
      "bandHigh": 1250,
      "bandLow": 950,
      "message": "This limit price is far outside today's expected band."
    }
  },
  "code": "AMO_ORDER_QUEUED",
  "success": true,
  "message": "Your after-market order has been queued and will be sent to the exchange when the broker resumes storing AMOs."
}
```
HTTP `202`.

**`fundCheck` and `priceBandWarning` do not follow the same presence rule — don't treat them as a pair:**

| Field | When present |
|---|---|
| `fundCheck` | Present **every time** case (c) happens, *as long as the `ENABLE_AMO_FUND_CHECK` flag is on* — regardless of whether funds are actually sufficient. `status` is one of `"SUFFICIENT" \| "LIKELY_INSUFFICIENT" \| "UNKNOWN"`. Entirely absent (key missing, not `null`) only when that flag is off. |
| `priceBandWarning` | Present **only when** the limit price is actually outside today's band by more than the tolerance. Within band → key absent. Not flag-gated the same way `fundCheck` is. |

Both are **optional, additive, non-blocking** — the order queues regardless of either one's content.

**What's actually new here, field by field:**

| Field | Status |
|---|---|
| Case (c) `data.result` | **`AppOrderID` EXISTING (now `null`); `OrderStatus` is a NEW field**, not present in (a)/(b) today — correction, see above. The app's parser needs new branching to read it, not a drop-in. |
| `code: "AMO_ORDER_QUEUED"` | **NEW** — shipped, Flow 1. |
| `requestUuid` on `data` | **NEW, additive only, present in all three cases (a)/(b)/(c)** — shipped, Flow 1. Every order gets a `requestUuid` at request time regardless of outcome, so it's sent even when `AppOrderID` is already present. |
| `fundCheck`, `priceBandWarning` siblings on `data` | **NEW, additive only, case (c) only** — added next to `result`, not replacing it. |
| `fundCheck` object | **NEW** — proposed, Flow 6. Not built yet. |
| `priceBandWarning` object | **NEW** — proposed, Flow 10 §1a. Not built yet. |
| Everything else in the request body | **EXISTING** — unchanged, same contract as today's order-entry. |

**Symbol banned/suspended/delisted is not a synchronous order-entry rejection — corrected, cross-checked against Flow 10's actual design.** An earlier draft of this doc showed a synchronous `400 AMO_SYMBOL_INELIGIBLE` here, implying the eligibility check runs at order-entry call time. Flow 10 §1/§16 designs this differently: the symbol-ban check (`checkAmoSymbolEligibility`) runs **asynchronously, at release/retry time**, called by Flow 2's scheduler just before resubmitting a queued order to Symphony — not at the original order-entry call, which still returns `202 AMO_ORDER_QUEUED` (case (c) above) regardless of symbol eligibility. A banned symbol surfaces later as `order_status: "SUBMISSION_FAILED"` on the orderbook read (step 3), with the reason catalogued via the same `tk_order_error_catalog` mechanism (`code: "SYMBOL_BANNED"`), not as an immediate HTTP error.

**Full catalog of rejection codes/copy** — compiled from the backend's real error catalog (`tk_order_error_catalog`, read end-to-end this round) plus Figma's dev-ready mockups. These are today's **existing**, already-shipped rejection reasons shown at **read time** on a resolved order (not new codes this work introduces) — listed in full per feedback, since the doc previously only showed one example (`SYMBOL_BANNED`):

| Code | User-facing copy |
|---|---|
| `T2T_INTRADAY_BLOCKED` | Intraday isn't allowed in trade-for-trade stocks. Place a delivery order. |
| `SCRIP_MIS_BLOCKED` | Intraday isn't allowed in this stock. |
| `STOPLOSS_PREOPEN` | Stop-loss orders aren't allowed in the pre-open session. |
| `MARKET_ORDER_NOT_TRADED` | Market orders aren't allowed as this stock hasn't traded today. Place a limit order. |
| `MARKUP_PRICE` | Order cancelled as it could have traded beyond the allowed price band. |
| `SELF_TRADE` | Order cancelled as it could have traded against your own order. |
| `EOD_STATE` | The market is closed for this stock. Try in the next session. |
| `POA_DISABLED` | Authorise these holdings for sale (POA/DDPI), then place the order again. |
| `TXN_VALUE_LIMIT` | Order value is above the allowed limit. Reduce the quantity. |
| `MARKETS_NOT_OPEN` | The market isn't open yet. Try again at market open. |
| `SL_CALL_AUCTION` | Stop-loss orders aren't allowed in this auction session. |
| `FREEZE_QTY` | Quantity is above the exchange freeze limit. Split it into smaller orders. |
| `NO_MARKET_OPTIONS` | Market orders aren't allowed for options. Place a limit order. |
| `TICK_SIZE` | Price must be a multiple of the tick size. |
| `LIMIT_PRICE_ZERO` | Enter a valid limit price. |
| `MARKET_ORDER_PERIOD` | Market orders aren't allowed right now. Place a limit order. |
| `LPP_RANGE` | Your price is outside the allowed price protection range. Try a price closer to the market. |
| `CNC_BUY_AFTER_SELL` | You've sold holdings, so delivery (CNC) buy orders are blocked for now. |
| `NOT_IN_MIS_BASKET` | Intraday isn't available for this stock. You can still buy it for delivery. |
| `MIS_SHORT_BLOCKED` | You can't sell shares you don't own for intraday in this stock. |
| `MARKET_ORDER_OUT_OF_RANGE` | Market orders aren't allowed at this price level. Place a limit order. |
| `MARKET_ORDER_RESTRICTED` | Market orders aren't allowed in this session. Place a limit order. |
| `INSUFFICIENT_MARGIN` | Not enough funds for this order. Add funds or reduce the quantity. |
| `T2T_SHORT_SELL` | This stock is trade-for-trade. You can only sell shares you already hold. |
| `SECURITY_NOT_ALLOWED` | This stock isn't available for trading in this market. |
| `PRICE_OUT_OF_RANGE` | Your price is outside the allowed range. Try a price closer to the market. |
| `TRIGGER_OUT_OF_RANGE` | Trigger price is outside the allowed range. Adjust it and try again. |
| `TRIGGER_INVALID` | Trigger price isn't valid. Adjust it and try again. |
| `USER_CANCELLED` | Order cancelled. |
| `CANCELLED_AT_CLOSE` | Cancelled at market close. |
| `CANCELLED_UNMATCHED` | Cancelled because the order wasn't matched in the session. |
| `IBC_BLOCKED` | Trading in this stock is restricted by the exchange because the company is under an insolvency process (IBC). |
| `ASM_MIS_BLOCKED` | Intraday isn't allowed on this stock because it is under exchange surveillance (ASM). |
| `ASM_CNC_BLOCKED` | This stock is under exchange surveillance (ASM), so delivery buying is restricted. |
| `ESM_BLOCKED` | Trading in this stock is restricted because it is under exchange surveillance (ESM). |
| `ASM_GSM_SELL_BLOCKED` | Shares of ASM/GSM stocks can only be sold once they are in your demat (after T+2). |
| `INVALID_PAN` | Your PAN doesn't match exchange records. Contact support. |
| `NO_HOLDING_TO_SELL` | You don't have enough shares to sell. |
| `MAX_ORDER_VALUE` | Order value is above the single-order limit. Split it into smaller orders. |
| `PENDING_ORDER_LIMIT` | Your open orders have reached the order value limit. Cancel some and try again. |
| `LOT_SIZE` | Quantity must be in multiples of the lot size. |
| `INSTRUMENT_STATE` | This stock can't be traded right now. |
| `PREOPEN_NOT_ELIGIBLE` | This stock can't be traded in the pre-open session. |
| `OPTION_STRIKE_RANGE` | This option strike is too far from the current price to trade. |
| `ILLIQUID_CONTRACT` | This contract is too illiquid to trade. |
| `CIRCUIT_LIMIT` | Price is outside the circuit limits for this stock. Try a price within the limit. |
| `INVALID_ORDER_DATA` | Order details are invalid. Please check and try again. |
| `NO_CHANGE_TO_MODIFY` | Nothing to change. Update the price, quantity or type to modify the order. |
| `ORDER_NOT_OPEN` | This order is no longer open. |
| `AMO_STOPPED` | After-market orders aren't being accepted for this exchange. |
| `ACCOUNT_BLOCKED` | Only closing existing positions is allowed on your account. Contact support. |
| `EXCHANGE_NOT_ENABLED` | Your account isn't enabled for this exchange. Contact support. |
| `SCRIP_BLOCKED` | Trading in this stock isn't allowed right now. |
| `SERVICE_UNAVAILABLE` | The exchange isn't accepting orders right now. Please try again shortly. |

All of the above are today's **existing** catalog, already shipped. Flow 10 adds two **new** codes to this same catalog for AMO-specific release-time rejection (both async — surfaced as `order_status: "SUBMISSION_FAILED"` on the orderbook read, step 3, never as a synchronous order-entry HTTP error):

| Code | User-facing copy | Status |
|---|---|---|
| `SYMBOL_BANNED` | This stock is currently not tradable. | **NEW** — proposed, Flow 10 §16. Scheduler-side pre-resubmission check (`checkAmoSymbolEligibility`), not an order-entry-time check. |
| `SYMPHONY_404_AMBIGUOUS_ESCALATED` | (copy not yet decided — Flow 10 §17, resolving a 404-ambiguity risk, open question) | **NEW** — proposed, Flow 10 §17. |

`AMO_STOPPED` (existing, in the table above) is the one already-catalogued code closest to "AMO not accepted right now," and is also release-time/read-time only, same as the two new codes — there is no synchronous `400`-style symbol-eligibility rejection anywhere in this flow's or Flow 10's design.

### Basket orders

Mounted at **both** `POST /api/v1/order/basket-order` (current/v1) and `POST /api/order/basket-order` (legacy mount, same handler — both real, both live). Use the `/api/v1` one as canonical going forward.

Proposed, Flow 9. **Request is almost entirely existing** — only `isAMO` per leg is new (it already exists as a top-level field on single orders; new here is that it's honored on a basket leg at all):

```diff
 { "orders": [
-    { "exchangeSegment": "NSECM", "exchangeInstrumentID": 2885, "orderSide": "BUY", "orderQuantity": 10 },
+    { "exchangeSegment": "NSECM", "exchangeInstrumentID": 2885, "orderSide": "BUY", "orderQuantity": 10, "isAMO": true },
     { "exchangeSegment": "NSECM", "exchangeInstrumentID": 3456, "orderSide": "SELL", "orderQuantity": 5, "isAMO": false }
 ] }
```

**A single basket-order-entry call is always homogeneous — fully live, or fully queued. There is no mixed per-leg response in one call** (Flow 9 §1a/§2: a queued response can't reuse the live shape since it never has broker results, so the two never mix).

**(a) All legs live — today's existing fields unchanged; `requestUuid` added per leg even though `appOrderID` is already present, same reasoning as the single-order case above. Wrapped in the real `data` envelope, confirmed at `orderController.ts:792`: `apiResponse.result(res, { orders: items, successCount, failureCount }, ..., buildBasketSummaryMessage(...))`:**
```json
{
  "data": {
    "orders": [
      { "error": false, "appOrderID": "1100000012345678", "requestUuid": "TKK-leg1", "exchangeSegment": "NSECM", "exchangeInstrumentID": 2885, "orderSide": "BUY", "message": "Order placed" },
      { "error": false, "appOrderID": "1100000012345679", "requestUuid": "TKK-leg2", "exchangeSegment": "NSECM", "exchangeInstrumentID": 3456, "orderSide": "SELL", "message": "Order placed" }
    ],
    "successCount": 2,
    "failureCount": 0
  },
  "success": true,
  "code": "SUCCESS",
  "message": "2 orders placed successfully"
}
```
This is the real shape today (`data: {orders, successCount, failureCount}`, per-item `{error, appOrderID, exchangeSegment, exchangeInstrumentID, orderSide, message}`) — not `success`/`orderCount` as an earlier draft of this doc incorrectly showed, and not a bare top-level object either (an earlier draft also omitted the real `data` wrapper). `requestUuid` is the one new addition, sent on every leg regardless of outcome.

**(b) All legs queued, only when every leg in the call is `isAMO:true` during `AMO_BATCH_GAP` — same envelope and inner shape as (a), minimal addition, no new wrapper:**
```json
{
  "data": {
    "orders": [
      { "error": false, "appOrderID": null, "requestUuid": "TKK-leg1", "exchangeSegment": "NSECM", "exchangeInstrumentID": 2885, "orderSide": "BUY", "message": "Order queued" },
      { "error": false, "appOrderID": null, "requestUuid": "TKK-leg2", "exchangeSegment": "NSECM", "exchangeInstrumentID": 3456, "orderSide": "SELL", "message": "Order queued" }
    ],
    "successCount": 2,
    "failureCount": 0,
    "basketGroupId": "bg-9f21"
  },
  "success": true,
  "code": "SUCCESS",
  "message": "2 orders queued successfully"
}
```
Same `data.orders`/`successCount`/`failureCount` fields as (a); the only additions are `requestUuid` per leg (`appOrderID` stays present but `null`, same pattern as the single-order case above) and one new field, `basketGroupId`, inside `data`.

| Field | Status |
|---|---|
| `isAMO` per leg (request) | **NEW** — proposed, Flow 9. The field exists elsewhere; this flow is what makes it honored per-leg in a basket. |
| Response (a), `data: {orders, successCount, failureCount}` | **EXISTING** — unchanged, zero new fields; this is what the live response looks like today. |
| Response (b), same `data: {orders, successCount, failureCount}` + `requestUuid` per leg + `basketGroupId` | **NEW fields only, same shape** — proposed, Flow 9. No new wrapper; the app's existing parser keeps reading `data.orders`/`successCount`/`failureCount` unchanged and only needs to additionally read `requestUuid`/`basketGroupId` when present. |
| `x-request-id` header | **EXISTING** — already wired (`orderIdempotencyGuard`), dedupes retries for 60s. Already sent by the app today — no change needed, just keep sending a fresh uuid per real attempt. |

---

## 2. Check market/AMO session status

**`GET /api/v1/market/session`** — shipped (Flow 1). (Earlier draft of this doc was missing the `/api` prefix — fixed.)

`exchange` and `segment` are **required** query params (`400` if missing or not one of the allowed values); `exchangeInstrumentID` is the only **optional** one.

```bash
# Full example — all 3 params
curl "https://api.trackk.in/api/v1/market/session?exchange=NSE&segment=EQUITY&exchangeInstrumentID=2885" \
  -H "Authorization: Bearer <jwt>"
```

```bash
# exchangeInstrumentID omitted — the only param that can be: exchange/segment stay required
curl "https://api.trackk.in/api/v1/market/session?exchange=NSE&segment=EQUITY" \
  -H "Authorization: Bearer <jwt>"
```

Full real response shape (`MarketSessionResponse`, `marketSession.utils.ts`) — the earlier draft of this doc only showed `{serverTime, session, amo{}}`, which was missing most of the actual response. There is **no top-level `session` field** in the real shape; session-type concepts live nested under `today.status`/`today.currentSession`:

```json
{
  "serverTime": "2026-12-15T15:35:00+05:30",
  "timezone": "Asia/Kolkata",
  "exchange": "NSE",
  "segment": "EQUITY",
  "today": {
    "date": "2026-12-15",
    "dayType": "TRADING",
    "isTradingDay": true,
    "status": "CLOSED",
    "currentSession": null,
    "sessions": ["PRE_OPEN", "NORMAL"]
  },
  "nextSession": { "name": "PRE_OPEN", "startsAt": "2026-12-16T09:00:00+05:30" },
  "nextTradingDay": "2026-12-16",
  "orderWindow": { "appliesToday": false },
  "amo": {
    "isAcceptingAmoNow": false,
    "state": "AMO_BATCH_GAP",
    "batchGapWindow": { "startAt": "2026-12-15T15:30:00+05:30", "endAt": "2026-12-15T15:40:00+05:30" },
    "amoWindow": { "startAt": "2026-12-15T15:40:00+05:30", "endAt": "2026-12-16T08:58:00+05:30" },
    "nextTransitionAt": "2026-12-15T15:40:00+05:30",
    "cas": { "appliesToday": true, "sessionStart": "2026-12-15T15:30:00+05:30", "referencePriceEnd": "2026-12-15T15:31:00+05:30", "marketOrderCutoff": "2026-12-15T15:36:00+05:30", "limitOrderCutoff": "2026-12-15T15:37:50+05:30", "postCloseStart": "2026-12-15T15:50:00+05:30" },
    "brokerMaintenance": { "note": "Symphony EOD must finish before serverRestartAt; BOD runs after it. API is unavailable for the whole span.", "serverRestartAt": "2026-12-16T07:00:00+05:30", "eodCompleteBy": "2026-12-16T07:00:00+05:30", "bodCompleteBy": null }
  }
}
```

| Field | Status |
|---|---|
| `serverTime`, `timezone`, `exchange`, `segment`, `today{}`, `nextSession`, `nextTradingDay`, `orderWindow` | **EXISTING** — unchanged, already returned today exactly like this. |
| `amo{}` block | **NEW** — shipped, Flow 1. The whole object is new and purely additive; an old client that doesn't read it sees no difference. |
| `amo.state` values `AMO_PRE_OPEN_FREEZE`, and `today.status`/`currentSession` gaining `MARKET_DATA_UNAVAILABLE` handling | **NEW** — proposed, Flow 5. Not built yet. |

---

## 3. View the order in the Orders tab

**`GET /api/v1/order/get-orderbook`** — existing endpoint, real route confirmed.

```bash
curl "https://api.trackk.in/api/v1/order/get-orderbook?clientID=TF30117" \
  -H "Authorization: Bearer <jwt>"
```

**Field-name correction, confirmed against real code (`orderController.ts:1358`):** this endpoint does **not** use the `data` envelope at all — `getOrders` hand-builds its own response, bypassing `ApiResponse.result` entirely: `res.json({ type: "success", code: "s-orders-0001", description: "...", result: result.orders, pagination: ... })`. The array of orders is under **`result`**, not `orders` and not `data` — an earlier draft of this doc showed a bare `{orders: [...]}` shape, which was wrong on both the wrapper and the field name.

**Casing correction (frontend field-name check, confirmed against `orderbookRead.service.ts:142,162-164,211,228,266,286`):** each row is Symphony's own PascalCase order object, passed through largely unmodified — `AppOrderID`, `OrderStatus`, `TradingSymbol`, `OrderQuantity`, not the camelCase/snake_case `appOrderID`/`order_status`/`symbol`/`qty` this doc showed below. There is no casing-normalization layer in this service. Fixed:

Same per-row fields, same shape as today — the only change is two new values a field can now hold, plus one new field. `requestUuid` is sent on **every** row, Scheduled or not — not only when `AppOrderID` is still null:

```diff
 { "type": "success", "code": "s-orders-0001", "description": "Success order book", "result": [
-  { "AppOrderID": "1100...", "OrderStatus": "PLACED", "TradingSymbol": "VODAFONE IDEA", "OrderQuantity": 50 }
+  { "AppOrderID": "1100...", "requestUuid": "TKK-a1b2c3", "OrderStatus": "PLACED", "TradingSymbol": "VODAFONE IDEA", "OrderQuantity": 50 }
+  { "AppOrderID": null, "requestUuid": "TKK-a1b2c3", "OrderStatus": "QUEUED", "TradingSymbol": "VODAFONE IDEA", "OrderQuantity": 50 }
 ], "pagination": { "...": "unchanged" } }
```

| Field | Status |
|---|---|
| `requestUuid` on an order-book row | **NEW** — proposed, Flow 3/4. `AppOrderID` already existed; `requestUuid` is net-new, and sent on every row (not only Scheduled ones) so a Pending/Executed row can also be acted on by `requestUuid` — same `requestUuid` sent back on queue/placement (step 1), and what section 4's cancel/modify call takes as input. |
| `AppOrderID: null` | **NEW usage** — the field already existed, but a null value here (meaning "not yet at the broker") is new; today every row always had a real broker id. |
| `OrderStatus: "QUEUED"` / `"SUBMITTING"` | **NEW values** — proposed, Flow 2/4. `OrderStatus` itself is an existing field (PascalCase, Symphony-sourced); these two string values didn't exist before. |
| Everything else (`TradingSymbol`, `OrderQuantity`, etc.) | **EXISTING** — unchanged, PascalCase throughout (Symphony passthrough, no casing-normalization layer). |

**Open, not resolved by this doc:** the mobile app's response parsers elsewhere on this page (order-entry, cancel/modify) key off camelCase (`appOrderID`) while this endpoint is PascalCase (`AppOrderID`) — confirm with frontend whether that's an intentional per-endpoint inconsistency the app already handles, or something this doc is still getting wrong.

**Status label mapping for the UI** (Flow 1 §3 / PRD §8 / Figma dev-ready mockups — six badges, not a map edit, real frontend work):

```text
QUEUED, SUBMITTING        → "Scheduled"
OPEN / TRIGGERED / PARTIAL → "Pending"  (live at exchange, unchanged)
FILLED                     → "Executed"
PARTIAL + fill < qty       → "Partially executed"
SUBMISSION_FAILED, CONFIRM_FAILED, broker REJECTED → "Rejected"
CANCELLED                  → "Cancelled"
```

---

## 4. Cancel / modify a scheduled order

Real routes, both existing endpoints getting a new identifier option — **not** `POST /cancel` with a JSON body as an earlier draft of this doc incorrectly showed:

- **`DELETE /api/v1/order/cancel-order`** — takes **query params**, not a JSON body. `appOrderID`+`clientID` required today; `tradeType` optional.
- **`PUT /api/v1/order/modify-order`** — JSON body, unchanged shape (`ModifyOrderSchema`).

Proposed, Flow 3: add `requestUuid` as an alternative query param on cancel (and body field on modify), for a Scheduled order that has no `appOrderID` yet. Exactly one of `requestUuid` / `appOrderID` per call, never both.

```bash
# NEW: cancel a still-queued (Scheduled) order — not possible at all today
curl -X DELETE "https://api.trackk.in/api/v1/order/cancel-order?requestUuid=TKK-a1b2c3&clientID=TF30117" \
  -H "Authorization: Bearer <jwt>"
```

```bash
# EXISTING: cancel a live (Pending) order — completely unchanged
curl -X DELETE "https://api.trackk.in/api/v1/order/cancel-order?appOrderID=1100000012345678&clientID=TF30117" \
  -H "Authorization: Bearer <jwt>"
```

All three wrapped in the real `data` envelope (`orderController.ts:1138`: `apiResponse.result(res, data, ...)` — same helper, same `{data, success, code, message}` shape as every other endpoint on this page):

```json
// 200 — cancelled before ever reaching the broker, resolved DB-only. Code name per Flow 3 §2's actual design.
{ "data": { "requestUuid": "TKK-a1b2c3" }, "success": true, "code": "ORDER_CANCELLED_QUEUED", "message": "Your queued after-market order has been cancelled and will not be sent to the exchange." }
```

```json
// 409 — NEW code, proposed Flow 2/3 (reserved for the SUBMITTING mutex window). Doesn't exist today at all.
{ "data": null, "success": false, "code": "ORDER_SUBMITTING", "message": "This order is being sent to the exchange right now and can no longer be cancelled." }
```

```json
// 400 — NEW, proposed Flow 3. Returned before any Symphony call, unlike today's post-hoc terminal check.
{ "data": null, "success": false, "code": "ORDER_ALREADY_TERMINAL", "message": "This order has already been cancelled, rejected or filled." }
```

Same `requestUuid`/`appOrderID` choice applies to modify — a queued order must be modifiable by `requestUuid` too, since it has no `appOrderID` yet:

```bash
# NEW: modify a still-queued (Scheduled) order — requestUuid in the body instead of appOrderID
curl -X PUT https://api.trackk.in/api/v1/order/modify-order \
  -H "Authorization: Bearer <jwt>" -H "Content-Type: application/json" \
  -d '{ "requestUuid": "TKK-a1b2c3", "limitPrice": 1420, "orderQuantity": 50 }'
```

```bash
# EXISTING: modify a live (Pending) order — completely unchanged
curl -X PUT https://api.trackk.in/api/v1/order/modify-order \
  -H "Authorization: Bearer <jwt>" -H "Content-Type: application/json" \
  -d '{ "appOrderID": "1100000012345678", "limitPrice": 1420, "orderQuantity": 50 }'
```
```json
// 200 — same new-code pattern as cancel above, per Flow 3 §2. Wrapped in the real data envelope,
// confirmed at orderController.ts:1053: apiResponse.result(res, { message, appOrderID }, ...).
{ "data": { "requestUuid": "TKK-a1b2c3" }, "success": true, "code": "ORDER_MODIFIED_QUEUED", "message": "Your queued after-market order has been updated." }
```

| Field | Status |
|---|---|
| `requestUuid` as a cancel (query param) / modify (body field) identifier | **NEW** — proposed, Flow 3. Only usable because the orderbook read (step 3) now returns it per row. |
| `appOrderID`+`clientID` as cancel query params, `appOrderID` body field on modify | **EXISTING** — completely unchanged for a live (Pending) order. |
| `409 ORDER_SUBMITTING` | **NEW** — proposed, Flow 2/3. New status code, doesn't exist today. |
| "Partly bought: cancel remaining?" prompt | **EXISTING** — already how a `PARTIAL` broker order behaves; no change for this flow. |

---

## 5. Order resolves (scheduler release) — proposed, Flow 2

No app call — backend-only. The app observes the result via the order-book read (step 3) or a notification.

```text
QUEUED --(scheduler tick, AMO window open)--> SUBMITTING --> one of:
  CONFIRMED  → broker status (PLACED / FILLED / PARTIAL)
  SUBMISSION_FAILED → "Rejected", reason shown, one-tap Retry (pre-filled from the original order)
  CONFIRM_FAILED    → "Rejected" (rare — broker accepted, our own write failed)
```

- Retry pre-fill data source — **open question**, not yet confirmed buildable (Flow 2 §16 / Flow 3 §17).
- Rejection reasons rendered here reuse the same catalog shown in full in step 1 (`tk_order_error_catalog`) — symbol banned/suspended (Flow 10), insufficient funds at release (Flow 2/6, cross-referenced, classifier not finalized), price-band/circuit (existing, `CIRCUIT_LIMIT`/`MARKUP_PRICE`/`PRICE_OUT_OF_RANGE`).

---

## 6. Wallet / Available Balance — proposed, Flow 6 (added round-2)

**`GET /api/v1/user/getBalance`** — existing endpoint, real route confirmed. No curl was given for this in an earlier draft of this doc — added below.

```bash
curl https://api.trackk.in/api/v1/user/getBalance \
  -H "Authorization: Bearer <jwt>"
```

**Correction (frontend field-name check, confirmed against `userController.ts:20-23` → `user.services.ts:5-16`): there is no `{balance}` field anywhere in this response today.** `getBalance` passes through `response.data?.result` from the broker unmodified — the `apiResponse.result(res, responseData, ...)` call wraps that raw Symphony structure in `data`, nothing more. The real shape is `data.BalanceList[].limitObject.RMSSubLimits.netMarginAvailable` (the field the app currently reads and shows as "balance"), plus sibling fields like `cashAvailable`, `collateral`, `marginUtilized`, `MTM`. The earlier `{"balance": 20000.0}` "existing" baseline in this doc does not exist in the code — fixed:

```diff
 {
   "data": {
     "BalanceList": [{
       "limitHeader": { "...": "unchanged" },
       "limitObject": {
         "RMSSubLimits": {
           "cashAvailable": 12000.0,
           "collateral": 3000.0,
           "marginUtilized": 0.0,
-          "netMarginAvailable": 20000.0
+          "netMarginAvailable": 20000.0,
+          "availableBalance": 15000.0,
+          "heldForOrders": 5000.0
         },
         "marginAvailable": { "...": "unchanged" }
       }
     }]
   },
   "success": true,
   "code": "SUCCESS"
 }
```

**Open, not resolved by this doc:** exact placement of `availableBalance`/`heldForOrders` within `RMSSubLimits` (shown above) vs. elsewhere in the structure is a guess, not confirmed against real code or a backend implementation — needs sign-off before Flow 6 builds against it.

| Field | Status |
|---|---|
| `netMarginAvailable` (shown in app as "balance"), `cashAvailable`, `collateral`, `marginUtilized`, `MTM`, etc. | **EXISTING** — raw Symphony passthrough, unmodified by this backend. |
| `availableBalance`, `heldForOrders` | **NEW** — proposed, Flow 6. Not built yet. Placement within the structure not yet confirmed. |

- Never a hard ledger hold (confirmed: no reserve/debit API exists) — this is a computed display value, matches Figma's explicit dev note that a real fund block isn't buildable today.
- Hard rejection only happens at release (step 5), with message: *"The order is rejected due to an insufficient balance in your wallet."* — **NEW** message/behavior, proposed Flow 2/6.

---

## 7. Everything not in scope of any flow yet

- **GTT orders** — architecturally separate, no AMO interaction (Flow 8). GTT-Intraday block relies on a Symphony default today, not real validation — gap, not yet fixed.
- **Gold & Silver order screens** — same `/order-entry` endpoint, untested assumption (Flows 1/9/10).
- **Analytics** — PRD's coded `reason` values (`market_closed`/`insufficient_funds`/`price_band`) are not wired to any AMO rejection path yet (release-time failures have no synchronous HTTP response to hook an event off).

---

## 8. Summary table — everything NEW vs. what's already there

| Field / status | Call | New or existing? | Flow | Built? |
|---|---|---|---|---|
| `data` as the outer envelope key, on every endpoint except `market/session` and `get-orderbook` (which use `result`, not `data`) | all | **EXISTING** — zero change. Confirmed via `src/utilities/api-response.ts`. An earlier draft of this doc used `payload` throughout; corrected to match reality. | — | already live |
| Case (c) `202 AMO_ORDER_QUEUED` + `requestUuid` | order-entry | **NEW** response shape, only for the `AMO_BATCH_GAP` case (endpoint itself existing) | 1 | shipped |
| Cases (a)/(b) regular-hours and live-AMO-window responses | order-entry | **EXISTING** — zero change, `AppOrderID` still returned (no `OrderStatus`, no top-level `message` — corrected, see §1) | — | already live |
| `amo{}` block | market/session | **NEW** object (endpoint itself existing) | 1 | shipped |
| `fundCheck` | order-entry | **NEW** object, present whenever its flag is on | 6 | proposed |
| `priceBandWarning` | order-entry | **NEW** object, present only when price is out of band | 10 | proposed |
| `availableBalance` / `heldForOrders` | wallet balance | **NEW** fields — existing baseline is `netMarginAvailable` inside `BalanceList[].limitObject.RMSSubLimits`, not a top-level `balance` field as earlier drafts claimed — corrected, see §6 | 6 | proposed |
| `SYMBOL_BANNED`, `SYMPHONY_404_AMBIGUOUS_ESCALATED`, full rejection-copy catalog | orderbook read (async, release-time) | **EXISTING catalog**, 2 codes **NEW** for AMO release-time rejection — no synchronous order-entry rejection exists | 10 | mixed |
| Basket response (a) `data: {orders, successCount, failureCount}` | basket-order | **EXISTING** — zero change | — | already live |
| Basket response (b), same `data` shape + `requestUuid` per leg + `basketGroupId` | basket-order | **NEW fields only, same shape, homogeneous-only** | 9 | proposed |
| `isAMO` per leg (request) | basket-order | **NEW** per-leg use of an existing field | 9 | proposed |
| `AMO_PRE_OPEN_FREEZE` state, `MARKET_DATA_UNAVAILABLE` handling | market/session | **NEW** values on existing `today`/`amo` fields | 5 | proposed |
| `requestUuid` as cancel/modify identifier, `409 ORDER_SUBMITTING` | cancel/modify | **NEW** (`appOrderID` path stays existing/unchanged) | 3 | proposed |
| `QUEUED`, `SUBMITTING` statuses + 6-state badge mapping | order book | **NEW** values on existing `OrderStatus` field (PascalCase, Symphony passthrough — corrected, see §3) | 1, 2, 4 | proposed |
| `requestUuid` on an order-book row | order book | **NEW** field | 3, 4 | proposed |
| `clientID`, `exchangeSegment`, `orderType`, etc. (order-entry request body) | order-entry | **EXISTING** — zero change | 1 | already live |
| `x-request-id` idempotency header | basket-order | **EXISTING** — zero change, already sent today | — | already live |
| `appOrderID`+`clientID` query params on cancel, `appOrderID` body field on modify | cancel/modify | **EXISTING** — zero change | — | already live |
| `netMarginAvailable` (shown in app as "balance") inside `BalanceList[].limitObject.RMSSubLimits` | wallet balance | **EXISTING** — zero change, corrected baseline (no top-level `balance` field — see §6) | — | already live |
| Flutter app (`trackk_new`) client-side support for any row above marked "shipped" | app | **NOT BUILT** — `isAMO` is hardcoded `false` in the request model, no code reads `requestUuid`/`fundCheck`/`priceBandWarning`/`AMO_ORDER_QUEUED`/queued statuses/`market/session`, and the response parser would misclassify a queued response as an error | 1 | not started |
| Host/path prefix on every curl example (`api.trackk.in/api/v1` vs. the app's actual `prod-api.trackk.in/trading/api/v1` / `stag-api.trackk.in/trading/api/v1`) | all | **unconfirmed** — gateway/infra config, outside this repo's route files | — | open question |

Sources: PRD (Confluence 39944193), Figma "Dev Ready — App Revamp 2026" (node 40746:4831), flow docs `flow-01`–`flow-10` in this directory, `tk_order_error_catalog` migration, direct reads of `orderRoutes.ts` / `routes/index.ts` / `routes/v1/index.ts` / `marketSessionRoutes.ts` / `userRoutes.ts` / `orderController.ts` / `marketSessionController.ts` / `marketSession.utils.ts` / `userController.ts` / `user.services.ts` / `orderbookRead.service.ts` / `api-response.ts` to confirm every URL and response shape above against real code, and a direct read of the Flutter app (`trackk_new`, `trading-stag` branch: `order_response_parser.dart`, `order_placement_models.dart`, `api_constant.dart`) to confirm current client-side support. Push to repo + attach to epic ENG-846.

# AMO — API Contract: End-to-End Order Flow (for Frontend)

Epic: **ENG-846**. One flow, start to finish, with the exact request/response body for every call. Status per call: **shipped** (Flow 1, live today) or **proposed** (Flows 2–10, not built yet — plan only).

```mermaid
sequenceDiagram
    participant App
    participant API as Backend
    participant Sched as Scheduler (Flow 2, proposed)
    participant Broker as Symphony

    App->>API: POST /order-entry (isAMO:true, outside market hours)
    API-->>App: 202 AMO_ORDER_QUEUED (+fundCheck, +priceBandWarning)
    App->>API: GET /v1/market/session
    API-->>App: amo{} status block
    App->>API: GET orders (order book)
    API-->>App: order_status: QUEUED / SUBMITTING
    App->>API: POST /cancel or /modify (requestUuid)
    API-->>App: 200 / 409 ORDER_SUBMITTING
    Note over Sched,Broker: AMO window opens next trading day
    Sched->>Broker: resubmit queued order
    Broker-->>Sched: filled / rejected
    Sched-->>App: push/in-app notification (proposed, not wired yet)
```

---

## 1. Place an order outside market hours

**`POST /api/v1/order/order-entry`** — shipped (Flow 1).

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

Response — **202**, order queued, not yet at the exchange. Diff against **today's plain order-entry response** (what you get back for a normal, in-hours order):

```diff
 {
-  "status": "PLACED",
-  "appOrderID": "1100000012345678"
+  "status": "AMO_ORDER_QUEUED",
+  "requestUuid": "TKK-a1b2c3",
+  "message": "Your after-market order has been queued and will be sent to the exchange when the broker resumes storing AMOs.",
+
+  "fundCheck": {
+    "status": "LIKELY_INSUFFICIENT",
+    "estimatedRequired": 70000,
+    "otherQueuedRequired": 15000,
+    "available": 60000,
+    "shortfall": 25000,
+    "message": "This order plus your other queued after-market orders may exceed your available balance by about ₹25,000. We'll still try to place it."
+  },
+
+  "priceBandWarning": {
+    "limitPrice": 1400,
+    "bandHigh": 1250,
+    "bandLow": 950,
+    "message": "This limit price is far outside today's expected band."
+  }
 }
```

**What's actually new here, field by field:**

| Field | Status |
|---|---|
| `status: "AMO_ORDER_QUEUED"` (new value on an existing field) | **NEW** — shipped, Flow 1 |
| `requestUuid` | **NEW** — shipped, Flow 1. Replaces `appOrderID` for a queued order (no broker order id exists yet). |
| `fundCheck` object | **NEW** — proposed, Flow 6. Not built yet. |
| `priceBandWarning` object | **NEW** — proposed, Flow 10 §1a. Not built yet. |
| Everything else in the request body | **EXISTING** — unchanged, same contract as today's order-entry. |

- `fundCheck` and `priceBandWarning` are **both optional, additive, non-blocking** — absent when nothing looks off. Order always queues regardless of either.
- Rejection instead of queueing (symbol banned/suspended/delisted) — **NEW response shape**, proposed, Flow 10:

```json
// 400 Bad Request — new status value + new "reason" object, both not built yet
{ "status": "AMO_SYMBOL_INELIGIBLE", "reason": { "code": "SYMBOL_BANNED", "detail": "This stock is currently not tradable." } }
```

### Basket orders — `POST /api/order/basket-order`

Same idea, per-leg. Proposed, Flow 9. **Request is almost entirely existing** — only `isAMO` per leg is new (it already exists as a top-level field on single orders; new here is that it's honored on a basket leg at all):

```diff
 { "orders": [
-    { "exchangeSegment": "NSECM", "exchangeInstrumentID": 2885, "orderSide": "BUY", "orderQuantity": 10 },
+    { "exchangeSegment": "NSECM", "exchangeInstrumentID": 2885, "orderSide": "BUY", "orderQuantity": 10, "isAMO": true },
     { "exchangeSegment": "NSECM", "exchangeInstrumentID": 3456, "orderSide": "SELL", "orderQuantity": 5, "isAMO": false }
 ] }
```

Response — **existing** aggregate `success`/`message`/`orderCount` shape today has **no per-leg breakdown at all**. Everything below is new:

```diff
 {
-  "success": true,
-  "orderCount": 2,
-  "message": "Basket order placed"
+  "status": "BASKET_AMO_QUEUED",
+  "basketGroupId": "bg-9f21",
+  "orders": [
+    { "legId": 1, "isAMO": true, "requestUuid": "TKK-leg1", "status": "AMO_ORDER_QUEUED" },
+    { "legId": 2, "isAMO": false, "appOrderID": "1100...", "status": "PLACED" }
+  ]
 }
```

| Field | Status |
|---|---|
| `isAMO` per leg (request) | **NEW** — proposed, Flow 9. The field exists elsewhere; this flow is what makes it honored per-leg in a basket. |
| `status: "BASKET_AMO_QUEUED"`, `basketGroupId`, `orders[]` per-leg array (response) | **NEW** — proposed, Flow 9. Full rewrite needed on the app's read side too — today's parser only reads `success`/`message`/`orderCount`. |
| `x-request-id` header | **EXISTING** — already wired (`orderIdempotencyGuard`), dedupes retries for 60s. Already sent by the app today — no change needed, just keep sending a fresh uuid per real attempt. |

---

## 2. Check market/AMO session status

**`GET /v1/market/session`** — shipped (Flow 1).

```bash
curl https://api.trackk.in/v1/market/session?exchange=NSE&segment=EQUITY&exchangeInstrumentID=2885
```

```diff
 {
   "serverTime": "2026-12-15T15:35:00+05:30",
-  "session": "CLOSED"
+  "session": "AMO_BATCH_GAP",
+  "amo": {
+    "enabled": true,
+    "state": "AMO_BATCH_GAP",
+    "batchGapWindow": { "startAt": "2026-12-15T15:30:00+05:30", "endAt": "2026-12-15T15:40:00+05:30" },
+    "nextWindowOpensAt": "2026-12-15T15:40:00+05:30"
+  }
 }
```

| Field | Status |
|---|---|
| `serverTime` | **EXISTING** — unchanged. |
| `session` field itself | **EXISTING** — unchanged field name. Before this work it only ever said `"CLOSED"` through this entire stretch (15:30 → next day 09:00); now it can say `"AMO_BATCH_GAP"` / `"AMO"`. |
| `amo{}` block | **NEW** — shipped, Flow 1. The whole object is new; nothing like it existed before. |
| `AMO_PRE_OPEN_FREEZE`, `MARKET_DATA_UNAVAILABLE` (additional new `session` values) | **NEW** — proposed, Flow 5. Not built yet — app must add handling for these two values whenever they land. |

---

## 3. View the order in the Orders tab

Proposed, Flow 4. **Existing** order-book read, same fields, same shape — the only change is two new values a field can now hold:

```diff
 { "orders": [
-  { "appOrderID": "1100...", "order_status": "PLACED", "symbol": "VODAFONE IDEA", "qty": 50 }
+  { "requestUuid": "TKK-a1b2c3", "appOrderID": null, "order_status": "QUEUED", "symbol": "VODAFONE IDEA", "qty": 50 }
 ] }
```

| Field | Status |
|---|---|
| `requestUuid` on an order-book row | **NEW** — proposed, Flow 3/4. `appOrderID` already existed; `requestUuid` is net-new so a Scheduled order (no broker id yet) still has something to act on. |
| `appOrderID: null` | **NEW usage** — the field already existed, but a null value here (meaning "not yet at the broker") is new; today every row always had a real broker id. |
| `order_status: "QUEUED"` / `"SUBMITTING"` | **NEW values** — proposed, Flow 2/4. `order_status` itself is an existing field; these two string values didn't exist before. |
| Everything else (`symbol`, `qty`, etc.) | **EXISTING** — unchanged. |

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

**`POST /cancel` / `POST /modify`** — proposed, Flow 3. **Today both endpoints require `appOrderID` — full stop, there is no alternative.** This flow adds `requestUuid` as a second option:

```diff
-{ "appOrderID": "1100000012345678" }   // only option today
+{ "requestUuid": "TKK-a1b2c3" }        // NEW — for a Scheduled order, no appOrderID exists yet
+{ "appOrderID": "1100000012345678" }   // unchanged — for a Pending (live) order
```

Exactly one of the two, never both.

```bash
# NEW: cancel a still-queued (Scheduled) order — not possible at all today
curl -X POST https://api.trackk.in/cancel \
  -H "Authorization: Bearer <jwt>" -H "Content-Type: application/json" \
  -d '{ "requestUuid": "TKK-a1b2c3" }'
```

```json
// 200 — cancelled before ever reaching the broker. "status"/response shape: EXISTING, unchanged.
{ "status": "CANCELLED", "requestUuid": "TKK-a1b2c3" }
```

```json
// 409 — NEW status value + NEW response, proposed Flow 2/3. Doesn't exist today at all.
{ "status": "ORDER_SUBMITTING", "message": "This order is being sent to the exchange right now and can no longer be cancelled." }
```

| Field | Status |
|---|---|
| `requestUuid` as a cancel/modify identifier | **NEW** — proposed, Flow 3. |
| `appOrderID` as a cancel/modify identifier | **EXISTING** — completely unchanged for a live (Pending) order. |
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
- Rejection reasons the app should render distinctly: symbol banned/suspended (Flow 10), insufficient funds at release (Flow 2/6, cross-referenced, classifier not finalized), price-band/circuit (existing).

---

## 6. Wallet / Available Balance — proposed, Flow 6 (added round-2)

Additive to the existing balance endpoint — surfaces funds reserved by all of this client's currently-Scheduled AMO orders (Figma "Held for an order" / "Available Balance" UI).

```diff
-{ "balance": 20000.0 }
+{ "balance": 20000.0, "availableBalance": 15000.0, "heldForOrders": 5000.0 }
```

| Field | Status |
|---|---|
| `balance` | **EXISTING** — the only field returned today. |
| `availableBalance`, `heldForOrders` | **NEW** — proposed, Flow 6. Not built yet. |

- Never a hard ledger hold (confirmed: no reserve/debit API exists) — this is a computed display value, matches Figma's explicit dev note that a real fund block isn't buildable today.
- Hard rejection only happens at release (step 5), with message: *"The order is rejected due to an insufficient balance in your wallet."* — **NEW** message/behavior, proposed Flow 2/6.

---

## 7. Notifications — **gap, not wired anywhere yet**

| Event | Channel | Status |
|---|---|---|
| AMO scheduled (step 1 success) | In-app | **Not firing** — `queueAsAmo` returns before the existing notification call. Fix: Flow 1. |
| AMO executed / partially executed / rejected / cancelled (step 5) | Push | **Not wired** — should reuse the existing `postbackRepository.ts` pipeline once Flow 2 ships. |

---

## 8. Everything not in scope of any flow yet

- **GTT orders** — architecturally separate, no AMO interaction (Flow 8). GTT-Intraday block relies on a Symphony default today, not real validation — gap, not yet fixed.
- **Gold & Silver order screens** — same `/order-entry` endpoint, untested assumption (Flows 1/9/10).
- **Analytics** — PRD's coded `reason` values (`market_closed`/`insufficient_funds`/`price_band`) are not wired to any AMO rejection path yet (release-time failures have no synchronous HTTP response to hook an event off).

---

## 9. Summary table — everything NEW vs. what's already there

| Field / status | Call | New or existing? | Flow | Built? |
|---|---|---|---|---|
| `202 AMO_ORDER_QUEUED` + `requestUuid` | order-entry | **NEW** values/field (endpoint itself existing) | 1 | shipped |
| `amo{}` block | market/session | **NEW** object (endpoint itself existing) | 1 | shipped |
| `fundCheck` | order-entry | **NEW** object | 6 | proposed |
| `availableBalance` / `heldForOrders` | wallet balance | **NEW** fields (`balance` field existing) | 6 | proposed |
| `priceBandWarning` | order-entry | **NEW** object | 10 | proposed |
| `AMO_SYMBOL_INELIGIBLE` | order-entry | **NEW** status value | 10 | proposed |
| `isAMO` per leg, `basketGroupId`, `orders[]` breakdown | basket-order | **NEW** (per-leg use of an existing field + new response shape) | 9 | proposed |
| `AMO_PRE_OPEN_FREEZE`, `MARKET_DATA_UNAVAILABLE` | market/session | **NEW** values on existing `session` field | 5 | proposed |
| `requestUuid` as cancel/modify identifier, `409 ORDER_SUBMITTING` | cancel/modify | **NEW** (`appOrderID` path stays existing/unchanged) | 3 | proposed |
| `QUEUED`, `SUBMITTING` statuses + 6-state badge mapping | order book | **NEW** values on existing `order_status` field | 1, 2, 4 | proposed |
| `clientID`, `exchangeSegment`, `orderType`, etc. (order-entry request body) | order-entry | **EXISTING** — zero change | 1 | already live |
| `x-request-id` idempotency header | basket-order | **EXISTING** — zero change, already sent today | — | already live |
| `appOrderID`-based cancel/modify (live/Pending orders) | cancel/modify | **EXISTING** — zero change | — | already live |
| `balance` (plain) | wallet balance | **EXISTING** — zero change | — | already live |

Sources: PRD (Confluence 39944193), Figma "Dev Ready — App Revamp 2026" (node 40746:4831), flow docs `flow-01`–`flow-10` in this directory. Push to repo + attach to epic ENG-846.

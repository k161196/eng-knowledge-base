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

Response — **202**, order queued, not yet at the exchange:

```json
{
  "status": "AMO_ORDER_QUEUED",
  "requestUuid": "TKK-a1b2c3",
  "message": "Your after-market order has been queued and will be sent to the exchange when the broker resumes storing AMOs.",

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
}
```

- `fundCheck` and `priceBandWarning` are **both optional, additive, non-blocking** — absent when nothing looks off. Order always queues regardless of either.
- `fundCheck` — proposed, Flow 6. `priceBandWarning` — proposed, Flow 10 §1a.
- Rejection instead of queueing (symbol banned/suspended/delisted) — proposed, Flow 10:

```json
// 400 Bad Request
{ "status": "AMO_SYMBOL_INELIGIBLE", "reason": { "code": "SYMBOL_BANNED", "detail": "This stock is currently not tradable." } }
```

### Basket orders — `POST /api/order/basket-order`

Same idea, per-leg. Proposed, Flow 9.

```bash
curl -X POST https://api.trackk.in/api/order/basket-order \
  -H "Authorization: Bearer <jwt>" -H "Content-Type: application/json" \
  -H "x-request-id: <client-generated-uuid>" \
  -d '{ "orders": [
    { "exchangeSegment": "NSECM", "exchangeInstrumentID": 2885, "orderSide": "BUY", "orderQuantity": 10, "isAMO": true },
    { "exchangeSegment": "NSECM", "exchangeInstrumentID": 3456, "orderSide": "SELL", "orderQuantity": 5, "isAMO": false }
  ] }'
```

```json
// 202
{
  "status": "BASKET_AMO_QUEUED",
  "basketGroupId": "bg-9f21",
  "orders": [
    { "legId": 1, "isAMO": true, "requestUuid": "TKK-leg1", "status": "AMO_ORDER_QUEUED" },
    { "legId": 2, "isAMO": false, "appOrderID": "1100...", "status": "PLACED" }
  ]
}
```

- `x-request-id` header dedupes retries for 60s (existing `orderIdempotencyGuard`) — always send a fresh uuid per real submission attempt.

---

## 2. Check market/AMO session status

**`GET /v1/market/session`** — shipped (Flow 1).

```bash
curl https://api.trackk.in/v1/market/session?exchange=NSE&segment=EQUITY&exchangeInstrumentID=2885
```

```json
{
  "serverTime": "2026-12-15T15:35:00+05:30",
  "session": "AMO_BATCH_GAP",
  "amo": {
    "enabled": true,
    "state": "AMO_BATCH_GAP",
    "batchGapWindow": { "startAt": "2026-12-15T15:30:00+05:30", "endAt": "2026-12-15T15:40:00+05:30" },
    "nextWindowOpensAt": "2026-12-15T15:40:00+05:30"
  }
}
```

- New `session`/status-code values the app must handle — proposed, Flow 5:
  - `AMO_PRE_OPEN_FREEZE` — 08:58–09:15, neither live trading nor AMO queueing accepted.
  - `MARKET_DATA_UNAVAILABLE`.

---

## 3. View the order in the Orders tab

**Existing order-book read** — `order_status` gains two new values. Proposed, Flow 4.

```json
{ "orders": [
  { "requestUuid": "TKK-a1b2c3", "appOrderID": null, "order_status": "QUEUED", "symbol": "VODAFONE IDEA", "qty": 50 }
] }
```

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

**`POST /cancel` / `POST /modify`** — proposed, Flow 3. Accepts `requestUuid` for a not-yet-submitted ("Scheduled") order, or `appOrderID` unchanged for a live ("Pending") one — **exactly one of the two**, never both.

```bash
# Cancel a still-queued (Scheduled) order
curl -X POST https://api.trackk.in/cancel \
  -H "Authorization: Bearer <jwt>" -H "Content-Type: application/json" \
  -d '{ "requestUuid": "TKK-a1b2c3" }'
```

```json
// 200 — cancelled before ever reaching the broker
{ "status": "CANCELLED", "requestUuid": "TKK-a1b2c3" }
```

```json
// 409 — scheduler already picked this row up for submission
{ "status": "ORDER_SUBMITTING", "message": "This order is being sent to the exchange right now and can no longer be cancelled." }
```

- Modify: same `requestUuid`-or-`appOrderID` shape, same `409` race outcome.
- A "Scheduled" order shows a "Partly bought: cancel remaining?" prompt only once it's `PARTIAL` at the broker — existing live-order behavior, unchanged.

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

New read, additive to the existing balance endpoint — surfaces funds reserved by all of this client's currently-Scheduled AMO orders (Figma "Held for an order" / "Available Balance" UI).

```json
{ "balance": 20000.0, "availableBalance": 15000.0, "heldForOrders": 5000.0 }
```

- Never a hard ledger hold (confirmed: no reserve/debit API exists) — this is a computed display value, matches Figma's explicit dev note that a real fund block isn't buildable today.
- Hard rejection only happens at release (step 5), with message: *"The order is rejected due to an insufficient balance in your wallet."*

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

## 9. Summary table

| Field / status | Call | Flow | Status |
|---|---|---|---|
| `202 AMO_ORDER_QUEUED` + `requestUuid` | order-entry | 1 | shipped |
| `amo{}` block | market/session | 1 | shipped |
| `fundCheck` | order-entry | 6 | proposed |
| `availableBalance` / `heldForOrders` | wallet balance | 6 | proposed |
| `priceBandWarning` | order-entry | 10 | proposed |
| `AMO_SYMBOL_INELIGIBLE` | order-entry | 10 | proposed |
| `isAMO` per leg, `basketGroupId` | basket-order | 9 | proposed |
| `AMO_PRE_OPEN_FREEZE`, `MARKET_DATA_UNAVAILABLE` | market/session | 5 | proposed |
| `requestUuid`-based cancel/modify, `409 ORDER_SUBMITTING` | cancel/modify | 3 | proposed |
| `QUEUED`, `SUBMITTING` statuses + 6-state badge mapping | order book | 1, 2, 4 | proposed |

Sources: PRD (Confluence 39944193), Figma "Dev Ready — App Revamp 2026" (node 40746:4831), flow docs `flow-01`–`flow-10` in this directory. Push to repo + attach to epic ENG-846.

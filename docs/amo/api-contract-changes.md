# AMO — Consolidated API Contract Changes (Frontend-Facing)

Links back to: Confluence "AMO — Solution Engineering Doc" (page 44630027), and flow plans `flow-01` through `flow-10` in this directory.

Epic: **ENG-846**. This document is the single place the frontend team can read every wire-contract change proposed across all ten AMO flow plans, without reading all ten documents. It does not introduce any new contract of its own — every item below is cited back to the flow plan and file/line that proposes it. Plan-only, no code written or changed for this document or any flow this round.

**Status of each item**: every field/endpoint below is a *proposal* from a flow plan, not yet implemented except where explicitly marked "(shipped — Flow 1)". Treat this whole document as a preview of contract shape for frontend planning purposes, not a changelog of what exists today.

## 1. Order entry — `POST /api/v1/order/order-entry`

**Shipped (Flow 1)**: a new queued-acceptance path. When an order is submitted during `AMO_BATCH_GAP` (the window between the broker's AMO cutoff and the live AMO session opening) and `ENABLE_AMO` is on, the endpoint now returns:
```
202 Accepted
{ "status": "AMO_ORDER_QUEUED", "requestUuid": "<uuid>", "message": "..." }
```
instead of today's rejection. Source: `flow-01-session-resolution.md` §16 (example request/response), `src/controllers/orderController.ts`, `src/repositories/order.repositories.ts:608-666`.

**Proposed (Flow 6 — fund-blocking)**: the same `202 AMO_ORDER_QUEUED` response gets an additive, non-blocking `fundCheck` object when the user's available balance looks insufficient for the order at submission time:
```
202 Accepted
{
  "status": "AMO_ORDER_QUEUED",
  "requestUuid": "<uuid>",
  "fundCheck": { "sufficient": false, "estimatedRequirement": 12345.0, "availableBalance": 8000.0 }
}
```
This is a **warning only** — the order is still queued, not rejected. Known, accepted limitation: this can double-count funds already reserved by other pending orders (false positive) or miss a same-day balance drop (false negative) — documented as a property of the design, not a bug. Source: `flow-06-fund-blocking.md` §2, §9.

**Proposed (Flow 9 — basket-AMO)**: each leg of a basket order submission gains a per-leg `isAMO: boolean` field in the response breakdown, and the overall basket response gains a `basketGroupId` when any leg queues:
```
202 Accepted
{
  "status": "BASKET_AMO_QUEUED",
  "basketGroupId": "<uuid-or-id>",
  "legs": [
    { "legId": 1, "isAMO": true, "requestUuid": "<uuid>", "status": "AMO_ORDER_QUEUED" },
    { "legId": 2, "isAMO": false, "appOrderID": "1100...", "status": "PLACED" }
  ]
}
```
Source: `flow-09-basket-amo-scope.md` §2, §3 (new nullable `tk_orders.basket_group_id` column).

**Proposed (Flow 10 — symbol eligibility)**: when a symbol fails the new `checkAmoSymbolEligibility` check (banned/suspended/delisted) at queue time, the order-entry response returns a structured rejection instead of a generic failure, so the app can show a specific message rather than a vague error:
```
400 Bad Request
{ "status": "AMO_SYMBOL_INELIGIBLE", "reason": { "code": "SYMBOL_BANNED", "detail": "..." } }
```
Source: `flow-10-price-band-wiring.md` §2, §10 (structured `{code, detail}` reason shape, replacing a free-text string).

**Proposed (Flow 10 — price-band warning, added round-2 validation)**: a genuinely separate item from the symbol-eligibility reject above — a soft, non-blocking warning (same additive pattern as Flow 6's `fundCheck`) when a Limit order's price falls far outside the instrument's circuit band:
```
202 Accepted
{ "status": "AMO_ORDER_QUEUED", "requestUuid": "<uuid>", "priceBandWarning": { "limitPrice": 1800, "bandHigh": 1250, "bandLow": 950, "message": "..." } }
```
The order still queues — this never rejects. Source: `flow-10-price-band-wiring.md` §1a (new section; the original version of this document incorrectly scoped PRD §9's price-band requirement as "out of scope," corrected this round).

**Proposed (Flow 6 — Available Balance, added round-2 validation)**: a second, separate surface from the order-entry response above — the wallet/profile balance read gains additive fields reflecting funds reserved by all of this client's currently-`QUEUED` AMO orders, matching the Figma dev-ready mockups' "Held for an order"/"Available Balance" UI:
```
200 OK
{ "balance": 20000.0, "availableBalance": 15000.0, "heldForOrders": 5000.0 }
```
Source: `flow-06-fund-blocking.md` §0 (gap added round-2 — reuses the same `otherQueuedRequired` calculation the order-entry `fundCheck` object already computes, exposed to a second consumer).

## 2. Market/session status — `GET /v1/market/session`

**Shipped (Flow 1)**: additive `amo` field on the existing session-status response, surfacing the current AMO sub-state so the app can show "AMO window," "pre-open freeze," etc., instead of a flat "market closed":
```
200 OK
{ "session": "AMO_BATCH_GAP", "amo": { "enabled": true, "nextWindowOpensAt": "2026-12-17T09:00:00+05:30" }, ... }
```
Source: `flow-01-session-resolution.md` §16, §20.

**Proposed (Flow 5 — pre-open freeze)**: the `session`/`MarketStatus.code` union widens to include two new values the app must handle in its existing switch/mapping logic:
```
"MARKET_DATA_UNAVAILABLE" | "AMO_PRE_OPEN_FREEZE"
```
`AMO_PRE_OPEN_FREEZE` covers the 08:58-09:15 "dead zone" where neither live trading nor AMO queueing is accepted. Purely additive — existing values unchanged. Source: `flow-05-pre-open-freeze.md` §2, §3.

Open product question (not resolved in this document): whether `conversionSquareOffController.ts`'s 4 hardcoded `"MARKET_CLOSED"` responses should also be updated to the new codes — flagged in `flow-05-pre-open-freeze.md` §9 as an unresolved scope decision.

## 3. Cancel / Modify — existing order-management endpoints

**Proposed (Flow 3)**: both cancel and modify currently require `appOrderID`, which does not exist for a `QUEUED` row (never yet sent to the broker). New request contract accepts **either** `appOrderID` **or** `requestUuid` (mutually exclusive, `.xor()` validation) so the app can act on a queued order before it has a broker order id:
```
POST /cancel
{ "requestUuid": "<uuid>" }   // for a still-QUEUED order, OR
{ "appOrderID": "1100..." }   // for an already-submitted order — unchanged
```
Same shape change applies to modify. Source: `flow-03-cancel-modify.md` §2, §3.

**Known app-side blocker, not a backend contract change but directly relevant to frontend work**: `order_book_controller.dart:184-187` currently disables the cancel button client-side whenever `appOrderId` is null — this must be relaxed by the app team once `requestUuid`-based cancel ships, or the new backend capability will be unreachable from the UI. Also, `mapOrderRowToOrderbook` on the backend hardcodes `OrderUniqueIdentifier: ""` in the order-book response today, which currently prevents `requestUuid` from reaching the app via the one field that could otherwise carry it — this mapping needs to change as part of Flow 3/Flow 4 together. Source: `flow-03-cancel-modify.md` §2, §19.

## 4. Order book — merged view of local + broker orders

**Proposed (Flow 4)**: the order-book read path (`fetchAndPersistLiveOrderbook` plus the cached `orderbook:base:${istToday()}:${clientID}` read) must start surfacing locally-queued rows (`order_status: "QUEUED"` / `"SUBMITTING"`) that don't exist on the broker's own order book yet, merged in alongside broker-confirmed rows. App-visible effect: a `QUEUED`/`SUBMITTING` order now appears in the order book immediately on submission, before it's actually sent to the broker, with those exact status strings. Source: `flow-04-order-book-merge.md` (full doc), `flow-02-scheduler-retry.md` §17 (confirms the real cache key, coordinates invalidation).

No separate new field is proposed here beyond surfacing the `order_status` values `QUEUED` and `SUBMITTING` (both new to the app, previously only broker-terminal statuses were ever returned) — apps mapping `order_status` to a display label need entries for these two.

## 5. GTT (Good-Till-Triggered) orders

**Proposed (Flow 8)**: no new endpoint or field — GTT-as-AMO is confirmed architecturally out of scope (GTT orders are evaluated and placed by the backend trigger engine, never affected by the AMO batch-gap window). Only a backend-internal fix proposed (dedup key on `tk_gtt_order_logs` insert) — **no frontend-visible change**. Source: `flow-08-gtt-as-amo-scope.md` §2, §10.

## 6. Flag/session reconciliation

**Proposed (Flow 7)**: no new frontend-facing field. Confirms `main` keeps its existing `ENABLE_AMO` flag name (does not rename to STG's `AMO_ORDERS_ENABLED`) — relevant to frontend only in that any feature-flag-driven UI gating should continue to key off `ENABLE_AMO`, not expect a renamed flag. Source: `flow-07-token-expiry-flag-reconciliation.md` §2, §15.

## 7. Scheduler/retry (Flow 2)

No new endpoint — purely a backend background process. The only app-visible effect is indirect: a `QUEUED` order's `order_status` will transition to `SUBMITTING` then a terminal broker status automatically, without any app action, inside the real AMO window. Apps polling or subscribing to order-book updates (§4) will see this transition happen on its own. Source: `flow-02-scheduler-retry.md` §2, §19.

## 8. Summary table — every new/changed field or status value

| Field / status | Where it appears | Flow | Status |
|---|---|---|---|
| `202 AMO_ORDER_QUEUED` + `requestUuid` | order-entry response | 1 | shipped |
| `amo` object on session status | `GET /v1/market/session` | 1 | shipped |
| `fundCheck` object | order-entry `202` response | 6 | proposed |
| `availableBalance`/`heldForOrders` | wallet/profile balance read | 6 | proposed (added round-2) |
| `isAMO` per leg, `basketGroupId` | basket order-entry response | 9 | proposed |
| `AMO_SYMBOL_INELIGIBLE` + structured reason | order-entry `400` response | 10 | proposed |
| `priceBandWarning` object | order-entry `202` response | 10 | proposed (added round-2) |
| `AMO_PRE_OPEN_FREEZE`, `MARKET_DATA_UNAVAILABLE` | session/market-status code union | 5 | proposed |
| `requestUuid`-based cancel/modify | cancel/modify request body | 3 | proposed |
| `QUEUED`, `SUBMITTING` order-book statuses | order book read | 2, 4 | proposed |
| `Scheduled`/`Pending`/`Executed`/`Partially executed`/`Rejected`/`Cancelled` status badges | Orders tab | 1, 4 | proposed (added round-2 — confirmed non-trivial frontend work, not a map edit) |

## 9. Not yet resolved, flagged rather than guessed

- Exact `nextWindowOpensAt` computation source for the `amo` session field — needs confirmation against `tk_market_config` (per Flow 1's own open item).
- Whether `conversionSquareOffController.ts` also adopts the new status codes (§2 above).
- Symphony's real `/instruments/bansymbol` response shape, blocking Flow 10's symbol-eligibility check from being finalized (TC17 in `flow-10-price-band-wiring.md`).
- Final orchestration of `basket_group_id` vs. a dedicated link table for Flow 9 — both options documented, decision deferred to implementation time.
- **Added round-2 — notifications (PRD §10) are not wired for AMO anywhere in the plan set.** `notifyFromApiResponse` fires for every other order-placement path but the AMO `queueAsAmo` branch returns before reaching it (Flow 1 §1) — queuing an AMO order fires zero "AMO scheduled" notification today. Release-time executed/partial/rejected/cancelled notifications should inherit the existing `postbackRepository.ts` `NOTIFY_STATUSES` pipeline once Flow 2's scheduler exists, but no flow document currently states this as a requirement. Tracked here since it's a cross-cutting gap no single flow owns outright.
- **Added round-2 — PRD §11's coded `reason` vocabulary (`market_closed`/`insufficient_funds`/`price_band`) on the `order_placement_failed` Mixpanel event is not wired to any AMO-specific rejection path.** Flow 6's `fundCheck.status` values and Flow 10's `AmoSubmissionFailureReason` codes are both new, disconnected vocabularies that never reach this analytics event — an AMO fund-shortfall nudge or a release-time symbol-ban rejection is currently analytics-invisible. A release-time rejection in particular has no synchronous HTTP response to hook a frontend event off of at all; a backend server-to-server Mixpanel call (precedent: `giftEligibilityReconcileJob.ts`) is the likely shape, with an explicit code-to-`reason` mapping table, once Flow 2's scheduler exists.
- **Added round-2 — Gold & Silver order screens (PRD §5, confirmed as a real, separate bottom-nav surface in the Figma dev-ready mockups) are not explicitly tested anywhere in the plan set.** Gold/Silver order placement very likely already flows through Flow 1's shared `/order-entry` endpoint by construction (same widgets, same endpoint, no equity-only gate found in `checkMarketOpenFromFile`), but this is an untested assumption, not a confirmed pass — see Flow 1 TC19.

This document itself is also proposal-stage: push to the repo and attach to the epic (ENG-846) rather than any single flow ticket, since it spans all ten.

## 10. Sources used for this round's validation pass

Product PRD: Confluence "After Market Order (AMO) — PRD" (page 39944193). Design: Figma "Dev Ready — App Revamp 2026", node 40746:4831 ("Amount-first: After Market Order flow" section, status `READY_FOR_DEV`), read via the Figma REST API. Both cross-checked against the real `main`/STG backend and `trackk_new` frontend code, not taken on faith from either document. The Figma mockups in particular resolved one apparent PRD-vs-plan conflict (Flow 6's fund-blocking design, §1 above) by showing the actual product-accepted compromise where the PRD's prose reads as a stronger requirement than what's buildable today.

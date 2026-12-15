# Flow 1: Session resolution / placement

Links back to: Solution Doc §1 (https://trackkapp.atlassian.net/wiki/spaces/~/pages/44630027)

Branch note: this code lives on `origin/STG`, not `main` — confirm branch before touching.

## 1. Scope

Decides, at single-order placement time, whether the market session is OPEN / AMO / AMO_BATCH_GAP / CLOSED, and branches into either immediate Symphony submission or AMO queueing.

Touched functions:
- `src/utils/market.utils.ts:348` — `checkMarketOpenWithAmo(orderContext, now)`
- `src/utils/market.utils.ts:260` — `checkMarketOpen(orderContext, now)` (non-AMO sibling, used when `AMO_ORDERS_ENABLED=false` and for modify/convert/square-off)
- `src/controllers/orderController.ts:90` — `resolveMarketSession(orderRequest)`
- `src/controllers/orderController.ts:905` — `makeOrderEntry` (controller entry point)
- `src/controllers/orderController.ts:136` — `tryQueueAmoOrder`
- `src/repositories/order.repositories.ts:661` — `createQueuedAmoOrder`

## 2. API Contract

Schema: `src/contracts/order.contract.ts:23` — `MakeOrderEntrySchema` (interface `MakeOrderEntryRequest`, lines 5-19).

| Field | Type | Required | Source | Validation |
|---|---|---|---|---|
| clientID | string | Y | client | — |
| userID | string | N (schema) | server-overridden to `clientID` at `orderController.ts:936` — **should be required: false and documented as ignored, not merely optional** | — |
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
| isAMO | boolean | N (schema) | **server-set at `orderController.ts:936`, client value silently discarded** — contract should mark this `readonly`/response-only, not accept it as input at all | — |

**Contract gap to fix as part of this flow, not just document**: `isAMO` and `userID` are accepted by Joi as client input but overwritten server-side. Strict typing means these shouldn't be in the *request* type at all — split into `MakeOrderEntryClientRequest` (what Joi accepts) vs the internal `trustedOrderRequest` type (what the controller builds), so the type system reflects that these two fields are never trusted from the client.

Responses:
- `202 AMO_ORDER_QUEUED` — `respondAmoOrderQueued`, `orderController.ts:113` — when `isAmoBatchGap && amoQueued`
- `400 marketBlockedResponse` — `orderController.ts:916-919` — when `!market.isOpen` (CLOSED / pre-open freeze)
- Live-submission responses — unchanged existing Symphony pass-through, out of scope for this flow's contract rewrite

Validation call order note (pre-existing, flag don't silently "fix"): `resolveMarketSession` runs at line 915, *before* `MakeOrderEntrySchema.validate` at line 925 — session resolution reads `orderRequest` before Joi has validated it. Confirm this is intentional (session resolution doesn't need the order fields) before any refactor touches ordering.

## 3. State/Data changes

None — `tk_orders`/`tk_orders_logs` schema unchanged by this flow. (If the `isAMO`/`userID` type split above is implemented, it's a type-level change only, no migration.)

## 4. Test Cases

| ID | Scenario | Input | Expected | Type |
|---|---|---|---|---|
| TC01 | Normal market hours | `now` mid-session, no special session | `isOpen:true`, no `session` field | unit |
| TC02 | Pre-open, before `amo_window_end` | `now` before window end | `isOpen:false`, CLOSED (pre-open freeze) | unit |
| TC03 | Pre-open, after `amo_window_end`, before market open | `now` in AMO window | `session:"AMO"` | unit |
| TC04 | Post-close, before `amo_window_start` | `now` after close | `session:"AMO_BATCH_GAP"` | unit |
| TC05 | Post-close, after `amo_window_start` | `now` late evening | `session:"AMO"` | unit |
| TC06 | Weekend/holiday | any `now` on a holiday | `session:"AMO"` | unit |
| TC07 | Special/CAS session | `orderContext` with special session | open with session type passthrough | unit |
| TC08 | Market-data lookup failure | force lookup error | fails closed, `isOpen:false` | unit |
| TC09 | `AMO_ORDERS_ENABLED=false` | any `now` outside hours | uses `checkMarketOpen`, not AMO variant — plain closed | unit |
| TC10 | Controller: AMO_BATCH_GAP → queue + respond 202 | place order during batch gap | `tk_orders` row `order_status=QUEUED`, response `AMO_ORDER_QUEUED` | integration |
| TC11 | Controller: AMO (not batch gap) → queue + continue to live submit | place order during AMO window outside batch gap | QUEUED row written, then live submission path still runs | integration |
| TC12 | Controller: client-supplied `isAMO:false` during AMO session | forged `isAMO` in request body | server overrides to `true`, request still queued — contract fix from §2 should make this unforgeable by type, not just by runtime override | integration |
| TC13 | `createQueuedAmoOrder` insert shape | any valid queued request | `app_order_id` stays null, `order_status="QUEUED"`, mirrored `tk_orders_logs` row with `event_type="AMO_ORDER_QUEUED"` | integration (already covered, see §existing) |
| TC14 | Live: place during AMO_BATCH_GAP on prod, minimal size | 1-share order, Firoz account | 202 queued, then cancel the queued row before scheduler releases it | live |

## 5. Test Files

Existing coverage (keep, extend — do not duplicate):
- `src/tests/checkMarketOpen.test.ts` — TC01-TC08 already covered; add TC07/TC08 if missing after re-check
- `src/tests/amoOrdersEnabledFlag.test.ts` — TC09
- `src/tests/amoOrderQueue.repository.test.ts` — TC13
- `src/tests/casMarketUtils.test.ts` — TC07 (CAS variant)

New files needed (gap confirmed: no controller-level test exists for `tryQueueAmoOrder`/`makeOrderEntry` branching):
- `src/tests/orderController.amoQueueing.test.ts` — TC10, TC11, TC12
- `src/tests/orderController.amoQueueing.live.test.ts` — TC14 (gated behind an explicit env flag, never run in normal CI)

Coverage gate: 99% lines/branches on `market.utils.ts` (lines 200-420ish covering both check functions) and the `makeOrderEntry`/`tryQueueAmoOrder`/`resolveMarketSession` block of `orderController.ts` — scoped to this diff, not the whole controller file.

## 6. Property tests — fast-check

`checkMarketOpenWithAmo` is the clearest candidate: it's a pure function of `(now, orderContext, market-hours config)` → `MarketStatus`. Property: for any `now` across a generated 7-day window (including holidays/weekends from a fixed holiday-list fixture), the returned `session` must be exactly one of `{undefined, "AMO", "AMO_BATCH_GAP"}` when `isOpen` varies, and the four time windows (open, pre-open-freeze, AMO, AMO_BATCH_GAP) must partition the day with no gap and no overlap — generate `now` across the full 24h range per day and assert exactly one branch fires.

## 7. Mutation testing — Stryker

Scope to `market.utils.ts` (both check functions) and the `makeOrderEntry`/`tryQueueAmoOrder` block. Start threshold 80% — the time-window boundary logic (`<`/`<=` around `amo_window_end`/`amo_window_start`) is exactly the kind of off-by-one Stryker catches that line coverage won't.

## 8. Static analysis beyond lint

- `ts-prune` — no new dead exports from the `isAMO`/`userID` type split
- `madge --circular` — N/A, no new imports introduced
- `depcheck` — N/A
- ESLint strict + no-comments, `tsconfig strict: true`, no `any`/`@ts-ignore` on all touched lines

## 9. Golden/snapshot tests on Symphony payloads

Freeze `externalPayload` as built and stored in `tk_orders_logs.raw_payload` at queue time (`createQueuedAmoOrder`, `order.repositories.ts:699-730`) — any future change to what gets frozen at queue time should show as a snapshot diff.

## 10. Idempotency / replay tests

`createQueuedAmoOrder` is called once per `makeOrderEntry` invocation — if the client retries the same request (duplicate `request_uuid`), confirm current behavior (comment at `order.repositories.ts:653-660` notes `request_uuid` isn't a safe update key — meaning duplicate submission is NOT currently deduped at this layer). fast-check: generate N replays of the same `request_uuid` within a short window, assert current behavior (likely N separate QUEUED rows) — document this as a known gap if so, don't silently fix without a product decision.

## 11. TLA+ model

N/A for this flow — no concurrent state machine here (that's flows 2/3/9). Session resolution is a pure, single-threaded time-window function.

## 12. Live verification script

`scripts/get-test-token.ts --phone <n> --otp <code>` (OTP supplied by human) → JWT. Runner calls `POST /api/order/make-order-entry` on prod directly (no UAT exists) during an actual AMO/AMO_BATCH_GAP window, Firoz account, 1-share order, immediately cancels the resulting QUEUED row before the scheduler can release it. Logged request/response exactly, per TC14.

## 13. Contract fuzzing against Symphony (live server only)

Not directly applicable to this flow (Symphony isn't called synchronously when queueing — only on live-session submission, which is flow 2's scope). Skip here; covered in Flow 2's plan.

## 14. Verification loop

unit (TC01-09) → property (fast-check on `checkMarketOpenWithAmo`) → mutation (Stryker, `market.utils.ts` + controller block) → static analysis → golden/snapshot (frozen `externalPayload`) → idempotency/replay (duplicate `request_uuid`) → integration (TC10-13) → live (TC14, manual trigger only) → manual Plannotator review.

## 15. Rollout

No flag needed — this flow is existing live behavior on `origin/STG`; the only actual *change* proposed here is the `isAMO`/`userID` request-type split (§2) and the new controller-level tests (§5). No migration, no backward-compat window — type-level and test-only changes.

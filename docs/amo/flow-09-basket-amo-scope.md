# Flow 9: Basket-AMO scope conflict — how to implement it

Links back to: Solution Doc §9 (https://trackkapp.atlassian.net/wiki/spaces/~/pages/44630027)

Jira: ENG-858. Backend repo: `tk_frontend_trading_api`, branch base `main` (current working branch: `ENG-847-amo-flow-1-session-resolution`, which already carries Flow 1's single-order queueing). Research + planning only — no code written for this flow.

**Branch note, same correction Flow 1 had to make**: the Solution Doc's prose for this section was written against STG naming (`checkMarketOpenWithAmo`, `tryQueueAmoOrder`). `main` does not have a `checkMarketOpenWithAmo` function at all — single-order AMO classification on `main` is one function, `checkMarketOpenFromFile(orderContext, now)` (`src/utils/marketCalendarCheck.utils.ts:179`), that takes an `isAMO` boolean *inside* its `OrderContext` argument (`marketCalendarCheck.utils.ts:79-84`) and returns a `session` tag (`"AMO"` or `"AMO_BATCH_GAP"`) on the same `MarketStatus` shape it always returned. There is no separate "AMO-aware" function to swap in. This plan is rewritten against that real mechanism. `createQueuedAmoOrder` is Flow 1's version — confirmed read directly, see §0 below — a plain per-row DB insert, not STG's richer queue abstraction.

## 0. What's actually on `main` today (grounding)

- `findClosedMarketForBasket(orders)` — `src/controllers/orderController.ts:148-163`. Builds one `OrderContext` per *unique* leg shape (dedup key at line 151: `[exchangeSegment, productType, exchangeInstrumentID, orderType, limitPrice, tradeType]`), calls `checkMarketOpenFromFile` per unique shape, and **returns on the first closed one** (`if (!market?.isOpen) return {...}`, line 160). The comment at line 147 is explicit and current: *"isAMO is left unset on purpose: a basket has no AMO path, so the AMO window must not open it."* `OrderContext.isAMO` is simply never populated in this function — confirmed by reading the function body, not inferred from the comment alone.
- `makeBasketOrderEntry` — `orderController.ts:694`. Calls `findClosedMarketForBasket` at line 727; on a closed market calls `marketBlockedResponse(res, closedMarket)` (`orderController.ts:141-144`) → HTTP 400, `"MARKET_CLOSED"` or `"MARKET_DATA_UNAVAILABLE"`, whole basket rejected, nothing persisted. On success, lines 736-740 pin every leg: `const orderRequests = orders.map(order => ({ ...order, userID: clientID, isAMO: false }));`, with the comment *"Baskets have no AMO path: the market-hours gate above means we only ever reach Symphony while the market is open, so an AMO flag here could only park a live order the user expects to execute now."* — confirming the Solution Doc's claim that both the hard block and the `isAMO:false` pin are deliberate, not oversights.
- The referenced incident commit **9c3acf7b** is real: `fix(basket-order): enforce market-close check when the flag is unset` (Oct 12 2026, confirmed via `git log`/`git show`). It fixed `makeBasketOrderEntry`'s market-check gate reading `=== "true"` (opt-in) instead of `!== "false"` (opt-out, same as every other order endpoint since `96ad18e0`), which let an unset env var skip the gate for baskets only — landing a post-close basket straight into Symphony's unreliable BOD/EOD window. The current unconditional gate (`orderController.ts:722-726` comment) is the direct fix for that incident. **STG independently carries the same incident reference** in its own `makeBasketOrderEntry` (`findClosedMarketMessageForBasket`, STG `orderController.ts`) — STG's basket flow is equally hard-blocked with equally no AMO path; STG has `checkMarketOpenWithAmo`/`tryQueueAmoOrder` only for single orders (`STG/src/utils/market.utils.ts:311`, `STG/src/controllers/orderController.ts:125`). **Neither branch has ever had a basket-AMO design** — this flow is genuinely new, not a port.
- `createQueuedAmoOrder` — `src/repositories/order.repositories.ts:608-666` (Flow 1's version, confirmed by direct read). Signature: `createQueuedAmoOrder(orderRequest: MakeOrderEntryRequest & { userID: string; tradingSymbol?: string }, requestUuid: string, externalPayload: Record<string, unknown>): Promise<number>`. It opens **its own** `sympDbWriter.transaction(...)` (line 609), inserts one `tk_orders` row (`order_status: "QUEUED"`, `is_amo: true`, `app_order_id` implicitly null) and one mirrored `tk_orders_logs` row (`event_type: "AMO_ORDER_QUEUED"`), and returns the new `tk_orders.id`. Nothing in it assumes single-order semantics by name — it takes a generic per-order shape and a caller-supplied `requestUuid`, so **it can be called once per basket leg as-is, with one caveat** (§3 below: it must stop opening its own transaction when called from a basket loop, or N legs are not queued atomically).
- Single-order AMO classification, for comparison — `orderController.ts:525-561` (`makeOrderEntry`): builds an `OrderContext` with `isAMO: amo.isAMO` (from `resolveAmo`, `orderController.ts:73-82`), calls `checkMarketOpenFromFile`, and only queues (`queueAsAmo = true` → `createQueuedAmoOrder`) when `market.session === "AMO_BATCH_GAP"`. **When `session === "AMO"` the function does *not* queue** — `checkMarketOpenFromFile` returns `isOpen: true` for the broker-AMO-storage window (`marketCalendarCheck.utils.ts:188`), so the order falls through to the ordinary live-submission path, `isAMO: true` passed straight to Symphony in the broker payload. This is the detail that changes this flow's design from the Solution Doc's literal wording (§1 below).
- `basket-order.contract.ts` (`src/contracts/basket-order.contract.ts`): `BasketOrderItemRequest`/`BasketOrderItemSchema` has no `isAMO` field at all, with an explicit comment: *"isAMO is deliberately absent: baskets don't support AMO, and the controller pins it to false before building the Symphony payload."* `MAX_BASKET_ORDER_SIZE = 20` (same file) — the N-legs ceiling this flow's idempotency/atomicity design has to hold up to.
- Frontend (`trackk_new`, `trading-stag`, Flutter): the shared `OrderRequest.toJson()` (`lib/models/order_placement_models.dart:53-55`) hardcodes `'isAMO': false` with the comment *"After-market orders are not a thing this app places, so this is fixed rather than exposed — nothing may set it to true."* Basket placement (`lib/features/portfolio_builder/presentation/controllers/basket_order_controller.dart:434`, `_buildOrders()` at line 459) builds its legs as `List<OrderRequest>` — **the exact same model**, so a basket leg is structurally incapable of sending `isAMO` today, confirming the Solution Doc's claim directly rather than by inference.

## 1. Scope

**What changes** (all on `main`, backend only):
1. `findClosedMarketForBasket` (`orderController.ts:148-163`) — gains per-leg `isAMO` resolution and a three-way classification (open/AMO-live vs AMO_BATCH_GAP vs hard-closed) instead of today's binary open/closed.
2. `makeBasketOrderEntry` (`orderController.ts:694` onward) — branches to a new queue-the-whole-basket path when the market check comes back AMO_BATCH_GAP, instead of always either rejecting or submitting live.
3. `order.repositories.ts:608` `createQueuedAmoOrder` — gains an optional transaction-reuse parameter so N calls (one per leg) commit atomically (§3).
4. `basket-order.contract.ts` — `BasketOrderItemRequest`/`Schema` gains an optional per-leg `isAMO` field, honoured only under the same `ENABLE_AMO` flag single orders already use.
5. One schema change: `tk_orders` gains a `basket_group_id` column (§3) — recommended over a separate linking table, with the explicitly-requested linking-table design also specified as the alternative.
6. Scheduler-side grouping (`retryQueuedOrder` grouping QUEUED rows by `basket_group_id` before calling `POST /orders/basket`) is **out of scope here** — that machinery (SUBMITTING state, the retry loop itself) doesn't exist on `main` yet; it's Flow 2's deliverable, built from scratch in parallel. This flow only needs to leave Flow 2 a `basket_group_id` to group by; it does not re-design Flow 2's scheduler.

**Deliberate deviation from the Solution Doc's literal wording** — found by reading `checkMarketOpenFromFile` directly (§0), not assumed: the doc says *"a basket submitted during AMO/AMO_BATCH_GAP queues instead of rejecting."* On `main`, only `AMO_BATCH_GAP` needs queueing. The broker-side `AMO` session (`isOpen: true`, `marketCalendarCheck.utils.ts:188`) is a window where Symphony **already accepts and stores the order itself** — a basket submitted then should go live immediately via the existing `POST /orders/basket` call with each leg's resolved `isAMO` passed through, exactly mirroring single orders. Treating `AMO` as "queue it" would add a Trackk-side QUEUED row and a scheduler hop for a window where Symphony's own broker-side AMO storage already does that job — unrequested complexity for no behavior change the user would notice, and it contradicts how `makeOrderEntry` already treats that session. Queueing is reserved for the narrow `AMO_BATCH_GAP` window only (the doc's own "ten minute gap" framing), which also makes the controller and the scheduler's job simpler: a basket is either **fully live** (every leg open-or-broker-AMO) or **fully queued** (at least one leg needs the gap), never split mid-basket — see §1a.

**New edge case found, not in the Solution Doc**: `checkMarketOpenFromFile`'s AMO_BATCH_GAP classification explicitly excludes any leg with a `cutoff.label` (`marketCalendarCheck.utils.ts:250`: `isAmoBatchGap = orderContext.isAMO && !cutoff.label && ...`) — MIS/intraday-conversion cutoffs set that label. **A basket containing an MIS leg past its 15:10 cutoff can never be AMO-eligible for that leg**, regardless of what the other legs are — it reads as genuinely closed, with its own cutoff message, same as today. The basket-level decision rule below (§1a) already handles this correctly as a side effect of its ordering (hard-closed always wins), but it's worth stating explicitly: **a mixed CNC+MIS basket submitted between 15:10 and 15:30 still hard-rejects today, unchanged** — this flow does not and should not try to make MIS legs AMO-queueable.

### 1a. Basket-level decision rule (the actual code change in `findClosedMarketForBasket`)

Classify every *unique* leg shape (same dedup key as today, see §1b for why the key itself must also change) by calling `checkMarketOpenFromFile({ ...context, isAMO: resolvedIsAmoForThatLeg })`:

| Per-leg result | Classification |
|---|---|
| `isOpen: true` (no session, or `session: "AMO"`) | **live-eligible** |
| `isOpen: false`, `session: "AMO_BATCH_GAP"` | **queue-eligible** |
| `isOpen: false`, no session (plain CLOSED, pre-open freeze, holiday, weekend, MIS/conversion cutoff) | **hard-closed** |

Basket-level outcome, in priority order:
1. **Any leg hard-closed** → reject the whole basket, unchanged behavior (`marketBlockedResponse`, 400).
2. **Else, any leg queue-eligible** → queue the **whole basket** (every leg, including ones that were individually live-eligible) as `QUEUED` rows sharing one `basket_group_id`. Rationale: `POST /orders/basket` is one call for the whole basket today, and splitting it into "N live now + M queued for later" would require two separate Symphony submissions for what the Solution Doc explicitly wants to stay one — simpler to defer the live-eligible legs along with the rest and let the scheduler release all N together once every leg's own session is ready.
3. **Else (every leg live-eligible)** → submit live, unchanged `POST /orders/basket` path, except each leg's `isAMO` is now the per-leg resolved value (§2) instead of hardcoded `false`.

### 1b. Dedup-key bug this flow would otherwise introduce

`findClosedMarketForBasket`'s unique-shape map key (`orderController.ts:151`) is `[exchangeSegment, productType, exchangeInstrumentID, orderType, limitPrice, tradeType]` — it does **not** include `isAMO`, because `isAMO` is currently never set, so no two legs with the same economic shape could ever differ on it. Once `isAMO` becomes a real per-leg client input (§2), two legs that are otherwise identical except one requests `isAMO:true` and the other doesn't would collide in the dedup map, and only one of their market checks would run — silently misclassifying the other. **The key must include `isAMO` once this field exists.** This is a concrete bug this flow's own change would create if not caught, not a hypothetical.

## 2. API Contract

### Request — `BasketOrderItemRequest` / `BasketOrderItemSchema` (`src/contracts/basket-order.contract.ts`)

| Field | Type | Required | Source | Validation |
|---|---|---|---|---|
| clientID | string | Y | client | unchanged |
| exchangeSegment | string | Y | client | unchanged |
| exchangeInstrumentID | number | Y | client | unchanged |
| productType | string | Y | client | unchanged |
| orderType | string | Y | client | unchanged |
| orderSide | string | Y | client | unchanged |
| timeInForce | string | Y | client | unchanged |
| disclosedQuantity | number | Y | client | unchanged, min 0 |
| orderQuantity | number | Y | client | unchanged, positive |
| limitPrice | number | Y | client | unchanged, min 0 |
| stopPrice | number | Y | client | unchanged |
| tradeType | string | N | client | unchanged |
| selection_id | number | N | client | unchanged |
| **isAMO** | **boolean** | **N (new)** | **client, honoured only when `ENABLE_AMO=true`** | **New field.** Reuse `resolveAmo` (`orderController.ts:73-82`) per leg unchanged — it already accepts any object with an `isAMO` property and normalizes `true/"true"/1` / `false/"false"/0`, returning `{isAMO, error}`. Applied once per leg in `findClosedMarketForBasket`'s caller before classification; any leg returning `error` rejects the whole basket `400 VALIDATION_FAILED` before any market check or DB write, same fail-fast posture the existing schema validation already has. |

`plan_id` (top-level, `BasketOrderRequest`) — unchanged.

### Response — queued basket (new, 202)

**Design superseded per frontend review (confirmed in `api-contract-changes.md`) — minimal diff over today's live shape, not a separate wrapper.** The original design below this note reused the single-order `202 AMO_ORDER_QUEUED` ack shape (`payload: QueuedBasketOrderResponse`) on the reasoning that a queued response "never contains broker results, so it cannot reuse the live shape." Frontend review rejected that: a brand-new top-level wrapper makes the app's existing basket parser (`OrderPlacementResult`, §16) unable to reuse anything at all. The corrected design instead **reuses the existing `{ orders: [...], successCount, failureCount }` live-response shape verbatim** (`orderController.ts:792`), with `appOrderID: null` per queued leg (same null-for-not-yet-at-broker convention Flow 1 uses on single orders) and two additive fields:

```ts
interface BasketOrderResultItem {         // unchanged existing per-item shape
  error: boolean;
  appOrderID: string | null;              // null for a queued leg — new usage of an existing field
  requestUuid: string;                    // NEW — one per leg, from createQueuedAmoOrder's existing per-call generation; sent on EVERY leg, live or queued
  exchangeSegment: string;
  exchangeInstrumentID: number;
  orderSide: string;
  message: string;
}
interface BasketOrderResponse {           // unchanged existing shape of the `data` field (orderController.ts:792: apiResponse.result(res, { orders, successCount, failureCount }, ...))
  orders: BasketOrderResultItem[];
  successCount: number;
  failureCount: number;
  basketGroupId?: string;                 // NEW — only present when this call queued (every leg isAMO:true, AMO_BATCH_GAP); same CSPRNG shape as requestUuid (newRequestUUID(), orderController.ts:364), one per basket
}
```
`202 { data: { orders, successCount, failureCount, basketGroupId }, success, code: "SUCCESS", message }` — same status code pattern as the single-order queued case (§1 of `api-contract-changes.md`), same `data`-wrapped envelope (`ApiResponse.result`, confirmed `src/utilities/api-response.ts`), and same inner shape as today's live response. The app's existing `data.orders`/`successCount`/`failureCount` read path needs no new branching; it only needs to additionally read `requestUuid` (always) and `basketGroupId` (when present, to know the call queued).

### Response — per-leg queued/live visibility on reads (requirement 3, read side)

A single basket-order-entry call's response is always homogeneous (§1a: fully live or fully queued), so there's no "mixed" state to express in that one response. Per-leg status visibility matters on the **read** side instead — the Orders tab / order-history endpoint, which already surfaces `tk_orders.order_status` per row unchanged (`"QUEUED"`, `"PLACED"`, etc., same column Flow 1 already writes). The only new field needed there is **`basketGroupId`** (nullable, `null` for every non-basket and every live-basket row, populated only for AMO-queued basket legs) threaded through alongside the existing `order_status`, so the UI can group legs for "cancel whole basket" (§1a priority-2 case) without a join — both live on the same `tk_orders` row.

### Error responses

- `400 MARKET_CLOSED` / `MARKET_DATA_UNAVAILABLE` — unchanged, now also fires for a hard-closed leg even when other legs in the same basket were AMO-eligible (§1a priority 1).
- `400 VALIDATION_FAILED` — new case: per-leg `isAMO` fails `resolveAmo`'s normalization (not a valid boolean-ish value).
- `500 API_FAILED` — new case: the N-leg queue write fails partway (should not leave partial rows — see §3's transaction fix).
- Live-submission responses — unchanged existing Symphony pass-through.

## 3. State/Data changes

**Column, not a new table — recommended.** `tk_orders` and the proposed link both live in the same `symphony` database (confirmed: `createQueuedAmoOrder` writes via `sympDbWriter`, and `tk_order_error_catalog`'s migration header states *"Run on the symphony database (trackk_*_symphony), next to tk_orders"* — the same database). This is a meaningfully different situation from `tk_goal_plan_orders` (the precedent the Solution Doc cites as "the basketOrderPlanLink pattern," confirmed real via `src/tests/basketOrderPlanLink.test.ts` and `migrations/20261015010000_create_tk_goal_plan_orders.sql`): that table exists as a *separate* table specifically because `tk_orders` lives in a **different** database than the goal-investing tables, so no FK or join is possible there (migration comment, verbatim: *"neither a foreign key nor a join is available from the goal tables"*). That constraint does not apply here — `basket_group_id` only ever needs to relate to other rows in `tk_orders` itself, which is a same-database, same-table self-relation. A single nullable column is sufficient, costs one migration instead of a new table, needs no join to group a basket's legs (`WHERE basket_group_id = ?`), and there is existing precedent for altering `tk_orders` directly in this exact migration style (`migrations/20260513120000_create_tk_holdings_snapshot.sql`: `ALTER TABLE tk_orders MODIFY COLUMN ...`).

```sql
-- Migration: group a basket's AMO-queued legs so the scheduler can release them as the
-- one Symphony /orders/basket call they already are today (ENG-858).
-- Reason: createQueuedAmoOrder (ENG-847) writes one tk_orders row per leg with no way to
-- tell which other rows belong to the same basket. Unlike tk_goal_plan_orders (which needs
-- a separate table because it links tk_orders, in the symphony DB, to goal-investing tables
-- in a different database) this relation never leaves tk_orders, so a column is sufficient --
-- no FK, no join, no second table.
--
-- Nullable: every existing row and every non-basket / live-basket row leaves this NULL.
-- Only AMO-queued basket legs populate it, all legs of one basket sharing one value
-- (generated once per basket with the same CSPRNG request-id generator single orders
-- already use, orderController.ts:364).
--
-- Guarded so it is safe to re-run.

ALTER TABLE `tk_orders`
  ADD COLUMN `basket_group_id` VARCHAR(32) NULL COMMENT 'Shared across every QUEUED leg of one AMO basket; NULL for single orders and live baskets',
  ADD KEY `idx_basket_group_id` (`basket_group_id`);
```

**Alternative explicitly specified, as requested — a dedicated linking table**, following the literal `basketOrderPlanLink`-style precedent (created at queue time, per the Solution Doc's own framing) rather than the column above:

```sql
-- Alternative to the ALTER above. Only worth it if this relation ever needs to carry its
-- own metadata independent of tk_orders, or stop being 1-basket-to-N-legs -- neither is
-- true today, so this is the more complex of the two options for no current benefit.
-- Lives in the symphony database, next to tk_orders (same placement as
-- tk_order_error_catalog), with a real FK -- unlike tk_goal_plan_orders, both sides of
-- this relation are in the same database, so a foreign key is actually usable here.

CREATE TABLE IF NOT EXISTS `tk_basket_amo_queue_links` (
  `id`              INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `basket_group_id` VARCHAR(32)  NOT NULL,
  `tk_order_id`     BIGINT UNSIGNED NOT NULL,
  `created_at`      TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uniq_tk_order_id` (`tk_order_id`),
  KEY `idx_basket_group_id` (`basket_group_id`),
  CONSTRAINT `fk_basket_amo_queue_links_order`
    FOREIGN KEY (`tk_order_id`) REFERENCES `tk_orders` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

**Recommendation: the column.** It is the smaller diff, needs no new repository/join code to group legs, and nothing about this relation (1 basket → N legs, metadata-free, same-database) calls for a second table. Flagging the table as the literal match to the brief's wording, not because it's the better design here.

**`createQueuedAmoOrder` signature change needed** (`order.repositories.ts:608-666`) — confirmed by reading the function, not assumed: it opens its own `sympDbWriter.transaction(...)` at line 609. Called N times in a loop (once per basket leg) as-is, a failure on leg *k* leaves legs `1..k-1` already committed as orphan `QUEUED` rows with no sibling to pair at release time — a real atomicity gap specific to multi-leg callers (a single-order caller never notices because there's only ever one leg). Minimal fix: accept an optional `trx` parameter, defaulting to opening its own transaction when absent (same accept-or-create pattern already idiomatic for Knex repositories elsewhere in this file), and add `basket_group_id` to the `tk_orders` insert object when provided. The basket controller then wraps all N calls plus the (optional) linking write in one outer `sympDbWriter.transaction(...)`, passing that `trx` through — so the whole basket queues atomically, or none of it does.

`basket_group_id` generation: reuse `newRequestUUID()` (`orderController.ts:364`) unchanged — same CSPRNG, same `"TKK" + epoch ms + 10 hex`-upper shape already used for `requestUuid` — called once per basket, with a fresh call per leg still producing each leg's own `requestUuid` as today.

## 4. Test Cases

| ID | Scenario | Input | Expected | Type |
|---|---|---|---|---|
| TC01 | All legs regular open hours | 2-leg basket, NSECM/CNC, `now` 14:00 | live submit, unchanged response shape, each leg `isAMO:false` sent to Symphony | unit |
| TC02 | All legs in broker AMO window, `isAMO:true` requested | 2-leg basket, NSECM/CNC, `now` 15:45, each leg `isAMO:true` | **live submit** (not queued — §1 deviation), each leg's resolved `isAMO:true` passed to `POST /orders/basket` | unit |
| TC03 | All legs in AMO_BATCH_GAP | 2-leg basket, NSECM/CNC, `now` 15:33, `isAMO:true` | queue whole basket: 2 `tk_orders` rows, same `basket_group_id`, `202`, `code: "SUCCESS"` (no new code — same code as a live basket response, per `api-contract-changes.md`) | unit |
| TC04 | Mixed basket: one leg open-eligible, one leg AMO_BATCH_GAP | 2-leg basket, `now` 15:33, only one leg sent `isAMO:true` | **whole basket queued** (§1a priority 2), including the leg that was individually live-eligible | unit |
| TC05 | Mixed basket: one leg hard-closed (MIS past 15:10), one leg AMO_BATCH_GAP-eligible | MIS leg + CNC leg, `now` 15:33 | whole basket **rejected**, 400, MIS leg's own cutoff message (hard-closed wins over queue-eligible) | unit |
| TC06 | `isAMO` not sent on any leg (today's default) | 2-leg basket, `now` 15:33, no `isAMO` on any leg | unchanged current behavior: whole basket rejected 400, nothing queued | unit (regression) |
| TC07 | `ENABLE_AMO=false` (or unset) | any leg sends `isAMO:true`, `now` 15:33 | `isAMO` silently ignored, same as TC06 — feature flag off, no caller error | unit (regression) |
| TC08 | Dedup-key collision (§1b) | 2 legs, identical shape except `isAMO` differs | both legs independently classified, no mis-pairing — the bug §1b describes must NOT reproduce | unit, **new** test for a bug this flow's own change would introduce |
| TC09 | `isAMO` invalid value on one leg | one leg `isAMO: "banana"` | `400 VALIDATION_FAILED`, nothing queued, nothing submitted | unit |
| TC10 | N-leg atomic queue failure | 3-leg basket, 3rd leg's DB insert forced to fail | **zero** rows committed for legs 1-2 (transaction rollback) — this is the §3 atomicity fix under direct test | integration |
| TC11 | `basket_group_id` shared across legs | 3-leg basket, all AMO_BATCH_GAP | all 3 `tk_orders` rows share one `basket_group_id`, 3 distinct `request_uuid`s | integration |
| TC12 | Basket at `MAX_BASKET_ORDER_SIZE` (20 legs), all queue-eligible | 20-leg basket, `now` 15:33 | 20 rows queued atomically, one `basket_group_id`, response lists 20 `requestUuid`s | integration |
| TC13 | Queued-basket response shape | any queueing basket | response matches the existing `{orders, successCount, failureCount}` shape with `basketGroupId` present and every leg carrying `appOrderID:null` + `requestUuid` (per the corrected, minimal-diff design above) — not a separate wrapper | unit |
| TC14 | Live-basket response shape unaffected | all-open basket | response byte-identical in shape to today's (golden, §9) | unit (regression) |
| TC15 | Read-side `basketGroupId` visibility | order-history fetch after TC03 | each returned leg row carries the same `basketGroupId`, `order_status:"QUEUED"` | integration |
| TC16 | Live: 3-leg basket placed + released during a real AMO_BATCH_GAP window | Firoz test account, minimum size per leg | queued ack received, legs visible as QUEUED with shared group id, then cancelled before any scheduler exists to release them | live — not yet run (Flow 2 dependency, see §12) |

## 5. Test Files

- `src/tests/basketAmoClassification.test.ts` (new) — TC01-TC09, pure classification logic extracted from `findClosedMarketForBasket`
- `src/tests/basketAmoQueueing.test.ts` (new) — TC10-TC13, repository/controller integration against a mocked `sympDbWriter`
- `src/tests/makeBasketOrderEntry.test.ts` (extended) — TC14, alongside the three existing regression bugs that file already covers
- `src/tests/basketOrderPlanLink.test.ts` (extended, maybe) — only if `plan_id` linking and AMO-queueing need to coexist on one basket; not yet confirmed either way, flag for implementation to check `resolveBasketPlanLink`'s interaction with a queued (pre-submission) basket — today it's called unconditionally after the market check (`orderController.ts:747`) and assumes legs are about to be submitted live immediately after; a queued basket must not attempt a plan link against orders that don't have `appOrderID`s yet.
- TC15 lives wherever the order-history/orderbook repository tests already live (not located in this research pass — flag for implementation to locate the read-path test file before writing TC15).
- TC16: live script, not a repo test file (§12).

Coverage gate: 99% lines/branches on `findClosedMarketForBasket`, the new classification helper, `makeBasketOrderEntry`'s new queueing branch, and `createQueuedAmoOrder`'s `trx`-reuse change — scoped to this diff.

## 6. Property tests — fast-check

Two candidates, both pure:
- **Basket-level classification function** (the §1a priority rule, once extracted from `findClosedMarketForBasket` into its own pure function of `MarketStatus[] → "LIVE" | "QUEUE" | MarketStatus`): property — for any generated array of per-leg `MarketStatus` results, "any hard-closed wins over any queue-eligible wins over all-live" holds regardless of array order or length (up to `MAX_BASKET_ORDER_SIZE=20`).
- **Dedup-key builder** (§1b fix): property — two legs that differ only in `isAMO` must never hash to the same map key; two legs identical in every field including `isAMO` must still hash to the same key (dedup must still work for genuinely identical legs, the fix must not over-correct into "never dedup").

## 7. Mutation testing — Stryker

Scope to the classification function and the dedup-key builder. Threshold 80%. Must explicitly cover the priority-order boundary (hard-closed vs queue-eligible vs live, §1a) — an `&&`/`||` flip or an early-return reordering here silently changes which legs block the whole basket, exactly the class of bug Stryker catches that line coverage doesn't.

## 8. Static analysis beyond lint

- Apply the `typescript-best-practices` skill's rules to every touched file.
- `ts-prune` — `createQueuedAmoOrder`'s new optional `trx` parameter must not create a dead non-`trx` code path if the "default to opening its own transaction" branch stops being reachable once the basket caller always supplies one.
- `madge --circular` — no new circular deps expected (basket controller already imports `orderRepository`; no new cross-module import added).
- `depcheck` — N/A, no new deps.
- `createQueuedAmoOrder`'s new signature must stay fully typed (`trx?: Knex.Transaction`, not `any`) — same discipline Flow 1 already applied to this function's first version (§8 of Flow 1's doc: it started `any`-typed and was tightened).

## 9. Golden/snapshot tests on Symphony payloads

Two snapshots:
- The unchanged live `POST /orders/basket` body shape (TC14) — freeze it now, before this flow's `isAMO` per-leg threading, so any accidental shape drift on the live path shows as a diff.
- The frozen `externalPayload` written into each leg's `tk_orders_logs.raw_payload` by `createQueuedAmoOrder` when called from the basket path — confirms per-leg payload freezing stays identical in shape to the single-order case, just with `basket_group_id` context living on the `tk_orders` row rather than inside the frozen payload itself (the frozen payload is what gets replayed to Symphony per leg at release time, so it must match single-order shape exactly or Flow 2's scheduler can't treat legs uniformly).

## 10. Idempotency / replay tests — basket-at-scale angle

This is where a basket's N-legs structure raises the stakes over Flow 1's single-row case. Two distinct replay risks:

1. **Whole-basket retry** (client timeout + resend of `POST /order/basket-order`). **Correction, round-2 validation: the "no dedupe key at any level" premise above is wrong — `orderIdempotencyGuard` (`src/middleware/orderIdempotencyMiddleware.ts`) already runs on exactly this route** (`orderRoutes.ts:20`, wired before the controller), deduping on a client-supplied `x-request-id` header the frontend already sends on every basket call (`order_service.dart:95-117`). It caches the full response (including non-2xx) for a 60-second TTL, scoped per user+route+id — a resent basket POST within that window returns the cached response without re-entering `makeBasketOrderEntry` at all, which already prevents the N-leg-doubling scenario described above. **The real, narrower residual gap**: the TTL is only 60 seconds — a genuine client retry *after* that window (e.g. a slow timeout-then-manual-resubmit well past a minute later) is still unprotected and would create a second full `N`-row set with a new `basket_group_id`, exactly as described. If that residual window is judged to matter, the fix is either a longer TTL for basket specifically or a durable (DB-backed) basket-scoped idempotency key — not a brand-new mechanism from scratch, since the request-level guard already covers the common case. Flow 1's proposed `idempotencyKey` (durable, not just a 60s cache) remains the right fix for this residual window if it's judged worth closing, but this is a narrower ask than originally stated.
2. **Partial-failure replay** (the §3 atomicity gap, if the `trx`-reuse fix were skipped): without it, a retry after a partial failure would add *more* orphan rows on top of the ones already left by the first attempt — compounding, not just duplicating. This is the strongest argument for treating §3's transaction fix as non-optional rather than a nice-to-have.

fast-check test once both are built: generate N replays of the same basket `idempotencyKey` within a short window, assert exactly one `basket_group_id` and exactly `len(orders)` rows result, never more.

## 11. TLA+ model — N-legs-one-release atomicity

This flow qualifies (template explicitly lists flows 2, 3, 9 as the ones with real concurrent state). The property worth modeling formally, not just unit-tested, is the one the whole design leans on: **a basket's legs must never be released individually** — if the scheduler (Flow 2) ever submits one leg of a `basket_group_id` to Symphony without its siblings, the basket silently stops being "the one Symphony call it is today" and becomes N independent orders, which breaks the atomicity guarantee this flow's whole design exists to preserve, and breaks flow 3/6's per-leg-cancel assumptions (a leg cancelled pre-release vs. a leg already submitted solo are different states the UI can't distinguish without this invariant).

Sketch (informal TLA+, for a human to formalize if Flow 2's scheduler design review wants a real model-checked module — not run here):

```
VARIABLES legState   \* [legId -> {"QUEUED", "SUBMITTING", "SUBMITTED", "FAILED"}]
          groupOf     \* [legId -> basketGroupId or NULL]

ReleaseGroup(g) ==
  /\ \A leg \in LegsOf(g) : legState[leg] = "QUEUED"      \* precondition: ALL legs ready
  /\ legState' = [leg \in DOMAIN legState |->
                    IF groupOf[leg] = g THEN "SUBMITTING" ELSE legState[leg]]

Invariant_NoSplitRelease ==
  \A g \in BasketGroupIds :
    (\E leg \in LegsOf(g) : legState[leg] \in {"SUBMITTING","SUBMITTED"})
      => (\A leg \in LegsOf(g) : legState[leg] \in {"SUBMITTING","SUBMITTED","FAILED"})
      \* i.e. once any leg of a group has left QUEUED, no sibling is still QUEUED-only
      \* mid-transition -- the group moves together, modulo per-leg SUBMITTED/FAILED
      \* divergence AFTER the one shared Symphony call returns (which is expected and
      \* fine -- that's the existing per-leg result pairing, unchanged from live baskets).

Liveness_EventualRelease ==
  \A g \in BasketGroupIds :
    (\A leg \in LegsOf(g) : legState[leg] = "QUEUED") ~>  \* leads to
    (\E leg \in LegsOf(g) : legState[leg] # "QUEUED")
```

The key modeling decision: `ReleaseGroup` is the **only** action allowed to move a leg out of `QUEUED`, and its precondition requires every leg of the group to be `QUEUED` first — this is what `basket_group_id` (§3) exists to let the scheduler check cheaply (`SELECT basket_group_id, COUNT(*) FROM tk_orders WHERE order_status='QUEUED' GROUP BY basket_group_id`-shaped query, Flow 2's concern to implement). Flagging this invariant for Flow 2's own design review, not resolving its scheduler implementation here — this flow's job is only to guarantee `basket_group_id` is written atomically and correctly (§3, §10) so the invariant is checkable at all.

## 12. Live verification script

Same standing constraint as Flow 1 — no UAT/sandbox, live prod/staging only, Firoz's test account, minimum size, immediately cancelled. **Blocked on Flow 2**: queueing a basket (this flow) can be verified live today (place during a real AMO_BATCH_GAP window, confirm N `QUEUED` rows with a shared `basket_group_id`), but **releasing** it cannot be end-to-end verified until Flow 2's scheduler exists — there is currently nothing that submits a `QUEUED` row at all, basket or single. TC16 in §4 is written against this reality: queue + inspect + cancel, not queue + release + confirm live fill.

```bash
curl -X POST https://stag-api.trackk.in/api/v1/order/basket-order \
  -H "Authorization: Bearer <jwt>" -H "Content-Type: application/json" \
  -d '{
    "orders": [
      { "clientID": "TF30117", "exchangeSegment": "NSECM", "exchangeInstrumentID": 2885,
        "productType": "CNC", "orderType": "LIMIT", "orderSide": "BUY", "timeInForce": "DAY",
        "disclosedQuantity": 0, "orderQuantity": 1, "limitPrice": 1400, "stopPrice": 0, "isAMO": true },
      { "clientID": "TF30117", "exchangeSegment": "NSECM", "exchangeInstrumentID": 1660,
        "productType": "CNC", "orderType": "LIMIT", "orderSide": "BUY", "timeInForce": "DAY",
        "disclosedQuantity": 0, "orderQuantity": 1, "limitPrice": 800, "stopPrice": 0, "isAMO": true },
      { "clientID": "TF30117", "exchangeSegment": "NSECM", "exchangeInstrumentID": 11536,
        "productType": "CNC", "orderType": "LIMIT", "orderSide": "BUY", "timeInForce": "DAY",
        "disclosedQuantity": 0, "orderQuantity": 1, "limitPrice": 250, "stopPrice": 0, "isAMO": true }
    ]
  }'
```
Expected, if run at e.g. 15:33 IST (inside the AMO_BATCH_GAP window) — corrected per frontend review to the minimal-diff shape (§2), wrapped in the real `data` envelope (`ApiResponse.result`, not a bare top-level object):
```json
{
  "data": {
    "orders": [
      { "error": false, "appOrderID": null, "requestUuid": "TKK...A", "exchangeSegment": "NSECM", "exchangeInstrumentID": 2885, "orderSide": "BUY", "message": "Order queued" },
      { "error": false, "appOrderID": null, "requestUuid": "TKK...B", "exchangeSegment": "NSECM", "exchangeInstrumentID": 1660, "orderSide": "BUY", "message": "Order queued" },
      { "error": false, "appOrderID": null, "requestUuid": "TKK...C", "exchangeSegment": "NSECM", "exchangeInstrumentID": 11536, "orderSide": "BUY", "message": "Order queued" }
    ],
    "successCount": 3,
    "failureCount": 0,
    "basketGroupId": "TKK..."
  },
  "success": true,
  "code": "SUCCESS"
}
```
HTTP `202`. Follow-up: cancel all three via flow 3's existing single-leg cancel, one call per `requestUuid`/row (§1a's "basket cancel = N individual cancels" reuse).

## 13. Contract fuzzing against Symphony (live server only)

Live-submission path (§1a priority 3, all-legs-live case) already goes through the unchanged `submitBasketOrderToSymphony` (`orderController.ts:249-277`) → `POST /orders/basket` — in scope here the same way Flow 1's live-submission branch was in scope for Flow 1, with per-leg `isAMO` now a new field in that payload worth including in the fixed fuzz set (e.g. `isAMO:true` on a leg during ordinary daytime hours — `checkMarketOpenFromFile` ignores `isAMO` outside its gated branches, so this should behave identically to `isAMO:false`, worth confirming against the live broker once, not continuously). The queued path has nothing to fuzz against Symphony — nothing is sent to it.

## 14. Verification loop

unit (TC01-TC09) → property (fast-check, §6) → mutation (Stryker, §7) → static analysis (§8) → golden/snapshot (§9) → idempotency/replay (§10, request-level guard already in place, only the >60s residual window remains open) → integration (TC10-TC15) → TLA+ invariant review (§11, design-time, shared with Flow 2) → contract fuzzing against live Symphony (§13) → live (TC16, partial — queue+cancel only until Flow 2 ships) → manual Plannotator review.

## 16. Round-2 validation additions

**Live-test route correction.** The real registered route is mounted at **both** `POST /api/v1/order/basket-order` (`v1Router`, `src/routes/v1/index.ts:63`) and `POST /api/order/basket-order` (legacy mount, `orderRoutes.ts:20`, `index.ts:81`) — same handler either way; §12 uses the `/api/v1` one as canonical.

**Frontend read-side gap, confirmed, not previously flagged — narrower than first thought after the minimal-diff correction above.** Beyond §0/§15's stated gap that the app can't yet *send* per-leg `isAMO`, `OrderPlacementResult` (`order_placement_models.dart:69-104`) only parses an aggregate `success`/`message`/`orderCount` from the basket response today — not the real `{orders, successCount, failureCount}` shape at all (a separate, pre-existing contract-doc bug, not specific to this flow). Once that baseline parser is corrected to match today's actual response, consuming this flow's two additive fields (`requestUuid` per leg, always; `basketGroupId`, when the call queued) is a small addition, not new per-leg parsing from scratch — the minimal-diff design (§2) was chosen specifically to keep this gap small.

**CAS-eligible cutoffs — confirmed inherited for free, not a flat assumption.** `findClosedMarketForBasket` (`orderController.ts:148-159`) already resolves a per-leg `CasContext` via `resolveCasContext` and threads it into `checkMarketOpenFromFile`, which already differentiates CAS-eligible vs non-CAS cutoffs internally. This flow's `isAMO` addition to that same per-leg context doesn't touch or flatten that resolution — PRD §6's CAS table is preserved per leg with no new logic needed. Stated explicitly here since it wasn't previously spelled out and could otherwise read as an open question.

**Gold & Silver (PRD §5) — confirmed not addressed by this flow, consistent with the same gap found in Flows 1/7/8/10.** Noted here for completeness of the cross-flow picture, not a fix owed by this document specifically.

Status: nothing implemented yet — plan only, per current instruction.

## 15. Rollout

Gated entirely behind the existing `ENABLE_AMO` flag (per-leg `isAMO` is ignored when it's off — §2) and the existing `ENABLE_MARKET_CLOSE_CHECK` gate `findClosedMarketForBasket` already runs under unconditionally (`orderController.ts:722-726`, deliberately not opt-out-able for baskets per the 9c3acf7b fix). Migration order: the `basket_group_id` column (§3) must land before the controller change that writes it — standard add-column-then-use-it sequencing, no backfill needed (nullable, no existing rows affected). No app-side work is unblocked by this flow alone: the frontend basket screen structurally cannot send `isAMO` yet (§0) — same end-to-end gap Flow 1 found for single orders, repeated here. This flow, like Flow 1, makes AMO-queueing *possible* for a basket; a separate, unscoped frontend change is what would make it *reachable* by a real user. Depends on Flow 2 (scheduler/grouping) for release to ever happen — queueing a basket without Flow 2 shipped leaves it queued indefinitely, same as a single queued order today.

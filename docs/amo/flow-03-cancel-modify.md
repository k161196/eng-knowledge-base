# Flow 3: Cancel / modify

Links back to: Solution Doc §3 (https://trackkapp.atlassian.net/wiki/spaces/~/pages/44630027)

Jira: ENG-852 (story, under epic ENG-846). Proposed branch: `ENG-852-amo-flow-3-cancel-modify`, cut from `origin/main`.

**Branch note (corrected, same spirit as Flow 1's correction)**: the task brief that seeded this plan assumed STG had "the equivalent working, tested engine" for cancel/modify. Re-reading STG's actual controller (`STG/src/controllers/orderController.ts:1143-1268`) shows that assumption is wrong — STG's `cancelOrder`/`modifyOrder` have the *identical* gap as `main`: no `order_status` lookup, `appOrderID` required up front, straight to Symphony. What STG *does* have, which `main` doesn't yet, is a QUEUED→SUBMITTING state machine (`STG/src/repositories/order.repositories.ts:658-814`, driven by `STG/src/schedulers/amoOrderQueueScheduler.ts`) — but that machine is Flow 1+2 territory (placement + release), and nothing in STG's cancel/modify controller code reads or branches on it. So there is no proven cancel/modify reference design to port — this plan designs the DB-lookup-and-branch logic fresh, using STG's SUBMITTING state name and `main`'s own existing `TERMINAL_ORDER_STATUSES`/`eligibleStatuses` taxonomy as the only reusable precedent found.

## 1. Scope

Today, neither `cancelOrder` nor `modifyOrder` look at `order_status` before calling Symphony — confirmed by re-reading both functions end to end:

- `src/controllers/orderController.ts:1061-1144` — `cancelOrder`. Validates `appOrderID`/`clientID` as plain required query params (`:1077-1079`, no Joi schema at all for this endpoint), checks ownership, gets a Symphony token, calls `DELETE {SYMPHONY_BASE_URL}/orders` directly. The only DB read anywhere near this path is the fire-and-forget post-success write in `orderRepository.cancelOrder` (`order.repositories.ts:771-869`), which *does* fetch `existingOrder` and check a local `terminalStates = ["CANCELLED","REJECTED","FILLED"]` (`:797`) — but only after Symphony has already been called and answered. A QUEUED row never reaches this code at all, because `appOrderID` is required before any of it runs, and a QUEUED row's `app_order_id` is `null` (`order.repositories.ts:641`, `createQueuedAmoOrder`).
- `src/controllers/orderController.ts:956-1059` — `modifyOrder`. Validates via `ModifyOrderSchema` (`modify-order.contract.ts:19-82`), which requires `appOrderID` to match `/^\d+$/` (`:25-29`) — same structural dead end for a QUEUED row. Runs `checkMarketOpenFromFile` (`:990`) *before* any order lookup — see the bug this causes, below — then calls Symphony `PUT /orders` directly. `orderRepository.modifyOrder` (`order.repositories.ts:668-769`) does an unconditional `UPDATE ... WHERE app_order_id = ?` after the fact, no status branching at all.

**Touched functions (all on `main`, fresh work — nothing here exists partially elsewhere):**
- `src/controllers/orderController.ts:1061` (`cancelOrder`) — add pre-Symphony order lookup + three-way branch
- `src/controllers/orderController.ts:956` (`modifyOrder`) — move the market-hours check after the lookup; add the same three-way branch
- `src/contracts/modify-order.contract.ts:19` (`ModifyOrderSchema`) — `appOrderID` becomes conditionally required
- New: a cancel-order Joi schema (there isn't one today — query params are hand-checked) with the same conditional shape
- `src/repositories/order.repositories.ts` — new `findOrderForCancelOrModify(...)`, new `cancelQueuedAmoOrder(...)`, new `modifyQueuedAmoOrder(...)`; existing `cancelOrder`/`modifyOrder` repo functions keep their current post-Symphony-success role, de-duplicated to import `TERMINAL_ORDER_STATUSES` from `orderAdmission.ts:3` instead of the local re-declaration at `:797`/`:1041`
- `src/repositories/order.repositories.ts:128` (`mapOrderRowToOrderbook`) — stop hardcoding `OrderUniqueIdentifier: ""`; populate it from `row.request_uuid` so a QUEUED row has a stable client-facing reference
- `src/services/orderbookRead.service.ts:26` (`getCacheKey`) — export it (or export a new `invalidateOrderbookBaseCache(clientID)`) so cancel/modify can invalidate it
- `src/routes/orderRoutes.ts:22-23` — unchanged paths/methods; propose wiring the existing `orderIdempotencyGuard` (already built, `src/middleware/orderIdempotencyMiddleware.ts`, currently only used on `:20`'s `/basket-order`) onto both routes

**Three real cases, grounded in code that already exists elsewhere in this file** (not invented): `main` already has the exact live-at-exchange-but-unfilled taxonomy this flow needs, sitting unused by the single-order cancel/modify path — `eligibleStatuses = ["OPEN", "TRIGGERED", "PARTIAL"]` at `order.repositories.ts:907`, inside `cancelAllOrders`'s bulk-cancel logic. Reusing it rather than inventing a new list:
1. **QUEUED** (DB-only, no `app_order_id` yet) — cancel/modify resolves entirely in `tk_orders`, no Symphony call.
2. **OPEN / TRIGGERED / PARTIAL** (live at exchange, unfilled) — real Symphony cancel/modify call, same as today, gated by Symphony's own post-release/pre-execution cutoff (see below).
3. **Terminal** (`CANCELLED`/`REJECTED`/`FILLED`, `orderAdmission.ts:3`) — reject up front as a no-op, not after wasting a broker round trip.

Plus a fourth state this flow must defend against even though it can't happen on `main` *yet*: **SUBMITTING** — the mutex state Flow 2's not-yet-built release scheduler will use while moving a row from QUEUED to a real Symphony submission (name and precedent taken from STG, `STG/src/repositories/order.repositories.ts:743-760`). Designing the lookup to reserve this case now means Flow 2 doesn't have to retrofit cancel/modify safety later.

**Bug found while reading `modifyOrder`, in scope for this flow to fix**: `checkMarketOpenFromFile` runs at `orderController.ts:990`, *before* any order lookup exists in the function. During the AMO_BATCH_GAP or AMO window, `checkMarketOpenFromFile` returns `isOpen:false` (per Flow 1's own documented behavior), so `modifyOrder` 400s *any* modify attempt in that window — including a modify of a QUEUED row, which never touches Symphony and has no business being gated by exchange hours at all. Fix: the order lookup must happen first; market-hours gating applies only to the live-at-exchange branch.

**Not a bug, found and left alone**: `cancelOrder` has no market-hours check today (`orderController.ts:1061-1144`, no `checkMarketOpenFromFile` call anywhere in it) — cancellation is allowed at any time, which is the right default and needs no change.

**Added per round-2 validation — the SUBMITTING guard must be a function-level requirement, not just a test case.** The design intent is correct (TLA+ invariant below, TC02) but was previously stated only as test behavior, not as a contract on the new functions themselves. Stating it explicitly here: `cancelQueuedAmoOrder`/`modifyQueuedAmoOrder` **must** use an atomic conditional update — `UPDATE tk_orders SET ... WHERE id=? AND order_status='QUEUED'`, checking affected-row count === 1 — mirroring Flow 2 §2 step 3's `markAmoOrderSubmitting` verbatim. A 0-row result means Flow 2's scheduler mutex won the race; re-read `order_status` and return `409 ORDER_SUBMITTING`. This must not be implemented as a plain unconditional `UPDATE ... WHERE id=?` (the pattern `main`'s existing `modifyOrder`/`cancelOrder` repo functions already use at `order.repositories.ts:724-726,822-829` for the live-order path) — that pattern is the one an implementer will reach for by habit unless this document forbids it outright, which it now does.

**PRD terminology mapping, added for Plannotator/Jira reviewers reading against the PRD directly**: this flow's `QUEUED` = PRD §8's **"Scheduled"** (actions: Cancel, Modify, DB-only); this flow's `OPEN`/`TRIGGERED`/`PARTIAL` = PRD's **"Pending"** (actions: Cancel, Modify, normal exchange rules, unchanged by this flow).

**Figma cross-reference — a fixed, communicated cancel cutoff may be expected.** A designer annotation in the Figma dev-ready mockups reads: *"Near the cancel cutoff, if the pre-open lock applies: add 'You can cancel until 9:08 AM' so a late attempt doesn't fail by surprise."* This is a suggestion, not confirmed copy, but it implies the cancel/modify screen should ideally show a deterministic "last chance" time rather than relying solely on this flow's reactive `409 ORDER_SUBMITTING`. Flow 2's scheduler ticks every 2 minutes once the real AMO window opens — there's no fixed pickup instant this flow can derive a guaranteed "9:08 AM" from as currently designed; flagged as an open product/UX question for Flow 2 and product to resolve together, not decided here. At minimum, this flow's `409 ORDER_SUBMITTING` response (§2) should include a human-readable reason so the frontend can show *some* explanation even without a precomputed deadline.

**Partial-fill "cancel remaining" UX, confirmed consistent, not a gap.** Figma shows a designed state for a partially-filled order: *"Partly bought: 'Cancel the remaining 4 shares? You'll keep the 4 already bought.'"* This is the existing, unchanged live-order cancel path (`OPEN`/`PARTIAL` → PRD's "Pending") — this flow's three-way branch already routes a `PARTIAL` row through the unchanged Symphony cancel call (§1, case 2), so this UX is already supported by this plan's design once implemented; no additional work identified, stated here only to confirm the cross-check was done.

**Retry pre-fill data (PRD §9's one-tap Retry) — same open question as Flow 2 §20, cross-referenced here since this flow owns the read path a retry would use.** Whether a `SUBMISSION_FAILED`/rejected row's data is retrievable in a shape the order-entry screen can pre-fill from (via `raw_payload`, or via the existing orderbook-read columns this flow's `mapOrderRowToOrderbook` fix already touches) is unconfirmed — flag as open, not resolved in this document.

**Found, not fixed here, flagged**: `src/routes/orderRoutes.ts:22` wires `requireTradingAccess` onto `/modify-order` but `:23`'s `/cancel-order` has no such middleware. Looks deliberate (you should always be able to cancel even if "trading hasn't started" for the user) but it's an asymmetry worth a second look outside this flow's diff — not touched here.

**Out of scope, explicitly not this flow**: `cancelAllOrders` (`orderController.ts`, bulk cancel by segment/instrument) — it already has its own `eligibleStatuses` branch post-Symphony-success; this flow's single-order lookup doesn't change it, though a future flow could extend `cancelAllOrders` to also sweep QUEUED rows for the same instrument, which it currently does not do.

## 2. API Contract

### 2a. Cancel — `DELETE /api/v1/order/cancel-order`

No Joi schema exists today (`orderController.ts:1077-1079` hand-checks `appOrderID`/`clientID`). Proposing one, `CancelOrderSchema`:

| Field | Type | Required | Source | Validation |
|---|---|---|---|---|
| clientID | string | Y | client | — (unchanged) |
| appOrderID | string | **conditional** | client | digits only, same pattern as `ModifyOrderSchema` (`modify-order.contract.ts:25-29`); required unless `requestUuid` is present |
| requestUuid | string | **conditional, new** | client | required unless `appOrderID` is present; exactly one of the two must be sent — `.xor('appOrderID', 'requestUuid')` |
| tradeType | string | N | client | enum: amount-first, classic, quick_trade, ladder (unchanged, `:1084-1087`) |

`requestUuid` is not invented out of nothing — `tk_orders.request_uuid` is already written at queue time (`order.repositories.ts:613`) and already returned to the client in the 202 response body (Flow 1 §20: `{"payload": {"requestUuid": "TKK..."}}`). This flow's job is making it *readable back* for an order the client didn't just place — see §17.

### 2b. Modify — `PUT /api/v1/order/modify-order`

`ModifyOrderSchema` (`modify-order.contract.ts:19-82`) changes:

| Field | Type | Required | Source | Validation |
|---|---|---|---|---|
| appOrderID | string | **conditional (was: Y)** | client | same pattern, now required unless `requestUuid` present |
| requestUuid | string | **conditional, new** | client | required unless `appOrderID` present, `.xor(...)` with it |
| clientID | string | Y | client | unchanged |
| modifiedProductType / modifiedOrderType / modifiedOrderQuantity / modifiedDisclosedQuantity / modifiedLimitPrice / modifiedStopPrice / modifiedTimeInForce | as today | Y (unchanged) | client | unchanged — full-replace semantics stay full-replace; a QUEUED-row modify applies the same shape directly to `tk_orders`, no partial-patch complexity added |
| tradeType | string | N | client | unchanged |

### New responses (both endpoints)

- `200 ORDER_CANCELLED_QUEUED` / `200 ORDER_MODIFIED_QUEUED` — new, the DB-only branch (case 1). Distinct code from the existing Symphony pass-through so a future app version can tell the difference; today's app, per §17, won't recognize either new shape any more than it recognizes `202 AMO_ORDER_QUEUED` from Flow 1 — same scope caveat applies.
- `409 ORDER_SUBMITTING` — new, case "SUBMITTING" (reserved for Flow 2; see §11).
- `400 ORDER_ALREADY_TERMINAL` — new, case 3, returned *before* any Symphony call (today's post-hoc terminal check in `order.repositories.ts:797-815` only fires after a wasted round trip for the modify side, and not at all for cancel since cancel never reaches a terminal row without an `appOrderID` match in the first place).
- Existing `200`/`400 MODIFY_FAILED`/`400 VALIDATION_FAILED`/`ORDER_NOT_OPEN`/`CANCEL_FAILED` (`orderErrors.ts:62-148`) — unchanged, case 2 only.

### Error variant table (new/changed only)

| Code | HTTP | When |
|---|---|---|
| `VALIDATION_FAILED` | 400 | neither/both of `appOrderID`/`requestUuid` sent |
| `ORDER_NOT_FOUND` | 404 | neither identifier resolves to a row owned by `clientID` |
| `ORDER_ALREADY_TERMINAL` | 400 | row is CANCELLED/REJECTED/FILLED |
| `ORDER_SUBMITTING` | 409 | row is SUBMITTING (Flow 2 mutex, reserved) |
| `ORDER_CANCELLED_QUEUED` / `ORDER_MODIFIED_QUEUED` | 200 | row was QUEUED, resolved DB-only |
| (existing codes, unchanged) | — | row is OPEN/TRIGGERED/PARTIAL, real Symphony call made |

## 3. State/Data changes

None to the schema — `order_status` is already a free-text column holding `"QUEUED"` (Flow 1) and the existing `"CANCELLED"/"REJECTED"/"FILLED"/"OPEN"/"TRIGGERED"/"PARTIAL"` values (`orderAdmission.ts:3`, `order.repositories.ts:907`). This flow adds no new column — a cancelled QUEUED row is written as `order_status = "CANCELLED"`, same terminal value live cancels already use, so every downstream reader (`PENDING_AMO_SQL`, `getOrders`, notifications) treats it identically without new branching. `SUBMITTING` (reserved for Flow 2) is likewise just another string value in the same column, not a schema change.

New `tk_orders_logs.event_type` values: `AMO_ORDER_CANCELLED_QUEUED`, `AMO_ORDER_MODIFIED_QUEUED` (naming mirrors the existing `AMO_ORDER_QUEUED` from Flow 1, `order.repositories.ts:644`).

## 4. Test Cases

| ID | Scenario | Input | Expected | Type |
|---|---|---|---|---|
| TC01 | Cancel a QUEUED row by `requestUuid` | valid `requestUuid`, no `appOrderID` | `200 ORDER_CANCELLED_QUEUED`, row `order_status="CANCELLED"`, no Symphony call made | integration |
| TC02 | Cancel a QUEUED row, concurrent release race | `requestUuid` for a row the (future) scheduler flips to SUBMITTING mid-request | conditional `UPDATE ... WHERE order_status='QUEUED'` affects 0 rows → re-read status → `409 ORDER_SUBMITTING`, not a stale success | integration |
| TC03 | Cancel a live OPEN order by `appOrderID` | existing shape, `appOrderID` only | unchanged behavior — real Symphony `DELETE /orders` call, `200` | integration (regression) |
| TC04 | Cancel with both identifiers sent | `appOrderID` and `requestUuid` both present | `400 VALIDATION_FAILED` (xor violated) | unit |
| TC05 | Cancel with neither identifier | empty query | `400 VALIDATION_FAILED` | unit (regression of today's message) |
| TC06 | Cancel a terminal (FILLED) row | `appOrderID` of a FILLED row | `400 ORDER_ALREADY_TERMINAL`, **no Symphony call** (today it would still call Symphony and only catch this after, via `order.repositories.ts:799`) | integration |
| TC07 | Cancel a row that doesn't belong to `clientID` | `requestUuid` owned by another client | `404 ORDER_NOT_FOUND` (not leaked as "already terminal" or similar) | unit |
| TC08 | Modify a QUEUED row by `requestUuid` | valid `requestUuid`, full modify body | `200 ORDER_MODIFIED_QUEUED`, row fields updated in place, `order_status` stays `QUEUED` | integration |
| TC09 | Modify during AMO_BATCH_GAP, target row is QUEUED | `now` inside batch gap, `requestUuid` | succeeds — **this is the bug fix**: today's `checkMarketOpenFromFile` pre-check would 400 this | integration |
| TC10 | Modify during AMO_BATCH_GAP, target row is live (OPEN) | `now` inside batch gap, `appOrderID` of an OPEN row | still `400` via market check — a live order's modify correctly stays gated by exchange hours | unit |
| TC11 | Modify a SUBMITTING row | `requestUuid`/`appOrderID` for a row mid-release | `409 ORDER_SUBMITTING` | integration |
| TC12 | Orderbook cache invalidated after cancel | successful cancel (either branch) | `redisDel` called with `orderbook:base:<day>:<clientID>`, next `getOrders` call misses cache | integration |
| TC13 | Orderbook cache invalidated after modify | successful modify (either branch) | same as TC12 | integration |
| TC14 | `mapOrderRowToOrderbook` exposes `request_uuid` | any DB-sourced row | `OrderUniqueIdentifier` equals `row.request_uuid`, not `""` | unit |
| TC15 | Idempotency guard on cancel/modify routes | duplicate request within TTL (same `x-request-id`) | second request served from cache, not re-executed (mirrors `orderIdempotencyMiddleware.test.ts`'s existing coverage, now exercised against these two routes) | integration |
| TC16 | Live: cancel a QUEUED order on prod, minimal size | 1-share AMO order placed then cancelled via `requestUuid` | `200 ORDER_CANCELLED_QUEUED` | live — not yet run |
| TC17 | Live: cancel in the post-release/pre-execution window | cancel attempt ~09:08-09:11 (per Figma, cited in the brief) | **not yet seen, needs live/ops check** — unverified whether Symphony accepts a cancel in this window at all | live — not yet run |
| TC18 | Live: cancel with an unrecognized order id | deliberately malformed/stale `appOrderID` sent to Symphony | **not yet seen, needs live/ops check** — Symphony's actual response (error code, shape) for an unrecognized id is undocumented in this codebase; `orderErrors.ts:71` only covers the known "no longer open" code `e-orders-0003` | live — not yet run |

## 5. Test Files

- `src/tests/cancelOrderQueued.test.ts` (new) — TC01, TC02, TC04-TC07
- `src/tests/modifyOrderQueued.test.ts` (new) — TC08-TC11
- `src/tests/orderbookCacheInvalidation.test.ts` (new) — TC12, TC13
- `src/tests/orderRowMapping.test.ts` (new, or extend an existing repository test file) — TC14
- `src/tests/orderIdempotencyMiddleware.test.ts` (extend existing) — TC15
- `src/tests/marketCutoffControllers.test.ts` (extend existing, same file Flow 1 extended) — TC03, TC10 regression coverage

Coverage gate: 99% lines/branches, scoped to this diff only (`orderController.ts`'s `cancelOrder`/`modifyOrder`, the new repository functions, `mapOrderRowToOrderbook`, the two Joi schema changes).

## 6. Property tests — fast-check

Candidate: the lookup-and-branch function itself (proposed `resolveOrderBranch(order_status) → "QUEUED" | "LIVE" | "SUBMITTING" | "TERMINAL"`), a pure function of one string. Property: for any string drawn from a generator that includes every known real value in this column today (`"QUEUED", "SUBMITTING", "OPEN", "TRIGGERED", "PARTIAL", "CANCELLED", "REJECTED", "FILLED"`, plus the postback-only values seen at `postbackRepository.ts:644` — `"NEW","PLACED","REPLACED","PARTIALLYFILLED"`) the four branches partition every value with no overlap and no value falls through unclassified (an unrecognized status should fail closed as `TERMINAL`-like/rejected, not silently treated as live).

**Concurrency property**: for any interleaving of {user cancel, scheduler markAmoOrderSubmitting} on the same row, the conditional `UPDATE ... WHERE order_status = 'QUEUED'` guard guarantees exactly one of the two operations succeeds — model this as a fast-check generated race (N concurrent cancel attempts + 1 simulated scheduler transition) asserting exactly one terminal write wins.

## 7. Mutation testing — Stryker

Scope to `orderController.ts`'s `cancelOrder`/`modifyOrder`, the new repository lookup/branch functions, and the Joi schema's `.xor()` rule. Threshold 80%. Must explicitly cover: the `.xor()` boundary (both-sent, neither-sent), the `WHERE order_status = 'QUEUED'` guard (off-by-one on which statuses count as "QUEUED"), and the terminal-status membership check (an `includes()` vs `===` mutation on `TERMINAL_ORDER_STATUSES`).

## 8. Static analysis beyond lint

- Apply the `typescript-best-practices` skill's rules to every touched file, per the Flow 1 precedent.
- `ts-prune` — no new dead exports; the de-duplication of `terminalStates`/`TERMINAL_ORDER_STATUSES` (removing the local re-declarations at `order.repositories.ts:797` and `:1041` in favor of the existing import at `:8`) should *reduce* exports, not add any.
- `madge --circular` — no new imports introduced; `orderbookRead.service.ts`'s cache key being exported to `orderController.ts` is a new edge, check it doesn't create a cycle (`orderbookRead.service.ts` already imports `order.repositories.ts`, which `orderController.ts` also imports — verify the new edge is `orderController.ts → orderbookRead.service.ts`, same direction as existing edges, not the reverse).
- `depcheck` — N/A, no new deps.
- `tsconfig strict: true`, no `any`/`@ts-ignore` on touched files — note `cancelOrderRequest: any`/`modifyOrderRequest: any` already exist as pre-existing `any`s in the untouched parts of `order.repositories.ts:668,771` signatures; tighten only the new functions, don't scope-creep into retyping the existing ones.

## 9. Golden/snapshot tests on Symphony payloads

No new outgoing Symphony payload shape — case 2 (live) sends the exact same `cancelParams`/`externalPayload` as today. Freeze the **new DB-only response bodies** instead (`ORDER_CANCELLED_QUEUED`/`ORDER_MODIFIED_QUEUED` shapes) as snapshots, so a future change to their shape shows as a deliberate diff.

## 10. Idempotency / replay tests

**Gap confirmed real, same pattern as Flow 1's finding**: `orderIdempotencyGuard` (`src/middleware/orderIdempotencyMiddleware.ts:65-110`) is fully built — content-fingerprint fallback plus client-`x-request-id` keying, `PRE_BROKER_REJECTION_CODES` whitelist already tuned to not cache pre-broker rejections — but it's wired only to `/basket-order` (`orderRoutes.ts:20`). `/modify-order` and `/cancel-order` have **no idempotency guard at all** today, meaning a client retry-on-timeout can double-cancel or double-modify. Design: wire the existing guard onto both routes, no new middleware needed. One addition to `PRE_BROKER_REJECTION_CODES` (`orderIdempotencyMiddleware.ts:25-30`) needed: `ORDER_ALREADY_TERMINAL` and `VALIDATION_FAILED` for these two routes are pre-broker on the new lookup path too, same reasoning as the existing `MARKET_CLOSED` entry — don't cache a rejection that was decided before any broker call.

fast-check test once built: generate N replays of the same cancel/modify request within the 60s TTL window, assert the DB lookup/branch runs exactly once and every replay after the first is served the cached response, not re-executed.

## 11. TLA+ model

Flow 3 is listed as applicable (flows 2, 3, 9 — scheduler/queue state machine). Model:

```
States: QUEUED, SUBMITTING, OPEN, TRIGGERED, PARTIAL, CANCELLED, REJECTED, FILLED

Transitions this flow introduces:
  QUEUED      --[user cancel, guard: order_status='QUEUED']--> CANCELLED
  QUEUED      --[user modify, guard: order_status='QUEUED']--> QUEUED (fields updated)
  {OPEN,TRIGGERED,PARTIAL} --[user cancel]--> Symphony call --> CANCELLED | unchanged
  {OPEN,TRIGGERED,PARTIAL} --[user modify]--> Symphony call --> unchanged (fields updated)
  SUBMITTING  --[user cancel/modify]--> 409, no transition (reserved for Flow 2)
  {CANCELLED,REJECTED,FILLED} --[user cancel/modify]--> 400, no transition

Invariant 1: a row's order_status never regresses out of CANCELLED/REJECTED/FILLED once entered.
Invariant 2: the QUEUED->CANCELLED and QUEUED->SUBMITTING transitions (this flow's user-cancel vs.
  Flow 2's not-yet-built scheduler pickup) are mutually exclusive on the same row — guaranteed by
  the conditional UPDATE ... WHERE order_status='QUEUED', which only one of the two writers can win.
Invariant 3: no Symphony cancel/modify call is ever made for a row whose order_status at call time
  was QUEUED, SUBMITTING, or terminal (the whole point of the pre-call lookup).
```

Design-time check, run once against this state machine when the branch is actually built (not part of CI). This model also doubles as the acceptance spec Flow 2's scheduler must not violate when it introduces the real SUBMITTING transitions — worth re-running once Flow 2 lands.

## 12. Live verification script

Same two-step OTP pattern already working from Flow 1 (`scripts/get-test-token.ts --phone <n>`, reads the OTP itself from `tk_user_otp` by phone, most-recent row — not redesigned here, reused as-is) against the only two real environments (prod, staging — no UAT exists).

Runner sequence, mirroring Flow 1 §12's pattern:
1. Place a 1-share AMO order during an AMO_BATCH_GAP window (`POST /api/v1/order/order-entry`, confirmed path `src/routes/orderRoutes.ts:19`), capture the returned `requestUuid`.
2. Immediately cancel it via `DELETE /api/v1/order/cancel-order?clientID=...&requestUuid=...` — confirms TC16.
3. Separately, place another 1-share order and let it survive to the post-09:00-release/pre-09:15-execution window (requires Flow 2 to exist first to actually release it — **this leg is blocked on Flow 2 shipping**, note it here rather than skip it silently), then attempt a cancel — confirms/refutes TC17 (the Figma-cited ~9:08-9:11 cancel window) and TC18 (unrecognized-id response shape), neither of which can be settled by reading code.

Not run yet — all three legs pending, the third explicitly blocked on Flow 2.

## 13. Contract fuzzing against Symphony (live server only)

In scope for the live-at-exchange branch only (case 2) — this flow doesn't change that payload shape, so fuzzing here is really about response handling, not request construction: a fixed, reviewed set of edge cases against the live `DELETE`/`PUT /orders` endpoints — a cancel on an order that was cancelled 1 second ago (double-cancel race), a modify with a boundary-value price/quantity — each run once, each on Firoz's minimum-size account, same bounded/reviewed-batch constraint as Flow 1 §13 and the Flow 8 GTT precedent.

## 14. Verification loop

unit (TC04, TC05, TC07, TC14) → property (fast-check, §6) → mutation (Stryker, §7) → static analysis (§8) → golden/snapshot (§9) → idempotency/replay (§10, once the guard is wired) → integration (TC01-TC03, TC06, TC08-TC13, TC15) → contract fuzzing against live Symphony (§13) → live (TC16-TC18, manual trigger only, TC17/TC18 blocked on Flow 2 for the third leg) → TLA+ model check (§11, once at design time) → manual Plannotator review.

Status: **nothing implemented yet** — this document is plan-only per the current instruction. All items above are "to build," not "built and pending."

## 15. Rollout

No feature flag needed beyond the existing `ENABLE_AMO=true`/`ENABLE_MARKET_CLOSE_CHECK` gates this flow's branch only activates inside — a client that never sends `requestUuid` (old app version) gets exactly today's behavior on the `appOrderID` path, unchanged. No migration (no schema change, §3). The `requestUuid`-based cancel/modify is additive and optional; it becomes the only working path for cancelling a QUEUED order only once the app ships support for it (see §17 — not scoped here). Order of rollout: backend schema/contract change can ship independently and safely (nothing existing breaks), but it delivers no user-visible value until the app update in §17 ships — same "backend-ships-first, app catches up later" shape as Flow 1's `isAMO` gap.

## 16. Cache invalidation (grounding brief's explicit requirement)

The order-book cache is real and currently never invalidated: `orderbook:base:${istToday()}:${clientID}`, 30s TTL, written at `src/services/orderbookRead.service.ts:174` and read at `:181`, via `getCacheKey` (`:26`, currently a private, unexported const). Confirmed by grep: no `redisDel` call exists anywhere in `orderController.ts`, `order.repositories.ts`, or `orderbookRead.service.ts` today — a cancel/modify leaves a stale orderbook visible to the user for up to 30 seconds.

Design: export `getCacheKey` (or wrap it as `invalidateOrderbookBaseCache(clientID): Promise<void>` calling the already-existing `redisDel` from `src/utils/redis.ts:200`), call it from **both** branches of `cancelOrder`/`modifyOrder` — the DB-only QUEUED path and the real-Symphony-call path — on success only, fire-and-forget (`.catch()` logged, not awaited on the response path), matching this codebase's existing fire-and-forget convention for side effects (`orderController.ts:1044-1046`, `:1122-1130`). Separately, `getOrderBook`'s *other*, differently-keyed cache (`orderbook:${clientID}:${userID}`, `orderController.ts:1233`, 5s TTL) belongs to a controller method that isn't wired to any route today (`getOrders`, not `getOrderBook`, is what `orderRoutes.ts:25,27` actually calls) — flagged so a future cleanup doesn't assume it needs the same invalidation; it currently has no live callers.

## 17. Frontend contract reality check

Checked the actual mobile app (`trackk_new`, `trading-stag` branch), same rigor as Flow 1 §17 — this is the real scope gap, not a hypothetical one.

**Cancel, as the app actually builds it** (`lib/features/order_book/presentation/providers/order_book_controller.dart:183-211`): `cancelOrder(OrderBookEntry order)` reads `order.appOrderId` (a nullable `String?`), and **if it's null or empty, returns `'Invalid order ID'` to the UI and never calls the network at all** (`:184-187`). `OrderBookEntry.appOrderId` is parsed straight from `json['AppOrderID']` (`lib/models/order_book_model.dart:143`), which for a QUEUED row sourced from `main`'s `/get-orderbook` is `null` (`order.repositories.ts:100`, `AppOrderID: row.app_order_id`). **A user looking at a QUEUED order in their orderbook today cannot even attempt to cancel it — the app itself blocks the tap before any request is built.**

**The identifier that could fix this already exists on the model but is wired wrong on the backend**: `OrderBookEntry.orderUniqueIdentifier` (`order_book_model.dart`, field present) is parsed from `json['OrderUniqueIdentifier']` — but `mapOrderRowToOrderbook` (`order.repositories.ts:128`) hardcodes this to `OrderUniqueIdentifier: ""` for every DB-sourced row, QUEUED or not. §1/§16's fix (populate it from `row.request_uuid`) is what makes a `requestUuid`-based cancel path actually reachable by the app's existing data model — no new field needs to be added to the Dart model, just populated correctly on the backend and read into the new cancel/modify call on the Flutter side.

**Modify, as the app actually builds it** (`lib/core/trading/data/order_payload_builder.dart:40-42`): `buildModifyBody` always sends `'appOrderID': request.appOrderId` — same structural gap, by construction, since it's the identical field.

**This is the real scope gap, same shape as Flow 1's §17 finding**: shipping this backend flow (the `requestUuid` contract, the DB-only branch, the cache invalidation) does not make cancelling a QUEUED order usable by any real user. Two app-side changes are needed and are **not scoped or estimated in this backend-only plan**:
1. `OrderBookController.cancelOrder` must fall back to `order.orderUniqueIdentifier` when `appOrderId` is null/empty, and `OrderEntryRepository`/`OrderPayloadBuilder` need a `requestUuid` parameter threaded through to `buildCancelParams`/`buildModifyBody`.
2. The app must recognize the new `200 ORDER_CANCELLED_QUEUED`/`ORDER_MODIFIED_QUEUED` response shapes — today's `order_response_parser.dart` only looks for `AppOrderID` on success (`:58`, "Order accepted without an AppOrderID" is currently treated as a format error), so a QUEUED-row cancel success, which has no `AppOrderID` to report, would need its own parse branch.

Gating mechanism for this app update: the same `ForceUpdateConfig`/`minBuild` mechanism Flow 1 §18 already found and documented (`lib/features/force_update/models/force_update_config.dart`) — reused here, not redesigned.

## 18. Example request/response

**Cancel a QUEUED row (new path):**
```bash
curl -X DELETE "https://stag-api.trackk.in/api/v1/order/cancel-order?clientID=TF30117&requestUuid=TKK-abc123" \
  -H "Authorization: Bearer <jwt>"
```
```json
{
  "payload": { "requestUuid": "TKK-abc123", "message": "Order cancelled" },
  "code": "ORDER_CANCELLED_QUEUED",
  "success": true,
  "message": "Your queued after-market order has been cancelled and will not be sent to the exchange."
}
```
HTTP `200`.

**Cancel a live order (unchanged from today):**
```bash
curl -X DELETE "https://stag-api.trackk.in/api/v1/order/cancel-order?clientID=TF30117&appOrderID=1100000012345678" \
  -H "Authorization: Bearer <jwt>"
```
Response unchanged — existing Symphony pass-through, HTTP `200`.

**Cancel a terminal order (new, rejected before any Symphony call):**
```bash
curl -X DELETE "https://stag-api.trackk.in/api/v1/order/cancel-order?clientID=TF30117&appOrderID=1100000012345678" \
  -H "Authorization: Bearer <jwt>"
```
```json
{ "payload": null, "code": "ORDER_ALREADY_TERMINAL", "success": false, "message": "This order has already been filled, cancelled or rejected." }
```
HTTP `400`.

**Modify a QUEUED row (new path):**
```bash
curl -X PUT https://stag-api.trackk.in/api/v1/order/modify-order \
  -H "Authorization: Bearer <jwt>" -H "Content-Type: application/json" \
  -d '{
    "clientID": "TF30117",
    "requestUuid": "TKK-abc123",
    "modifiedProductType": "CNC",
    "modifiedOrderType": "LIMIT",
    "modifiedOrderQuantity": 2,
    "modifiedDisclosedQuantity": 0,
    "modifiedLimitPrice": 1410,
    "modifiedStopPrice": 0,
    "modifiedTimeInForce": "DAY"
  }'
```
```json
{ "payload": { "message": "Order modified successfully", "requestUuid": "TKK-abc123" }, "code": "ORDER_MODIFIED_QUEUED", "success": true }
```
HTTP `200`.

## 19. Database verification needed

Before trusting the QUEUED-row cancel path is safe to ship, confirm the assumption that a QUEUED row's `app_order_id` is reliably `null` (not, say, backfilled by some other path this flow's author hasn't found) — a read-only, aggregate query for a human to run:

```sql
SELECT COUNT(*) AS queued_with_app_order_id
FROM tk_orders
WHERE order_status = 'QUEUED' AND app_order_id IS NOT NULL;
```

Expected `0`, matching `createQueuedAmoOrder`'s explicit `app_order_id: null` (`order.repositories.ts:641`). If not zero, the `.xor()` contract design in §2 needs to allow both identifiers on a QUEUED row rather than assuming they're mutually exclusive in practice, not just by current code path.

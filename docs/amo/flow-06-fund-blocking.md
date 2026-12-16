# Flow 6: Fund-blocking

Links back to: Solution Doc §6 (https://trackkapp.atlassian.net/wiki/spaces/~/pages/44630027)

Jira: ENG-855 (story, under epic ENG-846). Depends on Flow 1 (ENG-847) — this flow hooks into `createQueuedAmoOrder`'s call site, so it branches from wherever Flow 1 lands (`ENG-847-amo-flow-1-session-resolution` today, `main` once merged).

**Plan only — no code written, edited, or proposed for commit in this document**, per instruction.

## 0. Validation pass (round 2) — PRD + Figma reconciliation

Re-reviewed against the product PRD (Confluence 39944193) and the "Dev Ready — App Revamp 2026" Figma file (node 40746:4831, status `READY_FOR_DEV`), both fetched and read directly this round, not assumed.

**The PRD's literal wording ("funds/holdings are blocked at placement and the wallet balance is updated to reflect the blocked amount") initially reads as a hard ledger-level fund hold — in direct conflict with this flow's non-blocking design.** The Figma dev-ready mockups resolve this: a designer annotation on the balance-insufficient flow states explicitly, *"With the current tech constraints, since the wallet balance cannot be deducted..."* — i.e. product has already accepted, at the dev-ready design stage, that a true ledger hold is not buildable today (confirmed independently in §16 below: no reserve/hold/debit endpoint exists anywhere in Trackk Payments). So this flow's core decision — compute-and-warn, don't reserve — is the *correct*, already-product-approved interpretation of the PRD line, not a deviation from it. No redesign of the core mechanism is needed. What Figma's mockups show that this flow is currently missing is below.

**Gap 1 — this flow only answers "is this order affordable," not "what can I still afford" (missing cumulative Available Balance display).** Figma's wallet screen shows a derived `Available Balance` line (`Frame 2147224343`) distinct from raw balance, plus an explicit "Held for an order" breakdown row (`Frame 2147224321`) and copy like *"You have 2 scheduled orders that need ₹1,500 in your wallet"* (`Frame 2147223584`) — i.e. the wallet/profile screen itself, not just the order-entry response, needs to show balance minus the sum of all this client's currently-`QUEUED` AMO orders' `estimated_fund_requirement`. This flow currently only exposes the sum as an internal comparison input (`otherQueuedRequired` in the `fundCheck` object, §2) — it has no read endpoint for the wallet screen to pull the same number. **Fix**: add to §2 a new read path (most likely an additive field on whatever endpoint already serves `userService.getBalance` to the wallet/profile screen) exposing `{ availableBalance, heldForOrders }` using the exact same `otherQueuedRequired`-style query this flow already builds (§1) — reusing the calculation, not duplicating it, just adding a second consumer.

**Gap 2 — release-time hard rejection isn't modeled by this flow, and needs an explicit cross-reference to Flow 2.** Figma has a distinct, separate designed state from the placement-time soft nudge: an order-book rejection card reading *"The order is rejected due to an insufficient balance in your wallet."* (`Frame 2147224631`, found twice in the file, under both a "Cancelling an open order" and a dedicated rejected-order slide) — this is the PRD §5/§9 "re-checked at release time... rejected with a clear reason" behavior, and it is **Flow 2's scheduler**, not this flow, that would actually produce it. Flow 2's own open-questions list (§20 there) already flags that its retry-tolerance classifier hasn't confirmed how Symphony actually signals insufficient-funds-at-release (HTTP status vs. body code) — **this flow should cross-reference that open item explicitly**, since the two are the same product requirement seen from opposite ends (this flow: soft warn at placement; Flow 2: hard reject at release), and whoever resolves Flow 2's classifier question should reuse this flow's `estimated_fund_requirement` as the basis for whatever release-time check it ends up doing, rather than re-deriving it.

**Nit — deposit-availability lag is a relevant, not-breaking, timing nuance.** Figma copy (`Frame 2147225546`, `Row`) confirms money deposited between 11 PM and 8 AM shows in the wallet only after 8:15 AM the next trading day. Since release happens ~09:00-09:15 (PRD §6), an overnight top-up intended to cover a scheduled order is visible in time for the release-time balance check as long as it posts before 8:15 AM — this doesn't break anything in this flow's design, just worth stating so a reader doesn't wonder whether the two timings are in tension.

## 1. Scope

Flow 1 (`src/controllers/orderController.ts:603-613`, `src/repositories/order.repositories.ts:608-666`) queues an AMO order with zero fund check — `createQueuedAmoOrder` does a DB insert into `tk_orders`/`tk_orders_logs` and nothing else, confirmed on both `main` (lines above) and STG (`src/repositories/order.repositories.ts:658-733`, `src/controllers/orderController.ts:125-141` — `tryQueueAmoOrder` only calls `createQueuedAmoOrder`, no balance/margin call anywhere in that function). A regular (non-AMO) order gets its margin check for free because the live-submission branch of `makeOrderEntry` calls Symphony synchronously, which rejects on the spot — the AMO_BATCH_GAP branch skips that call entirely.

This flow adds a **non-blocking, informational fund-shortfall nudge** at queue time: estimate this order's cost, compare against current wallet balance minus this client's other still-QUEUED AMO orders' estimated cost, and surface a warning in the existing `202 AMO_ORDER_QUEUED` response if it looks short. It never blocks the queue write and never rejects the order — the real check still only happens when Symphony sees the order (at scheduler release, Flow 2/9, not yet built).

Touched functions:
- `src/controllers/orderController.ts:603-613` (`makeOrderEntry`, `queueAsAmo` branch) — add the fund-check call between the `createQueuedAmoOrder` await (line 606) and the response (line 612), parallel to the insert where possible, never blocking it.
- `src/repositories/order.repositories.ts:608-666` (`createQueuedAmoOrder`) — additive field on the insert payload (see §3) to persist this order's own estimated cost at queue time, so later queue requests from the same client can sum it without re-calling Symphony per sibling order.
- New: a small fund-check module (service-level, not a new repository file — this is read + compare, not new persistence beyond §3) that:
  - builds the same `/orders/margindetails` POST body `src/services/amountFirstQuantity.service.ts:79-94` already builds, but from the **real order's own fields** (`exchangeSegment`, `exchangeInstrumentID`, `productType`, `orderType`, `orderSide`, `orderQuantity`, `limitPrice`, `stopPrice`) instead of `fetchMarginDetails`'s hardcoded `productType:'CNC'`/`orderType:'MARKET'`/`orderSide:'BUY'` (that function is amount-first-specific — a CNC market BUY sizing helper — and isn't safe to call as-is for an arbitrary AMO SELL/MIS/LIMIT order)
  - reuses the exported, generic `parseMarginDetails(result)` (`src/utils/amountFirstQuantity.ts:264-269`) unchanged to parse the response — no new parsing logic
  - calls `userService.getBalance(userId)` (`src/services/user.services.ts:5-17`) for wallet balance, the function the grounding brief calls "getWalletBalance" — **no literal `getWalletBalance` exists anywhere in this repo** (`main`, `STG`, or any worktree — grepped exhaustively); the real, already-used function is `userService.getBalance`, which takes the **app `userId`** (it resolves `clientID` internally via `getClientID`, `src/repositories/user.repositories.ts:17-32`), not the broker `clientID` directly. This exact call + field (`BalanceList[0].limitObject.RMSSubLimits.netMarginAvailable`) is already used for an identical balance-vs-requested-amount comparison in `src/services/payout.service.ts:28-32` (withdrawal sufficiency check) — same pattern, different direction.
- New repository query: sum of `estimated_fund_requirement` (§3) across this client's other `QUEUED`, `is_amo=1` rows.

**Scoping decision, not in the brief verbatim — stating it explicitly**: "this user's other still-QUEUED AMO orders" is scoped by `client_id` (the broker trading account), not `user_id` (the app account). Today the two are always equal (`trustedOrderRequest.userID = orderRequest.clientID`, `orderController.ts:599`, and `userID`/`clientID` schema fields are hard-validated equal in Flow 1 — `src/contracts/order.contract.ts`), so this makes no observable difference yet. It matters if a user ever has multiple trading accounts (`clientID`s): wallet/margin balance is attached to a `clientID`, not a `userId`, so scoping the "other queued" sum by `clientID` is the one that stays correct if that assumption ever changes. Called out the same way Flow 1's doc calls out its `userID`-vs-`clientID` decision (§2 there).

**Out of scope, explicitly not this flow**: a real fund reservation/hold (would need a new Trackk Payments hold/reserve/debit API — confirmed not to exist, see §16); resolving which QUEUED order wins when several don't all fit at release time (ENG-810, open, see §17); the scheduler itself (Flow 2/9).

## 2. API Contract

**No request contract change.** Still `MakeOrderEntryRequest` (`src/contracts/order.contract.ts:5-19`), still validated by `MakeOrderEntrySchema` — this flow adds no new client-supplied field.

**Response: additive to Flow 1's `202 AMO_ORDER_QUEUED` response** (`src/controllers/orderController.ts:612`, documented in Flow 1's doc §20 — corrected shape, outer wrapper key is `data`, not `payload` (`api-contract-changes.md` §1, confirmed against `api-response.ts`): `{ data: { result: {AppOrderID: null, OrderStatus: "AMO_ORDER_QUEUED"}, instrumentType, requestUuid }, code: "AMO_ORDER_QUEUED", success: true, message: "..." }`). New optional field on `data`, sibling of `result`/`requestUuid`, nothing else in the existing shape changes:

```ts
interface AmoFundCheckWarning {
  status: "SUFFICIENT" | "LIKELY_INSUFFICIENT" | "UNKNOWN";
  estimatedRequired: number | null;   // this order's own margindetails MarginRequired estimate; null if the margindetails call failed
  otherQueuedRequired: number;        // sum of this client's other QUEUED is_amo=1 orders' stored estimate; 0 if none or all unknown
  available: number | null;          // netMarginAvailable from userService.getBalance; null if that call failed
  shortfall: number;                 // max(0, estimatedRequired + otherQueuedRequired - available); 0 whenever status !== "LIKELY_INSUFFICIENT"
  message: string | null;            // human-readable nudge text, null when status is "SUFFICIENT" or "UNKNOWN"
}

interface AmoOrderQueuedPayload {
  result: { AppOrderID: string | null; OrderStatus: string }; // unchanged shape, Flow 1
  instrumentType: string;            // unchanged, Flow 1
  requestUuid: string;               // unchanged, Flow 1
  fundCheck?: AmoFundCheckWarning;   // new, optional — present whenever the AMO fund-check flag is on (see §15), regardless of status; entirely absent when the flag is off, so an old/unaware client sees exactly Flow 1's shape
}
```

Field naming mirrors the **existing frontend pattern** rather than inventing new vocabulary: `trackk_new`'s `MarginResult` sealed class (`lib/core/trading/results/margin_result.dart`) already has `MarginInsufficient(available, shortfall)` / `MarginUnavailable`, consumed by `TicketOrderFlow.hasInsufficientFunds`/`fundsShortfall` (`lib/core/trading/services/ticket_order_flow.dart:63-74`) for regular-order margin previews. `available`/`shortfall` here are the same words for the same concepts, so the app's existing `MarginResult`-adjacent UI (the "Required/Add Money" row pattern in `lib/features/order_ladder/widgets/bottom_bar.dart:210-375`) is a plausible reuse target for whoever builds the app side — not proposed or scoped here, flagged as a found reuse opportunity only.

**Never blocks**: `status: "UNKNOWN"` (either the margindetails call or the balance call failed, or both) still returns `202 AMO_ORDER_QUEUED` with the order queued exactly as Flow 1 does today — the fund-check module's own errors are caught and degrade to `UNKNOWN`, same defensive pattern `fetchMarginDetails` already uses for the amount-first flow (`amountFirstQuantity.service.ts:96-99`, catch → `{marginRequired: null, marginAvailable: null}` rather than failing the request).

Error variants: **none new.** This flow adds no new rejection path — the whole point is it's additive-only on top of the existing `202`. If the fund-check calls both fail, the response is still `202` with `fundCheck.status: "UNKNOWN"`.

## 3. State/Data changes

One additive, nullable column on `tk_orders`: `estimated_fund_requirement DECIMAL(15,2) NULL`. Populated only by `createQueuedAmoOrder` going forward, at the same insert that writes the `QUEUED` row — this is this order's own `MarginRequired` estimate at queue time, stored so a *later* queue request's "sum of other QUEUED orders" doesn't need to re-call Symphony's margindetails once per sibling order (read, not recompute).

**Transitional note**: AMO orders queued *before* this flow ships have `estimated_fund_requirement = NULL`. The "other queued" sum query (§1) must `COALESCE(..., 0)` these — meaning any already-QUEUED order from before this flow's rollout contributes `0` to the double-counting comparison until it clears (release or cancel). This is a real, temporary undercount on rollout day only, self-resolving within one AMO_BATCH_GAP → release cycle, not something to backfill (there's nothing to backfill it *from* — the old rows were never costed).

No change to `tk_orders_logs` schema; `estimated_fund_requirement` is not mirrored into the log row (the log already freezes `raw_payload`, which is sufficient provenance — this is a derived, re-computable figure, not an audit fact).

## 4. Test Cases

| ID | Scenario | Input | Expected | Type |
|---|---|---|---|---|
| TC01 | Sufficient funds, no other queued orders | `estimatedRequired=5000`, `available=20000`, `otherQueuedRequired=0` | `status:"SUFFICIENT"`, `shortfall:0` | unit |
| TC02 | Insufficient on this order alone | `estimatedRequired=25000`, `available=20000`, `otherQueuedRequired=0` | `status:"LIKELY_INSUFFICIENT"`, `shortfall:5000` | unit |
| TC03 | Sufficient alone, insufficient once other QUEUED orders are added (the double-counting case the parent doc calls out) | `estimatedRequired=12000`, `otherQueuedRequired=10000`, `available=20000` | `status:"LIKELY_INSUFFICIENT"`, `shortfall:2000` | unit |
| TC04 | Exact boundary — cost equals balance | `estimatedRequired + otherQueuedRequired == available` | `status:"SUFFICIENT"`, `shortfall:0` (not short — `<=`, not `<`) | unit |
| TC05 | margindetails call fails | Symphony error/timeout on margindetails | `status:"UNKNOWN"`, `estimatedRequired:null`, order still queues, `202` returned | unit + integration |
| TC06 | `getBalance` call fails | Symphony `/user/balance` error | `status:"UNKNOWN"`, `available:null`, order still queues, `202` returned | unit + integration |
| TC07 | Both calls fail | both error | `status:"UNKNOWN"`, `shortfall:0`, order still queues | unit |
| TC08 | No other QUEUED AMO orders for this client | only this order QUEUED | `otherQueuedRequired:0` | unit (repository) |
| TC09 | Other QUEUED AMO orders exist, scoped correctly | 2 QUEUED orders for client A, 1 for client B | client A's sum excludes client B's order | unit (repository) |
| TC10 | Sum excludes non-QUEUED rows | one `QUEUED`, one `PLACED`, one `CANCELLED` AMO row for same client | sum includes only the `QUEUED` row | unit (repository) |
| TC11 | Sum excludes non-AMO rows | a regular (non-AMO) `PLACED` order exists for this client | excluded, since it was never queued and already went through the inline Symphony check | unit (repository) |
| TC12 | Pre-flow QUEUED rows have `NULL` estimate | a `QUEUED` AMO row from before this flow shipped | contributes `0` via `COALESCE`, not an error | unit (repository) |
| TC13 | Known limitation — false negative (not a bug, documented) | balance sufficient at queue time, user withdraws funds same night before release | queue-time response is `"SUFFICIENT"`; the real Symphony rejection only happens at release — this flow does not and cannot catch it | unit (documents the property, doesn't "fix" it) |
| TC14 | Known limitation — double counting both ways not reserved (not a bug, documented) | two orders, each individually affordable, not both together, queued back-to-back | **both** show `"SUFFICIENT"` or borderline-fine at their own queue time if queued in parallel/near-simultaneously before either's `estimated_fund_requirement` is visible to the other's sum query — only one can actually fill at release; this is the accepted non-reserving property, asserted explicitly, not treated as a race to fix | unit/property |
| TC15 | Controller: queue succeeds even when fund-check throws unexpectedly | fund-check module throws (not just a caught Symphony error) | order still queues (`createQueuedAmoOrder` and the response are not inside the same try/catch as the fund-check), `fundCheck` omitted or `UNKNOWN`, no `5xx` | integration |
| TC16 | Controller: response shape, flag on | queue during `AMO_BATCH_GAP`, feature flag on | `202`, `data.fundCheck` present with one of the three `status` values | integration |
| TC17 | Controller: response shape, flag off | same request, flag off | `202`, `data` is exactly Flow 1's `{requestUuid}` shape — `fundCheck` key absent, not `undefined`-valued | integration |
| TC18 | `userService.getBalance` called with `userId`, not `clientID` | queue request where `userID`/`clientID` happen to differ in a test double | fund-check calls `getBalance(tokenUserId)` — the app user id — not `trustedOrderRequest.clientID` | unit (regression test for the subtle argument-order bug this flow is prone to — `getBalance` resolves `clientID` internally, passing a `clientID` in by mistake would silently look up the wrong/no user) |
| TC19 | Live: queue a minimum-size AMO order during a real `AMO_BATCH_GAP`, Firoz's account | 1-share order | `fundCheck.status` reflects the account's real current balance | live — not yet run |

## 5. Test Files

- `src/tests/amoFundCheck.test.ts` (new) — pure calculator (`status`/`shortfall` derivation) — TC01-TC04, TC13-TC14
- `src/tests/amoFundCheck.repository.test.ts` (new) — the "sum of other QUEUED" query — TC08-TC12
- `src/tests/marketCutoffControllers.test.ts` (extended — already modified on this branch for Flow 1) — TC15-TC17
- Still needed: TC05-TC07 (Symphony/balance failure injection), TC18 (argument-identity regression guard), TC19 (live)

Coverage gate: 99% lines/branches on the new fund-check module, the `createQueuedAmoOrder` diff, and the new repository query — scoped to this flow's diff, not repo-wide.

## 6. Property tests — fast-check

The calculator is the clean candidate: `computeFundCheckWarning(estimatedRequired: number|null, otherQueuedRequired: number, available: number|null): AmoFundCheckWarning`, a pure function of three numbers/nulls.

Properties:
- `shortfall` is always `>= 0`.
- `status === "SUFFICIENT"` iff both inputs are known and `estimatedRequired + otherQueuedRequired <= available`.
- `status === "UNKNOWN"` iff `estimatedRequired === null || available === null`.
- Monotonic: increasing `otherQueuedRequired` (holding the rest fixed) never flips `"LIKELY_INSUFFICIENT"` back to `"SUFFICIENT"`, and never decreases `shortfall`.
- `otherQueuedRequired` generated from a list of QUEUED-row estimates including `null` entries (pre-flow rows, TC12) — property: nulls contribute `0`, never `NaN`/throw.

No other pure-logic function in this flow qualifies (the Symphony call and the repository query are I/O, not candidates for fast-check per this template's own scoping rule).

## 7. Mutation testing — Stryker

Scope to the new calculator module and the repository query's `WHERE` clause (`order_status = 'QUEUED' AND is_amo = 1 AND client_id = ?`). Target 80%, same threshold as Flow 1. Must explicitly cover the boundary in TC04 (`<=` vs `<` on the shortfall comparison) and the `COALESCE(..., 0)` null-handling in TC12 — exactly the off-by-one and null-swallowing mutations Stryker catches that line coverage alone wouldn't.

## 8. Static analysis beyond lint

- `typescript-best-practices` skill rules applied to every touched file (per Flow 1's §8 precedent, not assumed from a clean `tsc --noEmit`).
- No `any` on the new fund-check module's signature or the extended `createQueuedAmoOrder` payload type — Flow 1 already tightened `createQueuedAmoOrder`'s signature from `any` to `MakeOrderEntryRequest & {...}`; this flow's additive field must not regress that.
- `ts-prune` — no new dead exports expected (the new module's one entry point is called from the controller).
- `madge --circular` — check the new fund-check module doesn't create a cycle between `order.repositories.ts` and whatever it imports from (`amountFirstQuantity.ts`'s `parseMarginDetails` is a leaf util, safe; importing from `amountFirstQuantity.service.ts` itself would not be, since that file is amount-first-specific and shouldn't depend back on order-queueing code).
- `depcheck` — N/A, no new dependency.

## 9. Golden/snapshot tests on Symphony payloads

Freeze the exact `margindetails` request body this flow sends for an AMO fund-check estimate — same shape class as `amountFirstQuantity.service.ts:79-94`'s body, but built from the real order's `productType`/`orderType`/`orderSide`/`quantity`/`price` instead of the hardcoded CNC-market-BUY values. Any future drift (a field rename, a new required field) should show as a deliberate snapshot diff in review, not silent breakage — same rationale Flow 1's doc gives for its own Symphony-payload snapshot (§9 there, re: "the GTT field-gap").

## 10. Idempotency / replay tests

This flow **inherits** Flow 1's open idempotency gap (`request_uuid` has no dedupe check before insert — Flow 1's doc §10) rather than introducing a new one: a client retry during `AMO_BATCH_GAP` still creates a second `QUEUED` row today, and with this flow shipped, that duplicate row's own `estimated_fund_requirement` would also count toward *other* queue requests' "other QUEUED" sum — a second-order amplification of the same un-deduped gap, not a new bug this flow causes. Flagged here, not fixed here; the fix (Flow 1's proposed `idempotencyKey`, §10 there) resolves this flow's amplification for free once built.

The fund-check computation itself is read-only and side-effect-free (no write except the one `estimated_fund_requirement` value at insert, which is per-row and not replay-sensitive on its own). No new replay test needed beyond what Flow 1 already needs to build.

## 11. TLA+ model

N/A for this flow, same reasoning as Flow 1's §11: no concurrent state machine here. The fund-check is a pure read-then-compare at a single request's queue time — it does not reserve, lock, or hold anything (that's explicitly the point — see §1's "out of scope"), so there's no state transition to model. (TLA+ stays reserved for flows 2/3/9's scheduler/queue state machine, per the template.)

## 12. Live verification script

Same constraint as Flow 1's §12 — no sandbox, live server only:
- Use Firoz's test account, minimum size (1 share / smallest lot).
- Queue during an actual `AMO_BATCH_GAP` window (15:30-15:40ish IST, per Flow 1's corrected timings table — or 15:26-15:30 if the still-open `AMO_START_TIME` correction from Flow 1 lands first).
- Inspect the `202` response's `data.fundCheck` for a plausible `status`/`available`/`estimatedRequired`, cross-checked against the account's known real balance.
- Cancel the resulting `QUEUED` row immediately after inspection (same pattern as Flow 1's TC18 and the Flow 8 GTT live test).
- Reuses Flow 1's `scripts/get-test-token.ts --phone <n>` token-gen design (§12 there) — no new auth tooling needed for this flow.

## 13. Contract fuzzing against Symphony (live server only)

In scope here, same reasoning as Flow 1's §13 (corrected there to note `makeOrderEntry`'s live branch already calls Symphony synchronously): this flow adds a **second** live Symphony call (margindetails) to the batch-gap branch, which didn't call Symphony at all before. Fuzzing plan: a fixed, reviewed set of edge-case `margindetails` payloads for the AMO case specifically — zero-quantity boundary (already rejected by existing `orderQuantity` positive validation, so not reachable, confirm this explicitly rather than assume), a suspended instrument, an instrument with no margin data available — each run once at minimum size, immediately cancelled/reversed. Not continuous/automated; re-run only if Symphony's margindetails contract is suspected to have changed.

## 14. Verification loop

unit (TC01-TC04, TC08-TC14, TC18) → property (fast-check, §6) → mutation (Stryker, §7) → static analysis (§8) → golden/snapshot (§9) → idempotency/replay (§10, inherits Flow 1's pending item) → integration (TC05-TC07, TC15-TC17) → contract fuzzing (§13) → live (TC19, manual trigger only) → manual Plannotator review.

Status: **nothing built yet** — this document is the plan only, no code has been written for this flow.

## 15. Rollout

**Flag**: gate this flow behind its own flag (e.g. `ENABLE_AMO_FUND_CHECK`), independent of `ENABLE_AMO`/`ENABLE_MARKET_CLOSE_CHECK` — because it adds a second live Symphony call (margindetails) to a code path that previously made none, a kill switch separate from AMO queueing itself means a margindetails outage/slowdown can be turned off without turning off AMO queueing entirely. When off: `data` is exactly Flow 1's shape (`fundCheck` key absent — see TC17), zero behavior change from what ships with Flow 1 alone.

**Migration**: additive nullable column only (§3) — no backfill, no data migration, existing rows unaffected (see §3's transitional-undercount note, which self-resolves).

**Backward-compat window**: indefinite — `fundCheck` is optional and additive forever, not a field scheduled to become required (unlike Flow 1's proposed `idempotencyKey`, §10 there, which has a planned required-after-app-version path). An old app version that doesn't know about `fundCheck` simply never looks at it.

## 16. Trackk Payments — confirmed read-only (per grounding brief, verified directly)

`trackkPayments.service.ts` (present in the `ENG-723` worktree at `.claude/worktrees/ENG-723-mixpanel-s2s-order-rejected-cancelled/src/services/trackkPayments.service.ts`, not yet on `main`) exposes exactly two methods: `listTransactions` (line 17-26) and `getTransaction` (line 28-35) — both reads against `/payment/v1/transactions` and `/payment/v1/transactions/detail`. No hold, reserve, debit, or any mutating endpoint exists anywhere in this file or in its contract (`src/contracts/trackkPayments.contract.ts`, referenced by the same file's imports — `TrackkTransaction`/`TrackkTransactionDetail`/`TrackkTransactionList`/`TrackkTransactionRequest`/`TrackkTransactionsRequest`, all transaction-history shapes). `src/contracts/payout.contract.ts` (on `main`) likewise only has `WithdrawRequestContract`/`PayoutListRequestContract`/`TransactionDetailRequestContract`/`TransactionStatusRequestContract` — nothing reservation-shaped. This directly confirms the parent doc's claim: a real fund reservation needs a new API on the Payments side that does not exist today, and building it is explicitly out of scope for this flow (parent doc: "stays a follow-up proposal to the Payments team once AMO's real usage pattern... is known"). Not proposed, scoped, or estimated here.

## 17. Open question — not resolved by this flow

**Fund-shortfall release priority** (FIFO vs. largest-first vs. something else, when the scheduler processes several `QUEUED` orders at window start and only some fit the now-current balance): flagged on **ENG-810** as undecided, per the parent doc. This flow's warning is purely informational at queue time and does not resolve, imply, or hint at an ordering — it cannot, since it's computed once per queue request and never re-evaluated against sibling orders after that. **This is a product decision for the scheduler flow (Flow 2/9), not an engineering call this document makes.**

## 18. Example request/response

**Queue an AMO order with the fund-check flag on, funds look short (e.g. 15:35 IST, during `AMO_BATCH_GAP`):**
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
    "orderQuantity": 50,
    "limitPrice": 1400,
    "stopPrice": 0,
    "isAMO": true
  }'
```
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
      "message": "This order plus your other queued after-market orders may exceed your available balance by about ₹25,000. We'll still try to place it — this isn't a guarantee either way."
    }
  },
  "code": "AMO_ORDER_QUEUED",
  "success": true,
  "message": "Your after-market order has been queued and will be sent to the exchange when the broker resumes storing AMOs."
}
```
HTTP `202`. Order is queued regardless of `status`. **Shape corrected per frontend review (`api-contract-changes.md`):** `data.result` keeps the same `{AppOrderID, OrderStatus}` fields the app already parses (`AppOrderID:null` for a queued order), `requestUuid`/`fundCheck` are additive siblings — not a replacement wrapper.

**Same request, funds look sufficient:**
```json
{
  "data": {
    "result": { "AppOrderID": null, "OrderStatus": "AMO_ORDER_QUEUED" },
    "instrumentType": "NSECM",
    "requestUuid": "TKK-d4e5f6",
    "fundCheck": { "status": "SUFFICIENT", "estimatedRequired": 70000, "otherQueuedRequired": 0, "available": 90000, "shortfall": 0, "message": null }
  },
  "code": "AMO_ORDER_QUEUED",
  "success": true,
  "message": "Your after-market order has been queued and will be sent to the exchange when the broker resumes storing AMOs."
}
```
HTTP `202`.

**Same request, fund-check flag off (Flow 1 behavior, unchanged):**
```json
{ "data": { "result": { "AppOrderID": null, "OrderStatus": "AMO_ORDER_QUEUED" }, "instrumentType": "NSECM", "requestUuid": "TKK-g7h8i9" }, "code": "AMO_ORDER_QUEUED", "success": true, "message": "Your after-market order has been queued and will be sent to the exchange when the broker resumes storing AMOs." }
```
HTTP `202`. `fundCheck` key is entirely absent (not `null`) when the flag is off.

**Wallet / Available Balance read — `GET /api/v1/user/getBalance`, the endpoint `userService.getBalance` serves (§0 Gap 1), with this flow's additive fields:**

**Correction (per `api-contract-changes.md` §6, 2026-12-16 correction pass — confirmed against `userController.ts:20-23` → `user.services.ts:5-16`): there is no top-level `{balance}` field anywhere in this response.** `getBalance` passes `response.data?.result` from the broker straight through; `apiResponse.result` just wraps that raw Symphony structure in `data`. The field the app reads today as "balance" is `data.BalanceList[].limitObject.RMSSubLimits.netMarginAvailable`. The diff below was wrong in the previous version of this doc (it invented a top-level `balance` key that doesn't exist) — fixed to match the real shape, with `availableBalance`/`heldForOrders` as new siblings inside `RMSSubLimits`:

```bash
curl https://api.trackk.in/api/v1/user/getBalance \
  -H "Authorization: Bearer <jwt>"
```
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

`availableBalance`/`heldForOrders` reuse the same `otherQueuedRequired`-style query this flow already builds for `fundCheck` (§0 Gap 1) — not a new calculation, a second consumer of it.

**Open, not resolved by this flow (same as `api-contract-changes.md` §6): the exact placement of `availableBalance`/`heldForOrders` inside `RMSSubLimits` (vs. elsewhere in the structure) is a guess, not confirmed against real code or a backend implementation — needs sign-off before this flow builds against it.**

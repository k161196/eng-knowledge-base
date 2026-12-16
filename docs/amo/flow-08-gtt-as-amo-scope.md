# Flow 8: GTT-as-AMO scope

Links back to: Solution Doc §8 (https://trackkapp.atlassian.net/wiki/spaces/~/pages/44630027)

Jira: ENG-857.

**Why this plan is short**: the parent doc's own conclusion is that "GTT-as-AMO" is architecturally a non-issue — GTT is a structurally separate product from this project's AMO engine (`tk_orders`/`amoOrderQueueScheduler`), and Symphony already tolerates our field gaps without failure (live-verified 2026-12-14). This plan confirms that re-reading the current code directly, narrows one claim the parent doc couldn't confirm, surfaces one new gap the parent doc didn't catch, and lays out the one real open action item plus the two still-open verifications. It is deliberately not a 10-subsystem plan like Flow 1.

## 1. Scope

**Confirmed disjoint from the AMO engine, by direct code read:**
- `src/controllers/gttOrderController.ts` (place/modify/cancel/get, all four handlers read in full) and `src/services/gttorder.services.ts` contain zero references to `checkMarketOpen`, `checkMarketOpenWithAmo`, `AMO_BATCH_GAP`, or `isAMO` (grep across all four GTT files returned nothing). GTT creation has no market-hours gate today, full stop.
- GTT data lives in `tk_gtt_orders` / `tk_gtt_order_logs` (written only by `handleGttOrderPostback`, `src/repositories/postbackRepository.ts:1183-1309`), never in `tk_orders`/`tk_orders_logs` (the AMO engine's tables). No `is_amo` column is read or written anywhere in the GTT path (confirmed by reading the full field list of both insert statements, `postbackRepository.ts:1187-1269`, and by a repo-wide grep for `is_amo`/`isAMO` scoped to GTT files — no hits).
- This flow's AMO engine (Flow 1-3's `tk_orders`/`amoOrderQueueScheduler`) is never invoked from any GTT file. No changes needed to make that true — it already is.

**Touched files (read, not edited — this is a plan-only pass):**
- `src/repositories/gttOrder.repositories.ts` — `gttOrder` (:10-28), `gttModifyOrder` (:30-48), `getGttOrder` (:50-66), `cancelGttOrder` (:68-84)
- `src/controllers/gttOrderController.ts` — all four handlers
- `src/contracts/gttorder-contract.ts`, `gttmodify-contract.ts`, `gttCancel.contract.ts` — Joi schemas
- `src/repositories/postbackRepository.ts:1183-1338` — `handleGttOrderPostback`, `handleGttRejectionPostback`
- `src/services/postbackService.ts:39-68`, `src/services/postbackQueueService.ts`, `src/workers/postbackWorker.ts` — postback routing for `gttorder`/`gttrejection` events, unchanged, confirmed wired correctly

**Out of scope, noticed in passing, not actioned here:** `cancelGttOrder` (`gttOrderController.ts:127`) has `assertClientOwnership` commented out, unlike the other three handlers. A separate security gap, unrelated to AMO — flagged for whoever owns that file next, not expanded on in this plan.

**Added per round-2 validation — blocking gap, not previously in scope.** PRD §9: "GTT: allow GTT AMOs on Equity Delivery only; block on Intraday." Nothing in this flow (or anywhere in the GTT place/modify contract) enforces this. Confirmed: `GttOrderSchema` (`gttorder-contract.ts:1-51`) has no `productType`/`product_type` field at all, `gttOrder.repositories.ts:10-28` never sends one to Symphony, and neither `tk_gtt_orders` nor `tk_gtt_order_logs` has a product-type column — by contrast, regular equity orders already carry exactly this field (`tk_orders.product_type`, `MIS | CNC | NRML`, `order.repositories.ts:1007`). TC01 (below) shows Symphony silently defaulting `productType→"CNC"` when omitted, which happens to satisfy "Delivery only" **today, by vendor-side accident, not by app-side validation** — if Symphony's default ever changes, or a GTT-MIS request reaches this path some other way, nothing here blocks it. This is a net-new validation this flow needs to design, not a confirmation of existing compliance: either (a) ask Symphony to add `productType` to the GTT place/postback payload so it can be validated, or (b) derive product type from the instrument/exchange-segment metadata the way equity order entry already does. TC01's "CNC by accident" result should be read as non-validating evidence, not proof of compliance.

**Gold & Silver scope cross-reference.** PRD §5 lists Gold & Silver order screens as in-scope for AMO generally; GTT itself has no Gold/Silver-specific concern (GTT is equity-only by product definition), so this is a non-issue for this flow specifically — noted only so a reader cross-checking PRD §5 coverage across all ten flows can confirm this one was considered, not silently skipped.

## 2. API Contract — field-gap re-verification

Re-derived directly from the current Joi schemas and repository call signatures (not copied from the parent doc's list).

**Place** (`POST /orders/gttorder`) — `gttOrder.repositories.ts:16`, validated by `GttOrderSchema` (`gttorder-contract.ts:14-50`):

| Field | In our request? | Source |
|---|---|---|
| clientID, exchangeSegment, exchangeInstrumentID, orderSide, orderQuantity, limitPrice, stopPrice, userID | Yes | repo call + Joi schema, both confirmed |
| productType | **No** | confirmed absent from both |
| orderType | **No** | confirmed absent from both |
| timeInForce | **No** | confirmed absent from both |
| disclosedQuantity | **No** | confirmed absent from both |
| orderUniqueIdentifier | **No** | confirmed absent from both |
| source (optional per spec) | **No** | confirmed absent |

Matches the parent doc's list exactly — independently re-verified, not just trusted.

**Modify** (`PUT /orders/gttorder`) — `gttOrder.repositories.ts:34-36`, validated by `GttModifyOrderSchema` (`gttmodify-contract.ts`):

| Field | In our request? |
|---|---|
| clientID, exchangeSegment, exchangeInstrumentID, userID, appOrderID, modifiedOrderQuantity, modifiedLimitPrice, modifiedStopPrice | Yes |
| orderSessionType | **No** |
| orderSide | **No** |
| orderCategoryType | **No** |

Matches the parent doc's list exactly.

**Cancel** (`DELETE /orders/gttorder`) — `gttOrder.repositories.ts:72-74`, query params `{clientID, exchangeSegment, exchangeInstrumentID, userID, appOrderID}`, validated by `GttCancelOrderSchema`. No spec gap noted by the parent doc for cancel, and none found here either.

**Controller-level note**: all three write-path Joi validations use `{abortEarly: false, allowUnknown: true}` (`gttOrderController.ts:42, 69, 121`) — a client could send extra fields today and they'd silently pass validation (though `gttOrder.repositories.ts` only forwards the explicit named fields to Symphony regardless, so an extra client field never reaches Symphony). Not a bug, just confirming where the field gap is and isn't enforced.

**No contract change proposed by this flow** — the recommendation (§16 below) is to add the missing fields deliberately with the Symphony integration owner's input, not to guess values ourselves.

## 3. State/Data changes

None proposed. Confirmed current state:
- `tk_gtt_orders` — upserted by `handleGttOrderPostback` (`postbackRepository.ts:1241-1245`, `onConflict('order_id').merge()`). Field list read directly off the insert object (:1187-1239): no `is_amo` column. (No migration file defining this table was found under `src/db/migrations` or `migrations/` in this repo — the column list here is grounded in what our own insert statement writes, not in a schema file, since none exists in this checkout.)
- `tk_gtt_order_logs` — plain insert, no conflict handling (:1247-1269). Includes `order_session_type: payload.OrderSessionType` (:1263) and `raw_payload: JSON.stringify(payload)` (:1266).
- `tk_gtt_rejection_logs` — separate table, written by `handleGttRejectionPostback` (:1311-1338), unrelated to AMO.

## 4. Test Cases

| ID | Scenario | Input | Expected | Type |
|---|---|---|---|---|
| TC01 | Place GTT, current (field-gap) request shape | our exact place payload, 1-share, TF30117 | Accepted (`s-gttOrderRequest-0001`), not rejected; Symphony defaults missing fields (`orderType→"Limit"`, `productType→"CNC"`, `timeInForce→"None"`, `disclosedQuantity→0`, `orderUniqueIdentifier→""`, `orderCategoryType→"NORMAL"`), `IsAMO:false`. **Caveat added round-2: the `productType→"CNC"` default happening to satisfy PRD §9's "Delivery only" rule is a vendor-side accident, not app-side validation — see the Delivery-only gap above. Do not read this result as proof the restriction is enforced.** | live — **already run**, 2026-12-14, Firoz sign-off |
| TC02 | Modify GTT, current (field-gap) request shape | our exact modify payload, price change only | Accepted (`s-modifygttOrder-0001`); omitted `OrderSide`/`OrderCategoryType` preserved from existing order, not defaulted/corrupted | live — **already run**, 2026-12-14 |
| TC03 | Cancel GTT, current request shape | our exact cancel query params | Accepted (`s-cancelgttOrder-0001`), `OrderStatus:"Cancelled"` on read-back | live — **already run**, 2026-12-14 |
| TC04 | **Place/modify/cancel GTT with market genuinely closed (outside market hours)** | same as TC01-03, run when the exchange is actually closed, not just during market hours as the prior run was | Same accept/default/preserve behavior as TC01-03 — this is the one still-open live gap the parent doc flags explicitly | live — **not yet run** |
| TC05 | **Replay/idempotency**: same `OrderID` gttorder postback delivered twice (SQS redelivery) | two identical postback payloads, same `OrderID` | `tk_gtt_orders` row upserted once (idempotent via `onConflict('order_id').merge()`) — confirmed by code read; `tk_gtt_order_logs` gets **two** rows (no conflict key on that insert) — this is a real, found gap, not hypothetical | integration — not yet written |
| TC06 | Postback payload carries `OrderSessionType` value corresponding to Symphony's AMO session type (OT=2 per the vendor's table) | mocked `handleGttOrderPostback` payload, `OrderSessionType: 2` | `order_session_type` persisted correctly on both `tk_gtt_orders` and `tk_gtt_order_logs` — regression guard for whenever TC04/the postback-shape question is finally confirmed live | unit — not yet written |
| TC07 | GTT placement proceeds with no market-hours gate | place request during a simulated closed/AMO_BATCH_GAP window | request reaches `gttOrderService.placeGttOrder` unblocked — confirms the "disjoint from AMO engine" finding stays true, guards against an accidental future coupling | unit — not yet written |

## 5. Test Files

No GTT test file exists today (`src/tests/*gtt*` — none found). To be created: `src/tests/gttOrder.test.ts` for TC05-TC07 (unit/integration); TC04 runs through whatever live-verification script already carried TC01-03 (none found checked into this repo — the 2026-12-14 run was evidently manual/ad hoc, not a committed script).

Coverage gate: 99% lines/branches, scoped to `gttOrder.repositories.ts`, `gttOrderController.ts`, `gttorder.services.ts`, and the GTT-specific blocks of `postbackRepository.ts` (lines 1183-1338) only — not the rest of that 1300+ line file.

## 6. Property tests — fast-check

**N/A for this flow.** Every function here is a thin pass-through (controller validates → service forwards → repository calls Symphony with a fixed field list) or a field-mapping object literal (`handleGttOrderPostback`'s `data` object). There's no our-side branching/state logic (queue math, retry/backoff, status transitions) to generate properties over — the actual behavior being characterized (default-filling, field preservation) happens entirely inside Symphony, which fast-check can't exercise.

## 7. Mutation testing — Stryker

Light scope, not skipped: the one piece of real logic in the GTT path is the field-mapping/parsing in `handleGttOrderPostback` (`toNumber`/`toBool` coercions, `|| null` fallbacks, the executed/rejected branch at :1277-1296). Scope Stryker to that function only. Threshold 70% (lower than the usual 80% — most of the file is straight-line field assignment with little branching to mutate meaningfully).

## 8. Static analysis beyond lint

- Apply the `typescript-best-practices` skill's rules to `gttOrder.repositories.ts`, `gttOrderController.ts`, `gttorder.services.ts` if/when these are ever touched (not touched by this plan-only pass).
- Note for later: all three repository functions and `handleGttOrderPostback`'s `payload: any` parameter are untyped (`any`) — a pre-existing gap, same category as the `tradingSymbol` gap Flow 1 found, not fixed here.
- `ts-prune` / `madge --circular` / `depcheck` — no changes proposed by this flow, so nothing new to check; skip.

## 9. Golden/snapshot tests on Symphony payloads

**Directly relevant — this is the mechanism that would have caught the field gap earlier**, per the template's own framing. Freeze the exact outgoing request bodies:
- Place: `{clientID, exchangeSegment, exchangeInstrumentID, orderSide, orderQuantity, limitPrice, stopPrice, userID}` (`gttOrder.repositories.ts:16`)
- Modify: `{clientID, exchangeSegment, exchangeInstrumentID, userID, appOrderID, modifiedOrderQuantity, modifiedLimitPrice, modifiedStopPrice}` (:36)
- Cancel: `{clientID, exchangeSegment, exchangeInstrumentID, userID, appOrderID}` (:74)

Any future change to these three shapes (an added or removed field) should show as a deliberate snapshot diff in review — including, notably, if/when the Symphony-integration-owner conversation (§16) results in the missing fields being added.

## 10. Idempotency / replay tests

**Gap confirmed real by this pass** (not in the parent doc — found while re-reading `postbackRepository.ts` for this plan): `tk_gtt_orders` is written with `onConflict('order_id').merge()` (:1241-1245), so a redelivered postback for the same `OrderID` is idempotent there. `tk_gtt_order_logs` (:1247-1269) is a plain insert with no conflict key — SQS's at-least-once delivery (confirmed by `postbackQueueService.ts`/`postbackWorker.ts` routing `gttorder` through a standard queue) means a redelivered `gttorder` postback will write a duplicate log row every time.

**Proposed fix, not implemented (plan-only)**: give `tk_gtt_order_logs` a natural dedupe key — e.g. `(order_id, status, last_update_datetime)` or a hash of `raw_payload`, checked before insert, mirroring the `onConflict` pattern `tk_gtt_orders` already uses. Severity is low (a duplicated audit-log row, not a corrupted order or a double-submission to Symphony — Symphony itself is never called from the postback path), so this is a documented gap with a cheap fix, not an urgent one.

TC05 is the test for this, once written.

## 11. TLA+ model

**N/A for this flow** — no concurrent state machine. GTT placement/modify/cancel are each single synchronous calls to Symphony; the postback handler is a single-row upsert plus a single log insert, not a multi-step state transition.

## 12. Live verification script

**The first open item from the parent doc, still open**: TC01-03 were run during market hours. The real AMO scenario for GTT — behavior when the market is actually closed — has never been tested. No committed script exists for the 2026-12-14 run (it reads as a manual/ad hoc session in the parent doc, not a checked-in runner). Proposed, not built: extend whatever live-verification script Flow 1 builds (`scripts/get-test-token.ts` + a runner hitting `prod-api.trackk.in` directly, Firoz's account, 1-share minimum) with GTT-specific place/modify/cancel calls, run once outside market hours, logged the same way (endpoint, payload, response) as the existing 2026-12-14 write-up.

## 13. Contract fuzzing against Symphony (live server only)

**Scoped down, not skipped**: the parent doc's live test (TC01-03) already is a bounded, reviewed fuzz of exactly the one edge case that matters here — "every mandatory field omitted at once" — and found it harmless. There's no additional edge-case matrix worth running against a live, no-sandbox server for a contract gap whose resolution is "tell Symphony's integration owner," not "find more gaps ourselves." The one remaining fuzz-relevant case is TC04 (same payload, market genuinely closed) — already covered in §12, not duplicated here.

## 14. Verification loop

unit (TC06-TC07) → mutation (Stryker, §7, light scope) → static analysis (§8) → golden/snapshot (§9) → idempotency/replay (TC05, §10) → live (TC04, §12, manual trigger only) → manual Plannotator review.

Status: nothing in this loop is built yet — this flow had no prior engineering work beyond the parent doc's live verification (TC01-03, already done).

## 15. Rollout

No flag, no migration, no rollout mechanics — this flow proposes no code or schema change. The one artifact this plan produces is the action item below.

## 16. Recommendation / open action items

1. **Send the field-gap list (§2, above) to Symphony's integration owner** — explicit, not urgent. Ask for the missing fields (`productType`, `orderType`, `timeInForce`, `disclosedQuantity`, `orderUniqueIdentifier` on place; `orderSessionType`, `orderSide`, `orderCategoryType` on modify) to be added deliberately, matching spec, rather than relying on Symphony's current silent defaulting — which could change without notice.
2. **Run TC04**: place/modify/cancel a 1-share GTT with the market genuinely closed, not just during market hours. Still not done.
3. **Confirm the GTT postback/socket payload's AMO-related field(s)**: this pass found that `OrderSessionType` specifically is already read and persisted (`order_session_type` column, both `tk_gtt_orders` and `tk_gtt_order_logs`) — narrowing, not resolving, the parent doc's "genuinely unconfirmed" note. What's still unconfirmed is whether `IsAMO` (or an AMO-indicating `OrderSessionType` value) ever actually shows up in a real postback — that requires Symphony's docs' event-payload section (still unreached per the parent doc) or a live off-hours GTT trigger (TC04) to observe directly.
4. **Fix the `tk_gtt_order_logs` duplicate-row gap** (§10) — low severity, cheap fix, not urgent, but a genuine new finding from this pass worth tracking.
5. No frontend work needed — confirmed the app (`trackk_new`, `trading-stag`) has no GTT-AMO UI or flag today.

**Confirms the parent doc's bottom line**: GTT-as-AMO is architecturally a non-issue. This plan's job was to re-verify that claim against current code (done, §1-§3) and turn its one open action item and two open verifications into trackable, scoped work (§16) — not to build anything.

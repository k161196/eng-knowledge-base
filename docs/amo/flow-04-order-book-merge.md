# Flow 4: Order book merge

Links back to: Solution Doc §4 (https://trackkapp.atlassian.net/wiki/spaces/~/pages/44630027)

Jira: ENG-853 (story, under epic ENG-846).

**Branch note (corrected, same spirit as Flow 1's §0):** the parent doc's §4 already self-corrected once (the function first analyzed, `getOrderBook`, is unrouted dead code). This round found a second, more consequential correction, grounded in `main`'s actual code, not memory or the STG design: **the "buildTodayOrderbookBaseQuery structurally excludes QUEUED/SUBMITTING" claim is now stale on `main`.** A same-author commit landed on `main` five days before this flow (`88ff1e87`/`fd3161df`, "ENG-724 :fix(orderbook) ... carry pending AMOs in DB fallback", Nov 27 2026) already generalized that query's WHERE clause to include any `is_amo=1` row in a non-terminal status — for a different reason (broker-side AMO orders awaiting the 09:00 release), but it happens to cover Flow 1's new `QUEUED` status for free, because `createQueuedAmoOrder` also sets `is_amo=true`. The real, still-open gap is narrower than §4 describes: it's the **live path**, not the DB-fallback path, that never merges local-only rows in — plus the cache-invalidation gap, which is real and unrelated to ENG-724.

## 1. Scope

Confirmed real traffic routing, not assumed: `GET /get-orderbook` and `GET /get-order` (`src/routes/orderRoutes.ts:25,27`) both map to `OrderController.getOrders` (`src/controllers/orderController.ts:1335`), which calls `orderService.getOrders` (`src/services/order.service.ts:88`), which calls `orderbookReadService.getOrderbookResponse` (`src/services/orderbookRead.service.ts:101`). This is the one real read path — confirmed via the route table, not inferred.

**Naming collision found, flagged per the task's instruction to check for mismatches**: there are *two* unrelated functions both named `getOrders`:
- `orderRepository.getOrders` (`src/repositories/order.repositories.ts:977-1060`) — paginated, builds its own `filters`/pagination object inline, duplicates `buildTodayOrderbookBaseQuery` + `mapOrderRowToOrderbook` already used elsewhere. Grepped every caller in `src`: the only call site is `src/tests/getOrders.exchangeOrderId.test.ts:392`, a test. **No controller, service, or route calls it.** It is dead code on the real traffic path, same category of finding as Flow 1's `getOrderBook` — kept alive only by its own test.
- `orderService.getOrders` / `OrderController.getOrders` — the real, routed path above.
Do not confuse the two when reading `order.repositories.ts`; this plan only touches the real path (`orderbookReadService` + `orderRepository.getBaseOrdersForToday` + `buildTodayOrderbookBaseQuery`), not the dead `orderRepository.getOrders`.

Touched functions (all on `main`):
- `src/services/orderbookRead.service.ts:101` — `getOrderbookResponse` — tries live first (`fetchAndPersistLiveOrderbook`, line 109), falls back to `getFallbackBaseOrderbook` (line 116) only on a thrown error from the live call.
- `src/services/orderbookRead.service.ts:121` — `fetchAndPersistLiveOrderbook` — calls Symphony's `/orders`, upserts via `orderRepository.upsertOrderbookRows` (keyed on `app_order_id`, rows with no `app_order_id` are dropped — `order.repositories.ts:1109`), caches the enriched result at `getCacheKey(clientID)` for 30s (line 174).
- `src/services/orderbookRead.service.ts:180` — `getFallbackBaseOrderbook` — reads the 30s redis cache first, then `orderRepository.getBaseOrdersForToday(clientID)` (`order.repositories.ts:1062`) as DB fallback.
- `src/repositories/order.repositories.ts:73` — `buildTodayOrderbookBaseQuery` — shared by `getBaseOrdersForToday`, `orderRepository.getOrders` (dead, above), and `getEligibleOrderbookClientIds`.
- `src/repositories/order.repositories.ts:608` — `createQueuedAmoOrder` (Flow 1, already shipped) — inserts `is_amo:true, order_status:"QUEUED", app_order_id` unset.

**Cache key — real value, differs from the brief**: `getCacheKey` is `` `orderbook:base:${istToday()}:${clientID}` `` (`orderbook.Read.service.ts:26`), **not** `orderbook:base:{clientID}` as the brief states. The brief's exact string matches **STG's** version of this file (`branches/STG/src/services/orderbookRead.service.ts:15`: `` `orderbook:base:${clientID}` ``, no date segment) — confirmed by diffing the two checkouts. The date segment was added on `main` by the same `88ff1e87` ENG-724 commit ("IST redis key"). Any cache-invalidation code (§3) must build the key with `istToday()`, or it will silently `DEL` a key that was never set and leave the real cached entry stale.

**What's actually still broken (the real gap this flow fixes):**
1. `fetchAndPersistLiveOrderbook`'s result is *only* Symphony's live list — it has no knowledge of `tk_orders` rows that only exist locally (`QUEUED`, and `SUBMITTING` once Flow 2 adds it). Since `getOrderbookResponse` tries live first and only falls back on a thrown error, and Symphony's `/orders` endpoint is reachable for most of the `AMO_BATCH_GAP`/AMO window (it's only EOD/BOD-restart, per Flow 1 §19, that actually breaks it), **the common case is the live branch succeeding and silently dropping locally-queued orders from what the user sees** — the DB-fallback path already having them (via ENG-724, above) doesn't help here because it's rarely reached.
2. No code path calls `redisDel` on this key anywhere in `src` — confirmed by grepping every `redisDel` call site in the repo (~40 hits across token/lock/notification code) and finding zero for `orderbook:base:*`. `createQueuedAmoOrder` (Flow 1, shipped) does not call it either — checked `orderController.ts:603-611`, the `queueAsAmo` branch has no cache touch. This is real and matches the brief.

**Out of scope, explicitly not this flow**: building Flow 2's scheduler (no `SUBMITTING` status, no release job exists on `main` today — confirmed, the only `SUBMITTING` hit in `src` is a comment in `goalPlanOrders.repository.ts:35` pointing at a file that doesn't define it). This plan's merge/exclude logic is written to also cover `SUBMITTING` once Flow 2 adds it, without assuming Flow 2's exact transition mechanics.

**Cross-flow dependency found, not previously surfaced**: `upsertOrderbookRows` (`order.repositories.ts:1106`) does an `INSERT ... ON CONFLICT (app_order_id) MERGE` — it only matches an existing row by `app_order_id`. A `QUEUED` row's `app_order_id` is `NULL` at insert time (`createQueuedAmoOrder`, line 608). When Flow 2 eventually gets a real `AppOrderID` from Symphony for that order, Symphony's own live-list upsert (via `fetchAndPersistLiveOrderbook`) **will not match the existing `QUEUED` row** (different key: `NULL` vs. a real ID) — it will `INSERT` a brand-new row instead, unless Flow 2 itself first `UPDATE`s the original row's `app_order_id` in place. This plan's exclusion rule (§1 of the brief: "exclude any row whose `app_order_id` is no longer null") implicitly assumes Flow 2 does that in-place update. **Flagging this as a concrete design requirement for Flow 2, found while reading this flow's de-dupe logic** — not fixed here, out of this flow's diff.

## 2. API Contract

No existing Joi schema or typed response for `/get-orderbook` today — confirmed by grepping `src/contracts/*.ts` for `Orderbook`/`GetOrders`/`get-orderbook`: zero hits. The response is hand-built in the controller (`orderController.ts:1358`: `{type, code, description, result, pagination}`) and in `orderbookReadService.shapeResponse` (`orderbookRead.service.ts:239`: `{orders, filters, pagination, source}`). This flow introduces the first strict contract for it.

**Request**: unchanged — `GET /get-orderbook?clientID=...&page=&limit=&tradeType=&orderType=&orderStatus=&productType=&exchangeSegment=&orderSide=&search=` (existing query params, read in `orderController.ts:1343` and `orderbookRead.service.ts:252` `applyQueryShaping`).

**Response — additive only, one new field per order row**:

| Field | Type | Required | Source | Notes |
|---|---|---|---|---|
| (all 30 existing `OrderBookEntry` fields, e.g. `AppOrderID`, `OrderStatus`, `TradingSymbol`...) | unchanged | unchanged | unchanged | `mapOrderRowToOrderbook` (`order.repositories.ts:97`) already emits these for DB rows; the merge path must emit the same shape for locally-queued rows so the app's existing parser (`OrderBookEntry.fromJson`, `trackk_new/lib/models/order_book_model.dart:159`) needs no new fields to not crash. |
| `OrderStatus` | string | Y | DB (`QUEUED`, future `SUBMITTING`) | **Not a new field — an existing field's value space grows.** This is the part that is *not* purely additive; see §2a. |
| `AppOrderID` | string \| null | Y (nullable) | DB | Already nullable in the Dart model (`order_book_model.dart:47`: `final String? appOrderId`) — a `null` value here does not crash parsing on any app version, confirmed by reading the model. |
| `isLocallyQueued` *(proposed, new, additive)* | boolean | N, defaults absent/false | derived, not stored | Purely additive top-level field on each order object — lets a *new* app build distinguish a locally-queued row from a live Symphony row without string-matching `OrderStatus`, without requiring it. Old app versions never read it; nothing breaks if it's absent. |
| `requestUuid` *(proposed, new, additive — added per frontend contract review, `api-contract-changes.md`)* | string | Y, on **every** row | DB (`tk_orders.request_uuid`, already written at queue time by Flow 1, `order.repositories.ts:613`) | Sent on every row, not only `QUEUED` ones — a Pending/Executed row already has `AppOrderID` but gets `requestUuid` too, so Flow 3's cancel/modify can accept either identifier uniformly regardless of what `OrderStatus` the row is in. Purely additive; old app versions never read it. |

**§2a — this is not fully additive, and needs a compatibility call**: `OrderStatus` is an existing field whose value space is growing (`"QUEUED"`, later `"SUBMITTING"`), not a new field being added. Traced the actual consumer, not assumed:
- `OrderBookEntry.orderStatus` (`order_book_model.dart:63`) is an unconstrained nullable `String` — parsing a new string value here **does not crash or throw** on any app version. Confirmed by reading `OrderBookEntry.fromJson` (`order_book_model.dart:159`): `orderStatus: json['OrderStatus'] as String?` — a plain cast, no enum, no allow-list.
- But `OrderStatusClassifier` (`trackk_new/lib/features/order_book/domain/services/order_status_classifier.dart`) has no `QUEUED`/`SUBMITTING` branch in any of its four methods — **confirmed by reading the file in full**, not taking the brief's claim on faith. Concretely, for a `QUEUED` row today's app would:
  - `isClosedStatus`/`isExecutedStatus`/`isFailedStatus` → all `false` (not in any status set) → `order_book_controller.dart:80-81` buckets it into `openOrders` (generic "Open" tab, no distinct "Scheduled" bucket).
  - `isCancellableStatus` → `false` (`"QUEUED"` isn't in `{NEW, OPEN, PENDING, REPLACED, ""}`, `order_status_classifier.dart:30-37`) → `orders_tab.dart:1184-1185` sets `isActionable=false`, `isTerminal=true` — the cancel/modify affordance is hidden, as if the order were done.
  - `_statusBadgeInfo` (`orders_tab.dart:1130-1149`) matches none of its explicit cases for `"QUEUED"` → falls to the default branch → renders **"Buy Active" / "Sell Active"** in amber, the same badge a live resting order gets.
  - **Net effect, confirmed not inferred**: today's app would show a queued AMO order as "Active" (implying it's live at the exchange) while simultaneously treating it as non-cancellable/terminal in the action sheet — a materially misleading combination, worse than just "no distinct label." This is a real compatibility risk for any app version shipped before the classifier is updated, **not just a cosmetic gap**.
- **Gate**: per Flow 1 §18, `ForceUpdateConfig` (`trackk_new/lib/features/force_update/models/force_update_config.dart`, confirmed present on this branch) is the existing mechanism for "app must be ≥ build N." Recommend treating the classifier update as a **required minimum build**, not a soft feature flag — because the risk above (false "Active" + non-cancellable) is actively misleading, not neutral-degraded. The exact `minBuild` is a mobile-team call, not decided here. Until that build is the enforced minimum, recommend **not actually surfacing `QUEUED` rows in production traffic** (ship the backend merge behind the existing `ENABLE_AMO` flag, or a dedicated sub-flag) even though the backend change itself is deployable — this is the same "ships an API response the app can't display correctly" dependency the parent doc's §4 flagged, now with the concrete mis-render traced instead of asserted.

**Status label mapping for the UI** (per `api-contract-changes.md` §3, six badges — the exact mapping the classifier/badge-info work in §2a and §20 must implement, not just the five label names already listed in §20):

```text
QUEUED, SUBMITTING        → "Scheduled"
OPEN / TRIGGERED / PARTIAL → "Pending"  (live at exchange, unchanged)
FILLED                     → "Executed"
PARTIAL + fill < qty       → "Partially executed"
SUBMISSION_FAILED, CONFIRM_FAILED, broker REJECTED → "Rejected"
CANCELLED                  → "Cancelled"
```

**Open, not resolved by this doc** (per `api-contract-changes.md` §3): the app's response parsers elsewhere (order-entry, cancel/modify) key off camelCase (`appOrderID`) while `get-orderbook` is PascalCase (`AppOrderID`) — unconfirmed whether that's an intentional per-endpoint inconsistency the app already handles, or something still to chase down. Worth keeping in mind while building the merge step's output shape, since it must stay PascalCase to match what Symphony/`orderbookRead.service.ts` already emit.

**Errors**: none new — this flow only adds rows/fields to an existing 200 response; no new request validation, no new HTTP status.

## 3. State/Data changes

None to the schema — `tk_orders`/`tk_orders_logs` unchanged (reuses Flow 1's `is_amo`, `order_status`, `app_order_id` columns). No migration.

**Cache invalidation (the real, confirmed gap)**: add `redisDel(getCacheKey(clientID))` (key format: `` `orderbook:base:${istToday()}:${clientID}` ``, confirmed §1) at:
- End of `createQueuedAmoOrder` (`order.repositories.ts:608`, inside its existing transaction's success path) — covers Flow 1's queue-write, confirmed missing today.
- Flow 2's QUEUED→Symphony-status transition (not yet built on `main` — this plan only notes the requirement for whoever builds Flow 2, doesn't implement it).
- Flow 3's cancel/modify of a `QUEUED` row (not yet built on `main` — same note).
- Keep the existing 30s TTL (`redisSetJson(getCacheKey(clientID), enrichedOrders, 30)`, `orderbookRead.service.ts:174`) as the backstop, unchanged.

## 4. Test Cases

| ID | Scenario | Input | Expected | Type |
|---|---|---|---|---|
| TC01 | Live path merges a local `QUEUED` row Symphony doesn't know about | `fetchAndPersistLiveOrderbook` returns 2 live orders; `tk_orders` has 1 extra `QUEUED`, `app_order_id IS NULL` row for the same `clientID` | Merged response has 3 orders; the `QUEUED` one has `AppOrderID: null`, `OrderStatus: "QUEUED"` | unit |
| TC02 | Merge excludes a local row once it has a real `AppOrderID` | local row has `order_status="QUEUED"` **and** a non-null `app_order_id` (simulating the race in §1's cross-flow finding) | row is excluded from the local-merge set (Symphony's own live list is the source of truth for it now) | unit |
| TC03 | Merge is a no-op when there are no local pending rows | `tk_orders` has zero `QUEUED`/`SUBMITTING` rows for `clientID` | response identical to today's live-only shape | unit |
| TC04 | DB-fallback path already includes `QUEUED` (regression guard, not new behavior) | live fetch throws; `getFallbackBaseOrderbook` → `getBaseOrdersForToday` | `QUEUED` row present — **asserts the ENG-724 behavior keeps working**, since this flow must not accidentally regress it while changing the live path | unit — new, guards against the exact thing this flow's research found already fixed |
| TC05 | Cache key format used for invalidation matches the real `getCacheKey` | call the new `redisDel` call site, inspect the key argument | key is `` `orderbook:base:${istToday()}:${clientID}` `` exactly, not the brief's simpler form | unit |
| TC06 | `createQueuedAmoOrder` invalidates cache on success | queue an AMO order, cache pre-populated | `redisDel` called once with the correct key, after the DB transaction commits | integration |
| TC07 | Cache invalidation failure doesn't fail the queue write | `redisDel` throws/rejects | `createQueuedAmoOrder` still returns the new row id; failure is logged, not thrown — matches the existing best-effort pattern already used for `redisSetJson` at `orderbookRead.service.ts:176` (`catch (error) {}`) | unit |
| TC08 | Sort order of merged local rows | 2 `QUEUED` rows, different `created_at` | local rows sorted by `created_at` desc, placed above the live-sourced rows — **per the brief, this is a recommendation pending product/design sign-off, not a confirmed spec; test asserts the recommended behavior so it's reviewable, not that it's final** | unit |
| TC09 | `OrderStatusClassifier` mis-render, traced not assumed | feed `orderStatus: "QUEUED"` through `isClosedStatus`/`isExecutedStatus`/`isFailedStatus`/`isCancellableStatus` | all four return `false` — confirms §2a's "Active + non-cancellable" finding as a pinned regression-style test on the frontend repo, so a future classifier update is a deliberate diff, not silent | unit (frontend repo, flagged as a *recommended* addition — not this backend flow's own test suite, since it's a different repo/CI) |
| TC10 | Live: place a `QUEUED` order (AMO_BATCH_GAP), fetch orderbook, confirm it appears merged, then cancel it | 1-share order, Firoz account | merged orderbook shows the `QUEUED` row; cancel removes it; cache reflects both changes within the request, not after a 30s wait | live — not yet run |

## 5. Test Files

- `src/tests/orderbookRead.service.test.ts` (extended) — TC01-TC03, TC05 (this file already exists and already asserts the cache key shape at line 272, confirmed by the earlier grep — extend it rather than duplicating).
- `src/tests/getOrders.exchangeOrderId.test.ts` — not touched; it tests the dead `orderRepository.getOrders`, out of scope (§1).
- New: `src/tests/orderbookMergeQueuedAmo.test.ts` — TC04, TC06-TC08.
- Frontend (different repo/CI, recommended not required by this backend flow): `order_status_classifier_test.dart` — TC09.

Coverage gate: 99% lines/branches on the touched blocks of `orderbookRead.service.ts` (the new merge step) and the new `redisDel` call sites — scoped to this diff, not repo-wide.

## 6. Property tests — fast-check

No new pure-logic function clearly qualifies the way Flow 1's time-window function did — the merge step here is mostly an I/O-shaped function (query local rows, dedupe against live list, concat, sort). The one candidate: a pure `mergeLocalPendingRows(liveOrders, localPendingRows)` function, if factored out as pure — property: for any generated combination of live orders (with/without `AppOrderID`) and local pending rows (`QUEUED`/`SUBMITTING`, `app_order_id` null or set), the output (a) contains no duplicate `id`/`AppOrderID` pair, (b) contains every live order unchanged, (c) contains every local row whose `app_order_id` is still null, (d) excludes every local row whose `app_order_id` is set. If the merge is written inline instead of factored into a pure function, state that explicitly in review rather than skip the property silently.

## 7. Mutation testing — Stryker

Scope to the new merge block in `orderbookRead.service.ts` and the new `redisDel` call sites. Threshold 80%. Must explicitly cover the `app_order_id IS NULL` boundary (§1's cross-flow finding) — an off-by-one here (`!= null` vs `== null`) either silently duplicates a row once Symphony has it, or silently drops it before Symphony does.

## 8. Static analysis beyond lint

- Apply the `typescript-best-practices` skill to every touched file.
- `ts-prune` — check whether this flow's changes make the dead `orderRepository.getOrders` (§1) newly provable as unused-export; if so, flag for a separate cleanup PR, don't delete it in this flow's diff (out of scope here — this plan is additive only, per the task's no-code-changes instruction anyway).
- `madge --circular` — no new imports expected (merge step reuses existing `orderRepository`/`redis` utils already imported in this file).
- `depcheck` — N/A, no new deps.

## 9. Golden/snapshot tests on Symphony payloads

Not applicable to the outgoing-to-Symphony side (this flow doesn't change what's sent to Symphony). The relevant equivalent here: freeze the **merged response shape** for a fixed fixture (2 live orders + 1 `QUEUED` local row) as a snapshot, so a future refactor of the merge step shows as a reviewable diff rather than silent drift in field names/ordering.

## 10. Idempotency / replay tests

The merge read itself is idempotent by construction (a pure read, no writes) — no replay risk on the read side. The one write this flow adds, `redisDel` in `createQueuedAmoOrder`, is naturally idempotent (deleting an already-deleted/expired key is a no-op) — no dedicated replay test needed beyond TC07 (failure doesn't block the write).

## 11. TLA+ model

N/A — no new concurrent state machine in this flow (the merge is a read-time join, not a state transition). The cross-flow race noted in §1 (Flow 2's `app_order_id` update vs. Symphony's live upsert) belongs to Flow 2's TLA+ model, not this one's — flagging it there is Flow 2's responsibility when it's planned.

## 12. Live verification script

Same two-step OTP pattern as Flow 1 §12 (`scripts/get-test-token.ts --phone <n>`, reads the OTP itself from `tk_user_otp` by phone, most-recent row, no human-provided OTP) — not re-derived here, reused as-is. For this flow specifically, the runner needs one additional step after auth: place a minimal AMO order during the `AMO_BATCH_GAP` window (`POST /api/v1/order/order-entry`, same endpoint and account as Flow 1 §12/§20, Firoz's account, 1 share), then immediately call `GET /get-orderbook?clientID=...` and assert the queued row appears in the merged response with `AppOrderID: null`, `OrderStatus: "QUEUED"`, then cancel it (Flow 3, not yet built — if Flow 3 isn't live yet when this runs, the script should at least confirm the row appears, and note cancellation as a manual follow-up). Not run yet (TC10).

## 13. Contract fuzzing against Symphony (live server only)

N/A for this flow's own diff — this flow doesn't change what's sent to Symphony's `/orders` GET, only how the response is merged with local DB rows after the fact. No new outbound payload shape to fuzz.

## 14. Verification loop

unit (TC01-TC09) → property (§6, if the merge is factored as a pure function) → mutation (Stryker, §7) → static analysis (§8) → golden/snapshot (§9) → integration (TC06-TC07) → live (TC10, manual trigger only) → manual Plannotator review.

Status: nothing in this loop is implemented yet — this is a plan-only document per the current instruction; no code has been written or proposed as a diff.

## 15. Rollout

No DB migration. The merge behavior itself needs no backend flag beyond the existing `ENABLE_AMO` gate (queued rows only exist when AMO queueing is on). Recommend gating **when merged `QUEUED` rows are allowed to actually reach the response body** behind the app's `ForceUpdateConfig` minimum-build mechanism (§2a) — i.e., the backend can ship the merge logic at any time, but should only stop excluding `QUEUED` rows from the live-merged response once the minimum enforced app build includes the `OrderStatusClassifier` update. Until then, recommend keeping today's behavior on the live path (silently dropping local-only rows there) even after this flow's code lands, controlled by a small additional flag — e.g. `ENABLE_AMO_ORDERBOOK_MERGE` — separate from `ENABLE_AMO` itself, so the queueing feature (Flow 1, already shipped) and the visibility feature (this flow) can be toggled independently. This directly answers requirement #2 of this task: the response-shape change is additive in its JSON structure (new optional field, existing fields unchanged in type), but **not** additive in its effect on old-classifier behavior (§2a) — so it needs the version gate, not just a "new field, ignore if unknown" argument.

## 16. Sort order — explicitly undecided (per brief, not invented here)

The brief recommends sorting locally-held `QUEUED` rows by `created_at` descending and placing them above the rest (newest intent first), and says explicitly this needs product/design confirmation, not an engineering guess. Checked Figma for this screen while researching this flow: **no Figma reference for where scheduled/queued orders should land in the order-book list was found or provided** — not fabricating one. TC08 encodes the brief's recommendation so it's a reviewable, named behavior rather than an accidental one, but this section should not be read as a confirmed product decision.

## 17. Frontend contract reality check

Covered in depth in §2a above (this is where the real rigor for this flow lives — the frontend risk is the crux of this flow, not a side note). Summary: the app's JSON parsing is additive-safe (nullable `AppOrderID`, unconstrained `OrderStatus` string — confirmed by reading `order_book_model.dart` directly, not assumed), but the app's **business logic** (`OrderStatusClassifier`, `order_book_controller.dart`, `orders_tab.dart`) has zero awareness of `QUEUED`/`SUBMITTING` and would misrender a queued order as "Active" while also hiding its cancel action — confirmed by reading all four classifier methods and their two call sites in full, not inferred from the class name. This is the concrete version of the parent doc's "ships an API response the app still can't display correctly" warning, now backed by traced code paths rather than assertion.

## 18. Database verification needed

Per the same standing boundary as Flow 1 §21 (no production data queried directly), this flow's merge-exclusion logic (§1's `app_order_id IS NULL` rule) would benefit from a human-run, read-only, aggregate check before trusting that no `QUEUED` row has ever ended up with a non-null `app_order_id` through some path other than Flow 2 (which doesn't exist yet on `main`, so today this should be universally true):

```sql
SELECT COUNT(*) AS unexpected_count
FROM tk_orders
WHERE order_status = 'QUEUED' AND app_order_id IS NOT NULL;
```

Expected: `0`, since nothing on `main` today sets `app_order_id` on a `QUEUED` row. If non-zero, the merge-exclusion assumption in §1/§6 needs to be revisited before relying on it.

## 20. Cross-flow findings added per round-2 validation

**Orders tab status badge — confirmed real, non-trivial frontend work (not a map edit).** §17's finding is corroborated directly: `order_status_classifier.dart` (4 static methods) and `orders_tab.dart:1130,1760` (`_statusBadgeInfo`) have no `QUEUED`/`SUBMITTING` branch anywhere; a queued order falls to the default "Active" badge today. `orders_tab.dart` does already special-case `'Partial filled'` (amber badge, `_isPartiallyFilledOrder`, `:1909`) as a working precedent for a distinct non-default badge — useful prior art for whoever builds the new `Scheduled` badge, but confirms this needs edits across the classifier, the badge-info function, and the controller's open/terminal bucketing, not a one-line addition. Per PRD §8/§5 ("distinct AMO status" in the Orders tab) and the Figma dev-ready mockups (which show exactly six labeled states — `Container :: Scheduled/Pending/Executed/Partially executed/Rejected/Cancelled`), this is real, PRD-required scope that should be explicitly estimated as its own frontend task, not folded silently into "wire the new API field."

**Notifications (PRD §10) — real, confirmed gap, not owned by this flow but worth flagging here since this flow is the adjacent order-visibility surface.** `notifyFromApiResponse` (`src/utils/notification.utils.ts`) is a working, already-used notification pipeline, but the AMO `queueAsAmo` branch in `makeOrderEntry` (`orderController.ts:603-611`) returns before reaching it — queuing an AMO order fires no "AMO scheduled" notification today (tracked as a fix in Flow 1 §1). Separately, `postbackRepository.ts`'s `NOTIFY_STATUSES` mechanism already fires executed/partial/rejected/cancelled notifications for broker postbacks generically — Flow 2's release scheduler should confirm it inherits this for free once a `QUEUED` row reaches a terminal broker state (tracked in Flow 2). Neither gap is this flow's to fix; flagged here only so a reader of this merge-focused doc isn't left thinking notifications are solved elsewhere in the plan set when they are, in fact, two distinct still-open items.

## 19. Example request/response

**Merged response, `AMO_BATCH_GAP` window, one locally-queued order present (proposed shape, not yet implemented):**
```bash
curl -X GET "https://stag-api.trackk.in/api/v1/order/get-orderbook?clientID=TF30117" \
  -H "Authorization: Bearer <jwt>"
```
```json
{
  "type": "success",
  "code": "s-orders-0001",
  "description": "Success order book",
  "result": [
    {
      "LoginID": "TF30117",
      "ClientID": "TF30117",
      "AppOrderID": "11001261520000028199",
      "ExchangeOrderID": "1000000012345",
      "ExchangeSegment": "NSECM",
      "OrderStatus": "Filled",
      "IsAMO": false,
      "requestUuid": "TKK-a1b2c3",
      "...": "unchanged, existing live-order shape, plus requestUuid"
    },
    {
      "LoginID": "TF30117",
      "ClientID": "TF30117",
      "AppOrderID": null,
      "ExchangeOrderID": null,
      "ExchangeSegment": "NSECM",
      "OrderStatus": "QUEUED",
      "IsAMO": true,
      "OrderGeneratedDateTime": null,
      "requestUuid": "TKK-d4e5f6",
      "isLocallyQueued": true,
      "...": "same field set as a live order, additive requestUuid + isLocallyQueued only"
    }
  ],
  "pagination": { "total": 2, "page": 1, "limit": 2000, "total_pages": 1 }
}
```
HTTP `200` — existing envelope (`type/code/description/result/pagination`, `orderController.ts:1358`) unchanged; the additions are `requestUuid` on every row (so Flow 3's cancel/modify can act on any row by `requestUuid`, not just queued ones — per frontend contract review), `isLocallyQueued` on queued rows, and the new `"QUEUED"` value appearing in the existing `OrderStatus` field (see §2a for why that last part is not risk-free).

**Unchanged (no local pending rows, today's behavior):** identical to today's live response — no `isLocallyQueued` field appears anywhere, confirming the additive-field part of the contract doesn't affect the common case.

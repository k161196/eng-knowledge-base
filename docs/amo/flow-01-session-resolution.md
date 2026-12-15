# Flow 1: Session resolution / placement

Links back to: Solution Doc §1 (https://trackkapp.atlassian.net/wiki/spaces/~/pages/44630027)

Jira: ENG-847 (story, under epic ENG-846). Branch: `ENG-847-amo-flow-1-session-resolution`, cut from `origin/main`.

**Branch note (corrected):** `main` had no Trackk-side AMO queue at all before this branch — `isAMO` on main only let a request through to Symphony's own broker-side AMO storage during a hardcoded window; there was no `QUEUED` status, no queueing repository function, no release scheduler. The STG branch has an *independently evolved*, structurally different AMO design (different file layout, different function names, `checkMarketOpenWithAmo`/`resolveMarketSession`/`tryQueueAmoOrder`) that was **not merged** — reconciling the two would mean resolving 16 real conflicts across overlapping CAS/session logic that evolved separately on each branch. This plan was rewritten to describe what's actually implemented **fresh on `main`**, grounded in `main`'s real files (`marketCalendarCheck.utils.ts`, `orderController.ts`, `order.repositories.ts`), not the STG design. The function names/line numbers below are from `main`, not STG.

## 1. Scope

Decides, at single-order placement time, whether the request falls in: regular open hours, the broker's AMO storage window (existing `session:"AMO"` behavior, unchanged), the AMO_BATCH_GAP (new — the ~10 minute window between market close and the broker's AMO storage window opening, and the equivalent CAS post-close hold), or genuinely closed (pre-open freeze / holiday / weekend — unchanged, still a hard reject). AMO_BATCH_GAP now queues instead of rejecting.

Touched functions (all on `main`):
- `src/utils/marketCalendarCheck.utils.ts:179` — `checkMarketOpenFromFile(orderContext, now)` — now tags the batch-gap case with `session: "AMO_BATCH_GAP"` instead of a plain `isOpen:false`
- `src/controllers/orderController.ts:533` — `makeOrderEntry` — branches into queueing when `session === "AMO_BATCH_GAP"`, else unchanged (live submit or hard reject)
- `src/repositories/order.repositories.ts` (new) — `createQueuedAmoOrder(orderRequest, requestUuid, externalPayload)`

**Also in scope per review feedback, not yet implemented — see §16**: the app-facing `GET /v1/market/session` endpoint (`src/controllers/marketSessionController.ts` → `src/utils/marketSession.utils.ts`) has **no AMO concept at all** — a completely separate session model from the order-placement check above, and it currently shows plain `CLOSED` through the entire AMO_BATCH_GAP and broker-AMO-window stretch (15:30 today through 09:00 the next trading day). An app user placing an AMO order during this flow's queueing window sees the app's own session banner say the market is just "closed", with no indication their order queued or when it'll reach the exchange. Flagged by review as part of Flow 1's scope — design and open question in §16, not yet implemented pending a decision on a status-semantics regression risk found while investigating it.

**Out of scope, explicitly not this flow:** releasing/submitting queued orders at market open (Flow 2 — no scheduler exists yet, a queued row currently has nothing that submits it).

## 2. API Contract

Schema: `src/contracts/order.contract.ts:23` — `MakeOrderEntrySchema` (interface `MakeOrderEntryRequest`, lines 5-19).

| Field | Type | Required | Source | Validation |
|---|---|---|---|---|
| clientID | string | Y | client | — |
| userID | string | N (schema) | client, optional | **Now validated, not silently discarded** — if sent, must equal `clientID` or the request is rejected `400 VALIDATION_FAILED "userID must match clientID"` (implemented). Server always writes `userID = clientID` downstream regardless. |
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
| isAMO | boolean | N (schema) | client, honoured only when `ENABLE_AMO=true` (`resolveAmo`, `orderController.ts:73`) | When the flag is off, a client-sent `isAMO` is silently ignored (normalized to `false`) — **this stays silent by design**, it's a feature flag, not a caller error, so it must not reject requests from clients that defensively always send `isAMO`. |
| tradingSymbol | — | — | **not in the contract type at all**, despite being read by `order.repositories.ts` (`placeOrder`, and the new `createQueuedAmoOrder`) — a pre-existing gap, found while removing `any` from the new repository function's signature. Not fixed here (would touch the shared contract, out of this flow's diff); flagged for the contract-hardening follow-up. |

**Decision on §2's original "throw on overwrite" question**: two different fields, two different answers.
- `userID`: now hard-validated — a mismatch is a client bug (there's no legitimate reason for it to differ from `clientID`), so it 400s rather than silently overwriting.
- `isAMO`: stays silent when `ENABLE_AMO=false` — this is a feature-flag gate, not a data-integrity check, and erroring here would break any client that always sends `isAMO` defensively while the feature is rolling out.

**New field proposed, not yet implemented — idempotency key (§10)**: `idempotencyKey?: string`, optional now, to become required once the app version that sends it is the enforced minimum (gate TBD, see §10).

Responses:
- `202 AMO_ORDER_QUEUED` — `orderController.ts` (new) — when `session === "AMO_BATCH_GAP"`
- `400 marketBlockedResponse` — unchanged — when `!market.isOpen` and not the batch gap (CLOSED / pre-open freeze / holiday / weekend)
- `400 VALIDATION_FAILED "userID must match clientID"` — new
- Live-submission responses — unchanged existing Symphony pass-through

## 3. State/Data changes

None — `tk_orders`/`tk_orders_logs` columns unchanged (`order_status` is a free-text column already holding non-enumerated values like `"PLACED"`, `"MODIFIED"`; `"QUEUED"` is just a new value in it, not a schema change). `is_amo` column already existed, already used by `PENDING_AMO_SQL`/orderbook visibility logic (`src/utils/orderAdmission.ts`), unaffected.

## 4. Test Cases

Grounded in the actual constants in `marketCalendarCheck.utils.ts` (not memory): `MARKET_OPEN_TIME="09:15"`, `CUTOFF_DEFAULT="15:30"` (CNC/delivery, and anything unmatched), `CUTOFF_INTRADAY="15:10"` (MIS, any segment), `CUTOFF_FNO="15:30"` (NRML on a derivative segment: NSEFO/BSEFO/MCXFO/NCDEX/NSECD/BSECD), `CUTOFF_POSITION_CONVERSION="15:10"`, `CUTOFF_INTRADAY_SQUARE_OFF="15:14"`, `AMO_START_TIME="15:40"`, `AMO_STOP_TIME="08:58"`.

| ID | Scenario | Input | Expected | Type |
|---|---|---|---|---|
| TC01 | Regular hours, non-FNO (CNC) | NSECM/CNC, `now` 15:11 | `isOpen:true` | unit |
| TC02 | Regular hours, FNO (NRML) | NSEFO/NRML, `now` 15:11 | `isOpen:true` | unit |
| TC03 | MIS cutoff passed, market still open | NSEFO/MIS, `now` 15:11 | `isOpen:false`, MIS-specific message, no AMO session tag | unit |
| TC04 | Non-FNO default cutoff (15:30) passed, before AMO gap | NSECM/CNC, `now` 15:29 | `isOpen:true` | unit |
| TC05 | **AMO_BATCH_GAP start** — just after close, isAMO requested | NSECM/CNC, `isAMO:true`, `now` 15:31 | `isOpen:false`, `session:"AMO_BATCH_GAP"` | unit (implemented, `amoBatchGap.test.ts`) |
| TC06 | AMO_BATCH_GAP end boundary (15:39 vs 15:40) | `isAMO:true`, `now` 15:39 vs 15:40 | 15:39 → `AMO_BATCH_GAP`; 15:40 → `isOpen:true, session:"AMO"` | unit (implemented) |
| TC07 | Same gap, `isAMO` not requested | `now` 15:31, no `isAMO` | `isOpen:false`, no session tag (unchanged CLOSED) | unit (implemented) |
| TC08 | MIS cutoff gap (15:10) is not mistaken for the AMO gap | NSEFO/MIS, `isAMO:true`, `now` 15:11 | no session tag — `cutoff.label` is set so the AMO_BATCH_GAP condition must not fire | unit (implemented) |
| TC09 | Pre-open freeze (08:58-09:15) is not the batch gap | `isAMO:true`, `now` 09:00 | `isOpen:false`, no session tag | unit (implemented) |
| TC10 | CAS post-close hold | CAS-eligible stock, `isAMO:true`, during `cas.timings` hold | `isOpen:false`, `session:"AMO_BATCH_GAP"` | unit — **not yet added**, only the non-CAS gap is covered by the current test |
| TC11 | Holiday / weekend | any `now` on a holiday or weekend | `isOpen:false`, no AMO session tag (full-day closed, not a 10-minute gap) | unit (covered by existing `marketCalendarCheck.test.ts`) |
| TC12 | **Boundary race**: order sent client-side at 15:29:59, received server-side at 15:30:00+ | server `now` is what's evaluated, not client intent | server's receipt time decides the outcome — a request that was "sent before close" but arrives after is treated as post-close, same as any other request at that server time; this is existing, correct, time-of-receipt semantics, not a special case to special-case | unit — **not yet added**, flagged by review (§6) as worth an explicit test so the behavior is asserted, not just incidental |
| TC13 | Controller: AMO_BATCH_GAP → queue + respond 202 | place order during batch gap | `tk_orders` row `order_status="QUEUED"`, response `202 AMO_ORDER_QUEUED` | integration (implemented, `marketCutoffControllers.test.ts`) |
| TC14 | Controller: plain CLOSED (no session tag) → still rejects, not queued | market check returns `isOpen:false` with no session | `400 MARKET_CLOSED`, nothing queued | integration (implemented) |
| TC15 | Controller: `userID` mismatch rejected before queueing | `userID` ≠ `clientID`, batch-gap session | `400 VALIDATION_FAILED`, nothing queued | integration (implemented) |
| TC16 | Controller: `userID` matching `clientID` is accepted | `userID === clientID`, batch-gap session | queues normally | integration (implemented) |
| TC17 | `createQueuedAmoOrder` insert shape | any valid queued request | `app_order_id` stays null, `order_status="QUEUED"`, mirrored `tk_orders_logs` row with `event_type="AMO_ORDER_QUEUED"` | integration — **not yet added** as its own direct repository test (currently only exercised indirectly through TC13 via a mock) |
| TC18 | Live: place during AMO_BATCH_GAP on prod, minimal size | 1-share order, Firoz account | 202 queued | live — not yet run |

## 5. Test Files

- `src/tests/amoBatchGap.test.ts` (new) — TC05-TC09
- `src/tests/marketCutoffControllers.test.ts` (extended) — TC13-TC16
- Still needed: TC10 (CAS variant of the gap), TC12 (boundary-race assertion), TC17 (direct repository test, not just through the controller mock), TC18 (live)

Coverage gate: 99% lines/branches on the touched blocks of `marketCalendarCheck.utils.ts`, `orderController.ts` (`makeOrderEntry`), and the new `createQueuedAmoOrder` — scoped to this diff.

## 6. Property tests — fast-check

`checkMarketOpenFromFile` is the candidate: a pure function of `(orderContext, now)` → `MarketStatus`. Property: for any `now` across a generated multi-week window **that includes the real `MARKET_HOLIDAYS` map and `SPECIAL_SESSIONS` entries** (per review feedback — a generator that only covers ordinary trading days would miss exactly the dates where this logic is most likely to break), the returned `session` must be exactly one of `{undefined, "AMO", "AMO_BATCH_GAP", <special session type>}`, and the day's windows (pre-open freeze, open, MIS/FNO/default cutoffs, AMO_BATCH_GAP, AMO) must partition the day with no gap and no overlap.

**Transition edge case (review feedback)**: explicitly generate `now` values straddling 15:30 (market close) and 15:40 (AMO start) at second-level granularity, asserting the three-way split (open → AMO_BATCH_GAP → AMO) is exact and monotonic — this is the single highest-value property given the whole point of this flow is that boundary.

## 7. Mutation testing — Stryker

Scope to `marketCalendarCheck.utils.ts` and the `makeOrderEntry` queueing block. Threshold 80%. Must explicitly cover the **non-AMO to AMO window transition** raised by review: an order whose request lands exactly at the 15:30/15:40 boundaries (both the market-close cutoff and the AMO-start time) — these are exactly the off-by-one mutations (`<` vs `<=`) Stryker is good at catching and line coverage isn't.

## 8. Static analysis beyond lint

- Apply the `typescript-best-practices` skill's rules to every touched file (not just run `tsc --noEmit`) — per review feedback this needs to be an explicit step, not assumed from a clean type-check.
- **100% types status**: `createQueuedAmoOrder`'s signature was `any`-typed in the first draft; tightened to `MakeOrderEntryRequest & { userID: string; tradingSymbol?: string }` and `Record<string, unknown>` for the payload. The `tradingSymbol` addition surfaced the pre-existing contract gap noted in §2 — `tradingSymbol` isn't declared on `MakeOrderEntryRequest` at all even though multiple repository functions read it off the request object.
- `ts-prune` — no new dead exports expected
- `madge --circular` — no new imports introduced
- `depcheck` — N/A

## 9. Golden/snapshot tests on Symphony payloads

Freeze `externalPayload` as written into `tk_orders_logs.raw_payload` by `createQueuedAmoOrder` — any future change to what gets frozen at queue time should show as a snapshot diff.

## 10. Idempotency / replay tests

**Gap confirmed real** (review double-checked this isn't just a documentation claim): `request_uuid` is the only per-request identifier and nothing on the write path checks for an existing row with the same `request_uuid` before inserting — a client retry (timeout + resend) creates a second `QUEUED` row for the same intended order.

**Design proposed per review feedback**: introduce a client-supplied `idempotencyKey` on the contract (§2), used as the dedupe key — `createQueuedAmoOrder` checks for an existing row with the same key before inserting (same `INSERT ... ON CONFLICT` pattern `placeOrder` already uses for `app_order_id`, just keyed on `idempotencyKey` instead). Rollout: optional field now (older app versions keep today's behavior — no dedupe, documented as a known gap for them), **enforced (required) once a minimum app version is set** — the exact version gate is a product/mobile-team decision, not an engineering one, and isn't set yet.

fast-check test once built: generate N replays of the same `idempotencyKey` within a short window, assert exactly one `QUEUED` row results.

## 11. TLA+ model

N/A for this flow — no concurrent state machine here (that's flows 2/3/9). Session resolution is a pure, single-threaded time-window function.

## 12. Live verification script

Two-step OTP flow, confirmed working this session on both environments:
- Prod: `POST https://prod-api.trackk.in/kyc/v2/auth/verify_mobile_number` → `200` (confirmed live)
- Staging: `POST https://stag-api.trackk.in/kyc/v2/auth/verify_mobile_number` → `200` (confirmed live; the direct backend host `stag-backendkyc.trackk.in` is not reachable this way — the gateway host is the right path, mirroring prod's `prod-api.trackk.in` pattern)
- Second leg (`get_mobile_verification`, needs the OTP code) — not run yet; per this project's standing security boundary, the OTP itself is read from the DB by a human, not queried by the agent. Per review: the table is `tk_user_otp`, on `trackk_prod_db` (prod) / `trackk_stag_db` (staging).

Script (`scripts/get-test-token.ts --phone <n> --otp <code>`) wraps both legs, OTP still supplied by the human. Runner calls `POST /api/order/make-order-entry` directly (no UAT exists — prod and staging are the only two real environments), Firoz's account, 1-share order, during an actual AMO_BATCH_GAP window, then cancels the resulting `QUEUED` row. Not run yet (TC18).

## 13. Contract fuzzing against Symphony (live server only)

**Corrected per review** (was originally marked N/A here, incorrectly): this flow's `makeOrderEntry` **does** call Symphony synchronously on its live-submission branch (unchanged from today, outside the AMO_BATCH_GAP case) — so contract fuzzing against the live `/orders` endpoint is in scope here, not deferred to Flow 2. **Flow 2 is the separate, not-yet-built release scheduler** — the piece that will submit a *queued* row to Symphony later, which doesn't exist yet, so there's nothing to fuzz there until it's built. Fuzzing plan: same live-server-only constraint as §12 (no sandbox) — a fixed, reviewed set of edge-case payloads, each placed with minimum size and immediately cancelled, same pattern as the Flow 8 GTT live test earlier in this project.

## 14. Verification loop

unit (TC01-TC12, TC10/TC12 still to add) → property (fast-check, §6) → mutation (Stryker, §7) → static analysis incl. typescript-best-practices (§8) → golden/snapshot (§9) → idempotency/replay (§10, pending the contract field) → integration (TC13-TC17) → contract fuzzing against live Symphony (§13) → live (TC18, manual trigger only) → manual Plannotator review.

Status: unit + integration for the core session/queueing logic are done and passing (`amoBatchGap.test.ts`, `marketCutoffControllers.test.ts` extensions); everything else in the loop is still pending.

## 15. Rollout

No flag needed for the queueing change itself — it only activates on the `ENABLE_AMO=true` + `ENABLE_MARKET_CLOSE_CHECK` paths that already exist. No migration. The idempotency-key field (§10) needs its own app-version gate, separately decided.

## 16. Open design question — app-facing market session API (review item 1)

`GET /v1/market/session` (`marketSessionController.ts` → `marketSession.utils.ts`) is a second, **completely separate** session model from the one this flow changes — built later (TKK-811), deliberately not sharing code with `marketCalendarCheck.utils.ts` yet (see that file's own header comment), and it has no AMO concept at all today. Investigated what it would take to add one:

**Current behavior**: for a normal trading day, `sessionsForNormalDay` builds `[PRE_OPEN 09:00-09:15, REGULAR 09:15-15:30, POST_CLOSE 15:40-16:00]`. Nothing covers 15:30-15:40 (this flow's AMO_BATCH_GAP) or 16:00 through the next day's 09:00 (the entire overnight AMO window) — both report as `CLOSED` with no further detail, so the app's own banner gives the user no signal that an AMO order placed right now would queue, or that one placed a minute from now would go straight to the broker.

**Proposed fix**: replace the fixed `POST_CLOSE_WINDOW` slot with real `AMO_BATCH_GAP` (15:30-15:40) and `AMO` (15:40 through end of day, plus a leading `AMO` session 00:00-08:58 the next calendar day) sessions, mirroring the constants this flow already added to the order-placement check.

**Regression risk found, needs a decision before implementing**: `resolveCurrentState`'s `UPCOMING` status is only returned when the "next session found" is literally `sessions[0]` — i.e., it means "before anything has happened yet today." Adding a leading `AMO` session starting at `00:00` makes that condition impossible to satisfy (there's no longer a "before the first session" gap before 09:00), so the pre-open freeze window (08:58-09:00) would silently change from reporting `UPCOMING` to reporting `CLOSED`. That's a live, already-shipped API contract (TKK-811) with unknown app-side consumers — changing a status value silently is exactly the kind of thing this project's own standards call out as unacceptable. **Needs a product/mobile-team decision**: is `CLOSED` an acceptable replacement for `UPCOMING` in that 2-minute pre-open window, or does `resolveCurrentState` need a different fix (e.g. a session-type-aware check instead of an index-based one) so `UPCOMING` is preserved? Not implemented pending that answer — this is the one piece of review item 1 still fully open.

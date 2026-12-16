# Flow 5: Pre-open freeze ("the dead zone")

Links back to: Solution Doc §5 (https://trackkapp.atlassian.net/wiki/spaces/~/pages/44630027)

Jira: ENG-854 (story, under epic ENG-846).

**No latency target** — this flow is about the response body returned during a fixed 17-minute daily window (08:58-09:15 IST), not a hot path.

**Branch note (same correction as Flow 1, re-derived here, not assumed)**: the grounding brief for this flow quotes `checkMarketOpenWithAmo`, which only exists on the independently-evolved `STG` branch (`src/utils/market.utils.ts:311-378`). `main` has no such function — the equivalent logic lives in `checkMarketOpenFromFile` (`src/utils/marketCalendarCheck.utils.ts:179-259`), extended this round (ENG-847) with `session: "AMO_BATCH_GAP"`. Every claim below was re-traced against `main`'s real code; STG is cited only where explicitly marked as design reference.

## 1. Scope

No behavior change. This flow is a verification pass confirming `main`'s pre-open-freeze handling is already correct, plus one optional, additive, typed error-code enhancement.

**Confirmed on `main`, by direct trace**, that the window is 08:58-09:15 IST, not 08:58-09:00:
- `AMO_STOP_TIME = "08:58"` — `src/utils/marketCalendarCheck.utils.ts:74`
- `MARKET_OPEN_TIME = "09:15"` — `:61`
- `isInAmoWindow(now)` (`:127-138`) returns `true` only when `now.isBefore(AMO_STOP_TIME)` or `!now.isBefore(AMO_START_TIME)` (the broker's evening AMO-storage window) — for any `now` in `[08:58, 09:15)` on a trading day it returns `false`. This is the gate `checkMarketOpenFromFile` checks at `:188` before granting `session: "AMO"` to an `isAMO` request, so 08:58-09:15 is correctly excluded from the broker-AMO-accepted window.
- Falling through past `:188`, an `isAMO` request landing in this window reaches the ordinary open/close check at `:241-246`: `now.isBefore(open)` (`open` = 09:15) is `true`, so it returns `{ isOpen: false, message: "The market has not opened yet. Trading begins today at 09:15 AM." }` — a hard reject, never `isOpen: true`, never a batch-gap queue. Symphony's 09:00:00 "Place AMO" batch release is confirmed to not reopen placement: nothing in this code path treats 09:00 as a transition point at all; the only transition point in `[08:58, 09:15)` is 09:15 itself.
- This is already covered by an existing passing test: `src/tests/amoBatchGap.test.ts:40-44` asserts `checkMarketOpenFromFile({ ...NRML_CM, isAMO: true }, at("2026-11-03 09:00"))` returns `isOpen: false, session: undefined` — i.e. not mistaken for `AMO_BATCH_GAP`. No fix needed; this flow adds no new assertion for the window boundary itself, only for the proposed code field (§4).

**Message correctness — re-derived, found narrower than the brief claims for `main`**: the brief says "the message already exists and is already clear," citing STG. On STG, the pre-open sub-case has its own AMO-worded string (`market.utils.ts:360-363`): *"After-market order placement has closed for today's pre-open session. Trading begins today at ${openTime} AM."* On **`main`, the message is generic**, not AMO-specific — `:244`'s `"The market has not opened yet. Trading begins today at 09:15 AM."` is the exact same string a plain (non-AMO) order gets at 3:00 AM or any other pre-open instant; nothing in the string distinguishes "you're in the 17-minute freeze" from "it's still the middle of the night." The message is clear and not misleading, but it is not distinct to this window on `main` the way STG's is. This is a minor wording gap, not a correctness bug — noted for completeness, not fixed here (out of scope: no behavior/text changes this round).

**The real gap, confirmed on `main` directly** (not assumed from the brief): `marketBlockedResponse` (`src/controllers/orderController.ts:141-144`) is:
```ts
function marketBlockedResponse(res: Response, market: MarketStatus | undefined) {
  const code = market?.code === "MARKET_DATA_UNAVAILABLE" ? "MARKET_DATA_UNAVAILABLE" : "MARKET_CLOSED";
  return apiResponse.result(res, null, httpStatusCodes.BAD_REQUEST, code, false, market?.message);
}
```
`MarketStatus.code` (`:140-145`) is typed as `code?: "MARKET_DATA_UNAVAILABLE"` — a one-member literal union. The pre-open-freeze branch (`:241-246`) never sets `code` at all, so every caller falls to the `"MARKET_CLOSED"` default — identical to a holiday, a weekend, an MIS-cutoff rejection, and every other `isOpen:false` case with no `session` tag. Confirmed the call site that actually hits this for an AMO order: `makeOrderEntry` (`orderController.ts:568-578`), specifically `:572-577` — `market.session === "AMO_BATCH_GAP"` branches to queueing, anything else (including the freeze window, where `session` is `undefined`) falls to `return marketBlockedResponse(res, market)` at `:576`. A second call site re-runs the same check post-token-fetch for CAS contexts (`:627-630`) with the same `marketBlockedResponse` fallback. Repo-wide grep confirms `"MARKET_CLOSED"` is the literal string hardcoded at 9 other call sites too (`conversionSquareOffController.ts:96,159,216,273`, `orderErrors.ts:35`), none of which read `market.code` at all — they'd need their own update if the new code should apply there too (see §2).

**Scheduler claim — re-derived, found not yet applicable on `main`**: the brief's "scheduler already handles this correctly... `retryQueuedOrder` skips any row when `session !== "AMO"`" describes STG's `src/schedulers/amoOrderQueueScheduler.ts:32-33` (`checkMarketOpenWithAmo` → `if (marketStatus.session !== "AMO") return;`). **`main` has no such scheduler at all** — `ls src/schedulers/` on `main` lists `chartCacheScheduler.ts`, `encryptKeyScheduler.ts`, `holdingsSnapshotScheduler.ts`, `payinExpiryScheduler.ts`, `payoutTransactionStatusScheduler.ts`, `positionsSnapshotScheduler.ts`, `tokenCleanupScheduler.ts`, `vendorTokenCheckScheduler.ts` — no AMO-release scheduler. This matches Flow 1's own scoping note (`flow-01-session-resolution.md` §1): *"no scheduler exists yet, a queued row currently has nothing that submits it"* (Flow 2's job). So there is nothing on `main` today that could misbehave during the freeze window — the claim is correct in spirit but doesn't describe an existing guarantee on `main`; it's a **design constraint to carry into Flow 2**: whatever release scheduler Flow 2 builds must skip/requeue a row when the market check returns `session !== "AMO"` (which a freeze-window check naturally does, since `session` is `undefined` there), mirroring STG's pattern.

**RMS config claim — reusing Flow 1's confirmed finding, reconciled with this flow's own window**: Flow 1 §19 already confirmed, from the live RMS automation screenshot (`assets/rms-amo-automation-config.png`), that **Stop Storing AMO = 08:58:00** across BSECM/NSECM/BSEFO/NSEFO — matching `AMO_STOP_TIME` exactly — and that **Start Storing AMO = 15:26:00**, not the `15:40` hardcoded in `AMO_START_TIME` (`marketCalendarCheck.utils.ts:73`), a confirmed 14-minute bug already tracked for a separate fix (not this flow's scope; this flow touches neither constant's value). These are the **same underlying fact** this flow's grounding brief references as "RMS's own AMO acceptance window is configured as 15:26 to 08:58 next day" — one fact, cited once in Flow 1, reused here rather than re-derived.

What **is** new to this flow: the 08:58-09:15 freeze itself has no RMS automation row at all (confirmed by the same screenshot Flow 1 read — it lists Start/Stop Storing AMO and Place AMO only, nothing for 09:00-09:15). Flow 1 §19's "Exchange pre-open session structure" subsection sources the 09:00-09:15 sub-phases (unrestricted entry 09:00-09:05, limit-only 09:05-09:10, matching 09:10-09:12, buffer 09:12-09:15) as **exchange rule, not in this codebase, not an RMS/broker config**. That's a plausible, evidence-grounded answer to this flow's "open question for product" (§19 below) — not a certainty, since it's inferred from regulatory structure rather than confirmed by an RMS admin, so it's flagged there as still open rather than closed.

**Touched functions/files, all on `main`** (plan-only — nothing below is implemented this round):
- `src/utils/marketCalendarCheck.utils.ts:140-145` — `MarketStatus.code` type, additive union member
- `src/utils/marketCalendarCheck.utils.ts:241-246` — the freeze-window return, additive `code` field
- `src/controllers/orderController.ts:141-144` — `marketBlockedResponse`, additive branch
- `src/controllers/conversionSquareOffController.ts:96,159,216,273` — out-of-scope-by-default call sites, flagged as a follow-up decision (§2)

**Out of scope, explicitly**: no change to `AMO_STOP_TIME`/`MARKET_OPEN_TIME` values, no change to `isInAmoWindow`, no change to the freeze message text, no scheduler work (Flow 2's), no `tk_market_config` migration (tracked, not built — same as Flow 1 §19).

## 2. API Contract

Current type, `src/utils/marketCalendarCheck.utils.ts:140-145`:
```ts
export interface MarketStatus {
  isOpen: boolean;
  message?: string;
  session?: string;
  code?: "MARKET_DATA_UNAVAILABLE";
}
```

**Proposed, additive only** — widen the literal union, no existing member removed or renamed:
```ts
code?: "MARKET_DATA_UNAVAILABLE" | "AMO_PRE_OPEN_FREEZE";
```

**Where it's set**: in the `now.isBefore(open)` branch (`:241-246`), gate the new code on actually being inside the named 17-minute window — `!now.isBefore(istMoment(today, AMO_STOP_TIME))` (i.e. `now >= 08:58`) — not on `isAMO`. Rationale: the freeze is a property of the clock, not of the request (anyone — AMO or a plain live order — gets the identical hard reject in `[08:58, 09:15)`), so the code should fire regardless of `isAMO`. A `now` before 08:58 (e.g. 2 AM, any request type) keeps `code` unset, same as today.

**Where it surfaces over HTTP**: `marketBlockedResponse` (`orderController.ts:141-144`) gets a third branch —
```ts
const code = market?.code === "MARKET_DATA_UNAVAILABLE" ? "MARKET_DATA_UNAVAILABLE"
  : market?.code === "AMO_PRE_OPEN_FREEZE" ? "AMO_PRE_OPEN_FREEZE"
  : "MARKET_CLOSED";
```
This covers both `makeOrderEntry` call sites (`:576`, `:629`).

**Explicit open item, not auto-included**: `conversionSquareOffController.ts:96,159,216,273` hardcode the `"MARKET_CLOSED"` literal directly and never read `market.code` — they'd need the identical three-way branch to also surface `AMO_PRE_OPEN_FREEZE` for a conversion/square-off attempt during the freeze. Since those flows never set `isAMO` (confirmed, Flow 1 §1: "a basket has no AMO path"; square-off/conversion are not AMO flows either), product may not want an AMO-flavored code on a non-AMO endpoint even though the underlying market state is identical. Left as a product decision, not assumed either way.

**No status-code, schema, or existing-field change** — `400 BAD_REQUEST` and `market?.message` are unchanged; only the `code` string value changes, and only in this one previously-generic case. An old client reading `code === "MARKET_CLOSED"` today and seeing `"AMO_PRE_OPEN_FREEZE"` tomorrow for this one window **is** a behavior change for any consumer that string-matches `"MARKET_CLOSED"` broadly — see §4 TC04 and §17 for why this is assessed as zero-risk today (no live consumer).

## 3. State/Data changes

None. No schema, no migration, no enum/DB change — `code` is a response-shape-only TypeScript literal union, not persisted anywhere.

## 4. Test Cases

| ID | Scenario | Input | Expected | Type |
|---|---|---|---|---|
| TC01 | Freeze window, AMO request | `isAMO:true`, `now` 09:00 | `isOpen:false`, `session:undefined`, `code:"AMO_PRE_OPEN_FREEZE"` (new) | unit |
| TC02 | Freeze window, plain (non-AMO) request | no `isAMO`, `now` 09:00 | `isOpen:false`, `code:"AMO_PRE_OPEN_FREEZE"` (new — code fires regardless of `isAMO`, per §2) | unit |
| TC03 | Freeze window lower boundary | `now` 08:57:59 vs 08:58:00 | 08:57:59 → `code:undefined` (same as any pre-08:58 instant); 08:58:00 → `code:"AMO_PRE_OPEN_FREEZE"` | unit |
| TC04 | Freeze window upper boundary | `now` 09:14:59 vs 09:15:00 | 09:14:59 → `code:"AMO_PRE_OPEN_FREEZE"`; 09:15:00 → `isOpen:true` (market open, existing behavior, unchanged) | unit |
| TC05 | Hours well before the freeze unaffected | `now` 03:00, any `isAMO` | `isOpen:false` (unchanged), `code:undefined` (not the freeze window — existing "market not opened" case, untouched) | unit |
| TC06 | AMO_BATCH_GAP (evening) unaffected | `now` 15:31, `isAMO:true` | `session:"AMO_BATCH_GAP"`, `code:undefined` — new code must not leak into the unrelated evening gap | unit (extends `amoBatchGap.test.ts`) |
| TC07 | Holiday/weekend unaffected | `now` any time on a holiday/weekend | unchanged message, `code:undefined` — freeze code is trading-day-and-clock-scoped only | unit |
| TC08 | Controller: `marketBlockedResponse` surfaces the new code | place order during freeze, via `makeOrderEntry` | `400`, `response.body.code === "AMO_PRE_OPEN_FREEZE"`, `response.body.message` unchanged text | integration |
| TC09 | Controller: `MARKET_DATA_UNAVAILABLE` precedence unaffected | CAS eligibility-unknown case during an unrelated window | `code === "MARKET_DATA_UNAVAILABLE"` still wins over the default — confirms the new branch doesn't shadow the existing one | integration (regression) |
| TC10 | conversion/square-off controllers NOT updated (decision pending §2) | convert/square-off attempt during freeze | still `code:"MARKET_CLOSED"` (unchanged) unless §2's open item is resolved to extend them | integration (documents current/decided behavior, not a bug) |
| TC11 | Existing boundary test still green | `src/tests/amoBatchGap.test.ts:40-44` | unchanged — `isOpen:false, session:undefined` at 09:00; add the `code` assertion alongside it, don't replace it | unit (regression) |

## 5. Test Files

- `src/tests/amoBatchGap.test.ts` (extended) — TC01, TC03-TC07, TC11 (this file already owns the pre-open-freeze boundary assertions at `:40-44`; the new `code` checks are a natural extension of the same lines, not a new file)
- `src/tests/marketCutoffControllers.test.ts` (extended) — TC08, TC09, TC10

Coverage gate: 99% lines/branches on the touched lines only (`marketCalendarCheck.utils.ts:140-145,241-246`; `orderController.ts:141-144`) — this is a narrow, additive diff, not a new module.

## 6. Property tests — fast-check

One property, reusing `checkMarketOpenFromFile`'s existing pure-function shape (same candidate as Flow 1 §6): for any `now` generated across a multi-week window including real `MARKET_HOLIDAYS`/`SPECIAL_SESSIONS` entries, `code === "AMO_PRE_OPEN_FREEZE"` **iff** `now` is on a trading day (`isTradingDay(now)`) **and** `!now.isBefore(istMoment(today, AMO_STOP_TIME))` **and** `now.isBefore(istMoment(today, MARKET_OPEN_TIME))` — i.e. the code's presence/absence is a pure function of the clock, independent of `isAMO`, `productType`, `exchangeSegment`, or CAS context. This single property subsumes TC01-TC07 as generated cases rather than hand-picked instants.

## 7. Mutation testing — Stryker

Scope to the three touched lines/blocks only. Threshold 80% (same as Flow 1). Must explicitly kill the two off-by-one mutants at the window edges (`<` vs `<=` at 08:58:00 and 09:15:00) — these are exactly TC03/TC04 above, and the kind of mutation that silently widens or narrows a 17-minute window without any test noticing.

## 8. Static analysis beyond lint

- `typescript-best-practices` skill applied to the three touched files (not just `tsc --noEmit`), per the same standard Flow 1 held itself to.
- `ts-prune` — no new dead exports (the widened union isn't a new export, just a wider existing one).
- `madge --circular` — no new imports introduced; this change touches only files that already import each other.
- `depcheck` — N/A, no new deps.
- `tsc --noEmit` must show the widened union does not break any existing exhaustive `switch`/equality check on `MarketStatus.code` anywhere in the repo — grep confirms the only reader of `.code` today is `marketBlockedResponse` (`orderController.ts:142`), a ternary, not an exhaustive switch, so this is a non-issue, but worth stating as a checked assumption rather than an unchecked one.

## 9. Golden/snapshot tests on Symphony payloads

N/A — this flow never reaches Symphony. The freeze window is a hard reject before any broker call; no payload is built or sent.

## 10. Idempotency / replay tests

N/A — a rejected request (`400`) is not retried/queued by anything; there is no state to corrupt on replay. (Contrast with Flow 1's `AMO_BATCH_GAP`, which does queue and does need idempotency — not this flow's concern.)

## 11. TLA+ model

N/A, per the template's own scoping (flows 2/3/9 only — scheduler/queue state machines). This flow is a pure, single-threaded time-window function with no new state transitions.

## 12. Live verification script

Low value here given "no behavior change either way" (§1), but included for completeness and parity with Flow 1's standard: reuse the same live-script shape (Firoz's test account, 1-share order, place → inspect → cancel immediately) at a server time inside `[08:58, 09:15)` IST, confirming the `400` response body's `code` field reads `"AMO_PRE_OPEN_FREEZE"` once implemented, and that the HTTP status and `message` text are byte-identical to today's `"MARKET_CLOSED"` response (proving the change is additive-only, not a message rewrite). Not run yet — no code exists to run against.

## 13. Contract fuzzing against Symphony (live server only)

N/A — same reasoning as §9: the freeze window never reaches Symphony, so there's no live broker contract to fuzz for this flow specifically.

## 14. Verification loop

unit (TC01-TC07, TC11) → property (fast-check, §6) → mutation (Stryker, §7) → static analysis (§8) → integration (TC08-TC10) → live (§12, manual trigger only, low priority) → manual Plannotator review.

Status: nothing implemented yet (plan-only per current instruction); `src/tests/amoBatchGap.test.ts:40-44` already provides the pre-existing regression coverage this flow must not break (TC11).

## 15. Rollout

No flag needed — purely additive response field behind the same `ENABLE_MARKET_CLOSE_CHECK` gate that already controls whether this check runs at all (`orderController.ts:541`). No migration. No app-version gate required for the backend change itself (old clients ignore an unfamiliar `code` value exactly as well as they ignore today's), though §17 covers what the app would need to actually *use* it.

## 16. tk_market_config tie-in (reusing and extending Flow 1 §19)

Flow 1 §19 already flags `AMO_STOP_TIME` (08:58) and `MARKET_OPEN_TIME` (09:15) — the two constants that literally define this flow's window — among the hardcoded values slated to move into `tk_market_config` (the same table already holding the 6 CAS keys, per `casContext.utils.ts`). This flow adds no new keys beyond what Flow 1 already listed (`amo_stop`, plus the existing `market_open_time`-equivalent); the pre-open freeze is simply the span between two values Flow 1 already tracked for migration, not a new config surface. Once those constants are DB-backed, the `AMO_PRE_OPEN_FREEZE` code's trigger condition (§6's property) should read from the same cached-config provider, not re-hardcode `"08:58"`/`"09:15"` a second time in the code-assignment branch.

## 17. Frontend contract reality check

Checked `trackk_new` (`trading-stag` branch) directly, not assumed: a repo-wide search for `MARKET_CLOSED` across `lib/**/*.dart` returns exactly one hit — `lib/features/equity_trading/screens/amount_first_buy_screen.dart:101`, a doc-comment (*"Why the last order did not go through (e.g. MARKET_CLOSED), shown in..."*) with no branching logic on the string value, no countdown UI, no special-casing of any market-closed code. This, combined with Flow 1 §17's finding that the app's main order-ticket flow **never sends `isAMO`** at all (`lib/core/trading/data/order_payload_builder.dart:19-36` — hardcoded `false`, AMO only exists on a separate, unused-by-users basket screen), confirms: **no app code today reads, branches on, or would benefit from `AMO_PRE_OPEN_FREEZE`** — it is purely forward-looking, exactly as the grounding brief frames it ("optional, low priority given the above"). Shipping it changes nothing visible to any current client; it only becomes useful once the app adds AMO request/response handling (already flagged as unbuilt, Flow 1 §17) and chooses to render a countdown.

## 19a. Round-2 validation additions (PRD + Figma cross-check)

**CAS/order-type window differentiation — cross-reference, not new to this flow.** PRD §6's per-order-type/CAS-eligible AMO-entry cutoff table (Delivery market 15:30/15:36, limit 15:30/15:38, Intraday 15:15/15:15) is not modeled by `main`'s single flat `AMO_START_TIME`/`AMO_STOP_TIME` pair — already tracked as an open, unimplemented gap in Flow 1 §1 ("review item 8"). This flow's freeze window (08:58-09:15) is derived from the same flat `AMO_STOP_TIME`/`MARKET_OPEN_TIME` pair and inherits that same limitation by extension — stated here explicitly so a reader of only this doc isn't left thinking AMO timing is fully order-type-aware.

**08:58 vs PRD's "~09:00" — benign rounding, not a discrepancy, now stated explicitly.** This flow's `AMO_STOP_TIME = "08:58"` is grounded directly in code and independently corroborated by the live RMS automation screenshot (Flow 1 §1: "Stop Storing AMO" = 08:58:00). PRD §6 says AMO entry is accepted "until ~09:00" — a 2-minute rounding difference in the PRD's prose, not a real conflict; the code/RMS-confirmed value is authoritative and this flow correctly uses it.

**This freeze governs new-submission rejection only — release-time validations are a separate, same-window gate, not covered here.** This flow blocks *new* order entry during 08:58-09:15; it says nothing about the release-time validations that run in roughly the same window on the *existing* `QUEUED` backlog — funds re-check (Flow 6/Flow 2) and symbol-eligibility/suspension checks (Flow 10) both gate release independently of this flow's entry-freeze. Stated explicitly so an implementer reading only this document doesn't conclude market-timing is the only gate active during pre-open.

## 18. Example request/response

**Freeze window (e.g. 09:00 IST), AMO order attempt — proposed, not yet implemented:**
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
    "orderQuantity": 1,
    "limitPrice": 1400,
    "stopPrice": 0,
    "isAMO": true
  }'
```
```json
{
  "data": null,
  "success": false,
  "code": "AMO_PRE_OPEN_FREEZE",
  "message": "The market has not opened yet. Trading begins today at 09:15 AM."
}
```
HTTP `400` — status, `data`, and `message` text are byte-identical to today's response; only `code` changes from the current `"MARKET_CLOSED"`.

**Same moment, today's actual (unchanged-until-implemented) response:**
```json
{ "data": null, "success": false, "code": "MARKET_CLOSED", "message": "The market has not opened yet. Trading begins today at 09:15 AM." }
```

## 19. Open question for product (re-derived, not just restated)

The grounding brief asks why RMS/market-config has never carved out 08:58-09:15 the way it has the AMO storage window. Flow 1 §19's "Exchange pre-open session structure" subsection gives a plausible, evidence-based answer, not yet confirmed by a human: the AMO storage window (15:26-08:58) is a **broker back-office choice** — RMS decides when Symphony starts/stops *storing* orders client-side before the exchange will take them — whereas 09:00-09:15 is the **NSE/BSE-mandated pre-open auction structure** (order entry, matching, buffer sub-phases), the same for every broker on the exchange, not something RMS chooses or could differ on. If that's right, there's nothing for RMS to "configure" for this window the way it configures AMO storage — the freeze simply *is* the exchange's pre-open mechanics, full stop, and the missing RMS row is expected, not an oversight. This is inferred from regulatory structure, not confirmed with an RMS admin — still worth a product/ops confirmation to close the question definitively rather than leave it assumed.

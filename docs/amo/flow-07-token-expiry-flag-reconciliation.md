# Flow 7: Token-expiry + flag reconciliation

Links back to: Solution Doc §7 (https://trackkapp.atlassian.net/wiki/spaces/~/pages/44630027)

Jira: ENG-856 (story, under epic ENG-846).

**Branch note:** This plan is written against `main` as it stands after Flow 1 (`ENG-847-amo-flow-1-session-resolution`, commit `38b69fab`). Flow 1 added a fresh, from-scratch queueing insert on `main` — `session: "AMO_BATCH_GAP"` in `checkMarketOpenFromFile` and `orderRepository.createQueuedAmoOrder` — after the team attempted a literal `git merge` of STG's AMO branch, hit 16 real conflicts from independently-evolved CAS/session logic, aborted, and chose "re-implement, don't merge." §7b of the parent Solution Doc was written assuming the STG-vs-main gap was still total ("main never got the STG queueing engine ported over at all"); that framing is now partly stale and is corrected below.

## 1. Scope

This flow touches no new code paths of its own — it is a re-verification and reconciliation exercise. Two independent questions, re-grounded against `main`'s actual current state:

**7a (token-expiry):** confirm the parent doc's account of `getValidSymphonyToken` self-healing, `encryptKeyScheduler`, and `vendorTokenCheckScheduler` still holds on `main` post-Flow-1. **Verdict: materially accurate, but under-describes how much error-handling nuance already exists** — see §3.

**7b (flag reconciliation):** re-assess what "reconcile `ENABLE_AMO` vs `AMO_ORDERS_ENABLED`" means now that Flow 1 exists. **Verdict: the gap the parent doc worried about (two differently-named flags gating the same depth of logic) is gone — but a different, real gap has taken its place: same flag name as before (`ENABLE_AMO`, still off by default, still a boolean "is `isAMO` honored at all" gate), but now sitting in front of a queueing engine that is far shallower than STG's.** See §4.

Functions read (all on `main` unless marked STG):
- `src/controllers/orderController.ts:70-82` — `resolveAmo` (the `ENABLE_AMO` gate)
- `src/controllers/orderController.ts:533-613` — `makeOrderEntry` (queueing branch added by Flow 1)
- `src/utils/marketCalendarCheck.utils.ts:70-74,126-138,179-259` — `checkMarketOpenFromFile`, `isInAmoWindow`, `AMO_START_TIME`/`AMO_STOP_TIME`
- `src/repositories/order.repositories.ts:608-633+` — `createQueuedAmoOrder`
- `src/utils/symphonyToken.ts:190-230+` — `getValidSymphonyToken`
- `src/utils/symphonyErrors.ts:1-92` — `KnownSymphonyStateError`/`TradingServiceUnavailableError`/`MarketClosedError`/`AccountNotActivatedError`
- `src/repositories/symphonyAuth.repositories.ts:93-276,459-473` — `missingEncryptKeyError`, `alertMissingEncryptKey`, `encryptKeyGenerate`, `checkTodayVendorToken`
- `src/utils/orderErrors.ts:1-36` — `tokenErrorMessage`/`toTokenFailure`
- `src/schedulers/encryptKeyScheduler.ts` (full file, 101 lines)
- `src/schedulers/vendorTokenCheckScheduler.ts` (full file, 90 lines)
- STG only (reference, not adopted): `src/controllers/orderController.ts:85-88` — `AMO_ORDERS_ENABLED` gate; `src/utils/market.utils.ts:311` — `checkMarketOpenWithAmo`; `src/schedulers/amoOrderQueueScheduler.ts:1-60` — `retryQueuedOrder`

**Out of scope:** no code changes. This is a plan-and-verify flow; any fix it recommends (the logging enhancement in §3, the flag-depth question in §4) is a follow-up ticket, not work done here.

## 2. API Contract

No API surface in this flow. No request/response shape changes. Table/schema sections of the template (§2 Joi/OpenAPI, §9 golden payloads) are N/A — nothing here calls Symphony or changes a client-facing contract.

## 3. Token-expiry risk (7a) — re-verified against `main`

The parent doc's account matches `main` closely, with one correction and one found gap.

**Confirmed unchanged and accurate:**
- `getValidSymphonyToken` (`src/utils/symphonyToken.ts:190`) still transparently regenerates on every call when the stored row is missing or expired — the "every active user is expired by their first page view of the day" comment is still present verbatim at `src/utils/symphonyToken.ts:183`, next to the literal `08:14` reference.
- `encryptKeyScheduler` (`src/schedulers/encryptKeyScheduler.ts`, `CRON_ID 119`) runs `15 8 * * *` IST, every day (not just weekdays — the cron pattern has no day-of-week restriction, matching the doc's "Monday–Sunday" comment at line 28), skips if `tk_holiday` has a row for `CURDATE()` (lines 71-80), and calls `symphonyAuthServices.encryptKeyGenerate()` directly (line 84) → `symphonyAuthRepository.encryptKeyGenerate` (`src/repositories/symphonyAuth.repositories.ts:211`), which posts straight to Symphony's own `ENCRYPTKEYGENERATEURL`. One attempt, no retry inside the cron.
- `vendorTokenCheckScheduler` (`src/schedulers/vendorTokenCheckScheduler.ts`) ticks at `15,20,30,40,50 8 * * 1-5` plus `0 9 * * 1-5` IST — i.e. exactly 08:15, 08:20, 08:30, 08:40, 08:50, 09:00, weekdays only, confirming the parent doc's list. `checkTodayVendorToken(sendAlert=true)` → `symphonyAuthRepository.checkTodayVendorToken` (`src/repositories/symphonyAuth.repositories.ts:459-473`) Slack-alerts only `if (!todayKey && sendAlert && process.env.ENVIRONMENT === 'production')` (line 466) — confirms "only in production."

**Correction to the parent doc's wording:** the parent doc states a token-fetch failure during AMO retry throws "No active encrypt key found for today" and that `amoOrderQueueScheduler`'s `retryQueuedOrder` "already calls `getValidSymphonyToken` before every Symphony submission attempt, same as every other Symphony-backed route." **That exact literal error string does not exist anywhere in this codebase** (`grep -rni "no active" src` turns up only similarly-worded but distinct Slack-alert text — e.g. `symphonyAuth.repositories.ts:161` and `:468`, "no active `tk_vendor_token` for today" — not the parent doc's quoted phrase) — `main`'s real behavior is a small typed-error hierarchy (`src/utils/symphonyErrors.ts`): `MarketClosedError` on a non-trading day, `TradingServiceUnavailableError` ("Trading services are temporarily unavailable. Please try again after some time.") before 08:30 IST, and the same error *plus* an automatic Slack page after 08:30 IST (`missingEncryptKeyError`, `src/repositories/symphonyAuth.repositories.ts:122-141`, throttled 30 minutes via a Redis `INCR`, `alertMissingEncryptKey`, lines 144-175). **This means the 08:30 missing-key alert the parent doc's "proposed enhancement" was asking for already exists, independent of AMO** — it was built for the general token-generation path, not added by this flow or by Flow 1.

**More importantly — the retry-scheduler claim doesn't apply to `main` at all right now.** `grep -rln "amoOrderQueueScheduler\|retryQueuedOrder\|tryQueueAmoOrder\|checkMarketOpenWithAmo" src` on `main` returns **nothing** (confirmed by direct re-check). There is no AMO release scheduler on `main` — consistent with Flow 1's own doc ("Flow 2 — no scheduler exists yet, a queued row currently has nothing that submits it"). So the parent doc's specific claim — "`amoOrderQueueScheduler`'s `retryQueuedOrder` already calls `getValidSymphonyToken`... A token-fetch failure already fails safe... leaving the row QUEUED for the next 2-minute tick" — **describes STG's scheduler, not anything that exists on `main` today.** Confirmed on STG: `src/schedulers/amoOrderQueueScheduler.ts:28-45` (`retryQueuedOrder`) does exactly this — calls `checkMarketOpenWithAmo`, then `getValidSymphonyToken`, with a bare `catch { logError(...); return; }` around the token call (lines 41-45) that leaves the row for the next tick. That's real, but it's STG design, not yet built on `main`.

**Net for 7a:** the infra this flow actually depends on today — `getValidSymphonyToken`'s self-healing, `encryptKeyScheduler`, `vendorTokenCheckScheduler`, and the typed-error/Slack-alert path for a missing key — all exist on `main`, are shared with every other Symphony-backed feature, and are already more thorough than the parent doc gives them credit for. What does **not** yet exist on `main` is anything AMO-specific that consumes a token during a *retry* — because there is no retry path yet. **Recommendation: no action needed on 7a today.** When Flow 2 (the release scheduler, not yet built) lands on `main`, it should reuse `getValidSymphonyToken` the same way every other route does and can rely on the existing `TradingServiceUnavailableError`/Slack-alert path rather than inventing AMO-specific alerting — re-open this question then if Flow 2's design still wants a queue-depth-aware signal (e.g. "N orders queued, oldest Nm old, still no key") that the generic alert doesn't carry.

## 4. Flag reconciliation (7b) — re-grounded after Flow 1

**What the parent doc got right, still true:** `main` and STG are still two structurally different implementations, and "reconcile the flag" still understates the gap — but the gap today is a different shape than when the parent doc was written.

**`main`, post-Flow-1 (`ENABLE_AMO`, confirmed still off by default):**
- Flag check, unchanged from before Flow 1: `src/controllers/orderController.ts:74` — `if (process.env.ENABLE_AMO !== "true" || orderRequest?.isAMO == null) return { isAMO: false };`. Still a single boolean gate on whether `isAMO` is honored at all (`resolveAmo`, lines 70-82) — nothing about this gate itself changed this sprint.
- What's behind the gate **did** change: `checkMarketOpenFromFile` (`src/utils/marketCalendarCheck.utils.ts:179`) now tags the post-close gap as `session: "AMO_BATCH_GAP"` (added by Flow 1), and `makeOrderEntry` (`src/controllers/orderController.ts:572-613`) branches on that tag into `orderRepository.createQueuedAmoOrder` (`src/repositories/order.repositories.ts:608`), writing a `tk_orders` row with `order_status: "QUEUED"` and responding `202 AMO_ORDER_QUEUED`.
- **Still missing relative to STG, confirmed by direct grep (no matches on `main` for any of these):** no `amoOrderQueueScheduler`, no `retryQueuedOrder`, no `checkMarketOpenWithAmo`, no `tryQueueAmoOrder`. A row written today sits in `QUEUED` with nothing that ever submits it. Cancel/modify, order-book merge, fund-blocking (Flows 3/4/6) have nothing to act against yet, same as the parent doc said, because that queueing-engine depth (Flow 2 onward) hasn't been built — it just now has a *starting point* that didn't exist before Flow 1.

**STG (`AMO_ORDERS_ENABLED`, confirmed on by default):**
- `src/controllers/orderController.ts:88` (STG) — `const isAmoEnabled = process.env.AMO_ORDERS_ENABLED !== "false";` — on unless explicitly disabled, as the parent doc said.
- Gates `checkMarketOpenWithAmo` (`src/utils/market.utils.ts:311`, STG) in place of the plain check, and a full engine: `tryQueueAmoOrder` (STG), `amoOrderQueueScheduler`/`retryQueuedOrder` (`src/schedulers/amoOrderQueueScheduler.ts`, STG) that actually drains `QUEUED` rows once Symphony's real AMO window opens.

**So the honest 7b finding is this:** before Flow 1, the two branches differed in *both* flag naming *and* queueing depth (none on `main` vs. full on STG). After Flow 1, they still differ in queueing depth (shallow insert-only on `main` vs. full insert-plus-release-plus-everything-downstream on STG) — **but the flag naming question is no longer "which name wins," it's "does `main`'s flag need to change at all before Flow 2 exists."** `ENABLE_AMO` on `main` today gates exactly one thing: whether `isAMO` is honored at all. It doesn't yet need to distinguish "queue it" from "release it from the queue" because there is no release path to gate separately — that distinction is what STG's `checkMarketOpenWithAmo`/`AMO_ORDERS_ENABLED` pairing was built for, and `main` doesn't have the code that distinction would apply to yet.

**Recommendation — reversed from the parent doc's "adopt STG's name and engine wholesale":**

The parent doc's recommendation ("port STG's engine... and land on a single flag... reusing the name `AMO_ORDERS_ENABLED`") was written under the premise that porting the *whole* engine was still on the table. That premise is gone: the team already decided, in building Flow 1, to re-implement fresh on `main` rather than merge STG's branch (16 real conflicts, independently diverged CAS/session logic — see `flow-01-session-resolution.md`'s branch note). Recommending "adopt STG's flag name" now would mean renaming a flag whose behavior and call site were *just* re-established this sprint under its existing name, for a flag-name-only reason, while the engine it will eventually gate (Flow 2+) doesn't exist yet to need the distinction STG's name encodes.

**Honest resolution for this flow:**
1. **Keep `ENABLE_AMO` as `main`'s flag name.** Re-implementation is already underway under it (Flow 1 shipped against it); renaming now buys nothing until there's a second concern (queue vs. release) for a second flag — or a renamed single flag — to actually gate.
2. **Document STG's `AMO_ORDERS_ENABLED`/`checkMarketOpenWithAmo` as a parallel reference design, not a literal adoption target.** Flow 2 (the not-yet-built release scheduler) is the right place to decide whether `main` needs its *own* second gate (e.g. "is the release scheduler allowed to submit queued orders yet," mirroring what `AMO_ORDERS_ENABLED` effectively does on STG by gating `checkMarketOpenWithAmo`) — that's a Flow 2 design question, not something this flow should pre-decide by importing STG's name.
3. **No flag rename is in scope for this flow.** If Flow 2's design concludes a second flag is genuinely needed, picking its name then (new name, or splitting `ENABLE_AMO` into a placement gate and a release gate) is better grounded than renaming now against code that doesn't exist yet.
4. **Not yet verified (carried over from the parent doc, still open, now specifically about `main`):** whether `main`'s pre-Flow-1 stub path (`isAMO` forwarded straight to Symphony inline whenever `checkMarketOpenFromFile` returns `session: "AMO"` rather than `"AMO_BATCH_GAP"`) has production traffic depending on it today. This remains unanswered and is a DB-query task for a human, not something this flow resolves by reading code.

**Added per round-2 validation — `ENABLE_AMO`'s reach is narrower than "all order placement," confirmed by a second, previously unlisted call site.** Grep for every real call site of `ENABLE_AMO` (excluding tests/comments) finds exactly one: `orderController.ts:74`, inside `resolveAmo`, called only from `makeOrderEntry`/`/order-entry`. GTT (`gttOrderController.ts`) never checks it — confirmed, consistent with Flow 8's own finding. **New finding**: a second order-entry endpoint, `makeOrderEntryNew` (`orderController.ts:800-830`, route `/order-entry-new`, `orderRoutes.ts:30`), calls `checkMarketOpenFromFile` directly but never calls `resolveAmo` and has no `queueAsAmo` branch at all — it cannot queue AMOs regardless of the flag; a market-closed request there is simply rejected, flag-state notwithstanding. A frontend-wide grep for `order-entry-new` in `trackk_new` found no caller, so this endpoint appears unused by the app today, but its live status and any non-app caller (an internal tool, an older app version) is **not yet seen, needs an ops/log check** before treating it as dead code. State this explicitly rather than letting §4's "gates exactly one thing" conclusion imply broader reach than it actually has.

## 5. State/Data changes

None. No schema change, no new flag, no migration. This flow is documentation/verification only.

## 6. Test Cases

This flow produces no new runtime behavior, so there is nothing to unit-test. The "test" here is the verification performed to write §3/§4, recorded as a plain checklist rather than a table mapping to spec files:

| ID | Verification | Method | Result |
|---|---|---|---|
| V01 | `ENABLE_AMO` is still the only AMO flag on `main`, still off-by-default | `grep -rn "ENABLE_AMO\|AMO_ORDERS_ENABLED" src` on `main` | Confirmed: only `ENABLE_AMO`, default off (`orderController.ts:74`) |
| V02 | `AMO_ORDERS_ENABLED`/`checkMarketOpenWithAmo`/`tryQueueAmoOrder`/`amoOrderQueueScheduler` exist on STG, not on `main` | Same grep on both checkouts | Confirmed: all four present on STG, zero matches on `main` |
| V03 | `getValidSymphonyToken`'s self-heal + `08:14` comment unchanged | Read `src/utils/symphonyToken.ts:183-230` | Confirmed, comment verbatim |
| V04 | `encryptKeyScheduler` cadence/holiday-skip/direct-call-to-Symphony unchanged | Read `src/schedulers/encryptKeyScheduler.ts` in full | Confirmed |
| V05 | `vendorTokenCheckScheduler` tick times + prod-only Slack gate unchanged | Read `src/schedulers/vendorTokenCheckScheduler.ts` in full + `symphonyAuth.repositories.ts:459-473` | Confirmed |
| V06 | Literal string "No active encrypt key found for today" exists somewhere in the codebase | `grep -rni "no active" src` | **Not found** — parent doc's quoted string doesn't match real code; real alert text is "no active `tk_vendor_token` for today" (similar, not identical), via the typed-error hierarchy in §3 |
| V07 | A missing-key alert already exists independent of AMO, post-08:30 | Read `src/repositories/symphonyAuth.repositories.ts:93-175` | Confirmed — `missingEncryptKeyError`/`alertMissingEncryptKey`, Redis-throttled, prod-only |
| V08 | STG's `retryQueuedOrder` fail-safe (catch around token fetch, leaves row QUEUED) | Read `src/schedulers/amoOrderQueueScheduler.ts:28-45` (STG) | Confirmed, matches parent doc's description — but this is STG-only code |

No `.spec.ts` files are proposed by this flow. Template sections for property tests, mutation testing, golden payloads, idempotency/replay, TLA+, live verification, and contract fuzzing are **N/A** — there is no code change for any of them to exercise.

## 7. Rollout

No flag change. No migration. This flow's only "rollout" is informational: its conclusions (§3's "no action needed now, revisit at Flow 2," §4's "keep `ENABLE_AMO`, don't adopt `AMO_ORDERS_ENABLED`") should be read by whoever scopes Flow 2, since Flow 2 is where the open questions in both sections (an AMO-queue-aware alert signal; whether a second flag is needed) get decided for real.

# Engineering Knowledge Base

General-purpose storage/tracking for engineering documentation, templates, and skills — not scoped to one feature.

- `docs/` — per-project/feature documentation, organized in subfolders (e.g. `docs/amo/` for the AMO feature's per-flow implementation plans)
- `templates/` — reusable doc templates
- `skills/` — reusable process/skill writeups

## docs/amo

Per-flow implementation plans for the AMO (After Market Order) feature, derived from the
[AMO Solution Engineering Doc](https://trackkapp.atlassian.net/wiki/spaces/~/pages/44630027) (Confluence, Flows 1-10).

Each plan follows `templates/implementation-plan-template.md`: API contract (Joi -> TS -> OpenAPI),
test case table + test files, static analysis, mutation testing, golden/snapshot tests on Symphony payloads,
idempotency/replay tests, fast-check property tests, TLA+ models (scheduler/queue flows only), and a live
verification script (prod only — no UAT/sandbox exists).

Plans are meant to be executed by an agent end-to-end and validated by a human against the verification loop's
output, not the raw code.

### Status

| Flow | Plan | Status |
|---|---|---|
| 1 | [Session resolution / placement](docs/amo/flow-01-session-resolution.md) | worked example |

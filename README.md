# AMO Implementation Plans

Per-flow implementation plans for the AMO (After Market Order) feature, derived from the
[AMO Solution Engineering Doc](https://trackkapp.atlassian.net/wiki/spaces/~/pages/44630027) (Confluence, Flows 1-10).

Each flow gets its own plan under `flows/`, following `TEMPLATE.md`: API contract (Joi -> TS -> OpenAPI),
test case table + test files, static analysis, mutation testing, golden/snapshot tests on Symphony payloads,
idempotency/replay tests, fast-check property tests, TLA+ models (scheduler/queue flows only), and a live
verification script (prod only — no UAT/sandbox exists).

Plans are meant to be executed by an agent end-to-end and validated by a human against the verification loop's
output, not the raw code.

## Status

| Flow | Plan | Status |
|---|---|---|
| 1 | [Session resolution / placement](flows/flow-01-session-resolution.md) | worked example |

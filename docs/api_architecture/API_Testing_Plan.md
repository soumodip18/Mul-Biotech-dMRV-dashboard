# API Testing Plan (draft)

## Rules
- Tests use temporary record folders and disposable databases. Fixtures are labelled `TEST-`.
- Startup fails if a test run points at production settings.
- No synthetic records enter production, including smoke tests (read-only there).
- The engine is not modified.

## Test layers
| Layer | Tools | What it proves |
|---|---|---|
| Engine regression | existing 90 pytest tests | Pinned engine still behaves |
| Unit | pytest | Schemas, mapping, role rules |
| Engine integration | pytest, temporary folder | API results equal direct engine calls for all three methodologies |
| API | FastAPI TestClient | Status codes and error shape for every endpoint |
| Database | disposable instance of the approved engine | Constraints and migrations |
| Contract | OpenAPI schema, Schemathesis | Razin's, Prerna's and consumer interfaces do not drift |
| Security | pytest, pip-audit, secret scan | See below |
| Load | Locust | Agreed targets on staging |

## Priority cases
1. Eight simultaneous identical calculation requests create exactly one record.
2. Non-object body, list `observation_id`, list `units`, NaN and unknown fields return 4xx, never 500.
3. `methodology_id` values `*`, `../x` and unknown IDs are rejected.
4. Same source record sent twice is not duplicated; same idempotency key with a new body returns 409.
5. Database failure after the engine writes a record is repaired by reconciliation without a second calculation.
6. A user cannot read or write another project's data, including evidence downloads.
7. A submitter cannot review their own monitoring event, evidence item, or calculation.
8. Expired, wrong-audience and tampered tokens are refused.
9. Missing evidence gives a warning; a non-existent or other-project evidence ID is rejected.
10. Dashboard totals do not double-count repeat observations and return `null` when there is no data.
11. `SYNTHETIC` records are rejected outside `development` and `test` (HTTP 422 `SYNTHETIC_NOT_ALLOWED`).
12. Any linked observation with `quality_status = FAIL` blocks calculation (HTTP 422 `QUALITY_CHECK_FAILED`).
13. Multiple evidence items linked to a `calculation-input` group into one immutable `evidence_set_id`, and every item must belong to the same project and parcel.
14. Review workflows remain separate and enforce allowed transitions (`PENDING`/`VERIFIED` for events; `PENDING`/`UNDER_REVIEW`/`ACCEPTED`/`REJECTED` for evidence; `PENDING`/`APPROVED`/`REJECTED` for calculations).

## Acceptance before release
- All tests pass in CI; at least 85% line coverage of API code, with all role rules tested.
- No open high or critical vulnerabilities.
- Proposed performance target: 95% of reads under 500 ms at 20 concurrent users (to be confirmed).
- Backup restore tested.
- Razin and Prerna sign off their contracts; management approves deployment.

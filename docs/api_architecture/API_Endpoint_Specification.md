# API Endpoint Specification (v1 draft — aligned with Prerna's model)

Base path `/api/v1`. JSON over HTTPS. Times are ISO 8601 UTC. All examples use fictitious `DEMO-` test values. Parameter names, units, and project ID formats are **provisional** pending confirmation from Prerna, Razin, and Mul OS.

## Conventions
- `Authorization: Bearer <token>` on everything except `/health`.
- `Idempotency-Key` header required on POSTs that create records. Same key and body returns the first response; a different body returns 409.
- Lists: `?limit=50&cursor=...` (max 200), returning `{"items": [], "next_cursor": null}`.
- **Terminology:** Prerna's `observation` (one parameter and value) lives inside a `monitoring-event`. The calculation engine's flat input dictionary is renamed `calculation-input`. *(Phase 1 currently exposes `/api/v1/observations/validate`; renaming to `/api/v1/calculation-inputs/validate` is planned for the next approved revision.)*
- **Classification (required on every record):** `MEASURED`, `ESTIMATED`, or `SYNTHETIC`. `SYNTHETIC` is rejected with `422` (`SYNTHETIC_NOT_ALLOWED`) outside `development` and `test`.
- **Quality status (observations):** `NOT_CHECKED`, `PASS`, `WARNING`, `FAIL`. Distinct from human review. `FAIL` blocks calculation (`422`, `QUALITY_CHECK_FAILED`).
- **Separate review statuses (no self-review; automated checks never imply verification):**
  - Monitoring events & observations: `PENDING`, `VERIFIED`
  - Evidence: `PENDING`, `UNDER_REVIEW`, `ACCEPTED`, `REJECTED`
  - Calculations: `PENDING`, `APPROVED`, `REJECTED` (engine writes `QA_PENDING`)

Error shape:
```json
{"error": {"code": "VALIDATION_FAILED", "message": "Input was rejected.",
  "details": [{"code": "MISSING_INPUT", "field": "trees_surviving", "message": "Required input 'trees_surviving' is missing."}],
  "request_id": "req_test_01"}}
```

| HTTP | Used for |
|---|---|
| 400 | Malformed JSON |
| 401 / 403 | Not authenticated / not permitted |
| 404 | Not found, or outside the caller's projects |
| 409 | `DUPLICATE_OBSERVATION`, idempotency or state conflict |
| 413 / 415 | File too large / type not allowed |
| 422 | Validation errors, `NO_CALCULATOR` |
| 429 / 500 / 503 | Rate limit / internal error / dependency unavailable |

## Endpoints

| Method and path | Purpose | Roles |
|---|---|---|
| GET `/health` | Liveness | Public |
| GET `/methodologies`, `/methodologies/{id}` | List, detail, required inputs | All |
| GET `/projects`, `/projects/{id}/parcels` | Master data (read only) | All, scoped |
| POST `/monitoring-events` | Store a monitoring event with nested observations and evidence links | Service, Enumerator+ |
| GET `/monitoring-events`, `/monitoring-events/{id}` | Read events, nested observations, linked evidence | All, scoped |
| POST `/monitoring-events/{id}/reviews` | Verify event (`PENDING` → `VERIFIED`) | Validator |
| POST `/evidence` | Upload file and metadata (multipart) | Service, Enumerator+ |
| GET `/evidence/{id}`, `/evidence/{id}/download` | Metadata, short-lived link | Scoped |
| POST `/evidence/{id}/reviews` | Review evidence (`PENDING`/`UNDER_REVIEW`/`ACCEPTED`/`REJECTED`) | Validator |
| POST `/calculation-inputs/validate` | Validate a calculation input without saving *(Phase 1: `/observations/validate`)* | Enumerator+ |
| POST `/calculation-inputs` | Store an assembled calculation input (built from observations) | Enumerator+ |
| GET `/calculation-inputs`, `/calculation-inputs/{id}` | Read | All, scoped |
| POST `/calculations` | Run the engine (blocked if input observation quality is `FAIL`) | Analyst, Admin |
| GET `/calculations`, `/calculations/{id}` | Read results and audit trail | All, scoped |
| POST `/calculations/{id}/reviews` | Approve or reject (`PENDING`/`APPROVED`/`REJECTED`) | Validator |
| GET `/dashboard/summary`, `/dashboard/timeseries` | Aggregates | All, scoped |
| GET `/gis/parcels` | GeoJSON with latest results | All, scoped |

"Scoped" means limited to the caller's assigned projects.

## Key structures

### POST `/monitoring-events` (aligned with Prerna's model; parameter names provisional)
```json
{
  "project_id": "DEMO-PRJ-001",
  "parcel_id": "DEMO-P-001",
  "monitoring_type": "PROVISIONAL_TYPE",
  "monitoring_date": "2026-12-01",
  "collector_id": "DEMO-COLL-001",
  "description": "Routine field monitoring visit (demo record).",
  "classification": "SYNTHETIC",
  "source": {"system": "monitoring_module", "record_id": "DEMO-MON-001"},
  "evidence_ids": ["DEMO-EVD-001"],
  "observations": [
    {
      "parameter_name": "trees_planted",
      "measured_value": 100,
      "unit": "count",
      "observation_date": "2026-12-01T09:00:00Z",
      "data_source": "field_measurement",
      "observation_classification": "SYNTHETIC",
      "methodology_reference": "PROVISIONAL-PROTOCOL-v0.1",
      "collector_id": "DEMO-COLL-001",
      "quality_status": "PASS",
      "evidence_ids": ["DEMO-EVD-001"]
    },
    {
      "parameter_name": "trees_surviving",
      "measured_value": 87,
      "unit": "count",
      "observation_date": "2026-12-01T09:10:00Z",
      "data_source": "field_measurement",
      "observation_classification": "SYNTHETIC",
      "methodology_reference": "PROVISIONAL-PROTOCOL-v0.1",
      "collector_id": "DEMO-COLL-001",
      "quality_status": "PASS",
      "evidence_ids": []
    }
  ]
}
```
201 response:
```json
{
  "event_id": "DEMO-EVT-001",
  "review_status": "PENDING",
  "classification": "SYNTHETIC",
  "observations": [
    {"observation_id": "DEMO-OBS-001", "parameter_name": "trees_planted", "quality_status": "PASS", "review_status": "PENDING"},
    {"observation_id": "DEMO-OBS-002", "parameter_name": "trees_surviving", "quality_status": "PASS", "review_status": "PENDING"}
  ],
  "evidence_ids": ["DEMO-EVD-001"],
  "created_at": "2026-12-21T10:00:00Z",
  "updated_at": "2026-12-21T10:00:00Z"
}
```
Notes:
- All `parameter_name` values, `unit` values, and `monitoring_type` enums are **provisional** pending Prerna's parameter catalogue.
- Server assigns `event_id`, `observation_id`, `created_at`, `updated_at`, and defaults `review_status` to `PENDING`. Clients never supply `VERIFIED`.
- `project_id` and `parcel_id` must match existing master data and be consistent across event, observations, and linked evidence.
- `collector_id` is preferred over personal names (`enumerator_name`).
- `methodology_reference` identifies the sampling/field protocol, distinct from the calculation engine's `methodology_id`.
- Multiple evidence items may be linked at event level or observation level.

### POST `/monitoring-events/{id}/reviews`
```json
{"decision": "VERIFIED", "comment": "Field photos and counts reviewed."}
```
Allowed values: `VERIFIED` (event review status is `PENDING` / `VERIFIED`). Submitter cannot self-review.

### POST `/calculation-inputs` (engine input; Phase 1 validate route is `/observations/validate`)
```json
{
  "project_id": "DEMO-PRJ-001",
  "project_type": "agroforestry",
  "parcel_id": "DEMO-P-001",
  "methodology_id": "METH-003",
  "classification": "SYNTHETIC",
  "source": {"system": "field_form", "record_id": "DEMO-RESP-001"},
  "source_observation_ids": ["DEMO-OBS-001", "DEMO-OBS-002"],
  "inputs": {"monitoring_date": "2026-12-01", "trees_planted": 100, "trees_surviving": 87},
  "units": {"trees_planted": "count", "trees_surviving": "count"},
  "evidence_ids": ["DEMO-EVD-001"]
}
```
201 response:
```json
{"calculation_input_id": "DEMO-CIN-001", "evidence_set_id": "DEMO-EVSET-001", "status": "STORED", "classification": "SYNTHETIC", "warnings": [], "created_at": "2026-12-21T10:00:00Z"}
```
The API builds the engine's flat dictionary: `parcel_id` becomes `plot_id`, a globally unique `observation_id` is generated server-side, and `evidence_reference` is set to the immutable `evidence_set_id` grouping all linked evidence items. `(source.system, source.record_id)` must be unique. Unknown fields are rejected. Any linked observation with `quality_status = FAIL` blocks storage/calculation with `422 QUALITY_CHECK_FAILED`.

`/calculation-inputs/validate` (Phase 1: `/observations/validate`) takes the same body and returns `{"is_valid": true, "errors": [], "warnings": []}`. It does not check equation availability or duplicates; those are confirmed at calculation.

### Inputs by methodology (engine names; mapping from provisional observation parameters pending)
| ID | Required in `inputs` | Optional |
|---|---|---|
| METH-001 | species, num_trees, survival_rate, dbh, height, wood_density, plot_area, biomass_equation, carbon_fraction | root_shoot_ratio, monitoring_date |
| METH-002 | sample_id, soc_percent, bulk_density, soil_depth, area | gravel_fraction, sampling_date, lab_method, lab_uncertainty_percent |
| METH-003 | monitoring_date, trees_planted, trees_surviving | species, notes |

### POST `/calculations`
```json
{"calculation_input_id": "DEMO-CIN-001", "methodology_id": "METH-003"}
```
201 response:
```json
{
  "calculation_id": "CALC-000001",
  "status": "QA_PENDING",
  "review_status": "PENDING",
  "classification": "SYNTHETIC",
  "methodology": {"id": "METH-003", "version": "1.0"},
  "engine_version": "v0.1.0",
  "result": {"trees_planted": 100, "trees_surviving": 87, "mortality_count": 13,
             "survival_rate_percent": 87.0, "mortality_percent": 13.0},
  "unit": {"survival_rate_percent": "%", "mortality_count": "count", "mortality_percent": "%"},
  "uncertainty": {"value": null},
  "warnings": [],
  "calculated_at": "2026-12-21T10:01:00Z"
}
```
GET by ID also returns `input_values`, `formula`, `factors_used`, `source_observation_ids`, and `evidence_set_id`.

### POST `/calculations/{id}/reviews`
```json
{"decision": "REJECTED", "comment": "Evidence does not show the stated plot."}
```
Allowed decisions: `APPROVED` or `REJECTED` (calculation review status is `PENDING` / `APPROVED` / `REJECTED`). The submitter cannot review their own calculation. Approval means internal QA only, never third-party verification.

### `/evidence`
Multipart upload fields: `project_id`, `parcel_id`, optional `event_id`, optional `observation_id`, `evidence_type`, `classification` (`MEASURED`/`ESTIMATED`/`SYNTHETIC`), `captured_at`, `collected_by`, optional `latitude`, `longitude`, `crs` (coordinate reference system, provisional), optional `metadata`, and `file`.
Server computes and returns: `evidence_id`, `sha256`, `size_bytes`, `uploaded_at`, `review_status` (`PENDING`), `classification`.

### POST `/evidence/{id}/reviews`
```json
{"decision": "ACCEPTED", "comment": "File readable and matches parcel location."}
```
Allowed values: `UNDER_REVIEW`, `ACCEPTED`, `REJECTED` (evidence review status is `PENDING` / `UNDER_REVIEW` / `ACCEPTED` / `REJECTED`). Submitter cannot self-review.

### Dashboard and GIS
`GET /dashboard/summary?project_id=DEMO-PRJ-001&review_status=APPROVED` returns each metric with `value`, `unit`, `record_count`, `review_status` and `as_of`. No data returns `null`, not zero.

Stocks are not summed across repeat observations: use the latest result per parcel and methodology. `/gis/parcels` returns a GeoJSON FeatureCollection (WGS 84); parcels without a boundary have `geometry: null`.

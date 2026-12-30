# Mul Biotech dMRV: API Architecture

**Status:** Draft for approval. Phase 1 implemented (read/validate only, no writes or calculations). Phase 2 not approved.
**Assessed:** `soumodip18/Mul-Biotech-dMRV-dashboard`, branch `main`, commit `7356888`, 21 December 2026.
**Updated:** Aligned with Prerna's proposed monitoring and evidence structure (`Sample_Environmental_Data.json`, `Environmental_Monitoring_Data_Dictionary.xlsx`, `Evidence_Management_Framework.md`, both SOPs — all proposed drafts). Parameter names, units, and project ID formats remain provisional.

## 1. Repository assessment

| Area | Finding |
|---|---|
| Calculation engine | Python, standard library only. METH-001 (tree carbon), METH-002 (soil carbon), METH-003 (survival). 90 tests pass. All methodologies are `DRAFT_PENDING_REVIEW` |
| Web dashboard | One static `index.html`. KPIs, chart, map and ledger are hard-coded or randomly generated. No backend |
| Power BI | Extracted `.pbix` files in the repo root. Data comes from three form-response queries |
| Documented data model | `data_model/star_schema_design.md` (emissions fact table) does **not** match the actual Power BI model (samples and monitoring facts) |
| Database | None found |
| API, authentication | None |
| Prerna's monitoring/evidence module | Not found in `main` |
| Mul OS master data, Agri-GIS | Not in this repository (Agri-GIS is only named in the README) |
| `dev` branch | Lacks the engine and dashboard; not a suitable base |

### Issues needing attention before implementation
1. **Public exposure.** The repository is public and the Pages workflow publishes the whole repository on each push to `main`. This includes the Power BI `DataModel`, which holds data rows. The owner should confirm none of it is real or confidential.
2. **Unsupported claims.** The dashboard labels hard-coded and random values "Verified".
3. **Merge before review.** `HANDOVER.md` says not to merge the engine before technical review, but `main` contains it. Please confirm the review happened.

### Engine behaviour the API must handle (tested locally, engine unchanged)
| Behaviour | API safeguard |
|---|---|
| Concurrent identical runs saved duplicate records | Serialise all engine calls with one cross-process lock |
| A non-object payload, list-type `observation_id` or list-type `units` raises an exception | Strict schema validation before the engine |
| Duplicate check ignores `project_id` | API issues globally unique observation IDs |
| Unknown keys are stored in the record | Allow-list input fields |
| `methodology_id` is used in a file search pattern (`*` is accepted) | Allow-list against `available_methodologies()` |
| Duplicate check and record IDs depend on one records folder | One persistent folder, outside the repository |

The first item should also be reported to Razin.

## 2. Proposed architecture

```mermaid
flowchart LR
  F[Field forms / Prerna module] --> API
  MOS[Mul OS master data] -->|read only| API
  GIS[Agri-GIS] -->|read| API
  DASH[dMRV dashboard / Power BI] -->|read| API
  API[FastAPI service] -->|in-process import| ENG[Calculation engine]
  ENG --> REC[(Record files: immutable)]
  API --> DB[(Approved database)]
  API --> OBJ[(Private evidence storage)]
```

**Stack:** Python 3.11, FastAPI, Pydantic v2, SQLAlchemy and Alembic, pytest. A modular monolith, not microservices.

```
api/
  main.py
  routers/    methodologies, calculation_inputs, calculations, reviews,
              monitoring_events, evidence, dashboard, gis
  schemas/    request and response models
  services/   business rules
  adapters/   engine.py, masterdata.py, storage.py, evidence.py
  auth/
  tests/
```

Each external system sits behind an adapter, so it can be connected or replaced without changing routes.

**Code location:** a separate **private** repository is recommended, using the engine at a pinned commit (submodule or CI checkout). This keeps API code and these documents off the public Pages site and leaves the engine untouched.

## 3. Module communication

### Terminology alignment (Prerna vs. calculation engine)
Prerna's monitoring model defines a **monitoring event** containing nested **observations** (one parameter and value each) linked to many **evidence** items. The calculation engine's "observation" is a flat dictionary containing all inputs for one methodology run. To avoid collision:
- **Observation** means Prerna's single-parameter measurement record inside a monitoring event.
- **Calculation input** (`calculation-input`) means the API's assembled flat payload passed to the calculation engine, built from one or more environmental observations.
  *(Note: the existing Phase 1 endpoint is `/api/v1/observations/validate`; it is mapped to `/api/v1/calculation-inputs/validate` in the target v1 design.)*

### Governance fields across records
- **Classification** (required on every event, observation, evidence item, and calculation input): `MEASURED`, `ESTIMATED`, or `SYNTHETIC`. Records classified as `SYNTHETIC` must be rejected outside `development` and `test`.
- **Quality status** (distinct from human review): `NOT_CHECKED`, `PASS`, `WARNING`, or `FAIL`. Any `FAIL` quality status on a required input observation **blocks calculation**.
- **Review statuses** (kept strictly separate across three workflows; no self-review; automated checks never imply human verification):
  - Monitoring events (and nested observations): `PENDING` / `VERIFIED`
  - Evidence items: `PENDING` / `UNDER_REVIEW` / `ACCEPTED` / `REJECTED`
  - Calculations: `PENDING` / `APPROVED` / `REJECTED` (the engine itself always writes `QA_PENDING`)

### Calculation engine
1. Client submits a monitoring event with nested observations (or, for direct methodology validation/inputs, a `calculation-input` payload); API validates classification, units, references, and quality status, and stores it (Phase 2+, not yet approved).
2. API rejects calculation requests if any linked input observation has `quality_status = FAIL`, or if `classification = SYNTHETIC` outside `development`/`test`.
3. Client requests a calculation referencing a `calculation-input`.
4. The adapter acquires one cross-process lock, builds the flat engine dictionary with a unique server-generated ID and a single `evidence_set_id` as `evidence_reference`, and calls `run_calculation(methodology_id, calculation_input, records_dir=...)`.
5. API indexes the returned record in the database. The engine's file remains the authoritative record.
6. If indexing fails, a reconciliation job re-reads the record files and indexes any missing ones.

The engine always writes `QA_PENDING`. Review decisions are stored separately by the API; records are never edited. V1 runs one API instance with a persistent disk. Scaling beyond that needs an agreed change to the engine's record storage.

### Monitoring and evidence (aligned with Prerna's draft; pending her confirmation)
Prerna's module sends monitoring events with nested observations and evidence metadata over REST (`/api/v1/monitoring-events`, `/api/v1/evidence`). Files go to private storage; the API keeps the file reference, SHA-256 hash, upload timestamp, capture timestamp, and optional GPS/CRS metadata. Multiple evidence items can be linked to one event or observation; when calling the engine (which accepts only one `evidence_reference`), the API creates an immutable **evidence set** and passes its `evidence_set_id`. Because the engine only checks that a reference is present, the API must verify that every evidence item exists and belongs to the same project and parcel.

All parameter names and units in the monitoring observation catalogue are **provisional** until agreed with Prerna and Razin.

### Dashboards and GIS
Read-only endpoints. The production dashboard stays unchanged; integration is built on a separate development copy.

## 4. Environments
| Environment | Data | Storage |
|---|---|---|
| Local / CI | Labelled demo and test fixtures | Temporary folders, disposable SQLite demo database |
| Staging | Approved non-production data | Separate database and storage |
| Production | Real data only, after approval | Approved database |

A disposable CI database is a test fixture, not a new system of record.

## 5. Delivery phases
1. **Phase 1 (implemented, awaiting test verification with engine copy):** Skeleton, test JWT authentication, role/project scoping, methodologies, validation endpoint (`/api/v1/observations/validate`). Nothing stored or calculated.
2. **Phase 2 (not approved):** Storing monitoring events, observations, calculation inputs, evidence links, and running calculations with the engine lock.
3. **Phase 3 (not approved):** Review workflows (events, evidence, calculations) and audit trail.
4. **Phase 4 (not approved):** Master data (Mul OS), dashboard, and Agri-GIS read endpoints.

## 6. Open questions and coordination

**Management**
- Which production database and hosting should be used? Does Mul OS already provide one, and an identity provider (sign-in)?
- May the API live in a private repository?
- Who approves methodologies, monitoring events, evidence, and calculation reviews?
- What is the official project ID format (`PRJ001` vs. `MBF-DMRV-2026-001` vs. `MBF-P001`)?

**Razin** *(unreachable — proceeding on provisional contract below until confirmed)*
- Provisional interface assumption: in-process import of `available_methodologies`, `load_methodology`, `validate_observation`, and `run_calculation` from `calculation_engine/` at pinned commit `7356888`.
- All engine access is isolated behind `adapters/engine.py` so future interface or versioning changes affect only the adapter.
- Engine risks are wrapped defensively in the API (cross-process lock for concurrent duplicate runs, globally unique server-generated IDs because duplicate check ignores `project_id`, strict schema validation before calling the engine, field allow-listing, and `methodology_id` allow-listing).
- Still open for Razin when reachable: formal confirmation of the interface, whether concurrency/input handling will be fixed upstream, and engine release versioning.

**Prerna** *(unreachable / workstream closed — proceeding on provisional contract from her `proposed-0.1` draft until management confirms)*
- Provisional structure: `POST /api/v1/monitoring-events` (push model) with nested `observations`, linked `evidence`, `collector_id` (no personal names), and `methodology_reference` kept distinct from engine `methodology_id`.
- Provisional parameter catalogue: map exact engine input names (`METH-001`/`002`/`003`) and Prerna's `Candidate Units` behind a configurable catalogue so official names/units can be updated without changing routes.
- Provisional `monitoring_type` enum from her SOP scopes: `soil`, `biomass`, `crop_plantation`, `water_use`, `agricultural_activity`.
- Evidence metadata includes `sha256`, `size_bytes`, `uploaded_at`, `captured_at`, `collected_by`, optional `latitude`/`longitude`/`crs`, and separate review fields (`reviewer`, `reviewed_at`).
- Still open for management when confirming: official project ID format, sample record fields, location of any referenced "existing event model", and evidence storage location.

**Mul OS / Agri-GIS owners**
- Master data schema, official project and parcel ID rules, boundary geometry format.

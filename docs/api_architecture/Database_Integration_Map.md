# Database Integration Map (draft)

**No database exists in the repository.** Nothing below should be created in a shared or production system until a database is approved. Preference: a schema inside the Mul OS database, if one exists.

## 1. Current data flow
Form responses (three queries) → Power Query → Power BI model. The static web dashboard is not connected to any of it. The engine reads and writes JSON files.

## 2. Existing Power BI model
| Table | Columns | Future source through API |
|---|---|---|
| Dim_Project | Project_Id, Project_Name | `/projects` (Mul OS) |
| Dim_Parcel | Project_Id, State_Code, District, Parcel_Id | `/projects/{id}/parcels` |
| Dim_State, Dim_District | State_Code, District | Mul OS |
| Dim_Sample_Category | Sample_Category | Reference list |
| Fact_Samples | Project_ID, Parcel_ID, Sample_Category, Date, SOC (%), Soil_pH, Water_pH, TDS, Quantity, Response_id | Observations |
| Fact_Monitoring | Project_ID, Parcel_Id, Monitoring Year, Monitoring Round, Date, Area Monitored, Survival Rate, Response_ID | Monitoring records |

## 3. Proposed logical entities (aligned with Prerna's draft; parameter names provisional)
| Entity | Key fields | Owner |
|---|---|---|
| project, parcel | master ID, name, location, boundary | Mul OS (API reads or caches only) |
| id_map | source system, source ID, master ID | API |
| monitoring_event | event_id, project_id, parcel_id, monitoring_type (provisional), monitoring_date, collector_id, classification, review_status (`PENDING`/`VERIFIED`) | Prerna's module / API |
| environmental_observation | observation_id, event_id, project_id, parcel_id, parameter_name (provisional), measured_value, unit (provisional), observation_date, data_source, observation_classification, methodology_reference, collector_id, quality_status (`NOT_CHECKED`/`PASS`/`WARNING`/`FAIL`), review_status (`PENDING`/`VERIFIED`) | Prerna's module / API |
| evidence | evidence_id, project_id, parcel_id, event_id, observation_id (optional), evidence_type, file_reference, sha256, size_bytes, captured_at, uploaded_at, collected_by, latitude, longitude, crs (provisional), classification, review_status (`PENDING`/`UNDER_REVIEW`/`ACCEPTED`/`REJECTED`), metadata | Prerna's module / API |
| evidence_set, evidence_set_item | evidence_set_id, evidence_id (groups many evidence items into one engine `evidence_reference`) | API |
| calculation_input | calculation_input_id, project_id, parcel_id, methodology_id, classification, inputs (JSON), source_system, source_record_id, source_observation_ids, evidence_set_id, submitter | API (renamed from engine "observation") |
| calculation_index | calculation_id, calculation_input_id, methodology and engine version, result (JSON), record hash, status (`QA_PENDING`) | Engine (file is authoritative) |
| event_review, evidence_review, calculation_review | entity id, decision, reviewer, comment, reviewed_at (three separate workflows; no self-review) | API |
| user_project_role | user, project, role | Mul OS or API |
| audit_log, idempotency_key | actor, action, time / key, request hash | API |

## 4. Form fields to engine inputs
Form names come from the Power Query definitions. Meanings and units need confirmation.

| Engine input | Form field | Status |
|---|---|---|
| project_id | Project_ID | ID format differs from engine examples |
| plot_id | Parcel_Id | Confirm plot equals parcel |
| project_type | None found | **Gap** |
| sample_id | Sample_ID | Available |
| soc_percent | SOC (%) | Available |
| bulk_density | Bulk Density | Confirm g/cm3 |
| soil_depth | Sampling Depth | Confirm cm and format |
| area (soil) | Total Land Area (Hectares) | Confirm it is the area the sample represents |
| sampling_date | Sampling_Date | Available |
| gravel_fraction, lab_uncertainty_percent | None found | Optional |
| monitoring_date | Date of Monitoring | Available |
| trees_planted, trees_surviving | None found | **Gap: METH-003 cannot run.** Form holds only Survival Rate(%) |
| num_trees, dbh, height, wood_density, carbon_fraction, biomass_equation | None found | **Gap: METH-001 cannot run** |
| species | Species Monitored | Confirm one species per observation |
| evidence_reference | Upload Soil Lab Report, Field Photos | Map to evidence IDs |

Do not back-calculate tree counts from a survival percentage or fill gaps with assumed values.

## 5. Other mismatches
- KPI dictionary uses acres; engine and forms use hectares. Store hectares and convert only for display, with the unit labelled.
- Project IDs appear in three formats: `PRJ001` (Power BI), `MBF-DMRV-2026-001` (engine examples), and `MBF-P001` (Prerna's draft). Mul OS should define one official format.
- `Response_ID` includes the project name, so keep it as a source reference, not a primary key.
- `star_schema_design.md` should be updated or retired.
- The satellite layer is a design document only; no NDVI data source was found.

## 6. Migration
Import only after approval: dry run in staging, row-count and ID reconciliation, rejected rows reported rather than altered. Personal fields (email, names, land and grievance details) are excluded from dashboard responses.

## 7. Demo database (development only)
`create_demo_db.py` builds a disposable SQLite database and engine record files from the repository's sample inputs. All records are fictitious and prefixed `DEMO-`. It covers a subset of section 3 and is not a system of record. The choice of production database remains open. Never import demo data into staging or production.

# Data contracts v0.1 — draft

## Common envelope (every resource)
`id: UUID; subject_id: UUID; source_system: string; source_document_id?: string; event_at: ISO8601; retrieved_at: ISO8601; recorded_at?: ISO8601; evidence_type: provider|original_lab|patient_report|wearable|derived; review_status: verified|unverified|conflicted|superseded; ingestion_batch_id: UUID; original_unit?: string; notes?: string; source_locator?: string; updated_at: ISO8601`.

## Core entities
- `PatientProfile`: minimal pseudonymous identifier, preferences, time zone, consent scopes; demographics only if necessary.
- `Observation`: LOINC/code, display, numeric/string value, unit (UCUM), effective time, reference interval low/high and comparator, assay/method, device, abnormal flag from source (never invented), status.
- `MedicationStatement`: RxNorm/code, display, dose, strength, route, frequency, start/end, prescriber, patient-confirmed-taking status, source type, last reconciled date. Keep separate from `MedicationRequest`/prescription history.
- `Condition`: code/system, display, clinical status, onset, verification status, source date, evidence, user-confirmed/not-current overrides.
- `Encounter`, `Procedure`, `ImagingStudy`, `Immunization`, `AllergyIntolerance`, `DocumentReference`.
- `WearableSample`: metric, timestamp, value, unit, device, coverage, aggregation window and aggregation method.
- `ChangeEvent`: before/after references, source, reason, timestamp, actor, approval, audit ID.
- `SourceConnection`: source type, connection state, last successful sync, last observation date, consent scope, failure status. Never expose access tokens in API responses.

## Read-only REST draft
`GET /v1/dashboard/summary?range=90d`; `GET /v1/observations?code=&from=&to=`; `GET /v1/conditions`; `GET /v1/medications?status=`; `GET /v1/documents?q=&type=&from=`; `GET /v1/timeline`; `GET /v1/sources/status`; `GET /v1/search?q=&types=`; `GET /v1/reports/preview?kind=`. All require user auth in production.

## Proposed MCP read tools
`get_dashboard_summary(range)`, `search_health_records(query, types, from, to)`, `get_lab_trends(code, from, to)`, `list_medications(status)`, `get_medication_history(id)`, `list_conditions(status)`, `get_wellness_trends(metric, from, to)`, `get_medical_timeline(from, to)`, `get_source_status()`, `prepare_physician_report(kind)`. Write tools excluded until explicit approval.

## Normalization rules
Preserve source value/unit/method; only calculate normalized unit in a separate field with documented conversion. Never merge point-of-care and reference laboratory results without labeling. Source links must be real, permission-checked and resolvable. Wearable missing days are missing, not zero. No aggregate "health score" without validated clinical basis.

## Sample JSON (synthetic)
```json
{"id":"11111111-1111-4111-8111-111111111111","subject_id":"22222222-2222-4222-8222-222222222222","source_system":"synthetic-lab","event_at":"2026-09-15T10:00:00-04:00","retrieved_at":"2026-10-16T12:00:00-04:00","evidence_type":"derived","review_status":"unverified","code":"LDL-C","value":84,"unit":"mg/dL","reference_interval":{"upper":100,"upper_comparator":"<"},"is_synthetic":true}
```
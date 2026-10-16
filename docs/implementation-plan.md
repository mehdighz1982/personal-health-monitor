# Prioritized roadmap and acceptance criteria

| Milestone | Deliverables | Acceptance criteria | Status |
|---|---|---|---|
| M0 — inventory & architecture | Asset inventory, trust boundaries, schema, security gates, user decisions | Distinguish Project/Library/Health from custom app; no unapproved PHI transfer | Draft complete |
| M1 — synthetic read-only prototype | Responsive tabs, KPIs, searchable labs/records, synthetic charts, timeline, source status | Opens on mobile and desktop; all navigation and filters functional; clearly labeled synthetic; no network calls | Initial HTML demo complete |
| M2 — repository + production UI scaffold | Private GitHub repo, React/TS, tests, CI, design system, accessible components | CI green; private visibility verified; no PHI or secrets; keyboard navigation | Pending repository |
| M3 — secure backend skeleton | API, OAuth, tenant isolation, audit, rate limits, mock adapter, OpenAPI | Authz tests prevent cross-user access; audit verified; zero production data | Pending |
| M4 — MCP / ChatGPT interface | Remote MCP read tools and optional Apps SDK widget | Works in supported ChatGPT web environment; identical read results as web app; documented mobile limitation | Pending eligibility and server |
| M5 — approved ingestion pilot | One approved dataset, source provenance, idempotent import, freshness and conflict UI | Explicit user consent; source-to-record traceability; no silent overwrites; backup tested | Blocked on approvals |
| M6 — wearables + providers | Additional individually approved connectors, scheduling, retries, source status | Coverage and sync timestamps visible; partial failures surfaced; no unsupported claims of live data | Blocked |
| M7 — reports + monitor integration | Physician PDF, CSV export, change detection, task handoff | Accurate dated sources, controlled export, no duplicate task; notification behavior verified | Blocked |

## Definition of done
Unit, integration, accessibility and security tests; no PHI in logs; all source dates visible; documented recovery; rollback; user acceptance; working on iPhone browser and desktop.

## User decisions required
A. Choose/create a private GitHub repo (suggest `personal-health-monitor`).
B. Choose deployment platform/region and data-hosting model before real-data use.
C. Confirm whether standalone secure health database is acceptable or app must stay read-only with approved exports.
D. Authorize each provider/wearable import separately.
E. Confirm account/plan capability for custom MCP and whether web-only plugin support is acceptable.
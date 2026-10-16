# Personal Health Monitor — Starter package (2026-10-16)

**Status:** Architecture + synthetic, read-only HTML prototype. No real medical data. No backend or network calls.

## Open the prototype
Open `prototype/index.html` in a browser. It is a local static file with working navigation tabs, search/filter inputs, charts, responsive layouts and synthetic records. No installation or login is required for the demo.

## Intended production shape
A private responsive web/PWA interface, plus optional ChatGPT Apps SDK/MCP interface, backed by one authenticated health-data API. The ChatGPT Project and Library remain independent of the application's storage until a supported ingestion pathway is explicitly approved.

## Documents
- `docs/architecture.md`: components, trust boundaries, integration assumptions.
- `docs/data-contracts.md`: data schemas, provenance, API/tool proposals.
- `docs/security.md`: threat model and privacy gates.
- `docs/implementation-plan.md`: milestones and acceptance criteria.
- `AGENTS.md`: instructions for Codex.
- [GitHub Issues](https://github.com/mehdighz1982/personal-health-monitor/issues): six tracked implementation issues.

## Work architecture handoff
- `docs/integration-feasibility.md`: verified integration boundaries and approvals.
- `docs/decisions.md`: pending user decisions.
- `docs/work-to-codex-handoff.md`: exact first Codex milestone and acceptance checklist.
- `docs/validation.md`: prototype validation scope.

## Handoff
The private GitHub repository is **mehdighz1982/personal-health-monitor** (verified 2026-10-16). Connect this repository to Codex Cloud. Do not upload the real `/Health/` or `/Health/Personal Health Monitor/` documents to GitHub.
# Work → Codex handoff
Date: 2026-10-16 | Scope: M2 synthetic-only implementation

## Canonical references
- Project: https://chatgpt.com/g/g-p-6aa8765a13fc8191a662ce2025c27a8d
- Library medical records (NOT in GitHub): `/Health/Personal Health Monitor/`
- Existing daily monitor task ID: `6ad22bde17c88191834513dd2eefa64a`
- Private source repository: https://github.com/mehdighz1982/personal-health-monitor

## Read first
`README.md`, `AGENTS.md`, `docs/architecture.md`, `docs/data-contracts.md`, `docs/security.md`, `docs/implementation-plan.md`, `docs/integration-feasibility.md`, `docs/decisions.md`, and open GitHub issues.

## First milestone (M2)
Implement typed React/TypeScript with Vite unless justified otherwise. Port `prototype/index.html` to accessible components, persistent navigation, lab search/filter, medications, conditions, timeline, wellness charts and source status. Synthetic fixtures ONLY. Add Vitest, Playwright or equivalent browser tests, typecheck, lint, accessibility and dependency/secret scans, and GitHub Actions CI. Responsive at 390px and desktop.

## Acceptance
- Repository remains private; no real PHI, tokens, identifiers or logs
- Navigation, search, filters and charts work; metrics conspicuously labeled synthetic
- Date-range controls functional or explicitly disabled, never misleading
- Source status distinguishes missing/stale/verified
- Unit/browser/a11y/security checks pass; PR includes screenshots and test results

## Stop and request approval before
Real data import, production credentials, server deployment, storage architecture change, analytics, Apple Health/Oura/provider integrations, plugin publication, or write operations.

## Paste into Codex
Read AGENTS.md and docs/work-to-codex-handoff.md. Implement only M2 synthetic read-only React/TypeScript dashboard. Preserve the existing HTML prototype as reference. Use a feature branch, tests and PR. Do not touch real health data or deploy.
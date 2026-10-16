# Decisions and approval gates
Date: 2026-10-16

## Established
- Private software repository: https://github.com/mehdighz1982/personal-health-monitor (visibility verified private).
- One React/TypeScript responsive web/PWA; optional ChatGPT MCP UI backed by the same authenticated API.
- Synthetic read-only first. No PHI, real connectors, hosted telemetry, or deployment.

## Requires explicit user approval
1. Production host, region, authentication provider and key management.
2. Whether identifiable medical records may be copied outside ChatGPT Health/Library; retention, deletion, backups and encryption.
3. Each specific ingestion source (provider, HealthKit, Oura, Library export), consent scopes and destinations.
4. Plugin installation, eligibility and supported ChatGPT clients.
5. Write-backs, exports, alerts and any clinical data modification permissions.

Do not transfer real health records or credentials to GitHub or an external service.
# Architecture Decision Record 001 — Dual-interface health workspace
Date: 2026-10-16 · Status: proposed, pending user approval

## Goals
Persistent, responsive health dashboard on mobile/desktop; optional ChatGPT plugin; searchable records, medications, labs, trends, provenance, reports, and monitoring. No dependence on a local computer.

## Components
1. **Frontend:** React + TypeScript responsive web application, installable PWA when feasible; tabs: overview, conditions, medications, labs, cardiovascular, metabolic/weight, sleep/activity, timeline, documents, reports, sources/status. Read-only by default.
2. **Optional ChatGPT UI:** Apps SDK widget and remote MCP server using the same backend. Do not assume mobile custom-MCP support; mobile access is provided by web/PWA.
3. **Backend:** TypeScript API (Fastify or equivalent), OpenAPI contracts, resource-level authorization, ingestion adapters, analytics and reporting services. Deploy in a managed cloud environment only after approval.
4. **Storage:** encrypted managed relational database (PostgreSQL), object storage for encrypted originals if explicitly authorized; normalized event/observation tables, immutable raw-source references, append-only audit and change log.
5. **Data adapters:** initially synthetic fixtures; later approved FHIR R4/SMART-on-FHIR, provider-authorized export, HealthKit-mediated mobile import, Oura developer API/export, and explicit Library exports if technically supported. Each adapter is independently consented and tested.
6. **Orchestration:** backend scheduled ingestion and event reconciliation only after deployment and consent. Existing ChatGPT scheduled task remains separate until a supported integration is verified.

## Trust boundaries
- ChatGPT Project context and Library are **not** automatically accessible to the standalone backend or custom MCP server.
- The connected Health tool is usable in the current ChatGPT conversation, but its access **cannot be assumed** to transfer to a custom plugin.
- GitHub holds only code, schemas and synthetic fixtures, never medical records, provider tokens or production secrets.
- Browser/mobile and ChatGPT widget authenticate independently against the backend; server validates all scopes and row ownership.

## Data flow
Approved source -> authenticated import adapter -> raw evidence metadata -> canonical normalized record with provenance and conflict state -> API -> web/PWA or MCP -> user. Write-back to original providers is excluded from MVP. Changes to Library are not implied by app changes.

## Reconciliation
Never infer current medication from an old EHR active flag; preserve historical orders. Each measurement includes source, observation time, ingestion time, unit, original method, reference interval, confidence and review status. Preserve duplicates until resolved. Display stale/partial coverage visibly.

## MVP boundaries
Read-only; synthetic data only. No production connection, no external PHI transfer, no diagnosis/treatment automation, no shared login, no publication. Use approved architecture review before any real import.

## Deployment decision gate
User chooses host, region, authentication provider, encryption/key management, backup policy, retention/deletion and whether a separate health-data repository is acceptable. Do not deploy or ingest real data until signed off.

## Compatibility check
As of 2026-10-16, OpenAI help documents describe custom MCP connections as web-only and plan/workspace gated. Revalidate before plugin release. App should remain fully useful through standalone responsive web interface.
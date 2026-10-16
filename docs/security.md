# Security and privacy requirements v0.1

## Non-negotiable launch gates
1. Written user approval for each real data source and destination; identify processor, hosting region, retention and deletion process.
2. Authentication: OIDC/OAuth 2.1 with PKCE for browser, short-lived sessions, MFA supported, account recovery plan; MCP client OAuth where applicable. Do not store tokens in browser localStorage.
3. Authorization: deny-by-default, subject-scoped queries, least-privilege read scopes for MVP, no unreviewed bulk export.
4. Encryption: TLS in transit, encrypted database/object storage, managed keys, secrets manager, credential rotation.
5. Privacy: no PHI in GitHub, synthetic test fixtures, CI logs, issue titles, telemetry, error traces or public preview sites.
6. Audit: append-only logs for imports, record views, exports, modifications and consent; no sensitive values in logs.
7. Data quality: explicit last sync, source provenance, conflict flags, medication verification, incomplete-day handling.
8. Supply chain: pinned dependencies, secret scanning, dependency scanning, tests, signed deployment provenance where supported.
9. Retention: encrypted backups, tested restoration, user-requested export/deletion workflow, defined retention windows.
10. Threat model: prompt injection from provider notes, malicious document content, cross-user data leakage, compromised OAuth tokens, SSRF, insecure document URLs, replayed ingestion, unauthorized exports, leaked health screenshots.

## Phase gates
- Phase 0: synthetic only; no backend; no medical-data processing outside ChatGPT.
- Phase 1: code and synthetic UI in private GitHub, private previews only.
- Phase 2: choose hosting/security posture, complete threat model and approval; verify access method per provider.
- Phase 3: limited read-only import of one approved dataset; audit and reconcile before expansion.
- Phase 4: consider controlled writes only with explicit approval and verified backups; never automatically change prescribed treatment.

## Legal/compliance review
Personal health information is highly sensitive. Do not assume a given cloud platform or ChatGPT plan is covered by a HIPAA BAA. If HIPAA or other laws apply, obtain professional review and appropriate agreements before storing protected data.
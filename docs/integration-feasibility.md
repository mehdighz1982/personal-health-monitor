# Integration feasibility and authorization register
Date: 2026-10-16 | Status: architecture review, NOT production access

| Source | Available in ChatGPT conversation | Available to independent app | Proposed pathway | Gate |
|---|---|---|---|---|
| ChatGPT Library `/Health/Personal Health Monitor/` | Authorized file tools | No verified direct external API | Explicit approved export/import | Never claim folder auto-sync |
| Project chats / project-only memory | Project session context | No verified programmatic read | Manually curated non-sensitive specs | Do not scrape chats |
| Health connected providers | Health connector | Permissions do not transfer | Provider-authorized FHIR/SMART or approved export | Per-provider verification and approval |
| Apple Health | Selected metrics in ChatGPT Health | No inherited backend access | iOS HealthKit bridge with permission or approved export | Feasibility and consent |
| Oura | Selected reports / synced metrics | No inherited backend access | Oura API if available, or approved export | API scope review |
| Original PDFs and images | Library tools | Not directly mounted | Explicit authorized import | Provenance and privacy |
| Scheduled task | Exists separately | No verified direct app hook | Preserve task until integration validated | No assumed task-to-app sync |
| GitHub | Connected | Software repository | Private repo, synthetic data only | No PHI or secrets |

Five connected providers were verified in the Work session: Inova, Kaiser Mid-Atlantic, MedStar, Pomona Valley and CVS MinuteClinic. Last reported sync: 2026-10-15. No patient identifiers or medical data belong in GitHub.

**Conclusion:** No production ingestion is approved or implemented. First milestone is synthetic-only. Mobile access is via responsive web/PWA; ChatGPT plugin support must be tested separately.
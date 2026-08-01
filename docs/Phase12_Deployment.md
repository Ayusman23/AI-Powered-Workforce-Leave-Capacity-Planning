# Phase 12 — Deployment
## Project: AI-Powered Workforce Leave & Capacity Planning

---

## 1. Prerequisites

- SAP BTP subaccount with **ABAP Environment (Steampunk)** entitlement
- SAP Business Application Studio dev space (ABAP Cloud Development type)
- SAP Cloud Identity Services configured for user authentication
- BTP Destination configured: `AI_CORE_GENAI_HUB` pointing to SAP Generative AI Hub endpoint, auth type OAuth2ClientCredentials
- Communication Arrangement for outbound AI HTTP calls
- Git repository initialized and connected to Business Application Studio (abapGit)

## 2. Deployment Steps

1. **Create ABAP Cloud Project** in Business Application Studio, connected to the target BTP ABAP Environment system.
2. **Import via abapGit**: pull `src/cds`, `src/behavior`, `src/classes`, `src/services` packages into a customer development package `ZLEAVE_CAPACITY`.
3. **Activate objects in dependency order**:
   - Domains/Data Elements → Database Tables → Interface CDS → Projection CDS → Metadata Extensions → Behavior Definitions → Behavior Implementations → Service Definition → Service Binding.
4. **Configure the AI Destination** in BTP Cockpit → Connectivity → Destinations: `AI_CORE_GENAI_HUB`.
5. **Set Custom Business Configuration** `AI_SERVICE_MODE = GENAI` (or `MOCK` for staging/dev systems without AI Hub access).
6. **Publish the Service Binding** and assign to the relevant Business Catalogs.
7. **Create/Assign Business Roles** (`Z_BR_EMPLOYEE`, `Z_BR_MANAGER`, `Z_BR_HR_ADMIN`, `Z_BR_SYS_ADMIN`) to Role Collections, and map to IAS groups.
8. **Deploy Fiori app tiles** to SAP Build Work Zone site, grouped by role-based launchpad groups.
9. **Run integration test suite** (Phase 11) against the deployed system before go-live sign-off.

## 3. Configuration Checklist

- [ ] `AI_SERVICE_MODE` set per environment (MOCK in Dev, GENAI in QA/Prod)
- [ ] Destination `AI_CORE_GENAI_HUB` connectivity test passes
- [ ] Prompt template rows populated in `ZAI_PROMPT_TEMPLATE`
- [ ] Leave balance initial load completed via CSV migration (Phase 3 tables)
- [ ] Business roles assigned to correct IAS groups
- [ ] Application Log object registered for AI failure logging

## 4. Verification

- Smoke test: create → submit → approve a leave request end-to-end in QA.
- Confirm AI recommendation appears within SLA (<5s) or gracefully falls back.
- Confirm dashboard tiles render correct headcount/absence numbers against seeded test data.
- Confirm authorization boundaries (Phase 10 checklist) hold in the deployed system, not just unit tests.

## 5. Troubleshooting

| Symptom | Likely Cause | Resolution |
|---|---|---|
| AI recommendation always `REVIEW`/`MOCK` in Prod | `AI_SERVICE_MODE` not switched from MOCK, or destination misconfigured | Verify config table row and destination connectivity test |
| 403 on submit action | Business role not assigned / role collection not mapped to IAS group | Check BTP Cockpit role collection assignment |
| List Report empty for Manager | `_Employee.ManagerId` scoping filter misaligned with org data | Verify `ZEMPLOYEE.MANAGER_ID` data migration correctness |
| Draft not activating | Missing `strict(2)` compliance issue in behavior definition | Check ABAP Cloud syntax check messages in ADT |

---

**Next:** Phase 13 — Documentation (see README.md).

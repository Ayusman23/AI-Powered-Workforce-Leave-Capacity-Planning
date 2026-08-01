# Phase 2 — Solution Architecture
## Project: AI-Powered Workforce Leave & Capacity Planning

---

## 1. Enterprise Architecture Overview

The solution follows SAP's **Clean Core** paradigm: all custom logic lives in the SAP BTP ABAP Environment (Steampunk), exposed via released public APIs only, with zero core modification. AI is a decoupled, replaceable service layer — never embedded directly in behavior logic.

```
┌─────────────────────────────────────────────────────────────┐
│                     SAP Fiori Launchpad                      │
│         (Employee / Manager / HR Apps - Fiori Elements)      │
└───────────────────────────┬───────────────────────────────────┘
                             │ OData V4
┌───────────────────────────▼───────────────────────────────────┐
│                    SAP BTP ABAP Environment                   │
│  ┌───────────────┐ ┌────────────────┐ ┌────────────────────┐ │
│  │  Service Layer │ │  RAP Behavior   │ │  CDS View Layer     │ │
│  │  (Service Def/ │ │  (Actions, Det, │ │  (Interface/Proj/   │ │
│  │   Binding)      │ │  Validations)   │ │   Consumption)      │ │
│  └───────────────┘ └────────┬───────┘ └────────────────────┘ │
│                              │                                  │
│                     ┌────────▼────────┐                        │
│                     │  AI Integration  │                        │
│                     │  Layer (HTTP     │──────┐                 │
│                     │  Client Proxy)   │      │                 │
│                     └─────────────────┘      │                 │
└────────────────────────────────────────────────┼────────────────┘
                                                   │ HTTPS / REST
                                       ┌───────────▼────────────┐
                                       │  SAP Generative AI Hub  │
                                       │  (or Mock AI Service)   │
                                       └─────────────────────────┘
```

## 2. SAP BTP Architecture

| Layer | Component |
|---|---|
| Identity | SAP Cloud Identity Services (IAS) |
| Development | SAP Business Application Studio |
| Runtime | SAP BTP ABAP Environment |
| UI Hosting | SAP Build Work Zone / Fiori Launchpad |
| AI | SAP Generative AI Hub (via Destination service) |
| Connectivity | BTP Destination Service (for outbound AI calls) |
| Monitoring | SAP Cloud ALM |

## 3. SAP Generative AI Architecture

- The AI layer is **not** invoked synchronously inside a validation (which would block the transaction). It runs as an asynchronous **RAP determination** triggered `on save` after submission, calling out via an HTTP client class implementing a defined `zif_ai_capacity_service` interface.
- Two implementations of the interface exist:
  - `zcl_ai_capacity_service_genai` — real SAP Generative AI Hub call.
  - `zcl_ai_capacity_service_mock` — deterministic mock for local dev/test.
- Selection is done via a Custom Business Configuration switch, not hardcoded — Clean Core compliant.
- Prompt templates are stored as CDS-based configuration entities, not hardcoded strings, so business users can tune wording without a transport.

## 4. RAP Architecture

- **Development model**: Managed RAP, unmanaged only where draft + async AI callback requires custom save sequencing (behavior implementation in Phase 6 explains this).
- Root entity: `LeaveRequest`. Child/dependent: `LeaveApproval History`, `AICapacityRecommendation`.
- Draft-enabled root for employee self-service edit-before-submit experience.

## 5. Application Layers

| Layer | Responsibility |
|---|---|
| Interface CDS (`I_*`) | Reuse-focused, source of truth for data model |
| Projection CDS (`Z_C_*` / `Z_UI_*`) | Consumption/UI-facing, OData exposure |
| Behavior Definition/Implementation | Business logic, validations, determinations, actions |
| Service Definition/Binding | OData V4 exposure |
| AI Integration Class | Encapsulated external call, interface-driven |
| Fiori Elements | List Report + Object Page per role |

## 6. Database Design (Summary — full detail in Phase 3)

Core tables: `ZLEAVE_REQUEST`, `ZLEAVE_BALANCE`, `ZLEAVE_APPR_HIST`, `ZAI_RECOMMENDATION`, `ZDEPARTMENT`, `ZEMPLOYEE`.

## 7. Entity Relationship Diagram (textual)

```
Employee (1) ───< (N) LeaveRequest (1) ───< (N) LeaveApprovalHistory
Employee (1) ───  (1) LeaveBalance
LeaveRequest (1) ───< (N) AICapacityRecommendation
Department (1) ───< (N) Employee
Department (1) ───  (1) CapacitySnapshot (derived/view, not stored)
```

## 8. Sequence Diagram — Submit & AI Recommend

```
Employee → Fiori App: Submit Leave Request
Fiori App → OData Service: POST /LeaveRequest
OData Service → RAP Behavior: create + validation
RAP Behavior → RAP Determination (on save): trigger AI call
RAP Determination → AI Integration Class: getRecommendation()
AI Integration Class → SAP GenAI Hub: HTTPS request
SAP GenAI Hub → AI Integration Class: recommendation JSON
AI Integration Class → RAP: persist AICapacityRecommendation
RAP → OData Service: 201 Created
Manager → Fiori App: Open Object Page (sees recommendation)
Manager → OData Service: PATCH (Approve/Reject action)
```

## 9. Folder Structure

```
project2-leave-capacity/
├── docs/
│   ├── Phase1_Business_Requirements.md
│   ├── Phase2_Solution_Architecture.md
│   ├── Phase3_Database_Design.md
│   ├── Phase4_CDS_Views.md
│   ├── Phase5_Behavior_Definitions.md
│   ├── Phase6_Behavior_Implementation.md
│   ├── Phase7_Service_Layer.md
│   ├── Phase8_SAP_Fiori_Elements.md
│   ├── Phase9_SAP_Generative_AI_Integration.md
│   ├── Phase10_Authorization.md
│   ├── Phase11_Testing.md
│   ├── Phase12_Deployment.md
│   └── README.md
├── src/
│   ├── cds/
│   │   ├── interface/
│   │   ├── projection/
│   │   └── metadata_extensions/
│   ├── behavior/
│   ├── classes/
│   │   └── ai_integration/
│   ├── services/
│   └── fiori/
├── tests/
│   ├── unit/
│   └── integration/
├── images/
│   └── architecture/
└── configuration/
    └── ai_service_switch.md
```

## 10. Architectural Decisions & Rationale

| Decision | Rationale |
|---|---|
| Draft-enabled managed RAP | Employees need safe multi-step edit before formal submission |
| AI call in `on save` determination, not validation | Validations must be fast/synchronous; AI calls are latency-prone and must not block persistence |
| Interface-driven AI service (`ZIF_AI_CAPACITY_SERVICE`) | Enables mock substitution without touching behavior logic — testability and Clean Core extensibility |
| Configuration-driven AI switch | Avoids hardcoding environment-specific behavior, upgrade-safe |
| Separate `AICapacityRecommendation` child entity | Keeps AI output auditable and versioned rather than overwriting a single field |
| RBAC enforced in Behavior Definition `authorization` clause | Security cannot rely on UI-only enforcement |

---

**Next:** Phase 3 — Database Design.

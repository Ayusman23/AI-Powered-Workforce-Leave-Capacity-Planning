# AI-Powered Workforce Leave & Capacity Planning

Enterprise leave request and approval application built on **SAP BTP ABAP Environment**, using **RAP**, **CDS Views**, **OData V4**, and **SAP Fiori Elements**, with **SAP Generative AI Hub** integration for capacity-aware approval recommendations. Built following **SAP Clean Core** principles — zero core modification, fully upgrade-safe.

## Contents

| Phase | Document |
|---|---|
| 1 | [Business Requirements](Phase1_Business_Requirements.md) |
| 2 | [Solution Architecture](Phase2_Solution_Architecture.md) |
| 3 | [Database Design](Phase3_Database_Design.md) |
| 4 | [CDS Views](Phase4_CDS_Views.md) |
| 5 | [Behavior Definitions](Phase5_Behavior_Definitions.md) |
| 6 | [Behavior Implementation](Phase6_Behavior_Implementation.md) |
| 7 | [Service Layer](Phase7_Service_Layer.md) |
| 8 | [SAP Fiori Elements](Phase8_SAP_Fiori_Elements.md) |
| 9 | [SAP Generative AI Integration](Phase9_SAP_Generative_AI_Integration.md) |
| 10 | [Authorization](Phase10_Authorization.md) |
| 11 | [Testing](Phase11_Testing.md) |
| 12 | [Deployment](Phase12_Deployment.md) |

## Architecture at a Glance

```
Fiori Elements Apps → OData V4 → RAP Behavior → CDS Views → HANA
                                       ↓
                          AI Integration Layer (interface-driven)
                                       ↓
                  SAP Generative AI Hub  |  Mock Service (dev/fallback)
```

## Business Workflow

```
Employee submits leave → Validation → AI capacity analysis →
Manager decision (with AI insight) → HR confirmation → Calendar updated
```

## Key Design Principles

- **Clean Core**: no modifications to SAP standard objects; all extensions in customer namespace `Z*`.
- **AI as a replaceable service**: `ZIF_AI_CAPACITY_SERVICE` interface decouples business logic from any specific AI provider — swap GenAI Hub for SAP AI Core later without touching behavior code.
- **Server-side authorization**: every action is authorization-checked in the behavior implementation, not only hidden in the UI.
- **Graceful AI degradation**: if the AI service is unreachable, the workflow proceeds with a flagged "Review" recommendation rather than blocking business process.

## Roles

| Role | Capability |
|---|---|
| Employee | Create/submit own leave requests |
| Manager | Approve/reject direct reports' requests, sees AI insight |
| HR Administrator | Org-wide visibility, override authority, reporting |
| System Administrator | AI service configuration, security setup |

## Getting Started (Developer)

1. Read Phase 1–2 for business and architecture context.
2. Clone this repo into SAP Business Application Studio.
3. Follow [Phase 12 Deployment](Phase12_Deployment.md) to activate objects in order.
4. Set `AI_SERVICE_MODE = MOCK` for local development (no AI Hub credentials required).
5. Run the ABAP Unit test classes described in [Phase 11](Phase11_Testing.md).

## API Documentation

Service metadata is self-describing via the OData V4 `$metadata` endpoint once deployed:
`/sap/opu/odata4/sap/z_ui_leave_request_o4/srvd/sap/z_ui_leave_request_o4/0001/$metadata`

See [Phase 7](Phase7_Service_Layer.md) for entity/action reference.

## User Guide (Summary)

- **Employees**: Launchpad → "My Leave Requests" → New → fill dates/type/reason → Submit.
- **Managers**: Launchpad → "Team Approvals" → open a pending request → review AI insight → Approve/Reject.
- **HR**: Launchpad → "Workforce Capacity Dashboard" for org-wide visibility; use "HR Override" on an individual request when needed, with justification.

## Technical Documentation

Full technical detail — data model, CDS annotations, behavior logic, AI integration internals, authorization design, test strategy, and deployment runbook — is captured across Phases 1–12 above.

---
*Project 2 of 3 — Enterprise SAP BTP Portfolio*

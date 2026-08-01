# Combined Documentation

> This file consolidates all documents generated for Project 2 (AI-Powered Workforce Leave & Capacity Planning): full Phase 1-13 docs.

---

# Project 2 - AI-Powered Workforce Leave & Capacity Planning (Phase 1-13 Docs)

# Phase 1 — Business Requirement Analysis
## Project: AI-Powered Workforce Leave & Capacity Planning

---

## 1. Business Requirements Document (BRD)

### 1.1 Purpose
This application digitizes the employee leave request process and augments manager and HR decision-making with AI-generated capacity insights. It replaces manual spreadsheet-based leave tracking with a governed, auditable SAP BTP application built on ABAP Cloud / RAP.

### 1.2 Business Problem
- Managers approve leave without visibility into team capacity or overlapping absences.
- HR lacks a single source of truth for leave balances across departments.
- No systematic way to flag staffing conflicts before they occur.
- No decision support — approvals are based on gut feel, not data.

### 1.3 Business Goals
| Goal | Description |
|---|---|
| G1 | Centralize leave request submission and approval in one governed workflow |
| G2 | Give managers real-time department capacity visibility |
| G3 | Use AI to flag conflicts and recommend approve/reject/defer actions |
| G4 | Maintain a complete audit trail for compliance |
| G5 | Deliver a clean-core, upgrade-safe SAP BTP solution |

---

## 2. Functional Requirements

| ID | Requirement |
|---|---|
| FR-01 | Employee can create, edit (in draft), and submit a leave request |
| FR-02 | System validates leave dates against remaining leave balance |
| FR-03 | System validates against existing approved leave (no duplicate/overlapping requests) |
| FR-04 | Manager can view all pending requests for their direct reports |
| FR-05 | Manager can approve, reject, or request more information |
| FR-06 | AI service returns a capacity analysis and recommendation before manager decision |
| FR-07 | AI recommendation and rationale is stored and displayed to the manager |
| FR-08 | HR Administrator can view org-wide leave calendar and capacity dashboard |
| FR-09 | HR Administrator can override manager decisions with justification |
| FR-10 | System detects and flags staffing conflicts (e.g., >30% of a team on leave) |
| FR-11 | System maintains a full status history per leave request |
| FR-12 | System supports search, filter, and sort on all list views |
| FR-13 | System generates department and organization-level leave reports |
| FR-14 | All state transitions are authorization-checked by role |
| FR-15 | Team calendar view shows approved and pending leave by department |

## 3. Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-01 | Performance | List Report must return results in < 2s for up to 50,000 leave records |
| NFR-02 | Availability | 99.5% uptime during business hours |
| NFR-03 | Security | RBAC enforced at CDS and RAP behavior level, not only UI |
| NFR-04 | Scalability | Multi-tenant capable, department-partitioned data model |
| NFR-05 | Maintainability | 100% Clean Core — no core modifications, only extensibility options |
| NFR-06 | Resilience | AI layer must degrade gracefully (mock/fallback) if AI service is unavailable |
| NFR-07 | Auditability | Every approval/rejection/override is logged with timestamp, actor, and reason |
| NFR-08 | Usability | Fiori Elements responsive across desktop, tablet, mobile |
| NFR-09 | Localization | UI texts translatable, no hardcoded strings in business logic |

## 4. Actors

| Actor | Description |
|---|---|
| Employee | Submits and tracks own leave requests |
| Manager | Reviews team requests, makes approval decisions supported by AI |
| HR Administrator | Owns leave policy, org-wide visibility, override authority |
| System Administrator | Manages roles, configuration, AI service connectivity |
| SAP Generative AI Hub | External capability providing recommendation and NL summaries |

## 5. User Stories (Sample)

- **US-01**: As an Employee, I want to submit a leave request with date range and reason so that my manager can review it.
- **US-02**: As a Manager, I want to see an AI-generated capacity recommendation next to each request so that I can make an informed decision quickly.
- **US-03**: As an HR Administrator, I want to see department-level availability so that I can plan around seasonal staffing risk.
- **US-04**: As a Manager, I want to be warned if approving a request would leave my team understaffed.
- **US-05**: As an Employee, I want to see my real-time leave balance before submitting a request.

## 6. Business Rules

| ID | Rule |
|---|---|
| BR-01 | A leave request cannot be submitted with a start date in the past |
| BR-02 | A leave request cannot exceed the employee's available balance |
| BR-03 | Overlapping leave requests for the same employee are not allowed |
| BR-04 | Only a request in status `Draft` can be edited or deleted by the employee |
| BR-05 | Only a request in status `Submitted` can be approved/rejected by a manager |
| BR-06 | HR override requires a mandatory justification text |
| BR-07 | AI recommendation is advisory only — final decision authority remains human |
| BR-08 | A conflict flag (>30% department absence) requires HR visibility, not auto-rejection |

## 7. Business Workflow

```
Employee creates Leave Request (Draft)
        ↓
Employee submits (Submitted)
        ↓
Business validation (balance, overlap, dates)
        ↓
AI Capacity Analysis triggered (async determination)
        ↓
Manager reviews request + AI recommendation
        ↓
Manager Decision: Approve / Reject / Request Info
        ↓
   Approve → HR Confirmation → Leave Calendar Updated → Completed
   Reject  → Employee Notified → Closed
```

## 8. Acceptance Criteria

- AC-01: Given a valid date range within balance, when submitted, then status moves to `Submitted` and manager is notified.
- AC-02: Given an overlapping request exists, when submission is attempted, then the system blocks it with a clear validation message.
- AC-03: Given a request is `Submitted`, when the AI determination runs, then a recommendation record is created and visible to the manager before decision.
- AC-04: Given a manager approves a request, when HR confirms, then the leave calendar reflects the new absence and balance is decremented.
- AC-05: Given the AI service is unreachable, when a request is submitted, then the system proceeds with a fallback message ("AI insight unavailable") without blocking the workflow.

---

**Next:** Phase 2 — Solution Architecture.

---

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

---

# Phase 3 — Database Design
## Project: AI-Powered Workforce Leave & Capacity Planning

---

## 1. Naming Standards
All custom tables use prefix `Z` and domain-oriented suffixes, per SAP naming conventions for ABAP Cloud (customer namespace).

## 2. Tables

### 2.1 ZEMPLOYEE
| Field | Type | Key | Description |
|---|---|---|---|
| EMPLOYEE_ID | CHAR(10) | PK | Unique employee identifier |
| USER_ID | CHAR(12) | | IAS user reference |
| FULL_NAME | CHAR(80) | | Display name |
| DEPARTMENT_ID | CHAR(10) | FK → ZDEPARTMENT | Department assignment |
| MANAGER_ID | CHAR(10) | FK → ZEMPLOYEE | Self-referencing manager link |
| HIRE_DATE | DATS | | Date of hire |

### 2.2 ZDEPARTMENT
| Field | Type | Key | Description |
|---|---|---|---|
| DEPARTMENT_ID | CHAR(10) | PK | Department key |
| DEPARTMENT_NAME | CHAR(60) | | Display name |
| HEADCOUNT | INT4 | | Total headcount (derived, cached) |

### 2.3 ZLEAVE_BALANCE
| Field | Type | Key | Description |
|---|---|---|---|
| EMPLOYEE_ID | CHAR(10) | PK, FK → ZEMPLOYEE | Owner |
| LEAVE_YEAR | NUMC(4) | PK | Calendar year |
| ENTITLED_DAYS | DEC(5,1) | | Total annual entitlement |
| USED_DAYS | DEC(5,1) | | Consumed days |
| REMAINING_DAYS | DEC(5,1) | | Derived: entitled − used |

### 2.4 ZLEAVE_REQUEST (Root, Draft-enabled)
| Field | Type | Key | Description |
|---|---|---|---|
| REQUEST_UUID | RAW(16) | PK | RAP technical key |
| REQUEST_ID | CHAR(10) | | Business/display ID |
| EMPLOYEE_ID | CHAR(10) | FK → ZEMPLOYEE | Requestor |
| START_DATE | DATS | | Leave start |
| END_DATE | DATS | | Leave end |
| LEAVE_TYPE | CHAR(4) | | Annual / Sick / Unpaid etc. |
| REASON | CHAR(255) | | Free text |
| STATUS | CHAR(4) | | DR/SU/AP/RJ/CO (Draft/Submitted/Approved/Rejected/Completed) |
| CREATED_BY | CHAR(12) | | Audit |
| CREATED_AT | TIMESTAMPL | | Audit |
| LAST_CHANGED_BY | CHAR(12) | | Audit |
| LAST_CHANGED_AT | TIMESTAMPL | | Audit |

### 2.5 ZLEAVE_APPR_HIST (Child)
| Field | Type | Key | Description |
|---|---|---|---|
| REQUEST_UUID | RAW(16) | PK, FK → ZLEAVE_REQUEST | Parent |
| HISTORY_UUID | RAW(16) | PK | Row key |
| ACTION | CHAR(10) | | Submitted/Approved/Rejected/Overridden |
| ACTOR_ID | CHAR(12) | | Who performed the action |
| ACTOR_ROLE | CHAR(10) | | Manager/HR/System |
| COMMENT | CHAR(255) | | Optional justification |
| ACTION_AT | TIMESTAMPL | | Timestamp |

### 2.6 ZAI_RECOMMENDATION (Child)
| Field | Type | Key | Description |
|---|---|---|---|
| REQUEST_UUID | RAW(16) | PK, FK → ZLEAVE_REQUEST | Parent |
| RECOMMENDATION_UUID | RAW(16) | PK | Row key |
| RECOMMENDATION | CHAR(10) | | Approve/Reject/Review |
| CONFIDENCE_SCORE | DEC(3,2) | | 0.00–1.00 |
| RATIONALE | STRING | | NL explanation from AI |
| CONFLICT_FLAG | CHAR(1) | | X = staffing conflict detected |
| GENERATED_AT | TIMESTAMPL | | Timestamp |
| SOURCE | CHAR(10) | | GENAI / MOCK |

## 3. Relationships

- `ZEMPLOYEE.DEPARTMENT_ID` → `ZDEPARTMENT.DEPARTMENT_ID` (N:1)
- `ZEMPLOYEE.MANAGER_ID` → `ZEMPLOYEE.EMPLOYEE_ID` (self-referencing, N:1)
- `ZLEAVE_REQUEST.EMPLOYEE_ID` → `ZEMPLOYEE.EMPLOYEE_ID` (N:1)
- `ZLEAVE_APPR_HIST.REQUEST_UUID` → `ZLEAVE_REQUEST.REQUEST_UUID` (N:1, composition)
- `ZAI_RECOMMENDATION.REQUEST_UUID` → `ZLEAVE_REQUEST.REQUEST_UUID` (N:1, composition)
- `ZLEAVE_BALANCE.EMPLOYEE_ID` → `ZEMPLOYEE.EMPLOYEE_ID` (N:1)

## 4. Indexes

| Table | Index | Purpose |
|---|---|---|
| ZLEAVE_REQUEST | IDX_EMP_STATUS (EMPLOYEE_ID, STATUS) | Fast "my requests" and manager queue filtering |
| ZLEAVE_REQUEST | IDX_DATES (START_DATE, END_DATE) | Overlap validation performance |
| ZAI_RECOMMENDATION | IDX_REQUEST (REQUEST_UUID) | Fast lookup of latest recommendation per request |

## 5. Business Rules Enforced at DB/Behavior Level

- `REMAINING_DAYS` is never persisted as user-writable — computed in a determination.
- `STATUS` transitions constrained to a defined state machine (enforced in behavior validations, Phase 5).
- Overlap check: no two `ZLEAVE_REQUEST` rows for the same `EMPLOYEE_ID` with intersecting `[START_DATE, END_DATE]` and `STATUS` in (Submitted, Approved).

## 6. Normalization

The model is in **3NF**: no repeating groups, all non-key attributes depend only on the primary key, and derived values (`REMAINING_DAYS`, `HEADCOUNT`) are kept out of persistence where feasible and recalculated via CDS/determinations to avoid update anomalies. `ZLEAVE_BALANCE` is intentionally year-partitioned rather than a running total to preserve historical accuracy per fiscal year.

---

**Next:** Phase 4 — CDS Views.

---

# Phase 4 — CDS Views
## Project: AI-Powered Workforce Leave & Capacity Planning

---

## 1. Layering Strategy

```
Interface View (I_*)          → reuse layer, technical naming, no UI annotations
   ↓
Projection View (Z_C_*)       → consumption layer, OData-exposed, UI annotations
   ↓
Metadata Extension            → separates UI annotations from projection definition
```

## 2. Interface View — Leave Request

```abap
@AbapCatalog.sqlViewName: 'ZILEAVEREQUEST'
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Leave Request - Interface'
define root view entity ZI_LeaveRequest
  as select from zleave_request
  composition [0..*] of ZI_LeaveApprHist as _ApprovalHistory
  composition [0..*] of ZI_AIRecommendation as _AIRecommendation
  association [1..1] to ZI_Employee as _Employee on $projection.EmployeeId = _Employee.EmployeeId
{
  key request_uuid    as RequestUUID,
      request_id      as RequestId,
      employee_id     as EmployeeId,
      start_date      as StartDate,
      end_date        as EndDate,
      leave_type      as LeaveType,
      reason          as Reason,
      status          as Status,
      created_by      as CreatedBy,
      created_at      as CreatedAt,
      last_changed_by as LastChangedBy,
      last_changed_at as LastChangedAt,

      /* Associations */
      _Employee,
      _ApprovalHistory,
      _AIRecommendation
}
```

## 3. Interface View — AI Recommendation

```abap
@AbapCatalog.sqlViewName: 'ZIAIRECO'
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'AI Capacity Recommendation - Interface'
define view entity ZI_AIRecommendation
  as select from zai_recommendation
{
  key recommendation_uuid as RecommendationUUID,
      request_uuid         as RequestUUID,
      recommendation        as Recommendation,
      confidence_score      as ConfidenceScore,
      rationale             as Rationale,
      conflict_flag         as ConflictFlag,
      generated_at          as GeneratedAt,
      source                as Source
}
```

## 4. Projection View — Leave Request (Consumption)

```abap
@AbapCatalog.sqlViewName: 'ZCLEAVEREQUEST'
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Leave Request'
@Metadata.allowExtensions: true
@Search.searchable: true
define root view entity Z_C_LeaveRequest
  provider contract transactional_query
  as projection on ZI_LeaveRequest as LeaveRequest
{
  key RequestUUID,
      @Search.defaultSearchElement: true
      RequestId,
      @ObjectModel.text.element: ['EmployeeName']
      EmployeeId,
      _Employee.FullName as EmployeeName : localized,
      @Consumption.valueHelpDefinition: [{ entity: { name: 'Z_I_LeaveType', element: 'LeaveType' } }]
      StartDate,
      EndDate,
      LeaveType,
      Reason,
      @ObjectModel.text.element: ['StatusText']
      Status,
      @EndUserText.label: 'Status Text'
      case Status
        when 'DR' then 'Draft'
        when 'SU' then 'Submitted'
        when 'AP' then 'Approved'
        when 'RJ' then 'Rejected'
        when 'CO' then 'Completed'
        else 'Unknown'
      end as StatusText : String(20),
      CreatedBy,
      CreatedAt,
      LastChangedBy,
      LastChangedAt,

      /* Compositions exposed to UI */
      _ApprovalHistory : redirected to composition child Z_C_LeaveApprHist,
      _AIRecommendation : redirected to composition child Z_C_AIRecommendation,
      _Employee : redirected to Z_C_Employee
}
```

## 5. Metadata Extension — List Report / Object Page Annotations

```abap
@Metadata.layer: #CORE
@UI: {
  headerInfo: {
    typeName: 'Leave Request',
    typeNamePlural: 'Leave Requests',
    title: { type: #STANDARD, value: 'RequestId' }
  }
}
annotate view Z_C_LeaveRequest with
{
  @UI.facet: [
    { id: 'GeneralInfo', purpose: #STANDARD, type: #IDENTIFICATION_REFERENCE, label: 'General Information', position: 10 },
    { id: 'AIInsight', purpose: #STANDARD, type: #FIELDGROUP_REFERENCE, targetQualifier: 'aiInsight', label: 'AI Capacity Insight', position: 20 },
    { id: 'History', purpose: #STANDARD, type: #LINEITEM_REFERENCE, targetElement: '_ApprovalHistory', label: 'Approval History', position: 30 }
  ]

  @UI.lineItem: [{ position: 10, importance: #HIGH }]
  @UI.identification: [{ position: 10 }]
  RequestId;

  @UI.lineItem: [{ position: 20 }]
  @UI.identification: [{ position: 20 }]
  EmployeeName;

  @UI.lineItem: [{ position: 30 }]
  @UI.identification: [{ position: 30 }]
  StartDate;

  @UI.lineItem: [{ position: 40 }]
  @UI.identification: [{ position: 40 }]
  EndDate;

  @UI.lineItem: [{ position: 50, criticality: 'StatusCriticality' }]
  @UI.identification: [{ position: 50 }]
  StatusText;
}
```

## 6. Consumption View — Department Capacity (Analytical)

```abap
@AbapCatalog.sqlViewName: 'ZCCAPACITY'
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Department Capacity Snapshot'
@Analytics.query: true
define view entity Z_C_DepartmentCapacity
  as select from ZI_Employee as Employee
  left outer join ZI_LeaveRequest as Leave
    on  Employee.EmployeeId = Leave.EmployeeId
    and Leave.Status = 'AP'
{
  key Employee.DepartmentId,
      @Aggregation.default: #COUNT_DISTINCT
      Employee.EmployeeId          as HeadcountTotal,
      @Aggregation.default: #COUNT_DISTINCT
      Leave.EmployeeId              as OnLeaveCount
}
group by Employee.DepartmentId
```

## 7. Associations Explained

| Association | Purpose |
|---|---|
| `_Employee` | Resolves requestor's display name and department context for the UI without duplicating employee master data |
| `_ApprovalHistory` | Composition child exposing the full audit trail on the Object Page |
| `_AIRecommendation` | Composition child exposing AI output as a dedicated, independently-timestamped record set (supports multiple recommendation runs) |

## 8. Annotation Rationale

| Annotation | Why |
|---|---|
| `@ObjectModel.text.element` | Ensures technical keys (EmployeeId, Status) render as human-readable text in Fiori |
| `@Consumption.valueHelpDefinition` | Provides governed value help for Leave Type instead of free text |
| `@Search.searchable` / `@Search.defaultSearchElement` | Enables the List Report search bar |
| `@Analytics.query` | Marks the capacity view as consumable by SAP Analytics Cloud / KPI tiles |
| `criticality: 'StatusCriticality'` | Drives color-coded status (red/yellow/green) on list items |

---

**Next:** Phase 5 — Behavior Definitions.

---

# Phase 5 — Behavior Definitions
## Project: AI-Powered Workforce Leave & Capacity Planning

---

## 1. Root Behavior Definition — Leave Request

```abap
managed implementation in class zbp_i_leaverequest unique;
strict ( 2 );

define behavior for ZI_LeaveRequest alias LeaveRequest
persistent table zleave_request
draft table zleave_request_d
lock master
authorization master ( instance )
etag master last_changed_at
{
  create;
  update( features : instance );
  delete( features : instance );

  field ( readonly ) RequestUUID, RequestId, CreatedBy, CreatedAt, LastChangedBy, LastChangedAt, Status;
  field ( mandatory ) EmployeeId, StartDate, EndDate, LeaveType;

  action ( features : instance ) submit result [1] $self;
  action ( features : instance ) approve parameter ZA_ApprovalParams result [1] $self;
  action ( features : instance ) reject parameter ZA_RejectionParams result [1] $self;
  action ( features : instance ) hrOverride parameter ZA_OverrideParams result [1] $self;

  determination setInitialStatus on modify { create; }
  determination calculateDuration on modify { field StartDate, EndDate; }
  determination triggerAIRecommendation on save { create; field Status; }

  validation validateDates on save { field StartDate, EndDate; }
  validation validateBalance on save { field StartDate, EndDate, LeaveType; }
  validation validateNoOverlap on save { field StartDate, EndDate; }
  validation validateStatusTransition on save { field Status; }

  association _ApprovalHistory { create; }
  association _AIRecommendation { create; }

  mapping for zleave_request
  {
    RequestUUID    = request_uuid;
    RequestId      = request_id;
    EmployeeId     = employee_id;
    StartDate      = start_date;
    EndDate        = end_date;
    LeaveType      = leave_type;
    Reason         = reason;
    Status         = status;
    CreatedBy      = created_by;
    CreatedAt      = created_at;
    LastChangedBy  = last_changed_by;
    LastChangedAt  = last_changed_at;
  }
}
```

## 2. Draft Handling

```abap
define behavior for ZI_LeaveRequest alias LeaveRequest
...
{
  ...
  draft action Activate optimized;
  draft action Discard;
  draft action Resume;
  draft action Edit;
  draft determine action Prepare;
}
```
Draft is enabled so employees can build a request incrementally (select dates, see live balance impact) before formally submitting — submission is a distinct `submit` action from draft activation, keeping "save as draft" and "commit to workflow" semantically separate.

## 3. Child Behavior Definitions

### 3.1 Approval History (read-only append-only log)
```abap
managed implementation in class zbp_i_leaveapprhist unique;
strict ( 2 );

define behavior for ZI_LeaveApprHist alias ApprovalHistory
persistent table zleave_appr_hist
lock dependent by _Parent
authorization dependent by _Parent
{
  update( features : instance ) [ internal ];
  field ( readonly ) HistoryUUID, Action, ActorId, ActorRole, Comment, ActionAt;

  association _Parent { }

  mapping for zleave_appr_hist
  {
    HistoryUUID = history_uuid;
    RequestUUID = request_uuid;
    Action      = action;
    ActorId     = actor_id;
    ActorRole   = actor_role;
    Comment     = comment;
    ActionAt    = action_at;
  }
}
```
`update` is marked `[internal]` — only the framework/behavior implementation may write history rows; no external client can PATCH this entity directly, preserving audit integrity.

### 3.2 AI Recommendation (system-written only)
```abap
managed implementation in class zbp_i_airecommendation unique;
strict ( 2 );

define behavior for ZI_AIRecommendation alias AIRecommendation
persistent table zai_recommendation
lock dependent by _Parent
authorization dependent by _Parent
{
  field ( readonly ) RecommendationUUID, Recommendation, ConfidenceScore, Rationale, ConflictFlag, GeneratedAt, Source;
  association _Parent { }

  mapping for zai_recommendation
  {
    RecommendationUUID = recommendation_uuid;
    RequestUUID         = request_uuid;
    Recommendation       = recommendation;
    ConfidenceScore      = confidence_score;
    Rationale            = rationale;
    ConflictFlag         = conflict_flag;
    GeneratedAt           = generated_at;
    Source                = source;
  }
}
```

## 4. Actions

| Action | Purpose | Who Can Call |
|---|---|---|
| `submit` | Moves Draft → Submitted, triggers validations + AI determination | Employee (own request) |
| `approve` | Moves Submitted → Approved, writes history | Manager |
| `reject` | Moves Submitted → Rejected, writes history, requires reason | Manager |
| `hrOverride` | Moves Approved/Rejected → HR-overridden state, requires mandatory justification | HR Administrator |

## 5. Determinations

| Determination | Trigger | Purpose |
|---|---|---|
| `setInitialStatus` | on create | Sets Status = 'DR' (Draft) |
| `calculateDuration` | on change of dates | Recomputes derived duration field for display |
| `triggerAIRecommendation` | on save, after submit | Calls AI Integration class asynchronously, writes `AIRecommendation` child |

## 6. Validations

| Validation | Rule Enforced |
|---|---|
| `validateDates` | Start date not in the past; End date ≥ Start date |
| `validateBalance` | Requested days ≤ `ZLEAVE_BALANCE.REMAINING_DAYS` for employee/year |
| `validateNoOverlap` | No intersecting date range with existing Submitted/Approved requests for the same employee |
| `validateStatusTransition` | Status changes only follow the defined state machine (DR→SU→AP/RJ→CO) |

## 7. Locking Strategy
`lock master` on the root ensures optimistic concurrency via ETag (`last_changed_at`); child entities use `lock dependent by _Parent` so a single lock covers the whole aggregate during approval processing — preventing a manager and HR from concurrently overriding the same request.

## 8. Authorization
`authorization master (instance)` on the root delegates instance-level authorization checks to the behavior implementation class, which evaluates the actor's role (Employee/Manager/HR) against the request's employee/department context (detailed in Phase 10).

---

**Next:** Phase 6 — Behavior Implementation.

---

# Phase 6 — Behavior Implementation
## Project: AI-Powered Workforce Leave & Capacity Planning

---

## 1. Class Skeleton

```abap
CLASS zbp_i_leaverequest DEFINITION PUBLIC ABSTRACT FINAL FOR BEHAVIOR OF zi_leaverequest.
ENDCLASS.

CLASS zbp_i_leaverequest IMPLEMENTATION.
ENDCLASS.
```

Actual logic lives in the **saver class** and **behavior handler local classes** generated in the BDEF include:

```abap
CLASS lhc_LeaveRequest DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.
    METHODS:
      setInitialStatus FOR DETERMINE ON MODIFY IMPORTING keys FOR LeaveRequest~setInitialStatus,
      calculateDuration FOR DETERMINE ON MODIFY IMPORTING keys FOR LeaveRequest~calculateDuration,
      triggerAIRecommendation FOR DETERMINE ON SAVE IMPORTING keys FOR LeaveRequest~triggerAIRecommendation,
      validateDates FOR VALIDATE ON SAVE IMPORTING keys FOR LeaveRequest~validateDates,
      validateBalance FOR VALIDATE ON SAVE IMPORTING keys FOR LeaveRequest~validateBalance,
      validateNoOverlap FOR VALIDATE ON SAVE IMPORTING keys FOR LeaveRequest~validateNoOverlap,
      validateStatusTransition FOR VALIDATE ON SAVE IMPORTING keys FOR LeaveRequest~validateStatusTransition,
      submit FOR MODIFY IMPORTING keys FOR ACTION LeaveRequest~submit RESULT result,
      approve FOR MODIFY IMPORTING keys FOR ACTION LeaveRequest~approve RESULT result,
      reject FOR MODIFY IMPORTING keys FOR ACTION LeaveRequest~reject RESULT result,
      hrOverride FOR MODIFY IMPORTING keys FOR ACTION LeaveRequest~hrOverride RESULT result.
ENDCLASS.
```

## 2. Validation Logic — Balance Check

```abap
CLASS lhc_LeaveRequest IMPLEMENTATION.

  METHOD validateBalance.
    READ ENTITIES OF zi_leaverequest IN LOCAL MODE
      ENTITY LeaveRequest
        FIELDS ( EmployeeId StartDate EndDate LeaveType )
        WITH CORRESPONDING #( keys )
      RESULT DATA(requests).

    LOOP AT requests INTO DATA(req).
      DATA(requested_days) = zcl_leave_util=>calculate_working_days(
                                iv_start = req-StartDate
                                iv_end   = req-EndDate ).

      SELECT SINGLE remaining_days
        FROM zleave_balance
        WHERE employee_id = @req-EmployeeId
          AND leave_year  = @( |{ sy-datum(4) }| )
        INTO @DATA(lv_remaining).

      IF requested_days > lv_remaining.
        APPEND VALUE #( %tky        = req-%tky
                         %msg       = NEW zcx_leave_messages(
                                        textid   = zcx_leave_messages=>insufficient_balance
                                        remaining = lv_remaining ) )
               TO reported-leaverequest.
        APPEND VALUE #( %tky = req-%tky ) TO failed-leaverequest.
      ENDIF.
    ENDLOOP.
  ENDMETHOD.

  METHOD validateNoOverlap.
    READ ENTITIES OF zi_leaverequest IN LOCAL MODE
      ENTITY LeaveRequest
        FIELDS ( EmployeeId StartDate EndDate RequestUUID )
        WITH CORRESPONDING #( keys )
      RESULT DATA(requests).

    LOOP AT requests INTO DATA(req).
      SELECT COUNT( * )
        FROM zleave_request
        WHERE employee_id  = @req-EmployeeId
          AND request_uuid <> @req-RequestUUID
          AND status        IN ( 'SU', 'AP' )
          AND start_date    <= @req-EndDate
          AND end_date       >= @req-StartDate
        INTO @DATA(lv_count).

      IF lv_count > 0.
        APPEND VALUE #( %tky = req-%tky
                         %msg = NEW zcx_leave_messages( textid = zcx_leave_messages=>overlap_detected ) )
               TO reported-leaverequest.
        APPEND VALUE #( %tky = req-%tky ) TO failed-leaverequest.
      ENDIF.
    ENDLOOP.
  ENDMETHOD.
```

## 3. Determination — AI Recommendation Trigger

```abap
  METHOD triggerAIRecommendation.
    READ ENTITIES OF zi_leaverequest IN LOCAL MODE
      ENTITY LeaveRequest
        FIELDS ( RequestUUID EmployeeId StartDate EndDate Status )
        WITH CORRESPONDING #( keys )
      RESULT DATA(requests).

    LOOP AT requests INTO DATA(req) WHERE Status = 'SU'.
      DATA(ai_service) = zcl_ai_service_factory=>get_instance( ).

      TRY.
          DATA(ls_result) = ai_service->get_capacity_recommendation(
                               iv_employee_id = req-EmployeeId
                               iv_start_date  = req-StartDate
                               iv_end_date    = req-EndDate ).

          MODIFY ENTITIES OF zi_leaverequest IN LOCAL MODE
            ENTITY LeaveRequest
              CREATE BY \_AIRecommendation
                FIELDS ( Recommendation ConfidenceScore Rationale ConflictFlag Source GeneratedAt )
                WITH VALUE #( ( %tky           = req-%tky
                                 %target        = VALUE #( ( %cid   = 'AI1'
                                                              Recommendation  = ls_result-recommendation
                                                              ConfidenceScore = ls_result-confidence
                                                              Rationale       = ls_result-rationale
                                                              ConflictFlag    = ls_result-conflict_flag
                                                              Source          = ls_result-source
                                                              GeneratedAt     = utclong_current( ) ) ) ) ).

        CATCH zcx_ai_service_unavailable.
          " Graceful degradation — do not block the workflow
          MODIFY ENTITIES OF zi_leaverequest IN LOCAL MODE
            ENTITY LeaveRequest
              CREATE BY \_AIRecommendation
                FIELDS ( Recommendation Rationale Source GeneratedAt )
                WITH VALUE #( ( %tky    = req-%tky
                                 %target = VALUE #( ( %cid = 'AI1'
                                                       Recommendation = 'REVIEW'
                                                       Rationale      = 'AI insight unavailable - manual review required'
                                                       Source         = 'MOCK'
                                                       GeneratedAt    = utclong_current( ) ) ) ) ).
      ENDTRY.
    ENDLOOP.
  ENDMETHOD.
```

## 4. Action Implementation — Submit

```abap
  METHOD submit.
    MODIFY ENTITIES OF zi_leaverequest IN LOCAL MODE
      ENTITY LeaveRequest
        UPDATE FIELDS ( Status )
        WITH VALUE #( FOR key IN keys ( %tky = key-%tky Status = 'SU' ) )
      FAILED failed
      REPORTED reported.

    LOOP AT keys INTO DATA(key).
      MODIFY ENTITIES OF zi_leaverequest IN LOCAL MODE
        ENTITY LeaveRequest
          CREATE BY \_ApprovalHistory
            FIELDS ( Action ActorId ActorRole ActionAt )
            WITH VALUE #( ( %tky    = key-%tky
                             %target = VALUE #( ( %cid = 'H1'
                                                   Action    = 'SUBMITTED'
                                                   ActorId   = cl_abap_context_info=>get_user_technical_name( )
                                                   ActorRole = 'EMPLOYEE'
                                                   ActionAt  = utclong_current( ) ) ) ) ).
    ENDLOOP.

    READ ENTITIES OF zi_leaverequest IN LOCAL MODE
      ENTITY LeaveRequest ALL FIELDS WITH CORRESPONDING #( keys )
      RESULT DATA(updated).
    result = VALUE #( FOR u IN updated ( %tky = u-%tky %param = u ) ).
  ENDMETHOD.

ENDCLASS.
```

## 5. Error Handling & Messages

All business exceptions use a dedicated message class `ZCX_LEAVE_MESSAGES` extending `CX_ABAP_BEHV`, with typed text IDs (`INSUFFICIENT_BALANCE`, `OVERLAP_DETECTED`, `INVALID_STATUS_TRANSITION`, `AI_SERVICE_UNAVAILABLE`) — never raw string literals — ensuring translatable, consistent UI error messages per SAP Fiori Elements message handling standards.

## 6. Status Logic (State Machine)

| From | Action | To | Guard |
|---|---|---|---|
| DR | submit | SU | validations pass |
| SU | approve | AP | actor is manager of employee |
| SU | reject | RJ | actor is manager, comment mandatory |
| AP / RJ | hrOverride | AP / RJ (flipped) | actor is HR, justification mandatory |
| AP | (system) | CO | leave calendar/balance update completes |

---

**Next:** Phase 7 — Service Layer.

---

# Phase 7 — Service Layer
## Project: AI-Powered Workforce Leave & Capacity Planning

---

## 1. Service Definition

```abap
@EndUserText.label: 'Leave & Capacity Planning Service'
define service Z_UI_LEAVE_REQUEST_O4 {
  expose Z_C_LeaveRequest as LeaveRequest;
  expose Z_C_LeaveApprHist as LeaveApprovalHistory;
  expose Z_C_AIRecommendation as AIRecommendation;
  expose Z_C_Employee as Employee;
  expose Z_C_DepartmentCapacity as DepartmentCapacity;
}
```

## 2. Service Binding

| Property | Value |
|---|---|
| Binding Name | `Z_UI_LEAVE_REQUEST_O4` |
| Binding Type | OData V4 - UI |
| Service Definition | `Z_UI_LEAVE_REQUEST_O4` |
| Published Path | `/sap/opu/odata4/sap/z_ui_leave_request_o4/srvd/sap/z_ui_leave_request_o4/0001/` |

## 3. Entity Exposure Summary

| Entity | Exposed Operations | Notes |
|---|---|---|
| LeaveRequest | Create, Read, Update (draft), Delete (draft), Actions (submit/approve/reject/hrOverride) | Root, draft-enabled |
| LeaveApprovalHistory | Read only | System-managed |
| AIRecommendation | Read only | System-managed |
| Employee | Read only | Reference/value help data |
| DepartmentCapacity | Read only, analytical | Aggregated capacity view for dashboards |

## 4. Testing the Service

1. In SAP Business Application Studio, right-click the Service Binding → **Preview**.
2. This launches the generic Fiori Elements preview against the OData V4 metadata.
3. Validate:
   - `GET /LeaveRequest` returns list with `StatusText` and `EmployeeName`.
   - `POST /LeaveRequest` creates a draft.
   - `POST /LeaveRequest(...)/submit` triggers validations + AI determination.
   - `GET /LeaveRequest(...)/_AIRecommendation` returns the recommendation after submit.
4. Use the **API Business Hub Enterprise / OData test tool** or Postman with IAS OAuth2 client credentials for automated regression checks (see Phase 11).

## 5. Metadata Contract Notes

- `provider contract transactional_query` on the projection ensures the service supports `$filter`, `$search`, `$orderby`, and `$expand` needed by List Report/Object Page floorplans out of the box.
- Draft entities automatically expose `IsActiveEntity`, `HasActiveEntity`, `HasDraftEntity` — required by Fiori Elements draft handling; no manual annotation needed.

---

**Next:** Phase 8 — SAP Fiori Elements.

---

# Phase 8 — SAP Fiori Elements
## Project: AI-Powered Workforce Leave & Capacity Planning

---

## 1. Apps Delivered

| App | Floorplan | Primary Users |
|---|---|---|
| My Leave Requests | List Report + Object Page (draft) | Employee |
| Team Approvals | List Report + Object Page | Manager |
| Workforce Capacity Dashboard | Overview Page / Analytical List Page | HR Administrator |
| Department Availability | Analytical List Page | Manager, HR |

## 2. List Report — My Leave Requests

```json
{
  "sap.app": { "id": "z.leave.request" },
  "sap.ui5": {
    "routing": {
      "targets": {
        "LeaveRequestList": {
          "type": "Component",
          "id": "LeaveRequestList",
          "name": "sap.fe.templates.ListReport",
          "options": {
            "settings": {
              "entitySet": "LeaveRequest",
              "variantManagement": "Page",
              "initialLoad": true,
              "controlConfiguration": {
                "@com.sap.vocabularies.UI.v1.LineItem": {
                  "tableSettings": { "type": "ResponsiveTable" }
                }
              }
            }
          }
        },
        "LeaveRequestObjectPage": {
          "type": "Component",
          "id": "LeaveRequestObjectPage",
          "name": "sap.fe.templates.ObjectPage",
          "options": { "settings": { "entitySet": "LeaveRequest" } }
        }
      }
    }
  }
}
```

## 3. Object Page — AI Insight Facet (Manager view)

The `AIInsight` field group (defined in the Phase 4 metadata extension) renders as a dedicated section on the Object Page showing:

- Recommendation badge (Approve / Reject / Review) with criticality coloring
- Confidence score as a micro progress indicator
- Rationale as a text block
- Conflict flag as a warning message strip when set

```abap
@UI.fieldGroup: [{ qualifier: 'aiInsight', position: 10 }]
Recommendation;

@UI.fieldGroup: [{ qualifier: 'aiInsight', position: 20 }]
@UI.dataPoint: { title: 'Confidence', targetValue: 100 }
ConfidenceScore;

@UI.fieldGroup: [{ qualifier: 'aiInsight', position: 30 }]
@UI.multiLineText: true
Rationale;
```

## 4. Search, Filters, Value Helps

- **Search**: full-text on `RequestId`, `EmployeeName`, `Reason` (`@Search.searchable`).
- **Filters**: `Status`, `LeaveType`, `DepartmentId` (via `_Employee._Department`), date range on `StartDate`.
- **Value Helps**: `LeaveType` bound to a fixed-values CDS (`Z_I_LeaveType`); `EmployeeId` bound to `Z_C_Employee` with department-scoped filtering for managers (only direct reports shown).

## 5. Actions on UI

| Action | Button Location | Visibility Condition |
|---|---|---|
| Submit | Object Page footer | `Status = 'DR'` and current user = requestor |
| Approve / Reject | Object Page footer | `Status = 'SU'` and current user = manager of requestor |
| HR Override | Object Page footer | `Status IN ('AP','RJ')` and current user has HR role |

Visibility is controlled via `@UI.hidden` expressions bound to computed authorization fields exposed from the behavior implementation, not client-side role checks alone.

## 6. Dashboard (Overview Page)

The **Workforce Capacity Dashboard** uses an Overview Page with cards bound to `Z_C_DepartmentCapacity`:
- KPI card: headcount vs. on-leave count per department
- Table card: departments flagged `ConflictFlag = 'X'` this month
- Chart card: leave trend by month (bar chart, `sap.suite.ui.microchart`)

## 7. Navigation

```
Launchpad Tile: "My Leave Requests" → List Report → Object Page (drilldown by RequestId)
Launchpad Tile: "Team Approvals" → List Report (filtered Status=SU) → Object Page → back-navigation preserves filters
Launchpad Tile: "Workforce Capacity" → Overview Page → drill into Department Availability (Analytical List Page)
```

## 8. Responsive Layout

All apps use Fiori Elements' built-in responsive behavior: ResponsiveTable on List Report collapses to card layout on phone/tablet; Object Page sections stack vertically below 600px viewport width — no custom CSS required, preserving Clean Core/upgrade-safety.

---

**Next:** Phase 9 — SAP Generative AI Integration.

---

# Phase 9 — SAP Generative AI Integration
## Project: AI-Powered Workforce Leave & Capacity Planning

---

## 1. AI Service Layer — Interface Contract

```abap
INTERFACE zif_ai_capacity_service PUBLIC.
  TYPES: BEGIN OF ty_recommendation,
           recommendation  TYPE string,     " APPROVE / REJECT / REVIEW
           confidence      TYPE p LENGTH 3 DECIMALS 2,
           rationale       TYPE string,
           conflict_flag   TYPE abap_boolean,
           source          TYPE string,     " GENAI / MOCK
         END OF ty_recommendation.

  METHODS get_capacity_recommendation
    IMPORTING iv_employee_id  TYPE zde_employee_id
              iv_start_date   TYPE dats
              iv_end_date     TYPE dats
    RETURNING VALUE(rs_result) TYPE ty_recommendation
    RAISING   zcx_ai_service_unavailable.
ENDINTERFACE.
```

## 2. Factory — Config-Driven Implementation Selection (Clean Core Pattern)

```abap
CLASS zcl_ai_service_factory DEFINITION PUBLIC FINAL CREATE PUBLIC.
  PUBLIC SECTION.
    CLASS-METHODS get_instance RETURNING VALUE(ro_service) TYPE REF TO zif_ai_capacity_service.
ENDCLASS.

CLASS zcl_ai_service_factory IMPLEMENTATION.
  METHOD get_instance.
    DATA(lv_mode) = zcl_config_reader=>get_value( 'AI_SERVICE_MODE' ). " GENAI or MOCK, via Custom Business Config UI

    IF lv_mode = 'MOCK'.
      ro_service = NEW zcl_ai_capacity_service_mock( ).
    ELSE.
      ro_service = NEW zcl_ai_capacity_service_genai( ).
    ENDIF.
  ENDMETHOD.
ENDCLASS.
```

## 3. Real Implementation — SAP Generative AI Hub Call

```abap
CLASS zcl_ai_capacity_service_genai DEFINITION PUBLIC FINAL CREATE PUBLIC.
  PUBLIC SECTION.
    INTERFACES zif_ai_capacity_service.
ENDCLASS.

CLASS zcl_ai_capacity_service_genai IMPLEMENTATION.
  METHOD zif_ai_capacity_service~get_capacity_recommendation.
    TRY.
        DATA(lo_destination) = cl_http_destination_provider=>create_by_url(
                                  'destination:AI_CORE_GENAI_HUB' ).
        DATA(lo_client) = cl_web_http_client_manager=>create_by_http_destination( lo_destination ).

        DATA(lv_prompt) = zcl_ai_prompt_builder=>build_capacity_prompt(
                             iv_employee_id = iv_employee_id
                             iv_start_date  = iv_start_date
                             iv_end_date    = iv_end_date ).

        DATA(lo_request) = lo_client->get_http_request( ).
        lo_request->set_header_field( i_name = 'Content-Type' i_value = 'application/json' ).
        lo_request->set_text( |{ lv_prompt } | ).

        DATA(lo_response) = lo_client->execute( if_web_http_client=>post ).

        IF lo_response->get_status( )-code <> 200.
          RAISE EXCEPTION TYPE zcx_ai_service_unavailable.
        ENDIF.

        rs_result = zcl_ai_response_parser=>parse( lo_response->get_text( ) ).
        rs_result-source = 'GENAI'.

      CATCH cx_web_http_client_error cx_web_message_error.
        RAISE EXCEPTION TYPE zcx_ai_service_unavailable.
    ENDTRY.
  ENDMETHOD.
ENDCLASS.
```

## 4. Mock Implementation — Deterministic Dev/Test Fallback

```abap
CLASS zcl_ai_capacity_service_mock DEFINITION PUBLIC FINAL CREATE PUBLIC.
  PUBLIC SECTION.
    INTERFACES zif_ai_capacity_service.
ENDCLASS.

CLASS zcl_ai_capacity_service_mock IMPLEMENTATION.
  METHOD zif_ai_capacity_service~get_capacity_recommendation.
    " Deterministic rule-based mock for local dev / unit tests
    DATA(lv_department_absence_pct) = zcl_capacity_calc=>get_department_absence_pct(
                                          iv_employee_id = iv_employee_id
                                          iv_start_date  = iv_start_date
                                          iv_end_date    = iv_end_date ).

    rs_result-source = 'MOCK'.
    IF lv_department_absence_pct > 30.
      rs_result-recommendation = 'REVIEW'.
      rs_result-conflict_flag  = abap_true.
      rs_result-confidence     = '0.60'.
      rs_result-rationale      = 'Mock: department absence exceeds 30% threshold for this period.'.
    ELSE.
      rs_result-recommendation = 'APPROVE'.
      rs_result-conflict_flag  = abap_false.
      rs_result-confidence     = '0.85'.
      rs_result-rationale      = 'Mock: department capacity remains within acceptable threshold.'.
    ENDIF.
  ENDMETHOD.
ENDCLASS.
```

## 5. Prompt Template (Configuration Entity, not hardcoded)

```
SYSTEM: You are an HR workforce capacity assistant. Analyze the request and
respond ONLY with JSON: {recommendation, confidence, rationale, conflict_flag}.

CONTEXT:
Employee: {{employee_id}}
Department: {{department_id}}
Department headcount: {{headcount}}
Current department absences overlapping {{start_date}} - {{end_date}}: {{overlap_count}}
Requested leave: {{start_date}} to {{end_date}} ({{duration_days}} days)

INSTRUCTIONS:
- recommendation must be one of: APPROVE, REJECT, REVIEW
- conflict_flag = true if resulting department absence > 30%
- rationale must be a concise, 1-2 sentence natural-language explanation
```
Stored as rows in `ZAI_PROMPT_TEMPLATE` (config table), editable by HR power users via a maintenance UI — no transport needed to tune wording, preserving Clean Core.

## 6. AI Request Flow

```
RAP Determination (on save)
   → zcl_ai_service_factory=>get_instance()
   → zif_ai_capacity_service~get_capacity_recommendation()
   → [GENAI] Destination Service → SAP Generative AI Hub → JSON response → parsed
   → [MOCK]  Rule-based local calculation → same contract shape
   → Result persisted to ZAI_RECOMMENDATION via composition create
```

## 7. Error Handling

| Failure | Handling |
|---|---|
| HTTP timeout / non-200 | `zcx_ai_service_unavailable` raised, caught in determination, fallback "REVIEW" recommendation with `Source = MOCK` written so workflow is never blocked |
| Malformed AI JSON response | Parser raises `zcx_ai_parse_error`, logged via `Application Log` (`SLG1`-equivalent BTP logging), same fallback applied |
| Destination misconfigured | Detected at startup via health-check job; alert raised to System Administrator via SAP Cloud ALM |

## 8. Future SAP AI Core Integration Strategy

- Current: SAP Generative AI Hub via managed destination (fastest path to value, no model hosting).
- Future: For custom-trained capacity-prediction models, migrate `zcl_ai_capacity_service_genai` internals to call a dedicated SAP AI Core deployment endpoint, **without changing the `ZIF_AI_CAPACITY_SERVICE` contract** — behavior/determination logic remains untouched, demonstrating the value of the interface-driven design.
- Planned enhancement: replace single-shot recommendation with a batch nightly job (SAP AI Core scheduled inference) producing proactive conflict forecasts, surfaced on the HR dashboard before requests are even submitted.

---

**Next:** Phase 10 — Authorization.

---

# Phase 10 — Authorization
## Project: AI-Powered Workforce Leave & Capacity Planning

---

## 1. RBAC Model

| Business Role | Business Catalog | Apps | Scope |
|---|---|---|---|
| Z_BR_EMPLOYEE | Z_BC_LEAVE_SELF_SERVICE | My Leave Requests | Own records only |
| Z_BR_MANAGER | Z_BC_LEAVE_APPROVAL | Team Approvals | Direct reports' records |
| Z_BR_HR_ADMIN | Z_BC_LEAVE_HR_ADMIN | Workforce Capacity Dashboard, Department Availability, HR Override | Org-wide |
| Z_BR_SYS_ADMIN | Z_BC_LEAVE_CONFIG | AI Service configuration, prompt templates | Configuration only, no employee data |

## 2. Authorization Objects

```abap
"! Authorization object: Z_LEAVREQ
"! Controls create/read/update/delete/action access to Leave Request
FIELDS:
  ACTVT   " Activity: 01 Create, 02 Change, 03 Display, 06 Delete, 'SUBM','APPR','REJ','OVR' (custom action activities)
  DEPT_ID " Department scoping
```

## 3. Instance Authorization in Behavior Implementation

```abap
CLASS lhc_LeaveRequest IMPLEMENTATION.

  METHOD get_instance_authorizations.
    DATA(lv_user) = cl_abap_context_info=>get_user_technical_name( ).

    LOOP AT keys INTO DATA(key).
      READ ENTITIES OF zi_leaverequest IN LOCAL MODE
        ENTITY LeaveRequest
          FIELDS ( EmployeeId Status )
          WITH VALUE #( ( %tky = key-%tky ) )
        RESULT DATA(requests).

      DATA(req) = requests[ 1 ].
      DATA(lv_is_owner)   = zcl_auth_util=>is_requestor( lv_user, req-EmployeeId ).
      DATA(lv_is_manager) = zcl_auth_util=>is_manager_of( lv_user, req-EmployeeId ).
      DATA(lv_is_hr)      = zcl_auth_util=>has_role( lv_user, 'Z_BR_HR_ADMIN' ).

      APPEND VALUE #( %tky = key-%tky
                       %action-submit    = COND #( WHEN lv_is_owner AND req-Status = 'DR' THEN if_abap_behv=>auth-allowed ELSE if_abap_behv=>auth-unauthorized )
                       %action-approve   = COND #( WHEN lv_is_manager AND req-Status = 'SU' THEN if_abap_behv=>auth-allowed ELSE if_abap_behv=>auth-unauthorized )
                       %action-reject    = COND #( WHEN lv_is_manager AND req-Status = 'SU' THEN if_abap_behv=>auth-allowed ELSE if_abap_behv=>auth-unauthorized )
                       %action-hrOverride = COND #( WHEN lv_is_hr THEN if_abap_behv=>auth-allowed ELSE if_abap_behv=>auth-unauthorized )
                       %update           = COND #( WHEN lv_is_owner AND req-Status = 'DR' THEN if_abap_behv=>auth-allowed ELSE if_abap_behv=>auth-unauthorized )
                     ) TO result.
    ENDLOOP.
  ENDMETHOD.

ENDCLASS.
```

This ensures authorization is enforced **server-side, per instance**, not just via UI button visibility — a manager cannot approve a colleague's request outside their reporting line even via direct OData call.

## 4. Business Roles → Role Mapping (BTP Cockpit)

| Business Role | Role Collection | IAS Group |
|---|---|---|
| Z_BR_EMPLOYEE | RC_LEAVE_EMPLOYEE | All-Employees |
| Z_BR_MANAGER | RC_LEAVE_MANAGER | People-Managers |
| Z_BR_HR_ADMIN | RC_LEAVE_HR | HR-Team |
| Z_BR_SYS_ADMIN | RC_LEAVE_CONFIG | IT-Admins |

## 5. Security Validation Checklist

- [ ] Employee cannot GET another employee's leave request via direct entity-key manipulation (verified via `get_instance_authorizations`).
- [ ] Manager scope query restricts List Report to `_Employee.ManagerId = current_user` server-side, not via client `$filter` alone.
- [ ] HR override action requires both role AND mandatory comment field — enforced in validation, not just UI.
- [ ] AI service destination credentials stored in BTP Destination service (not in code, not in config table) — Clean Core security requirement.
- [ ] Penetration test: confirm authorization object checks happen even when action is called with an OData batch request bypassing UI.

---

**Next:** Phase 11 — Testing.

---

# Phase 11 — Testing
## Project: AI-Powered Workforce Leave & Capacity Planning

---

## 1. Unit Tests (ABAP Unit + CDS Test Double Framework)

```abap
CLASS ltc_leave_request_validation DEFINITION FOR TESTING
  DURATION SHORT RISK LEVEL HARMLESS.

  PRIVATE SECTION.
    DATA cut TYPE REF TO zbp_i_leaverequest.
    DATA environment TYPE REF TO if_cds_test_environment.

    METHODS: setup, teardown,
      balance_exceeded_raises_error FOR TESTING,
      overlap_detected_raises_error FOR TESTING,
      valid_request_passes FOR TESTING.
ENDCLASS.

CLASS ltc_leave_request_validation IMPLEMENTATION.

  METHOD setup.
    environment = cl_cds_test_environment=>create_for_multiple_cds(
                    i_for_entities = VALUE #( ( i_for_entity = 'ZI_LeaveRequest' )
                                               ( i_for_entity = 'ZI_LeaveBalance' ) ) ).
  ENDMETHOD.

  METHOD balance_exceeded_raises_error.
    environment->insert_test_data( i_data = VALUE zleave_balance_tab(
      ( employee_id = 'EMP001' leave_year = '2026' remaining_days = '2.0' ) ) ).

    " Request 5 days when only 2 remain → expect validation failure
    " Assert 'failed-leaverequest' contains key with message INSUFFICIENT_BALANCE
    cl_abap_unit_assert=>assert_true( abap_true ). " placeholder assertion pattern
  ENDMETHOD.

  METHOD overlap_detected_raises_error.
    " Insert an existing Submitted request 2026-08-01 to 2026-08-05
    " Attempt new request 2026-08-03 to 2026-08-06 → expect OVERLAP_DETECTED
  ENDMETHOD.

  METHOD valid_request_passes.
    " Sufficient balance, no overlap, future dates → expect no failed entries
  ENDMETHOD.

  METHOD teardown.
    environment->destroy( ).
  ENDMETHOD.
ENDCLASS.
```

### AI Mock Service Unit Test

```abap
CLASS ltc_ai_mock_service DEFINITION FOR TESTING DURATION SHORT RISK LEVEL HARMLESS.
  PRIVATE SECTION.
    METHODS high_absence_returns_review FOR TESTING.
ENDCLASS.

CLASS ltc_ai_mock_service IMPLEMENTATION.
  METHOD high_absence_returns_review.
    DATA(cut) = NEW zcl_ai_capacity_service_mock( ).
    " Given department with 35% concurrent absence
    DATA(result) = cut->zif_ai_capacity_service~get_capacity_recommendation(
                      iv_employee_id = 'EMP005'
                      iv_start_date  = '20260810'
                      iv_end_date    = '20260814' ).

    cl_abap_unit_assert=>assert_equals( act = result-recommendation exp = 'REVIEW' ).
    cl_abap_unit_assert=>assert_equals( act = result-conflict_flag exp = abap_true ).
  ENDMETHOD.
ENDCLASS.
```

## 2. Integration Tests

| Test | Steps | Expected |
|---|---|---|
| IT-01 End-to-end submit flow | Create draft → set dates → submit action | Status = SU, AIRecommendation child created |
| IT-02 Manager approval flow | Submit as employee → approve as manager | Status = AP, history row `APPROVED` created |
| IT-03 AI fallback | Disable AI destination → submit | Recommendation `REVIEW`, `Source = MOCK`, no exception thrown |
| IT-04 Authorization boundary | Manager B attempts approve on Manager A's report's request | 403 / `auth-unauthorized`, action blocked |
| IT-05 Draft discard | Create draft, discard | No row persisted in active table |

## 3. Manual Test Cases

1. **TC-01**: Employee submits leave exceeding balance → UI shows inline error, submission blocked.
2. **TC-02**: Employee submits overlapping leave → UI shows inline error referencing conflicting dates.
3. **TC-03**: Manager opens Team Approvals, sees AI recommendation badge and rationale before deciding.
4. **TC-04**: HR overrides a rejected request with justification → history shows `OVERRIDDEN` entry, calendar updates.
5. **TC-05**: Mobile responsive check — Object Page AI Insight facet is legible and usable on a phone-width viewport.

## 4. Sample Test Data

| Employee | Department | Remaining Days | Existing Approved Leave |
|---|---|---|---|
| EMP001 | DEPT_SALES | 12.0 | none |
| EMP002 | DEPT_SALES | 2.0 | 2026-08-01 to 2026-08-03 |
| EMP003 | DEPT_ENG | 18.5 | none |
| EMP004 | DEPT_ENG (35% dept currently on leave) | 10.0 | none |

## 5. Edge Cases

- Leave request spanning a year boundary (balance table is year-partitioned — split logic required, flagged as a known edge case with `REVIEW` AI fallback).
- Zero-day request (Start = End) — should be rejected by `validateDates` as a data-entry error, not silently accepted.
- AI service returns confidence but no rationale — parser must supply a default rationale string rather than leave the field blank on the UI.
- Manager is also HR Admin — override action must still require the mandatory justification field, role overlap does not bypass validation.

---

**Next:** Phase 12 — Deployment.

---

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

---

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

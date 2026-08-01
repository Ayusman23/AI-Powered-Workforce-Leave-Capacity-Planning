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

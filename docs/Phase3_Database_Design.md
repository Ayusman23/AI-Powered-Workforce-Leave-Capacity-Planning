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

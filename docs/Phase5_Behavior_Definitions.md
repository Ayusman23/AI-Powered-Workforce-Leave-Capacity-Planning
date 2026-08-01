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

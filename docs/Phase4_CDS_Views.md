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

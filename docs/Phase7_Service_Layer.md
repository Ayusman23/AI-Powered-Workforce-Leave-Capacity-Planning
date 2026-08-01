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

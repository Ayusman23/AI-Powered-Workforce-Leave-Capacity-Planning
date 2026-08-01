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

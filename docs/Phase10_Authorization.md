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

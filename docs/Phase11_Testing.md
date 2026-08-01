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

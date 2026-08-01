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

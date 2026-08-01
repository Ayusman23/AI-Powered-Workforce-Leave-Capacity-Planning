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

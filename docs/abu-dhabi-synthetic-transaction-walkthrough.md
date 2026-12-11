# Abu Dhabi Pilot — Synthetic Transaction Walkthrough

**Pilot:** AUH-MALAFFI-DIAGNOSTIC-CONTINUITY-01  
**Review date:** 11 December 2026  
**Status:** synthetic design test only; no live provider or patient data.

## Purpose

Exercise the proposed observation protocol end-to-end before requesting operational records. The walkthrough tests whether the event model distinguishes access, data availability, clinical consideration, test decisions, exceptions, result return and patient follow-up.

All patient tokens, provider identifiers, dates, results and events are fictional. They are not actual Malaffi screens, system logs, clinical advice or evidence of performance.

## Scenario A — Prior result visible and considered

**Token:** SYN-AUH-001

| Time (GST) | Event | Evidence interpretation |
|---|---|---|
| 09:00 | Outpatient encounter opened | Encounter exists |
| 09:04 | Correct patient record matched | Match event; no real identifiers |
| 09:06 | Malaffi accessed | Access does not prove meaningful review |
| 09:08 | Prior laboratory result visible | Specific data item available in scenario |
| 09:10 | Clinician documents consideration and rationale | Documented consideration |
| 09:12 | No repeat test ordered; alternative plan documented | Decision recorded, not independently judged |
| 09:25 | Patient receives explanation and follow-up instructions | Communication evidence |

Expected classification: prior data available and documented as considered.

Do not conclude that an unnecessary test was prevented, money was saved or outcomes improved.

## Scenario B — Relevant data not visible; exception route used

**Token:** SYN-AUH-002

| Time (GST) | Event | Evidence interpretation |
|---|---|---|
| 10:00 | Outpatient encounter opened | Encounter exists |
| 10:03 | Correct patient record matched | Match event |
| 10:05 | Malaffi accessed | Access recorded |
| 10:07 | Expected prior result not visible in current view | Absence from view does not prove source absence |
| 10:09 | Missing-data exception recorded | Exception acknowledged |
| 10:12 | Approved source-record request/fallback initiated | Alternative route initiated |
| 10:20 | Clinician independently decides and documents rationale | Clinical authority retained |
| 11:30 | If ordered, result becomes available | Fictional result event |
| 13:00 | Review and patient communication recorded | Follow-up evidence |

Expected classification: relevant data not visible; exception route used.

Do not conclude Malaffi failed, the source provider failed to transmit, or the patient must repeat a test. Further source, transmission, dataset-scope and encounter-context evidence is needed.

## Scenario C — Access exists; specific data category scope unconfirmed

**Token:** SYN-AUH-003

| Time (GST) | Event | Evidence interpretation |
|---|---|---|
| 14:00 | Outpatient encounter opened | Encounter exists |
| 14:04 | Malaffi accessed | Access recorded |
| 14:06 | Requested historical document not available in current view | Data category/status needs confirmation |
| 14:09 | Authorised operator checks dataset/source scope | Scope validation requested |
| 14:15 | Clinical decision and fallback documented | Care pathway documented |
| 15:00 | Patient informed of next step | Communication evidence |

Expected classification: access confirmed; specific dataset availability unconfirmed.

Do not conclude all data is absent, the platform is defective or all providers share the same gap.

## Event taxonomy

- accessed
- record_matched
- data_visible
- data_not_visible
- data_not_in_scope
- considered_documented
- exception_opened
- fallback_initiated
- test_ordered
- test_not_ordered
- result_available
- result_reviewed
- patient_informed

## Control checks

1. Correct patient match precedes data use.
2. Access occurs before the relevant test decision where required.
3. Data category and source are identified; access is not conflated with availability.
4. Missing data triggers an exception and safe fallback.
5. Clinical decision authority remains with the treating clinician.
6. Repeat-test decisions are not automatically classified as duplication or waste.
7. Result receipt, review and patient communication are separately evidenced.
8. Event timestamps and system source are retained for reconciliation.

## Synthetic walkthrough acceptance criteria

The design passes if it can represent all three scenarios without assigning fault; distinguish access, visibility and documented consideration; distinguish not visible from confirmed not in scope; preserve clinician authority; separate result receipt, review and patient communication; and expose missing evidence.

**Design result:** the proposed data model can represent these states conceptually. This is not a software integration test, clinical validation, provider audit or live Malaffi test.

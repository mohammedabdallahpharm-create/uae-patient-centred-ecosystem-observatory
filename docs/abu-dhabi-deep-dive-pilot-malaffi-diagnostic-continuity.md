# Abu Dhabi Deep-dive Pilot 01 — Malaffi-Informed Diagnostic Continuity

**Review date:** 11 December 2026  
**Emirate:** Abu Dhabi  
**Pilot status:** Design-ready; operational validation not started.  
**Evidence boundary:** Official policy, platform and service pages reviewed; no provider logs, patient records, audit results or interviews obtained.

## 1. Pilot question

When a patient attends an Abu Dhabi primary-care or outpatient provider and a clinician considers a laboratory or radiology examination, how reliably is relevant prior clinical information found and considered through Malaffi before the new test is requested — and what happens when the relevant information is unavailable, incomplete, delayed or clinically unsuitable?

This is a patient-journey and information-continuity pilot. It is **not** an audit finding, a claim that duplicate tests are occurring, a test of Malaffi's clinical accuracy, or a cost-saving estimate.

## 2. Why this is the first Abu Dhabi case

The DoH circular dated 19 February 2026 (Circular 2026/30) directs clinicians, including doctors and nurses, to use Malaffi before requesting laboratory or radiology examinations. It explicitly connects the requirement to reviewing prior clinical data and avoiding unnecessary repeated examinations.

DoH's HIE standards page states that 2026 data standards and a Minimum Data Set apply to information transmitted from source EMR systems and reference laboratory information systems to Malaffi. The standards page is a living technical source; capture the applicable version and effective date before fieldwork.

Malaffi's end-user FAQ states that all in-scope Abu Dhabi facilities are connected, but datasets are captured in phases and not all datasets may be immediately available. It also distinguishes Malaffi's Abu Dhabi scope from Riayati in the Northern Emirates and Nabidh in Dubai. This creates a testable distinction between platform connectivity and the availability of a particular patient's relevant data at the point of care.

Official sources:
- DoH Circular 2026/30, 19 February 2026: https://www.doh.gov.ae/-/media/04C7CDE980824E4C8AAB804F07823AE3.ashx
- DoH HIE Standards 2026: https://www.doh.gov.ae/en/resources/HIE
- Malaffi end-user FAQ: https://www.malaffi.ae/faq-end-users/general/
- DoH Public Health Facility Map: https://stem.doh.gov.ae/publicmap/
- DoH Primary Care provider list: https://www.doh.gov.ae/en/programs-initiatives/Primary-Care
- DoH health insurance complaint service (only if a separate insurance issue arises): https://www.doh.gov.ae/en/request-for-submitting-health-insurance-complaint

## 3. Bounded pilot design

**Proposed setting:** One DoH-licensed primary-care or outpatient provider in Abu Dhabi emirate, with a connected laboratory and/or radiology workflow. The provider is not yet selected. Facility selection must be based on current licence, location, services, Malaffi participation and written permission.

**Proposed pathway:** outpatient encounter → clinician reviews relevant history in Malaffi → decides whether a laboratory/radiology examination is indicated → test order or documented decision not to order → test completion/result availability → follow-up and patient communication.

**Pilot unit:** one eligible outpatient encounter in which a clinician considers a laboratory or radiology examination. Do not include emergency care in the first pilot unless separately approved and designed.

**Initial sample:** a feasibility sample to be agreed with the provider and ethics/privacy governance. Do not set a numerical target before confirming encounter volumes, data access, approval and operational burden.

**Time window:** choose a prospective, explicitly dated observation window after approvals. Do not infer retrospective completeness from current dashboards.

## 4. Patient-centred journey and evidence checkpoints

| Journey step | Patient question | Evidence to request | What it can establish |
|---|---|---|---|
| Appointment and arrival | Does the care team know why I came and what happened before? | encounter metadata; patient-reported prior test/visit context | context captured, not necessarily complete |
| Clinical assessment | Did the clinician review relevant prior information? | timestamped Malaffi access/audit event where permitted; clinical note | access and documented consideration |
| Test decision | Was a new test clinically needed? | order, clinical rationale, relevant prior result and date | documented decision, not independent clinical appropriateness unless clinically reviewed |
| Data unavailable | What happens if the record/result is missing? | exception workflow, external-record request, escalation and patient communication | whether a safe fallback exists |
| Test delivery | Was the requested test completed and result returned? | order/result timestamps and status | process continuity |
| Follow-up | Was the result reviewed and explained? | review status, follow-up note and patient communication evidence | continuity and patient-facing closure |

## 5. Hypotheses to test — not findings

1. A relevant prior result is available in Malaffi and is reviewed before a new order.
2. A prior result exists but is not easily discoverable or is not surfaced in the clinician workflow.
3. A relevant result is not yet available because of phased dataset capture, source-system delay or another documented reason.
4. A clinician appropriately repeats a test because the earlier result is outdated, clinically unsuitable, technically incomplete or the patient's condition has changed.
5. A new test is ordered without a documented reason despite a potentially relevant prior result.
6. A cross-emirate encounter is not visible to the treating clinician in the same way as an in-emirate encounter.
7. The patient is asked to repeat or retrieve information because the record cannot be found or confidently matched.

No hypothesis is to be labelled a system failure without event-level evidence, clinical context and validation with the responsible provider.

## 6. Minimum event trace

For each sampled encounter, request only the minimum approved, pseudonymised fields:
- pilot encounter token;
- provider branch and service;
- event timestamp and time zone;
- whether Malaffi was accessed before the test decision;
- relevant data category sought (e.g. laboratory result or radiology report/image);
- whether a potentially relevant prior item was available;
- whether the clinician considered it (documented/unknown);
- test decision (ordered/not ordered/deferred/other);
- documented reason category;
- exception or escalation route if information was unavailable;
- test completion/result status and timestamps;
- follow-up review and patient communication status.

Do not place names, Emirates IDs, full dates of birth, medical record numbers, raw clinical notes, images, credentials, access tokens or identifiable patient records in this public repository. Keep any approved linkage key inside the provider's controlled environment.

## 7. Candidate measures — calculate only after data validation

| Measure | Numerator | Denominator | Guardrail |
|---|---|---|---|
| Pre-decision Malaffi access rate | eligible encounters with recorded access before test decision | all eligible sampled encounters | access event does not prove meaningful review |
| Relevant prior-data availability rate | encounters where relevant prior data was available | encounters where relevant prior data was sought or expected | define relevance with clinical reviewers |
| Documented consideration rate | encounters with evidence prior data was considered | encounters where relevant prior data was available | documentation may under-record actual thought |
| Repeat-test rationale documentation rate | repeat orders with recorded reason | all repeat orders in sample | a documented reason is not proof of appropriateness |
| Missing-data exception closure rate | missing-data cases with documented safe resolution | all missing-data cases | define safe resolution with clinical governance |
| Result follow-up completion rate | completed tests with documented review and patient communication | tests requiring follow-up within the observation window | allow for clinically appropriate follow-up intervals |

Do not label a test as unnecessary solely because a prior test exists. Clinical appropriateness requires qualified clinical review and context. Do not calculate financial savings from this pilot unless a separate validated costing design is approved.

## 8. Actor and accountability map

- **Patient/member:** provides history, raises concerns, receives explanation and follow-up; should not carry responsibility for system reconciliation.
- **Treating clinician:** makes the clinical decision and documents relevant consideration and rationale.
- **Provider organisation:** owns workflow, staff training, EMR configuration, escalation, clinical governance and audit trail.
- **Laboratory/radiology service:** owns test execution, result integrity and timely result transmission under its applicable arrangements.
- **Malaffi operator (ADHDS):** operates the HIE platform under the DoH partnership; technical incident ownership and service-level obligations require contract/operational confirmation.
- **DoH:** regulator and policy owner for the applicable emirate standards and circulars.
- **Privacy/data governance function:** authorises lawful access, minimisation, retention, de-identification and approved research use.

Do not infer that the HIE operator owns clinical decisions or provider documentation. Do not infer that a platform access event proves the clinician used the information in a decision.

## 9. Control tests

1. Is the correct patient record matched before use?
2. Is Malaffi accessed before the relevant laboratory/radiology request, in line with the applicable DoH circular?
3. Can the clinician identify the date, source and context of the prior result?
4. Is there a safe workflow when a relevant result is absent or unavailable?
5. Are repeat-test decisions clinically reasoned and documented?
6. Are result transmission and clinician review traceable?
7. Does the patient receive understandable communication and follow-up?
8. Are access rights, audit logs and privacy safeguards operating as approved?

The pilot tests both control design and control operation. A written policy alone is not evidence that the control worked in an encounter.

## 10. Required approvals and evidence gates

Before fieldwork:
- obtain written participation approval from the selected provider;
- confirm the current facility licence and applicable DoH scope;
- obtain clinical governance approval for the sample and review method;
- obtain privacy/data governance approval and determine whether research ethics review is required;
- agree data minimisation, pseudonymisation, secure transfer, retention and destruction;
- confirm whether Malaffi audit events can lawfully be used for this purpose;
- confirm current HIE standards version and applicable circulars;
- agree clinical reviewer qualifications and adjudication rules;
- agree patient communication and escalation safeguards.

If access to identifiable or patient-level information is not authorised, use aggregate operational data or a synthetic walkthrough and label the limits clearly. Do not attempt to access Malaffi or provider systems without explicit authorisation.

## 11. Known limits and unresolved questions

- No provider has agreed to participate.
- No Malaffi audit logs, EMR records, laboratory/radiology events or patient interviews have been obtained.
- Public platform descriptions and policy circulars do not establish compliance at an individual facility.
- Data availability is phased; connectivity does not prove every dataset is present.
- A prior result's presence does not mean repeating the test is clinically inappropriate.
- Cross-emirate data access and Riayati/NABIDH interoperability must be tested against the relevant patient encounter and authorised user context.
- This pilot does not evaluate insurance coverage, pre-authorisation, claim payment or patient cost. Those can be a separate linked financial-access module after a provider and payer pathway are selected.

## 12. Exit criteria

The Abu Dhabi pilot can move from **design-ready** to **fieldwork-ready** when a provider, service pathway, approval route, sample design, data dictionary and clinical review protocol are agreed.

It can move to **operationally validated** only after authorised encounter evidence is reconciled, exceptions are reviewed, control tests are completed, and findings are reported with limitations.

**Current conclusion:** Abu Dhabi has a strong, current policy-led pilot opportunity around Malaffi-informed diagnostic continuity. The evidence supports the pilot question and design, not a conclusion about current compliance, duplication rates, patient harm or savings.

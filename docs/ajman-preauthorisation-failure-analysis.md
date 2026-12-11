# Ajman Pilot — Pre-authorisation Failure Analysis

**Review date:** 11 December 2026  
**Case type:** Fully synthetic process analysis; no real patient, provider, insurer or claim.  
**Trigger:** “Pre-authorisation not found in payer record.”  
**Purpose:** Convert a vague denial message into a testable failure tree without assuming coverage, fault or patient liability.

## 1. Why this stage matters

The message describes what one system could not find. It does not, by itself, establish what happened across the full transaction. The request may not have been required, may not have been sent, may have been routed incorrectly, may have reached an intake system but failed to link to the member or claim, or may have been approved but not surfaced to adjudication.

The analysis therefore separates:
- **Rule failure:** was authorisation required?
- **Handoff failure:** was the request transmitted and received?
- **Data/linkage failure:** was it matched to the right policy, member, service and claim?
- **Decision failure:** was it pending, incomplete, approved or rejected?
- **Communication/redress failure:** did the patient receive an intelligible written explanation and usable next step?

All branches below are hypotheses, not confirmed Ajman market failures.

## 2. Failure tree

| Branch | Testable hypothesis | Evidence that can confirm or reject it |
|---|---|---|
| A. Authorisation not required | The exact service did not require pre-authorisation under the applicable policy | Dated policy/TOB, service code, written payer confirmation |
| B. Not submitted | Provider did not transmit a required request | Provider workflow audit trail, outbound log, applicable rule |
| C. Wrong route or recipient | Request went to the wrong channel, payer, TPA, plan or member record | Destination endpoint, routing configuration, identifiers, acknowledgement |
| D. Submitted, not received | Provider transmitted but payer/TPA has no matching intake event | Provider transmission ID, gateway receipt, payer inbound log |
| E. Received, not linked | Request reached payer/TPA but was not attached to the right member, policy, service or case | Intake record, matching outcome, exception queue, audit trail |
| F. Incomplete request | Required clinical/administrative information was missing | Payer query, missing-item list, provider response and receipt |
| G. Pending or delayed | Request remained pending or entered manual review | Status history, queue timestamps, reviewer referral, decision time |
| H. Approved but not visible | Approval exists but is not linked to the claim or is outside the claim's matched scope | Approval ID, approved scope, claim line, linkage/interface logs |
| I. Code/message mismatch | Internal reason, provider status and patient message conflict | Adjudication code, remittance advice, portal message, written insurer decision |
| J. No usable escalation/continuity | Patient cannot identify complaint owner, documents, next route or interim care/payment position | Complaint channels, case reference, assigned owner, written response, continuity communication |

### Decision gate

**First question:** Was pre-authorisation required for this exact service, member, plan, branch and date?

- If **no**, investigate whether the denial reason was misapplied.
- If **yes**, reconstruct submission → receipt → completeness → decision → claim linkage.
- If **unknown**, stop. Obtain the relevant policy/TOB or written payer confirmation. Do not assign blame.

## 3. Evidence ownership matrix

### Provider
- Clinical order and exact service code.
- Rule check performed before service.
- Request payload, submission timestamp, channel and destination.
- Transmission acknowledgement and transaction/reference ID.
- Payer queries and provider responses.
- Claim submission and billing records.

### Insurer / delegated TPA
- Legal insurer identity, exact plan and applicable policy rule.
- Inbound request and intake timestamp.
- Member/policy/service matching result and exception queue.
- Review history, authorisation decision and approved scope.
- Claim adjudication record and written reason.
- Evidence of the TPA's delegated role for the specific activity.

### Patient
- Member certificate and policy dates.
- Relevant benefit schedule/policy wording.
- Provider, service and visit details.
- Messages and reference numbers.
- Itemised bill and written patient-liability position.
- Complaint copy, delivery proof and case reference.
- Care plan and continuity communications.

**Privacy rule:** never place names, Emirates IDs, policy numbers, member IDs, medical records or identifiable claim data in this public repository. Use synthetic identifiers for workflow testing.

## 4. Potential patient impacts — not observed outcomes

Possible consequences to test include:
- Time lost between clinical order and decision.
- Repeat contacts, submissions or visits.
- Unplanned out-of-pocket exposure.
- Delay or interruption of diagnostics/treatment.
- Administrative burden and uncertainty.
- Reduced trust because the patient cannot understand who owns the next action.

Candidate measures:
1. Elapsed time from clinical order to final authorisation decision.
2. Resubmissions per authorisation request.
3. Share of requests with matching provider and payer transaction IDs.
4. Share of denials supported by a traceable written reason.
5. Time to first substantive internal complaint response.
6. Documented care delays attributable to the authorisation workflow.

These are proposed measures, not current UAE performance statistics.

## 5. Legal and jurisdictional guardrails

- **Current federal anchor:** Federal Decree-Law No. 6 of 2025, Article 148(3)–(4). It addresses decisions on customer complaints/claims, written reasons for whole or partial rejection, and the dispute route under the law and established procedures.
- **Superseded reference:** Federal Decree-Law No. 48 of 2023 is marked repealed in the CBUAE Rulebook. Its Article 101 must not be described as the current federal legal anchor.
- **Sanadak:** its public eligibility page and FAQ have shown inconsistent waiting-period guidance (15 vs 30 calendar days). Verify the current route-specific eligibility before calculating an escalation date.
- **Northern Emirates:** MOHAP's medical complaint route is not the insurance/financial dispute route.
- **Dubai:** DHA/DHIC complaint standards are Dubai-specific. Their timelines and procedures must not be applied automatically to Ajman.

## 6. Controlled validation protocol

1. Obtain a current, non-personal policy/TOB example and confirm whether the exact service category requires authorisation.
2. Use fictional transaction IDs and mock records to test the evidence matrix before seeking any live case.
3. If a real case is later studied, obtain explicit consent, use secure channels, and publish only de-identified aggregate findings.
4. Interview provider billing, insurer/TPA operations and patient-facing staff separately; distinguish recollection from system evidence.
5. Classify each branch as **supported**, **contradicted**, **unresolved** or **not testable**, with source, date and confidence.
6. Never infer fault or patient liability from a single portal status.

## 7. Recommended next test

Start with the boundary between **submitted_not_received** and **received_not_linked**. It is a high-value diagnostic split because it can be tested by reconciling a provider-side transmission ID with the payer/TPA inbound log and exception queue.

The next deliverable should be a mock transaction trace with matching timestamps and identifiers—not another broad ecosystem map.

## Source links

- Federal Decree-Law No. 6 of 2025, Article 148 (CBUAE Rulebook): https://rulebook.centralbank.ae/en/rulebook/article-148-protection-customers-licensed-financial-institutions
- Federal Decree-Law No. 6 of 2025 (CBUAE): https://rulebook.centralbank.ae/en/rulebook/federal-decree-law-no-6-2025-regarding-central-bank-regulation-of-financial-institutions-and
- Dubai Health Insurance Complaints Management Guidelines (Dubai only): https://www.isahd.ae/content/docs/PD-04-2025%20Insurance%20Complaints%20Management.pdf
- Sanadak complaint eligibility: https://www.sanadak.gov.ae/en/make-a-complaint/complaint-eligibility/
- Sanadak FAQ: https://www.sanadak.gov.ae/en/faqs/
- MOHAP private medical-facility complaints and jurisdiction: https://www.mohap.gov.ae/en/w/complaints-about-private-health-and-pharmaceutical-facilities-and-their-medical-staff

# Synthetic Case — Ajman Outpatient Claim Denial to Appeal

**Review date:** 11 December 2026  
**Case type:** Fully synthetic process simulation; no real patient, provider, insurer, claim or clinical record.  
**Geography:** Ajman, Northern Emirates, UAE.  
**Purpose:** Test whether the observatory can trace a disputed insurance decision from the patient's perspective without assuming that the denial is wrong or that the service is covered.

## Case brief

A fictional adult employee in Ajman holds an assumed active Basic Health Insurance policy. The patient attends a fictional clinic for a non-emergency consultation. The clinician orders a diagnostic service. The fictional payer later issues a partial or full claim denial with the stated reason: **“pre-authorisation not found in the payer record.”**

This reason is a scenario input, not a documented WHI rule or a claim that pre-authorisation was required for any particular real service. The patient's central question is:

**Was this exact service eligible under my exact policy, was pre-authorisation required, was the request correctly submitted, and has the payer explained the decision in writing?**

No network, service, tariff, co-payment, claim value or patient liability is assumed.

## Scenario assumptions

| Item | Scenario value | Evidence status |
|---|---|---|
| Patient | Fictional adult employee resident in Ajman | Synthetic |
| Policy | Assumed active Basic Health Insurance policy | Assumption; not member-verified |
| Provider | Fictional clinic and branch | Synthetic; not a real provider match |
| Service | Non-emergency outpatient consultation plus diagnostic service ordered by clinician | Synthetic; exact code intentionally omitted |
| Payer | Unnamed fictional insurer; TPA may be delegated administrator | Synthetic; legal insurer must be identified before complaint escalation |
| Decision | Claim denied or pended because “pre-authorisation not found” | Scenario input only |
| Amount | Not specified | Unknown; no invented bill or tariff |
| Coverage | Not determined | Requires policy, network, service and branch evidence |

## Patient-centred investigation

### 1. Obtain the actual decision

Ask the provider and payer for:
- Claim reference and date of decision.
- Full written denial / reduction reason, not only a portal status code.
- Exact service line(s) affected.
- Policy clause, benefit rule or authorisation requirement relied upon.
- Whether the decision is final, pended for information, or eligible for reconsideration.
- The identity of the insurer that issued the policy and the administrator that processed the claim.

**Current legal anchor:** Article 148 of Federal Decree-Law No. 6 of 2025 states that where an insurance claim is rejected wholly or partly, the insurance company must state its reasons in writing. Identify the legal insurer and do not attribute a TPA processing action to the insurer without evidence.

Source: https://rulebook.centralbank.ae/en/rulebook/article-148-protection-customers-licensed-financial-institutions

### 2. Reconstruct the authorisation handoff

Build a timestamped record:
1. Clinician's order and clinical indication.
2. Provider's check of the member's plan and service rules.
3. Whether pre-authorisation was required for this exact service under this exact policy.
4. If required, who submitted it, through which channel, and when.
5. Reference number, attachments and payer/TPA acknowledgement.
6. Any request for additional information and the response.
7. Final authorisation response, including conditions and validity period.

**Do not assume:** a missing authorisation number proves that no request was sent; a provider submission proves that the payer received or approved it; or a generic pre-authorisation rule applies to every diagnostic service.

### 3. Identify the actual failure point

| Possible finding | Evidence needed | What it would support |
|---|---|---|
| Authorisation was not required | Applicable TOB / policy wording or written payer confirmation | Potential challenge to a denial based solely on absent authorisation |
| Authorisation was required but not submitted | Policy rule plus provider workflow/logs | Provider-side process issue to investigate |
| Request was submitted but not received | Provider transmission log and payer/TPA intake record | Submission/receipt reconciliation |
| Request was received but incomplete | Payer query, missing-document list and provider response | Documentation remediation |
| Request was approved but claim denied | Approval reference, service/date/branch match and claim record | Reconciliation of approval scope with adjudication |
| Request was denied on clinical grounds | Clinical rationale, applicable policy rule and reviewer record | Clinical reconsideration route, not merely an admin correction |
| Evidence remains insufficient | Missing or conflicting records | Keep outcome unknown; do not assign blame |

### 4. Submit an internal written complaint

The fictional patient sends a complaint to the insurer's official complaint channel, copying the provider only where appropriate and with the patient's consent.

The complaint requests:
- Confirmation of the exact policy and network used to adjudicate.
- The exact service and branch assessed.
- The applicable pre-authorisation rule and policy clause.
- Search of payer/TPA intake logs using the provider's submission reference and timestamp.
- A written explanation of the decision and a corrected adjudication if the record supports it.
- Confirmation of the patient amount currently due and whether collection is paused during review (do not assume it is).
- A case reference and response timeline.

Retain delivery proof and every response. Do not submit unnecessary patient identifiers or full clinical records unless required through a secure, authorised channel.

### 5. Check external escalation eligibility — do not guess the waiting period

Sanadak's current public Complaint Eligibility page states a 15-calendar-day condition after an internal complaint. Its current FAQ separately says to wait 30 calendar days in the section for complaints against licensed financial institutions and insurance companies. These official public pages are inconsistent.

**Operational rule for this case:** do not calculate an escalation date from either number until the patient checks the current insurance-complaint eligibility flow or obtains written clarification from Sanadak for the exact complaint type. Keep the complaint date, proof of receipt and all written responses.

Sanadak handles eligible complaints against CBUAE-licensed insurance companies and lists health insurance among complaint categories. It does not follow that every standalone TPA or healthcare provider is independently within its jurisdiction. Identify the licensed insurer and the legal subject of the complaint first.

Sources:
- https://www.sanadak.gov.ae/en/make-a-complaint/complaint-eligibility/
- https://www.sanadak.gov.ae/en/faqs/
- https://www.sanadak.gov.ae/en/make-a-complaint/

### 6. Keep the Northern Emirates jurisdiction boundary clear

MOHAP's medical complaint process for MOHAP-registered private facilities in the Northern Emirates addresses medical practice. Its published service material says financial and insurance complaints are not handled through that medical complaint route.

Therefore:
- A clinical negligence or medical-practice allegation may require a separate competent medical-regulator route.
- A claim payment, coverage or insurance-conduct dispute must be directed through the applicable insurer and competent insurance/consumer route.
- Do not send a financial dispute to MOHAP as if it were a medical-liability complaint.

Source: https://www.mohap.gov.ae/documents/20117/454960/552d8385-1eed-4c0c-b042-8b2385b18f23.pdf/2e2c14d9-6486-0186-96cd-c2d0a9411bf3?t=1737610309184#page=1

## Decision tree

1. Is policy/member eligibility confirmed for the service date? If no, resolve eligibility first.
2. Is the exact branch and service confirmed under the exact plan/network? If no, do not decide coverage.
3. Was pre-authorisation required? If unknown, obtain the applicable policy rule or written payer confirmation.
4. If required, is there proof of submission and payer receipt? Reconcile provider and payer logs.
5. Is there a written reason from the insurer? Request it; distinguish insurer decision from TPA processing.
6. Has the insurer completed its internal complaint process? Keep dated evidence and case reference.
7. Does Sanadak eligibility apply to this legal insurer and complaint? Verify current eligibility and clarify the conflicting public waiting-period guidance.
8. What happens to ongoing care and the disputed bill? Obtain a separate written continuity and payment arrangement; escalation does not itself guarantee either.

## Evidence packet and case log

| Evidence item | Status at case start | Required next action |
|---|---|---|
| Active member certificate and policy dates | Assumed only | Obtain fictional case copy |
| Plan, network and exact branch | Unknown | Confirm against current dated directory and member policy |
| Service code and benefit rule | Unknown | Obtain itemised service and applicable TOB |
| Pre-authorisation requirement | Unknown | Obtain policy rule / written payer confirmation |
| Provider submission record | Unknown | Request timestamp, channel and reference |
| Payer/TPA intake record | Unknown | Request trace against submission reference |
| Written denial reason | Scenario statement only | Obtain formal insurer decision |
| Internal complaint reference | Not yet created | Submit complaint and retain proof |
| Sanadak eligibility | Not assessed | Verify insurer licence, complaint type and current criteria |
| Patient liability and continuity plan | Unknown | Obtain written billing position and care plan |

## What the case demonstrates — and what it does not

**Demonstrates as a process design:** a denial reason must be translated into evidence questions across the patient, provider, insurer and delegated administrator. A fair review needs the policy rule, service details, submission/receipt timestamps and written decision.

**Does not demonstrate:** that WHI Basic covers the fictional service; that pre-authorisation was required; that a provider failed to submit; that a payer acted incorrectly; that the patient owes a particular amount; or that a complaint will reverse the decision.

## Research findings and open questions

1. The current federal legal reference is Article 148 of Federal Decree-Law No. 6 of 2025. Federal Decree-Law No. 48 of 2023, including its Article 101, is marked repealed in the CBUAE Rulebook.
2. Sanadak's public eligibility page and FAQ currently show different waiting-period guidance (15 vs 30 calendar days). The correct route-specific condition needs clarification.
3. The exact insurer(s) and complaint route for the Northern Emirates Basic scheme must be identified from current policy/insurance documents.
4. WHI Basic network identity remains unresolved; no real Ajman facility or service is validated by this synthetic case.
5. No real patient, provider, claim, denial, appeal or outcome data has been collected.

## Next validation task

Obtain a current WHI Basic member-facing policy/certificate template (public, non-personal), identify the legal insurer and complaint contact from official scheme documents, then validate the internal complaint and external escalation route. Do not use a real person's policy or health information without consent and secure handling.

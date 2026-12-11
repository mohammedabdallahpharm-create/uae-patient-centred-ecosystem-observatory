# Abu Dhabi Provider Verification & Engagement Pack

**Review date:** 2026-12-11  
**Pilot:** AUH-MALAFFI-DIAGNOSTIC-CONTINUITY-01  
**Status:** Draft operational preparation only — no provider contacted, selected, or approved.

## 1. Purpose and decision rule

This pack prepares a controlled transition from desk research to a possible one-branch, one-pathway field study. It does not authorise access to provider systems, Malaffi, patient records, or staff time.

**Hard rule:** no weighted score can compensate for a failed legal, licensing, clinical-safety, privacy, ethics, or written-permission gate. Candidates remain `not_verified` until documentary evidence is reviewed.

## 2. Candidate identity and licence verification

For each candidate, capture and independently verify:

- Exact legal facility name and DoH facility licence number.
- Licence status, issue/expiry dates, facility type/subtype and licensed scope.
- Exact physical branch address; distinguish parent group, trade name and branch.
- Whether the named branch is authorised for primary care/outpatient consultation.
- Whether laboratory and/or radiology is licensed and delivered at that branch, or identify the separate referral facility and handoff.
- Current DoH directory/map entry and the date checked.
- Any licence conditions, exemptions or restrictions relevant to the pathway.

A provider appearing on a primary-care list or public map is a discovery lead, not a substitute for a current branch licence and permitted-scope check.

## 3. Malaffi participation and pathway verification

Obtain branch-specific evidence, not group-level assurances:

- Is this exact licensed branch in scope and actively connected to Malaffi?
- Does an exemption apply? If yes, obtain the applicable written basis.
- Which EMR/source systems and named services are connected?
- Which data categories are transmitted, received, and visible to authorised users?
- What is the applicable HIE standards / Minimum Data Set version and effective date?
- Are laboratory and radiology orders/results in scope for this branch and its referral partners?
- How are patient identity matching, duplicate identities, missing records, delayed feeds and data-quality exceptions handled?
- Can authorised staff demonstrate a de-identified workflow without exposing patient information?
- Are access, view, order, result and exception events timestamped and auditable?
- What is the escalation path for platform, source-system or matching issues?

**Do not equate:** facility connection ≠ every dataset available; access event ≠ clinician consideration; result visible ≠ clinically appropriate to rely on it.

## 4. Research governance and permission gates

Before any human-subject activity or patient-level data access, obtain written determinations from the appropriate facility and DoH governance channels. Do not self-classify the project as exempt.

The DoH Research & Innovation portal describes an authorisation process for facilities conducting human-subject research and lists required materials including an application, REC/IRB membership information, ethics training and undertaking. It also describes research proposal, team credentials, data collection sheet and consent materials where applicable. The portal states that the PI and study must be affiliated with an authorised facility. Confirm the current route and applicability directly with DoH before submission.

Required confirmations:

1. Named principal investigator and authorised facility affiliation. Verify whether the proposed site appears on DoH's current authorised human-subject research facility register; if it does not, obtain a documented, acceptable affiliation/site arrangement through an authorised facility before proceeding. The primary-care provider list is not the research-authorisation register.
2. Facility research office / REC / IRB review and written decision.
3. DoH REC/IRB or ADHRTC determination/approval where applicable.
4. Written provider participation and site permission.
5. Clinical governance approval for the diagnostic pathway and any clinical reviewer.
6. Privacy, information security and data-governance approval.
7. Data access agreement / DUA, purpose limitation, retention and deletion schedule.
8. Consent or documented waiver/other lawful basis as approved.
9. Malaffi operator / platform permissions for any platform audit data, where needed.
10. Approved publication, disclosure and incident-escalation arrangements.

Escalate to DoH for the correct review route. DoH's published criteria identify categories such as multi-centre studies, clinical trials, genomics, industry-sponsored research and processing data outside the UAE for ADHRTC review. This pilot must not be assumed to fall inside or outside those categories without formal determination.

## 5. Minimum-necessary data request

Request the least granular information that can answer the research question. Start with process maps, policy documents, data dictionaries, aggregate counts and synthetic demonstrations. Only request encounter-level data if approved and demonstrably necessary.

Potential minimum fields, subject to approval:
- Pseudonymous encounter token generated and retained by the provider.
- Branch/service and encounter date bucket or approved timestamp precision.
- Whether Malaffi was accessed before the test decision (yes/no/unknown).
- Data category sought and availability state (visible / not visible / not in scope / unknown).
- Whether consideration was documented (yes/no/not recorded).
- Test decision category and non-identifying reason category.
- Exception opened/escalated/closed and elapsed-time band.
- Result returned/reviewed and patient communication recorded (yes/no/not recorded).

Do not request direct identifiers, full birth dates, Emirates IDs, MRNs, patient names, phone numbers, raw clinical notes, images, credentials, access tokens or unredacted payloads. The provider retains any linkage key in its controlled environment. No patient-level data enters the public GitHub repository.

## 6. Interview guide

### Facility administrator / operations manager
- What is the exact licensed branch and service scope?
- Which patient pathway and test types are suitable for a bounded pilot?
- Which teams own registration, clinical workflow, diagnostics and follow-up?
- What approvals, operational constraints and service disruptions must be considered?
- Who can authorise site participation and data access?

### Clinical lead / treating clinician
- At what point is Malaffi accessed before a laboratory/radiology decision?
- What makes a prior result clinically relevant, current and reliable?
- How is consideration documented when a prior result is used or not used?
- When is repeat testing clinically justified?
- What is the safe clinical fallback when information is missing or unsuitable?
- Who owns result review, patient explanation and follow-up?

### IT / EMR / HIE administrator
- What exact branch, systems and services are connected?
- Which data categories are sent/received, and how often?
- What do acknowledgement, failed delivery, matching exception and delayed feed look like?
- Which logs exist, who can access them, and at what granularity?
- How are identity mismatch, duplicate records and downtime managed?
- Can an approved, de-identified event extract be produced?

### Laboratory / radiology representative
- Which tests are performed onsite versus referred externally?
- How are orders transmitted and results returned?
- How are corrected, cancelled, delayed or rejected results handled?
- What evidence links the order, result and requesting clinician?

### Quality / patient experience / privacy officer
- How are patient complaints, record corrections and access concerns handled?
- How are patients told about missing records or repeat tests?
- What privacy notices, consent requirements and retention rules apply?
- What incident reporting and research publication approvals are required?

## 7. Facility selection sequence

1. Verify candidate identity and licence.
2. Verify relevant clinical service and diagnostic pathway.
3. Verify branch-specific Malaffi participation and data scope.
4. Obtain governance route and written permission in principle.
5. Assess minimum data feasibility and privacy controls.
6. Score only candidates that pass all hard gates.
7. Select one branch and document reasons, limitations and non-selection of alternatives.

## 8. Evidence labels

Use exactly: `verified_primary`, `corroborated`, `discovery_only`, `not_checked`, `not_provided`, `unknown`. Record source, owner, date checked, branch scope, reviewer and limitations for every item.

## 9. Stop conditions

Stop or redesign if licence/scope cannot be confirmed; no safe clinical owner exists; branch participation/data scope cannot be demonstrated; access would require shared credentials or unauthorised system use; governance/ethics status is unclear; patient confidentiality cannot be protected; or the provider requests claims that the study is an audit, endorsement or compliance certification.

## 10. Official reference points

- DoH Research & Innovation / human-subject research authorisation: https://www.doh.gov.ae/en/research/landing-page
- DoH authorised research institutes and CROs: https://www.doh.gov.ae/en/research/authorized-research-institutes-and-cros
- DoH Standard on Human Subjects Research: https://www.doh.gov.ae/-/media/C07A10ADB6504312A601E3A514D43084.ashx
- DoH HIE standards: https://www.doh.gov.ae/en/resources/HIE
- DoH Circular 2026/30: https://www.doh.gov.ae/-/media/04C7CDE980824E4C8AAB804F07823AE3.ashx
- Malaffi facilities required to connect: https://www.malaffi.ae/providers/facilities-required-to-connect/
- Malaffi end-user FAQ: https://www.malaffi.ae/faq-end-users/general/

**Boundary:** This pack is a research-planning instrument, not legal advice, regulatory approval, clinical guidance, provider audit or evidence that any candidate is connected or compliant.

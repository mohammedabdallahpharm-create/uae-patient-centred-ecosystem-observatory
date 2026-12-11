# Ajman Pilot — Evidence Request & Validation Protocol

**Review date:** 11 December 2026  
**Status:** Proposed research protocol; not a request issued to any organisation and not a completed audit.  
**Related modules:** Actor–Control Matrix, Failure Tree, Mock Transaction Trace.

## 1. Objective and guardrails

This protocol specifies what an authorised reviewer would request to reconstruct a pre-authorisation transaction and test the related controls. It is designed for a real, consented and lawfully accessible case review. It does not authorise access to records, override confidentiality, or establish that any party has failed.

**Non-negotiable boundaries**
- Obtain documented authority, lawful basis and any required patient consent before accessing identifiable records.
- Use the minimum data necessary. Prefer a case-specific random review token over Emirates ID, member number or policy number.
- Exchange identifiable records only through approved secure channels between authorised parties. Never upload raw patient records, screenshots, payloads, credentials or identifiers to this public repository.
- Keep a separate, access-controlled evidence index in the authorised environment. Publish only safely de-identified summaries and aggregate findings.
- Preserve original timestamps, time zone, source system and extraction method. Do not silently normalise or overwrite source evidence.
- Distinguish missing evidence from evidence of non-performance. “Not provided” is not proof that an event did not occur.
- Do not infer fault from a portal status, a single party's account or a synthetic trace.

## 2. Entry criteria and case boundary

Before requesting evidence, confirm:
1. A defined case, service and date range.
2. The exact emirate, facility legal entity and branch.
3. The insurer, policy/plan and any TPA or network administrator involved.
4. The reviewer's authority, purpose, permitted data fields, retention period and secure transfer method.
5. Whether the service was urgent, time-sensitive or routine; clinical urgency is assessed by the treating professional, not by the analyst.
6. Whether pre-authorisation was required under the exact policy, service, branch and date. If this remains unknown, treat it as the first open question.

If authority, lawful access or safe handling cannot be established, stop the record-level review and use public sources or a synthetic walkthrough only.

## 3. Evidence request register

Request only the rows relevant to the case. Ask each organisation for records it controls, not for another organisation's internal records.

| Request ID | From | Evidence requested | Purpose / control IDs | Minimum fields | Validation checks |
|---|---|---|---|---|---|
| E01 | Patient/member, via authorised route | Policy schedule, member certificate/card and relevant benefit wording | Confirm plan identity and dates; C01–C02 | Redacted plan name/code, effective dates, emirate, relevant benefit clause | Dates cover service date; document version and issuer identifiable |
| E02 | Insurer | Written confirmation of authorisation requirement for exact service | C01, C10 | Service code/description, plan, branch, service date, rule/clause, decision authority | Specific to exact plan/service/date; distinguish general guidance from binding determination |
| E03 | Employer/sponsor, if eligibility issue | Enrolment submission/correction record and effective date | C02 | Redacted member token, submission/correction timestamps, effective dates, status | Compare with insurer source-of-truth record; note handoff delays |
| E04 | Provider | Clinical order/referral and request completeness checklist | C03, C09, C15 | De-identified clinical necessity category, service code, order date, required-document checklist | Completeness, provenance and consistency; clinical details minimised |
| E05 | Provider | Pre-authorisation request record and outbound transaction log | C03–C04 | Random case token, transaction/correlation ID, endpoint, timestamp/time zone, payload schema/version, response | Request ID continuity; outbound attempt distinguished from delivery |
| E06 | Integration operator, if separate | Gateway routing, delivery and retry records | C04–C05 | Correlation ID, endpoint, timestamps, acknowledgement/rejection code, retry history | Match IDs across both sides; inspect clock offsets and missing intervals |
| E07 | Insurer/TPA | Receiving gateway acknowledgement, inbound event and intake record | C05–C06 | Correlation ID, acknowledgement/intake IDs, timestamps, acceptance/rejection state | Receiver-side receipt proven; acceptance at gateway distinguished from business acceptance |
| E08 | Insurer/TPA | Member/policy matching result and exception-queue history | C07–C08 | Masked match attributes, rule version, error code, queue ID, assignment and resolution timestamps | Verify matching rule and queue history; do not request raw identifiers unless strictly necessary |
| E09 | Insurer/TPA | Clinical/administrative review queries and submitted responses | C09–C10 | Query text/category, date, requested documents, response dates, reviewer role | Establish what was requested, when, by whom and whether complete |
| E10 | Insurer/TPA | Decision record and authority basis | C10, C13 | Decision ID, status, date, reason, policy clause, decision authority/delegation reference | Written reason is specific and traceable; distinguish pre-auth decision from later claim adjudication |
| E11 | Provider and insurer/TPA | Authorisation-to-claim linkage and claim adjudication trail, if a claim exists | C11, C13 | Authorisation ID, claim ID, service/date match, linkage events, adjudication outcome | Same service and date; identify any mismatch or reprocessing |
| E12 | Provider and payer-facing channels | Patient/provider status history and communications | C12 | Status text/code, timestamp, channel, case reference, contact outcome | Compare user-facing status with event log; note contradictory messages |
| E13 | Insurer/regulated entity | Internal complaint record and written response, if raised | C14 | Complaint reference, receipt date, issue, response date, outcome | Correct entity and route; preserve response and escalation information |
| E14 | Provider, with clinical governance | Documented continuity/safety-net plan where delay affected care | C15 | Clinical urgency assessment, options explained, follow-up and escalation plan | Clinical record reviewed only by authorised personnel; analyst does not make clinical judgement |
| E15 | Each organisation | Relevant audit/access logs and retention/clock metadata | C16 | System name, extraction date, time zone, event IDs, retention limitations | Completeness, provenance, time synchronisation and chain of custody |

## 4. Standard request wording

Use a neutral request that avoids pre-judging fault:

> We are conducting an authorised review of a specific pre-authorisation workflow to understand the sequence of events and test the relevant process controls. Please provide the records your organisation controls for the agreed case token and date window, including transaction references, timestamps with time zone, status/acknowledgement events, exception handling, decision records and relevant policy or delegation references. Please identify unavailable records, retention limits, system changes and any fields redacted. This request does not presume that an error occurred or attribute responsibility. Please transmit any identifiable material only through the agreed secure channel; do not send it to the public research repository.

## 5. Evidence handling and validation

### 5.1 Evidence register fields

For every item, record:
- Evidence ID and request ID.
- Providing organisation and source system.
- Document/event type and date range.
- Received date, extraction date and time zone.
- Custodian or authorised contact role (not personal contact details in public output).
- Original filename or source record reference in the secure environment.
- Integrity check/hash where approved and technically feasible.
- Redaction level and data fields present.
- Provenance, completeness, limitations and reviewer notes.
- Related control IDs, transaction IDs and event IDs.
- Validation outcome and reviewer/date.

### 5.2 Validation tests

1. **Authenticity/provenance:** identify source system, custodian, extraction method and whether the item is original, export or screenshot.
2. **Completeness:** establish the searched systems, time window, filters, retention limits and missing intervals.
3. **Chronology:** preserve original time zone; compare clock offsets; distinguish event time from export/creation time.
4. **Correlation:** link provider, gateway, intake, exception and decision records using stable transaction/correlation IDs. Do not rely on name-only matching.
5. **Semantic consistency:** confirm what each status means in that system. “Accepted” may mean transport receipt, not approval or coverage.
6. **Authority:** verify who made the decision and the applicable policy/contract/delegation basis.
7. **Cross-party reconciliation:** compare independent records and document contradictions rather than choosing one without explanation.
8. **Patient impact:** assess only documented effects; classify possible effects as hypotheses unless supported by evidence.

### 5.3 Evidence outcome labels

| Label | Meaning |
|---|---|
| Verified | Authentic, sufficiently complete and directly supports the specific proposition tested |
| Corroborated | Supported by more than one independent source, but a limitation remains |
| Partially verified | Some elements supported; important fields, interval or linkage missing |
| Contradicted | Reliable evidence conflicts with the proposition; explain the conflict |
| Not provided | Requested evidence was not supplied; no conclusion about whether it exists |
| Not retained / unavailable | Custodian states it is unavailable or outside retention; seek basis and scope |
| Not applicable | Control does not apply, with the reason and authority recorded |
| Inconclusive | Evidence cannot support a reliable conclusion |

A status label applies to a proposition and evidence item, not to the organisation as a whole.

## 6. Interview prompts by actor

Use open, non-leading questions. Record role, date and whether the answer is firsthand, system-derived or recollection.

**Provider**
- What exact rule indicated authorisation was required?
- How was the request created, checked and transmitted?
- What evidence confirms delivery to the intended recipient?
- What does the provider portal status mean operationally?
- What was communicated to the patient, and what continuity options were discussed?

**Insurer**
- Which policy/benefit rule applied on the service date?
- Which system is authoritative for member eligibility and authorisation decisions?
- What constitutes receipt, intake, matching and a formal decision?
- Who held decision authority, and under what delegation?
- How are unmatched requests and complaints tracked?

**TPA / administrator**
- Which functions were delegated for this plan and service?
- Can the TPA make the relevant decision, or only process/recommend it?
- What do gateway acknowledgement and portal statuses mean?
- How are exceptions assigned, aged and escalated?
- Which records can be supplied and which are controlled by the insurer?

**Patient/member**
- What information and instructions were provided, and by whom?
- What status or reason were you told?
- Were you asked to pay, repeat a visit or provide documents?
- Was a next step, contact point or follow-up plan explained?
- What happened to the care plan while the administrative issue was unresolved?

Do not ask patients to diagnose technical system failures or adjudicate contractual responsibility.

## 7. Decision logic for the two trace patterns

### Pattern A — Submitted, not received
- Provider request and outbound event exist, but no receiver-side acknowledgement is found.
- First test: whether the receiver search is complete and covers gateways/intermediaries, correct IDs and clock offsets.
- If provider has only a local “sent” status, classify as **transmission attempted; delivery unconfirmed**.
- Do not conclude “provider failed” or “payer failed” until evidence locates the boundary.

### Pattern B — Received, not linked
- Receiver-side acknowledgement/intake exists, but member/policy linkage is absent or in exception.
- First test: intake persistence, matching keys/rules, source eligibility data and exception queue.
- If intake is proven but matching is not, classify as **received; matching/linkage unresolved**.
- Do not equate technical receipt with coverage approval or assign final decision authority to the TPA without delegation evidence.

### Other outcomes
The review may find that authorisation was not required, the request was incomplete, the service was outside the benefit, the decision was correctly made, or the available records are insufficient. Keep these branches open until tested.

## 8. Reporting standard

A case finding must state:
- Proposition tested and relevant control ID.
- Applicable plan, service, branch, date and jurisdiction (redacted as needed).
- Evidence reviewed and evidence not available.
- Chronology and cross-party reconciliation.
- Outcome label and confidence rationale.
- Whether a control design gap, operating failure, data gap or communication gap is supported.
- Patient impact: observed, reported but uncorroborated, potential/hypothesised, or not established.
- Responsible entity only where supported by authority and evidence.
- Corrective action, owner to confirm, due date and retest evidence.

Never use “root cause confirmed” when the evidence only identifies a plausible contributing factor. Separate **control design**, **control operation**, **decision authority**, and **patient outcome**.

## 9. Stop conditions

Pause or stop if:
- authority, lawful basis or consent is absent or disputed;
- the proposed transfer is not secure or exceeds the approved purpose;
- the record contains unredacted identifiers in a public or unauthorised workspace;
- evidence integrity is uncertain and cannot be resolved;
- a clinical safety concern requires immediate action by the treating provider rather than research review.

## 10. Deliverable boundary

This protocol is a reusable review design. It has not been sent to any organisation, and no real case records have been obtained or examined. The current Ajman pilot remains synthetic. A real validation requires an authorised case, access to records controlled by the relevant parties, and jurisdiction-specific legal/contract review.


> **Geographic scope note:** This protocol is the Ajman pilot implementation of a national Observatory method. The Observatory covers all seven UAE emirates. This case-specific protocol and any Ajman findings must not be treated as national rules or generalised to other emirates; adapt and revalidate authority, scheme, complaint route, policy, contracts and evidence sources locally.

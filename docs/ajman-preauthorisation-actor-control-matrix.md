# Ajman Pilot — Actor–Control Matrix for Pre-authorisation

**Review date:** 11 December 2026  
**Case type:** Synthetic process-control design; not an audit of a real insurer, TPA, provider or patient.  
**Related trace:** `data/ajman_mock_pre_authorisation_transaction_trace.json`

## 1. Purpose

The transaction trace distinguished two failure states: (A) provider transmission attempted but receipt unconfirmed, and (B) receipt confirmed but member/policy matching failed. This matrix turns those states into testable controls.

For each control, it separates:
- **Control owner:** accountable for ensuring the control exists and operates, subject to contract and law.
- **Operator:** performs the step in the workflow.
- **Evidence:** proves the control was performed, not merely that a status screen displayed an outcome.
- **Patient safeguard:** prevents administrative uncertainty from becoming avoidable patient harm.

This is a design hypothesis. Actual ownership must be confirmed from the policy, insurer–TPA delegation, provider contract, system architecture and applicable emirate rules.

## 2. Actor–control matrix

| Control ID | Journey/control point | Control objective | Accountable owner to confirm | Operational operator(s) | Minimum evidence | Failure signal | Patient-facing safeguard |
|---|---|---|---|---|---|---|---|
| C01 | Authorisation rule determination | Establish whether the exact service requires approval for this plan, branch and date. | Insurer / authorised benefit decision-maker | Provider eligibility desk; insurer/TPA rules team | Dated policy/TOB, service code, rule version, written confirmation | Conflicting rule sources or no traceable rule | Do not tell patient approval is mandatory or absent until rule is checked; explain uncertainty and next step. |
| C02 | Member and policy eligibility | Match member to active policy and effective dates. | Insurer; employer/sponsor for accurate enrolment input where relevant | Employer/sponsor, insurer, authorised administrator | Enrolment record, policy dates, source-of-truth response, correction audit | Member/policy mismatch or stale eligibility | Provide a clear correction route; do not make patient resolve invisible back-office data errors alone. |
| C03 | Provider request creation | Ensure the request contains required clinical and administrative fields. | Provider | Treating clinician and provider authorisation/billing team | Clinical order, required fields checklist, creation timestamp, staff/system audit | Missing order, incomplete fields, no request ID | Tell patient what is missing, who must provide it and whether care can safely proceed. |
| C04 | Outbound transmission | Reliably transmit the request to the configured destination. | Provider for its outbound process; endpoint operator for its own service | Provider system/gateway; integration vendor where contracted | Transaction ID, endpoint/config version, timestamp, payload hash, retry log | Timeout, no acknowledgement, repeated retries | Avoid describing an attempted transmission as a completed submission; provide a traceable reference and update time. |
| C05 | Receiving-side acknowledgement | Confirm the intended receiver accepted the transaction at the defined technical boundary. | Receiving system operator for acknowledgement service; governance split by integration agreement | Insurer/TPA gateway or intermediary | Acknowledgement ID, timestamp, correlation ID, acceptance/rejection code | Provider says sent but no receiving acknowledgement | Give provider a clear escalation path; do not ask patient to shuttle technical logs between organisations. |
| C06 | Intake and transaction registration | Create a durable intake record that can be retrieved by transaction ID. | Insurer/TPA intake function, as allocated | Payer/TPA intake platform and operations team | Inbound event, intake ID, correlation ID, immutable timestamp | Acknowledgement exists but no searchable intake record | Maintain a human-assisted trace route when portal lookup fails. |
| C07 | Member/policy matching | Link received request to the correct member, policy and effective period. | Insurer owns authoritative policy/member data; matching operator depends on system/delegation | Insurer/TPA matching service; enrolment data source | Masked match keys, match result, rule version, error code, audit trail | Received request sits unmatched or in exception queue | Do not label the request “not submitted”; show “received—matching issue under review” where supported. |
| C08 | Exception queue handling | Detect, assign, age and resolve unmatched/incomplete transactions. | Insurer/TPA operational owner under delegation | Queue team, system support, provider liaison | Queue ID, reason code, assignment, timestamps, action history, resolution | Unassigned or ageing exception; no owner | Set an accountable contact and next-update expectation; escalate where clinical urgency requires. |
| C09 | Clinical/administrative completeness review | Distinguish missing documents from clinical review or benefit-rule issues. | Insurer or expressly authorised decision-maker | TPA clinical/claims reviewers within scope; provider supplies records | Received document checklist, query, reviewer role/authority, decision trail | Repeated unclear queries or category mismatch | Explain exactly which document/information is needed and who can provide it. |
| C10 | Decision and authority | Ensure the decision is made by an authorised party under the applicable policy and delegation. | Insurer or contractually/regulatorily authorised delegate | Insurer/TPA decision workflow | Authority matrix, policy clause, reviewer/decision ID, timestamp, rationale | TPA communication with no clear decision authority | Identify who made the decision; provide written rationale and review route. |
| C11 | Decision-to-claim linkage | Ensure an approval/denial is attached to the correct service and subsequent claim. | Insurer/TPA claims workflow owner as allocated | Authorisation platform, claims platform, integration support | Authorisation reference, service/date match, claim ID, linkage audit | Approval exists but claim adjudication says none found | Allow correction/reconciliation before treating a status mismatch as patient liability. |
| C12 | Patient/provider status communication | Make system status understandable, accurate and consistent with back-office state. | Insurer/TPA for payer status; provider for its own communication | Portals, call centre, provider front office | Status event, message version, timestamp, contact/call log | Portal says “not found” despite receipt/intake record | Use plain-language statuses; distinguish not sent, not received, received/unmatched, pending, approved and denied. |
| C13 | Written rejection rationale | Provide a traceable reason and policy basis when a claim is wholly or partly rejected, under applicable law. | Insurer statutory responsibility; confirm current legal framework and scope | Insurer claims/complaints function; TPA may support within delegation | Written decision, policy clause, reason code, date, responsible entity | Generic denial code or no written rationale | Give patient/provider a usable explanation and a route to challenge; do not substitute a portal label for the formal decision. |
| C14 | Internal complaint and review | Log, investigate and respond through the correct entity-specific process. | Insurer / regulated entity under applicable complaint rules | Complaint team; TPA/provider supply records as required | Complaint reference, date, issue category, evidence bundle, written response | Complaint lost, misrouted or no response tracking | Tell patient who owns complaint, reference number, required documents and next step. |
| C15 | Clinical continuity and patient safety | Prevent administrative delay from silently interrupting clinically necessary care. | Treating provider for clinical assessment; payer/scheme for coverage decision within its role | Clinician, care coordinator, provider, insurer/TPA liaison | Clinical urgency assessment, documented discussion, safety-net and follow-up plan | Patient left without a clear care plan due to unresolved approval | Clinical team explains safe options and urgency; financial dispute is not treated as a clinical decision. |
| C16 | Audit, reconciliation and learning | Reconstruct events across organisations and identify recurring control gaps. | Each organisation for its own records; joint governance per agreement | Provider, insurer, TPA, integration operator | Correlated event trail, clock context, retention/access log, reconciled incident record | No shared identifier, missing timestamps or conflicting histories | Provide one coordinated case reference where feasible and prevent repeated evidence requests. |

## 3. RACI-style responsibility interpretation

This is not a universal RACI chart. Use the following provisional allocation only as a question set for a real contract review:

- **Provider:** accountable for its own clinical documentation, request creation and outbound submission controls.
- **Insurer:** accountable for policy interpretation, authoritative eligibility/benefit position and insurer obligations.
- **TPA:** responsible for only the operational and decision functions actually delegated, licensed and applicable to the case.
- **Employer/sponsor:** responsible for enrolment data and scheme duties assigned to it; not presumed to adjudicate claims.
- **Patient/member:** supplies information reasonably required and receives clear communication; not accountable for inter-system reconciliation.
- **Integration/network operator:** accountable for the controls assigned to it by contract and system design; do not assume it is a separate party.
- **Treating provider:** retains clinical responsibility for assessment and continuity decisions within its professional role.

Before assigning a definitive RACI, inspect the insurer–TPA agreement, provider contract, authority matrix, exact policy and current emirate-specific rules.

## 4. Control tests for the two synthetic traces

### Scenario A — Submitted, not received

| Test | Expected evidence | Pass condition | If failed |
|---|---|---|---|
| A-T1 Provider outbound event | Provider event log and transaction ID | Immutable outbound attempt with timestamp and destination | Investigate request creation and provider gateway |
| A-T2 Delivery acknowledgement | Receiver/gateway acknowledgement or explicit transport rejection | Receipt boundary is evidenced, or failure is clearly located before it | Reconcile both gateways and routing |
| A-T3 Receiver intake search | Inbound and rejected-message logs searched by correlation ID and time window | Search scope and result documented | Expand search to gateway/intermediary and clock offsets |
| A-T4 Patient status accuracy | Status history and patient/provider message | Status distinguishes attempted from confirmed receipt | Correct status and provide human escalation |

### Scenario B — Received, not linked

| Test | Expected evidence | Pass condition | If failed |
|---|---|---|---|
| B-T1 Receipt/intake | Acknowledgement and intake ID | Transaction is retrievable by correlation ID | Investigate intake persistence and indexing |
| B-T2 Matching rule | Masked match keys, rule version, error code | Mismatch is reproducible and explained | Review source data and mapping logic |
| B-T3 Exception management | Queue assignment and event history | Named operational function owns resolution and ageing is visible | Escalate unassigned/overdue exception |
| B-T4 Patient status | Back-office and portal status history | Patient-facing state reflects received/unmatched status | Correct status and contact patient/provider |

## 5. Control effectiveness measures

No values are available from the synthetic exercise. For authorised real data, define numerator, denominator, observation window and exclusions before reporting:

- **Rule clarity:** percentage of sampled services with a dated, retrievable authorisation rule.
- **Transmission observability:** percentage of outbound attempts with a receiving-side acknowledgement or explicit rejection.
- **Intake traceability:** percentage of acknowledged transactions with a retrievable intake record.
- **Matching success:** percentage of intake records linked automatically within a defined window.
- **Exception ownership:** percentage of exceptions assigned to an accountable queue/team within the agreed control window.
- **Status accuracy:** percentage of patient/provider-facing statuses consistent with back-office event state.
- **Decision traceability:** percentage of sampled decisions with identifiable authority, timestamp and policy rationale.
- **Continuity safeguard:** percentage of delayed cases with a documented clinical follow-up/safety-net plan where indicated.

Do not set numerical targets without baseline data, operational context and stakeholder agreement. Do not compare organisations until data definitions and system coverage are comparable.

## 6. Patient-centred control principles

1. The patient should not carry the burden of reconciling two organisations' technical logs.
2. “Sent”, “received”, “matched”, “under review”, “approved” and “denied” are distinct states.
3. A technical acknowledgement is not an approval of coverage.
4. A missing portal result is not proof that no request exists.
5. A TPA's operational role does not, by itself, establish final decision authority.
6. Administrative status must not replace clinical urgency assessment.
7. A patient-facing message should state what is known, what remains unknown, who is acting and when the next update is expected.

## 7. Evidence required before real-world validation

- Exact policy, schedule and table of benefits effective on the service date.
- Exact provider legal entity, branch and service.
- Written confirmation whether the service requires pre-authorisation.
- Insurer identity and relevant TPA identity.
- Applicable insurer–TPA delegation and decision authority (or reliable confirmation of scope).
- Provider request record and outbound event.
- Receiving-side acknowledgement, intake and exception records.
- Redacted matching and enrolment evidence.
- Formal written decision and internal complaint record if a claim was rejected.
- Clinical continuity documentation where care was delayed.

No real member identifiers or clinical records should enter the public repository. Review any real evidence in an authorised secure environment and publish only aggregated or safely redacted findings.

## 8. Research conclusion

The failure is not adequately described by “pre-authorisation missing”. A robust investigation asks whether the rule applied, whether the request was created and transmitted, whether it was received and linked, who had authority to decide, whether the status communicated to the patient was accurate, and whether a safe continuity plan existed.

**Next stage:** convert this control design into a validation protocol and evidence request pack suitable for a real, authorised case review—without collecting personal data in the public repository.

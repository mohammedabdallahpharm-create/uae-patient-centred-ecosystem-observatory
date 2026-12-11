# Ajman Pilot — Mock Pre-authorisation Transaction Trace

**Review date:** 11 December 2026  
**Case type:** Synthetic workflow simulation; no real patient, provider, insurer, TPA or claim.  
**Trigger:** “Pre-authorisation not found in payer record.”

## Purpose and limits

This simulation distinguishes two different states that may produce the same patient-facing message:

- **Scenario A — Submitted, not received:** provider-side transmission is recorded, but receiving-side receipt is unconfirmed.
- **Scenario B — Received, not linked:** payer/TPA intake is recorded, but the request fails member/policy matching and enters an exception queue.

All timestamps, IDs, endpoints and outcomes below are invented. They are not observations of UAE systems, actual service-level performance, or evidence of a real Ajman failure. The simulation cannot establish authorisation requirements, coverage, fault, liability or patient charges.

## 1. Shared synthetic case envelope

| Field | Synthetic value |
|---|---|
| Case ID | AJM-MOCK-PA-001 |
| Emirate | Ajman |
| Service | Non-emergency outpatient diagnostic service |
| Policy token | BASIC-MOCK-001 |
| Member token | MEM-7F31 |
| Provider token | PRV-AJM-04 |
| Payer/administrator endpoint | PAYER-TPA-MOCK |
| Requested service code | SVC-DIAG-042 (fictional) |
| Urgency | Routine / non-emergency |
| Authorisation requirement | Unknown pending exact policy, service, branch and date check |

## 2. Scenario A — Submitted, not received

| Event | Timestamp (GST, UTC+4) | Actor/system | Event | Evidence reference |
|---|---|---|---|---|
| A1 | 2026-12-11 09:00:00 | Provider workflow | Request created | REQ-A-001 |
| A2 | 2026-12-11 09:02:10 | Provider validation | Local validation passed | VAL-A-001 |
| A3 | 2026-12-11 09:03:00 | Provider gateway | Outbound transmission attempted | TX-A-771 |
| A4 | 2026-12-11 09:03:30 | Provider gateway | Timeout; delivery acknowledgement absent | LOG-A-003 |
| A5 | 2026-12-11 09:05:00 | Payer/TPA intake | No matching inbound event in queried window | IN-A-EMPTY |
| A6 | 2026-12-11 09:20:00 | Provider billing | Status displays “not found” | STAT-A-001 |

**Interpretation:** A provider-side transmission attempt exists, but receiving-side receipt is unconfirmed. This does not prove that the payer lost the request or that the provider failed to submit it.

**Evidence required:** raw outbound event; destination endpoint; gateway receipt and retry history; payer/TPA inbound and rejected-message logs; shared correlation ID; routing configuration effective on the event date.

**Provisional classification:** submitted_not_received_or_receipt_unconfirmed.

**Next investigation:** reconcile transport, endpoint, acknowledgement and inbound logs. Do not assign fault until both sides are reconciled.

## 3. Scenario B — Received, not linked

| Event | Timestamp (GST, UTC+4) | Actor/system | Event | Evidence reference |
|---|---|---|---|---|
| B1 | 2026-12-11 10:00:00 | Provider workflow | Request created | REQ-B-001 |
| B2 | 2026-12-11 10:02:00 | Provider gateway | Request transmitted | TX-B-884 |
| B3 | 2026-12-11 10:02:04 | Payer/TPA gateway | Payload accepted; receipt acknowledgement issued | ACK-B-884 |
| B4 | 2026-12-11 10:02:06 | Payer/TPA intake | Intake record created | IN-B-551 |
| B5 | 2026-12-11 10:02:08 | Matching service | Member/policy match failed | MATCH-B-ERR |
| B6 | 2026-12-11 10:02:09 | Payer/TPA workflow | Request moved to exception queue | EXQ-B-019 |
| B7 | 2026-12-11 10:20:00 | Provider/member portal | Status displays “not found” | STAT-B-EMPTY |

**Interpretation:** Receipt and intake are evidenced, but the request did not link to the expected member/policy record. The root cause and responsible party remain unknown.

**Evidence required:** inbound payload and acknowledgement; masked matching keys; matching-rule version and error definition; exception-queue history; manual correction audit; authoritative enrolment and policy effective-date record.

**Provisional classification:** received_but_not_linked_to_expected_member_or_policy.

**Next investigation:** reconcile identifiers, authoritative enrolment data, matching rules and exception handling. Do not assume the provider supplied incorrect information; payer-side enrolment data or mapping logic may also be involved.

## 4. Side-by-side diagnostic

| Diagnostic | Scenario A | Scenario B |
|---|---|---|
| Provider outbound event | Exists | Exists |
| Receiving-side acknowledgement | Not confirmed | Exists |
| Payer/TPA intake record | No matching record found | Exists |
| Matching failure | Not reached / unknown | Recorded |
| Exception queue | Unknown | Recorded |
| Best next investigation | Transport, endpoint and inbound logs | Identifiers, enrolment data and matching rules |
| Fault / coverage conclusion | None | None |

The discriminating evidence is the receiving-side acknowledgement, intake record, matching result and exception-queue history—not another screenshot of the “not found” status.

## 5. Minimum transaction-trace data contract

A real investigation should join provider and payer/TPA events using a shared correlation identifier. Minimum fields:

- case token; transaction ID; correlation ID;
- timezone-aware event timestamp and source-system clock context;
- event actor, system name and event type;
- destination endpoint (restricted operational evidence);
- pseudonymised policy, member and provider tokens;
- service code and service date;
- acknowledgement, matching, exception and decision statuses;
- controlled evidence reference.

Never store names, Emirates IDs, real policy/member numbers, medical records, unredacted payloads, credentials or other identifiable patient data in this public repository.

## 6. Measures to test on authorised real data

No performance values can be calculated from this simulation. If lawful, authorised event data becomes available, test:

1. **Receipt confirmation rate:** requests with receiving-side acknowledgement / provider transmission attempts.
2. **Unmatched intake rate:** received requests not linked within a defined window / all received requests.
3. **Exception ageing:** time from exception creation to resolution; report median and upper percentiles.
4. **Decision latency:** time from complete request receipt to decision; segment incomplete requests separately.
5. **Duplicate submission rate:** repeated transactions for the same member/service/date window under documented deduplication rules.
6. **Patient-visible status gap:** back-office receipt/status exists while the member/provider-facing status remains “not found”.

Document denominators, observation windows, exclusions, clock synchronisation and system coverage before comparing entities or periods.

## 7. Patient-centred impact model

Potential impacts to investigate, not observed outcomes: avoidable delay in planned diagnostics or treatment; repeated calls, visits or document requests; uncertainty about whether care can proceed; unexpected out-of-pocket exposure; loss of trust when portal status conflicts with back-office records; interruption of follow-up.

Administrative reconciliation must not replace clinical assessment of urgency or a safe continuity-of-care plan.

## 8. Decision protocol

1. Verify whether authorisation is required for the exact policy, service, branch and date.
2. Obtain provider-side outbound evidence.
3. Obtain receiving-side gateway and intake evidence.
4. Join both sides by transaction/correlation ID and normalise timestamps.
5. If receipt is unconfirmed, investigate transport and routing.
6. If receipt exists but matching failed, investigate identifiers, authoritative enrolment data and exception handling.
7. If linked, follow the transaction into completeness review, decision and claim linkage.
8. Obtain the insurer's written reasons where a claim is wholly or partly rejected; a portal status alone is not necessarily the final legal decision.
9. Record the patient-facing explanation and continuity plan.

## Research conclusion

The same message can describe two different operational states: no confirmed receipt, or confirmed receipt without successful member/policy linkage. A joined, timestamped event trail across both sides of the handoff is required to distinguish them.

**Next step:** build an actor-control matrix showing who owns each control, what evidence proves it operated, and what patient-facing safeguard is required when it fails.

# Patient Journey Framework

## Purpose

Map the end-to-end experience of a person seeking to maintain health, obtain care, pay for or secure coverage for care, recover, and manage longer-term outcomes. The journey is a research framework; actual pathways vary by condition, patient, emirate, provider, payer, and care setting.

## Journey stages

| Stage | Patient need or activity | Questions to investigate |
|---|---|---|
| 1. Prevention and wellbeing | Maintain health and reduce avoidable risk | What preventive services, information, and incentives are available? |
| 2. Awareness and symptom recognition | Understand a concern or emerging need | Where does the person seek reliable information? |
| 3. Discovery and navigation | Identify suitable services and providers | How are providers found, compared, and contacted? |
| 4. Access and coverage | Establish eligibility, affordability, and access | What role do insurance, networks, referrals, approvals, and self-pay play? |
| 5. Assessment and diagnosis | Receive clinical assessment and diagnostic services | How do consultations, labs, imaging, and records contribute? |
| 6. Care planning | Understand options and agree a care plan | How are clinical decisions, patient preferences, costs, and coverage considered? |
| 7. Treatment and care delivery | Receive treatment and related services | Which providers, professionals, medicines, devices, and supporting services are involved? |
| 8. Recovery and rehabilitation | Recover function and manage post-treatment needs | What rehabilitation, home care, transport, and support are needed? |
| 9. Follow-up and continuity | Monitor progress and coordinate ongoing care | How are referrals, records, reminders, and repeat services coordinated? |
| 10. Long-term outcomes | Maintain health and manage chronic or recurring needs | How are outcomes, patient experience, and avoidable complications understood? |

## Cross-cutting dimensions

Assess each stage through these lenses:

- Patient experience: clarity, trust, dignity, convenience, accessibility.
- Clinical quality and safety: appropriateness, continuity, escalation, outcomes.
- Financial experience: coverage, out-of-pocket cost, billing clarity, affordability.
- Information: availability, accuracy, consent, privacy, interoperability.
- Operations: waiting, handoffs, capacity, authorisations, coordination.
- Equity and accessibility: language, disability access, geography, digital access.
- Governance: accountability, regulation, complaints, auditability.

## Ecosystem participants

Potential participants include patients and caregivers; hospitals and clinics; physicians and allied health professionals; insurers and third-party administrators; pharmacies and pharmaceutical suppliers; laboratories and imaging centres; medical-device providers; digital-health platforms; regulators and public authorities; payment providers; transport and accommodation services; logistics providers; and home-care or rehabilitation services.

## Relationship types

Use explicit relationship labels rather than assuming integration:

- referral
- service-delivery
- payment
- insurance-coverage
- claims-adjudication
- authorisation
- data-exchange
- supply
- regulation-or-oversight
- patient-navigation
- post-acute-support

## Mapping rule

For every mapped handoff, record: the sending actor, receiving actor, patient need, service or information exchanged, evidence source, geography and date, known friction, and confidence level.

## Example pathway (illustrative only)

A patient travelling to the UAE for a planned procedure may interact with a medical-travel facilitator, provider, clinician, insurer or self-pay channel, diagnostics provider, payment service, accommodation, transport, pharmacy, and follow-up provider. This is an illustrative pathway, not a claim that all actors are involved or that a particular integration exists.


## Patient-first mapping extension

The detailed patient-centred version is maintained in [patient-centred-journey-map.md](patient-centred-journey-map.md), with a structured dataset at [data/patient_journey.json](../data/patient_journey.json). It expands each stage into patient goals, actors, handoffs, friction questions, and candidate measures. These are research prompts, not findings.

Initial UAE official-source anchors are recorded in [official_source_register.json](../data/official_source_register.json). Each source must be checked for current status, geography, scope, and amendments before being used to support a detailed claim.

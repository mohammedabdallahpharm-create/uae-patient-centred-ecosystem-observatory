# UAE Patient-Centred Ecosystem Observatory

An evidence-led research project mapping the patient journey across the industries, institutions, services, and infrastructure that affect access to care and health outcomes in the United Arab Emirates.

## Live explorer

[Open the Interactive Ecosystem Relationship Explorer](https://uae-patient-centred-ecosystem-obser.vercel.app) — browse the current source-linked entity relationship register, filter by geography and evidence status, and inspect each relationship's limitations and validation question.

## Strategic direction

The Observatory is a **systems-thinking portfolio powered by ecosystem intelligence**. It demonstrates how industries, institutions, technologies and infrastructure interact across the patient journey, with the human experience at the centre.

**Primary purpose:** make systems thinking visible through evidence-led research, connected analysis and clear communication.  
**Audience:** recruiters and hiring managers, healthcare and insurance leaders, researchers and strategic thinkers.  
**Practical outcomes:** professional visibility, meaningful relationships, collaboration and career opportunities.

- [Observatory strategy](docs/observatory-strategy.md)
- [Intelligence data model](docs/intelligence-data-model.md)
- [Signature case-study roadmap](docs/signature-case-study-roadmap.md)
- [Existing portfolio architecture map](docs/portfolio-architecture-map.md)
- [Canonical entity registry documentation](docs/canonical-entity-registry.md)
- [Structured canonical entity registry](data/entity_registry.json)
- [Entity Relationship Intelligence documentation](docs/entity-relationship-intelligence.md)
- [Structured entity relationship register](data/entity_relationships.json)

The research architecture has six layers: human experience; industries and ecosystems; entities and relationships; infrastructure and technology; signals and change; intelligence and implications. Existing repository work is being aligned to this architecture incrementally.

**Research principle:** We do not predict the future. We document the signals from which it may emerge.

**Evidence boundary:** The current Observatory is primarily desk research and method design. It does not claim private-system access, completed fieldwork, institutional endorsement, patient-level evidence or operational validation where these have not been obtained.

## How to read this repository

- **Research framework:** how questions are framed and evidence is assessed.
- **Data registers:** structured industries, relationships, journeys, signals and sources.
- **Case studies:** bounded analyses, with synthetic cases labelled clearly.
- **Emirate modules:** jurisdiction-specific research; maturity and evidence depth vary.
- **Portfolio outputs:** concise insights and visual explanations derived from the research.

## Core question

How do industries, institutions, technologies, and infrastructure interact throughout the patient journey — and where do dependencies, friction, risks, and opportunities emerge?

## Scope

The observatory studies the wider ecosystem that serves patients, including:

- Healthcare providers and care delivery
- Health insurance and claims operations
- Pharmaceuticals and life sciences
- Medical devices, diagnostics, and laboratories
- Digital health and health data infrastructure
- Healthcare financing and payments
- Medical tourism and cross-border care
- Transport, travel, and accommodation
- Logistics and healthcare supply chains
- Home healthcare, rehabilitation, prevention, and wellbeing
- Public-sector policy, regulation, and standards

This is a research taxonomy, not a claim that every listed sector is equally connected or that specific integrations already exist.

## Patient journey

The initial journey framework covers prevention and wellbeing, awareness, discovery and navigation, access and coverage, assessment and diagnosis, care planning, treatment, recovery, rehabilitation, follow-up, and long-term outcomes.

## Research architecture

1. Patient Journey Mapping
2. Industry and Stakeholder Mapping
3. Cross-Industry Dependencies
4. Signals, Sources, and Evidence
5. Technology and AI Transformation
6. Impact, Friction, and Opportunity Assessment

## Evidence discipline

Every material statement should be classified as documented, corroborated, inference, hypothesis, unknown, or disputed. Official UAE sources and primary documents take priority. A conceptual relationship must never be presented as a live operational integration without evidence.

## Principles

- Evidence first.
- Patient at the centre.
- Industries are interconnected.
- Human accountability always.
- Distinguish facts from interpretation and hypotheses.
- Document signals; do not present speculation as prediction.

## Initial deliverables

- Patient journey framework
- Research methodology and evidence labels
- Industry taxonomy
- Relationship hypothesis register
- Signal register and source records

## Status

Initial research architecture. The taxonomy and relationship candidates require source-backed validation and should not be interpreted as completed findings.


## Patient-centred mapping — first build

The patient is the organising centre of the observatory. The first detailed map follows ten stages from prevention and awareness through access, diagnosis, treatment, recovery, continuity, and long-term outcomes.

- [Patient-centred journey map](docs/patient-centred-journey-map.md)
- [Structured patient journey data](data/patient_journey.json)
- [Initial official UAE source register](data/official_source_register.json)

The journey map distinguishes patient goals, ecosystem actors, handoffs, friction questions to investigate, and candidate measures. Friction items and measures are research prompts, not established UAE findings. UAE-wide descriptions are not assumed to apply identically across emirates.

**Current status:** foundational map and initial official-source anchors added. Detailed emirate-specific pathway validation and source-by-source review remain in progress.


## Emirate-specific patient journeys — first comparison

The first comparison distinguishes Abu Dhabi, Dubai, and the Northern Emirates / federal service footprint. It records official patient-access, health-insurance, complaint and health-information-exchange anchors, while keeping unverified operational questions explicit.

- [Emirate-specific patient journey comparison](docs/emirate-specific-patient-journeys.md)
- [Structured emirate comparison data](data/emirate_patient_journeys.json)
- [Expanded official source register](data/official_source_register.json)

The Northern Emirates are grouped for research convenience only. Sharjah, Ajman, Umm Al Quwain, Ras Al Khaimah and Fujairah must be validated individually. EHS service rules apply to EHS facilities only; they are not assumed to govern every provider in those emirates.

**Status:** Initial official-source comparison added. Facility-level governance, current payer rules, cross-emirate record access, and patient-specific pathways remain open validation work.


## Facility-level authority map — Northern Emirates

This phase separates Sharjah, Ajman, Umm Al Quwain, Ras Al Khaimah and Fujairah. It distinguishes private-facility licensing, public-provider footprint, medical complaints, insurance complaints and health-information exchange.

- [Northern Emirates facility-level authority map](docs/northern-emirates-facility-authority-map.md)
- [Structured authority map](data/northern_emirates_authority_map.json)

Key boundary: MOHAP's medical complaint route is limited to MOHAP-licensed private facilities and excludes financial/insurance disputes. Sharjah Health Authority publishes its own facility licensing services; the precise SHA/MOHAP division must be confirmed by facility type and location. EHS is not assumed to be the only public provider.

**Status:** Initial official-source map added. Named facility-level licensing, local public-provider governance, insurance escalation routes and actual health-record exchange participation remain to be validated.


## Named Facility Registry — seed version

The authority map has been extended into a named, source-linked facility inventory. The seed contains EHS hospitals, primary healthcare centres and specialist dental centres from the November 2024 EHS inventory, alongside TMO-managed facilities. Local-directory leads are kept separate from verified inventory entries.

- [Named Facility Registry documentation](docs/northern-emirates-named-facility-registry.md)
- [Structured facility registry](data/northern_emirates_facility_registry.json)

Important: the EHS list is a historical November 2024 snapshot, not a live December 2026 operational register. Riayati connectivity is not assumed; every facility remains not_checked until matched against the current connected-facility directory. Licensing authority is not inferred from operator identity.

**Status:** Seed register created. Current facility licensing, operational status, private-sector completeness and facility-level Riayati reconciliation remain to be validated.


## Facility Verification & Patient Access — pilot

A six-record pilot reconciles named facilities against MOHAP's dynamic Riayati Connected Facilities directory and separates clinical-data availability from licensing, operator identity, patient access and insurance acceptance.

- [Facility Verification & Patient Access pilot](docs/facility-verification-patient-access-pilot.md)
- [Structured pilot register](data/facility_verification_patient_access_pilot.json)

The pilot captures directory matches across Fujairah, Umm Al Quwain and Sharjah. A Riayati match is not proof of full data availability, current licensing, referral access or insurance-network participation. Facility-specific licence, operator, appointment/referral and plan-level network evidence remain separate tasks.

**Status:** Six-record pilot added. This is not a complete audit of the 88-entry seed registry; unverified fields remain explicitly unknown.


## Insurance Network & Patient Financial Access — foundation and pilot

This phase separates insurer, TPA/network administrator, exact network tier, benefit plan and facility branch. It captures the MOHRE Basic Health Insurance Scheme summary and carries the six Riayati pilot facilities into a structured financial-access register. No facility is marked in-network without exact plan-tier and branch evidence.

- [Insurance Network & Patient Financial Access methodology](docs/insurance-network-patient-financial-access.md)
- [Structured network and patient financial-access data](data/insurance_network_patient_financial_access.json)

**Status:** Evidence framework and six-facility pilot register created. Facility-level Basic Scheme and commercial network acceptance remain not checked; do not interpret unknown as out-of-network.


### Basic Scheme network clarification

The official WHI portal manual distinguishes the Basic Plan's DubaiCare CARE Network — Northern Emirates (100 medical service providers; outpatient restricted to clinics) from the Enhanced Plan's DubaiCare N5 NE Restricted network (384 medical service providers; outpatient restricted to clinics). These counts are not the same as MOHRE's separate category-level 15 hospitals / 100 clinics and medical centres / 250 pharmacies summary. The six facility matches remain not_checked pending the current named provider lists and exact branch confirmation. DubaiCare's member FAQ documents a login-based Find a Provider workflow; no public dated CARE branch roster was retrieved. App-based results must be captured against the exact member network and confirmed for service eligibility.


### WHI provider-list reconciliation — first match pass

The plan-specific WHI Tables of Benefits identify Basic = CARE Network — Northern Emirates and Enhanced = N5 NE Restricted. The public landing page displays N5 under both plans, so it is flagged as a website display inconsistency. The official linked N5 workbook could not be retrieved; a current named CARE provider list is still needed. An undated secondary N5 list contains Aster Al Suwaihat Medical Center, Sharjah (provider code C6136) as an Enhanced-plan discovery lead only; five other pilot names were not found in that copy. No exact Basic Plan facility acceptance is confirmed.

- [WHI six-facility provider match log](data/network_provider_match_log.json)


## Patient Journey Case Study — Ajman Basic Health Insurance

The first end-to-end cross-industry test uses a **synthetic** Ajman patient scenario with an assumed active Basic policy. It follows eligibility, provider discovery, service acceptance, consultation, diagnostics, pharmacy, follow-up and dispute resolution. Published scheme rules are separated from case-specific unknowns; no provider coverage or patient charge is inferred.

- [Ajman Basic Scheme patient journey case study](docs/patient-journey-case-study-ajman-basic-scheme.md)
- [Structured Ajman case data](data/patient_journey_case_ajman_basic_scheme.json)

**Status:** Journey walkthrough created. Current named CARE provider roster, exact Ajman branch acceptance and service-level eligibility remain unverified. This case is a method test, not a real patient outcome or coverage determination.


## Ajman Provider-Level Validation — first candidate

The first candidate is **Access Clinic Ajman**. MOHAP's facility directory search result lists it as a General Medicine Clinic in Ajman. eSanad separately identifies an Industrial Area branch and displays six NAS network labels across four insurers. Those labels are not the DubaiCare CARE Northern Emirates network, so Basic-plan acceptance remains **not checked**.

- [Ajman provider-level validation report](docs/ajman-provider-validation-access-clinic.md)
- [Structured provider evidence record](data/ajman_provider_validation_access_clinic.json)

**Status:** Official directory listing and secondary branch/network discovery captured. Current licence details, Basic CARE participation, service eligibility and patient cost remain unverified. This is a validation candidate, not a coverage recommendation.


## WHI Basic Network — conflict and evidence-retrieval gap

A current review found a material inconsistency: the WHI public landing page displays N5 NE Restricted under both Basic and Enhanced, while the Basic Plan TOB and WHI User Manual identify Basic as CARE Northern Emirates and Enhanced as N5. The portal's linked network workbook could not be retrieved, so its plan applicability and effective date remain unknown.

- [WHI Basic network conflict and retrieval-gap report](docs/whi-basic-network-evidence-conflict.md)

**Status:** Basic network identity requires written clarification from WHI / DubaiCare. The clarification email is drafted in the report but has not been sent. No Ajman pilot provider is promoted to verified Basic in-network status until the network identity, dated roster, exact branch and service eligibility are confirmed.


## Patient financial journey — claims, denials and redress

This module follows the patient-facing financial pathway from policy eligibility and provider matching through referral, pre-authorisation, billing, claims adjudication, patient liability, appeal and external complaint. It distinguishes federal insurance-consumer routes from Dubai, Abu Dhabi and Northern Emirates medical complaint jurisdictions.

- [Patient financial journey and evidence framework](docs/patient-financial-journey-claims-and-disputes.md)
- [Structured patient financial journey data](data/patient_financial_journey.json)

**Evidence boundary:** regulatory complaint routes are jurisdiction-specific. A medical complaint route is not an insurance dispute route; Sanadak eligibility depends on the insurer, complaint subject and published criteria. No real claim performance, denial rates or patient outcomes have been inferred.


## Synthetic case — Ajman claim denial to appeal

A process simulation follows a fictional Basic-policy member through an outpatient claim denial based on a fictional “pre-authorisation not found” reason. It tests the evidence trail across patient, provider, insurer and delegated administrator, and keeps coverage, responsibility and patient liability unknown until supported.

- [Ajman claim denial to appeal — case study](docs/synthetic-ajman-claim-denial-to-appeal.md)
- [Structured case data](data/synthetic_ajman_claim_denial_to_appeal.json)

**Legal/source quality control:** the current federal customer complaint / written-reasons reference is Article 148 of Federal Decree-Law No. 6 of 2025; Federal Decree-Law No. 48 of 2023 is marked repealed. Sanadak's public eligibility page and FAQ currently conflict on a 15 vs 30 calendar-day waiting period, so the case does not assume a universal deadline.


## Provider–Insurer–TPA Accountability Map

This phase separates legal decision ownership, operational execution, accountability and patient recourse across the patient financial journey. It distinguishes the insurer, TPA, provider, employer/sponsor, network administrator, regulator and external dispute body.

- [Provider–Insurer–TPA Accountability Map](docs/provider-insurer-tpa-accountability-map.md)
- [Structured accountability data](data/provider_insurer_tpa_accountability.json)

**Important jurisdiction boundary:** Federal Decree-Law No. 6 of 2025, Article 148(3)–(4), anchors customer complaint decisions, written reasons for rejection and dispute escalation. CBUAE-hosted TPA instructions describe delegated TPA functions. Abu Dhabi legislation expressly provides joint liability for authorised insurers and TPAs; this wording is not generalised to every emirate. Dubai's 2025/2026 TPA guideline defines administrative scope and states an effective date of 1 January 2027. Exact delegation, provider contracts and complaint routes remain case-specific.

**Status:** Accountability framework and source register added. No insurer–TPA agreement, exact Ajman plan pairing, real denial letter or member-level claim record has been reviewed. The Ajman denial remains synthetic.


## Ajman Pilot — Pre-authorisation Failure Analysis

The synthetic denial case is now decomposed into ten testable failure hypotheses spanning rule interpretation, provider submission, payer/TPA intake, data matching, decision latency, claim linkage, communication and patient redress. Every branch remains a hypothesis until corroborated by timestamped evidence from the relevant actors.

- [Ajman pre-authorisation failure analysis](docs/ajman-preauthorisation-failure-analysis.md)
- [Structured failure tree and evidence matrix](data/ajman_pre_authorisation_failure_tree.json)

**Current legal reference correction:** Federal Decree-Law No. 48 of 2023 is repealed. The current federal customer complaint and written-reasons anchor is Article 148 of Federal Decree-Law No. 6 of 2025. Dubai complaint timelines remain Dubai-specific and are not applied to Ajman.

**Status:** Failure tree and evidence matrix added. No real patient or claim data has been used; no failure cause, coverage, liability or operational performance is confirmed.


## Ajman Pilot — Mock Pre-authorisation Transaction Trace

The failure tree is now tested against two deliberately synthetic transaction traces: (A) provider transmission attempted but payer/TPA receipt unconfirmed, and (B) payer/TPA receipt confirmed but member/policy matching fails and the request enters an exception queue. The same “not found” status can therefore represent different workflow states. The traces specify event timestamps, evidence references, diagnostic questions, privacy controls and candidate metrics. No real transaction, patient, provider or payer data is used, and no performance rate or fault is inferred.

- [Mock pre-authorisation transaction trace](docs/ajman-mock-preauthorisation-transaction-trace.md)
- [Structured transaction trace data](data/ajman_mock_pre_authorisation_transaction_trace.json)

**Status:** Synthetic diagnostic exercise only. The next step is an actor-control matrix for submission, receipt, matching, exception handling, patient communication and continuity. Real-world validation requires lawful access to redacted, timestamped records from both sides of the handoff.


## Ajman Pilot — Actor–Control Matrix

The synthetic transaction trace has been translated into a 16-control design spanning authorisation-rule verification, eligibility, request creation, transmission, acknowledgement, intake, member/policy matching, exception handling, decision authority, claim linkage, patient communication, written rationale, complaint review, clinical continuity and audit/reconciliation.

Each control separates the accountable owner to confirm, operational operator, minimum evidence, failure signal and patient-facing safeguard. Two test suites cover the synthetic “submitted, not received” and “received, not linked” scenarios. Candidate measures are defined but remain uncalculated because no real operational dataset has been reviewed.

- [Ajman pre-authorisation actor–control matrix](docs/ajman-preauthorisation-actor-control-matrix.md)
- [Structured actor–control matrix data](data/ajman_pre_authorisation_actor_control_matrix.json)

**Status:** Proposed control design, not an audit finding or universal RACI. Actual ownership depends on the exact policy, insurer–TPA delegation, provider contract, system architecture and applicable emirate rules. The next step is a validation protocol and evidence request pack for an authorised real-case review, with no patient identifiers stored in this public repository.


## Ajman Pilot — Evidence Request & Validation Protocol

A proposed protocol for an authorised review of a real pre-authorisation case. It defines entry/stop criteria, a 15-item evidence request register across patient/member, employer, provider, insurer, TPA and integration operator, validation tests, evidence outcome labels, actor-specific interview prompts and reporting requirements.

The protocol distinguishes “not provided” from “did not happen”, transport acknowledgement from coverage approval, and control design from control operation. It requires lawful authority, minimum necessary data, secure handling and no identifiable patient records in this public repository.

- [Evidence Request & Validation Protocol](docs/ajman-evidence-request-validation-protocol.md)
- [Structured Evidence Request Register](data/ajman_evidence_request_validation_protocol.json)

**Status:** Design only. No request has been issued, no real case records have been obtained or reviewed, and no organisation has been audited.


## National Coverage — All Seven Emirates

The Observatory's geographic scope is the entire United Arab Emirates: Abu Dhabi, Dubai, Sharjah, Ajman, Umm Al Quwain, Ras Al Khaimah and Fujairah. Ajman is a bounded pilot used to develop the operational investigation method; it is not the programme's national scope and its findings must not be generalised to other emirates.

- [National coverage and emirate modules](docs/national-coverage-and-emirate-modules.md)
- [Seven-emirate research coverage matrix](data/seven_emirate_coverage_matrix.json)

The national layer maps federal structures and cross-emirate dependencies. Seven emirate modules document local authorities, schemes, provider access, digital infrastructure, patient journeys and redress. Case studies sit beneath these layers. Research maturity differs by emirate and is explicitly disclosed; no emirate is presented as fully researched.


## Seven-Emirate Deep-dive Pilot Programme

The target is to bring **all seven emirates** to a comparable Deep-dive Pilot stage. Ajman remains the first synthetic method pilot; it is not a proxy for the rest of the UAE.

- [Seven-emirate jurisdiction and authority map](docs/uae-seven-emirate-jurisdiction-authority-map.md)
- [Structured seven-emirate authority register](data/uae_seven_emirate_jurisdiction_authority_map.json)
- [Seven-emirate coverage and readiness matrix](data/seven_emirate_coverage_matrix.json)

Each emirate must independently complete nine evidence areas: authority/jurisdiction, population and financing, provider access, digital/data infrastructure, local patient journey, issue-specific redress, bounded case, operational evidence plan, and local controls/metrics. A synthetic workflow qualifies as method testing only; it does not establish real operational performance.

Delivery is organised in parallel national, emirate-module and operational-pilot workstreams. All seven emirates are equal coverage objectives; wave sequencing is for execution only.


## Abu Dhabi Deep-dive Pilot 01 — Malaffi-Informed Diagnostic Continuity

A bounded pilot protocol now examines whether relevant prior clinical information is found and considered through Malaffi before outpatient laboratory or radiology requests, and how missing information is handled. The design is anchored in DoH Circular 2026/30 (19 February 2026) and the 2026 HIE standards. It is **design-ready only**: no provider has been selected, no approvals or operational data have been obtained, and no compliance or duplicate-testing finding is claimed.

- [Abu Dhabi pilot protocol](docs/abu-dhabi-deep-dive-pilot-malaffi-diagnostic-continuity.md)
- [Structured Abu Dhabi pilot data](data/abu_dhabi_malaffi_diagnostic_continuity_pilot.json)

The pilot tests data availability, clinician access and documented consideration, test decisions, missing-data exceptions, result follow-up and patient communication. Clinical appropriateness requires qualified review. No identifiable patient data may be placed in the public repository.


## Abu Dhabi Pilot — Provider Screening and Synthetic Walkthrough

The Abu Dhabi pilot now has a desk-screened shortlist (not selected or contacted) and a three-scenario synthetic transaction walkthrough. Candidate names appear on the DoH primary-care discovery list; branch licence, service capability, active Malaffi participation, data transmission and provider permission remain unverified.

- [Provider screening register](docs/abu-dhabi-provider-screening-register.md)
- [Structured provider screening data](data/abu_dhabi_provider_screening_register.json)
- [Synthetic transaction walkthrough](docs/abu-dhabi-synthetic-transaction-walkthrough.md)
- [Structured synthetic event traces](data/abu_dhabi_synthetic_transaction_walkthrough.json)

The synthetic scenarios distinguish prior data visible and considered, data not visible with an exception route, and access confirmed while specific dataset availability remains unconfirmed. All patient tokens and events are fictional. No live Malaffi access, patient records, provider audit or performance finding is claimed.


## Abu Dhabi Pilot — Provider Verification & Engagement Pack

The synthetic walkthrough is now supported by a pre-fieldwork pack covering exact branch licensing, clinical scope, branch-specific Malaffi participation, research governance, minimum-necessary data, stakeholder interviews, provider engagement and a hard-gate selection scorecard.

- [Provider Verification & Engagement Pack](docs/abu-dhabi-provider-verification-and-engagement-pack.md)
- [Provider Verification Checklist](data/abu_dhabi_provider_verification_checklist.json)
- [Draft Provider Participation Request](docs/abu-dhabi-provider-engagement-letter.md)
- [Provider Selection Scorecard](data/abu_dhabi_provider_selection_scorecard.json)

**Governance boundary:** DoH's current research portal describes an authorisation and ethics-review pathway for human-subject research, including facility affiliation and study documentation. The project will obtain a formal determination of the applicable route before any human-subject activity or patient-level data access. No candidate has been contacted, selected or approved. Both shortlist entries remain discovery-only / not verified.

**Next gate:** documentary branch verification and formal research-governance route confirmation. Only candidates passing every hard gate may be scored; no weighted score can compensate for missing licence, clinical, Malaffi, privacy, ethics or written-permission evidence.

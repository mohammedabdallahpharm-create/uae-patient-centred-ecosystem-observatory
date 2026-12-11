# Intelligence Data Model

## Purpose

This document defines how the Observatory's research records connect. It is a logical model for consistent research and portfolio outputs; it does not imply that every dataset or relationship is already populated, verified or technically integrated.

## Core objects

| Object | Purpose | Existing or planned repository asset |
|---|---|---|
| Industry | Sector or system domain | `data/industries.json` |
| Entity | Named organisation, authority, platform, facility or actor | Existing entity mentions and registers; canonical entity registry is a future extension |
| Patient journey stage | Patient goal and transition point | `data/patient_journey.json` |
| Relationship | A claim about how two entities or system components relate | `data/relationships.json` |
| Signal | A dated development or change | `data/signals.json` |
| Source / evidence | Material supporting or limiting a claim | `data/official_source_register.json` and source records in individual datasets |
| Impact / implication | Potential or documented effect on patient experience or system behaviour | Existing case studies and impact analyses; a unified register is a future extension |
| Case study | Bounded investigation with question, scope, method and findings | `docs/` and paired `data/` files |
| Hypothesis / unknown | Testable explanation or unresolved question | Failure trees, validation protocols and case-study records |

## Relationship model

The minimum analytical chain is:

`Source → Evidence claim → Entity / Industry / Journey stage → Relationship or Signal → Analysis → Patient implication → Published output`

A single source may support multiple claims. A single relationship may require multiple sources. A signal may affect several entities, industries and journey stages. A patient implication may be documented, inferred or hypothetical; its label must be explicit.

## Canonical record expectations

### Entity

Recommended fields:
- `entity_id`: stable, unique identifier.
- `name`: source-grounded name.
- `entity_type`: organisation, regulator, provider, insurer, TPA, platform, facility, infrastructure operator or other defined type.
- `industry_ids`: links to one or more industry records.
- `geography`: UAE, emirate or cross-border scope.
- `official_url`: official source when available.
- `identity_status`: verified, corroborated, discovery_only, not_checked or disputed.
- `last_reviewed`: date of last review.

Do not create a verified entity record from a name-only search result when identity or branch-level matching is material.

### Relationship

The existing relationship register should be interpreted as an assertion register, not a graph of proven integrations.

Recommended fields:
- `relationship_id`
- `from_entity_or_concept`
- `to_entity_or_concept`
- `relationship_type`
- `claim`
- `geography`
- `valid_from` and `valid_to`, when known
- `evidence_status`
- `source_ids`
- `limitations`
- `validation_question`
- `last_reviewed`

Keep relationship evidence statuses distinct from the status of the entities themselves. Two verified entities do not make the relationship between them verified.

### Signal

Use the existing `data/signals.json` template as the starting point. Each signal should include:
- Stable signal ID and neutral title.
- Issuer/publisher, source URL, publication date and access date.
- Geography, signal type and affected industries.
- Related entities and patient journey stages where supportable.
- What is confirmed and what is not confirmed.
- Evidence label, limitations and review status.
- Potential patient implications, clearly distinguished from observed outcomes.

A press release can document that an announcement was made; it does not by itself prove implementation or impact.

### Evidence / source claim

For every material claim, capture:
- Claim ID and exact claim text.
- Source ID and source URL.
- Publisher and source type.
- Publication/effective date and access date.
- Geography and applicability.
- Supporting passage, page, section or data field.
- Evidence label and reviewer note.
- Known limitations, contradictions and superseding sources.

Where a source is a legal instrument, distinguish enactment, effective date, amendment, repeal and current applicability.

### Patient implication

Recommended fields:
- `implication_id`
- `patient_journey_stage_ids`
- `affected_groups`, only where evidence supports the description
- `mechanism`: how the system feature could affect the patient
- `impact_type`: access, affordability, safety, continuity, agency, equity, trust or other
- `evidence_label`
- `observed_or_hypothetical`
- `supporting_claim_ids`
- `limitations`

Do not convert a plausible patient impact into an observed outcome without outcome evidence.

## Evidence vocabulary

Use a controlled vocabulary consistently:
- `documented`: directly stated in a suitable primary source within its stated scope.
- `corroborated`: supported by more than one suitable, independent source.
- `inference`: analytical conclusion derived from documented evidence; reasoning must be explained.
- `hypothesis`: plausible proposition that remains to be tested.
- `unknown`: evidence is insufficient or unavailable.
- `disputed`: credible sources conflict or the claim is contested.

Operational workflow statuses such as `not_checked`, `not_provided` and `not_found_in_source` may be used as retrieval/verification states. They are not substitutes for the evidence vocabulary.

## Linkage and integrity rules

1. IDs must be stable and unique within their object type.
2. Prefer IDs over repeating long names across datasets.
3. Do not invent entity, source or relationship IDs; maintain a register before linking.
4. Preserve source attribution through every derived analysis.
5. Record geography and effective dates where rules vary over time or between emirates.
6. A relationship must not be upgraded because both endpoints are individually verified.
7. A signal is not an impact finding.
8. A hypothesis is not a failure finding.
9. Synthetic data must be unmistakably labelled and must never be mixed with observed operational data.
10. Never store patient-identifiable or confidential operational data in this public repository.

## Current implementation boundary

The repository includes an initial curated canonical entity registry at `data/entity_registry.json` and a source-linked entity relationship register at `data/entity_relationships.json`, documented in `docs/canonical-entity-registry.md` and `docs/entity-relationship-intelligence.md`. The entity seed contains 22 named organisations, authorities, platforms, programmes and facility candidates; the relationship register contains 10 bounded records. Neither is exhaustive. A claim-level evidence ledger and unified impact register remain future extensions. Existing files should be migrated incrementally, not rewritten wholesale before their content and provenance are reviewed.

## Minimum quality checks for future records

- Valid JSON and unique IDs.
- Every material documented/corroborated claim has at least one traceable source.
- URLs are present where the record depends on an external source.
- Dates use ISO 8601 `YYYY-MM-DD` where known.
- Geography is explicit when jurisdiction matters.
- Evidence labels are valid and not conflated with workflow statuses.
- Unknowns and limitations are retained.
- Synthetic records are labelled as synthetic.
- No personal or confidential data is included.
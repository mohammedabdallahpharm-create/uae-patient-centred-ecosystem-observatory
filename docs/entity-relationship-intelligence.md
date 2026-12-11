# Entity Relationship Intelligence

## Purpose

This register moves the Observatory from a list of named entities toward a traceable model of how those entities relate. Each relationship is a separately reviewable assertion with its own source, geography, limitations and validation question.

- [Structured entity relationship register](../data/entity_relationships.json)
- [Canonical entity registry](../data/entity_registry.json)

## Core rule

**A verified entity does not make its relationships verified.** Two correctly identified organisations do not prove that a contract, integration, data exchange, ownership or operational workflow exists between them.

Every edge must answer:
1. Which canonical entities are connected?
2. What exactly is being asserted?
3. What kind of relationship is it?
4. Where and when does it apply?
5. Which source supports the assertion?
6. What does the source not prove?
7. What would validate the relationship at a more operational level?

## Relationship status vocabulary

| Status | Meaning |
|---|---|
| `documented_primary` | The specific relationship claim is stated in a suitable official or first-party source. |
| `documented_regulatory_scope` | A rule or regulatory requirement establishes the relationship within a defined jurisdiction and scope. |
| `corroborated` | Suitable independent sources support the same specific relationship. |
| `inference` | A reasoned analytical connection based on documented sources, not an explicit source statement. |
| `hypothesis` | A plausible relationship requiring validation. |
| `unknown` | Evidence is insufficient to determine the relationship. |
| `disputed` | Credible sources conflict on the relationship. |

Workflow states such as `not_checked` and `not_provided` should be stored separately from evidence status.

## Relationship record structure

- `relationship_id`: stable edge identifier.
- `from_entity_id`, `to_entity_id`: canonical entity IDs.
- `relationship_type`: controlled descriptive type.
- `claim`: narrow, source-grounded statement.
- `geography`: applicable emirate or national scope.
- `evidence_status`: status of this relationship, not either endpoint.
- `source_ids`: references to the official source register.
- `valid_from`, `valid_to`: effective dates where established.
- `limitations`: what the cited evidence does not establish.
- `validation_question`: next evidence needed to strengthen or operationalise the edge.

## Initial curated network

The initial register contains 11 relationship records:
- Abu Dhabi DoH / Malaffi: regulatory use requirements and HIE standards.
- Malaffi / Riayati / NABIDH: cross-platform integration statements published by DoH, with explicit limits on data scope and access.
- MoHAP / Riayati: national programme relationship.
- DHA / NABIDH: Dubai HIE and related governance/integration requirements.
- CBUAE / Sanadak: complaint redress framework for eligible complaints involving regulated institutions.
- TMO / PureHealth: subsidiary relationship stated by TMO.
- MOHRE / WHI and WHI / Dubai Insurance: carefully bounded scheme/document connections, with contractual role questions left open.
- DoH / Sanadak: a boundary record that prevents conflating complaint routes; it is not an assertion of a direct institutional relationship.

## Important exclusions

The register does not yet assert:
- A specific insurer–TPA contract or delegation.
- A specific provider's active Malaffi, NABIDH or Riayati connection.
- A live cross-emirate data exchange for a named patient or facility.
- A specific facility's insurance network acceptance or service-level coverage.
- A causal effect on patient outcomes, cost or clinical quality.

The existing `data/relationships.json` remains the industry/concept relationship candidate register. It is not silently converted into entity-to-entity edges because its endpoints are industry IDs, not canonical entity IDs.

## Quality controls

- Every endpoint must exist in `data/entity_registry.json`.
- Every source ID must exist in `data/official_source_register.json`.
- Relationship IDs must be unique.
- Relationship evidence status must use the controlled vocabulary.
- Geography must be explicit where jurisdiction matters.
- Each edge must include limitations and a validation question.
- Do not use an edge to imply more than the cited source establishes.
- Do not turn a boundary note, hypothesis or inference into a documented relationship.
- Revisit legal and regulatory edges when rules are amended or superseded.

## Next step

Use this register to build a visual relationship explorer with filters for emirate, industry, relationship type and evidence status. The visual layer must preserve the distinction between documented, inferred, hypothetical and unknown edges.

# Canonical Entity Registry

## Purpose

The Canonical Entity Registry assigns stable identifiers to named organisations, authorities, platforms, programmes and facility candidates used across the Observatory. It reduces duplicate naming and makes cross-file linking possible.

**Current state:** initial curated seed of 22 records, derived from the repository's existing official source register and documented discovery records. It is not an exhaustive UAE entity census.

- [Structured registry](../data/entity_registry.json)

## What an entity record means

An entity record establishes a controlled reference to a named actor or system component. It does not by itself establish:
- a current licence or active operational status;
- ownership, management or contractual relationships;
- insurance-network participation or member coverage;
- active platform connection, data transmission or dataset availability;
- research participation, endorsement or permission.

Identity status and relationship evidence status must remain separate.

## Identity status vocabulary

| Status | Meaning |
|---|---|
| `verified_primary` | The named entity is directly identifiable from a suitable official or first-party source. |
| `corroborated` | Identity is supported by suitable secondary/official references, but primary identity evidence is incomplete. |
| `discovery_only` | A candidate or lead is recorded; exact identity, branch or current status needs verification. |
| `not_checked` | No adequate identity verification has been performed. |
| `disputed` | Credible sources conflict on identity or naming. |

These statuses describe identity only. They do not describe service quality, licence validity, contractual relationships or system integration.

## Record fields

- `entity_id`: stable canonical identifier; never recycle an ID.
- `name`: preferred display name, source-grounded.
- `entity_type`: controlled descriptive category.
- `industry_ids`: references to IDs in `data/industries.json`.
- `geography_scope`: documented or discovery geography; not proof of service coverage.
- `official_url`: official/first-party landing page where available. A discovery URL is explicitly noted when no official entity page was captured.
- `source_ids`: references to `source_id` values in `data/official_source_register.json`.
- `identity_status`: status from the vocabulary above.
- `notes`: scope and limitations.

## Linking rules

1. Reuse the same `entity_id` across all future datasets.
2. Do not create a second ID for a spelling variation or trading name until identity resolution shows it is a distinct legal entity.
3. Keep branches and parent organisations separate when branch-level evidence matters.
4. Link an entity to an industry only as a research classification; this is not a legal classification or proof of market activity.
5. A source may identify an entity without proving a relationship with another entity.
6. Never infer a contract, ownership, data exchange or operational integration from co-mention or directory appearance.
7. Keep the existing `data/relationships.json` as an industry/concept relationship register until its endpoints are explicitly migrated. Do not reinterpret its industry IDs as entity IDs.
8. Add source IDs only when those IDs exist in the official source register.
9. Preserve unknowns and discovery-only status; do not upgrade records because a candidate is useful to the project.
10. Public repository records must not contain patient-identifiable, confidential or restricted operational data.

## Seed coverage

The initial seed includes federal and emirate health authorities, selected government and regulatory bodies, public healthcare operators, health-information platforms, an insurance scheme and member platform, and three facility candidates. It intentionally does not attempt to enumerate every insurer, TPA, hospital, clinic, pharmacy or vendor in the UAE.

## Next quality-control steps

- Validate every `source_id` against the official source register.
- Validate every `industry_id` against the industry taxonomy.
- Check ID uniqueness and required fields.
- Review duplicate names, parent/subsidiary distinctions and facility-branch identity.
- Add new entities only when they are relevant to a research question and have traceable evidence.
- Create a separate entity-to-entity relationship register only when each relationship can carry its own source, geography, effective date and evidence status.

## Current limitations

Some records are programme/platform identities rather than legal entities. Some facility candidates remain discovery-only. The register is a curated seed and should not be presented as a complete directory or as evidence of operational relationships.

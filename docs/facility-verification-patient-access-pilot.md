# Facility Verification & Patient Access — Pilot

**Review date:** 11 December 2026

## Purpose
Begin facility-by-facility verification of operator, licensing authority, Riayati connection and patient access without extrapolating from emirate-wide or brand-level statements.

- [Structured pilot register](../data/facility_verification_patient_access_pilot.json)
- [Named Facility Registry](../data/northern_emirates_facility_registry.json)
- [Official source register](../data/official_source_register.json)

## Pilot results

Six current Riayati directory matches were captured across Fujairah, Umm Al Quwain and Sharjah. Three appear to correspond to named EHS primary-care entries in the seed registry; two are Umm Al Quwain provider entries and one is a Sharjah provider entry awaiting legal-entity verification.

| Directory facility | Emirate | Riayati | Remaining unknowns |
|---|---|---|---|
| Al bidya health center | Fujairah | Listed; clinical domains displayed | Licence, current operator/operation, appointment/referral, insurance |
| Al faseel family health | Fujairah | Listed; clinical domains displayed | Exact identity, licence, appointment/referral, insurance |
| Al halah health center | Fujairah | Listed; clinical domains displayed | Licence, current operator/operation, appointment/referral, insurance |
| Care for you medical centre | Umm Al Quwain | Listed; several data domains marked unavailable | Operator, licence, access and payer networks |
| Crystal family dental care llc | Umm Al Quwain | Listed | Full data-domain values, operator, licence, access and payer networks |
| Aster al suwaihat medical center | Sharjah | Listed; clinical domains displayed | Legal operator, SHA/MOHAP licensing scope, access and payer networks |

A Riayati listing confirms that the named directory entry is displayed as connected. It does **not** prove full data availability, service eligibility, referral access or acceptance of a particular insurance plan.

## Regulatory and operational distinctions

### Licensing
MOHAP publishes initial and final health-facility licensing services and lists representative offices for all five Northern Emirates. Its private-facility medical complaint service expressly covers MOHAP-licensed private facilities in those emirates. This supports MOHAP's role in the relevant private-facility regulatory pathway, but each facility's current licence must still be matched to its legal name, branch and category.

Sharjah Health Authority separately publishes facility licensing and health-regulation services. Resolve SHA/MOHAP jurisdiction using the individual facility licence and category; do not assume a single authority for every Sharjah provider.

### Operator
An operator portfolio (EHS or TMO) is evidence of a management/service relationship, not a licence. Keep legal owner, operator and licensing authority as separate fields.

### Riayati
MOHAP's public directory exposes facility-level records and data-domain indicators. A facility may be connected while some data categories are marked “No” or “Not applicable”. Preserve the displayed values; do not describe this as full interoperability.

MOHAP's final licensing page lists evidence of Riayati registration as a requirement for **re-licensing**. This is not universal proof of current connectivity or completeness for every facility.

### Patient access
No appointment route, referral rule or insurance network has been asserted from the Riayati directory. These require separate current evidence. EHS appointment guidance applies only within its EHS service scope and must not be generalized to private providers.

## Evidence rules
- confirmed_connected means the facility name and emirate appear in the official Riayati directory snapshot dated 11 December 2026.
- not_verified means adequate facility-specific evidence was not captured; it is not a negative finding.
- Keep directory and registry names separate until branch/legal identity is confirmed.
- Verify payer participation at exact plan, network, branch and effective-date level.
- Keep clinical-data availability separate from consent, appointment access, referral, coverage and claims approval.

## Next verification sequence
1. Retrieve current MOHAP directory details for each pilot facility: legal name, category, address and branch.
2. Obtain facility-specific licence evidence; resolve SHA/MOHAP scope for Sharjah.
3. Confirm the legal operator independently of the regulator.
4. Verify appointment channels and referral conditions from provider service pages.
5. Verify insurance acceptance at plan/network/branch level, with effective date.
6. Capture complaint and appeal routes separately for clinical quality, coverage and billing disputes.
7. Expand the method across the remaining registry; absence from a limited search must never be treated as proof of non-connection.

## Limitations
This is a six-record pilot, not a complete facility audit. The Riayati directory is dynamic. Current licences, legal operators, appointment/referral conditions and insurance networks remain open unless explicitly supported by facility-specific evidence.

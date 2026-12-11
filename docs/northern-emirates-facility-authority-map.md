# Northern Emirates Facility-Level Authority Map

**Review date:** 11 December 2026  
**Status:** Initial evidence-backed map; not a complete facility directory or legal opinion.

## Purpose

This phase asks which authority or operator is responsible for a facility, service, complaint and patient handoff. The five emirates are assessed separately. The emirate alone is not enough to identify the patient's route: facility type, ownership, licence issuer, payer and health plan matter.

## Executive findings

1. **MOHAP's published medical complaint route covers MOHAP-licensed private healthcare and pharmaceutical facilities in all five Northern Emirates.** MOHAP also lists representative offices in Sharjah, Ajman, Fujairah, Ras Al Khaimah and Umm Al Quwain. [MOHAP facility licensing](https://www.mohap.gov.ae/en/w/initial-approval-for-licensing-re-licensing-health-facility) · [MOHAP medical complaints](https://mohap.gov.ae/en/w/complaints-about-private-health-and-pharmaceutical-facilities-and-their-medical-staff)
2. **Sharjah Health Authority (SHA) publishes its own facility initial-approval and permanent-licence services**, including inspection. The exact division of SHA and MOHAP responsibilities must be checked by facility type and location. [SHA facility services](https://sha.shj.ae/services-en.html)
3. **EHS has named service locations in each of the five emirates.** This does not prove EHS is the only public provider, nor that its rules apply to private or local-government facilities. [EHS](https://www.ehs.gov.ae/)
4. **Medical complaints and insurance disputes are different pathways.** MOHAP's medical complaint service is limited to MOHAP-licensed private facilities and does not handle financial/insurance matters.
5. **National health-record programme descriptions do not prove facility-level connectivity.** Riayati participation, available data, consent, completeness and patient access require facility-specific verification.

## Emirate-by-emirate map

| Emirate | Private facility authority evidenced | Public-service footprint | Medical complaint route | Main open question |
|---|---|---|---|---|
| Sharjah | SHA facility licensing services; MOHAP also lists a Sharjah office and includes MOHAP-licensed facilities in its complaint route. | EHS locations documented; other operators need confirmation. | MOHAP only if facility is MOHAP-licensed; confirm licence issuer. | Exact SHA/MOHAP split by facility type and location. |
| Ajman | MOHAP for MOHAP-licensed private facilities; Ajman office listed. | EHS locations documented. | MOHAP for MOHAP-licensed private facilities. | Additional local approvals and non-EHS public operators. |
| Umm Al Quwain | MOHAP for MOHAP-licensed private facilities; UAQ office listed. | EHS locations documented. | MOHAP for MOHAP-licensed private facilities. | Local approvals, exceptions and full public-provider list. |
| Ras Al Khaimah | MOHAP for MOHAP-licensed private facilities; RAK office listed. | EHS locations documented. | MOHAP for MOHAP-licensed private facilities. | Additional local roles and public-provider governance. |
| Fujairah | MOHAP for MOHAP-licensed private facilities; Fujairah Government also publishes health-facility information. | EHS locations and a Fujairah Government directory documented. | MOHAP for MOHAP-licensed private facilities; verify other routes by operator. | Reconcile local-government functions, MOHAP licensing and facility operators. |

Structured record: [`data/northern_emirates_authority_map.json`](../data/northern_emirates_authority_map.json).

## Authority and pathway boundaries

### Facility licensing

- MOHAP's initial-approval service lists representative offices for the five emirates.
- MOHAP's final-approval service describes the final licence required for facilities to practise and provide healthcare.
- SHA publishes initial approval and permanent licensing services.
- Confirm the actual licence issuer for each named facility. Do not infer it from geography alone, particularly in Sharjah.

### Medical complaints versus insurance complaints

MOHAP's complaint service applies to private healthcare and pharmaceutical facilities licensed by MOHAP. The published page includes the five Northern Emirates and directs Dubai and Abu Dhabi facility complaints to their respective authorities. It also excludes financial and insurance matters.

Therefore:
- Clinical care, professional conduct or facility-service complaint: verify the facility's licensing authority and use its medical complaint channel.
- Claim rejection, benefit interpretation, reimbursement, network or insurer conduct: identify the insurer, policy/plan, scheme and competent insurance complaint channel.
- Do not route an insurance dispute into a medical complaint pathway simply because it arose during treatment.

### Public-provider footprint

EHS publishes named service locations in all five emirates. This establishes an EHS footprint, not a complete public-provider inventory. A named facility register is required before drawing local pathway conclusions.

### Health information exchange

Riayati is a national programme, but its existence alone does not prove every facility is connected, every data domain is exchanged, records are complete or available in real time, or the patient can access every record. Verify participation and data availability for the specific provider and journey.

## Patient-centred operational record

For each patient encounter, capture:
1. Facility name, address and emirate.
2. Facility type and public/private ownership.
3. Facility operator and licence issuer.
4. Treating professional's licensing authority.
5. Service type and referral origin.
6. Insurer, policy/plan, network and TPA (if applicable).
7. Whether the issue is clinical, administrative, financial or insurance-related.
8. Medical complaint channel and insurance complaint channel separately.
9. Health-record exchange platform and verified participation status.
10. Evidence date, source and unresolved exceptions.

## Evidence and limitations

- Official regulator and government pages are primary anchors.
- A service page proves a published service or route, not universal eligibility or consistent use.
- EHS location lists are not a complete provider census.
- MOHAP's medical complaint scope is limited to MOHAP-licensed private facilities.
- The Sharjah authority split remains a facility-category validation task.
- Insurance escalation, local public-provider governance, professional licensing and facility-level HIE participation remain open.

## Sources

- [MOHAP — Initial facility licensing approval](https://www.mohap.gov.ae/en/w/initial-approval-for-licensing-re-licensing-health-facility)
- [MOHAP — Final facility licensing approval](https://mohap.gov.ae/en/w/final-approval-for-licensing-re-licensing-health-facility)
- [MOHAP — Private facility medical complaints](https://mohap.gov.ae/en/w/complaints-about-private-health-and-pharmaceutical-facilities-and-their-medical-staff)
- [SHA — Health regulation services](https://sha.shj.ae/services-en.html)
- [SHA — Initial approval service](https://sha.shj.ae/services_en/%D8%AA%D8%B1%D8%AE%D9%8A%D8%B5%20%D8%A7%D9%84%D9%85%D9%86%D8%B4%D8%A2%D8%AA%20%D8%A7%D9%84%D8%B5%D8%AD%D9%8A%D8%A9%20%201_en.html)
- [SHA — Permanent facility licence](https://sha.shj.ae/services_en/%D8%AA%D8%B1%D8%AE%D9%8A%D8%B5%20%D8%A7%D9%84%D9%85%D9%86%D8%B4%D8%A2%D8%AA%20%D8%A7%D9%84%D8%B5%D8%AD%D9%8A%D8%A9%20%203_en.html)
- [EHS](https://www.ehs.gov.ae/)
- [Fujairah Government — Health facilities](https://fujairah.ae/en/Pages/HealthFacilities.aspx)
- [MOHAP — Riayati](https://mohap.gov.ae/en/riayati)

## Next validation tasks

1. Build a named provider register by emirate and facility category.
2. Resolve SHA/MOHAP responsibilities for each Sharjah facility category and zone.
3. Verify local-government providers and referral networks in all five emirates.
4. Map insurers, TPAs, plan rules and insurance complaint escalation separately.
5. Validate facility-level Riayati connectivity, consent and data availability.
6. Document emergency transfer and inter-emirate referral arrangements.

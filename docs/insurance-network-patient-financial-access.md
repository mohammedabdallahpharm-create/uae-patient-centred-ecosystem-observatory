# Insurance Network & Patient Financial Access — Foundation and Pilot

**Review date:** 11 December 2026

## Purpose and central rule
Link the member's policy and exact network tier to a named facility branch, covered service, referral/pre-approval rules and out-of-pocket cost.
**Insurer ≠ TPA/network administrator ≠ network tier ≠ benefit plan.** The insurer issues or underwrites the policy. A TPA or network administrator may administer claims and/or maintain provider networks. The exact network tier determines the provider list attached to the product. The Table of Benefits and policy wording determine covered services, limits, co-payments, exclusions and authorization conditions.
A facility appearing under a brand or under one network does not prove every branch or every plan is accepted.

## Important clarification: official WHI materials conflict on the Basic Plan network
The WHI user manual distinguishes Basic (DubaiCare CARE Network — Northern Emirates; 100 stated providers) from Enhanced (DubaiCare N5 NE Restricted; 384 stated providers). However, the current public WHI portal page displays DUBAICARE-N5 NE RESTRICTED NETWORK for both Basic and Enhanced, while the current linked Basic Table of Benefits names Dubai Care — CARE Network — Northern Emirates. The portal also links a workbook titled “NE RESTRICTED Network List (updated March)”, but the workbook could not be retrieved in this research pass and its filename does not state the year. This is a material official-source conflict, not a detail to silently reconcile. Sources: https://whi.ae/ ; https://whi.ae/pdf/Basic-Plan-TOB.pdf ; https://whi.ae/pdf/WHI%20User%20Manual%20-%20EN.pdf
**Operational rule:** do not assume the Basic Plan uses CARE or N5 until WHI/DubaiCare confirms the current product/network in writing or the member certificate establishes it. Do not apply the N5 list to Basic by assumption.
MOHRE's public scheme page separately reports network capacity as 15 hospitals, 100 clinics/medical centres and 250 pharmacies. Those category-level counts are not the same measure as the WHI manual's 100 CARE Network medical service providers. We retain both descriptions with their source context rather than adding them together or pretending they reconcile. Source: https://www.mohre.gov.ae/en/guidance-and-awareness-portal-new/the-basic-health-insurance-scheme
**Critical limitation:** the captured WHI manual names the network and its headline scope but does not provide the named, branch-level provider list in the pages reviewed. We have therefore not marked any pilot facility as participating.

## Basic Scheme context
MOHRE's published summary says the scheme started on 1 January 2025 for private-sector employees and domestic workers in Sharjah, Ajman, Fujairah, Ras Al Khaimah and Umm Al Quwain, subject to eligibility and residency-permit conditions. It publishes AED 320 as the annual Basic package price and describes the co-payment and exclusion framework. The WHI portal manual further shows the Basic plan's AED 50,000 inpatient and AED 10,000 outpatient limits. Individual coverage must be checked against the issued certificate, current Table of Benefits and policy wording.

## Six-facility pilot
| Facility | Emirate | Basic CARE network | Enhanced N5 NE |
|---|---|---|---|
| Al Bidya / Al bidya health center | Fujairah | Not checked | Not checked |
| Al Faseel / Al faseel family health | Fujairah | Not checked | Not checked |
| Al Halah / Al halah health center | Fujairah | Not checked | Not checked |
| Care for you medical centre | Umm Al Quwain | Not checked | Not checked |
| Crystal family dental care llc | Umm Al Quwain | Not checked | Not checked |
| Aster al suwaihat medical center | Sharjah | Not checked | Not checked |
An undated secondary copy of a DubaiCare N5 NE Restricted provider list was reviewed. It contains an exact entry for **ASTER AL SUWAIHAT MEDICAL CENTER - SHARJAH (DM HEALTHCARE)**, provider code C6136, listed as a clinic in Halwan. This is **discovery_only**, not primary confirmation: the copy is user-uploaded, its effective date is not established, and the extracted OP/IP eligibility marker requires confirmation. The other five names were not found in that specific copy; that is not proof of out-of-network status. Source copy: https://www.scribd.com/document/1016813307/All-Service-Providers-N5-NE-RESTRICTED-Network-List-for-Members

The Basic Plan status remains unknown for all six because the official network identity conflict is unresolved and the linked official workbook was not retrievable. The Crystal Family Dental entry is an edge case because the Basic Table of Benefits excludes dental; a provider listing alone would not make dental a covered service.
The Crystal Family Dental entry is an edge case because MOHRE's scheme summary says dental care is not covered under the Basic package. That does not establish how any separate commercial dental plan treats this provider.

## Source strategy
1. Regulator / official scheme: establish regulatory or policy context, not individual provider acceptance.
2. WHI/DubaiCare current provider list: primary evidence for the exact Basic CARE or Enhanced N5 NE network, provided branch and service category match.
3. Insurer-published provider locator or downloadable list: primary evidence for the exact commercial product, tier and effective date.
4. TPA/network administrator directory: evidence only for the specific network and dated list published.
5. Provider insurance-partner page: corroboration only; partner logos do not establish branch-level or plan-level participation.
6. Secondary comparison directories: discovery and cross-check only; never final authority for contractual coverage.

## Patient financial-access fields
Capture member eligibility and policy dates; insurer, network administrator, exact plan and tier; facility legal name and branch; service category and in-network status; referral and pre-approval requirements; co-payment, deductible, annual and service-specific limits; exclusions, waiting periods and out-of-network reimbursement; effective date, source URL and patient confirmation route.

## Evidence statuses
- **verified_primary:** exact branch and exact plan/network matched to a current insurer, TPA, regulator or provider source.
- **corroborated:** secondary and provider/insurer sources agree, but contractual confirmation remains outstanding.
- **discovery_only:** brand-level or secondary listing; cannot support a coverage claim.
- **not_checked:** no facility-specific network check performed.
- **not_found_in_source:** no exact match in a named source after documented search; does not prove out-of-network status.
- **unknown:** evidence unavailable or ambiguous.

## Next execution sequence
1. Obtain written WHI/DubaiCare confirmation of the current Basic Plan network label and which plan the portal-linked N5 workbook serves.
2. Retrieve the official dated workbook and capture its effective date, full provider rows and OP/IP columns.
3. Verify Aster Al Suwaihat provider code C6136, exact branch and service eligibility with DubaiCare and the facility.
4. Re-run exact and alias searches for the five unmatched facilities against the official workbook.
5. Match each facility by legal name, branch, emirate and service category; then confirm referral, pre-approval and patient cost-sharing.
6. Expand to commercial networks after the WHI product/network identity is resolved.

## Limitations
This is a foundation and pilot register, not a statement that any facility currently accepts a specific member policy. One Aster branch has a secondary N5 listing lead only. Official WHI pages conflict on the Basic Plan network identity, and the portal-linked workbook could not be retrieved. MOHRE's category-level counts and WHI manual provider counts remain separate measures. Dynamic network files require dated rechecking.
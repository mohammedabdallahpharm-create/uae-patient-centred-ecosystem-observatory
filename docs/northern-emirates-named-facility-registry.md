# Northern Emirates Named Facility Registry — Seed Version

**Review date:** 11 December 2026  
**Purpose:** Convert the authority map into a named, source-linked facility inventory.

## Registry contents

The seed register contains **88 named public-facility entries** supported by official operator or government sources, plus **6 separately labelled discovery leads** awaiting validation.

| Record group | Entries | Evidence basis |
|---|---:|---|
| EHS hospitals in five Northern Emirates | 15 | EHS November 2024 facility inventory |
| EHS primary healthcare centres | 59 | EHS November 2024 facility inventory |
| EHS specialist dental centres | 7 | EHS November 2024 facility inventory |
| TMO-managed facilities in Northern Emirates | 7 | TMO official managed-facilities portfolio |
| Local-directory discovery leads | 6 | Ajman open data / RAK Government directory |

- [Structured facility registry](../data/northern_emirates_facility_registry.json)
- [Previous facility authority map](./northern-emirates-facility-authority-map.md)
- [Official source register](../data/official_source_register.json)

## Operator networks must remain distinct

EHS's November 2024 inventory names hospitals and primary-care/dental centres across the Northern Emirates. The Medical Office (TMO) separately names Sheikh Khalifa hospitals and Rashid Centre for Diabetes and Research. Absence from the EHS hospital list does not mean an emirate has no public hospital.

## EHS facilities by emirate

| Emirate | EHS hospitals | EHS primary care centres in 2024 snapshot | Specialist dental centres |
|---|---:|---:|---:|
| Sharjah | 6 | 21 | 3 |
| Ajman | 0 in EHS hospital inventory | 5 | 1 |
| Umm Al Quwain | 1 | 4 | 1 |
| Ras Al Khaimah | 5 | 16 | 1 |
| Fujairah | 3 | 13 | 1 |

These are named entries in the November 2024 EHS source, not a live December 2026 status count. The source marks Digdaga in Ras Al Khaimah and Al Qurayyah in Fujairah as closed for maintenance in that snapshot. Digdaga is retained separately as a historical exception and excluded from the emirate summary count; both current statuses require rechecking.

## TMO-managed facilities

The official TMO portfolio lists Sheikh Khalifa Hospital — General, Women and Children, and Masfoot in Ajman; Rashid Centre for Diabetes and Research in Ajman; Sheikh Khalifa Specialty Hospital in Ras Al Khaimah; Sheikh Khalifa General Hospital in Umm Al Quwain; and Sheikh Khalifa Hospital in Fujairah.

TMO's portfolio establishes a management/governance relationship, not a facility licensing register.

## Additional discovery leads — not yet verified

The data file segregates six names from public/local discovery sources:
- Ajman: Ajman Specialty Hospital, Amina Hospital, Thumbay University Hospital, Saudi German Hospital Ajman.
- Ras Al Khaimah: RAK Hospital, Al Zahrawi Hospital.

These are **leads only**. Inclusion does not certify current operation, legal ownership, licence issuer, insurer networks or Riayati connection. Match each against a current regulator register before promotion into the verified inventory.

## Riayati connection status

MOHAP publishes a dynamic Connected Facilities directory with filters for emirate and facility type. It displayed 652 results when reviewed, with the five Northern Emirates represented in the emirate filter. The web-readable page did not expose a stable complete facility export in this pass.

Every registry entry therefore remains marked not_checked for Riayati. Do not infer connection from the national platform's existence or an old list. Reconcile facility name, branch, emirate and facility type against a current directory record and retain dated evidence.

## Data quality rules

Each record keeps a stable ID, name, emirate, facility type, operator and ownership only where evidenced, evidence status, source ID, source snapshot, current operational status, licensing authority and Riayati status.

**Do not merge branches merely because they share a brand.** A hospital and a separate clinic branch may have different licences, networks or data connectivity.

## Immediate validation backlog

1. Retrieve current MOHAP facility-directory records for each named facility and branch.
2. Retrieve SHA facility records for Sharjah and confirm exact scope for each named provider.
3. Reconcile names against MOHAP's live Riayati connected-facility directory.
4. Validate Ajman and RAK discovery leads against current official regulator records.
5. Expand private-facility coverage for Sharjah, UAQ, RAK and Fujairah using current official directories.
6. Confirm current operation of 2024 EHS entries and maintenance status.
7. Add location, official phone, services, referral rules, insurance network and complaint route only when each field has its own source.

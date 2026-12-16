# Data sources

## Primary dataset: NTPF Inpatient/Day Case (IPDC) waiting list, open data

- Publisher: National Treatment Purchase Fund (NTPF), Ireland
- Download page: https://www.ntpf.ie/?p=406 (also listed on https://data.gov.ie/dataset/inpatient-day-case-waiting-list)
- Date downloaded: 2026-12-16
- Format: CSV, one file per table per year, published monthly
- Grain: one monthly snapshot per row group (ArchiveDate), so counts are people waiting on that date. Do not add months together.
- History used: Jan 2024 to Nov 2026 (36 monthly snapshots; 2026 is partial, last snapshot 26/11/2026)

| File in data/raw | Content | Columns |
|---|---|---|
| OpenData_IPDCNational01_YYYY | Hospital by adult/child | ArchiveDate, Adult_Child, HospitalName, 0-6 Months, 6-12 Months, 12-18 Months, 18 Months +, Total |
| OpenData_IPDCNational02_YYYY | Specialty by adult/child | ArchiveDate, Adult_Child, Speciality, 0-6 Months, 6-12 Months, 12-18 Months, 18 Months +, Total |

Files downloaded: 2024 (named ..._2024-1 by NTPF), 2025 and 2026 versions of both tables, saved with `_downloaded-2026-12-16` added to the original name.

## Known data features (to handle in Power Query)
- Numbers over 999 are text with commas (for example "5,109"), so they need cleaning before being set to Whole Number.
- Dates are day/month/year text (dd/mm/yyyy); use Change Type Using Locale, English (Ireland).
- Column header for hospital differs between tables (HospitalName here, Hospital_Name in the other IPDC files).
- A first-column BOM character may sit before ArchiveDate.
- Small counts (fewer than 20) are grouped as "Small Volume" by NTPF (statistical disclosure control).
- There is no hospital-group field and no hospital-by-specialty cross-table in these files; time bands are 0-6, 6-12, 12-18 and 18+ months.

## Reuse terms
Source: https://www.ntpf.ie/information-re-use/
- NTPF copyright unless otherwise indicated; reusable under the Re-use of Public Sector Information Regulations 2005 (S.I. 279 of 2005), free of charge and in any format.
- Acknowledge the source and NTPF's copyright when passing the information on.
- Reproduce it accurately; do not use it misleadingly or mainly to advertise a product.
- No separate limit on redistribution is stated, so the raw CSVs can sit in the repo with credit to NTPF.

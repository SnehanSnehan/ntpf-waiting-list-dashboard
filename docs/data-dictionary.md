# Data dictionary

Source: NTPF Inpatient/Day Case (IPDC) waiting list open data. Monthly snapshots, Jan 2024 to Nov 2026. See data-sources.md for links and reuse terms.

## Fact tables (loaded)
Grain: one row per snapshot date, age group, hospital (or specialty) and time band. Each row is the number of people waiting on that date, not a flow. Never add months together; use the latest snapshot in a period.

| Table | Column | Type | Meaning |
|---|---|---|---|
| Fact_WaitingByHospital | Snapshot Date | Date | Date of the NTPF monthly snapshot |
| | Age Group | Text | Adult or Child |
| | Hospital | Text | Hospital name (45 hospitals) |
| | Time Waited | Text | 0-6, 6-12, 12-18 or 18 Months + |
| | People Waiting | Whole number | People on the list in that band |
| Fact_WaitingBySpecialty | Snapshot Date, Age Group, Time Waited, People Waiting | as above | |
| | Specialty | Text | Specialty name (44 values, includes "Small Volume Specialties") |

Rows: 9,936 (hospital) and 7,204 (specialty).

## Dimension tables (loaded)
| Table | Columns | Rows |
|---|---|---|
| Dim_Hospital | Hospital | 45 |
| Dim_Specialty | Specialty, Specialty Type (Named specialty / Small volume group) | 44 |
| Dim_TimeBand | Time Waited, Band Order (1 to 4), Long Wait (Yes for 18 Months +) | 4 |
| Dim_AgeGroup | Age Group | 2 |
| Dim_Date | built in Phase 4 with DAX | |

## Cleaning decisions
- Counts arrived as text with commas ("5,109"): commas removed, then set to Whole Number.
- Dates arrived as dd/mm/yyyy text: converted with the English (Ireland) locale.
- Bands arrived as four columns: unpivoted into Time Waited and People Waiting.
- NTPF's Total column dropped on purpose. In about a quarter of rows the four bands differ from Total by 1 or 2 (NTPF disclosure control). Totals here are the sum of the bands. Latest month: bands 116,162 vs published Total 116,152.
- No blank rows, duplicate keys or stray spaces were found. No descriptive values were missing, so no "Not recorded" labels were needed.
- Hospital and specialty names were left in NTPF's original capitalisation.
- NTPF suppresses small counts, and groups specialties with fewer than 20 people as "Small Volume Specialties".

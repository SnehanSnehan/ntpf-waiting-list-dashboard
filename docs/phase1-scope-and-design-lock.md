# Phase 1: business problem, KPIs and design lock

Status: agreed on 2026-12-16.

## Business problem and user
Priya Nair, Performance Manager at a hospital group, needs to know how many people are waiting for inpatient or day-case treatment, how long they have waited, which specialties and hospitals hold the longest waits, and whether things are getting better or worse. She uses the dashboard each month to decide which specialties and sites to raise at the monthly performance meeting and where to ask for extra capacity.

(Priya Nair is a fictional persona.)

## Why check it monthly
NTPF publishes a new snapshot every month, so the picture changes monthly. Checking it each month shows early whether a specialty's long waits are growing, before the numbers become a larger problem.

## Snapshot rule
Each monthly file is a snapshot: the number of people on the list on that date. The same patient who waits from January to March appears in all three snapshots. Adding January, February and March counts would count that patient three times. A period's figure therefore uses the latest snapshot in that period, never the sum.

## KPIs (locked)
| # | KPI | Definition |
|---|---|---|
| 1 | People waiting | Total on the list in the latest snapshot of the selection |
| 2 | Waiting over 18 months | Count and share of the list in the 18 Months + band |
| 3 | Change vs last year | Total now compared with the same month a year earlier |
| 4 | Longest-wait specialty | Specialty with the highest share waiting over 18 months (small volumes excluded) |

## Business questions
1. How many people are waiting now, and how has that moved month on month and year on year?
2. What share has waited more than 18 months?
3. Which specialties and hospitals hold the longest waits?
4. Is the trend improving or worsening, and where?

## Design lock changes (real data does not match the mockup)
Option A (Clean clinical) stays. Positions, sizes, fonts and the palette stay the same. Only these three smallest changes apply:

| Mockup | Real data | Change |
|---|---|---|
| Bands 0-3, 3-6, 6-12, 12+ months | 0-6, 6-12, 12-18, 18+ months | Rename the four bands. Colours stay in the same order: #CFE6EE, #8FC3D5, #2F8CAB, and the accent #E4572E on 18+ |
| Hospital group filter and chart | 45 individual hospitals, no group field | Use Hospital: dropdown slicer in the same slot, and top 8 hospitals in the stacked bar |
| No age filter | Adult / Child column exists | Add Adult / Child as a small tile slicer under Year, moving Specialty, Hospital and Time waited down by 52 px; the slot sizes stay the same |
| Page 2 matrix: specialty by time waited | Specialty table has bands | Unchanged, uses the specialty table |
| Page 2 bars: hospital groups ranked | Hospital table | Hospitals ranked, top 10 |

Not available in the data, so not built: hospital by specialty combined view, hospital group.
Each page still shows source (NTPF) and the as-of date.

## Changes made while building (Phase 6)
| Spec | Built | Why |
|---|---|---|
| Stacked bar legend top left | Legend on the right | With the legend on top only six of the eight hospitals fitted |
| Chart subtitles on the two bar charts | Unit moved into the title | Makes room for all eight rows |
| KPI values 21 pt | 19 pt (13 pt for the specialty name) | The value and comparison line were clipped at 96 px |
| Reset button linked to a bookmark | Power BI's "Clear all slicers" button action | Same result with nothing to maintain |
| Longest-wait specialty | Ranked by share, specialties with 500 or more people | Very small lists give unstable percentages |

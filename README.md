# Irish Hospital Waiting List Performance Dashboard (NTPF)

A two-page Power BI report on the Irish inpatient and day case waiting list. In the November 2026 snapshot, 116,162 people were waiting, 10.8% more than a year earlier, and 10,137 of them (8.7%) had waited over 18 months.

![Overview page](docs/screenshots/overview.jpg)

![Specialty and hospital page](docs/screenshots/specialty-and-hospital.jpg)

## Business problem
Priya Nair, a performance manager (fictional persona), needs to know how many people are waiting, how long they have waited, which specialties and hospitals hold the longest waits, and whether things are improving. She checks it monthly to decide what to raise at the performance meeting.

| KPI | Definition |
|---|---|
| People waiting | Total on the list in the latest snapshot of the selection |
| Waiting over 18 months | Share of the list in the 18 Months + band |
| Change vs last year | Latest total against the same month a year earlier |
| Longest-wait specialty | Highest share over 18 months, among specialties with 500 or more people |

## Method
- **Power Query:** yearly CSV files combined, counts converted from text, dates parsed with the Irish locale, four time-band columns unpivoted.
- **Model:** star schema with two fact tables (by hospital, by specialty), date, hospital, specialty, time band and age group dimensions.
- **DAX:** all measures in one Key Measures table. Each month is a snapshot, so a period shows its latest snapshot and months are never added together.
- **Design:** 1280 x 720, a left filter panel, four KPI cards and a single accent colour kept for long waits.

## Findings (November 2026)
- 8.7% of the list has waited over 18 months, up 0.7 points on a year earlier.
- Long waiters rose from 8,431 to 10,137 in a year, faster than the list as a whole.
- Neurosurgery has the highest long-wait share (33.9%), followed by Gastro-Intestinal Surgery (30.9%).
- Galway University Hospitals has the most people waiting over 18 months (2,343).

**Recommendation:** operations and specialty leads review Neurosurgery and Galway University Hospitals first, to see what is driving the long waits.

## Limitations and next steps
- The data has no combined hospital and specialty view and no hospital group. When a specialty is picked, the headline figures cover all hospitals.
- Totals are the sum of the four time bands and can differ slightly from NTPF's published totals (disclosure control).
- Next: a drill-through page for one specialty, and waiting-list additions and removals if NTPF publishes them.

## Open the report
Open `powerbi/ntpf-waiting-list-dashboard_v06.pbip` in Power BI Desktop and press Refresh. The queries read from `D:\ntpf-waiting-list-dashboard\data\raw`, so change that path in Transform data if your copy lives elsewhere.

## Data
National Treatment Purchase Fund (NTPF), [Inpatient/Day Case waiting list open data](https://www.ntpf.ie/?p=406), January 2024 to 26 November 2026. NTPF copyright, reused under the Re-use of Public Sector Information Regulations 2005. See [data sources](docs/data-sources.md) and the [data dictionary](docs/data-dictionary.md).

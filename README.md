# Employee performance analytics | Microsoft Excel

I analyze employee performance with Excel and use department-level KPIs, rating distributions and productivity metrics to support workforce review. This project uses the original dataset of 500 employee records across Finance, HR, IT, Marketing and Sales.

![Data-derived interactive dashboard design](interactive_preview.png)

**[Explore the interactive dashboard](dashboard.html)** — download the HTML file and open it in a browser. Use the filter and Reset button to explore the calculated views offline.

[View the redesigned Excel workbook preview](dashboard_preview.png). The native workbook and the additional browser dashboard use the same source data.

## Key findings

| Metric | Value |
|---|---:|
| Employee records | 500 |
| Tasks completed | 33,408 |
| Hours worked | 73,953 |
| Average rating | 3.06 / 5 |
| Rated 4 or above | 141 (28.2%) |

IT has the highest average rating (3.16); Marketing has the most employee records in this sample (120). I compare productivity and rating distribution alongside volume rather than relying on a single measure.

## Project files

- **[Interactive Excel dashboard](Employee_Performance_Dashboard.xlsx)** — includes a department selector, KPI formulas, department comparison and rating distribution charts.
- [Employee metrics CSV](employee_metrics.csv) — original metrics and employee IDs; names omitted from this newer analytical copy.
- [Original source workbook](Employee_Performance_Evaluation.xlsx) — retained unchanged.

## How I approach the analysis

1. Separate the source records from the analysis and reporting views.
2. Aggregate indicators with SUMIFS, COUNTIFS and AVERAGEIFS.
3. Use a department dropdown to update selected-department KPIs and rating distribution. The department comparison chart intentionally retains the full comparison.
4. Review the source records, check rating bands and interpret the results with the available context.

Open the .xlsx in Microsoft Excel and change the Department dropdown in Dashboard!C5. The workbook was rendered and its All/Finance filter totals were reconciled to the source. Native Excel desktop behavior has not been independently tested here.

[Connect with me on LinkedIn](https://www.linkedin.com/in/adithyapt/)

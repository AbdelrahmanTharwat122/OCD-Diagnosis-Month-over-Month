# OCD Diagnosis Dashboard, Excel

An Excel dashboard that tracks OCD diagnoses month by month and breaks the caseload down by obsession type, compulsion type, gender and ethnicity.

![OCD diagnosis dashboard](ocd-dashboard.png)

## What is in this repo

- `OCD diagnosis mom.xlsx`: the workbook. The `OCD Dashboard` sheet holds the PivotTables, the five charts and the source table.

## What the dashboard shows

- Line chart: patient count month over month, 2013 to 2022, so the trend is the first thing you see
- Bar chart: patient count by compulsion type (washing, checking, praying, ordering, counting)
- Bar chart: patient count by obsession type (harm-related, contamination, religious, symmetry, hoarding)
- Bar chart: patient count by ethnicity (African, Asian, Hispanic, Caucasian)
- Pie chart: split by gender
- Monthly table: patient count and average obsession score per month, so the charts can be read against the numbers

## How it is built

- PivotTables over a single flat table (`Month`, `patient_count`, `avg_obs_score`, `Gender`, `Obsession Type`, `Compulsion type`, `Ethnicity`)
- PivotCharts bound to those PivotTables, so a filter on one moves the rest
- No add-ins, so the file opens in any Excel

## What I would add next

- A month-over-month change column and a simple control chart, to separate real movement from noise
- Start the two bar chart axes at zero. As built they start at 250 and 260, which exaggerates the differences between categories
- Move the source table to its own sheet and make it an Excel Table, so the ranges stop breaking when rows are added

## How to open it

Open the `.xlsx` in Excel. Everything is live: the PivotTables and charts refresh from the table in the same sheet.

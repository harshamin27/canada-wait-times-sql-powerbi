# canada-wait-times-sql-powerbi
SQL Server and Power BI analysis of CIHI national healthcare wait-time data: T-SQL (CTEs, window functions, temp tables), a reporting view, and a dashboard.
# Canadian Wait Times Analytics (SQL Server and Power BI)

A small end-to-end analytics project: load national healthcare wait-time data into SQL Server, analyze it with T-SQL, and present it in a Power BI dashboard.

<img width="981" height="547" alt="image" src="https://github.com/user-attachments/assets/a8dde395-61f1-4dc9-9b48-1e5b32cab099" />


## Question

How have wait times for priority procedures changed across Canada since 2008, how does Ontario compare with other provinces, and what happened in 2020?

## Data

Canadian Institute for Health Information (CIHI), *Wait Times for Priority Procedures in Canada, 2008 to 2025* (data tables, published November 2026). The source file covers 14 procedures (hip and knee replacement, CT and MRI scans, cataract surgery, cancer surgeries, bypass surgery, hip fracture repair) and four metrics: median wait (50th percentile), 90th percentile wait, volume and % meeting the benchmark.

The data files are not included in this repository. Download the data tables from cihi.ca and review CIHI's terms of use.

### Data preparation (before loading)

The source Excel table was converted to a flat CSV of 16,208 rows and 9 columns:

- removed title and footnote rows and empty rows or columns
- dropped rows with no result value
- split "Data year" into `year` and `period` (Apr-Sep, fiscal year, or Oct-Mar)
- filled blank `region` values with "All regions"
- renamed columns to snake_case

The preparation was done with AI assistance (Claude). I loaded, checked and analyzed the result in SQL Server.

## What is in this repo

| File | Purpose |
|---|---|
| `wait_times_project.sql` | Creates the database and table, loads the CSV, builds the reporting view, and runs the analysis queries |
| `dashboard.png` | Screenshot of the Power BI dashboard |

## SQL techniques used

- `CREATE TABLE` with typed columns and `NOT NULL` constraints, `BULK INSERT`
- CTEs (`WITH ... AS`) with the `LAG` window function for year-over-year change
- Temp tables (`#latest`) to hold the latest year for reuse
- `RANK` and `ROW_NUMBER() OVER (PARTITION BY ...)` to rank provinces against the Canada benchmark and regions within Ontario
- A self-join to compare 2019 and 2020 procedure volumes
- Conditional aggregation (`MAX(CASE WHEN ...)`) in a view `vw_WaitTimesWide` that pivots long data (one row per metric) into one row per procedure, year and place

## Dashboard (Power BI)

Imports the `vw_WaitTimesWide` view and shows KPI cards, an Ontario trend line, a province comparison against Canada, and a procedure slicer. Charts use only one procedure, one period and one place at a time, because medians must not be added or averaged across groups.

## Findings

- Ontario hip replacement median wait (Apr-Sep) was 77 days in 2019, jumped to 141 days in 2020, and returned to 76 days in 2025.
- In 2025, hip replacement median waits ranged from 76 days in Ontario to 273 days in Prince Edward Island; Canada's was about 120 days.
- Between 2019 and 2020, elective procedure volumes fell the most (cataract surgery about 58%, knee replacement about 51%, hip replacement about 40%), while hip fracture repair barely changed. This pattern is consistent with elective surgeries being postponed in 2020; the data does not by itself prove the cause.
- For CT scans in Ontario, the median stayed low (3 to 6 days) but the 90th percentile rose from 50 days in 2019 to 116 days in 2025, so the median alone hides the long waits.

## Problems found and fixed

- **Duplicate rows:** a double `BULK INSERT` loaded every row twice. A year-over-year query showed a change of 0 on alternating rows, which exposed it. Fixed with `TRUNCATE TABLE` and a single reload, then checked against the expected 16,208 rows.
- **Wrong chart value:** an Ontario line chart showed about 159 days instead of 76 because the province filter had been cleared and the chart was averaging every province's median. Restored the filter and checked each visual against SQL results.

## How to run

1. Create the database and table (section 1 of the script).
2. Place the prepared CSV at `C:\data\cihi_wait_times_clean.csv` and run the `BULK INSERT` (section 2).
3. Confirm 16,208 rows, then run the view and the analysis queries.
4. In Power BI Desktop, get data from SQL Server (`localhost\SQLEXPRESS`, database `WaitTimesProject`) and load `vw_WaitTimesWide`.

## Tools

SQL Server Express 2025, SQL Server Management Studio, Power BI Desktop.

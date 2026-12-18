# Namibia Youth Skills & Labour Market Intelligence System (`youth_skills_namibia.db`)

## 1. Project Folder Structure
- `README.md` — Setup, dependencies, execution order, and refresh procedures
- `Project_Report.pdf` — Executive & technical report with embedded visualizations
- `01_Data/` — Raw safe data (`BATCH_01_JOBS`, `BATCH_01_COURSES`), new SQLite-runnable test batch (`BATCH_02_JOBS`), and synthetic generation documentation
- `02_Database/` — Full SQLite DDL schema, indexes, views, ERD, data dictionary, and restorable SQL dump
- `03_Data_Processing/` — Pure-SQL JSON/CSV ETL scripts, standardization rules, and automation evidence
- `04_Quality_Assurance/` — Batch reconciliation audit logs, quarantine records, UAT checklist, and data quality summary
- `05_BI_Reporting/` — KPI definitions, dashboard views, and reusable analytical SQL queries
- `06_Portfolio/` — One-page executive case study & technical highlight sheet

## 2. Dependencies & Environment
- **SQLite 3.38+** (required for native `json_each()`, `json_extract()`, and `json_object()` functions).
- **Database Clients:** `sqlite3` CLI, DB Browser for SQLite, or Python 3.10+ (`sqlite3`, `pandas`).
- **BI Connectivity:** Power BI Desktop / Tableau Desktop via SQLite3 ODBC Driver.

## 3. Run Order (Clean Build)
1. `02_Database/01_schema_and_views.sql` — Enables `PRAGMA foreign_keys = ON;`, creates lookup tables, core normalized tables, staging tables, QA tables, indexes, and analytical views.
2. `02_Database/02_seed_reference_data.sql` — Populates 14 Namibian regions, 14 skills, 9 employers, and 5 training providers.
3. `01_Data/batch_02_runnable_sqlite.sql` — Demonstrates loading a new JSON batch (`BATCH_02_JOBS`) directly inside SQLite.
4. `03_Data_Processing/01_etl_pipeline.sql` — Parses JSON staging, standardizes regions/dates, quarantines invalid records, loads `vacancy` & `vacancy_skill`, and reconciles counts in `etl_audit`.
5. `05_BI_Reporting/01_analytical_queries.sql` — Queries views and analytical metrics for dashboard reporting.

## 4. Incremental Refresh Instructions
1. Create a backup copy of `youth_skills_namibia.db`.
2. Register the new batch in `source_batch` (e.g., `BATCH_03_JOBS`).
3. Insert the JSON payload into `stg_vacancy_json_raw(raw_json)` (escaping any internal single quotes as `''`).
4. Run `03_Data_Processing/01_etl_pipeline.sql` inside a transaction (`BEGIN TRANSACTION; ... COMMIT;`).
5. Verify reconciliation: `SELECT * FROM etl_audit WHERE reconciled = 0;` must return 0 rows.



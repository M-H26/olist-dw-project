# Olist E-Commerce Orders & Delivery Performance

An end-to-end ETL, data warehousing, and Business Intelligence solution built on the **Brazilian E-Commerce Public Dataset by Olist** (2016–2018). The pipeline extracts and profiles raw marketplace files, cleans and loads a star schema into SQL Server with SSIS, and powers a Power BI semantic layer, DAX library, Freight Discount % What-If simulation, and 3-page interactive report.

> **Repository rule:** This GitHub repository stores **text files only** (SQL scripts, SSIS solution, Python scripts, and documentation). Raw data, prepared extracts, `.bak` backups, `.pbix` files, and screenshots live in the shared Google Drive folder to keep the repository lightweight and merge-safe.

## Architecture & Pipeline

```
9 Raw CSVs (+ prepared XLSX files & yearly orders split)
  │
  ▼
10_Extract_Staging   ──►  stg.*  (TRUNCATE + reload)
  │
  ▼
20_Load_Dimensions   ──►  Dim_Customer, Dim_Product, Dim_Seller, Dim_PaymentType
  │
  ▼
30_Load_Facts        ──►  Fact_Orders, Fact_OrderItems, Fact_Payments  (+ etl.ErrorRows)
  │
  ▼
90_Validation        ──►  etl.AuditLog & reconciliation checks
  (00_Master orchestrates all packages in sequence)
  │
  ▼
Power BI Desktop     ──►  Power Query ─► Star Schema + Dim_Date ─► DAX ─► What-If ─► Report

```

## Dataset & Profiling Summary

**Source:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle) — 9 original CSV files, profiled via `scripts/profile_olist.py` (counts confirmed in `reports/` CSVs on Drive):

| Original Source CSV | Rows | Columns | 
| ----- | ----- | ----- | 
| `olist_customers_dataset.csv` | 99,441 | 5 | 
| `olist_geolocation_dataset.csv` | 1,000,163 | 5 | 
| `olist_order_items_dataset.csv` | 112,650 | 7 | 
| `olist_order_payments_dataset.csv` | 103,886 | 5 | 
| `olist_order_reviews_dataset.csv` | 99,224 | 7 | 
| `olist_orders_dataset.csv` | 99,441 | 8 | 
| `olist_products_dataset.csv` | 32,951 | 9 | 
| `olist_sellers_dataset.csv` | 3,095 | 4 | 
| `product_category_name_translation.csv` | 71 | 2 | 

### Key Data-Quality Findings

* **Referential integrity:** `0` orphan keys across 6 tested foreign-key relationships (orders/customers, items/orders/products/sellers, payments/orders, reviews/orders).

* **Customer grain:** `96,096` distinct `customer_unique_id` values across `99,441` customer records; `Dim_Customer` uses `customer_unique_id` grain.

* **Multiple reviews per order:** `814` duplicate `review_id` occurrences (`789` distinct repeated IDs) and `547` orders with multiple review rows (`551` extra rows; `0` exact full-row duplicates). Resolved at `order_id` grain using the latest review.

* **Expected nulls & missing metadata:**

  * `87,656` missing review titles (`88.34%`) and `58,247` missing review messages (`58.70%`) — retained as null (optional text).

  * `2,965` missing customer-delivery timestamps (`2.98%`, including `619` of `625` cancelled orders) — kept in `Fact_Orders` and excluded from delivery KPIs.

  * `1,783` missing carrier-delivered timestamps (`1.79%`) and `160` missing order-approval timestamps (`0.16%`).

  * `610` products missing category/text metadata (`1.85%`) — retained with `Unknown` category; `2` products missing weight/dimensions (`0.01%`); `2` categories lacking English translations.

* **Date coverage caution:** `2016` has only a few active months and `2018` ends before December. MoM/YoY time-intelligence metrics reflect partial calendar boundaries at both edges.

## Key Design Decisions

* **Three fact tables with clear grain:** `Fact_Orders` (order grain — holds `delivery_days`, `is_late`, and selected `review_score` once per order to prevent item-level multiplication), `Fact_OrderItems` (order-item grain), and `Fact_Payments` (payment-transaction grain).

* **No `Dim_Geography`:** Geolocation is deduplicated in staging (`stg.GeoDedup`, one row per ZIP prefix with average lat/lng) and looked up into `Dim_Customer` and `Dim_Seller`.

* **Customer mapping:** `Dim_Customer` is built on `customer_unique_id`; `stg.CustomerMap` maps source `customer_id` values to the dimension key (retaining latest-order location when a customer has multiple locations).

* **Single-direction star schema:** `Fact_Orders` → `Fact_OrderItems` is strictly one-to-many, single direction (no Bidirectional filtering). Order-level measures sliced by product or seller dimensions (e.g., `Late % by Category`) use `CROSSFILTER` or `TREATAS` inside `CALCULATE`.

* **Dedicated Date table:** `Dim_Date` is generated in Power BI via DAX across the continuous range from first purchase date to last delivery/estimated date, marked as the Date table (active link to `purchase_date`; inactive links to `delivered_customer_date` and `estimated_delivery_date` for `USERELATIONSHIP`).

* **Repeatable full reload:** `00_Master` executes `DELETE` on facts then dimensions (respecting foreign keys) before loading, while `10_Extract_Staging` truncates staging tables.

* **Error handling:** `etl.ErrorRows` isolates invalid/unloadable records; legitimate nulls and expected undelivered/cancelled orders are not treated as rejects.

## Power BI Semantic Layer & What-If Bonus

* **Parameters:** `ServerName` (default `localhost`) and `DatabaseName` power all 7 SQL Server Import-mode queries for single-place repointing.

* **Power Query (reporting layer only):** 7 non-redundant steps — report-friendly column renames, removing technical audit columns, `State_Mapping` helper query (27 Brazilian states, **Disable Load**), `Trim` + Proper Case on city names, `Price Band` conditional column, null label handling, and final data types.

* **DAX library (`_Measures`):** **29 measures** across 8 display folders (`23` core measures in `01_Sales` through `07_Ranking_and_Logic`, plus `6` scenario measures in `08_WhatIf_Bonus`) covering `VAR`, `DIVIDE`, `CALCULATE`, `SUMX`/`AVERAGEX`, `DATEADD`, `TOTALYTD`, `RANKX`, `ALL`/`ALLSELECTED`, `FILTER`, `SWITCH`, `USERELATIONSHIP`, and `CROSSFILTER`.

* **Calculated columns (2):** `Delivery Performance Bucket` (`Fact_Orders`) and `Customer Value Segment` (`Dim_Customer`, demonstrating context transition).

* **What-If Bonus (`Freight Discount %`):** Disconnected numeric range parameter (`0%` to `30%`, `5%` step, `0%` default) driving `Selected Freight Discount %`, `Scenario Freight`, `Original Net Sales`, `Scenario Net Sales`, `Net Sales Difference`, and `Net Sales % Change` under a **constant order-volume assumption** (demand elasticity and carrier fulfillment costs are unmodeled).

## Repository & Drive Structure

### GitHub Repository (text files only)

```
/sql          DDL scripts and validation queries (sql/validation)
/ssis         SSIS solution and packages (00_Master, 10, 20, 30, 90)
/scripts      Python scripts (extracts, profiling, ground truth)
/docs         README, Data Dictionary, DQ Summary, Business Rules, Measure Register

```

### Google Drive (shared binary & large assets)

```
01_Data_Raw          9 original Olist CSV files (read-only)
02_Data_Prepared     Prepared XLSX files and yearly orders CSV splits
03_DB_Backups        Versioned SQL Server .bak backups
04_PBIX              Versioned .pbix files (Olist_vNN_owner.pbix) and Baton log
05_Docs_Screenshots  Model View and report screenshots for final documentation
06_Final_Submission  Final packaged deliverables and PDF report

```

## Local Setup & Reproduction (Windows)

1. **SQL Server & SSMS:** Install SQL Server Developer/Express as the default instance (`localhost`, Windows Authentication) and install SSMS. Verify connection to `localhost`.

2. **Visual Studio & SSIS:** Install Visual Studio 2022 with the **SQL Server Integration Services Projects** extension. Keep `TargetServerVersion` aligned with the team setting and keep `Run64BitRuntime = True`.

3. **Excel driver:** Install the 64-bit **Microsoft Access Database Engine (ACE) OLE DB** provider.

4. **Power BI Desktop:** Install Power BI Desktop from the Microsoft Store or official download page.

5. **Clone the repository:**

   ```powershell
   mkdir C:\Olist
   cd C:\Olist
   git clone https://github.com/M-H26/olist-dw-project.git repo
   cd repo
   git pull origin main
   ```

6. **Download data outside the repo:** Copy `01_Data_Raw` and `02_Data_Prepared` from Google Drive into `C:\Olist\data`. Do **not** place data inside `C:\Olist\repo`.

7. **Create the database:** Run the DDL script from `sql/` in SSMS on `localhost` using the script's database name (or restore the latest `.bak` from `03_DB_Backups`).

8. **Run ETL & open Power BI:** Execute `00_Master` in SSIS to populate the warehouse, then open the latest `.pbix` from `04_PBIX`, update `ServerName`/`DatabaseName` if needed, and click **Refresh**.

## Collaboration Workflow

* **Git rules (`.dtsx`):** One owner per package. Pull before opening Visual Studio and close it before pulling. `.gitattributes` disables auto-merging on `*.dtsx` and `*.dtproj`; `.gitignore` excludes `*.pbix`, `*.bak`, `*.mdf`, `*.ldf`, `data/`, and `*.user`. Use `ProtectionLevel = DontSaveSensitive` and project parameters (no hard-coded local paths).

* **Power BI Baton system:** `.pbix` files live only in Drive `04_PBIX` as `Olist_vNN_owner.pbix` (never overwritten). Only the current Baton holder edits the file; after the one-way handoff from model owner to report owner, DAX updates are exchanged as text.

## Current Status & Pending Checks

* **Completed:** Source profiling (`v1` DQ summary), DDL schema, Power Query pipeline, star schema + `Dim_Date`, 29 DAX measures, 2 calculated columns, and `Freight Discount %` What-If logic.

* **Pending validation:**

  * Date anomaly checks (delivery before purchase, status/date mismatches) and geolocation ZIP/coordinate checks.

  * Aligning the yearly orders split filenames/count (`2` files noted in the roadmap vs. `3` yearly CSVs currently in `prepared`).

  * Final ETL load sign-off, 3-measure SQL/Python reconciliation (`Total Revenue`, `Orders`, `Avg Delivery Days`), What-If testing on loaded data (`0%`, `15%`, `30%`), and final 3-page report assembly.

## Team & Roles

| Member | Role | 
| ----- | ----- | 
| **Mohamed Hany** | Power BI semantic layer (Power Query, star schema, `Dim_Date`, DAX & What-If) | 
| **Mahmoud Gad** | Team Leader — SQL architecture, staging & orchestration | 
| **Ahmed Wael** | Data prep, Python profiling, QA & final report | 
| **Marwan Alaa** | SSIS dimension packages | 
| **Abdelrahman Ahmed** | SSIS fact packages, validation & clean-machine testing | 
| **Youssef Ashraf** | Power BI report pages, visuals & business insights | 

## Citation

Olist & André Sionek (2018). *Brazilian E-Commerce Public Dataset by Olist*. Kaggle. https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

## Author

**Mohamed Hany Hamouda**

Computer Science – Data Science

GitHub: [M-H26](https://github.com/M-H26)

LinkedIn: [Mohamed Hany](https://www.linkedin.com/in/mohamed-hamouda06/)

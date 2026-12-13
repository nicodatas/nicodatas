# Nicolás Romero

**Junior Data Engineer · Analytics Engineer · BI & Data Analyst**  
I build reliable batch ETL/ELT pipelines, tested dimensional data models, and decision-ready BI dashboards—combining strong SQL and analytics fundamentals with hands-on cloud, dbt, PySpark, and PostgreSQL engineering.

Argentina (UTC−3) · Open to remote international & LATAM roles · Spanish (native) · English (B2+, professional working proficiency)

---

## Flagship Data Engineering Projects

### 1. [E-Commerce Lakehouse Pipeline](https://github.com/nicodatas/ecommerce-lakehouse-dbt)
`Python` · `AWS S3` · `DuckDB` · `dbt` · `Apache Airflow` · `Docker` · `GitHub Actions`

Batch lakehouse landing Hive-partitioned Parquet into **AWS S3** (with offline local fallback and least-privilege TLS-only IAM), transforming raw batches into a **Star Schema** in **dbt + DuckDB** (`fct_orders` incremental with late-arriving data watermarks, `fct_order_items`, `dim_customers` backed by SCD Type 2 `snap_customers`, `dim_products`, `mart_monthly_cohorts`), orchestrated via an **Airflow TaskFlow DAG** with DuckDB execution auditing (`meta.pipeline_runs`). Verified with **100/100 dbt build nodes** (88 data tests), **20 `pytest` unit/integration tests**, isolated-prefix live S3 tests, `sqlfluff`, and 3-stage Docker/Airflow CI.

**[Repository](https://github.com/nicodatas/ecommerce-lakehouse-dbt) · [Data Model](https://github.com/nicodatas/ecommerce-lakehouse-dbt/blob/main/docs/data-model.md) · [ADRs](https://github.com/nicodatas/ecommerce-lakehouse-dbt/blob/main/docs/architecture-decisions.md) · [Data Quality](https://github.com/nicodatas/ecommerce-lakehouse-dbt/blob/main/docs/data-quality.md)**

<details>
<summary>Architecture & dbt lineage preview</summary>

![E-Commerce Lakehouse Architecture](https://raw.githubusercontent.com/nicodatas/ecommerce-lakehouse-dbt/main/assets/architecture-diagram.jpg)

![dbt Lineage Graph](https://raw.githubusercontent.com/nicodatas/ecommerce-lakehouse-dbt/main/assets/dbt-lineage-graph.png)

</details>

---

### 2. [Global FX Market Pipeline](https://github.com/nicodatas/global-fx-pyspark-pipeline)
`Python` · `REST API` · `PySpark` · `Parquet` · `PostgreSQL 16` · `Docker` · `GitHub Actions`

Ingests **27 years of real European Central Bank exchange rates (`2000–2026`, 255,634 daily rows, 45 currencies)** from the Frankfurter REST API with exponential-backoff retries, yearly chunking, incremental watermarks, and SHA-256 skip checks. Transforms Bronze JSON through Silver and Gold **PySpark** Window Functions (7d/30d moving averages, 30d volatility, 52-week range, macro shock detection), enforces **16 data quality gates**, and loads **PostgreSQL 16** via bulk `COPY` + idempotent `INSERT ... ON CONFLICT DO UPDATE` upserts—verified in CI against a live PostgreSQL 16 service container.

**[Repository](https://github.com/nicodatas/global-fx-pyspark-pipeline) · [PostgreSQL Schema](https://github.com/nicodatas/global-fx-pyspark-pipeline/blob/main/sql/schema.sql) · [Analytical SQL](https://github.com/nicodatas/global-fx-pyspark-pipeline/blob/main/sql/analytics_queries.sql)**

<details>
<summary>Architecture preview</summary>

![Global FX Pipeline Architecture](https://raw.githubusercontent.com/nicodatas/global-fx-pyspark-pipeline/main/assets/architecture-diagram.jpg)

</details>

---

### 3. [FDA Adverse Event Analytics Pipeline](https://github.com/nicodatas/fda-adverse-event)
`Python` · `openFDA REST API` · `PySpark` · `Databricks` · `Delta Lake` · `AI/BI Dashboard` · `GitHub Actions`

Databricks Medallion pipeline processing **929,220 real openFDA/FAERS safety reports** (`3.25M` drug records, `3.20M` reaction records) across Bronze, Silver, and Gold Delta tables. Includes restartable pagination checkpoints, version-aware deduplication, malformed-record quarantine routing, Silver-to-Gold reconciliation, Spark/Delta `pytest` CI, and a multi-page filterable dashboard.

**[Repository](https://github.com/nicodatas/fda-adverse-event) · [Pipeline Notebooks](https://github.com/nicodatas/fda-adverse-event/tree/main/notebooks) · [Dashboard Definition](https://github.com/nicodatas/fda-adverse-event/blob/main/OpenFDA%20Adverse%20Event%20Intelligence%20Dashboard.lvdash.json)**

<details>
<summary>Dashboard preview</summary>

![FDA dashboard preview](https://raw.githubusercontent.com/nicodatas/fda-adverse-event/main/assets/dashboard-1-overview.png)

</details>

---

## Analytics & BI Dashboards

| Project | Verified Dataset & Scope | Stack |
| :--- | :--- | :--- |
| [Sales Analytics Dashboard](https://github.com/nicodatas/sales_dashboard) | 3,002 multi-country retail transactions (`$4.14M` sales, `$959.35K` profit, `$1.38K` AOV). Includes standardized DAX measures and documented data-quality caveats. | Power BI, DAX, Power Query, Excel, PostgreSQL |
| [Customer Insights Dashboard](https://github.com/nicodatas/customer_insights_dashboard) | 3,900 customer records across 18 fields; audits 37 missing review ratings and documents dataset scope without unsupported churn claims. | Python (pandas), PostgreSQL, Power BI |

<details>
<summary>Sales & Customer Insights dashboard previews</summary>

![Sales Analytics Dashboard](https://raw.githubusercontent.com/nicodatas/sales_dashboard/main/assets/dashboard-screenshot.png)

![Customer Insights Dashboard](https://raw.githubusercontent.com/nicodatas/customer_insights_dashboard/main/assets/pasted-image.jpeg)

</details>

> *Note: Metrics in the BI dashboards and synthetic e-commerce lakehouse reflect sample/test datasets; the Global FX and OpenFDA pipelines process real public datasets and do not imply business or clinical causation.*

---

## Technical Skills

- **Core Strengths:** Advanced SQL (PostgreSQL, MySQL, DuckDB, Spark SQL — CTEs, Window Functions, optimization, dimensional modeling), Power BI (DAX, Power Query), Advanced Excel (Pivot Tables, XLOOKUP, Power Query)
- **Data Engineering & Cloud (Hands-on Projects):** Python (REST APIs, pandas, automation), PySpark, dbt (Star Schema, incremental models, SCD Type 2, tests & lineage), AWS S3 (`boto3`, IAM), Databricks & Delta Lake, Apache Airflow (TaskFlow DAGs)
- **Reliability, Testing & DevOps:** Data Quality Gates, Idempotency, Reconciliation, `pytest`, SQLFluff, Docker & Docker Compose, Git, GitHub Actions CI/CD

## Certifications

- **Data Engineer Associate** — DataCamp *(Sep 2026; valid through Sep 2028)*
- **Associate Data Engineer in SQL** & **Associate Data Engineer in Databricks** — DataCamp *(Sep 2026)*
- **Knowledge Badge: Get Started with Databricks for Data Engineering** — Databricks *(Oct 2026)*
- **MySQL Data Analysis** — Maven Analytics *(Oct 2025)*

## Connect

- [LinkedIn](https://www.linkedin.com/in/nicolasromero-data)
- [Maven Analytics Portfolio](https://mavenshowcase.com/profile/48118380-7091-7019-3793-435e35dbc180)
- Email: `nicolasromero.data@gmail.com`

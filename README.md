# 🌦️ India Weather Analytics Lakehouse (2020–2026)

An end-to-end Data Engineering project built on **Databricks** using the **Medallion Architecture** (Bronze → Silver → Gold), **Unity Catalog**, **PySpark**, **Delta Lake**, and **Databricks SQL Dashboards**.

This pipeline ingests 7 years of historical daily weather data (**25,540 records across 10 major Indian cities**), cleans and enriches it, aggregates yearly/monthly trends, and visualizes climate insights through an interactive dashboard.

---

## 🏗️ Architecture & Unity Catalog Setup

Historical Weather CSV (2020–2026) → Unity Catalog Volume → Bronze (`raw_weather`) → Silver (`weather_cleaned`) → Gold (`yearly_city_summary` & `monthly_city_trends`) → Databricks SQL Dashboard

![Unity Catalog Medallion Architecture](medallion%20architecture%20screenshot.png)

---

## ⚙️ Automated Pipeline (Databricks Jobs & Pipelines)

The entire ETL workflow is orchestrated via **Databricks Jobs & Pipelines** (`bronze_ingest` → `silver_transform` → `gold_aggregate`), executing end-to-end in **1m 0s** on Serverless compute.

![Automated Pipeline DAG](pipeline-screenshot.png)

---

## 📊 Dashboard Preview

Interactive **Databricks SQL Dashboard** featuring global City and Date Range filters, KPI counter cards (Avg Max Temp, Hottest Recorded, Total Rainfall, Heatwave Days), temperature trend lines, and city-wise rainfall comparisons.

![India Weather Analytics Dashboard](Databricks%20Dashboard%20screenshot.png)

---

## 🛠️ Tech Stack
- **Platform:** Databricks (Serverless Compute)
- **Governance:** Unity Catalog (Catalog: `weather`, Schemas: `bronze`, `silver`, `gold`, Managed Volume)
- **Processing:** PySpark, Delta Lake
- **Orchestration:** Databricks Jobs & Pipelines
- **Visualization:** Databricks SQL Dashboard

---

## 📂 Project Files
- `01_bronze_ingest.pynb.ipynb` — Reads raw CSV from Unity Catalog Volume, adds `ingestion_timestamp` & `source_file` metadata, writes to Bronze Delta table.
- `02_silver_transform.ipynb` — Applies data quality checks (null & outlier filtering), deduplicates on `(city, date)`, and derives `avg_temp_c`, `temp_range_c`, `year`, `month`, and `season`.
- `03_gold_transform.ipynb` — Creates analytics-ready summary tables (`yearly_city_summary` and `monthly_city_trends`) with heatwave classification (`Extreme Heat`, `Hot`, `Moderate`).

---

## 💡 Key Insights
- **Dataset:** 25,540 daily weather observations across 10 Indian cities (2020–2026).
- **Warming Trend Example:** Ahmedabad's average annual temperature rose from **27.7°C (2020)** to **29.35°C (2026)**, peaking at **46.5°C**.

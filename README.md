# Phạm Lê Thanh Tú · Data Engineer

🎓 **Information Systems student** at VNUHCM – University of Science (HCMUS) · **2023 cohort**

[**Data Engineering Portfolio ↗**](https://tubapxu.github.io/)

I build batch and streaming pipelines and turn warehouse data into Power BI dashboards. I focus on tracing records back to their source, checking the numbers behind each report and making failed loads safe to retry.

![Python, SQL, Kafka, PySpark, HDFS](./tools-stream.svg) ![dbt, Mage, PostgreSQL, SQL Server, Docker](./tools-warehouse.svg)

## [NYC Yellow Taxi](https://github.com/TuBapXu/Yellow_Taxi_NYC_BI_Project) · Data warehouse & Power BI dashboard

I built a [Power BI dashboard](https://github.com/TuBapXu/Yellow_Taxi_NYC_BI_Project/tree/main/dashboard/dashboard.Report) to explore trip volume, revenue, routes and payment patterns. Users can compare monthly trends, drill through to a taxi zone and check ETL runs on a monitoring page.

**Why did total charges rise as trips fell?** The [2023 source files](https://github.com/TuBapXu/Yellow_Taxi_NYC_BI_Project/blob/main/reports/b04/reconciliation_by_file.csv) contained **3.4% fewer trips** than in 2022, yet total charges rose **26.9%**. The average charge per trip climbed from **$21.67 to $28.46**.

[![Monthly NYC Yellow Taxi trip records from 2021 through 2023. All 36 monthly row counts matched, totaling 108,870,632 records.](./nyc-taxi.svg)](https://github.com/TuBapXu/Yellow_Taxi_NYC_BI_Project/blob/main/reports/b04/reconciliation_by_file.csv)

I built the incremental `FactTaxiTrip` model in dbt and orchestrated the ETL pipeline in Mage. Each PostgreSQL row stores the source file’s checksum and row number. Our team reconciled **108,870,632 trips** across 36 files, matching row counts and all nine monetary totals to the cent for each file.

[Power BI project](https://github.com/TuBapXu/Yellow_Taxi_NYC_BI_Project/tree/main/dashboard) · [DAX measures](https://github.com/TuBapXu/Yellow_Taxi_NYC_BI_Project/blob/main/dashboard/dashboard.SemanticModel/definition/tables/_Measures.tmdl) · [dbt fact model](https://github.com/TuBapXu/Yellow_Taxi_NYC_BI_Project/blob/main/dbt_project/models/marts/facts/FactTaxiTrip.sql) · [Mage pipeline](https://github.com/TuBapXu/Yellow_Taxi_NYC_BI_Project/blob/main/lab_project/pipelines/master_etl_pipeline/metadata.yaml) · [Reconciliation report](https://github.com/TuBapXu/Yellow_Taxi_NYC_BI_Project/blob/main/reports/b04/reconciliation_summary.md)

## [Credit Card Transactions](./credit-card-streaming.md) · Real-time processing

Our team replayed credit card transactions through Kafka and processed them with PySpark Structured Streaming. I built the validation and USD-to-VND conversion logic for each micro-batch.

When an exchange rate is missing, the pipeline keeps the transaction in the HDFS audit log and excludes it from reports. I tested that Spark picks up a new rate from SQLite without restarting the stream.

[How the pipeline works and what I tested on 19,963 records](./credit-card-streaming.md)

## [Steam Games](https://github.com/TuBapXu/Steam_DWH_Project) · Incremental loads and recovery

I built the incremental loader for our team’s SQL Server warehouse. It matches games by `AppID` and compares row hashes to skip unchanged games.

My integration test forces a dbt failure after staging, resumes the batch, then replays the same input. It checks that the replay produces **zero inserts and zero updates** and preserves the original load timestamps.

[Change detection](https://github.com/TuBapXu/Steam_DWH_Project/blob/main/pipeline_support/sql_full_load.py#L126-L189) · [Recovery test](https://github.com/TuBapXu/Steam_DWH_Project/blob/main/tests/verify_mage_incremental.py#L168-L215) · [Game fact model](https://github.com/TuBapXu/Steam_DWH_Project/blob/main/dbt_transform/models/marts/fact_game_snapshot.sql)

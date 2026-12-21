# Phạm Lê Thanh Tú · Data Engineer

🎓 **Information Systems student** at VNUHCM – University of Science (HCMUS) · **2023 intake (K23)**

I build batch and streaming pipelines for analytics. I focus on tracing records back to their source, keeping invalid data out of reports and making failed loads safe to retry.

![Python, SQL, Kafka, PySpark, HDFS](./tools-stream.svg) ![dbt, Mage, PostgreSQL, SQL Server, Docker](./tools-warehouse.svg)

## [NYC Yellow Taxi](https://github.com/TuBapXu/Yellow_Taxi_NYC_BI_Project) · Trip data warehouse

I built the incremental `FactTaxiTrip` model in dbt and orchestrated the ETL pipeline in Mage. Each trip row in PostgreSQL stores the Parquet file’s checksum and the row number within that file.

[![Monthly NYC Yellow Taxi trip records from 2021 through 2023. All 36 monthly row counts matched, totaling 108,870,632 records.](./nyc-taxi.svg)](https://github.com/TuBapXu/Yellow_Taxi_NYC_BI_Project/blob/main/reports/b04/reconciliation_by_file.csv)

Our team reconciled **108,870,632 trip records** across 36 monthly files. For each file, we verified the row count and matched the totals for all nine monetary fields to the cent.

[dbt fact model](https://github.com/TuBapXu/Yellow_Taxi_NYC_BI_Project/blob/main/dbt_project/models/marts/facts/FactTaxiTrip.sql) · [Mage pipeline](https://github.com/TuBapXu/Yellow_Taxi_NYC_BI_Project/blob/main/lab_project/pipelines/master_etl_pipeline/metadata.yaml) · [Reconciliation report](https://github.com/TuBapXu/Yellow_Taxi_NYC_BI_Project/blob/main/reports/b04/reconciliation_summary.md)

## [Credit Card Transactions](./credit-card-streaming.md) · Real-time processing

Our team replayed credit card transactions through Kafka and processed them with PySpark Structured Streaming. I built the validation and USD-to-VND conversion logic for each micro-batch.

When an exchange rate is missing, the pipeline keeps the transaction in the HDFS audit log and excludes it from reports. I tested that Spark picks up a new rate from SQLite without restarting the stream.

[How the pipeline works and what I tested on 19,963 records](./credit-card-streaming.md)

## [Steam Games](https://github.com/TuBapXu/Steam_DWH_Project) · Incremental loads and recovery

I built the incremental loader for our team’s SQL Server warehouse. It matches games by `AppID` and compares row hashes to skip unchanged games.

My integration test forces a dbt failure after staging, resumes the batch, then replays the same input. It checks that the replay produces **zero inserts and zero updates** and preserves the original load timestamps.

[Change detection](https://github.com/TuBapXu/Steam_DWH_Project/blob/main/pipeline_support/sql_full_load.py#L126-L189) · [Recovery test](https://github.com/TuBapXu/Steam_DWH_Project/blob/main/tests/verify_mage_incremental.py#L168-L215) · [Game fact model](https://github.com/TuBapXu/Steam_DWH_Project/blob/main/dbt_transform/models/marts/fact_game_snapshot.sql)

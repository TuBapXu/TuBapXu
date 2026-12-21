[Back to profile](./README.md)

# Credit card transaction streaming

Our team replayed historical card transactions through Kafka to simulate a stream of payments. I built the PySpark validation and currency conversion steps. I needed to keep every transaction available for audit, even when a missing exchange rate made its VND value unknown.

## From Kafka to reporting

1. A Python producer publishes transaction events to Kafka. PySpark Structured Streaming parses the JSON and processes each micro-batch.
2. My transformer applies 20 validation and cleaning rules. It keeps refunds negative, normalizes dates and distinguishes source fraud flags from transaction errors.
3. Spark reads the latest available USD selling rate from SQLite and converts amounts to VND using decimal arithmetic. The replay uses the latest stored rate, so the VND amounts reflect that rate even for older purchases.
4. The pipeline writes two datasets to HDFS. Daily merchant totals for Power BI come from the clean dataset.

## Handling a missing rate

| HDFS dataset | What happens when SQLite has no rate |
| --- | --- |
| `audit_all` | Keeps every transaction, preserves the USD amount and marks the VND amount as missing. |
| `valid_clean` | Excludes transactions without a VND amount so they cannot distort the merchant totals. |

I added a function to reprocess rows marked `MISSING_RATE` once a rate becomes available. A separate streaming test checks that later micro-batches pick up a new rate without a Spark restart.

## Validation results

My full-file test checked that the three categories accounted for all **19,963 input records**.

| Category | Records |
| --- | ---: |
| Valid | 19,362 |
| Transaction error | 574 |
| Flagged as fraud in the source | 27 |

The test also checked that the valid transactions totaled **$1,561,554.06** after refunds. These figures describe the input file used to test the transformation logic. The team tested the Kafka-to-HDFS flow separately on a smaller sample.

Simulate POS transactions + inventory updates as a stream (Python producer → Kafka or Azure Event Hubs)
Bronze ingestion via Databricks Structured Streaming
Silver layer: CDC handling — simulate updates/deletes on customer & product dimensions, implement SCD Type 2 with Delta MERGE INTO
Gold layer: modeled with dbt instead of hand-written SQL views (tests + docs + lineage included)
Airflow orchestrates the batch parts (dbt runs, data quality checks, SQL Server export) while streaming runs continuously
Data quality: Great Expectations or dbt tests checking nulls, referential integrity, schema drift

# Pipeline Sequence Diagram

## Manual run

```mermaid
sequenceDiagram
    participant OWID as OWID
    participant Extract as etl.extract
    participant Clean as etl.clean
    participant Load as etl.load
    participant PG as staging
    participant dbt as dbt
    participant WH as warehouse

    Extract->>OWID: GET CSV files
    OWID-->>Extract: vaccination data
    Extract->>Extract: raw snapshot + landing

    Clean->>Clean: melt, validate, standardise
    Clean->>Clean: write cleaned CSVs

    Load->>PG: truncate + append staging
    dbt->>WH: dimensions, fact, reporting views
```

## Airflow scheduled run

```mermaid
sequenceDiagram
    participant Scheduler as Airflow
    participant Extract as extract
    participant Clean as clean
    participant Load as load_to_staging
    participant Run as dbt_run
    participant Test as dbt_test

    Scheduler->>Extract: @weekly
    Extract->>Clean: success
    Clean->>Load: success
    Load->>Run: success
    Run->>Test: success
```

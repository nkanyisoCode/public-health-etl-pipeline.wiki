# ETL Modules

```mermaid
classDiagram
    class config {
        +OWID_DATASETS
        +INDICATOR_COLUMNS
        +snapshot_dir()
        +get_engine()
    }

    class extract {
        +extract() dict
    }

    class clean {
        +clean() dict
    }

    class load {
        +load(mode) dict
    }

    config <-- extract
    config <-- clean
    config <-- load
    extract --> clean
    clean --> load
```

## CSV to staging mapping

| File | Table |
|------|-------|
| health_indicators_clean.csv | staging.stg_health_indicators |
| regions_clean.csv | staging.stg_regions |
| rejected_rows.csv | staging.stg_rejected_rows |
| data_revisions.csv | staging.stg_data_revisions |

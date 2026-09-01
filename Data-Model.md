# Data Model

## Staging layer

```mermaid
erDiagram
    STG_HEALTH_INDICATORS {
        varchar region_key PK
        int year PK
        varchar indicator_code PK
        numeric value
        boolean is_missing
        boolean is_revised
        boolean is_estimated
    }

    STG_REGIONS {
        varchar region_key PK
        varchar region_name
        varchar iso_code
        varchar region_type
    }

    STG_REJECTED_ROWS {
        serial id PK
        varchar reject_reason
    }

    STG_DATA_REVISIONS {
        serial id PK
        numeric old_value
        numeric new_value
    }

    STG_REGIONS ||--o{ STG_HEALTH_INDICATORS : region_key
```

## Warehouse star schema

| Table | Role |
|-------|------|
| `dim_region` | Countries and regional aggregates |
| `dim_date` | Yearly reporting grain |
| `dim_indicator` | DTP3, MCV1, Pol3, HepB3 |
| `fact_health_indicator` | Coverage facts |

## Reporting views

| View | Purpose |
|------|---------|
| `rpt_vaccination_trends` | DTP3 time series |
| `rpt_regional_comparison` | Latest-year ranking |
| `rpt_below_threshold` | Countries under 80% DTP3 |

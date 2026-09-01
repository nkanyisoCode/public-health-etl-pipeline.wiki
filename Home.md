# Public Health ETL Pipeline — Architecture (UML)

Real-world OWID / WHO-UNICEF vaccination data pipeline.

**Analytical question:** How has childhood DTP3 vaccination coverage changed across regions, and which countries fall below the WHO 80% target?

---

## Iteration roadmap

| Iteration | Theme | Deliverables |
|-----------|-------|--------------|
| **1** | ETL Foundation | Extract, clean, load, Postgres staging |
| **2** | Warehouse & Reporting | dbt star schema, 15 tests, reporting views |
| **3** | Delivery & Polish | Airflow, Streamlit, docs, v1.0.0 |

Track progress in [GitHub Issues](https://github.com/nkanyisoCode/public-health-etl-pipeline/issues) (milestones: Iteration 1–3).

---

## 1. System context

```mermaid
flowchart TB
    subgraph External["External systems"]
        OWID["Our World in Data<br/>(WHO / UNICEF CSVs)"]
    end

    subgraph Users["Users"]
        DE["Data Engineer"]
        Analyst["Public Health Analyst"]
    end

    subgraph Pipeline["Public Health ETL Pipeline"]
        ETL["Python ETL<br/>(extract · clean · load)"]
        DBT["dbt<br/>(transform + tests)"]
        AF["Apache Airflow<br/>(weekly schedule)"]
    end

    subgraph Storage["PostgreSQL"]
        STG["staging schema"]
        WH["warehouse schema"]
        RPT["reporting schema"]
    end

    subgraph Consumption["Consumption"]
        ST["Streamlit dashboard"]
        SQL["SQL / psql queries"]
    end

    OWID -->|HTTPS CSV download| ETL
    DE -->|trigger / monitor| AF
    DE -->|run scripts| ETL
    AF --> ETL
    AF --> DBT
    ETL --> STG
    DBT --> WH
    DBT --> RPT
    STG --> DBT
    WH --> RPT
    RPT --> ST
    RPT --> SQL
    Analyst --> ST
    Analyst --> SQL
```

---

## 2. Pipeline sequence

```mermaid
sequenceDiagram
    autonumber
    actor User as Data Engineer
    participant OWID as OWID CSV
    participant Extract as etl.extract
    participant Clean as etl.clean
    participant Load as etl.load
    participant PG as PostgreSQL staging
    participant dbt as dbt
    participant WH as warehouse + reporting
    participant Dash as Streamlit

    User->>Extract: python -m etl.extract.extract
    Extract->>OWID: download CSVs
    OWID-->>Extract: vaccination files
    Extract->>Extract: save raw snapshot + landing

    User->>Clean: python -m etl.clean.clean
    Clean->>Clean: melt, validate, standardise
    Clean->>Clean: detect revisions

    User->>Load: python -m etl.load.load
    Load->>PG: truncate + append staging

    User->>dbt: dbt run && dbt test
    dbt->>WH: star schema + reporting views
    dbt-->>User: 15 tests PASS

    User->>Dash: streamlit run app.py
    WH-->>Dash: reporting data
```

---

## 3. Component diagram

```mermaid
flowchart LR
    subgraph ETL["Python ETL"]
        EXT["extract.py"]
        CLN["clean.py"]
        LOD["load.py"]
    end

    subgraph DBT["dbt"]
        DIM["dim_region · dim_date · dim_indicator"]
        FACT["fact_health_indicator"]
        RPT["rpt_vaccination_trends<br/>rpt_regional_comparison<br/>rpt_below_threshold"]
    end

    subgraph Infra["Infrastructure"]
        PG[(PostgreSQL)]
        AF[Airflow DAG]
        ST[Streamlit]
    end

    EXT --> CLN --> LOD --> PG
    PG --> DIM --> FACT --> RPT
    AF --> ETL
    AF --> DBT
    RPT --> ST
```

---

## 4. Data model (star schema)

```mermaid
erDiagram
    DIM_REGION {
        varchar region_key PK
        varchar region_name
        varchar iso_code
        varchar region_type
    }

    DIM_DATE {
        int date_id PK
        int year
        text reporting_frequency
    }

    DIM_INDICATOR {
        varchar indicator_code PK
        varchar indicator_name
        varchar indicator_category
    }

    FACT_HEALTH_INDICATOR {
        varchar region_id FK
        int date_id FK
        varchar indicator_id FK
        numeric value
        boolean is_estimated
    }

    DIM_REGION ||--o{ FACT_HEALTH_INDICATOR : region_id
    DIM_DATE ||--o{ FACT_HEALTH_INDICATOR : date_id
    DIM_INDICATOR ||--o{ FACT_HEALTH_INDICATOR : indicator_id
```

---

## 5. Airflow orchestration

DAG: `public_health_etl_pipeline` — schedule `@weekly`

```mermaid
flowchart TD
    T1[extract] --> T2[clean]
    T2 --> T3[load_to_staging]
    T3 --> T4[dbt_run]
    T4 --> T5[dbt_test]
```

---

## Related wiki pages

- [Pipeline-Sequence](Pipeline-Sequence)
- [Data-Model](Data-Model)
- [ETL-Modules](ETL-Modules)

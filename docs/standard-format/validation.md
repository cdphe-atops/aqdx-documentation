---
description: Validate AQDx v3 observation datasets using the interactive Streamlit web validator, high-performance Polars Python CLI, field-by-field regular expressions, and downloadable SQL DDL, JSON Schema, and Apache Avro definitions.
---

# Validation, Regex & Machine Schemas

Before sharing or ingesting AQDx Observation Data, validate your files against the v3 specification. AQDx provides browser-based validation for quick pre-submission checks, a Polars-backed CLI for large-scale pipelines, a field-by-field regular expression reference, and downloadable machine-readable schemas for database and streaming infrastructure.

---

## 1. Interactive Web Validator (No-Code / Streamlit)

For quick, browser-based pre-submission checks without installing Python or writing code, use the official AQDx v3 Web Validator:

- **Hosted Web App:** **[https://aqdx-v3-validator.streamlit.app/](https://aqdx-v3-validator.streamlit.app/)**
- **Source Repository:** **[https://github.com/cdphe-atops/aqdx-v3-validator](https://github.com/cdphe-atops/aqdx-v3-validator)**

The web app inspects uploaded CSV and tabular files and provides:

- **Structural & Type Checks:** Verifies all 20 required column headers, data types, string lengths, and `Decimal(p, s)` bounds.
- **Row-Level Diagnostics:** Pinpoints failing rows and specific rule violations for guided troubleshooting.
- **Controlled-Vocabulary Checks:** Confirms that `parameter_code`, `unit_code`, `method_code`, `measurement_technology_code`, and `qualifier_codes` match official EPA AQS and CDPHE lookup tables.
- **Cross-Field Integrity Checks:** Flags missing GPS coordinates without an `IG` qualifier, Null Island (`0.0, 0.0`) coordinates, and invalid blank-value combinations.

---

## 2. High-Performance Python & CLI Validator (Polars)

For automated data pipelines, archival QA, or large batch files (`.csv`, `.csv.gz`, and `.parquet` datasets scaling to 10M+ rows), run the Polars-based validator from the [`cdphe-atops/aqdx-v3-validator`](https://github.com/cdphe-atops/aqdx-v3-validator) repository (`src/validate_aqdx_performance.py`).

### Installation

```bash
git clone https://github.com/cdphe-atops/aqdx-v3-validator.git)
cd aqdx-v3-validator
pip install -e .
```

### Command-Line Usage

```bash
# Standard validation on Parquet, CSV, or gzipped CSV
python -m validate_aqdx_performance path/to/data.parquet
python -m validate_aqdx_performance path/to/data.csv.gz
```

**Supported CLI Flags:**

| Flag                      | Behavior                                                                                                                      |
| :------------------------ | :---------------------------------------------------------------------------------------------------------------------------- |
| `--exclude-uncurated`     | Skips rows where `validity_code` is null/empty or in `{0, 8, 9}` (raw/unvalidated, QA/QC, or invalid/missing records).        |
| `--allow-null-dataset-id` | Permits blank/null `dataset_id` values in internal staging pipelines. The `dataset_id` column header itself remains required. |

```bash
# Example using optional pipeline flags
python -m validate_aqdx_performance path/to/data.parquet \
  --exclude-uncurated \
  --allow-null-dataset-id
```

---

## 3. Starter SQL schema (Redshift, PostgreSQL, DuckDB)

types-only starter schema for data pre-validated with aqdx-v3-validator

```sql title="aqdx_v3.sql"
CREATE TABLE IF NOT EXISTS aqdx_v3 (
    -- 1. Time & Measurement
    sample_datetime             TIMESTAMPTZ,
    parameter_code              CHAR(5),
    parameter_value             DECIMAL(12, 5),
    unit_code                   CHAR(3),
    method_code                 CHAR(3),
    sample_duration             DECIMAL(12, 3),
    aggregation_code            NUMERIC(1, 0),

    -- 2. Location
    latitude                    DECIMAL(9, 5),
    longitude                   DECIMAL(9, 5),
    elevation                   DECIMAL(8, 2),

    -- 3. Device & Organization
    data_steward_name           VARCHAR(64),
    device_id                   VARCHAR(64),
    measurement_technology_code VARCHAR(14),
    instrument_classification   NUMERIC(1, 0),
    dataset_id                  VARCHAR(128),

    -- 4. Quality Control
    validity_code               NUMERIC(1, 0),
    calibration_code            NUMERIC(1, 0),
    review_level_code           NUMERIC(1, 0),
    detection_limit             DECIMAL(12, 5),
    qualifier_codes             VARCHAR(254)
);
```

### Notes

- **`TIMESTAMPTZ`:** Supported natively by PostgreSQL, Redshift, and DuckDB. It parses ISO 8601 offsets into UTC for time-series queries, but discards the original local offset string. Use `VARCHAR(29)` instead if you need to preserve the exact submitted offset string. _(Other dialects: Snowflake = `TIMESTAMP_TZ`, BigQuery = `TIMESTAMP`, SQL Server = `DATETIMEOFFSET`, Oracle = `TIMESTAMP WITH TIME ZONE`.)_
- **`DECIMAL(p, s)` / `NUMERIC(p, s)`:** Exact ANSI SQL synonyms across PostgreSQL, Redshift, and DuckDB. `NUMERIC(1, 0)` enforces the 1-digit code width; `SMALLINT` is an acceptable alternative if you prefer integer storage.
- **`CHAR(n)`:** Fixed-width character type in PostgreSQL and Redshift; treated as `VARCHAR` in DuckDB.
- **Nullability:** Columns are left nullable assuming upstream validation via `aqdx-v3-validator`. Add `NOT NULL` to the 13 required fields if enforcing presence at the database layer.

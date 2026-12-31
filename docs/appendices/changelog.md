# Version Changelog

This document tracks major changes to the AQDx standard, including updates to field definitions, file formats, Monitoring Metadata, validation tools, and documentation architecture.

## Version 3.1 Release - January 2027

**Focus:** Terminology Consistency, Technical Accuracy, Validation Tooling, and Documentation Platform.

Version 3.1 is a **non-breaking minor release**. All 20 row-level field names, data types, and file-format rules remain unchanged from Version 3.0.

### 1. Terminology & Technical Accuracy

- **Standard Positioning:** Clarified that AQDx is a **format-agnostic data standard**—distinct from databases (such as CDPHE's Air Toxics Monitoring Database, ATMD, or U.S. EPA AQS), transport networks (such as the EPA Exchange Network), and individual file formats.
- **Core Component Naming:** Standardized terminology across the specification around **AQDx Data** (**AQDx Tabular Data** and **AQDx Streaming Data**) and **Monitoring Metadata** (**AQDx Metadata File** in YAML and **AQDx Metadata Intake Workbook** in Excel), retiring ambiguous terms such as "datasheet," "datastream," and loose uses of "schema."
- **Hardware & Regulatory Vocabulary:** Reserved **device** and **instrument** for physical hardware, **sensor** strictly for physical sensing/transducer elements, and **monitor** for EPA AQS logical measurement streams. Renamed `instrument_classification = 3` to **Indicative Monitor (Non-Regulatory)**.
- **Precision vs. Scale & Formatting Rules:** Updated `Decimal (p, s)` guidance to distinguish precision (`p`) from scale (`s`, decimal resolution), formally documented the **Conditional** requirement level (`latitude`, `longitude`), and clarified that disallowing `"Z"` in `sample_datetime` is an AQDx ISO 8601 profile restriction.

### 2. Validation Tools

- **New [Validation Tools](../standard-format/validation.md) Guide:** Documented the hosted Streamlit **AQDx v3 Web Validator** for browser-based pre-submission checks, the Polars-based Python/CLI validator (`--exclude-uncurated`, `--allow-null-dataset-id`) for high-volume pipelines, and a starter SQL `CREATE TABLE` DDL for Redshift, PostgreSQL, and DuckDB.
- **Cross-Linking:** Added validation links across the Introduction, Quick Start Guide, Field Dictionary, and repository README.

### 3. Monitoring Metadata Status (Deferred to v3.2)

- **In-Development Notice:** Marked the YAML **AQDx Metadata File** (`AQDx_metadata_form_v3.yaml`) and companion four-tab **AQDx Metadata Intake Workbook** (`.xlsx`) as working concepts in active development for **v3.2** and not yet required with data submissions. Submitters should continue populating `dataset_id` on every AQDx Data row to prepare for future linkage.
- **Documentation Alignment:** Reconciled the [Monitoring Metadata Reference Guide](../metadata/overview.md) with the working YAML template—documenting the four-tab workbook layout, `instruments[].parameters` nesting, exact YAML key names, current AQDx Data cross-references (`validity_code`, `calibration_code`), `sampling_frequency_sec` as a sampling interval in seconds, and `original_gis_datum` guidance.

### 4. Field Dictionary, Format & Code Table Clarifications

- **Validation & Field Guidance:** Documented the **Null Island (`0.0, 0.0`)** coordinate rejection rule, `WGS84` (`EPSG:4326`) coordinates, `MSL` vs. raw GPS `HAE` elevation, and valid non-detect handling (`validity_code = 1` with blank `parameter_value` when paired with `ND` or another approved blank-value flag in `qualifier_codes`).
- **Timestamps, Calibration & Identifiers:** Clarified that `sample_datetime` always marks the **beginning** of the sampling or averaging window (including rolling averages), that `calibration_code` covers both physical reference calibrations and post-collection mathematical/model corrections, and that spaces allowed in `device_id` must be removed or replaced when embedded in `dataset_id`.
- **Errata Fixes:** Aligned the CSV example in Tabular Data Files to 20 columns, clarified AQDx's internal-comma character restriction and Parquet decimal/floating-point handling, clarified line-by-line parsing for NDJSON, fixed forbidden-placeholder and JSON snippet examples in Data Types, distinguished co-located vs. duplicate samples on qualifier `CO`, and added a reference note on legacy EPA `Standard Units` in the Parameter Codes table.

### 5. Documentation Architecture

- **Migration to Zensical & Pixi:** Migrated site builds from Material for MkDocs (and static PDF export) to **Zensical** managed via **Pixi**, deployed to **GitHub Pages**.
- **AI-Ready Documentation (`llmstxt`):** Enabled the `llmstxt` plugin to publish machine-readable `llms.txt` documentation artifacts for AI agents and LLM-assisted developer workflows.
- **Inline Hover Tooltips & Refocused Glossary:** Added site-wide hover definitions for regulatory, geospatial, and technical acronyms (`includes/abbreviations.md`) and streamlined the [Glossary](glossary.md) around core AQDx concepts.

---

## Version 3.0 Release - January 2026

**Focus:** Machine Readability, Version Control, and Developer Experience.

### 1. Metadata Restructuring (Major Change)

The Monitoring Metadata submission concept was overhauled to support modern data engineering workflows.

- **Format Change:** Introduced a draft **YAML (`.yaml`)** format alongside an Excel intake workbook (`.xlsx`) to replace the legacy flat Excel metadata sheet.
  - _Why?_ YAML supports structured nesting, is human-readable, and allows Monitoring Metadata to be tracked in version control systems like Git.
- **Structural Updates:**
  - **Relational & Nested Structure:** Defined `sites` and `instruments` as separate lists linked via `site_name`, with measured `parameters` nested beneath each instrument entry.
  - **Field Standardization:** Aligned shared field names in Monitoring Metadata with AQDx Data files (e.g., `data_steward_name`, `device_id`, `parameter_code`).
  - **Data Quality:** Replaced the legacy "Quality Questionnaire" with structured `dataset_quality` fields (`automated_qc_applied`, `data_review_undergone`) and parameter-level quality fields (including `corrections_applied`) paired with explicit description fields.

### 2. Documentation Architecture

- **Web Documentation:** Migrated documentation from static **PDFs** to a live **GitHub Pages** website generated from Markdown.
- **Searchability:** Enabled instant full-text search for field definitions and lookup codes across the entire standard.
- **Version Control:** Documentation is versioned alongside the standard in Git.

### 3. Data Format & Field Updates

- **Parquet Support:** Added Apache Parquet (`.parquet`) as a supported format for high-volume, archival datasets.
- **Field Name Updates:** Renamed `datetime` to `sample_datetime` and `duration` to `sample_duration` to avoid reserved keywords in relational database systems, with no changes to field definitions.

---

## Version 2.0 Release - July 2024

Prior major release distributed as static PDF documentation and Excel metadata templates.

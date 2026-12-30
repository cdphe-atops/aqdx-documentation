---
description: Learn how to format and validate your air quality data using the AQDx standard. Includes requirements for AQDx Tabular Data, JSON, and Monitoring Metadata files.
---

# Quick Start Guide

Ready to format your data? This guide covers the minimum requirements to prepare and validate an **AQDx Data** file.

## The Two Components

A complete AQDx data package is designed around two linked files:

1. **The AQDx Data File** (CSV, Excel, Parquet, or JSON) containing the row-level measurements.
2. **The AQDx Metadata File** (YAML — _in development for v3.2, not yet required_) containing **Monitoring Metadata** about who oversees the data, where the site is, and how the measurements were collected and quality-controlled.

> These two files are linked together by a unique **`dataset_id`**. Even though the Monitoring Metadata file is not yet required, continue generating a `dataset_id` and placing it on _every row_ of your AQDx Data file to prepare for future linkage.

---

## Step 1: Create the AQDx Data File

Most submitters use **AQDx Tabular Data** (`.csv`, `.csv.gz`, `.xlsx`, or `.parquet`). Your file must adhere to these rules:

### 1. All 20 Headers are Mandatory

Your file **must** include every column header listed in the [Field Dictionary](standard-format/field-dictionary.md), even if you do not have data for an optional field.

- _Example:_ If you do not measure `elevation`, you must still include an `elevation` column header and leave the cells below it empty.

### 2. Exact Naming

Column headers must match the standard **exactly** (case-sensitive).

- ✅ `device_id`
- ❌ `Device ID`, `deviceID`, `Serial_Number`

### 3. Strict Data Types

Values must match the defined [Data Types & Conventions](standard-format/data-types.md):

- **Dates:** Must use ISO 8601 with an explicit numeric time zone offset (e.g., `2024-05-23T14:00:00-07:00` or `+00:00`; `"Z"` is not allowed).
- **Numbers:** No commas, units, or scientific notation in the cell (e.g., `1500`, not `1,500` or `1500ppb`).
- **Missing Data:** Leave the cell completely empty (`,,` in CSV) or use `null` / omit the key in JSON. Do not use `-999`, `NA`, `"null"`, or `" "` placeholders.

---

## Step 2: Create the Metadata File _(Optional — In Development for v3.2)_

<!-- prettier-ignore-start -->
!!! warning "Working Concept — In Development for v3.2"
    The YAML **AQDx Metadata File** (`AQDx_metadata_form_v3.yaml`) and companion **AQDx Metadata Intake Workbook** (`.xlsx`) are currently in active development for **v3.2** and **are not expected or required with data submissions at this time**.

    Continue populating `dataset_id` on every row of your AQDx Data file to prepare for linkage once the v3.2 Monitoring Metadata specification is finalized.
<!-- prettier-ignore-end -->

**Monitoring Metadata** provides the project, siting, hardware, and QA context that does not neatly fit into row-level tables. If you are reviewing the working draft:

1. **Download the Template:** [AQDx_metadata_form_v3.yaml](assets/AQDx_metadata_form_v3.yaml) (see the [Monitoring Metadata Reference Guide](metadata/overview.md) for field definitions).
2. **Edit in a Text Editor:** Open the file in a text editor (e.g., VS Code, Notepad++, or Notepad).
3. **Fill Required Sections:**
   - **Dataset Header & Data Steward:** Contact info and the `dataset_id` (must match your AQDx Data file).
   - **Sites (`sites`):** Each monitoring location (or mobile/wearable study area) with a unique `site_name` and coordinates.
   - **Instruments & Parameters (`instruments`):** Each physical device linked to a site via `site_name`, with its measured parameters (`parameters`) nested beneath that instrument.
4. **Save:** Save as a `.yaml` file alongside your AQDx Data file.

---

## Step 3: Validate Your Data

Before submitting or loading your file into a database, verify that every column, data type, lookup code, and cross-field rule passes validation:

- **No-Code Browser Check:** Upload your file to the **[AQDx v3 Web Validator](https://aqdx-v3-validator.streamlit.app/){ target="\_blank" rel="noopener noreferrer" }** for instant row-level diagnostics and guided troubleshooting.
- **Automated Pipelines & SQL Schema:** For large datasets (`.csv`, `.csv.gz`, `.parquet`), CLI flags, and the starter SQL DDL, see **[Validation, Regex & Schemas](standard-format/validation.md)**.

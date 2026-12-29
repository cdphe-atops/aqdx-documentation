---
description: Learn how to format your air quality data using the AQDx standard. Includes requirements for tabular data, JSON, and Monitoring Metadata files.
---

# Quick Start Guide

Ready to format your data? This guide provides the minimum requirements to prepare and validate an AQDx dataset.

## The Two Components

A complete AQDx data package is designed around two linked files:

1. **The AQDx data File** (CSV, Parquet, or JSON) containing the actual measurements.
2. **The AQDx Metadata File** (YAML — _in development for v3.2, not yet required_) containing Monitoring Metadata about who you are, where the site is, and how the data was collected.

> These two files are linked together by a unique **`dataset_id`**. Even though the Monitoring Metadata file is not yet required, continue generating a `dataset_id` and placing it in _every row_ of your data file to prepare for future linkage.

---

## Step 1: Create the Data File

Most users will use the **Tabular (CSV)** format. Your file must adhere to these strict rules:

### 1. Headers are Mandatory

Your file **must** include every single column header listed in the [Field Dictionary](../standard-format/field-dictionary), even if you don't have data for that field.

- _Example:_ If you don't measure `elevation`, you must still have an `elevation` column header, and leave the cells below it empty.

### 2. Exact Naming

Column headers must match the standard **exactly** (case-sensitive).

- ✅ `device_id`
- ❌ `Device ID`, `deviceID`, `Serial_Number`

### 3. Strict Data Types

Values must match the defined [Data Types](../standard-format/data-types):

- **Dates:** Must be ISO 8601 with time zone offsets (e.g., `2024-05-23T14:00:00-07:00`).
- **Numbers:** No commas or units in the cell (e.g., `1500`, not `1,500` or `1500ppb`).
- **Missing Data:** Leave the cell empty. Do not use `-999`, `NA`, or `Null` strings.

---

## Step 2: Create the Metadata File _(Optional — In Development for v3.2)_

<!-- prettier-ignore-start -->
!!! warning "Working Concept — In Development for v3.2"
    The YAML **AQDx Metadata File** (`AQDx_metadata_form_v3.yaml`) and companion **AQDx Metadata Intake Workbook** (`.xlsx`) are currently in active development for **v3.2** and **are not expected or required with data submissions at this time**.

    Continue populating `dataset_id` on every row of your data file to prepare for linkage once the v3.2 Monitoring Metadata specification is finalized.
<!-- prettier-ignore-end -->

Monitoring Metadata provides the context that makes your numbers meaningful.

1. **Download the Template:** [AQDx_metadata_form_v3.yaml](assets/AQDx_metadata_form_v3.yaml).
2. **Edit in Text Editor:** Open the file in a text editor (e.g., VS Code, Notepad++, or standard Notepad).
3. **Fill Required Fields:**
   - **Data Steward:** Contact info and the `dataset_id` (must match your CSV).
   - **Site Info:** Location name and coordinates.
   - **Instrument Info:** Details on the hardware (nested under the Site).
4. **Save:** Save as a `.yaml` file alongside your data.

---

## Step 3: Validate Your Data

Before submitting or loading your file into a database, verify that every column, data type, lookup code, and cross-field rule passes validation:

- **No-Code Browser Check:** Upload your file to the **[AQDx v3 Web Validator](https://aqdx-v3-validator.streamlit.app/){ target="\_blank" rel="noopener noreferrer" }** for instant row-level diagnostics and guided troubleshooting.
- **Automated Pipelines & Schemas:** For large datasets (`.csv`, `.csv.gz`, `.parquet`), custom regex checks, or downloadable SQL DDL, JSON Schema, and Avro definitions, see **[Validation, Regex & Schemas](standard-format/validation.md)**.

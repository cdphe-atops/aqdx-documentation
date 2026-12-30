---
description: Discover the Air Quality Data Exchange (AQDx) data standard. A format-agnostic specification for harmonizing, exchanging, and aggregating disparate air quality and weather datasets.
---

# Air Quality Data Exchange (AQDx) Data Standard Guidance

Version 3.1

![Figure 1. Data exchange using AQDx between different organizations and agencies.](images/fig1_DataExchange.png)

_Figure 1. Data exchange using AQDx between different organizations and agencies._

## Introduction

Air monitoring is fundamentally changing. With new measurement technologies emerging, a wide range of organizations and individuals can now collect air quality data, and more agencies want to aggregate those datasets. However, sharing and combining data remains difficult due to inconsistent file layouts, parameter naming, time formatting, and quality flags.

Establishing shared conventions for parameter codes, timestamps, and quality indicators makes air quality data easier to exchange, validate, and reuse across organizations. Figure 1 illustrates how a common data standard connects different monitoring programs and data management systems.

### Purpose and Intended Use

The Air Quality Data Exchange (AQDx) standard is intended for:

- Enabling the exchange of air quality and weather data between organizations
- Supporting both historical archives and real-time data feeds
- Standardizing codes for parameters, units, methods, measurement technologies, and qualifiers
- Capturing location, device, organization, and quality indicators consistently alongside every measurement
- Enabling open and public exchange of air quality data

## What is AQDx?

AQDx is a **format-agnostic data standard**—a shared specification of 20 field names (columns in a table or keys in JSON), strict data types, and controlled EPA AQS and CDPHE lookup vocabularies.

By adhering to this specification, data become **harmonized and machine-actionable**. Any analyst, researcher, or software pipeline that understands AQDx can reliably validate, map, and analyze air quality datasets from different sources without building custom parsers for each organization.

### Where AQDx Fits

| Layer             | What It Does                                                | AQDx Role                                                                                                                                   |
| :---------------- | :---------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------ |
| **Data Standard** | Defines field names, data types, and controlled code tables | **AQDx lives here.** 20 standardized fields plus EPA AQS and CDPHE lookup tables.                                                           |
| **File Format**   | Encodes records on disk or over the wire                    | **Format-agnostic.** Apply the same 20 fields to CSV, Excel (`.xlsx`), Parquet, or JSON / NDJSON.                                           |
| **Transport**     | Moves files or messages between systems                     | **Not specified by AQDx.** Share files via SFTP, REST APIs, cloud storage, or uploads—not the **EPA Exchange Network** XML (`.xsd`) nodes.  |
| **Database**      | Stores, indexes, and serves data to users                   | **Not a database.** CDPHE uses AQDx to standardize data _before_ loading it into **ATMD**; you can store AQDx Data in any database or lake. |

### The Two Components of the Standard

1. **AQDx Data (The Measurements)**
   Structured records holding the measured values, timestamps, locations, device identifiers, and quality flags. Each record represents one measurement of one parameter at one point in time:
   - **[AQDx Tabular Data](standard-format/tabular-format.md):** Static tables (`.csv`, `.csv.gz`, `.xlsx`, or `.parquet`) for batch exchange and archival storage.
   - **[AQDx Streaming Data](standard-format/json-format.md):** Real-time streams or API payloads (JSON / NDJSON).

2. **Monitoring Metadata — [AQDx Metadata File](metadata/overview.md) _(In Development for v3.2)_**
   Human- and science-oriented context that does not neatly fit into row-level tables—such as data stewardship, siting details, hardware configuration, calibration/correction procedures, and QAPPs. The YAML **AQDx Metadata File** (`AQDx_metadata_form_v3.yaml`) and companion **AQDx Metadata Intake Workbook** (`.xlsx`) are currently working concepts in active development for **v3.2** and **are not expected or required with data submissions at this time**. Continue populating `dataset_id` on every row of your AQDx Data files to prepare for future linkage.

### What Every AQDx Record Captures

- **Identity:** Who oversees the data (`data_steward_name`) and which device collected it (`device_id`, `measurement_technology_code`, `instrument_classification`).
- **Time:** When the measurement began (`sample_datetime` in ISO 8601 with explicit UTC offset), paired with `sample_duration` and `aggregation_code`.
- **Location:** Where the measurement occurred (`latitude`, `longitude`, `elevation`).
- **Measurement:** What was measured (`parameter_code`, `parameter_value`, `unit_code`, `method_code`).
- **Quality:** How the data were checked and processed (`validity_code`, `calibration_code`, `review_level_code`, `detection_limit`, `qualifier_codes`).

## Getting Started & Validation

- **New to AQDx?** Follow the **[Quick Start Guide](quick-start.md)** or browse the **[Field Dictionary](standard-format/field-dictionary.md)**.
- **Check your files:** Validate AQDx Data in your browser with the **[AQDx v3 Web Validator](https://aqdx-v3-validator.streamlit.app/)**.
- **Building a pipeline?** See **[Validation, Regex & Schemas](standard-format/validation.md)** for the high-performance Polars CLI validator and starter SQL DDL.

---

<small>The AQDx standard was modeled upon the AirNow Air Quality Comma Separated Values (AQCSV) format. It is developed and maintained by the Colorado Department of Public Health and Environment (CDPHE) Air Toxics and Ozone Precursors Program (ATOPs), within the Air Pollution Control Division. This standard was shaped by generous input from partners in the regulatory, academic, community science, and industry sectors.</small>

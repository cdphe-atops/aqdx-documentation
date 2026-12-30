# Glossary & Key Concepts

This glossary provides in-depth definitions for core concepts and controlled vocabulary used throughout the **Air Quality Data Exchange (AQDx)** standard.

> **Looking for an acronym?** Common regulatory, geospatial, and technical acronyms (such as AQS, FRM, FEM, QAPP, SLAMS, NATTS, UTC, and NDJSON) display inline definitions when you hover over them anywhere in this documentation.

---

## Core Architecture & Data Components

### AQDx Data

The row-level measurement records formatted according to the 20 fields in the [Field Dictionary](../standard-format/field-dictionary.md). Each record captures a single measurement of one parameter at one point in time, paired with its location, device identifiers, and quality control flags.

- **AQDx Tabular Data:** Static, row-and-column files (`.csv`, `.csv.gz`, `.xlsx`, `.parquet`) used for historical datasets, batch uploads, and archival storage.
- **AQDx Streaming Data:** Real-time JSON feeds (NDJSON / JSON Lines) and batch JSON arrays used for APIs and live telemetry.

### Monitoring Metadata

Human- and science-oriented context that does not neatly fit into row-level tabular data—including data stewardship, site characteristics, hardware configuration, calibration and correction procedures, QAPPs, installation photos, and analytical caveats.

In AQDx, Monitoring Metadata is designed to live in a companion YAML **AQDx Metadata File** (linked to AQDx Data via `dataset_id`). This specification is currently in active development for **v3.2** and is not yet required with data submissions.

### Air Toxics Monitoring Database (ATMD)

CDPHE's database for storing, managing, and serving air toxics monitoring data. AQDx is a **data standard**, not a database: CDPHE uses AQDx to harmonize and validate incoming datasets _before_ loading them into ATMD, while any other organization can adopt AQDx with its own database, data lake, or analysis workflow.

---

## Roles & Organizations

### Data Steward

The organization or individual responsible for the oversight, collection, processing, quality control, and distribution of a dataset. The Data Steward is identified on every row via `data_steward_name` and serves as the primary point of contact for questions regarding the data.

---

## Hardware, Instruments & Regulatory Concepts

### Device / Instrument

A physical hardware unit deployed in the field or used in a laboratory to collect air quality or meteorological measurements (identified within a dataset by `device_id`). In AQDx, **device** and **instrument** refer strictly to physical hardware, whereas **sensor** is reserved for the physical sensing or transducer element inside a device (such as an electrochemical cell, optical particle counter, or thermistor) rather than a quality tier.

### Monitor (Regulatory)

In U.S. EPA AQS terminology, a logical measurement stream representing a specific parameter measured at a specific monitoring site (tracked via `reg_monitor_type` in Monitoring Metadata). A single physical **instrument** may generate data for multiple regulatory **monitors** if it measures multiple parameters, or multiple physical instruments may sequentially serve the same logical monitor over time as hardware is swapped for maintenance.

### Indicative Monitor (Non-Regulatory)

The operational tier designated by `instrument_classification = 3` _(formerly labeled Consumer-Grade Monitor)_. Indicative monitors are continuous devices—ranging from commercial fenceline pods to community air monitoring units—that actively measure ambient air without formal regulatory designation (`1`) or research-grade analytical rigor (`2`). Rather than judging data quality by hardware label alone, AQDx evaluates fitness for purpose through explicit `validity_code`, `calibration_code`, and `review_level_code` fields.

### Regulatory Data

Air quality data collected with the specific intent of evaluating compliance against National Ambient Air Quality Standards (NAAQS) or operating under a formal regulatory program (such as SLAMS or NATTS). Regulatory data must meet strict quality assurance requirements, typically using EPA-designated FRM or FEM instruments (`instrument_classification = 1`) and documented with an EPA `method_code`.

---

## Codes, Units & Reference Frames

### Parameter Code

A 5-digit numeric string (`parameter_code`) from the EPA AQS library—or CDPHE's supplemental table—that uniquely identifies the pollutant or meteorological variable being measured (e.g., `44201` for Ozone, `88101` for PM2.5 at Local Conditions). Because leading zeros are significant, `parameter_code` must always be stored as a String, not an Integer.

### Method Code

A 3-digit numeric string (`method_code`) from the EPA AQS library identifying a specific EPA-designated FRM, FEM, or official compendium method (e.g., `170` for a Met One BAM-1020 configuration). For indicative monitors or other devices without a formal EPA method designation, `method_code` is left blank (`null`) and the instrument's physical measurement chain is captured via `measurement_technology_code`.

### Local Conditions (LC) vs. Standard Temperature and Pressure (STP)

Air pollutant mass concentrations (such as µg/m³) depend on air density and therefore vary with temperature and barometric pressure:

- **Local Conditions (LC):** Concentration reported at the actual ambient temperature and pressure at the monitoring site (for example, `unit_code` `105` for µg/m³ at Local Conditions).
- **Standard Temperature and Pressure (STP):** Concentration normalized to standard reference conditions (typically 25 °C and 1 atm in EPA AQS, such as `unit_code` `001`).

Always record the exact reporting basis using the appropriate `unit_code` from the [Unit Codes](../code-lookup-tables/unit-codes.md) table.

### ISO 8601

The international standard for representing dates and times. AQDx enforces a strict profile of the extended format with an explicit numeric UTC offset: `YYYY-MM-DDThh:mm:ssTZD` (with optional fractional seconds up to milliseconds, e.g., `2024-05-23T14:30:00-07:00`). Timestamps always mark the **beginning** of the sampling or averaging period, and the `"Z"` shorthand for UTC is disallowed in favor of `+00:00`.

### WGS84 (`EPSG:4326`)

The **World Geodetic System 1984** geodetic reference frame and geographic coordinate reference system (`EPSG:4326`) used by GPS. AQDx requires `latitude` and `longitude` in WGS84 decimal degrees. For vertical coordinates (`elevation`), AQDx expects orthometric height in meters above **Mean Sea Level (MSL)** rather than raw GPS Height Above Ellipsoid (`HAE`), which differs from MSL by roughly 15–20 meters in Colorado.

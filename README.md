# Air Quality Data Exchange (AQDx) Standard

**A format-agnostic data standard for harmonizing and exchanging air quality and weather data.**

Air monitoring is fundamentally changing. With new measurement technologies emerging, diverse organizations—from state agencies to community groups—are collecting vast amounts of air quality data. The **Air Quality Data Exchange (AQDx)** standard provides a shared specification of 20 field definitions, strict data types, and controlled EPA AQS and CDPHE lookup codes so disparate datasets can be validated, exchanged, and combined reliably.

AQDx is a **data standard**—not a database (such as EPA AQS or CDPHE's Air Toxics Monitoring Database, ATMD) and not an XML transport network (such as the EPA Exchange Network). The same 20 field definitions apply across CSV, Excel, Parquet, and JSON.

## Documentation

The full technical specification and user guides are hosted on GitHub Pages:<br>👉 **[https://cdphe-atops.github.io/aqdx-documentation](https://cdphe-atops.github.io/aqdx-documentation)**

### Quick Links

- **[AQDx v3 Web Validator](https://aqdx-v3-validator.streamlit.app/)** – Browser-based pre-submission checks for AQDx Data files.
- **[Validation Tools](https://cdphe-atops.github.io/aqdx-documentation/standard-format/validation/)** – Polars CLI validator and starter SQL table definition.
- **[Field Dictionary](https://cdphe-atops.github.io/aqdx-documentation/standard-format/field-dictionary/)** – Definitions for all 20 AQDx Data fields (`parameter_code`, `device_id`, `validity_code`, and more).
- **[Core Data Types](https://cdphe-atops.github.io/aqdx-documentation/standard-format/data-types/)** – String, Integer, Decimal, and ISO 8601 conventions.
- **[Tabular Format (CSV, Excel, Parquet)](https://cdphe-atops.github.io/aqdx-documentation/standard-format/tabular-format/)** – Structure for batch and archival AQDx Tabular Data.
- **[JSON & Streaming Format](https://cdphe-atops.github.io/aqdx-documentation/standard-format/json-format/)** – Structure for real-time AQDx Streaming Data.

## Purpose

AQDx solves the "data silo" problem in air quality monitoring by providing:

1. **Standardized Parameter & Method Codes:** Consistent EPA AQS and CDPHE codes for pollutants, units, measurement technologies, and qualifiers (e.g., `44201` for Ozone).
2. **Monitoring Metadata _(In Development for v3.2)_:** Communicate project, siting, hardware, and QA context that does not neatly fit into row-level tables via the companion YAML **AQDx Metadata File** (currently a working concept and not yet required with data submissions).
3. **Data Quality Indicators:** Explicit flags for validity, calibration/correction approach, human review level, detection limits, and event qualifiers.
4. **Format-Agnostic Design:** Consistent field rules across bulk tabular files (CSV, Excel, Parquet) and real-time streams (JSON / NDJSON).
5. **Unified Time Reporting:** Strict ISO 8601 formatting with explicit UTC offsets to eliminate time zone ambiguity.

## 🤝 Contributing

We welcome contributions from the air quality community! Whether you are a data steward, software developer, instrument manufacturer, or researcher, your feedback helps improve the AQDx standard.

### How to Contribute

**Report Issues:**

- Found a typo, ambiguity, or error in the documentation?
- Have a question about how to map a specific parameter or measurement technology?
- 👉 **[Open an Issue](https://github.com/cdphe-atops/aqdx-documentation/issues)** to start the discussion.

---

Developed by the Colorado Department of Public Health and Environment (CDPHE) Air Pollution Control Division with input from the U.S. EPA and community partners.

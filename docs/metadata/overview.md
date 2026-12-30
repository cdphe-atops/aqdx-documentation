# AQDx v3 Monitoring Metadata Reference Guide

<!-- prettier-ignore-start -->
!!! warning "Working Concept — In Development for v3.2"
    The YAML **AQDx Metadata File** (`AQDx_metadata_form_v3.yaml`) and its companion **AQDx Metadata Intake Workbook** (`.xlsx`) are currently working concepts in active development (targeted for **v3.2**) and **are not expected or required with data submissions at this time**.

    Continue populating `dataset_id` on every row of your AQDx Data files so your datasets are ready to link once the v3.2 Monitoring Metadata specification is finalized.
<!-- prettier-ignore-end -->

> **Download:** [AQDx_metadata_form_v3.yaml](../assets/AQDx_metadata_form_v3.yaml) (Working Draft Template)
> _Note: Right-click and choose "Save Link As..." to download the YAML file._

This document details the fields and definitions in the working v3 **AQDx Metadata File** (`.yaml`). In AQDx, **Monitoring Metadata** captures the human- and science-oriented context that does not neatly fit into row-level tabular data—including data stewardship, site characteristics, hardware configuration, calibration and correction procedures, QAPPs, installation photos, and analytical caveats.

To streamline data entry and avoid repetition, Monitoring Metadata is organized so submitters define each monitoring site once, link one or more physical instruments to that site, and nest the individual parameters measured by each instrument beneath it.

_(Note: Once finalized, submitters will be able to enter Monitoring Metadata using either the four-tab **AQDx Metadata Intake Workbook** (`Project_Info`, `Sites`, `Instruments`, `Parameters`) in Excel/Google Sheets or by editing the YAML **AQDx Metadata File** directly in a text editor.)_

## Monitoring Metadata Organization

The YAML structure relies on unique text identifiers to link records cleanly across sections and back to your **AQDx Data** files:

- **Dataset Header, Data Steward & Dataset-Level Quality:** Project-wide identifiers (`dataset_id`, schema versions), steward contact details, and dataset-wide QA/QC practices.
- **Sites (`sites`):** Each physical monitoring location (or mobile/wearable study area) is defined once and identified by a unique `site_name`.
- **Instruments (`instruments`):** Each physical hardware unit is defined once and identified by its `device_id`, linked to a location via a `site_name` that exactly matches an entry in `sites`.
- **Parameters (`instruments[].parameters`):** Nested beneath each instrument entry is a list of the specific pollutants or meteorological variables (`parameter_code`) measured by that device. This allows you to document distinct measurement technologies, detection limits, and calibration/correction procedures for different parameters measured by the _same_ physical hardware package. _(In the four-tab Intake Workbook, these nested entries live on the `Parameters` tab and link back to the `Instruments` tab via `device_id`.)_

## Data Quality Documentation

Data quality information is divided into two levels to reflect real-world monitoring workflows:

1. **Dataset-Level Quality (`dataset_quality`):** Broad procedures that apply to the entire project (e.g., QAPP links, general data review workflows, project-wide automated QC).
2. **Parameter-Level Quality (`instruments[].parameters`):** Specific performance metrics (e.g., detection limits, precision, bias/linearity, accuracy/error, maintenance, and correction methods) that apply uniquely to a specific parameter measured by a specific device.

---

## 1. Dataset Header

These root-level fields define the submission package and link the AQDx Metadata File to the accompanying AQDx Data file.

| Field                     | Type   | Description                                                                                              |
| :------------------------ | :----- | :------------------------------------------------------------------------------------------------------- |
| **dataset_id**            | String | **Required.** Unique identifier for the dataset. Must exactly match `dataset_id` in your AQDx Data file. |
| **aqdx_metadata_version** | String | **Required.** Version of the AQDx Metadata File schema used (e.g., `"3.0"`).                             |
| **aqdx_data_version**     | String | **Required.** Version of the accompanying AQDx Data specification (e.g., `"3.1"`).                       |

## 2. Overview & Data Steward (`data_steward`)

This section provides context about the organization responsible for the dataset.

| Field                      | Type    | Description                                                                                                          |
| :------------------------- | :------ | :------------------------------------------------------------------------------------------------------------------- |
| **data_steward_name**      | String  | **Required.** Max 64 chars. Must exactly match `data_steward_name` in your AQDx Data file.                           |
| **contact_name**           | String  | **Required.** First and last name. Max 64 chars.                                                                     |
| **contact_email**          | String  | **Required.** Contact email address. Max 64 chars.                                                                   |
| **contact_phone**          | String  | _Optional._ Contact phone number.                                                                                    |
| **organization_type**      | Integer | **Required.** `1`-Gov, `2`-NGO, `3`-Community, `4`-Academic, `5`-Industry, `6`-Consulting, `7`-Education, `8`-Other. |
| **organization_name_full** | String  | **Required.** Full organization name (e.g., Colorado Department of Public Health and Environment). Max 128 chars.    |
| **address**                | String  | _Optional._ Physical address of the organization. Max 128 chars.                                                     |
| **last_update_date**       | String  | **Required.** Date the Monitoring Metadata was last modified. Format: `YYYYMMDD`.                                    |
| **is_regulatory_data**     | Integer | **Required.** Is this dataset regulatory? `1` (Yes) or `0` (No).                                                     |
| **data_abstract**          | String  | _Optional._ Brief description of the dataset/project. Max 500 chars.                                                 |

## 3. Dataset-Level Quality (`dataset_quality`)

General quality assurance and quality control procedures applied to the dataset as a whole.

| Field                            | Type    | Description                                                                                                                                                                                                                                                                        |
| :------------------------------- | :------ | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **automated_qc_applied**         | Boolean | **Required.** `true` or `false`. Should align with `validity_code` in the AQDx Data file.                                                                                                                                                                                          |
| **automated_qc_methods**         | String  | _Optional._ Comma-separated options: _bounds check, sticking values, comparison to other signals, low values check, high values check, completeness, comparison to co-located duplicate device or sample, automated bump checks, automated zero checks, other algorithmic checks_. |
| **automated_qc_description**     | String  | _Optional._ Free text summary of automated QC procedures.                                                                                                                                                                                                                          |
| **data_review_undergone**        | Boolean | **Required.** `true` or `false`. Should align with `review_level_code` in the AQDx Data file.                                                                                                                                                                                      |
| **data_review_methods**          | String  | _Optional._ Comma-separated options: _qualitative review, quantitative review, external party reviewing - [add here], based on established methods associated with an official Program - [add name here]_.                                                                         |
| **data_review_description**      | String  | _Optional._ Free text summary of the data review process.                                                                                                                                                                                                                          |
| **official_monitoring_programs** | String  | _Optional._ Associated monitoring program(s), e.g., US EPA NATTS Program.                                                                                                                                                                                                          |
| **other_processing_description** | String  | _Optional._ Any other data processing steps users should be aware of.                                                                                                                                                                                                              |
| **useful_links**                 | String  | _Optional._ Comma-separated URLs (e.g., project webpages, QAPPs, publications, standard operating procedures).                                                                                                                                                                     |

## 4. Sites (`sites`)

Defines the physical locations of the monitoring stations. Provide one entry per site.

### Special Case: Handling Mobile and Wearable Data

AQDx fully supports mobile platforms (e.g., mobile monitoring vans) and wearable devices. Because the precise, time-varying GPS coordinates for mobile measurements are recorded row-by-row in your AQDx Data file, the `sites` entry is used to define the **General Study Area** or the **Mobile Platform** itself.

If your data is mobile or wearable, fill out the `sites` section using these guidelines:

- **site_name:** Name the route, bounding area, or platform (e.g., `"Denver Mobile Van 1"`, `"I-25 Route"`, `"Wearable Subject A"`).
- **latitude / longitude:** Enter the centroid (center point) of your study area, the starting point of your route, or the "home base" of the instrument.
- **surroundings_type:** Choose the code that best represents the overall area, or select `10` (Mixed) if the route covers diverse environments.

_(Note: When you set `monitoring_approach` for an instrument to `4` (Mobile) or `5` (Wearable), data users and ingestion pipelines know to look at the row-level AQDx Data for exact moving coordinates.)_

| Field                            | Type    | Description                                                                                                                                                                 |
| :------------------------------- | :------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **site_name**                    | String  | **Required.** Unique identifier for the location. Max 64 chars.                                                                                                             |
| **latitude** / **longitude**     | Decimal | **Required.** Coordinates in decimal degrees (WGS84).                                                                                                                       |
| **original_gis_datum**           | String  | **Required.** Original source geodetic datum of the coordinates prior to any WGS84 conversion (e.g., `"NAD83"`, or `"WGS84"` if collected natively in WGS84). Max 10 chars. |
| **address**                      | String  | _Optional._ Physical address of the site. Max 128 chars.                                                                                                                    |
| **state_code** / **county_code** | Integer | **Required.** EPA AQS state and county codes.                                                                                                                               |
| **site_owner**                   | String  | **Required.** Person or organization owning the site. Max 128 chars.                                                                                                        |
| **site_photos_url**              | String  | _Optional._ Link to site imagery. Max 200 chars.                                                                                                                            |
| **surroundings_type**            | Integer | **Required.** `1`-Urban, `2`-Rural, `3`-Suburban, `4`-Industrial, `5`-Residential, `6`-Ag, `7`-Natural, `8`-Rec, `9`-Water, `10`-Mixed, `11`-Other.                         |
| **nearby_sources**               | String  | _Optional._ Free text description of nearby pollution sources. Max 200 chars.                                                                                               |
| **reg_aqs_id**                   | Integer | **Required if regulatory.** 9-digit AQS monitoring location code.                                                                                                           |
| **reg_monitoring_scale**         | Integer | **Required if regulatory.** `1`-Micro, `2`-Middle, `3`-Neighborhood, `4`-Urban, `5`-Regional, `6`-National, `7`-Global.                                                     |
| **reg_site_type**                | Integer | **Required if regulatory.** Objective category code.                                                                                                                        |
| **reg_groundcover**              | Integer | **Required if regulatory.** Dominant groundcover code.                                                                                                                      |

## 5. Instruments & Nested Parameters (`instruments`)

Defines each physical device (`instruments`) and, nested beneath each device, the specific chemical or physical parameters it measures (`parameters`). **Provide one `instruments` entry per unique `device_id`, and one nested `parameters` entry for each `parameter_code` measured by that device.**

### Instrument-Level Fields

These fields describe the physical hardware unit and its deployment at a site.

| Field                         | Type    | Description                                                                                                                                                                                                                                        |
| :---------------------------- | :------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **device_id**                 | String  | **Required.** Unique device identifier. Must match `device_id` in your AQDx Data file.                                                                                                                                                             |
| **site_name**                 | String  | **Required.** Foreign key. Must exactly match a `site_name` defined in the `sites` section.                                                                                                                                                        |
| **manufacturer_name**         | String  | **Required.** Manufacturer of the instrument. Max 64 chars.                                                                                                                                                                                        |
| **device_model**              | String  | **Required.** Model name assigned by `manufacturer_name`. Max 64 chars.                                                                                                                                                                            |
| **firmware_version**          | String  | _Optional._ Instrument firmware version. Max 32 chars.                                                                                                                                                                                             |
| **instrument_classification** | Integer | **Required.** Operational tier matching `instrument_classification` in AQDx Data: `1`-Regulatory-Grade Monitor (FRM/FEM), `2`-Research-Grade Analytical Monitor, `3`-Indicative Monitor (Non-Regulatory; formerly labeled Consumer-Grade Monitor). |
| **monitor_start_date**        | String  | **Required.** Date monitoring began at this site. Format: `YYYYMMDD`.                                                                                                                                                                              |
| **probe_height_m**            | Decimal | **Required.** Probe or inlet height above ground in meters.                                                                                                                                                                                        |
| **monitoring_approach**       | Integer | **Required.** `1`-Stationary Cont, `2`-Stationary Integrated, `3`-Intermittent, `4`-Mobile, `5`-Wearable.                                                                                                                                          |
| **monitoring_objective**      | Integer | **Required.** `1`-Ambient, `2`-Near-source, `3`-Fenceline, `4`-Community, `5`-Personal, `6`-Indoor, `7`-Other.                                                                                                                                     |
| **expanded_objective**        | String  | **Required.** Free text expanded monitoring objective. Max 128 chars.                                                                                                                                                                              |
| **airflow_arc_degrees**       | Integer | **Required.** Unrestricted airflow arc around the inlet (`0`–`360` degrees).                                                                                                                                                                       |
| **instrument_photos_url**     | String  | _Optional._ URL to instrument installation photos. Max 200 chars.                                                                                                                                                                                  |
| **dist_obstructions_m**       | Decimal | **Required.** Distance from nearby obstructions not on a roof (meters).                                                                                                                                                                            |
| **dist_roof_obstructions_m**  | Decimal | _Optional._ Distance from obstructions on a roof (meters).                                                                                                                                                                                         |
| **reg_network_affiliation**   | String  | _Optional (Regulatory)._ Network affiliation (e.g., SLAMS, NATTS, NCore). Max 64 chars.                                                                                                                                                            |
| **reg_collecting_agency**     | String  | _Optional (Regulatory)._ Collecting agency name. Max 64 chars.                                                                                                                                                                                     |
| **reg_agency_code**           | Integer | _Optional (Regulatory)._ EPA AQS agency code.                                                                                                                                                                                                      |

### Parameter-Level Fields (`instruments[].parameters`)

Nested under each instrument's `parameters:` list, these fields apply _only_ to a specific parameter measured by that `device_id`.

| Field                                  | Type    | Description                                                                                                                                                                                                                                                                                                                                                     |
| :------------------------------------- | :------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **parameter_code**                     | String  | **Required.** 5-digit EPA AQS or supplemental parameter code. Matches `parameter_code` in AQDx Data.                                                                                                                                                                                                                                                            |
| **measurement_technology_code**        | String  | **Required.** Structured `[Acquisition]-[Conditioning]-[Detection]` code (e.g., `DA-00-SCls`). Matches `measurement_technology_code` in AQDx Data.                                                                                                                                                                                                              |
| **method_code**                        | String  | _Optional._ 3-digit EPA AQS method code for designated regulatory/compendium methods. Matches `method_code` in AQDx Data; leave `null` if non-designated.                                                                                                                                                                                                       |
| **sampling_frequency_sec**             | Decimal | **Required.** Native **sampling interval/period in seconds** (e.g., `60`, `3600`), not frequency in Hz. _(Scheduled for key rename in v3.2.)_                                                                                                                                                                                                                   |
| **residence_time_sec**                 | Decimal | _Optional._ Sample residence time in seconds for reactive parameters.                                                                                                                                                                                                                                                                                           |
| **corrections_applied**                | Boolean | **Required.** `true` or `false`. Should align with `calibration_code` in the AQDx Data file.                                                                                                                                                                                                                                                                    |
| **corrections_methods**                | String  | _Optional._ Comma-separated options: _manual correction, automated correction, global correction model applied, unit/device-specific corrections applied, corrections derived from [frequency] co-locations, published model used [add name/description], corrections based on periodic calibration via standards, correction after re-processing/re-analysis_. |
| **corrections_description**            | String  | _Optional._ Free text describing calibration or correction procedures, including frequency.                                                                                                                                                                                                                                                                     |
| **detection_limit_methods**            | String  | _Optional._ Comma-separated options: _method detection limit, instrument detection limit, determined empirically, taken from manufacturer specifications, method used - [add name/description]_.                                                                                                                                                                |
| **detection_limit_description**        | String  | _Optional._ Free text description of how the detection limit was determined.                                                                                                                                                                                                                                                                                    |
| **precision_quantified**               | Boolean | _Optional._ `true` or `false`.                                                                                                                                                                                                                                                                                                                                  |
| **precision_description**              | String  | _Optional._ Metrics (e.g., standard deviation, CV) and dataset used to quantify precision.                                                                                                                                                                                                                                                                      |
| **bias_linearity_quantified**          | Boolean | _Optional._ `true` or `false`.                                                                                                                                                                                                                                                                                                                                  |
| **bias_linearity_description**         | String  | _Optional._ Metrics (e.g., simple linear regression) and dataset used to quantify bias/linearity.                                                                                                                                                                                                                                                               |
| **accuracy_error_quantified**          | Boolean | _Optional._ `true` or `false`.                                                                                                                                                                                                                                                                                                                                  |
| **accuracy_error_description**         | String  | _Optional._ Metrics (e.g., RMSE) and dataset used to quantify accuracy/error.                                                                                                                                                                                                                                                                                   |
| **maintenance_procedures_description** | String  | _Optional._ Maintenance procedures, frequency, and date last performed for this device/parameter.                                                                                                                                                                                                                                                               |

#### Parameter-Level Regulatory Fields

_Complete these fields inside each `parameters` entry only if `is_regulatory_data` is set to `1`. Otherwise, leave `null` or blank._

| Field                   | Type       | Description                                                     |
| :---------------------- | :--------- | :-------------------------------------------------------------- |
| **reg_monitor_type**    | String/Int | _Optional._ EPA AQS logical monitor type at the site.           |
| **reg_method_type**     | String/Int | _Optional._ EPA AQS method type.                                |
| **reg_analysis_method** | String     | _Optional._ Analytical method used. Max 64 chars.               |
| **reg_analytical_lab**  | String     | _Optional._ Analytical laboratory name. Max 64 chars.           |
| **reg_probe_material**  | String     | _Optional._ Material of the sampling probe/inlet. Max 64 chars. |

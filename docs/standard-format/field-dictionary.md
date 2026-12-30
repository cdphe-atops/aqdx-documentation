---
description: The official AQDx Field Dictionary. Find exact definitions, data types, and formatting rules for time, location, device, and quality control fields.
---

# Field Dictionary

This page defines the standard vocabulary for the AQDx standard. Regardless of whether you are using AQDx Tabular Data (CSV, Excel, Parquet) or AQDx Streaming Data (JSON / NDJSON), these 20 field names and data types serve as the single source of truth.

<!-- prettier-ignore-start -->
!!! tip "Validate Your Files & Starter SQL DDL"
    Check your AQDx Data files in your browser with the **[AQDx v3 Web Validator](https://aqdx-v3-validator.streamlit.app/){ target="\_blank" rel="noopener noreferrer" }**, or visit **[Validation Tools](validation.md)** for the high-performance Polars CLI and starter SQL DDL.
<!-- prettier-ignore-end -->

## 1. Time & Measurement

These fields define _what_ was measured, _when_ it was measured, and _how much_ was found.

| Field Name                                | Data Type                 | Value Required | Description                                                                         |
| :---------------------------------------- | :------------------------ | :------------- | :---------------------------------------------------------------------------------- |
| [**sample_datetime**](#sample_datetime)   | ISO 8601 <br> String (29) | Yes            | The date and time of the measurement (start of the sampling period).                |
| [**parameter_code**](#parameter_code)     | String (5)                | Yes            | The 5-digit AQS code identifying the pollutant or variable.                         |
| [**parameter_value**](#parameter_value)   | Decimal (12,5)            | No             | The actual measured value.                                                          |
| [**unit_code**](#unit_code)               | String (3)                | Yes            | The 3-digit AQS code identifying the unit of measure.                               |
| [**method_code**](#method_code)           | String (3)                | No             | The 3-digit code for the measurement method.                                        |
| [**sample_duration**](#sample_duration)   | Decimal (12,3)            | Yes            | The duration of the sample in seconds.                                              |
| [**aggregation_code**](#aggregation_code) | Integer (1)               | Yes            | Indicates the mathematical or physical method used to represent the data over time. |

<br>

### sample_datetime

**Format:** ISO 8601 String (29) &emsp;&emsp;
**Example:** `2008-10-08T12:00:43-06:00`

The date and time of the data value. It must follow the "Date and time with the offset" ISO 8601 format `YYYY-MM-DDThh:mm:ssTZD`, where `TZD` is the Time Zone Designator (offset from UTC). See also: <https://en.wikipedia.org/wiki/ISO_8601>

- **Precision:** For data reporting faster than 1 Hz (less than one second), report seconds with a decimal (`ss.sss`). The maximum allowed precision is milliseconds, translating to a maximum allowed string length of 29 characters.
- **Timing:** The timestamp always corresponds to the **beginning** of the sampling or averaging window (in contrast to dataloggers that record period-ending timestamps; convert period-ending timestamps to period-beginning before submission).
- **Time Zone:** Must include the numeric offset (e.g., `-06:00` for CST, `+00:00` for UTC). Do not use `"Z"` for UTC.
- See more details in [Data Types & Conventions](/aqdx-documentation/standard-format/data-types/#date-time-sample_datetime).

---

### parameter_code

**Format:** String (5) &emsp;&emsp;
**Example:** `44201` (Ozone)

A 5-digit numerical code that identifies the parameter being measured. These codes are based on the EPA's Air Quality System (AQS) parameter code library.

- **Common Codes:**
  - `44201`: Ozone (O3)
  - `88101`: PM2.5 - Local Conditions
  - `61101`: Wind Speed
- **Note:** Only list one parameter code per data record.
- **Note:** `parameter_code` **cannot be blank**. If a parameter code or `method_code` is missing for your project, please open a [GitHub issue](https://github.com/cdphe-atops/aqdx-documentation/issues) to have a code added.
- [View Parameter Codes](/aqdx-documentation/code-lookup-tables/parameter-codes/)

### parameter_value

**Format:** Decimal (12,5) &emsp;&emsp;
**Example:** `35.5`

The actual data value of the specified parameter.

- **Scale:** Round data to the 5th decimal place if the measured value has more than 5 digits to the right of the decimal point.
- **Formatting:** Do not use commas (e.g., use `1500`, not `1,500`).
- **Can be blank:** Leave the field blank if the measurement could not be taken or is missing.
  - **Zero vs. Null:** Distinct meanings must be preserved:
    - **`0.0`**: A valid measurement indicating zero concentration.
    - **Blank / Null**: The absence of a measurement (e.g., power failure, maintenance, instrument error).
  - **Validation Rules:**
    - If `parameter_value` is blank, `validity_code` must be **9** (Invalid/Missing) for processed data or **0** (Not Validated) for raw data—**except** for valid non-detects, where `parameter_value` may be blank with `validity_code = 1` (Valid) when paired with `ND` (or another approved non-detect/blank-value flag) in `qualifier_codes`.
    - If `parameter_value` is blank for an invalid or missing measurement (`validity_code = 9`), it is recommended to provide a code in `qualifier_codes` (e.g., `AM` for Miscellaneous Void) to explain the missing data.

### unit_code

**Format:** String (3) &emsp;&emsp;
**Example:** `008` (ppb)

A 3-digit code associated with the units of the measurement. These codes are based on the EPA's Air Quality System (AQS) unit code library.

- **Common Codes:**
  - `008`: Parts per billion (ppb)
  - `001`: Micrograms/cubic meter (µg/m³) at 25°C
  - `105`: Micrograms/cubic meter (µg/m³) at Local Conditions
  - `017`: Degrees Centigrade (°C)
- [View Unit Codes](/aqdx-documentation/code-lookup-tables/unit-codes/)

### method_code

**Format:** String (3) &emsp;&emsp;
**Example:** `170` (Met One BAM-1020)

A 3-digit code associated with the reference method used to perform an EPA-designated FRM/FEM or other officially prescribed measurement. These codes are based on the EPA's Air Quality System (AQS) method code library.

- **`Value Required`: No**
  - **Regulatory-Grade Monitors (e.g., FRM/FEM):** **Strongly Recommended.** If the instrument is an EPA Federal Reference Method (FRM), Federal Equivalent Method (FEM), or a Compendium Method, provide the specific 3-digit code defined by the EPA (e.g., `170` for BAM-1020).
  - **Indicative Monitors / Non-Regulatory Devices:** Leave blank. If the device has not been EPA-designated, leave this field empty.
- [View Method Codes](/aqdx-documentation/code-lookup-tables/method-codes/)

### sample_duration

**Format:** Decimal (12,3) &emsp;&emsp;
**Example:** `3600` or `1.500`

The duration of the sampling period or mathematical aggregation window (see [`aggregation_code`](#aggregation_code) below) in seconds.

**General Guidelines**

- **Integers Preferred:** For standard intervals, use whole numbers without decimal padding (e.g., use `3600`, not `3600.000`).
- **Scale:** Fractional seconds are allowed up to milliseconds (3 digits after the decimal point) if high-resolution timing is required.
- **Variable Duration:** If a device's physical sampling duration varies slightly row-to-row (e.g., fluctuating between 90 and 92 seconds), you may use a consistent, approximated nominal duration (e.g., `90`) for the entire dataset to reduce computational burden and make the data easier to query and compare.
- **Instantaneous / Unknown:** Use `0` to explicitly flag a measurement where the duration is near-instantaneous, highly inconsistent (sub-minute), or completely unknown. This may be especially relevant to data coming from an indicative monitor rather than a regulatory or research-grade instrument.

For long-term aggregations (like months or years), **standard generalized timeframes are recommended** to maintain consistency across leap years and varying month lengths, unless the exact physical duration of a specific period is required.

**Common `sample_duration` Values:**

- `0` = Instantaneous / Unknown
- `60` = 1 Minute
- `3600` = 1 Hour
- `86400` = 1 Day (24 Hours)
- `604800` = 1 Week (7 Days)
- `2592000` = 1 Month (Standardized 30-Day Period)
- `31536000` = 1 Year (Standardized 365-Day Period)

### aggregation_code

**Format:** Integer (1) &emsp;&emsp;
**Example:** `1` (Mean)

Indicates the mathematical or physical method used to represent the data over the specified `sample_duration`.

- `0`: **None / Native Resolution.** The data is reported at the instrument's native sampling interval.
- `1`: **Mean (Average).** The mathematical average of measurements over the specified `sample_duration`.
- `2`: **Time-Integrated (Physical).** A single physical sample accumulated over the `sample_duration` (e.g., a 24-hour PM filter or VOC canister).
- `3`: **Maximum.** The highest single value recorded within the `sample_duration`.
- `4`: **Median (50th Percentile).** The middle value of the measurements within the `sample_duration`.
- `5`: **Rolling / Moving Average.** A mathematical average calculated over a moving window (e.g., an 8-hour rolling ozone average). The `sample_datetime` timestamp always denotes the **beginning** of the averaging window (not the period-ending timestamp used by some dataloggers).
- `6`: **Spatial Aggregation.** Data grouped by a geographic boundary rather than strictly by time (e.g., binning mobile data into 50-meter road segments).
  - Document the spatial binning methodology in your Monitoring Metadata.
  - For `sample_duration`, report the total integration time (sum of `sample_duration` values) of all observations included in the spatial bin.
- `7`: **Other.** Any aggregation method not listed above, including specific statistical percentiles (e.g., 90th, 98th). Document the specific method used in your Monitoring Metadata.

## 2. Location

These fields define _where_ the measurement was taken.

| Field Name                  | Data Type     | Value Required | Description                                       |
| :-------------------------- | :------------ | :------------- | :------------------------------------------------ |
| [**latitude**](#latitude)   | Decimal (9,5) | Conditional    | Latitude in WGS84 (`EPSG:4326`) decimal degrees.  |
| [**longitude**](#longitude) | Decimal (9,5) | Conditional    | Longitude in WGS84 (`EPSG:4326`) decimal degrees. |
| [**elevation**](#elevation) | Decimal (8,2) | No             | Elevation of the device in meters above MSL.      |

<br>

### latitude

**Format:** Decimal (9,5) &emsp;&emsp;
**Example:** `39.7392`

Geographic latitude in decimal degrees using the **WGS84** coordinate reference system (`EPSG:4326`).

- **Positive:** North of the Equator (`-90.0` to `90.0`).
- **Negative:** South of the Equator.
- **Scale:** Report up to the 5th decimal place (~1 meter horizontal resolution).
- **No Null Island (`0.0, 0.0`):** Coordinates of `latitude = 0.0` and `longitude = 0.0` are rejected by the AQDx validator as invalid placeholder coordinates. If GPS coordinates are unavailable, leave the fields blank and flag the record with `IG`.
- **Conditional:** `latitude` is required except in the following circumstance:
  - **Mobile Monitoring Exception:** `latitude` may be left blank due to a temporary loss of GPS fix on a mobile platform, provided you include the `IG` (GPS data invalid) code in `qualifier_codes`.

### longitude

**Format:** Decimal (9,5) &emsp;&emsp;
**Example:** `-104.9903`

Geographic longitude in decimal degrees using the **WGS84** coordinate reference system (`EPSG:4326`).

- **Positive:** East of the Prime Meridian (`-180.0` to `180.0`).
- **Negative:** West of the Prime Meridian (e.g., USA).
- **Scale:** Report up to the 5th decimal place.
- **No Null Island (`0.0, 0.0`):** Coordinates of `latitude = 0.0` and `longitude = 0.0` are rejected by the AQDx validator as invalid placeholder coordinates. If GPS coordinates are unavailable, leave the fields blank and flag the record with `IG`.
- **Conditional:** `longitude` is required except in the following circumstance:
  - **Mobile Monitoring Exception:** `longitude` may be left blank due to a temporary loss of GPS fix on a mobile platform, provided you include the `IG` (GPS data invalid) code in `qualifier_codes`.

### elevation

**Format:** Decimal (8,2) &emsp;&emsp;
**Example:** `1609.3`

Elevation of the device in meters above **Mean Sea Level (MSL)**. Can be left blank.

- **MSL vs. Raw GPS (HAE):** Orthometric height above Mean Sea Level (`MSL`) differs from raw GPS height above the WGS84 ellipsoid (`HAE`) by roughly 15–20 meters across Colorado. If a mobile or wearable device reports raw ellipsoidal height (`HAE`) rather than geoid-corrected `MSL`, document that convention in your Monitoring Metadata.

---

## 3. Device & Organization

These fields define _who_ collected the data and _with what_ hardware.

| Field Name                                                      | Data Type    | Value Required | Description                                                       |
| :-------------------------------------------------------------- | :----------- | :------------- | :---------------------------------------------------------------- |
| [**data_steward_name**](#data_steward_name)                     | String (64)  | Yes            | The organization responsible for the data.                        |
| [**device_id**](#device_id)                                     | String (64)  | Yes            | An internal identifier used by the data steward.                  |
| [**measurement_technology_code**](#measurement_technology_code) | String (14)  | Yes            | Categorizes the physical measurement technology of an instrument. |
| [**instrument_classification**](#instrument_classification)     | Integer (1)  | Yes            | Regulatory standing or operational tier of the instrument.        |
| [**dataset_id**](#dataset_id)                                   | String (128) | Yes            | Unique identifier to link AQDx Data to Monitoring Metadata.       |

<br>

### data_steward_name

**Format:** String (64) &emsp;&emsp;
**Example:** `CityOfDenver` or `city_of_denver`

Name of the party responsible for data oversight.

- **Formatting:** Use PascalCase or snake_case to separate words.
- **Forbidden:** Do not use commas, spaces, or periods.

### device_id

**Format:** String (64) &emsp;&emsp;
**Example:** `A123-Unit-01`

An internal identifier used by the data steward to uniquely distinguish this specific physical device within the dataset. Its primary purpose is to link the measurements in the AQDx Data file to the instrument's details in the accompanying AQDx Metadata File.

- **Internal Identification:** This is a localized text field to differentiate hardware units. It is not intended to be a globally searchable, standardized hardware ID.
- **Recommended Convention:** We recommend using a combination of `[device model]-[ID#]-[sensing principle]`. The `ID#` can be an internal project number, a device serial number, or a device MAC address.
  - **Example:** `atmotube_pro_01_ls` (where `"ls"` stands for light scattering)
  - **Example:** `nodeA_macaddress_pms5003`
- **Other Valid Formats:** A simple hardware serial number, MAC address, or custom project ID (e.g., `Monitor_1`) are also acceptable.
- **Allowed Characters:** Spaces and hyphens.
  - **Note on `dataset_id`:** Although spaces are allowed in `device_id`, **`dataset_id` forbids spaces**. If you embed `device_id` inside a semantic `dataset_id`, remove or replace any spaces (e.g., with `-` or `_`).
- **Forbidden:** Do not use commas or periods.

### measurement_technology_code

**Format:** String (14) &emsp;&emsp;
**Examples:** `DA-00-SC`, `ICep-GCca-MS`

A structured, hierarchical code that chronologically categorizes the physical journey of a sample from acquisition to the final signal.

- **Acquisition:** How the sample is acquired (e.g., in-situ, canister, remote sensing).
- **Conditioning:** The most significant physical or chemical treatment step applied to the sample (e.g., gas chromatography, de-humidification, thermal desorption, chemical ionization).
- **Detection:** The actual method of detection (e.g., mass spectrometry, photoionization detector).

**Code Structure:** `[Acquisition]-[Conditioning]-[Detection]`
Each of the three steps requires a 2-character broad uppercase code (`XX`). You can optionally append two lowercase characters (`xx`) to designate a specific hardware subtype (e.g., `ICep` for Integrated Canister, electropolished). The blocks must be separated by hyphens.

**Key Rules:**

- **System Boundary:** The code describes the _end-to-end_ measurement system. For integrated or passive methods, it includes both the field acquisition AND the downstream laboratory analysis. Deep analytical nuances belong in the accompanying Monitoring Metadata (**AQDx Metadata File**).
- **The `"00"` Conditioning Block:** Use `00` for the Conditioning block ONLY if no intentional physical or chemical transformation occurred before the detector. If the system intentionally changes humidity, removes interferents, selects a size fraction, or chemically ionizes the sample, it is _not_ `00`.
- **Conditioning Priority:** If multiple conditioning steps exist, encode the one that most constrains what physically reaches the detector (e.g., a size cut or preconcentration) and document the rest in your Monitoring Metadata.

_Note: You must use approved vocabulary. Please refer to the [**Measurement Technology Code Builder Tool**](/aqdx-documentation/code-lookup-tables/measurement-technology-codes/) in the code lookup tables to find the exact tokens permitted for your setup._

### instrument_classification

**Format:** Integer (1) &emsp;&emsp;
**Example:** `3`

Indicates the objective regulatory standing or operational tier of the instrument generating the data.

**Allowed Values:**

- `1` = **Regulatory-Grade Monitor:** The instrument is operating under a formal, active designation from a recognized environmental authority (e.g., the US EPA) for the specific parameter being reported. This includes FRM/FEM-type instruments operated according to their respective EPA methods as well as sampling taking place under a program such as the NATTS (National Air Toxics Trends Stations) Program, adhering to EPA procedures. _Note: If this code is used, the exact FRM/FEM designation should ideally be recorded in `method_code` when applicable._
- `2` = **Research-Grade Analytical Monitor:** High-fidelity instruments or methods that do not hold a formal regulatory designation but are widely accepted for rigorous scientific study. This includes advanced non-designated continuous analyzers, as well as physical samples collected in the field and transported to a laboratory for discrete analytical analysis (e.g., GC/MS on canisters, XRF on filter tape).
- `3` = **Indicative Monitor (Non-Regulatory):** Continuous indicative devices—ranging from commercial fenceline pods to community air monitoring units—that actively measure ambient air without formal regulatory designation or research-grade analytical rigor. These devices are valuable for screening, spatial mapping, identifying local trends, and supplemental public awareness. Commercial lower-cost fenceline pods should be classified as `3` (not `2`), and their calibration and QC rigor should be communicated through `calibration_code`, `validity_code`, and `review_level_code`.

### dataset_id

**Format:** String (128) &emsp;&emsp;
**Example:** `CDPHE_DowntownStation_20260213` or `123e4567-e89b-12d3-a456-426614174000`

A unique identifier that explicitly links each row of AQDx Data to its corresponding dataset-level **AQDx Metadata File** (targeted for v3.2). This exact string must be present on every row of the data file and must match the `dataset_id` field defined at the top of any accompanying Monitoring Metadata file.

- **Forbidden:** Do not use spaces, commas, or special characters other than hyphens (`-`), underscores (`_`), and periods (`.`).
- **Spaces in `device_id`:** Because `device_id` permits spaces while `dataset_id` forbids them, remove or replace any spaces from `device_id` (e.g., with `-` or `_`) when constructing a semantic `dataset_id`.

To ensure global uniqueness across the AQDx ecosystem without relying on a central registry, data creators must generate this ID using one of the following three approved methods:

- **Method 1: Semantic Namespace (Recommended).** Create a self-documenting, human-readable string by combining your organization's identifier with high-resolution temporal or spatial identifiers.
  - _Formula:_ `[data_steward_name]_[project_or_device_id]_[YYYYMMDD]`
  - _Single Device Example:_ `CleanAirVision_A123-Unit-01_20260213`
    - _Note:_ If you are submitting a dataset with multiple devices, use the project notation below.
  - _Network/Project Example:_ `CDPHE_WinterInversion_20260213`
- **Method 2: UUID v4.** Generate a standard Universally Unique Identifier. This is ideal for automated, programmatic data pipelines.
  - _Tooling:_ Generate these natively in Python (`import uuid; uuid.uuid4()`) or R (`uuid::UUIDgenerate()`).
  - _Web Generator:_ If generating manually, use a standard generator such as <https://www.uuidgenerator.net/version4>.
  - _Example:_ `123e4567-e89b-12d3-a456-426614174000` **(do not reuse this example UUID)**

---

## 4. Quality Control (QC)

These fields describe the level of processing applied to the data. Note that the presence of specific codes does not automatically imply higher data quality—rather, these fields give data users the explicit context needed to evaluate fitness for purpose and interpret the measurements accurately.

| Field Name                                  | Data Type      | Value Required | Description                                                                                         |
| :------------------------------------------ | :------------- | :------------- | :-------------------------------------------------------------------------------------------------- |
| [**validity_code**](#validity_code)         | Integer (1)    | Yes            | The assessed validity of the individual measurement.                                                |
| [**calibration_code**](#calibration_code)   | Integer (1)    | Yes            | Indicates whether the data has been systematically corrected or the instrument has been calibrated. |
| [**review_level_code**](#review_level_code) | Integer (1)    | Yes            | Indicates the level of human review the dataset has undergone.                                      |
| [**detection_limit**](#detection_limit)     | Decimal (12,5) | No             | Detection limit for the method used to measure `parameter_value`.                                   |
| [**qualifier_codes**](#qualifier_codes)     | String (254)   | No             | Space-separated codes explaining why data was flagged or describing specific events.                |

<br>

### validity_code

**Format:** Integer (1) &emsp;&emsp;
**Example:** `1` (Valid)

The assessed validity of the individual measurement. Validation extends beyond simple statistical outlier detection; it evaluates physical limits, hardware faults, "sticking" (unchanging) values, hardware or sensing-element degradation, and data completeness. Validation under this code includes both automated and manual processes.

- `0`: **Validation not performed.** Raw data directly from the device. No QC checks have been applied to verify if a blank value is a true outage or a transmission error.
  - **Note:** Use this code for both non-zero `parameter_value` entries and gaps in raw, real-time streams (`parameter_value` is blank) where no post-processing has occurred.
- `1`: **Valid.** Data passed all QC (quality control) checks and is considered accurate for analysis. For this code, `parameter_value` is expected to contain a value, unless the result is a non-detect (indicated with `ND` or another approved blank-value flag in `qualifier_codes`).
- `3`: **Estimated.** Data is considered valid, but the value was mathematically derived or interpolated rather than directly measured at this exact timestamp.
- `5`: **Suspect.** Data is physically possible but exhibits anomalous behavior (e.g., unexplained spikes, deviation from neighboring devices, or operation during extreme weather). There is insufficient evidence to invalidate it entirely, but it should be used with caution.
  - **Relevant qualifier codes (non-exhaustive):** `EH`, `QP`, `QT`
- `8`: **QA/QC data.** Legitimate measurements taken during quality control procedures, such as zero/span checks, flow audits, or calibration events. While these values are "valid" representations of the instrument's response to a reference standard, they do not represent ambient air quality and **must be excluded** from environmental statistics (e.g., daily averages, AQI calculations).
  - **Relevant qualifier codes (non-exhaustive):** `AT`, `AY`, `AX`
- `9`: **Invalid or Missing.** Data that should not be used for analysis. Includes missing values (e.g., power failures, maintenance gaps, lost data), instrument malfunctions, failed range checks, or data failing completeness criteria (e.g., insufficient uptime for an hourly average). Note: if `parameter_value` is blank in a processed dataset, this code must be used unless the record is a valid non-detect (`validity_code = 1` with `ND` or another approved blank-value flag in `qualifier_codes`).
  - **Relevant qualifier codes (non-exhaustive):** `AL`, `BH`, `EC`
- [View all Qualifier Codes](/aqdx-documentation/code-lookup-tables/qualifier-codes/)

### calibration_code

**Format:** Integer (1) &emsp;&emsp;
**Example:** `2` (Established)

Indicates the approach and documentation of **both physical reference calibrations and post-collection mathematical/model corrections** applied by the Data Steward. For indicative monitors, this tracks adjustments applied to `parameter_value` in addition to any internal processing performed by the device's firmware; for regulatory and research-grade instruments, it tracks conventional calibrations against physical reference standards. Note that this code indicates the _type_ of calibration or correction methodology applied, not its quantitative efficacy—performance metrics belong in your Monitoring Metadata. In addition, "method" here encompasses all procedures associated with calibration through deployment and maintenance, not just the mathematical formula applied.

- `0`: **None / Default.** The data is reported exactly as output by the device using the manufacturer's default factory calibration. No post-collection mathematical adjustments have been made.
- `1`: **Provisional.** The data was mathematically adjusted using a custom, project-specific, or experimental method. While the method may be highly effective for the specific project, it has not been demonstrated to be robust and widely applicable across a range of locations and long-term use. This designation applies to many indicative monitor deployments. If this designation is selected, providing additional details in Monitoring Metadata is highly recommended.
- `2`: **Established.** The data was corrected using a robust, widely applicable methodology. To qualify for this code, the entire method's performance must be quantified across a range of locations as well as long-term use (e.g., more than a year). Given the impact variable temperatures, humidities, and confounding pollutants can have on an indicative monitor's performance, an "Established" method's behavior must be understood across diverse conditions. Furthermore, this method should be explicitly documented in a Quality Assurance Project Plan (QAPP), described in a peer-reviewed scientific publication, or accepted for use by a government environmental agency. Note that under this category, a calibration model for individual devices may rely on local information; if the entire set of procedures (e.g., deployment timeframes, co-location procedures, acceptance criteria for reviewing and applying updated calibration factors) is well-established, this designation is appropriate. If this designation is selected, providing additional details in Monitoring Metadata is required.
- `3`: **Conventional.** The instrument was directly calibrated against a certified physical reference standard or secondary standard (e.g., physically adjusted using National Institute of Standards and Technology (NIST) traceable zero-air and span gas checks). This designation covers most higher-grade research and regulatory instruments calibrated according to official or conventional approaches, as well as laboratory instruments with rigorous calibration and QA applied to physical samples. If this designation is selected, providing additional details in Monitoring Metadata is required.

**Calibration and correction examples for indicative monitors:**

- **Scenario 1:** A community group deploys an indicative monitoring network in their neighborhood. Devices are periodically co-located with regulatory-grade monitors and an academic partner develops device-specific calibration models to improve data quality. Data quality is monitored during deployment and the team plans to document the methods at the conclusion of the study. **[CODE = 1]**
- **Scenario 2:** A community group deploys an indicative monitoring network whose manufacturer maintains predetermined procedures for consistent long-term data quality, including periodic calibration model updates derived from remote or physical co-location, clear acceptance thresholds for updates, and well-characterized performance across a range of locations. **[CODE = 2]**
- **Scenario 3:** A research group calibrates indicative monitors prior to deployment in a controlled chamber and then evaluates their field performance to develop a robust lab-to-field calibration method. **[CODE = 1]**
- **Scenario 4:** A research group tests a new machine-learning correction method that substantially improves data quality, but has not yet been evaluated across multiple locations and seasons. **[CODE = 1]**
- **Scenario 5:** A general correction for a specific monitor model has been tested across many urban and rural locations over one or more years, with well-documented strengths and limitations (for example, the US EPA's extended U.S.-wide correction for PurpleAir monitor data). **[CODE = 2]**

### review_level_code

**Format:** Integer (1) &emsp;&emsp;
**Example:** `1` (Internal Review)

Indicates the level of human review the data has undergone. The levels follow typical review processes, where data collectors first review the data internally and may then seek an external review. The highest level of review is "Certified," which follows EPA requirements and processes for certification and applies only to data collected for compliance with NAAQS using federal reference or equivalent method instruments operated by a Tribal, state, or local air monitoring agency. Providing supporting details on these reviews in Monitoring Metadata is recommended.

- `0`: **Raw.** Direct from device, no human review.
- `1`: **Internal.** Reviewed by the data creator/project team.
- `2`: **External.** Audited by an independent third party.
- `3`: **Certified.** Legally certified for regulatory use (requires FRM/FEM).

### detection_limit

**Format:** Decimal (12,5) &emsp;&emsp;
**Example:** `0.50000`

Lists the detection limit for the measurement, expressed in the same units as `parameter_value` (i.e., the record's `unit_code`). It is recommended that no substitutions or replacements be made with respect to the detection limit (i.e., avoid substituting values below the detection limit with `0.5 * DL`). Instead, share the measurements alongside `detection_limit` so the end user can choose how to handle non-detects for a given analysis.

- Leave this field blank/omitted when a detection limit is unknown or not applicable.
- Document the method used to determine the detection limit in your Monitoring Metadata.

### qualifier_codes

**Format:** String (254) &emsp;&emsp;
**Example:** `IM`

Space-separated codes explaining why data is flagged or describing specific events. These qualifiers use current EPA AQS qualifiers, supplemented by CDPHE codes for additional monitoring scenarios (such as mobile monitoring) in the [Supplemental Codes](/aqdx-documentation/code-lookup-tables/supplemental-codes/) table.

- **Examples:**
  - `IM` (Prescribed Fire)
  - `IJ` (High Winds)
  - `AA AG BG ND` (Multiple qualifier codes on one measurement)
  - Empty cell / `null` (Can be blank)
- [View Qualifier Codes](/aqdx-documentation/code-lookup-tables/qualifier-codes/)

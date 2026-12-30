# JSON & Streaming Data Format

**AQDx Streaming Data** uses JSON (JavaScript Object Notation) for **real-time data transmission**, API responses, and live feeds. Unlike **AQDx Tabular Data**, which is optimized for batch uploads and archival storage, JSON is optimized for machine-to-machine communication.

AQDx supports two common JSON structures:

1. **Newline Delimited JSON (NDJSON / JSON Lines):** A stream of standalone JSON objects separated by newline characters, parsed line-by-line. Ideal for live feeds and large streaming exports.
2. **Batch Array (Standard JSON):** A single RFC 8259 JSON document containing an array of record objects wrapped in brackets (`[...]`). Ideal for API responses or short historical batches.

## General Requirements

To ensure your JSON data can be parsed by AQDx systems, follow these rules:

1. **Field Names:** JSON keys must **exactly match** the field names defined in the [Field Dictionary](field-dictionary.md).
   - _Correct:_ `"device_id": "A1"`
   - _Incorrect:_ `"DeviceID": "A1"` or `"deviceId": "A1"`
2. **Data Types:** Respect the strict [AQDx Data Types](data-types.md) (String vs. Number).
   - **Strings:** Must be wrapped in double quotes (e.g., `"unit_code": "008"`).
   - **Numbers:** Must **not** be wrapped in quotes (e.g., `"parameter_value": 45.2`, `"validity_code": 1`).
3. **Required Fields:** All fields marked **"Value Required : Yes"** in the Field Dictionary must be present (and non-null) in every JSON object. Conditional fields (`latitude`, `longitude`) are also required unless flagged with `IG` in `qualifier_codes`.
4. **File Termination:** All multi-line JSON and NDJSON files must end with a single newline character (`\n`).

## Handling Optional & Missing Values

Unlike CSV files where you must preserve empty cells between commas, JSON allows flexibility for optional fields (such as `elevation` or `method_code`).

If you do not have data for an optional field, you have two valid choices:

1. **Omit the Key (Preferred):** Do not include the field in the JSON object. This reduces payload size.
2. **Send Null:** Include the key with a `null` value.

**Option 1: Key Omitted (Preferred)**

```json
{
  "parameter_code": "44201",
  "parameter_value": 45.2
}
```

**Option 2: Explicit Null**

```json
{
  "parameter_code": "44201",
  "parameter_value": 45.2,
  "method_code": null
}
```

## Structure 1: Newline Delimited JSON (NDJSON / JSON Lines)

For real-time streaming and high-volume feeds, use **Newline Delimited JSON (NDJSON)** (also known as JSON Lines). Each line is a complete, standalone JSON object representing one measurement record—there are no commas between lines and no enclosing array brackets.

Because NDJSON is a stream of individual JSON objects rather than a single monolithic RFC 8259 JSON document, consumers must parse the file **line-by-line** (for example, iterating over lines and calling `json.loads()` on each line rather than passing the entire file to a single `json.load()` call).

**Format:**

```text
{record_1}\n
{record_2}\n
{record_3}\n

```

### Example Stream

```json
{"sample_datetime": "2024-05-23T14:00:00-07:00", "parameter_code": "88101", "parameter_value": 12.5, "unit_code": "105", "method_code": "170", "sample_duration": 3600, "aggregation_code": 1, "latitude": 39.755, "longitude": -105.010, "elevation": 1580.0, "data_steward_name": "CityOfDenver", "device_id": "B2-Station", "measurement_technology_code": "CF-SSvs-BA", "instrument_classification": 1, "dataset_id": "CityOfDenver_B2_20240523", "validity_code": 1, "calibration_code": 2, "review_level_code": 1, "detection_limit": 0.5}
{"sample_datetime": "2024-05-23T15:00:00-07:00", "parameter_code": "88101", "parameter_value": null, "unit_code": "105", "method_code": "170", "sample_duration": 3600, "aggregation_code": 1, "latitude": 39.755, "longitude": -105.010, "elevation": 1580.0, "data_steward_name": "CityOfDenver", "device_id": "B2-Station", "measurement_technology_code": "CF-SSvs-BA", "instrument_classification": 1, "dataset_id": "CityOfDenver_B2_20240523", "validity_code": 9, "calibration_code": 2, "review_level_code": 1, "qualifier_codes": "AM"}

```

## Structure 2: Standard JSON File (Batch Array)

For archival JSON files or REST API responses, wrap the record objects in a standard RFC 8259 JSON array (`[...]`). This example is indented for readability.

### Example File

```json
[
  {
    "sample_datetime": "2024-05-23T14:00:00-07:00",
    "parameter_code": "88101",
    "parameter_value": 12.5,
    "unit_code": "105",
    "method_code": "170",
    "sample_duration": 3600,
    "aggregation_code": 1,
    "latitude": 39.755,
    "longitude": -105.01,
    "elevation": 1580.0,
    "data_steward_name": "CityOfDenver",
    "device_id": "B2-Station",
    "measurement_technology_code": "CF-SSvs-BA",
    "instrument_classification": 1,
    "dataset_id": "CityOfDenver_B2_20240523",
    "validity_code": 1,
    "calibration_code": 2,
    "review_level_code": 1,
    "detection_limit": 0.5
  },
  {
    "sample_datetime": "2024-05-23T15:00:00-07:00",
    "parameter_code": "88101",
    "parameter_value": null,
    "unit_code": "105",
    "method_code": "170",
    "sample_duration": 3600,
    "aggregation_code": 1,
    "latitude": 39.755,
    "longitude": -105.01,
    "elevation": 1580.0,
    "data_steward_name": "CityOfDenver",
    "device_id": "B2-Station",
    "measurement_technology_code": "CF-SSvs-BA",
    "instrument_classification": 1,
    "dataset_id": "CityOfDenver_B2_20240523",
    "validity_code": 9,
    "calibration_code": 2,
    "review_level_code": 1,
    "qualifier_codes": "AM"
  }
]
```

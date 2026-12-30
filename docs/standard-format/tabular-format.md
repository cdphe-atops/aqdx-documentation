# Tabular Data Files (CSV, Excel, Parquet)

**AQDx Tabular Data** is the standard representation for exchanging historical datasets, batch uploads, and archival records. Every record is a row, and every AQDx field is a column.

AQDx supports the following tabular file types:

- **CSV** (`.csv`, `.csv.gz`): Comma-Separated Values (universal plain-text format).
- **Excel** (`.xlsx`): Microsoft Excel Open XML Spreadsheet.
- **Parquet** (`.parquet`): Columnar binary storage format for large datasets.

## General Requirements

Regardless of the file type, all tabular files must adhere to these structural rules:

1. **Header Row:** The first row of the file must contain the field names.
2. **All Columns Required:** You must include **every column** listed in the [Field Dictionary](field-dictionary.md) as a header, even if you do not have data for that field (e.g., `elevation` or `qualifier_codes`). If a column is missing, the file will be rejected.
3. **Exact Naming:** Column headers must **exactly match** the field names defined in the Field Dictionary (e.g., use `device_id`, not `Device ID`).
4. **Column Order:** The exact order of the columns does not matter for machine parsing, provided all 20 required headers are present and spelled correctly. However, for human readability, it is **strongly recommended** to group columns in the order shown in the Field Dictionary.
5. **One Record Per Row:** Each subsequent row represents one unique measurement (a specific parameter, at a specific time, from a specific device).
6. **Location Columns:** You must use separate columns for `latitude` and `longitude`.

## Format-Specific Rules

### 1. CSV Files (`.csv`, `.csv.gz`)

- **Delimiter:** Fields must be separated by a comma (`,`).
- **Encoding:** UTF-8 encoding is required.
- **No Internal Commas (AQDx Character Restriction):** Although standard CSV syntax permits quoted commas, AQDx explicitly forbids commas inside identifier strings such as `data_steward_name`, `device_id`, and `dataset_id` (as well as numeric values) to keep values clean and unambiguous across downstream parsers.
- **Handling Empty Fields:** If an optional field is blank (e.g., `method_code`), keep the comma placeholders.
  - _Correct:_ `...,44201,,45.2,...`
  - _Incorrect:_ `...,44201,45.2,...` (Skipping the column entirely shifts all subsequent data).
- **File Compression:** CSV files may be gzip-compressed (e.g., `*.csv.gz`) to save storage space.

### 2. Excel Files (`.xlsx`)

- **First Sheet Only:** Data must be located on the **first sheet** (Worksheet 1) of the workbook. Data on subsequent sheets will be ignored.
- **No Extra Header Rows:** Do not include title rows, notes, or merged cells above the column headers. Row 1 must be the column headers.
- **Formulas:** Avoid formulas. Values must be stored as raw text or numbers.

### 3. Parquet Files (`.parquet`)

- **Schema & Decimal Preservation:** Ensure column data types in the Parquet schema match the [AQDx Data Types](data-types.md) (for example, store numeric measurements as numeric columns, not Strings). Fixed-point `DECIMAL(p, s)` columns are recommended for exact scale preservation, though IEEE-754 `FLOAT64`/`DOUBLE` columns are also accepted and scale-checked by the Polars validator.
- **Efficiency:** Parquet is recommended for datasets exceeding 1 million rows.

## Example File (`.csv`)

```csv
sample_datetime,parameter_code,parameter_value,unit_code,method_code,sample_duration,aggregation_code,latitude,longitude,elevation,data_steward_name,device_id,measurement_technology_code,instrument_classification,dataset_id,validity_code,calibration_code,review_level_code,detection_limit,qualifier_codes
2024-05-23T14:00:00-07:00,88101,12.50000,105,170,3600,1,39.75500,-105.01000,1580.0,CityOfDenver,B2-Station,CF-SSvs-BA,1,CityOfDenver_B2_20240523,1,2,1,0.50000,
2024-05-23T15:00:00-07:00,88101,,105,170,3600,1,39.75500,-105.01000,1580.0,CityOfDenver,B2-Station,CF-SSvs-BA,1,CityOfDenver_B2_20240523,9,2,1,0.50000,AB
```

| sample_datetime           | parameter_code | parameter_value | unit_code | method_code | sample_duration | aggregation_code | latitude | longitude  | elevation | data_steward_name | device_id  | measurement_technology_code | instrument_classification | dataset_id               | validity_code | calibration_code | review_level_code | detection_limit | qualifier_codes |
| ------------------------- | -------------- | --------------- | --------- | ----------- | --------------- | ---------------- | -------- | ---------- | --------- | ----------------- | ---------- | --------------------------- | ------------------------- | ------------------------ | ------------- | ---------------- | ----------------- | --------------- | --------------- |
| 2024-05-23T14:00:00-07:00 | 88101          | 12.50000        | 105       | 170         | 3600            | 1                | 39.75500 | -105.01000 | 1580.0    | CityOfDenver      | B2-Station | CF-SSvs-BA                  | 1                         | CityOfDenver_B2_20240523 | 1             | 2                | 1                 | 0.50000         |                 |
| 2024-05-23T15:00:00-07:00 | 88101          |                 | 105       | 170         | 3600            | 1                | 39.75500 | -105.01000 | 1580.0    | CityOfDenver      | B2-Station | CF-SSvs-BA                  | 1                         | CityOfDenver_B2_20240523 | 9             | 2                | 1                 | 0.50000         | AB              |

> Note on Missing Data in CSV: Notice how missing or optional values are handled in the example above. For instance, `parameter_value` is blank in the second row (`,,`), and `qualifier_codes` is blank at the end of the first row.

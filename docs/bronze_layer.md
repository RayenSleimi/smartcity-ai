# SmartCity AI · Bronze ingestion

[Databricks notebook](../notebooks/01_bronze_ingestion.ipynb) · [NYC data sources](data_sources.md) · [Download script](../src/ingestion/download_nyc_data.py) · [Local checks](../src/ingestion/validate_data.py)

The Bronze layer loads four NYC mobility datasets into Delta tables in `workspace.smartcity_bronze`. It preserves the original Parquet types, reads CSV fields as strings and records the source filename and ingestion time for each row.

## Validation results

All four tables passed the checks on 16 December 2026. Their row counts matched the local inputs, their storage format was Delta and every row had the expected `_source_file` and a non-null `_ingested_at`.

| Table | Source file | Rows | Columns¹ | Invalid metadata |
|---|---|---:|---:|---:|
| `taxi_trips` | `yellow_tripdata_2025-01.parquet` | 3,475,226 | 22 | 0 |
| `taxi_zones` | `taxi_zone_lookup.csv` | 265 | 6 | 0 |
| `traffic_speeds` | `dot_traffic_speeds_2025-01_sample.csv` | 5,000 | 15 | 0 |
| `road_collisions` | `nyc_crashes_2025-01.csv` | 6,482 | 31 | 0 |

¹ Column counts include the two ingestion fields. These checks cover ingestion integrity. Silver processing handles trip validity, duplicates and analysis-specific filters.

## How to reproduce the load

1. From the repository root, run `python src/ingestion/download_nyc_data.py` followed by `python src/ingestion/validate_data.py` in the project environment.
2. Open the notebook in Databricks and run cell 1 to create the schema and volume if needed.
3. Upload the four files listed above from `data/raw/` to `/Volumes/workspace/smartcity_bronze/smartcity_raw/`.
4. Cell 2 inspects earlier CSV exports ending in `20261123.csv`. It is optional and can be skipped for a fresh setup.
5. Run cells 3–5 in order. Review the four row counts and the quality report. Each table should have status `PASSED`.

## Decisions that affect the analysis

- **Date coverage.** The two earlier traffic and collision exports contained no recognizable January 2025 dates. The loader reads only the four listed files by name, so unrelated files can stay in the volume.
- **Traffic sample.** The downloader selects the first 5,000 January observations in timestamp order. This sample supports pipeline development. It cannot establish citywide patterns for the entire month.
- **Collision records.** CSV fields can contain embedded line breaks. The reader handles quoted multiline records and escaped quotes, preserving the 6,482 records counted by the local CSV validator.
- **Repeat runs.** The downloader skips existing nonempty files. The notebook uses `mode("ignore")` to leave existing tables unchanged. Rerunning the notebook alone will not refresh them. If source data changes, compare the new records and counts before replacing a table. Equal row counts alone do not prove identical contents.

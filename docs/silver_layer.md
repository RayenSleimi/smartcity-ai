# SmartCity AI · Silver cleaning

[Bronze ingestion](bronze_layer.md) · [Silver notebook](../notebooks/02_silver_cleaning.ipynb) · [Data quality report](data_quality_report.md)

The Silver notebook reads the four Delta tables in `workspace.smartcity_bronze` and writes cleaned tables under the same names in `workspace.smartcity_silver`. It keeps each dataset at its original level of detail. This lets analysts count trips, road observations and crashes independently.

## Run the notebook

1. Complete the [Bronze checks](bronze_layer.md). The January 2025 snapshot contains 3,475,226 trips, 265 zones, 5,000 traffic observations and 6,482 crashes.
2. Open the Silver notebook in Databricks. Run cells 1–2 to initialize the schema and check the input columns.
3. Run cells 3–12 in order. Review the saved table checks and the geographic, hourly and borough summaries.
4. Run cell 13. It reads the stored tables and checks both layers' row counts, the Silver Delta format and the presence of `_silver_processed_at` on every Silver row. All four tables should pass for this snapshot.

The notebook uses `mode("ignore")` for existing tables. Running it again can leave earlier data in place. For a new snapshot, choose a fresh target schema or plan a controlled refresh, then update the date filters and expected counts. Matching counts alone cannot establish that two snapshots contain the same rows.

## Cleaning rules

### Taxi trips and zones · Cells 3–6

Each row in `taxi_trips` represents a trip. The notebook requires both timestamps, a January 2025 pickup, a duration of 1–180 minutes, a distance of 0.1–150 miles and both location IDs in the range 1–265. These thresholds define the project's analysis sample. Trips outside those ranges may still represent real journeys.

The notebook checks for exact duplicate source records without using ingestion metadata. It derives trip duration, pickup date, hour and day of week.

Each row in `taxi_zones` represents one location ID. The notebook converts the ID to an integer, trims the location labels and flags IDs 264 and 265 as special zones. It checks that IDs are unique and joins the lookup twice, once for pickup and once for drop-off. Keep the special-zone flag when analyzing trips that need a precise location.

### Traffic speeds · Cells 7–9

Each row in `traffic_speeds` represents a road-link observation. The notebook parses observation times, standardizes the link ID and converts speed and travel time to numeric fields. Accepted speeds range from 0 to 120 mph. Travel time can be missing, but a recorded value must be nonnegative.

The duplicate check uses `road_link_id`, `observation_time`, `speed_mph` and `travel_time_seconds`. The notebook flags zero speeds and groups observations by date and hour. The four hourly groups cover only part of 1 January.

### Road collisions · Cells 10–12

Each row in `road_collisions` represents one crash. The notebook reads the multiline-aware Bronze table directly, keeps collision IDs as strings and checks for blank or duplicate IDs. It restricts crash dates to January 2025, parses the hour and standardizes borough names. Missing or invalid casualty counts remain null so that a missing value cannot be mistaken for zero.

The `is_mappable` flag requires a latitude from 40.4 to 41.1 and a longitude from −74.4 to −73.6. This rectangle provides a coordinate check. It cannot establish which borough contains a crash. Restrict point maps to flagged rows and keep all crashes in overall totals. The borough summary groups blank and null labels under `UNKNOWN`.

## Using the Silver tables

Use the taxi zone lookup separately for pickups and drop-offs. Aggregate trips and crashes to a common time and geographic level before comparing them. A direct join by date or borough would multiply rows and inflate counts. Keep the short traffic sample separate from monthly trends.

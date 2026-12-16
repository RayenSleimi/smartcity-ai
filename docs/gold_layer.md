# SmartCity AI · Gold warehouse

[Databricks notebook](../notebooks/03_gold_warehouse.ipynb) · [Silver inputs](silver_layer.md) · [Validation results](gold_quality_report.md) · [Full-size diagram](../assets/diagrams/gold_warehouse.svg)

The Gold layer organizes NYC mobility data into eight Delta tables in `workspace.smartcity_gold`. Taxi trips, traffic observations and crashes each have their own fact table. They share a calendar and an hourly dimension, so an analyst can compare activity over time without multiplying trip or crash counts.

![Gold warehouse showing three facts, five dimensions and ten relationships](../assets/diagrams/gold_warehouse.svg)

## What one row represents

| Fact | One row represents | Time reference | Geographic reference |
|---|---|---|---|
| `fact_taxi_trips` | One retained taxi trip | Pickup date and hour | Pickup and drop-off zones |
| `fact_traffic` | One road-link observation | Observation date and hour, with the original timestamp retained | Monitored road link |
| `fact_collisions` | One crash identified by `collision_id` | Crash date and hour | Reported borough and coordinates where available |

The model has ten logical one-to-many relationships. The notebook verifies key uniqueness and coverage with PySpark. The diagram describes these checks and does not imply that the database enforces foreign keys.

## Relationships

Each row below represents a join from the key on the left to the foreign key on the right.

| Dimension key | Fact foreign key | Meaning |
|---|---|---|
| `dim_date.date_key` | `fact_taxi_trips.date_key` | Pickup date |
| `dim_time.time_key` | `fact_taxi_trips.time_key` | Pickup hour |
| `dim_zone.zone_key` | `fact_taxi_trips.pickup_zone_key` | Origin |
| `dim_zone.zone_key` | `fact_taxi_trips.dropoff_zone_key` | Destination |
| `dim_date.date_key` | `fact_traffic.date_key` | Observation date |
| `dim_time.time_key` | `fact_traffic.time_key` | Observation hour |
| `dim_road_link.road_link_key` | `fact_traffic.road_link_key` | Road segment |
| `dim_date.date_key` | `fact_collisions.date_key` | Crash date |
| `dim_time.time_key` | `fact_collisions.time_key` | Crash hour |
| `dim_borough.borough_key` | `fact_collisions.borough_key` | Reported crash borough |

## Modeling choices

- **Calendar.** The integer date key uses YYYYMMDD. The calendar covers all of 2025. January is the only month with fact data. Treat later months as outside the sample.
- **Hours.** Keys 0–23 denote clock hours. The notebook labels hours 7–9 and 16–18 as peak windows. These are analysis assumptions. The traffic sample ends before either window starts.
- **Taxi geography.** Use two aliases of the same zone dimension. The example below separates each trip's origin and destination. IDs 264 and 265 remain available for totals and carry the special-zone flag.
- **Roads and boroughs.** A road link keeps its own borough label. Only crashes have a foreign key to `dim_borough`. Comparing all three facts by borough would require a validated mapping for the other two. The borough dimension includes the five NYC boroughs, UNKNOWN (key 0) and EWR (key 6).
- **Measures.** Sum `trip_count`, `observation_count` or `collision_count` within the relevant fact. For cross-fact analysis, aggregate each fact to the same date and hour before joining. A direct join of the raw fact rows on date and hour would inflate totals.

## Example · Busiest taxi routes

This query ranks January routes that have a named pickup and drop-off zone outside the two special IDs. It groups by both keys so that zones with similar names remain separate.

```sql
SELECT
    p.zone_key AS pickup_id,
    p.zone_name AS pickup_zone,
    d.zone_key AS dropoff_id,
    d.zone_name AS dropoff_zone,
    SUM(t.trip_count) AS trips,
    ROUND(AVG(t.duration_minutes), 2) AS mean_minutes
FROM workspace.smartcity_gold.fact_taxi_trips AS t
JOIN workspace.smartcity_gold.dim_zone AS p
  ON t.pickup_zone_key = p.zone_key
JOIN workspace.smartcity_gold.dim_zone AS d
  ON t.dropoff_zone_key = d.zone_key
WHERE t.date_key BETWEEN 20250101 AND 20250131
  AND NOT p.is_special_zone AND NOT d.is_special_zone
  AND p.zone_name IS NOT NULL AND d.zone_name IS NOT NULL
GROUP BY p.zone_key, p.zone_name, d.zone_key, d.zone_name
ORDER BY trips DESC, pickup_id, dropoff_id
LIMIT 10
```

## Reproduce the January snapshot

1. Complete the Silver notebook and confirm its [quality report](data_quality_report.md).
2. Run cell 1 of the Gold notebook to create the schema if needed and check all four Silver row counts.
3. Run cells 2–6 to build and validate the five dimensions.
4. Run cells 7–8 to build the trip fact and compare monetary totals and populated counts with Silver.
5. Run cells 9–10 to build the traffic and collision facts.
6. Run cell 11 to check all saved tables and relationships. Compare the result with the [validation screenshot](../assets/screenshots/step06_gold_quality.png).

**Refresh behavior.** The writes use `mode("ignore")`. A repeat run leaves existing tables in place. To test new data, use a fresh schema consistently throughout the notebook, including the final validation cell. Revisit calendar coverage, source filters and fixed counts. Matching row counts alone cannot confirm identical content.

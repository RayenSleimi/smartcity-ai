# SmartCity AI  /  January 2025

## What a row represents

| Fact | Grain | Rows |
|---|---|---:|
| Taxi | A cleaned trip | 3,356,011 |
| Traffic | A speed observation for a road link at one time | 5,000 |
| Collisions | One reported crash | 6,482 |

Eight underlying Databricks Gold queries feed nine model tables. The drop-off dimension references the pickup query, preserving two independent roles for the same zone lookup. Both tables carry the original 265 keys. A zone label includes the three-digit key because the 265 rows have only 262 distinct names. The model adds a disconnected demand selector and a disconnected metric selector.

## Active relationships

Each dimension filters its fact in one direction. Each lookup key was unique in the uploaded snapshot. The unmatched counts below include null foreign keys.

| Dimension (1) | Fact (*) | Unmatched rows |
|---|---|---:|
| dim_borough[borough_key] | fact_collisions[borough_key] | 0 |
| dim_date[date_key] | fact_collisions[date_key] | 0 |
| dim_date[date_key] | fact_taxi_trips[date_key] | 0 |
| dim_date[date_key] | fact_traffic[date_key] | 0 |
| dim_road_link[road_link_key] | fact_traffic[road_link_key] | 0 |
| dim_time[time_key] | fact_collisions[time_key] | 0 |
| dim_time[time_key] | fact_taxi_trips[time_key] | 0 |
| dim_time[time_key] | fact_traffic[time_key] | 0 |
| dim_pickup_zone[zone_key] | fact_taxi_trips[pickup_zone_key] | 0 |
| dim_dropoff_zone[zone_key] | fact_taxi_trips[dropoff_zone_key] | 0 |

Date and hour filter all three fact tables. Each geographic filter uses its own fact's geography. A crash borough does not imply a taxi pickup or road location. There are no direct joins between facts.

## Interpretation

- The report describes the January 2025 snapshot. The date dimension covers all of 2025. Revisit date grouping and titles before appending other months.
- The recorded amount includes 55,033 negative totals and 259 zero totals. Fares and tips are components. Adding them to the recorded total would double count. A missing passenger count occurs on 476,611 trips and remains unknown.
- Of 6,482 crashes, 6,266 have mappable positions and 1,326 have unknown borough. The two classifications can overlap. A crash with injuries counts once, even if multiple people were injured. No crash rate per vehicle or population is inferred.
- Traffic includes 1,131 zero readings out of 5,000. The mean includes these readings. Moving speed excludes zeros. The first and last hours are partial. No extrapolation to the full day or month is supported.
- Scenario scales signed amounts, miles and trip counts by a uniform percentage. Only the final trip count rounds to whole trips. Rounding may make the sum of rounded groups differ slightly from the rounded total. No demand model was trained.
- Explore uses the average of daily totals for selected days with observations. Weekday totals depend on how many times a weekday occurs. The peak hour is the strongest hour accumulated across the selection. For ties, the earliest date or hour wins.

## Validation

Source checks covered all 10 joins, all three fact counts, both zone roles, selected KPIs and the peak times. The preview images show aggregates from this snapshot. Power BI reads from the original warehouse and can change after refresh.

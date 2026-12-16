# SmartCity AI · Gold validation report

[Warehouse design](gold_layer.md) · [Executed notebook](../notebooks/03_gold_warehouse.ipynb) · [Databricks output](../assets/screenshots/step06_gold_quality.png)

**16 December 2026 · January 2025 snapshot**

All eight Delta tables passed the final Databricks checks. The warehouse contains 783 dimension rows and 3,367,493 fact rows. The fact total combines three different kinds of observations and serves only as a reconciliation count.

## Saved table checks

| Table | Rows | Check | Result |
|---|---:|---|---|
| `dim_date` | 365 | Calendar keys for 2025 | Passed |
| `dim_time` | 24 | Hour keys 0–23, six hours flagged as peak | Passed |
| `dim_zone` | 265 | Unique zone keys including two special zones | Passed |
| `dim_borough` | 7 | Five NYC boroughs plus UNKNOWN and EWR | Passed |
| `dim_road_link` | 122 | No conflicting road-link IDs | Passed |
| `fact_taxi_trips` | 3,356,011 | Pickup date, hour and both zone keys | Passed |
| `fact_traffic` | 5,000 | Observation date, hour and road link | Passed |
| `fact_collisions` | 6,482 | Crash date, hour and borough | Passed |

The final check compared saved row counts with the expected snapshot, verified Delta format and required unique, non-null dimension keys. It then matched each fact against all its dimensions. Every fact row matched all required keys across the ten relationships. A valid key can represent an unknown location.

## Taxi trips

| January measure | Value |
|---|---:|
| Days with pickups | 31 |
| Pickup / drop-off zone IDs in use | 259 / 260 |
| Recorded passengers | 3,733,263 |
| Mean trip distance | 3.20 mi |
| Mean trip duration | 14.74 min |
| Sum of fares | $57,293,536.40 |
| Sum of tips | $10,114,803.13 |
| Sum of recorded trip amounts | $86,257,491.50 |
| Mean trip amount | $25.70 |

Cell 8 compared the sums and non-null counts of fares, tips and total amounts after casting to two decimal places in both layers. All six comparisons matched. This checks aggregates, and does not establish a row-by-row match.

- **Passenger coverage.** 476,611 trips (14.20%) lacked a passenger count. The reported passenger sum covers only trips with supplied counts.
- **Payments.** All trips had a recorded total. The sum includes 55,033 negative totals and 259 zero totals. The reason for the negative values remains unverified. Use the recorded total on its own to avoid double-counting components.

## Traffic

The sample contains 5,000 readings across 122 links from 00:03:03 to 03:23:08 on 1 January. Of these, 1,131 readings (22.62%) recorded zero speed. Zero alone does not identify the cause. Restrict comparisons to this time window and label the first and last hourly buckets as partial. This sample cannot support conclusions about commuter peaks or typical monthly congestion.

## Road safety

The 6,482 distinct crashes involved 3,556 reported injuries and 16 deaths. Every crash has an hour and a valid borough key. Key 0 represents the 1,326 crashes with an unknown borough, so a borough chart should retain that category.

The coordinate rule qualifies 6,266 crashes for the point map. Keep all 6,482 in the overall crash total. Of the other 216 records, 78 lack at least one usable coordinate and 138 fall outside the selected bounds. These groups may overlap with records that lack a borough name.

## Run evidence

![Databricks validation summary showing eight passed tables and ten checked relationships](../assets/screenshots/step06_gold_quality.png)

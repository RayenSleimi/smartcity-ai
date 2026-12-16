# SmartCity AI · Silver data quality report

[Transformation rules](silver_layer.md) · [Databricks notebook](../notebooks/02_silver_cleaning.ipynb) · [Final validation screenshot](../assets/screenshots/step05_silver_quality.png)

**Validation date: 16 December 2026** · **Source period: January 2025**

All four saved Silver tables passed the final checks. The trip filters excluded 119,215 rows. The other three tables retained every Bronze row. The traffic sample covers only the first few hours of 1 January, which limits comparisons with the monthly trip and crash data.

## Row reconciliation

| Table | Bronze rows | Silver rows | Excluded | Retained | Result |
|---|---:|---:|---:|---:|---|
| `taxi_trips` | 3,475,226 | 3,356,011 | 119,215 | 96.57% | Passed |
| `taxi_zones` | 265 | 265 | 0 | 100% | Passed |
| `traffic_speeds` | 5,000 | 5,000 | 0 | 100% | Passed |
| `road_collisions` | 6,482 | 6,482 | 0 | 100% | Passed |

Retention equals Silver rows divided by Bronze rows for each table. Cell 13 checked the expected counts, confirmed Delta storage and found no missing Silver processing timestamps. Earlier cells tested the individual datasets.

## Trips and geographic coverage

- Pickup dates span 1–31 January 2025. Retained trips averaged 14.74 minutes and 3.2 miles.
- The trip rules excluded 3.43% of Bronze records. The exact-duplicate check removed no additional rows.
- The zone lookup contained 265 distinct IDs with no nulls or conflicts. All 3,356,011 retained trips matched both a pickup and a drop-off ID. The lookup includes special IDs 264 and 265, so a successful match does not guarantee a precise geographic location.

## Traffic sample

The 5,000 readings cover 122 road links from 00:03:03 to 03:23:08 on 1 January 2025. The four hourly groups include partial first and last hours. The validation reported zero invalid observations and zero duplicate groups.

| Speed measure | Observed value |
|---|---:|
| Mean | 32.88 mph |
| Median | 42.25 mph |
| Range | 0–68.35 mph |
| Zero-speed readings | 1,131 (22.62%) |

Use the sample to test hourly calculations. A zero reading alone cannot establish congestion. These observations cannot support estimates of typical citywide speeds or month-long trends.

## Road safety

The 6,482 crashes had 6,482 distinct IDs and spanned 1–31 January. The records reported **3,556 people injured and 16 people killed**. Both person-count fields were complete. These figures count people, so a crash with several injuries contributes more than one to the injury total.

| Borough recorded in the data | Crashes |
|---|---:|
| Brooklyn | 1,870 |
| Queens | 1,361 |
| Manhattan | 879 |
| Bronx | 814 |
| Staten Island | 232 |
| Unknown | 1,326 |
| **Total** | **6,482** |

The borough aggregation reconciled to all three totals for crashes, injuries and deaths. The 1,326 crashes with an unknown borough represent 20.46% of all records. Preserve this category when displaying the citywide total. Comparing borough risk would also require a measure of traffic exposure.

### Map coverage

| Coordinate check | Crashes |
|---|---:|
| Within the project bounds | 6,266 |
| Missing at least one usable coordinate | 78 |
| Both coordinates present but outside the bounds | 138 |
| **Total** | **6,482** |

A point map can display 96.67% of the crashes under the project's coordinate rule. The other 216 remain in the safety totals. Borough completeness and coordinate coverage are separate checks, and the two groups may overlap.

## Run evidence

The notebook output below shows the pass status and saved counts for each table. The notebook contains the complete validation logic and the individual quality checks.

![Databricks cell 13 showing all four Silver tables passing validation](../assets/screenshots/step05_silver_quality.png)

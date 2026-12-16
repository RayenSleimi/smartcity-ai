# SmartCity AI · NYC mobility and road safety

[Download the interactive dashboard](https://raw.githubusercontent.com/RayenSleimi/smartcity-ai/main/powerbi/portfolio/SmartCity_AI.html) · [Explore the seven pages](powerbi/README.md) · [View the warehouse model](assets/diagrams/gold_warehouse.svg)

**When do New York City taxi pickups and reported crashes peak?** In January 2025, the busiest pickup hour was **6–7 pm**, with 241,310 trips across the month. The highest crash count occurred **5–6 pm**, with 411 reported crashes. These totals describe two time patterns. Comparing risk would also require a measure of traffic exposure.

[![January 2025 dashboard preview showing taxi trips, recorded amounts, crashes and injuries](powerbi/portfolio/previews/overview.png)](powerbi/README.md)

*Browser companion preview. Save the linked HTML file and open it in Chrome or Edge to explore the fixed January snapshot offline. No account is required. The [Power BI project](powerbi/portfolio/SmartCity_AI.pbip) connects to a Databricks SQL warehouse for refresh.*

## Explore the data

| Question | Where to look | January result |
|---|---|---|
| How much taxi activity was recorded? | [Taxi](powerbi/portfolio/previews/taxi.png) | 3,356,011 cleaned trips and $86,257,491.50 in recorded trip amounts |
| What was the average amount for a JFK to Times Square trip? | [Zones](powerbi/portfolio/previews/zones.png) · Pick up in 132 and drop off in 230 | $87.07 across 5,353 trips |
| How many people were injured or killed? | [Safety](powerbi/portfolio/previews/safety.png) | 3,556 people injured and 16 killed across 6,482 reported crashes |
| What happens if trip demand rises 10%? | [Scenario](powerbi/portfolio/previews/scenario.png) | 3,691,612 simulated trips at a constant average amount per trip |

The scenario scales observed demand by a selected percentage. For a separate estimate based on recent trip counts, see the [one-hour demand forecast](docs/taxi_forecasting.md).

**Traffic coverage is limited.** The [traffic page](powerbi/portfolio/previews/traffic.png) covers 5,000 observations across 122 road links from 00:03 to 03:23 on January 1. These readings cannot support month-wide congestion estimates. Zero-speed readings remain visible for review.

## Forecasting hourly pickups

**Ridge regression reduced mean absolute error by 32.4%** compared with using the same hour one week earlier. Across 168 one-hour forecasts on January 25–31, 2025, the model missed by 403 trips per hour on average. The weekly baseline missed by 596.

[![Hourly taxi pickups, forecasts and errors for January 25–31](assets/charts/step09_hourly_forecast.png)](docs/taxi_forecasting.md)

The [forecast notebook](notebooks/04_taxi_demand_forecasting.ipynb) compares Ridge and Extra Trees on a validation week before testing the selected model on the final week. Each prediction assumes the previous hour’s pickup count has arrived. The result covers a single test week. Longer-term performance remains untested.

[Experiment and limitations](docs/taxi_forecasting.md) · [Hourly counts](data/sample/taxi_hourly_2025_01.csv) · [Test predictions](results/hourly_predictions.csv) · [Test metrics](results/test_metrics.csv)

## From source files to Power BI

The pipeline uses Python, PySpark, SQL and Delta Lake on Databricks. Power BI Desktop reads the Gold layer through a Databricks SQL warehouse.

| Stage | Implementation | Quality checks |
|---|---|---|
| Bronze | [Ingest four source files](notebooks/01_bronze_ingestion.ipynb) | [Source counts and metadata](docs/bronze_layer.md) |
| Silver | [Clean trips and validate geographic keys](notebooks/02_silver_cleaning.ipynb) | [Data quality report](docs/data_quality_report.md) |
| Gold | [Build five dimensions and three fact tables](notebooks/03_gold_warehouse.ipynb) | [Counts, financial reconciliation and key coverage](docs/gold_quality_report.md) |
| Power BI | [Seven report pages](powerbi/README.md) and [85 DAX measures](powerbi/portfolio/measures.md) | [Validation queries](powerbi/portfolio/Checks.dax) |

The [Power BI model](powerbi/portfolio/model.md) uses separate pickup and drop-off roles for one Gold zone lookup. This lets users choose both ends of a trip independently. Three fact tables share date and hour dimensions, with ten active relationships in total. Two disconnected selectors control the scenario and the metric shown on the Explore page.

## Reproduce the report

1. Review the [NYC TLC and NYC Open Data sources](docs/data_sources.md). Use the [download script](src/ingestion/download_nyc_data.py) and [local validation script](src/ingestion/validate_data.py) to prepare the inputs.
2. Follow the [Bronze](docs/bronze_layer.md), [Silver](docs/silver_layer.md) and [Gold](docs/gold_layer.md) guides in order. Compare the results with the [Silver](assets/screenshots/step05_silver_quality.png) and [Gold](assets/screenshots/step06_gold_quality.png) validation screenshots.
3. Follow the [Power BI setup instructions](powerbi/README.md#refresh-the-power-bi-template). Set the two connection parameters in a local copy, authenticate and refresh. Use Ctrl+click on the navigation bar in Desktop.
4. Run the [DAX checks](powerbi/portfolio/Checks.dax) and compare the results with the January snapshot.
5. Import the [forecast notebook](notebooks/04_taxi_demand_forecasting.ipynb) into Databricks and run all cells against the Gold table. For local execution, use Jupyter with the bundled [hourly CSV](data/sample/taxi_hourly_2025_01.csv). See the [experiment guide](docs/taxi_forecasting.md#run-the-experiment) for the reference environment.

## Roadmap

- **Complete** · Databricks ingestion, cleaning, dimensional modeling, seven Power BI pages, a demand scenario simulator and a one-hour taxi demand forecast.
- **Next** · Expand the traffic history for slowdown detection and historical playback.
- **Further validation** · Test taxi forecasts across more months and simulate realistic delays in the arrival of hourly counts.

# SmartCity AI · New York City mobility

[Interactive dashboard](portfolio/SmartCity_AI.html) · [Power BI project](portfolio/SmartCity_AI.pbip) · [Model and relationships](portfolio/model.md) · [DAX catalog](portfolio/measures.md) · [Validation queries](portfolio/Checks.dax)

**January 2025** · Databricks Gold → Power BI Desktop · 7 pages

**Try the dashboard without a login.** Open [SmartCity_AI.html](portfolio/SmartCity_AI.html) on GitHub, choose **Download raw file**, then open the downloaded file in Chrome or Edge. The seven pages use a fixed snapshot of aggregated NYC records stored in the file. Filters and scenarios work offline. In Overview, select the taxi or crash count to explore peak hours.

New York taxi demand peaked at **18:00**, with 241,310 pickups across the month. Reported crashes peaked one hour earlier, with 411 at **17:00**. These are separate counts. The data does not establish a causal relationship between taxi activity and road safety.

![Overview of January 2025 taxi trips, recorded trip amounts and crashes](portfolio/previews/overview.png)

*The images here come from the browser companion using the same January snapshot. Power BI uses native visuals and a weekday ranking where the browser shows an hourly heatmap.*

## Explore the report

| Page preview | What to try |
|---|---|
| [Overview](portfolio/previews/overview.png) | Choose Wednesday. The January snapshot records 556,695 trips and 985 crashes on Wednesdays. |
| [Taxi](portfolio/previews/taxi.png) | Compare mean duration at different pickup hours. Recorded trip amounts include negative entries. |
| [Zones](portfolio/previews/zones.png) | Choose JFK Airport (132) and Times Sq/Theatre District (230). The 5,353 trips averaged $87.07. |
| [Safety](portfolio/previews/safety.png) | Select Brooklyn to review its 1,870 reported crashes. The unknown category preserves crashes with no assigned borough. |
| [Traffic](portfolio/previews/traffic.png) | Compare speed and zero readings by link. The 5,000 observations cover only 00:03–03:23 on January 1. |
| [Scenario](portfolio/previews/scenario.png) | A 10% demand increase gives 3,691,612 trips at constant mean trip amount. This is a sensitivity calculation. |
| [Explore](portfolio/previews/explore.png) | Compare the busiest day for trips (January 25) with the busiest day for crashes (January 17). |

## Model

The eight Gold tables feed three facts and six dimensions. Independent pickup and drop-off lookups share the same source. Two additional disconnected controls select a metric and a demand change. The model contains 57 visible measures and 28 hidden card captions.

```mermaid
flowchart LR
  pickup[Pickup zone] --> taxi[Taxi trips]
  dropoff[Drop-off zone] --> taxi
  date[Date] --> taxi
  date --> crashes[Crashes]
  date --> traffic[Traffic]
  time[Hour] --> taxi
  time --> crashes
  time --> traffic
  borough[Borough] --> crashes
  link[Road link] --> traffic
```

Each arrow represents a single-direction filter from a unique dimension key to the many side. All ten joins matched the source snapshot. See [the relationship key map](portfolio/model.md) for field-level details.

## Refresh the Power BI template

1. Prepare the eight Delta tables in the `workspace.smartcity_gold` schema using the [Gold warehouse guide](../docs/gold_layer.md). You need read access to the tables and a Databricks SQL warehouse.
2. Copy the entire `portfolio` folder outside your Git checkout. Keep the report, semantic model and PBIP file together. Open `SmartCity_AI.pbip` in a recent Windows Power BI Desktop.
3. In Power Query, use **Manage Parameters** to set `ServerHostname` and `WarehouseHttpPath` from the warehouse connection details. Both are blank in this template. Use the server hostname without a URL scheme. Sign in through the Databricks connector.
4. Apply the changes and refresh. Ctrl+click any tab in Desktop to move between pages. Run [Checks.dax](portfolio/Checks.dax) in DAX Query View to compare with the snapshot and inspect unmatched keys.
5. Save the populated PBIX outside the checkout. Keep connection settings and imported data local.

The template contains report definitions only. Its source model was validated against the January extract. Refresh depends on your warehouse and permissions.

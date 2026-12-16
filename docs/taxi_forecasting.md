# SmartCity AI · One-hour taxi demand forecast

[Databricks notebook](../notebooks/04_taxi_demand_forecasting.ipynb) · [Hourly input](../data/sample/taxi_hourly_2025_01.csv) · [All 168 predictions](../results/hourly_predictions.csv)

**Ridge regression reduced the mean absolute error by 32.4%** compared with predicting the same count as one week earlier. On January 25–31, 2025, the model missed by 403 trips per hour on average. The weekly baseline missed by 596.

![Actual hourly pickups compared with Ridge and a weekly baseline, plus hourly errors](../assets/charts/step09_hourly_forecast.png)

## What the model predicts

Each forecast estimates the number of cleaned New York City taxi pickups in the coming hour. Counts are summed across all zones. The input consists of 744 consecutive hourly totals covering 3,356,011 trips. Hour labels follow the Gold pickup date and time keys.

At each prediction time, the model uses the latest completed hour. It also uses daily and weekly lags, changes at the corresponding time on the previous day and week, historical rolling means, calendar cycles and a weekend flag. The notebook checks whether changing the target and later observations leaves the feature vector unchanged at three evaluation boundaries.

## How the test works

| Period | Hours | Use |
|---|---:|---|
| January 1 through January 8 at 00:00 | 169 | History needed to calculate lagged features |
| January 8 at 01:00 through January 17 | 239 | Fit candidate models |
| January 18–24 | 168 | Choose the lower validation MAE |
| January 25–31 | 168 | Evaluate the selected model against simple benchmarks |

Ridge achieved a validation MAE of 360.50 trips per hour. Extra Trees achieved 436.37. Ridge was refit on the first 407 available training and validation examples. Its coefficients and feature scaling then stayed fixed through the test. Observed counts from earlier test hours became available to later predictions as each hour closed.

## Test results

| Method | MAE in trips | RMSE in trips | WAPE |
|---|---:|---:|---:|
| Ridge | 403.11 | 580.23 | 8.44% |
| Same hour last week | 596.29 | 953.53 | 12.48% |
| Previous hour | 853.30 | 1,140.78 | 17.86% |
| Same hour yesterday | 1,030.44 | 1,719.22 | 21.56% |

MAE averages the absolute errors. RMSE gives larger misses more weight. WAPE divides total absolute error by total observed trips. See [validation scores](../results/validation_metrics.csv) and [test scores](../results/test_metrics.csv).

The largest miss occurred at 23:00 on January 26. Ridge predicted about 4,377 pickups and observed demand was 1,963. The weekly benchmark predicted 5,249. The available fields do not explain the drop.

## Run the experiment

In Databricks, import the notebook, select Python compute with access to the Gold trip table, and choose **Run all**. The Spark query returns the 744 hourly counts. Training uses scikit-learn on that small result. No tables are written.

Locally, launch Jupyter from the project root or notebooks directory without a Spark session. The notebook loads the included CSV automatically. The reference run used Python 3.12, pandas 2.2.3, NumPy 2.3.5, scikit-learn 1.8.0 and Matplotlib 3.10.8. The saved scores and chart are reference outputs. Running the notebook leaves the corresponding objects in memory.

## Limits and next steps

This test uses one historical week and assumes each previous hourly count is available immediately. A forecast issued a full week in advance cannot use those intermediate counts. The illustrative February 1 estimate has no observed target in this snapshot. Before making operational claims, repeat the test over additional months and simulate actual reporting delays.

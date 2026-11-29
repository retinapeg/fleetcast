FleetCast forecasts yellow-taxi pickups for the next half hour in Manhattan's busiest taxi zones using public NYC Taxi and Limousine Commission trip records.

## Result

Across 13,440 forecasts for February 15–28, 2025, the boosted-tree model missed by **10.830 pickups per zone per half hour** on average, measured by absolute error. Repeating the previous half hour’s count had a mean absolute error of **14.291** on the same forecasts. It was the most accurate baseline during that test period. [Saved predictions](artifacts/first-run/predictions.csv.gz) · [Benchmark report](artifacts/first-run/REPORT.md)

Reproduce: `uv run python -m fleetcast prepare && uv run python -m fleetcast run --output artifacts/reproduction`

## Run it

With uv installed, run these commands from the clone's root to install the locked dependencies and explore the saved forecasts:

```sh
uv sync --locked
uv run streamlit run app.py
```

To retrain, run the reproduction command above from the same directory. It downloads the public trip files without an API key and writes a new report. Use an empty output directory for each run.

## How it works

DuckDB counts pickups by half hour in the 20 Manhattan zones with the most January pickups. The model uses calendar information and earlier counts from the same zone. February 1–14 validation data selected boosted trees over two simple forecasts: repeat the last half hour or repeat the same slot last week. The model then refit on all pre-test observations and kept its weights fixed through the holdout. [Recorded protocol](artifacts/first-run/metadata.json)

## Limits

The benchmark covers one winter holdout in high-volume zones. It assumes each previous count arrives immediately. Completed trips reveal neither unmet demand nor whether a dispatch decision would shorten waits. I checked the saved errors for this write-up. The full download and training rerun was verified previously on Apple Silicon. [Verification record](docs/TEST_STATUS.md)

## Known issues

A test raises a NumPy timedelta deprecation warning, and the dashboard charts can emit Vega warnings while rendering. [Recorded warnings](docs/TEST_STATUS.md)

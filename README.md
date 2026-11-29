FleetCast forecasts yellow-taxi pickups in 20 Manhattan zones for the next 30 minutes using public NYC trip records.

## Result

On 13,440 held-out forecasts, boosted trees averaged **10.83 pickups of absolute error per zone per half-hour**, compared with **14.29** for repeating the previous half-hour’s count. That is a 24% reduction on the same forecasts. [Saved predictions](artifacts/first-run/predictions.csv.gz) · [Benchmark scores](artifacts/first-run/metrics.json)

Reproduce: `uv run python -m fleetcast prepare && uv run python -m fleetcast run --output artifacts/reproduction`

## Run it

From the clone’s root with uv installed, run these commands to open the dashboard on the saved forecasts:

```sh
uv sync --locked --python 3.12
uv run streamlit run app.py
```

To retrain, run the reproduction command above from the same directory. It downloads the public trip files without an API key and writes a new report to `artifacts/reproduction/REPORT.md`. Use a fresh output directory for each run.

## How it works

DuckDB counts trips in half-hour bins for Manhattan’s busiest zones, selected using January 2025 alone. The trees use the zone, calendar and preceding pickup counts. The first half of February was used to compare the trees with repeating the last count or the same count from last week. After refitting on January and early February, the model weights stayed fixed for February 15–28. Each forecast could use counts observed since the previous forecast. [Evaluation protocol](artifacts/first-run/REPORT.md)

## Limits

The benchmark covers one winter holdout and assumes the previous count arrives immediately. Completed trips leave unmet demand invisible. Other seasons, live reporting delays and effects on passenger waits remain untested. The headline errors were rechecked from saved predictions for this write-up. The full download and training run was last verified on Apple Silicon. [Verification record](docs/TEST_STATUS.md)

## Known issues

The recorded test run passes with a NumPy deprecation warning in a test that adds an integer to a timestamp. [Test status](docs/TEST_STATUS.md)

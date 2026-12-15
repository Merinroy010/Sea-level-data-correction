# Sea Level Data Correction & Gap Filling

A Jupyter notebook that turns a raw, messy tide-gauge record (1-minute pressure-sensor data) into a clean,
gap-free sea-level series. All settings are in one CONFIG cell, so it can be adapted to other stations.

> **No data is included in this repository.** You supply your own file. Data, outputs and credentials are
> excluded by `.gitignore`.

## What it does

Sea level = **tide** (astronomical, predictable) + **residual** (weather, river flow, season).
The tide is predicted inside each gap, and only the small residual is estimated.

| Stage | Steps | Purpose |
|---|---|---|
| **1. Pre-processing** | Load onto a 1-min grid · sensor-dry detection · datum-shift correction · quality control · gap inventory | Clean, consistent series with every bad reading flagged |
| **2. Processing** | UTide harmonic tide model (per year) · residual preparation · accuracy test · gap filling | Separate the tide and use it to fill every gap |
| **3. Post-processing** | Checks · yearly plots · summary · save | Confirm the result and write the outputs |

**Quality control** flags: spikes, flat-lines (stuck sensor), values above a cap, low-tide clipping,
short isolated "islands" of data, sensor-dry readings and manually listed bad periods. Nothing is deleted;
every removed value is flagged.

**Gap filling** chooses a method per gap length (straight line, tide + line, or tide + local median residual)
based on an accuracy test that hides real data, fills it and measures the error.

## Quick start

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab sea_level_data_correction.ipynb
```

1. Put your CSV in `data/input/` (e.g. `data/input/raw_sea_level.csv`).
2. Open the **CONFIG** cell (Cell 2) and set `RAW_PATH`, `TIME_COL`, `VALUE_COL`, `LATITUDE`, and the date range.
3. Replace the example `DATUM_SHIFTS` and `BAD_PERIODS` with ones for your own data (or use `[]`).
4. Run all cells from Cell 1 to Cell 16. The result is written to `output/`.

### Input format

A CSV with a timestamp column and a water-level column in metres:

```
Time (UTC),prs(m)
2012-01-01 00:00:00,0.912
2012-01-01 00:01:00,0.915
...
```

`prs(m)` is the water depth **above the sensor**; values near 0 mean the sensor was dry.

## Output

By default only `output/sea_level_filled_IST.csv` is saved (`Time (IST)`, `prs(m)`).
Turn on more in the `SAVE` dictionary: fill flags, full 1-minute audit file, 10-minute series, gap lists,
accuracy test, yearly summary and yearly PNG plots.

Use only rows where `fill_method == "observed"` (in the audit file) for extremes, flood counts and monthly
means. Filled values do not contain real storm surges.

## Key settings

| Setting | Meaning |
|---|---|
| `CAP_M` | Values above this (m) are removed as suspect |
| `DATUM_SHIFTS` | Periods where the sensor zero level jumped, with offset in m or `"auto"` |
| `DATUM_METHOD` | `"offset"` (recommended) or `"qm"` (quantile mapping) |
| `TIDE_MODE` | `"per_year"` (own tide model per year) or `"reference"` |
| `MEDIUM_GAP_MAX` | Gaps longer than this are marked low-confidence |
| `SAVE` | Which output files to write |
| `MAKE_YEARLY_PLOTS` | Set `False` to skip the slow yearly plots |

## Notes and limitations

- The example `DATUM_SHIFTS`, `BAD_PERIODS` and `REF_PERIOD` are examples and **will be wrong
  for other data**. Check the before/after heatmaps and adjust.
- Filled values are model estimates, not measurements. Long gaps are low confidence.
- Runtime is dominated by the yearly plots on long 1-minute records; use `MAKE_YEARLY_PLOTS = False` for speed.

## Dependencies

[UTide](https://github.com/wesleybowman/UTide) (harmonic analysis), pandas, numpy, matplotlib.



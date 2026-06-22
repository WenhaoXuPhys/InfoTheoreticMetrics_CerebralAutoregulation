# R dependencies

The R scripts in `make_source_data/` reproduce the ordinal-outcome statistics (C-index, odds ratios,
bootstrap CIs) that feed the **PredictionPerformance** figure. They were run with:

- **R 4.6.0** (2026-04-24)
- `data.table`
- `rms`        (ordinal regression, `orm`)
- `survival`   (`concordance` / C-index)

Install:

```r
install.packages(c("data.table", "rms", "survival"))
```

## The R scripts run from the de-identified data in this package

The script lives in `Code/make_source_data/` and reads the **de-identified** per-patient table
`Data/prediction_performance/patient_summary_tvjdx.csv` (integer ID, metric means, GOS, IMPACT
probabilities — no raw demographics). Run it from its own folder; paths resolve relative to the
script (`../../Data`):

```bash
cd Code/make_source_data
Rscript prediction_performance.R   # nested-CV  ->  ../../Data/prediction_performance/*.csv
```

It takes ~1–2 min and (re)writes the aggregate CSVs that `Code/notebooks/PredictionPerformance.ipynb`
plots. The analysis is deterministic (`set.seed(321)`): running it on the shipped de-identified table
reproduces the included aggregates **bit-for-bit** (verified). The aggregates are also shipped, so the
figure can be regenerated without running R.

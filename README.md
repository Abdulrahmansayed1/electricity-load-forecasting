# Electricity Load Forecasting

Next-hour electricity consumption forecasting on the UCI `ElectricityLoadDiagrams20112014` dataset, using lag and rolling features with Ridge, Random Forest and LightGBM, benchmarked against two naive baselines.

Best result on the held-out test period (meter `MT_001`): **Random Forest, RMSE 7.41, MAE 3.58, R² 0.920**. The same pipeline on two other meters gives R² 0.944 and 0.935.

## Data

- UCI Machine Learning Repository, *ElectricityLoadDiagrams20112014* (Trindade). 15-minute readings, 140,256 rows, meters `MT_001`, `MT_002`, `MT_003`, from 2011-01-01 to 2015-01-01.
- Each hour's four 15-minute readings are summed into one hourly value.
- Meters read exactly zero before installation, so each series is trimmed to its first non-zero reading: 26,305 hourly points per meter from 2012-01-01.

## Features

Every feature uses information available **before** the hour being predicted:

- lags of the same meter: 1, 2, 3, 24, 48 and 168 hours
- rolling mean and standard deviation of the previous 24 hours, shifted by 1 so the current hour is not included
- calendar: hour of day, day of week, month, weekend flag

Target: consumption in hour *t*. No future readings appear in the features, and there is no fit-on-all-data step.

## Split

One chronological split, 70% / 15% / 15%, no shuffling:

| Split | Period | Rows |
|---|---|---|
| Train | 2012-01-08 to 2014-02-08 | 18,295 |
| Validation | 2014-02-08 to 2014-07-21 | 3,921 |
| Test | 2014-07-21 to 2015-01-01 | 3,921 |

Hyperparameters are chosen on validation only. The test period is scored once, at the end, after refitting on train + validation.

## Results, meter MT_001

Validation:

| Model | RMSE | MAE | R² |
|---|---|---|---|
| Naive: same hour yesterday | 19.820 | 8.931 | -0.549 |
| Naive: same hour last week | 19.882 | 9.258 | -0.559 |
| Ridge | 10.098 | 5.156 | 0.598 |
| Random Forest | 8.750 | 4.186 | 0.698 |
| LightGBM (tuned) | 8.438 | 3.932 | 0.719 |

Test:

| Model | RMSE | MAE | R² |
|---|---|---|---|
| Naive: same hour yesterday | 13.831 | 5.795 | 0.720 |
| Naive: same hour last week | 19.636 | 9.064 | 0.436 |
| Ridge | 8.393 | 4.164 | 0.897 |
| **Random Forest** | **7.412** | **3.578** | **0.920** |
| LightGBM | 7.494 | 3.633 | 0.918 |

Random Forest wins on the test period; LightGBM was ahead on validation, which is the kind of swap a single split produces. LightGBM was tuned on validation (`learning_rate=0.03`, `num_leaves=63`, `n_estimators=361`, `subsample=0.8`, `colsample_bytree=0.8`) and Random Forest used fixed, untuned settings (`n_estimators=100`, `min_samples_leaf=3`, `max_features=0.5`).

## Two more meters

Same features and pipeline, LightGBM with the hyperparameters tuned on `MT_001`, refit on train + validation:

| Meter | Model | RMSE | MAE | R² |
|---|---|---|---|---|
| MT_002 | LightGBM | 5.658 | 3.464 | 0.944 |
| MT_002 | Naive: last week | 12.242 | 6.502 | 0.736 |
| MT_003 | LightGBM | 0.322 | 0.154 | 0.935 |
| MT_003 | Naive: last week | 0.538 | 0.042 | 0.819 |

## What this shows

The lag and rolling features carry most of the signal: every model beats the naive baselines, and the two tree ensembles land within 0.01 R² of each other. The models also beat "same hour yesterday", which is a strong baseline for load data because it already captures the daily cycle.

## Run it

```bash
pip install pandas numpy scikit-learn matplotlib lightgbm
```

Open the notebook and run all cells. It downloads the UCI zip itself and extracts `LD2011_2014.txt`.

## Files

- `electricity_forecasting_clean.ipynb` — the full pipeline: data download, hourly resampling, feature build, chronological split, models, validation search, final test scores, plots.

## Limits

- One-step-ahead (next hour) forecasts only. A day-ahead forecast is harder and would need different lag features.
- One chronological split gives a single estimate. Rolling-origin evaluation over several time-ordered folds would show stability.
- No weather, holiday or tariff data. Adding temperature is the obvious next step for load.
- Hyperparameters were tuned on `MT_001` and reused unchanged on the other two meters.

## About

Abdulrahman Sayed Khalaf — final-year Computer Science & AI student, Minia National University.

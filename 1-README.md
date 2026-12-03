# Electricity Load Forecasting

Next-hour electricity consumption forecasting for individual clients of the UCI *ElectricityLoadDiagrams20112014* dataset, using lag features and tree models.

## Data
UCI Machine Learning Repository, ElectricityLoadDiagrams20112014 (Trindade). The notebook downloads it automatically.
15-minute readings are summed to hourly values. The leading zero period (meter not yet installed) is removed.

## Method
- Target: consumption in hour *t* for meter `MT_001` (also `MT_002`, `MT_003` as a check).
- Features (all from hours up to *t-1*): lags 1, 2, 3, 24, 48, 168; rolling mean/std of the previous 24 hours (shifted); hour, day of week, month, weekend flag.
- Chronological split 70 / 15 / 15. Test period: 2014-07-21 to 2014-12-31.
- Hyperparameters tuned on the validation set only. Final models refit on train + validation and scored once on test.

## Results (test set, MT_001)

| Model | RMSE | MAE | R2 |
|---|---|---|---|
| Naive: same hour yesterday | 13.83 | 5.80 | 0.720 |
| Naive: same hour last week | 19.64 | 9.06 | 0.436 |
| Ridge | 8.39 | 4.16 | 0.897 |
| Random Forest | 7.41 | 3.58 | 0.920 |
| LightGBM | 7.49 | 3.63 | 0.918 |

Same pipeline on two other meters (LightGBM vs naive last week, no retuning):

| Meter | Model | RMSE | MAE | R2 |
|---|---|---|---|---|
| MT_002 | LightGBM | 5.66 | 3.46 | 0.944 |
| MT_002 | Naive last week | 12.24 | 6.50 | 0.736 |
| MT_003 | LightGBM | 0.32 | 0.15 | 0.935 |
| MT_003 | Naive last week | 0.54 | 0.04 | 0.819 |

On MT_003 the naive baseline has a lower MAE than LightGBM, so the model is not better on every metric for every meter.

## Limits
- One-step-ahead (next hour) forecasts only.
- A single split gives one estimate. Rolling-origin evaluation would show stability.
- No weather or holiday data.

## Run
```
pip install -r requirements.txt
jupyter notebook electricity_forecasting.ipynb
```

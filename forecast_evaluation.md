# Forecast Evaluation

Models from `energy_demand_forecasting.ipynb`. Every figure below comes from `model_evaluation.ipynb`, which fits the same models with the same settings, or from the model summaries printed in `energy_demand_forecasting.ipynb`.

**Method**
- **Test window:** the notebook's 28 days, 2026-10-20 to 2026-11-16.
- **Backtest:** 13 consecutive 28-day windows, 2025-11-18 to 2026-11-16 (364 forecast days). Each model is refit on all data before each window. The last window is the test window. The ARIMA orders are the ones `auto_arima` chose in the notebook, kept the same in every window.
- **Ranking:** by MAPE.
- **Model vs model:** Diebold-Mariano test on squared errors, with HAC standard errors (27 lags). p < 0.05 means one model's errors are reliably smaller. With 27 lags on only 28 days the test isn't reliable on the test window alone, so only backtest p-values are used below.
- **Benchmark:** seasonal naive, which repeats the last 7 days. It's a yardstick only, not a candidate model.

---

## 1. Predicting the Next Value (daily load)

### Best model: time series regression

| | Regression | Holt-Winters | ARIMA | Seasonal naive |
|---|---|---|---|---|
| Test window MAPE | 4.48% | **3.08%** | 3.28% | 4.95% |
| Backtest mean MAPE | **7.35%** | 11.03% | 10.29% | 10.91% |
| Backtest median MAPE | **7.31%** | 7.84% | 7.34% | 12.12% |
| Worst window MAPE | **11.83%** | 29.29% | 23.14% | 23.43% |
| Backtest RMSE | **9,459** | 14,883 | 13,240 | 14,640 |
| Windows won (MAPE) | **6** | 4 | 3 | – |
| Windows beating seasonal naive (RMSE) | **11 / 13** | 6 / 13 | 10 / 13 | – |

**How we know**
- Holt-Winters wins the test window, but a single 28-day window can't separate the models.
- Over the backtest, regression's errors are significantly smaller than:
  - Holt-Winters: p = 0.018
  - ARIMA: p = 0.007
  - seasonal naive: p = 0.001
- ARIMA and Holt-Winters are not significantly different (p = 0.18).
- Neither Holt-Winters nor ARIMA beats seasonal naive over the year (p = 0.87 and p = 0.06).

**Why**
- **Regression:** its month dummies encode the annual cycle, so it stays near the seasonal norm.
- **Holt-Winters and ARIMA:** they carry the last level forward and add a weekly pattern.
  - That works in flat periods. The test window (late Oct to mid Nov) is one, which is why they look good there.
  - It fails when the season turns: Holt-Winters 29.29% in Dec–Jan and 26.37% in Feb–Mar, ARIMA 17.40% and 23.14%.
- **Exception, the first days:** Holt-Winters and ARIMA use yesterday's load and the regression doesn't.
  - Day-1 MAE: Holt-Winters 4,323 MW, ARIMA 4,423 MW, regression 8,924 MW.
  - Days 1–3: ARIMA 6,524 MW, regression 7,525 MW.
  - From days 1–7 on, the regression is better (5,710 MW vs 7,742 and 7,848).
  - Each horizon has only 13 forecasts, one per window, so these splits are rough.

### Can the regression be trusted?

**What holds up**
- **Overall fit:** F-test p < 1e-200, R² 0.637.
- **With autocorrelation-robust (HAC) errors:**
  - month dummies jointly: p < 1e-100
  - weekday dummies jointly: p < 1e-39
  - trend (+9.11 MW/day): p < 0.001
- It significantly beats every alternative over the backtest.

**What doesn't**
- **Autocorrelated residuals:** Durbin-Watson 0.37, lag-1 autocorrelation 0.82, Ljung-Box p < 0.001 at lags 1, 7 and 14. The OLS standard errors for the months and the trend are too small.
- **Some months aren't significant under HAC,** although OLS shows every month at p < 0.01:
  - June: p = 0.07
  - July: p = 0.21
  - August: p = 0.14
- **Non-normal residuals:** Jarque-Bera p < 1e-17.
- **Overconfident interval:** the 95% interval covers only 89.3% of backtest actuals, and it's ±15,800 MW wide.
- **Steps at month boundaries:** the forecast jumps by 6,125 MW from October to November, the gap between the two month coefficients.
- **Blind to current conditions:** it uses no recent load and no weather.

**Verdict**
- It's the best of the three for a 28-day horizon, by a significant margin.
- It's the only model that significantly beats seasonal naive.
- It's still a mediocre predictor: the typical miss is about 7,300 MW (7.35%).
- Its per-coefficient p-values and its interval are overconfident.
- For next-day forecasts, use Holt-Winters or ARIMA.

---

## 2. Predicting the Next Change (day-over-day change in daily load)

### Best model by MAPE: ARIMA(0,0,1)(1,0,1)₇, but statistically tied with the other two

| | Regression | Holt-Winters | ARIMA | Seasonal naive |
|---|---|---|---|---|
| Test window MAPE | 200.0% | 247.4% | **162.4%** | 1,046.8% |
| Test window RMSE | **1,349** | 2,039 | 1,376 | 4,215 |
| Backtest mean MAPE | 276.9% | 252.3% | **221.7%** | 464.4% |
| Backtest median MAPE | 134.2% | 142.7% | **126.5%** | 286.8% |
| Backtest RMSE | 4,752 | 4,830 | **4,730** | 6,437 |
| Backtest MAE | 3,540 | 3,657 | **3,510** | 5,112 |
| Backtest direction correct | 66.5% | **67.3%** | 65.1% | 58.5% |
| Windows won (MAPE) | 1 | 3 | **9** | – |
| Day-1 MAE | 4,166 | 4,500 | **3,213** | 5,564 |

**Why the MAPE values are so large:** MAPE divides each error by the actual change, and on many days load barely changes. A miss of a few thousand MW on such a day counts as hundreds of percent. In the Feb–Mar window every model is above 1,000%. Read MAPE here as a ranking, not as a typical size of miss; for that, use MAE.

**How we know**
- ARIMA has the lowest backtest MAPE, RMSE, MAE and day-1 error, and it wins 9 of the 13 windows by MAPE.
- On squared errors, none of the three is significantly better than another:
  - ARIMA vs regression: p = 0.56
  - ARIMA vs Holt-Winters: p = 0.15
  - regression vs Holt-Winters: p = 0.31
- All three beat seasonal naive (p < 0.001), with a lower RMSE in all 13 windows.

**Why**
- **The weekday pattern dominates:** relative to Monday, the change is 5,258 to 11,601 MW lower on every other day, lowest on Saturday. All three models capture it, so their accuracy converges.
- **Nothing else in the calendar predicts the change:**
  - month dummies jointly: HAC p = 0.14
  - trend: HAC p = 0.90
- **ARIMA's edge on day 1:** it also uses yesterday's error (its MA term, 0.49).

### Can ARIMA be trusted?

**What holds up**
- It beats seasonal naive (p < 0.001).
- **Direction:** correct on 237 of 364 days (65.1%), against 50% for a coin flip (binomial p < 1e-8). That p-value is too small, though: days in the same window come from one forecast, so they aren't independent. Repeating last week's changes already gets 58.5%.
- **Variance explained:** out of sample, 31.8% of the variance in daily change, measured against forecasting zero change.

**What doesn't**
- **The seasonal terms cancel:** ar.S.L7 = 1.000 and ma.S.L7 = −0.999.
  - The model sits on the stationarity boundary, and in effect it treats the weekly pattern as fixed.
  - The covariance matrix is near-singular, so its standard errors and p-values are unreliable.
- **Pattern left in the residuals:** Ljung-Box p = 0.04 at lag 1 and p < 0.001 at lags 7 and 14.
- **Non-normal residuals:** Jarque-Bera p < 0.001.
- **Overconfident interval:** the 95% interval covers 92.9%.
- **Not significantly better than the regression or Holt-Winters.** "Best" here is a ranking, not a proven difference.
- **Most of the change is unexplained:**
  - 68% of the variance in daily change isn't explained.
  - The typical miss is 3,510 MW, against a typical actual change of 4,431 MW.
- **On the test window alone,** its direction accuracy is 60.7% (17 of 28), which is not significant (p = 0.34).

**Verdict**
- **Real but limited skill:** it predicts the weekday shape of the change, not the swings beyond it.
- **The regression is an equally good choice** on squared error: simpler, and no parameter on a boundary.
- **Don't rely on it for any single day's direction:** it's wrong about 1 day in 3.

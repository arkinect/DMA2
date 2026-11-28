# Forecast Evaluation

Models from `energy_demand_forecasting.ipynb`. Every figure below comes from `model_evaluation.ipynb`, which fits the same models with the same settings, or from the model summaries printed in `energy_demand_forecasting.ipynb`.

**Method**
- **Test window:** the notebook's 28 days, 2026-10-20 to 2026-11-16.
- **Backtest:** 13 consecutive 28-day windows, 2025-11-18 to 2026-11-16 (364 forecast days). Each model is refit on all data before each window. The last window is the test window. The ARIMA orders are the notebook's hand-picked ones, kept the same in every window.
- **Ranking:** by MAPE.
- **Model vs model:** Diebold-Mariano test on squared errors, with HAC standard errors (27 lags). p < 0.05 means one model's errors are reliably smaller. With 27 lags on only 28 days the test isn't reliable on the test window alone, so only backtest p-values are used below.
- **Benchmark:** seasonal naive, which repeats the last 7 days. It's a yardstick only, not a candidate model.

---

## 1. Predicting the Next Value (daily load)

### Best model: time series regression

| | Regression | Holt-Winters | ARIMA | Seasonal naive |
|---|---|---|---|---|
| Test window MAPE | 4.48% | 3.08% | **2.26%** | 4.95% |
| Backtest mean MAPE | **7.35%** | 11.03% | 11.10% | 10.91% |
| Backtest median MAPE | **7.31%** | 7.84% | 10.63% | 12.12% |
| Worst window MAPE | **11.83%** | 29.29% | 30.03% | 23.43% |
| Backtest RMSE | **9,459** | 14,883 | 14,838 | 14,640 |
| Windows won (MAPE) | **8** | 1 | 4 | – |
| Windows beating seasonal naive (RMSE) | **11 / 13** | 6 / 13 | 8 / 13 | – |

**How we know**
- ARIMA wins the test window, but a single 28-day window can't separate the models.
- Over the backtest, regression's errors are significantly smaller than:
  - Holt-Winters: p = 0.018
  - ARIMA: p = 0.012
  - seasonal naive: p = 0.001
- ARIMA and Holt-Winters are not significantly different (p = 0.93).
- Neither Holt-Winters nor ARIMA beats seasonal naive over the year (p = 0.87 and p = 0.90).

**Why**
- **Regression:** its month dummies encode the annual cycle, so it stays near the seasonal norm.
- **Holt-Winters and ARIMA:** they carry the last level forward and add a weekly pattern.
  - That works in flat periods. The test window (late Oct to mid Nov) is one, which is why they look good there.
  - It fails when the season turns: Holt-Winters 29.29% in Dec–Jan and 26.37% in Feb–Mar, ARIMA 30.03% and 22.39%.
- **Exception, the first days:** Holt-Winters and ARIMA use yesterday's load and the regression doesn't.
  - Day-1 MAE: ARIMA 3,674 MW, Holt-Winters 4,323 MW, regression 8,924 MW.
  - Days 1–3: ARIMA 6,642 MW, regression 7,525 MW.
  - From days 1–7 on, the regression is better (5,710 MW vs 7,848 and 8,002).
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

### Best model by MAPE: ARIMA(1,0,1)(0,1,1)₇, but statistically tied with the other two

| | Regression | Holt-Winters | ARIMA | Seasonal naive |
|---|---|---|---|---|
| Test window MAPE | 200.0% | 247.4% | **160.6%** | 1,046.8% |
| Test window RMSE | **1,349** | 2,039 | 1,386 | 4,215 |
| Backtest mean MAPE | 276.9% | 252.3% | **231.9%** | 464.4% |
| Backtest median MAPE | 134.2% | 142.7% | **126.0%** | 286.8% |
| Backtest RMSE | 4,752 | 4,830 | **4,725** | 6,437 |
| Backtest MAE | 3,540 | 3,657 | **3,510** | 5,112 |
| Backtest direction correct | 66.5% | **67.3%** | 65.7% | 58.5% |
| Windows won (MAPE) | 2 | 3 | **8** | – |
| Day-1 MAE | 4,166 | 4,500 | **3,180** | 5,564 |

**Why the MAPE values are so large:** MAPE divides each error by the actual change, and on many days load barely changes. A miss of a few thousand MW on such a day counts as hundreds of percent. In the Feb–Mar window every model is above 1,000%. Read MAPE here as a ranking, not as a typical size of miss; for that, use MAE.

**How we know**
- ARIMA has the lowest backtest MAPE, RMSE, MAE and day-1 error, and it wins 8 of the 13 windows by MAPE.
- On squared errors, none of the three is significantly better than another:
  - ARIMA vs regression: p = 0.26
  - ARIMA vs Holt-Winters: p = 0.14
  - regression vs Holt-Winters: p = 0.31
- All three beat seasonal naive (p < 0.001), with a lower RMSE in all 13 windows.

**Why**
- **The weekday pattern dominates:** relative to Monday, the change is 5,258 to 11,601 MW lower on every other day, lowest on Saturday. All three models capture it, so their accuracy converges.
- **Nothing else in the calendar predicts the change:**
  - month dummies jointly: HAC p = 0.14
  - trend: HAC p = 0.90
- **ARIMA's edge on day 1:** it also uses yesterday's change and error (its AR and MA terms, −0.19 and 0.63).

### Can ARIMA be trusted?

**What holds up**
- It beats seasonal naive (p < 0.001).
- **Direction:** correct on 239 of 364 days (65.7%), against 50% for a coin flip (binomial p < 1e-8). That p-value is too small, though: days in the same window come from one forecast, so they aren't independent. Repeating last week's changes already gets 58.5%.
- **Variance explained:** out of sample, 32.0% of the variance in daily change, measured against forecasting zero change.

**What doesn't**
- **The seasonal MA is at its limit:** ma.S.L7 = −1.000.
  - It cancels the seasonal difference, so in effect the model treats the weekly pattern as fixed.
  - The covariance matrix is near-singular, so its standard errors and p-values are unreliable.
- **Pattern left in the residuals:** Ljung-Box finds nothing at lag 1, but p < 0.001 at lags 7 and 14.
- **Non-normal residuals:** Jarque-Bera p < 0.001.
- **Overconfident interval:** the 95% interval covers 91.2%.
- **Not significantly better than the regression or Holt-Winters.** "Best" here is a ranking, not a proven difference.
- **Most of the change is unexplained:**
  - 68% of the variance in daily change isn't explained.
  - The typical miss is 3,510 MW, against a typical actual change of 4,431 MW.
- **On the test window alone,** its direction accuracy is 64.3% (18 of 28), which is not significant (p = 0.18).

**Verdict**
- **Real but limited skill:** it predicts the weekday shape of the change, not the swings beyond it.
- **The regression is an equally good choice** on squared error: simpler, and no parameter on a boundary.
- **Don't rely on it for any single day's direction:** it's wrong about 1 day in 3.

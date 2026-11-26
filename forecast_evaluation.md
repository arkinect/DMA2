# Forecast Evaluation

Models from `energy_demand_forecasting.ipynb`. Every figure below comes from `model_evaluation.ipynb`, which uses the same models and settings.

**Method**
- **Test window:** the notebook's 28 days, 2026-10-20 to 2026-11-16.
- **Backtest:** 13 consecutive 28-day windows, 2025-11-18 to 2026-11-16 (364 forecast days). Each model is refit on all data before each window. The last window is the test window.
- **Model vs model:** Diebold-Mariano test on squared errors, with HAC standard errors (27 lags). p < 0.05 means one model's errors are reliably smaller.
- **Benchmark:** seasonal naive, which repeats the last 7 days. It's a yardstick only, not a candidate model.

---

## 1. Predicting the Next Value (daily load)

### Best model: time series regression

| | Regression | Holt-Winters | ARIMA | Seasonal naive |
|---|---|---|---|---|
| Test window MAPE | 4.48% | 2.43% | **2.26%** | 4.95% |
| Backtest mean MAPE | **7.35%** | 10.29% | 11.10% | 10.91% |
| Backtest RMSE | **9,459** | 14,038 | 14,838 | 14,640 |
| Worst window MAPE | **11.83%** | 25.92% | 30.03% | 23.43% |
| Windows beating seasonal naive | **11 / 13** | 7 / 13 | 8 / 13 | – |

**How we know**
- ARIMA wins the test window, but not significantly:
  - vs regression: p = 0.18
  - vs Holt-Winters: p = 0.76
  - 28 days is too few to separate the models.
- Over the backtest, regression's errors are significantly smaller than:
  - Holt-Winters: p = 0.020
  - ARIMA: p = 0.012
  - seasonal naive: p = 0.001
- Holt-Winters and ARIMA do not beat seasonal naive over the year (p = 0.63 and p = 0.90).

**Why**
- **Regression:** its month dummies encode the annual cycle (±20,000 MW), so it stays near the seasonal norm.
- **Holt-Winters and ARIMA:** they carry the last level forward and add a weekly pattern.
  - That works in flat periods. The test window (late Oct to mid Nov) is one, which is why they look good there.
  - It fails when the season turns: 26–30% MAPE in Dec–Jan and 22–25% in Feb–Mar.
- **Exception, the first 1–3 days:** ARIMA is better because it uses yesterday's load and the regression doesn't.
  - Day-1 MAE: ARIMA 3,674 MW vs regression 8,924 MW.
  - Over the full 28 days, regression is better.

### Can the regression be trusted?

**What holds up**
- **Overall fit:** F-test p < 1e-200, R² 0.637.
- **With autocorrelation-robust (HAC) errors:**
  - month dummies jointly: p < 1e-100
  - weekday dummies jointly: p < 1e-39
  - trend (+9.1 MW/day): p < 0.001
- It significantly beats every alternative over the backtest.

**What doesn't**
- **Autocorrelated residuals:** Durbin-Watson 0.37, lag-1 autocorrelation 0.82, Ljung-Box p < 0.001 at lags 1, 7 and 14. The OLS standard errors are too small.
- **Some terms aren't significant under HAC,** although OLS shows every month at p < 0.01:
  - June: p = 0.07
  - July: p = 0.21
  - August: p = 0.14
  - Tuesday to Friday vs Monday: p = 0.02 to 0.84
- **Non-normal residuals:** Jarque-Bera p < 1e-17.
- **Overconfident interval:** the 95% interval covers only 89.3% of backtest actuals, and it's ±15,800 MW wide.
- **Steps at month boundaries:** the forecast jumps when the month changes (+6,100 MW on 2026-11-01). Actual load doesn't.
- **Blind to current conditions:** it uses no recent load and no weather.

**Verdict**
- It's the best of the three for a 28-day horizon, by a significant margin.
- It's the only model that reliably beats seasonal naive.
- It's still a mediocre predictor: the typical miss is about 7,300 MW (7.35%).
- Its per-coefficient p-values and its interval are overconfident.
- For next-day forecasts, use ARIMA.

---

## 2. Predicting the Next Change (day-over-day change in daily load)

### Best model: ARIMA(1,0,1)(0,1,1)₇, but only narrowly, and statistically tied with the regression

| | Regression | Holt-Winters | ARIMA | Seasonal naive |
|---|---|---|---|---|
| Test window RMSE | **1,349** | 1,811 | 1,386 | 4,215 |
| Test window direction correct | 67.9% | **75.0%** | 64.3% | 46.4% |
| Backtest RMSE | 4,752 | 4,808 | **4,725** | 6,437 |
| Backtest MAE | 3,540 | 3,620 | **3,510** | 5,112 |
| Backtest direction correct | 66.5% | **66.8%** | 65.7% | 58.5% |
| Windows won (RMSE) | 4 | 5 | 4 | – |
| Day-1 MAE | 4,166 | 4,405 | **3,180** | 5,564 |

**How we know**
- ARIMA has the lowest backtest RMSE, MAE and day-1 error.
- Over the backtest, none of the three is significantly better than another:
  - ARIMA vs regression: p = 0.26
  - ARIMA vs Holt-Winters: p = 0.16
  - regression vs Holt-Winters: p = 0.39
- On the test window:
  - ARIMA and regression both beat Holt-Winters (p < 0.001).
  - They don't beat each other (p = 0.55).
- All three beat seasonal naive in all 13 windows (p < 0.001).

**Why**
- **The weekday pattern dominates:** Monday is +6,300 MW and Saturday −5,200 MW. All three models capture it, so their accuracy converges.
- **Nothing else in the calendar predicts the change:**
  - month dummies jointly: HAC p = 0.14
  - trend: p = 0.90
- **ARIMA's edge on day 1:** it also uses yesterday's error (its AR and MA terms are significant).

### Can ARIMA be trusted?

**What holds up**
- **Coefficients,** all p < 0.001:
  - ar.L1 = −0.19
  - ma.L1 = 0.63
  - ma.S.L7 = −1.00
- It beats seasonal naive (p < 0.001).
- **Direction:** correct 65.7% of the time, against 50% for a coin flip (binomial p < 1e-8).
- **Variance explained:** out of sample, 32% of the variance in daily change, measured against forecasting zero change.

**What doesn't**
- **ma.S.L7 = −1.000 is on the invertibility boundary.**
  - In effect, the model treats the weekly pattern as fixed.
  - Its standard errors and p-values are unreliable.
- **Weekly structure is left in the residuals:**
  - lag 1 is clean: Ljung-Box p = 0.62
  - lags 7 and 14 are not: p < 1e-6
- **Non-normal residuals:** Jarque-Bera p < 1e-11.
- **Overconfident interval:** the 95% interval covers 91.2%.
- **Not significantly better than the regression or Holt-Winters.** "Best" here is a ranking, not a proven difference.
- **Most of the change is unexplained:**
  - 68% of the variance in daily change isn't explained.
  - The typical miss is 3,510 MW, against a typical actual change of 4,431 MW.
- **Direction skill is mostly the weekday pattern:** repeating last week's changes already gets 58.5%.
- **On the test window alone,** its 64.3% direction accuracy is not significant (p = 0.18).

**Verdict**
- **Real but limited skill:** it predicts the weekday shape of the change, not the weather-driven part.
- **The regression is an equally good choice:** same accuracy, simpler, and no parameter on a boundary.
- **Don't rely on it for any single day's direction:** it's wrong about 1 day in 3.

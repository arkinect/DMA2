# PJM Load Forecasting: Notes

Companion to `energy_demand_forecasting.ipynb`. The notebook holds only code and section titles. This file explains each step and adds an analysis of how the models perform.

**Data:** hourly metered load for the PJM RTO, 2023-11-18 to 2026-11-16, from PJM Data Miner 2 (`data/PJM_RTO_load_actual_hourly.csv`).

---

## 1. Walkthrough

### Data

- Imports pandas and numpy for data handling, matplotlib for plots, and statsmodels for the decomposition, regression, Holt-Winters, ARIMA and the ACF/PACF plots.
- Loads 26,280 hourly rows with four columns:
  - `hour_beginning_ept`: local Eastern time, which shifts with daylight saving
  - `hour_beginning_utc`: UTC time, which never shifts
  - `actual_load_mw`: the demand, in megawatts
  - `is_verified`: a true/false flag

### Checks

| Check | Result | What it means |
|---|---|---|
| Missing values | 0 in every column | Nothing to fill in |
| Summary | Load ranges from 61,788 to 162,133 MW, mean 93,906 | The values are realistic: overnight lows in mild weather, summer and winter peaks |
| Duplicates | 3 repeated EPT hours, 0 repeated UTC hours | Each fall-back day repeats the 01:00 hour in local time. These are real hours, not errors |
| Gaps | Every UTC step is exactly 1 hour | No hours are missing |
| Hours per day | 1,089 days have 24 hours, 3 have 23, 3 have 25 | 23-hour days are spring-forward days (March), 25-hour days are fall-back days (November) |
| `is_verified` | `False` on every row | The column carries no information |

The data is almost clean. The only things to deal with are the useless flag and the daylight saving days.

### Cleaning

- Drops `is_verified`.
- **Daily average:** averages the load over each EPT day to get `demand_ts`, 1,095 daily values with no missing days. Using the mean instead of the sum means a 23-hour or 25-hour day still gives a value in MW that compares fairly with other days.
- **Plot:** shows the hourly series (using UTC times) above the daily series.

### Moving Averages

- **SMA:** 7-day and 30-day simple rolling averages. The 7-day average removes the weekday/weekend swing. The 30-day average shows the yearly shape, with two peaks a year: summer (air conditioning) and winter (heating). Spring and autumn are low.
- **EMA:** 7-day and 30-day exponential moving averages, which weight recent days more heavily.
- **SMA vs EMA:** the EMA responds to changes sooner. The SMA lags by about half its window, roughly 15 days for the 30-day average.

### Decomposition

Splits the series into a trend, a repeating seasonal pattern and leftover noise, adding them together (additive model).

- **Weekly (period 7):** the effect of each day of the week compared with an average day:

  | Mon | Tue | Wed | Thu | Fri | Sat | Sun |
  |---|---|---|---|---|---|---|
  | +1,265 | +2,351 | +2,421 | +2,314 | +978 | −4,270 | −5,059 |

  From the busiest weekday to Sunday is a swing of about 7,500 MW.
- **Annual (period 365):** the yearly pattern is much larger, about ±20,000 MW. It peaks in July and January and is lowest in April/May and October. The 365-day trend rises from about 90,600 MW in mid-2024 to about 97,300 MW in mid-2026 (about 7%), which is consistent with load growth in PJM.
- **Components:** a table of every component by day. The 365-day trend is blank for the first and last half-year because a centered 365-day average can't be computed near the ends of the series.

These two cycles are why Holt-Winters and ARIMA use a 7-day season, and why the regression uses month and day-of-week dummy variables.

### Train/Test Split

- **Training set:** 2023-11-18 to 2026-10-19 (1,067 days).
- **Test set:** 2026-10-20 to 2026-11-16, the last 28 days (4 full weeks).
- **Error metrics,** where error = actual − forecast:
  - **ME:** average error. It shows bias: a negative ME means the model forecast too high.
  - **MAE:** average size of the error.
  - **RMSE:** like MAE, but larger errors count more.
  - **MAPE:** average error as a percentage of the actual load.

### Regression

- **Features:** the formula is `load_mw ~ trend + C(month) + C(weekday)`:
  - `trend` is a day counter (1, 2, 3, …)
  - `C(month)` adds 11 month dummy variables, compared against January
  - `C(weekday)` adds 6 day-of-week dummy variables, compared against Monday
- **Fit:**
  - R² = 0.637.
  - The trend is about +9.1 MW per day.
  - July is the only month above January. October (−26,250) and April (−25,520) are the lowest.
  - Saturday is about −5,380 and Sunday about −6,140 relative to Monday. Tuesday to Friday are not significantly different from Monday (p > 0.18).
- **Forecast:** a point forecast with a 95% prediction interval.
- **Test errors:** MAPE 4.48%, ME −3,451. The model forecast too high, consistently.

### Holt-Winters

- **Fit:** additive trend that flattens out over time (damped), additive 7-day seasonality, and smoothing parameters estimated by statsmodels:

  | Parameter | Value | Meaning |
  |---|---|---|
  | α (level) | 0.991 | The level follows the most recent day almost exactly |
  | β (trend) | 0.000 | The trend is never updated |
  | γ (seasonality) | 0.009 | The weekly pattern almost never changes |
  | φ (damping) | 0.800 | The trend dies out quickly. 0.8 is the lowest value statsmodels allows (its range is 0.8 to 0.995), so the estimate is pinned at that limit |

- **Forecast:** a point forecast only, with no interval.
- **Test errors:** MAPE 2.43%, ME +703.

### ARIMA

1. **ACF:** the raw series' autocorrelation decays very slowly, which means it isn't stationary and needs differencing.
2. **Differenced ACF/PACF:** after a first difference and a 7-day seasonal difference, spikes at lags 1 and 7 suggest low-order terms in both the regular and the seasonal part.
3. **Order selection:** six candidate models, all with d = 1 and D = 1, are compared by AIC. Because they share the same differencing, their AIC values can be compared directly. The lowest is ARIMA(1,1,1)(1,1,1)₇ with AIC 20,816.
4. **Fit:** all four coefficients are significant. The Ljung-Box p-value at lag 1 is 0.62, so there is no leftover autocorrelation at lag 1. The seasonal MA term is −0.9999, discussed under [Issues](#issues).
5. **Residual ACF:** plotted after skipping the first 14 residuals, which are distorted by the differencing at the start.
6. **Forecast:** 28 days ahead with a 95% interval.
7. **Test errors:** MAPE 2.26%, ME +1,504.

### Comparison

| Model | ME | MAE | RMSE | MAPE |
|---|---|---|---|---|
| **ARIMA** | 1,504 | **1,999** | **3,345** | **2.26%** |
| Holt-Winters | **703** | 2,135 | 3,374 | 2.43% |
| Regression | −3,451 | 3,826 | 4,556 | 4.48% |

On this single test window, ARIMA and Holt-Winters are nearly tied and both are well ahead of the regression.

---

## 2. Additional performance analysis

These figures were computed separately from the notebook. They reuse the notebook's three models with the same settings and do not add any new forecasting method.

### 2.1 Errors by test week

MAPE in %, ME in MW. A negative ME means the model forecast too high.

| Week | Actual mean | Regression MAPE | Regression ME | Holt-Winters MAPE | Holt-Winters ME | ARIMA MAPE | ARIMA ME |
|---|---|---|---|---|---|---|---|
| W1 (Oct 20–26) | 83,754 | 2.1 | −1,791 | 1.5 | −1,233 | **1.2** | −146 |
| W2 (Oct 27–Nov 2) | 83,543 | 4.6 | −3,816 | 1.8 | −1,444 | **0.6** | −305 |
| W3 (Nov 3–9) | 85,502 | 7.4 | −6,296 | **1.0** | +515 | 1.5 | +1,247 |
| W4 (Nov 10–16) | 89,960 | **3.8** | −1,901 | 5.5 | +4,973 | 5.7 | +5,219 |

- **ARIMA and Holt-Winters are very accurate for three weeks** (MAPE of 1.5% or less), then miss in week 4. Load rose about 4,500 MW above the earlier weeks, and both models kept forecasting the previous level. From Nov 13 to 16 they under-forecast by 6,400 to 9,900 MW a day. The cause is most likely colder weather, which none of the models can see.
- **The regression jumps on November 1.** Its month dummy switches from October (−26,250) to November (−20,120), which raises the forecast by about 6,100 MW overnight. Actual load didn't change, so its daily error went from −2,391 on Oct 31 to −7,956 on Nov 1 and stayed near −5,000 to −8,000 for 11 days.
- **The regression's good week 4 is luck.** It was too high all November, and the cold spell caught up with its forecast. It was right for the wrong reason.

### 2.2 Weekdays vs weekends

| Model | Weekday MAPE | Weekend MAPE |
|---|---|---|
| Regression | 4.60% | 4.19% |
| Holt-Winters | 1.98% | 3.55% |
| ARIMA | 1.70% | 3.65% |

Holt-Winters and ARIMA look worse on weekends. However, there are only 8 weekend days in the test set and the largest misses fall on Nov 14–15, so this probably reflects the week-4 level shift, not a real weekend weakness.

### 2.3 Prediction intervals

| Model | Actuals inside the 95% interval | Width on day 1 | Width on day 28 |
|---|---|---|---|
| Regression | 28 / 28 | 32,241 MW | 32,301 MW |
| ARIMA | 28 / 28 | 17,262 MW | 135,662 MW |
| Holt-Winters | No interval | n/a | n/a |

- Both intervals contain every actual value, but mainly because they are wide.
- **The regression's interval stays the same width at every horizon.** Its residuals are strongly autocorrelated (see 2.4), so the standard errors behind it are not reliable.
- **ARIMA's interval widens quickly.** By week 4 it is ±68,000 MW around a forecast of about 85,000 MW, which tells you almost nothing. This is how a twice-differenced model behaves: uncertainty builds up like a random walk.

### 2.4 Fit on the training data

| Model | Training MAPE | Training RMSE | Lag-1 residual autocorrelation | Ljung-Box p (lag 7) | Ljung-Box p (lag 14) |
|---|---|---|---|---|---|
| Regression | 6.27% | 8,062 | 0.82 | < 0.001 | < 0.001 |
| Holt-Winters | 3.56% | 4,557 | 0.29 | < 0.001 | < 0.001 |
| ARIMA | 3.43% | 4,468 | 0.02 | < 0.001 | < 0.001 |

- The fitted values aren't like-for-like. Holt-Winters and ARIMA predict each training day from the day before. The regression does not use the previous day's load at all, so its training error is naturally larger.
- **Regression:** the Durbin-Watson statistic is 0.37 and the lag-1 residual autocorrelation is 0.82. Each day's error is very close to the day before's. This breaks the OLS assumption of independent errors, so the p-values and intervals are too confident.
- **ARIMA** removes the lag-1 autocorrelation, but Ljung-Box tests still find structure at lags 7 and 14. Some weekly pattern is left in the residuals.
- **Holt-Winters** leaves noticeable lag-1 autocorrelation (0.29).

### 2.5 Rolling-origin backtest

A single 28-day test window is weak evidence for picking a winner. So all three models were refit and re-tested on **13 consecutive 28-day windows** covering the last year (2025-11-18 to 2026-11-16). Before each window, each model was trained on all data up to that window's start. The last window is the notebook's test set. The ARIMA order was kept at (1,1,1)(1,1,1)₇ in every window, not re-selected each time.

MAPE (%) per window, best in bold:

| Window | Regression | Holt-Winters | ARIMA |
|---|---|---|---|
| 2025-11-18 – 12-15 | **7.15** | 10.44 | 8.74 |
| 2025-12-16 – 2026-01-12 | **8.32** | 25.92 | 30.03 |
| 2026-01-13 – 02-09 | **11.83** | 12.98 | 13.63 |
| 2026-02-10 – 03-09 | **6.47** | 24.87 | 22.39 |
| 2026-03-10 – 04-06 | 5.55 | **5.18** | 12.03 |
| 2026-04-07 – 05-04 | 5.24 | **3.17** | 3.30 |
| 2026-05-05 – 06-01 | 8.12 | 6.05 | **5.11** |
| 2026-06-02 – 06-29 | **8.84** | 14.57 | 13.96 |
| 2026-06-30 – 07-27 | 7.56 | **6.99** | 10.63 |
| 2026-07-28 – 08-24 | 5.78 | **4.49** | 5.98 |
| 2026-08-25 – 09-21 | 8.86 | **8.44** | 11.33 |
| 2026-09-22 – 10-19 | 7.31 | 8.22 | **4.96** |
| 2026-10-20 – 11-16 (notebook test) | 4.48 | 2.43 | **2.26** |

Summary over the 13 windows:

| | Regression | Holt-Winters | ARIMA |
|---|---|---|---|
| Mean MAPE | **7.35%** | 10.29% | 11.10% |
| Median MAPE | **7.31%** | 8.22% | 10.63% |
| Worst MAPE | **11.83%** | 25.92% | 30.03% |
| Mean RMSE | **8,919** | 12,178 | 12,885 |
| Mean ME | −148 | +144 | +221 |
| Windows won | 5 | 5 | 3 |

**Over a full year, the ranking reverses.** The regression is the most accurate on average and by far the most consistent. Its worst window (11.8%) is better than the worst of either other model (26% and 30%).

The reason is how each model forecasts:

- **Holt-Winters and ARIMA carry the latest level forward** and add the weekly pattern on top. That works when demand is flat over the next four weeks, as in spring, early autumn and the notebook's test window. It fails when a window crosses a seasonal turn: heading into the winter peak (Dec–Jan, 26–30% MAPE), coming out of it (Feb–Mar, 22–25%), or heading into summer (June, 14–15%).
- **The regression knows the yearly shape** through its month dummies, so it never strays far. However, it can't adapt to the current level of demand, and its forecast jumps at each month boundary.

**The notebook's test window, late October to mid-November, is the best case for Holt-Winters and ARIMA.** It is one of the flattest periods of the year. Their 2.3–2.4% MAPE there does not represent their typical 28-day accuracy.

---

## 3. Issues

1. **The regression's statistical tests aren't reliable.** With strongly autocorrelated residuals (DW 0.37), the coefficient p-values and the 95% interval overstate how certain the model is.
2. **ARIMA's seasonal MA term is at its limit.** `ma.S.L7 = −0.9999` almost exactly cancels the 7-day seasonal difference, so the model is effectively treating the weekly pattern as fixed. Together with the near-singular covariance warning, this means the standard errors in that summary shouldn't be relied on.
3. **Holt-Winters hit the edge of its allowed range.** φ is at statsmodels' lower limit of 0.8 and β = 0. The optimizer wanted an even flatter trend.
4. **Holt-Winters has no prediction interval,** so the three forecast plots don't show uncertainty consistently.
5. **No weather data.** Temperature drives most of the remaining error, including the week-4 miss in the test set and the large winter misses in the backtest.

## 4. Conclusion

- **Cleaning:** very little was needed. There were no missing values or gaps. `is_verified` was dropped, and averaging to EPT days handled the 23-hour and 25-hour daylight saving days.
- **Initial review:** the SMA and EMA show a strong annual cycle with summer and winter peaks. The decomposition adds a clear weekly cycle (weekends about 5,000 MW lower) and a rising trend of about 7% over two years.
- **On the 28-day test set,** ARIMA was most accurate (MAPE 2.26%), just ahead of Holt-Winters (2.43%). The regression was weakest (4.48%) and forecast November too high.
- **Across a year of 28-day backtests,** the regression was most accurate (mean MAPE 7.35%, vs 10.29% for Holt-Winters and 11.10% for ARIMA) and never failed badly. Holt-Winters and ARIMA are better over short horizons in flat periods, but miss badly when the season turns.
- **Which model is "best" depends on the time of year being forecast.** A single test window in a quiet autumn month favors the level-following models. Adding weather data would be the most useful improvement for all three.

# PJM Load Forecasting: Notes

Companion to `energy_demand_forecasting.ipynb`. The notebook holds only code and section titles. This file explains each step and what the results say. Every figure comes from the notebook or `data/README.md`, except the backtest figures in section 3 and the conclusion, which come from `model_evaluation.ipynb`.

**Data:** hourly metered load for the PJM RTO, 2023-11-18 to 2026-11-16, from PJM Data Miner 2 (`data/PJM_RTO_load_actual_hourly.csv`).

---

## 1. Forecasting the Load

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
| Summary | Load ranges from 61,788 to 162,133 MW, mean 93,906 | No zero or negative values |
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

All moving averages run on the daily series, so a window of 30 is 30 days.

- **SMA:** 7-day and 30-day simple rolling averages. The 7-day average removes the weekday/weekend swing. The 30-day average shows the yearly shape, with two peaks a year: summer (air conditioning) and winter (heating). Spring and autumn are low.
- **EMA:** 7-day and 30-day exponential moving averages, which weight recent days more heavily.
- **SMA vs EMA:** the EMA responds to changes sooner. The SMA lags by about half its window, roughly 15 days for the 30-day average.

### Decomposition

Splits the series into a trend, a repeating seasonal pattern and leftover noise. The model is multiplicative: trend × seasonal × noise, so each seasonal value is a factor, where 1.00 is an average day.

- **Weekly (period 7):** the factors are 1.01 to 1.03 on weekdays and 0.95 on Saturday and Sunday. Weekend load is about 5% below an average day, and midweek load about 3% above it.
- **Annual (period 365):** shows the summer and winter peaks and the spring and autumn lows.
- **Components:** a table of the observed load, both trends and both seasonal factors by day, rounded to 2 decimals so the factors stay readable. The 365-day trend is blank for the first and last half-year because a centered 365-day average can't be computed near the ends of the series.

These two cycles are why Holt-Winters and ARIMA use a 7-day season, and why the regression uses month and day-of-week dummy variables.

### Train/Test Split

- **Training set:** 2023-11-18 to 2026-10-19 (1,067 days).
- **Test set:** 2026-10-20 to 2026-11-16, the last 28 days (4 full weeks).
- **Error metrics,** where error = actual − forecast:
  - **ME:** average error. It shows bias: a negative ME means the model forecast too high.
  - **MAE:** average size of the error.
  - **RMSE:** like MAE, but larger errors count more.
  - **MAPE:** average error as a percentage of the actual load. The models are ranked by MAPE.

### Regression

- **Features:** the formula is `load_mw ~ trend + C(month) + C(weekday)`:
  - `trend` is a day counter (1, 2, 3, …)
  - `C(month)` adds 11 month dummy variables, compared against January
  - `C(weekday)` adds 6 day-of-week dummy variables, compared against Monday
- **Fit:**
  - R² = 0.637.
  - The trend is +9.11 MW per day, about 3,300 MW a year.
  - July is the only month above January (+3,563). October (−26,246) and April (−25,517) are the lowest.
  - Saturday is −5,383 and Sunday −6,141 relative to Monday. Tuesday to Friday are not significantly different from Monday (p ≥ 0.18).
- **Forecast:** a point forecast with a 95% prediction interval. On November 1 the month dummy switches from October to November, which adds 6,125 MW to the forecast.
- **Test errors:** MAPE 4.48%, ME −3,451. The model forecast too high.

### Holt-Winters

- **Fit:** additive trend, multiplicative 7-day season, as in the class's multiplicative example. statsmodels estimates the smoothing parameters:

  | Parameter | Value | Meaning |
  |---|---|---|
  | α (level) | 1.000 | The level is the most recent day |
  | β (trend) | 0.006 | The trend barely updates |
  | γ (seasonality) | 0.000 | The weekly factors never change |

  In practice the model is "yesterday's level, times a fixed weekly factor, plus a slow trend."
- **Forecast:** a point forecast only, with no interval. It follows the weekly shape but runs below the actual load in the last two weeks.
- **Test errors:** MAPE 3.08%, ME +2,193. The model forecast too low.

### ARIMA

1. **ACF:** the raw series' autocorrelation decays very slowly (about 0.91 at lag 1, still about 0.28 at lag 35), so the series isn't stationary and needs differencing.
2. **Differenced ACF/PACF:** after a first difference and a 7-day seasonal difference, there are spikes at lags 1 and 7, which suggests low-order regular and seasonal terms.
3. **Order:** chosen by hand from these plots and fitted directly, as in the class example: ARIMA(1,1,1)(1,1,1)₇, with one regular and one 7-day seasonal difference and an AR and an MA term in each part. AIC 20,816.4.
4. **Fit:** all four coefficients are significant. The seasonal MA is −0.9999, at its limit: it almost cancels the seasonal difference, so in effect the weekly pattern is fixed. statsmodels warns that the covariance matrix is near-singular, so the standard errors aren't reliable. The Ljung-Box p-value at lag 1 is 0.62.
5. **Residual ACF:** plotted after skipping the first 8 residuals (d + D × 7 start-up residuals). Most bars are inside the band; the largest, at lag 2, is about −0.10.
6. **Forecast:** 28 days ahead with a 95% interval. It keeps the weekly shape for all 28 days and stays close to Holt-Winters.
7. **Test errors:** MAPE 2.26%, ME +1,504.

### Comparison

| Model | ME | MAE | RMSE | MAPE |
|---|---|---|---|---|
| **ARIMA** | **+1,504** | **1,999** | **3,345** | **2.26%** |
| Holt-Winters | +2,193 | 2,735 | 4,327 | 3.08% |
| Regression | −3,451 | 3,826 | 4,556 | 4.48% |

On this single test window ARIMA is the most accurate on every measure. Holt-Winters is second, and both are well ahead of the regression.

---

## 2. Forecasting the Change

### Change series

- `change_ts` is the day-over-day change in average daily load: 1,094 values, mean +15 MW, standard deviation 5,473 MW, from −19,413 to +20,958 MW.
- The moving averages are the same as for the load. The change series gets one weekly decomposition, additive because changes go below zero and a multiplicative model needs positive values.
- The same 28 test days are held out. The error measures are the same, except that MAPE divides by the size of each change, since changes can be negative.

### Models

- **Regression:** `change_mw ~ trend + C(month) + C(weekday)`, R² = 0.344.
  - Relative to Monday, the change is 5,258 to 11,601 MW lower on every other day, lowest on Saturday. Load rises from Sunday to Monday and falls into the weekend.
  - No month is significant (p ≥ 0.13), and the trend is zero (p = 0.92).
- **Holt-Winters:** additive trend and additive 7-day season. α = 0.0006, β = 0.0006, γ = 0.066: the level and trend barely update, and the weekly pattern updates slowly.
- **ARIMA:** chosen by hand, ARIMA(1,0,1)(0,1,1)₇: a 7-day seasonal difference, with AR and MA terms.
  - The seasonal MA is −1.000, at its limit: it cancels the seasonal difference, so in effect the weekly pattern of the change is fixed. Its standard errors aren't reliable.
  - The Ljung-Box p-value at lag 1 is 0.60.

### Comparison

| Model | ME | MAE | RMSE | MAPE |
|---|---|---|---|---|
| **ARIMA** | +325 | **947** | 1,386 | **160.6%** |
| Regression | +2 | 1,026 | **1,349** | 200.0% |
| Holt-Winters | +569 | 1,487 | 2,039 | 247.4% |

ARIMA has the lowest MAPE and MAE, the regression the lowest RMSE. MAPE is in the hundreds of percent because many daily changes are close to zero, so a normal-sized miss on those days is a very large percentage.

---

## 3. Backtest

A single 28-day window is weak evidence for picking a winner. `model_evaluation.ipynb` refits all three models on 13 consecutive 28-day windows covering the last year (2025-11-18 to 2026-11-16); the last window is the notebook's test set. Full results and tests are in `forecast_evaluation.md`.

| Mean MAPE over 13 windows | Regression | Holt-Winters | ARIMA |
|---|---|---|---|
| Load | **7.35%** | 11.03% | 11.10% |
| Change | 276.9% | 252.3% | **231.9%** |

- **For the load, the ranking reverses.** Holt-Winters and ARIMA carry the latest level forward, which works in flat periods like the test window but misses by 22–30% when a window crosses into or out of winter. The regression knows the yearly shape through its month dummies, and its worst window MAPE is 11.83%.
- **For the change,** ARIMA ranks first by MAPE, but its squared errors are not significantly different from the other two.

---

## 4. Issues

1. **The regression's statistical tests aren't reliable.** With strongly autocorrelated residuals (Durbin-Watson 0.37), the OLS p-values for the months and the trend, and the 95% interval, overstate how certain the model is.
2. **The load ARIMA's seasonal MA is at its limit.** ma.S.L7 = −0.9999 almost cancels the seasonal difference, and the covariance matrix is near-singular, so its standard errors aren't reliable. Ljung-Box tests in `model_evaluation.ipynb` still find weekly structure in the residuals (p < 0.001 at lags 7 and 14).
3. **The change ARIMA has the same issue.** Its seasonal MA is −1.000 and its covariance matrix is near-singular.
4. **Holt-Winters adapts mainly its level.** α = 1 and γ ≈ 0 mean "yesterday's level times a fixed weekly factor, plus a slowly updated trend", and it has no prediction interval.
5. **MAPE is unstable for the change series,** because many actual changes are near zero.
6. **No weather data.** The models use only the calendar and past load, so none of them can anticipate a hot or cold spell.

## 5. Conclusion

- **Cleaning:** very little was needed. There were no missing values or gaps. `is_verified` was dropped, and averaging to EPT days handled the 23-hour and 25-hour daylight saving days.
- **Initial review:** the SMA and EMA show a strong annual cycle with summer and winter peaks. The multiplicative decomposition adds a weekly cycle (weekends about 5% below an average day), and the regression trend adds about 3,300 MW a year.
- **On the 28-day test set,** ARIMA had the lowest MAPE (2.26%), ahead of Holt-Winters (3.08%). The regression was weakest (4.48%) and forecast November too high.
- **Across a year of 28-day backtests,** the regression was most accurate for the load (mean MAPE 7.35%, vs 11.03% for Holt-Winters and 11.10% for ARIMA) and never failed badly.
- **For the change,** ARIMA ranks first by MAPE, but the three models are statistically tied.
- **Which model is "best" depends on the horizon and the time of year.** None of the three uses weather data.

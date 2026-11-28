# Model Evaluation Guide

How to read the evaluation output for each load model in `energy_demand_forecasting.ipynb`, and how to turn it into a presentation and a recommendation. The change models are covered in `forecast_evaluation.md`.

For each feature, this guide gives:

- **In general:** what the feature measures and how to read it for any model
- **Here:** the value in this project and what it says about PJM demand

Figures marked **(evaluation notebook)** come from `model_evaluation.ipynb`: the 13-window backtest and the extra residual and coefficient tests. Everything else is printed or plotted in `energy_demand_forecasting.ipynb`.

---

## How the evidence fits together

A complete case for each model rests on three kinds of evidence:

1. **Fit and diagnostics:** is the model well specified, and does it leave usable pattern in its residuals (the errors on the training data)? This comes from the model summaries, smoothing parameters, ACF plots and AIC.
2. **Accuracy on the test set:** how close were the forecasts for the 28 held-out days? This comes from ME, MAE, RMSE, MAPE and the forecast plots.
3. **Robustness:** does that accuracy hold up in other periods, or did one test window happen to suit one model? This comes from the 13-window backtest **(evaluation notebook)**.

The models rank differently on 2 and 3. A strong presentation shows both and explains why they differ.

---

## Shared measures

These measures apply to every model.

### Forecast errors (ME, MAE, RMSE, MAPE)

Each error is the actual load minus the forecast for one test day.

| Measure | In general | What counts as good |
|---|---|---|
| **ME** (mean error) | Bias: the average error with signs kept. Positive means the forecasts were too low, negative means too high | Close to 0. Compare it with MAE: if \|ME\| ≈ MAE, nearly all the errors have the same sign, so the model is biased |
| **MAE** (mean absolute error) | Average size of the miss, in MW | Lower is better. It's easy to explain: "typically off by X MW" |
| **RMSE** (root mean squared error) | Like MAE, but squaring makes large misses count more | Lower is better. RMSE ÷ MAE is about 1.25 for normally distributed errors; a higher ratio means a few large misses dominate |
| **MAPE** (mean absolute percentage error) | The average of each day's absolute error as a percentage of that day's actual load | Lower is better, and it doesn't depend on units. The models are ranked by MAPE |

**Here:**

| Model | ME | MAE | \|ME\| ÷ MAE | RMSE | RMSE ÷ MAE | MAPE |
|---|---|---|---|---|---|---|
| Regression | −3,451 | 3,826 | **0.90** | 4,556 | 1.19 | 4.48% |
| Holt-Winters | +2,193 | 2,735 | 0.80 | 4,327 | 1.58 | 3.08% |
| ARIMA | +1,504 | 1,999 | 0.75 | 3,345 | **1.67** | 2.26% |

- **Regression:** \|ME\| is 90% of MAE. It was too high on almost every day, and by more after November 1.
- **Holt-Winters:** \|ME\| is 80% of MAE, in the other direction: it forecast too low, more so in the later weeks.
- **ARIMA:** the lowest MAE, RMSE and MAPE of the three. It also forecast too low on average. Its RMSE ÷ MAE of 1.67 is the highest, so most days are close and a few are far off; the far-off days are in the last week, when the load rose.
- **ARIMA vs Holt-Winters:** 0.82 percentage points of MAPE apart, with ARIMA ahead on every measure on this window.

### Weekly and annual decomposition

- **In general:** decomposition shows which repeating cycles a model needs to handle. A seasonal effect that is large compared with the noise should be built into the model. In a multiplicative decomposition each seasonal value is a factor, where 1.00 is an average day.
- **Here:**
  - The weekly factors are 1.01 to 1.03 on weekdays and 0.95 at weekends: weekend load is about 5% below an average day.
  - The annual cycle is larger. The regression's month coefficients run from +3,563 MW (July) to −26,246 MW (October) relative to January, a range of about 30,000 MW.
  - All three models include the weekly pattern, and the regression also includes month variables.
  - Holt-Winters and ARIMA model the weekly cycle only. They have nothing for the annual cycle and rely on the latest level of the series to carry it, which explains most of the robustness results below.

---

## Model 1: Time series regression

The model is `load_mw ~ trend + C(month) + C(weekday)`. It predicts each day's load from the calendar alone: a day counter, the month and the day of the week.

### Forecast plot (inspection)

- **In general:** check that the forecast follows the actual line's level and shape, look for steps or drift, and see whether the interval is a sensible width.
- **Here:**
  - The weekly shape matches, with weekend dips in the right places.
  - On November 1 the forecast steps up by 6,125 MW, the gap between the November and October coefficients, and it sits above the actual load until the load rises in the last days.
  - The 95% band is the same width at every horizon, about ±16,000 MW.

### R² and adjusted R²

- **In general:** R² is the share of variation in the training data that the model explains. Adjusted R² lowers it for each extra predictor. A large gap between the two suggests too many predictors.
- **Here:** R² is 0.637 and adjusted R² is 0.631.
  - The calendar alone explains about 64% of the day-to-day variation in load.
  - The other 36% is variation the calendar can't explain.
  - The small gap shows that 18 predictors on 1,067 days is not overfitting.

### F-statistic

- **In general:** tests whether the predictors together explain anything at all. With hundreds of observations it is nearly always significant, so it is a minimum requirement, not a measure of quality.
- **Here:** F = 102.3 with p = 6.5 × 10⁻²¹⁶. The calendar clearly matters. Mention it once and move on.

### Coefficients

- **In general:** each dummy-variable coefficient is the difference from the baseline category, holding everything else fixed. Here the baselines are January and Monday. The intercept is the baseline's level.
- **Here:**
  - **Intercept 103,184 MW:** the expected load on a January Monday at the start of the series.
  - **Months:**
    - July is the only month above January (+3,563).
    - October (−26,246) and April (−25,517) are the lowest.
    - Summer and winter are high and spring and autumn are low, the same two-peak shape the moving averages showed.
  - **Weekdays:**
    - Saturday is −5,383 and Sunday −6,141 relative to Monday.
    - Tuesday to Thursday are about +1,200 and Friday −155.
  - **Trend +9.11 MW per day:** about +3,300 MW a year, or 3.5% of average load.

### p-values and confidence intervals

- **In general:** p < 0.05 means the coefficient is distinguishable from zero. These p-values are only valid when the residuals are independent (see Durbin-Watson below).
- **Here:**
  - Every month and the trend are highly significant.
  - Tuesday to Friday are **not** significantly different from Monday (p from 0.18 to 0.87). Within the working week, load is roughly flat; only weekends stand out.
  - Because the residuals are autocorrelated, the standard errors for the months and the trend are too small. **(evaluation notebook)** With autocorrelation-robust (HAC) errors, June (p = 0.07), July (p = 0.21) and August (p = 0.14) are no longer significant, while Tuesday becomes significant (p = 0.02).

### Durbin-Watson

- **In general:** measures how strongly each residual relates to the previous one. It runs from 0 to 4. A value of 2 means no relationship, and below about 1.5 means positive autocorrelation: errors come in runs.
- **Here:** DW = 0.366, a lag-1 residual correlation of 0.82 **(evaluation notebook)**. That is severe. It means:
  - **Errors come in runs.** When the model is wrong on one day it tends to be wrong in the same direction for several days.
  - **The statistical tests are too confident.** Standard errors, p-values and the prediction interval all assume independent errors.
  - **Useful information is left over.** Yesterday's load strongly predicts today's, and the regression ignores it. Holt-Winters and ARIMA use exactly that information, which is why they are much better one day ahead.

### Residual distribution (Omnibus, Jarque-Bera, skew, kurtosis)

- **In general:** these test whether the residuals are normally distributed. Normal residuals have skew 0 and kurtosis 3, and a significant Jarque-Bera result means they aren't normal. The prediction interval assumes normal residuals.
- **Here:**
  - Skew is 0.49 and kurtosis 3.93, and the Jarque-Bera test is significant (p = 4 × 10⁻¹⁸).
  - Positive skew means the largest errors are mostly days when demand was much higher than predicted.
  - The interval is therefore a little less reliable at the extremes. This is a minor point.

### Condition number warning

- **In general:** a large condition number can mean the predictors are highly correlated with each other (multicollinearity).
- **Here:** 7,560. This is caused by the `trend` variable running from 1 to 1,067 while the dummy variables are 0 or 1. It is a scale effect, not real multicollinearity, and can be ignored. Say so if someone asks.

### AIC and BIC

- **In general:** used to compare models fitted to the same data. They are **not** comparable across model types.
- **Here:** AIC is 22,260. Don't compare it with ARIMA's 20,816. ARIMA is fitted to a differenced series with a different likelihood, so the comparison is meaningless.

### Prediction interval

- **In general:** a well-calibrated 95% interval should contain about 95% of the actual values, and it should usually get wider as the forecast reaches further ahead.
- **Here:** **(evaluation notebook)** it contains 89.3% of the actuals across the 13 windows, although it is about 31,600 MW wide and stays the same width throughout. OLS has no idea that day 28 is harder to forecast than day 1, and with autocorrelated errors the band is too narrow.

### Test errors

- **Here:** MAPE is 4.48% and ME is −3,451. Most of that is the November step.

### Backtest **(evaluation notebook)**

Over 13 consecutive 28-day windows covering the last year:

- Mean MAPE is **7.35%**, the best of the three.
- The worst window is **11.83%**, also the best of the three.
- Mean ME is −148, so there is almost no bias over the year.
- It had the lowest MAPE in 8 of the 13 windows.

Over the year the errors average out, so the test-window overestimate isn't a consistent bias. Single windows still miss in either direction.

---

## Model 2: Holt-Winters

The model has an additive trend and a multiplicative 7-day season, with parameters estimated by statsmodels.

### Forecast plot (inspection)

- **Here:**
  - The forecast repeats the same weekly shape, scaled by the level.
  - It tracks the actual load in the first two weeks and runs below it in the last two.
  - There is no interval.

### Smoothing parameters

- **In general:** each parameter runs from 0 to 1 and controls how fast one part of the model updates. Near 1, that part follows the latest data closely; near 0, it barely changes.

| Parameter | Value | What it means here |
|---|---|---|
| α (level) | 1.000 | The level is the most recent day's value |
| β (trend) | 0.006 | The trend is almost never updated |
| γ (seasonality) | 0.000 | The weekly factors are fixed. They're estimated at the start and never change, so the weekly cycle is very stable |

- **What to say:** the fitted Holt-Winters model is, in practice, "yesterday's level times a fixed weekly factor, plus a slowly updated trend."

### Test errors

- **Here:** MAPE is 3.08% (second on the test set), ME is +2,193 and RMSE ÷ MAE is 1.58.

### Backtest **(evaluation notebook)**

- Mean MAPE is **11.03%** and the worst window is **29.29%** (Dec–Jan). The mean is worse than seasonal naive's (10.91%).
- It had the lowest MAPE in 1 of 13 windows (late July to August).
- It does well when the next 4 weeks resemble the last day, and badly when a window crosses into or out of a summer or winter peak.

---

## Model 3: ARIMA(1,1,1)(1,1,1)₇

### ACF of the raw series (inspection)

- **In general:** the ACF shows how strongly the series relates to itself at each lag. Bars that decay slowly and stay above the shaded band mean the series isn't stationary: it wanders, so it needs differencing.
- **Here:** it falls from 0.91 at lag 1 to only about 0.28 at lag 35, where it is still at the edge of the band. The series is non-stationary, which justifies d = 1, and the weekly cycle justifies D = 1 with a 7-day season.

### ACF and PACF after differencing (inspection)

- **In general:** these suggest the model orders. An ACF that cuts off after lag q suggests an MA(q) term, and a PACF that cuts off after lag p suggests an AR(p) term. At the seasonal lags (7, 14, …): an ACF spike at 7 only, with a PACF that decays across 7, 14, 21, is the classic sign of a seasonal MA(1).
- **Here,** after a first difference and a 7-day seasonal difference:
  - **Seasonal part:** the ACF has a large spike at lag 7 (about −0.48) and almost nothing at 14. The PACF decays across lags 7, 14, 21 and 28 (about −0.43, −0.29, −0.20, −0.14). That is a seasonal MA(1) pattern.
  - **Ordinary part:** the ACF is +0.31 at lag 1, and the PACF is +0.31 at lag 1 and −0.25 at lag 2. Neither clearly cuts off, so both an AR and an MA term are plausible.

### Order choice

- **In general:** in the class example the order is chosen by hand from the ACF/PACF and fitted directly.
- **Here:** ARIMA(1,1,1)(1,1,1)₇: d = 1 and D = 1 from the raw ACF, a seasonal MA from the lag-7 spike, and an AR and an MA term in the ordinary part because neither cuts off. The model also has a seasonal AR term. AIC is 20,816.4.

### Coefficients

- **In general:** these describe how each day's load depends on the previous day and on the same weekday a week earlier. An MA coefficient close to ±1 means the model is at its invertibility limit, which usually means the series was differenced more than it needed.
- **Here:**
  - The ordinary terms (AR −0.22, MA +0.57) capture short-term carry-over from one day to the next, and the seasonal AR (+0.17) links each day to the same weekday a week earlier. All are significant and small to moderate in size.
  - **The seasonal MA is −0.9999,** right at the limit. It almost exactly cancels the 7-day seasonal difference, so in effect the model treats the weekly pattern as fixed instead of something that drifts. This matches Holt-Winters' γ ≈ 0.
  - It also triggers the "covariance matrix is singular or near-singular" warning, and σ²'s standard error is 1.7 × 10⁻⁹. Present the coefficient sizes and signs, and don't rely on the p-values.

### σ² (sigma2)

- **In general:** the variance of the one-step-ahead errors. Its square root is the typical size of a one-day-ahead forecast error.
- **Here:** σ² is 1.927 × 10⁷, so the square root is about **4,390 MW**, or 4.7% of average load. That is the typical miss when forecasting tomorrow, and the uncertainty grows from there.

### Ljung-Box test

- **In general:** tests whether residual autocorrelations up to some lag are all zero. A p-value above 0.05 is what you want: it means no leftover pattern was detected.
- **Here:**
  - In the summary, Q at lag 1 is 0.24 with p = 0.62, so the day-to-day carry-over is captured.
  - **(evaluation notebook)** At lags 7 and 14, p < 0.001, so a small amount of structure is left.

### Residual ACF (inspection)

- **In general:** a well-specified model's residual ACF should show bars inside the shaded band at every lag.
- **Here:**
  - The first 8 residuals are skipped (d + D × 7 start-up residuals).
  - Most bars are inside the band. The largest is −0.10 at lag 2; lags 3, 5, 6, 10, 14, 20 and 35 just cross it, all below 0.10 in size.
  - With about 1,060 residuals the band is only about ±0.06 wide, so even small effects show up. The leftover structure is detectable but small.

### Residual distribution (Jarque-Bera, skew, kurtosis)

- **Here:**
  - Skew is −0.28 and kurtosis 5.08, and the Jarque-Bera test is significant, so the residuals have heavy tails.
  - Most days are predicted well, but occasional days are missed by much more than a normal distribution would expect.

### Heteroskedasticity (H)

- **In general:** tests whether the residual variance changes over time. p > 0.05 means the variance is stable.
- **Here:** H = 0.92 with p = 0.41, so the variance is stable. That's a good result.

### Forecast plot and prediction interval (inspection)

- **In general:** an ARIMA interval should widen as the horizon increases. With both ordinary and seasonal differencing, it widens quickly.
- **Here:**
  - The forecast keeps the weekly shape for all 28 days and stays close to Holt-Winters. In the last week, when the load rises, it stays below the actual load.
  - **(evaluation notebook)** The interval averages about 19,300 MW wide on day 1 and 153,800 MW on day 28, and it contains 98.6% of actuals. By week 4 it is too wide to be useful: this is how uncertainty builds up in a twice-differenced model.

### Test errors

- **Here:** MAPE is 2.26% (the best on the test set), ME is +1,504 and RMSE ÷ MAE is 1.67.

### Backtest **(evaluation notebook)**

- Mean MAPE is **11.10%**, median 10.63%, and the worst window is **30.03%** (Dec–Jan). The mean and the worst window are the weakest of the three.
- It had the lowest MAPE in 4 of 13 windows: April–May, May, late September to October, and the test window.
- It had a lower RMSE than seasonal naive in 8 of 13 windows, but over the year the difference isn't significant (p = 0.90).

---

## Comparing the models

### Combined forecast plot (inspection)

- Holt-Winters and ARIMA almost overlap for the first three weeks, both with the full weekend dips.
- The regression runs above the actual load on almost every test day, by more from November 1, where the month step is clearly visible.
- In the last week the load rises. Holt-Winters and ARIMA stay below it; the regression, already too high, meets it.

### Test-set ranking

- By MAPE: ARIMA first (2.26%), Holt-Winters second (3.08%), the regression third (4.48%).
- ARIMA is ahead of Holt-Winters on every measure here, but it is one 28-day window. The backtest is the better guide.

### Accuracy by forecast horizon **(evaluation notebook)**

Mean absolute error in MW across all 13 backtest windows, split by how far ahead each day was:

| Horizon | Regression | Holt-Winters | ARIMA |
|---|---|---|---|
| Day 1 | 8,924 | 4,323 | **3,674** |
| Days 1–3 | 7,525 | 7,092 | **6,642** |
| Days 1–7 | **5,710** | 7,848 | 8,002 |
| Days 8–14 | **7,822** | 11,968 | 12,447 |
| Days 15–21 | **7,745** | 10,854 | 10,773 |
| Days 22–28 | **8,076** | 13,485 | 13,366 |

- **In general:** level-following models are strongest just after the forecast starts, and their accuracy falls off as the horizon grows. Calendar models have about the same accuracy at every horizon.
- **Here:**
  - ARIMA and Holt-Winters are two to two and a half times as accurate **for the next day**.
  - Over the first week, the regression is already ahead on average, and it stays ahead in every later week.
  - Each horizon has only 13 forecasts, one per window, so treat these as rough.

### Robustness over a year **(evaluation notebook)**

| | Regression | Holt-Winters | ARIMA |
|---|---|---|---|
| Test-set MAPE | 4.48% | 3.08% | **2.26%** |
| Backtest mean MAPE | **7.35%** | 11.03% | 11.10% |
| Backtest median MAPE | **7.31%** | 7.84% | 10.63% |
| Backtest worst MAPE | **11.83%** | 29.29% | 30.03% |
| Windows won | **8** | 1 | 4 |

- **In general:** one test window is one sample. If the ranking changes across many windows, the single-window result was partly about timing.
- **Here:**
  - The ranking reverses.
  - Late October to mid-November is one of the flattest periods of the year, which suits models that carry the latest level forward.
  - Across seasonal turns (into winter, out of winter, into summer), those models miss by 14–30%, while the regression never has a window above 11.83%.
  - Holt-Winters' median (7.84%) is close to the regression's (7.31%): in ordinary windows they are similar, and the difference comes from the seasonal turns.

---

## How to present it

A suggested order:

1. **The data and its patterns.** Show the daily series, the 30-day moving average and the two decompositions. Key message: weekends about 5% below an average day, an annual swing of about 30,000 MW between the October low and the July high, growth of about 3,300 MW a year.
2. **The three models, and what each assumes:**
   - The regression predicts from the calendar.
   - Holt-Winters and ARIMA carry the latest level forward and add the weekly pattern.
   - Use the Holt-Winters parameters (α = 1, γ ≈ 0) and the ARIMA seasonal MA (≈ −1) to show that both are, in effect, "yesterday's level plus a fixed weekly shape."
3. **Diagnostics, one slide per model:**
   - Regression: R² 0.64, coefficients that make sense, DW 0.37, so its inference isn't reliable.
   - Holt-Winters: parameter interpretation, no interval.
   - ARIMA: ACF/PACF reasoning for the hand-picked order, a mostly clean residual ACF, the seasonal MA at its limit.
4. **The test-set result.** Show the combined forecast plot and error table. ARIMA best at 2.26%, Holt-Winters 3.08%, and the regression 4.48% with a clear bias and the November 1 step.
5. **The twist: robustness.** Show the backtest table and the horizon table. The level-following models win only in flat periods and on the first day.
6. **Recommendation and limitations.** See below.

---

## Recommendation

**For forecasting average daily load four weeks ahead, use the time series regression.** **(evaluation notebook)**

- Across a year of 28-day forecasts it was the most accurate (mean MAPE 7.35% vs 11.03% and 11.10%), and significantly so (p = 0.012 vs ARIMA, p = 0.018 vs Holt-Winters).
- It was the most reliable: its worst window was 11.83%, vs 29.29% and 30.03%.
- Over the year it showed essentially no bias.
- It beats the other two at every horizon from the first week on.

**Caveats to state alongside it:**

- On the notebook's single test window it was the weakest (4.48% vs 2.26% and 3.08%). That window favors the other models, and the backtest shows the result doesn't generalize.
- Its residuals are strongly autocorrelated (DW 0.37). Treat it as a forecasting tool; its p-values and interval are not trustworthy.
- Its forecast jumps at each month boundary, and it can't react to unusual conditions like a cold spell.

**When to choose a different model:**

- **For next-day forecasts, use ARIMA or Holt-Winters.** **(evaluation notebook)** They are two to two and a half times as accurate one day ahead (MAE 3,674 and 4,323 MW vs 8,924 MW). ARIMA is the better of the two on day 1 and also gives an interval.
- **If you must judge on the test set alone,** ARIMA wins (2.26% vs 3.08%). Point out that the backtest reverses the ranking.

**Biggest limitation for all three:** they use only the calendar and past load, so none of them can anticipate a hot or cold spell.

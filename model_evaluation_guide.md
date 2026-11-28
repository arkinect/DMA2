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
| Holt-Winters | +2,193 | 2,735 | 0.80 | 4,327 | **1.58** | 3.08% |
| ARIMA | −1,126 | 2,773 | 0.41 | 3,542 | 1.28 | 3.28% |

- **Regression:** \|ME\| is 90% of MAE. It was too high on almost every day, and by more after November 1.
- **Holt-Winters:** \|ME\| is 80% of MAE, in the other direction: it forecast too low, more so in the later weeks. Its RMSE ÷ MAE of 1.58 means a few large misses.
- **ARIMA:** the least biased, and the lowest RMSE of the three.
- **Holt-Winters vs ARIMA:** 0.20 percentage points of MAPE apart, and ARIMA has the lower RMSE. That is effectively a tie on this test window.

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
- **Here:** AIC is 22,260. Don't compare it with ARIMA's 21,050. ARIMA is fitted to a differenced series with a different likelihood, so the comparison is meaningless.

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
- It had the lowest MAPE in 6 of the 13 windows.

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

- **Here:** MAPE is 3.08% (the best on the test set), ME is +2,193 and RMSE ÷ MAE is 1.58.

### Backtest **(evaluation notebook)**

- Mean MAPE is **11.03%** and the worst window is **29.29%** (Dec–Jan). Both are the weakest of the three, and the mean is worse than seasonal naive (10.91%).
- It had the lowest MAPE in 4 of 13 windows: April–May, August, late September to October, and the test window.
- It does well when the next 4 weeks resemble the last day, and badly when a window crosses into or out of a summer or winter peak.

---

## Model 3: ARIMA(1,1,2)(0,0,2)₇

### ACF of the raw series (inspection)

- **In general:** the ACF shows how strongly the series relates to itself at each lag. Bars that decay slowly and stay above the shaded band mean the series isn't stationary: it wanders, so it needs differencing.
- **Here:** it falls from 0.91 at lag 1 to only about 0.28 at lag 35, where it is still at the edge of the band. The series is non-stationary.

### ACF and PACF after differencing (inspection)

- **In general:** these suggest the model orders. An ACF that cuts off after lag q suggests an MA(q) term, and a PACF that cuts off after lag p suggests an AR(p) term. At the seasonal lags (7, 14, …): an ACF spike at 7 only, with a PACF that decays across 7, 14, 21, is the classic sign of a seasonal MA(1).
- **Here,** after a first difference and a 7-day seasonal difference:
  - **Seasonal part:** the ACF has a large spike at lag 7 (about −0.48) and almost nothing at 14. The PACF decays across lags 7, 14, 21 and 28 (about −0.43, −0.29, −0.20, −0.14). That is a seasonal MA(1) pattern.
  - **Ordinary part:** the ACF is +0.31 at lag 1, and the PACF is +0.31 at lag 1 and −0.25 at lag 2. Neither clearly cuts off.

### Order search (auto_arima)

- **In general:** `auto_arima` picks the differencing with unit-root tests, then searches step by step for the orders with the lowest AIC. Lower AIC is better, and AIC can only be compared between models with the same differencing.
- **Here:**
  - It chose ARIMA(1,1,2)(0,0,2)₇ with no constant, AIC 21,050.4. The next best, (2,1,2)(0,0,2)₇, was 1.5 higher, so the top two are about equally good.
  - It took d = 1 but **no seasonal difference** (D = 0), even though the differenced ACF/PACF above suggest one. Instead it models the week with seasonal MA terms at lags 7 and 14.

### Coefficients

- **In general:** these describe how each day's load depends on recent days and recent errors.
- **Here:**
  - ar.L1 0.71, ma.L1 −0.42 and ma.L2 −0.47 capture short-term carry-over from one day to the next.
  - The seasonal MA terms (0.25 at lag 7, 0.15 at lag 14) carry the weekly pattern, but only 14 days back.
  - All are significant, but statsmodels warns that the covariance matrix is near-singular (σ²'s standard error is 4 × 10⁻¹⁰). Present the coefficient sizes and signs, and don't rely on the p-values.

### σ² (sigma2)

- **In general:** the variance of the one-step-ahead errors. Its square root is the typical size of a one-day-ahead forecast error.
- **Here:** σ² is 2.325 × 10⁷, so the square root is about **4,820 MW**, or 5.1% of average load. That is the typical miss when forecasting tomorrow, and the uncertainty grows from there.

### Ljung-Box test

- **In general:** tests whether residual autocorrelations up to some lag are all zero. A p-value above 0.05 is what you want: it means no leftover pattern was detected.
- **Here:**
  - In the summary, Q at lag 1 is 0.40 with p = 0.53, so the day-to-day carry-over is captured.
  - **(evaluation notebook)** At lag 7, p = 0.004, and at lag 14, p < 0.001, so weekly structure is left.

### Residual ACF (inspection)

- **In general:** a well-specified model's residual ACF should show bars inside the shaded band at every lag.
- **Here:**
  - The largest spikes are at the weekly lags 21, 28 and 35 (about 0.17 to 0.22). Smaller ones are at lag 5 (−0.11) and lag 14 (0.10), and lags 10, 30 and 33 touch the band.
  - With about 1,066 residuals the band is only about ±0.06 wide, but spikes of 0.17–0.22 at weekly lags are real: part of the weekly pattern isn't captured, because the model has no seasonal difference.

### Residual distribution (Jarque-Bera, skew, kurtosis)

- **Here:**
  - Skew is 0.37 and kurtosis 4.79, and the Jarque-Bera test is significant, so the residuals have heavy tails.
  - Most days are predicted well, but occasional days are missed by much more than a normal distribution would expect.

### Heteroskedasticity (H)

- **In general:** tests whether the residual variance changes over time. p > 0.05 means the variance is stable.
- **Here:** H = 0.98 with p = 0.87, so the variance is stable. That's a good result.

### Forecast plot and prediction interval (inspection)

- **In general:** an ARIMA interval should widen as the horizon increases.
- **Here:**
  - The forecast has a weak weekly shape for about two weeks, then goes flat at about 87,000 MW. Its seasonal MA terms reach back only 14 days, so after that there is no weekly pattern left in the forecast.
  - **(evaluation notebook)** The interval averages about 18,800 MW wide on day 1 and 69,400 MW on day 28, and it contains 94.2% of actuals, close to the 95% target.

### Test errors

- **Here:** MAPE is 3.28%, ME is −1,126 and RMSE ÷ MAE is 1.28. It has the lowest RMSE on the test set.

### Backtest **(evaluation notebook)**

- Mean MAPE is **10.29%**, median 7.34%, and the worst window is **23.14%** (Feb–Mar).
- It had the lowest MAPE in 3 of 13 windows.
- It had a lower RMSE than seasonal naive in 10 of 13 windows, but over the year the difference isn't significant (p = 0.06).

---

## Comparing the models

### Combined forecast plot (inspection)

- Holt-Winters reproduces the full weekend dips. ARIMA's dips are much shallower in the first two weeks, and after that its line is flat.
- The regression runs above the actual load on almost every test day, by more from November 1, where the month step is clearly visible.
- In the last week the load rises. Holt-Winters and ARIMA stay below it; the regression, already too high, meets it.

### Test-set ranking

- By MAPE: Holt-Winters first (3.08%), ARIMA second (3.28%), the regression third (4.48%).
- Holt-Winters and ARIMA are 0.20 percentage points apart, and ARIMA has the lower RMSE. **Present it as a tie.**

### Accuracy by forecast horizon **(evaluation notebook)**

Mean absolute error in MW across all 13 backtest windows, split by how far ahead each day was:

| Horizon | Regression | Holt-Winters | ARIMA |
|---|---|---|---|
| Day 1 | 8,924 | **4,323** | 4,423 |
| Days 1–3 | 7,525 | 7,092 | **6,524** |
| Days 1–7 | **5,710** | 7,848 | 7,742 |
| Days 8–14 | **7,822** | 11,968 | 11,060 |
| Days 15–21 | **7,745** | 10,854 | 10,081 |
| Days 22–28 | **8,076** | 13,485 | 11,937 |

- **In general:** level-following models are strongest just after the forecast starts, and their accuracy falls off as the horizon grows. Calendar models have about the same accuracy at every horizon.
- **Here:**
  - Holt-Winters and ARIMA are about twice as accurate **for the next day**.
  - Over the first week, the regression is already ahead on average, and it stays ahead in every later week.
  - Each horizon has only 13 forecasts, one per window, so treat these as rough.

### Robustness over a year **(evaluation notebook)**

| | Regression | Holt-Winters | ARIMA |
|---|---|---|---|
| Test-set MAPE | 4.48% | **3.08%** | 3.28% |
| Backtest mean MAPE | **7.35%** | 11.03% | 10.29% |
| Backtest median MAPE | **7.31%** | 7.84% | 7.34% |
| Backtest worst MAPE | **11.83%** | 29.29% | 23.14% |
| Windows won | **6** | 4 | 3 |

- **In general:** one test window is one sample. If the ranking changes across many windows, the single-window result was partly about timing.
- **Here:**
  - The ranking reverses.
  - Late October to mid-November is one of the flattest periods of the year, which suits models that carry the latest level forward.
  - Across seasonal turns (into winter, out of winter, into summer), those models miss by 12–29%, while the regression never has a window above 11.83%.
  - The medians are close (7.31% to 7.84%): in ordinary windows the three are similar, and the difference comes from the seasonal turns.

---

## How to present it

A suggested order:

1. **The data and its patterns.** Show the daily series, the 30-day moving average and the two decompositions. Key message: weekends about 5% below an average day, an annual swing of about 30,000 MW between the October low and the July high, growth of about 3,300 MW a year.
2. **The three models, and what each assumes:**
   - The regression predicts from the calendar.
   - Holt-Winters and ARIMA carry the latest level forward and add the weekly pattern.
   - Use the Holt-Winters parameters (α = 1, γ ≈ 0) to show that it is, in effect, "yesterday's level times a fixed weekly shape, plus a slow trend."
3. **Diagnostics, one slide per model:**
   - Regression: R² 0.64, coefficients that make sense, DW 0.37, so its inference isn't reliable.
   - Holt-Winters: parameter interpretation, no interval.
   - ARIMA: ACF/PACF, the `auto_arima` choice, clean lag-1 residuals but weekly spikes left, and a forecast that goes flat after two weeks.
4. **The test-set result.** Show the combined forecast plot and error table. Holt-Winters ≈ ARIMA at about 3.1–3.3% MAPE, and the regression at 4.5% with a clear bias and the November 1 step.
5. **The twist: robustness.** Show the backtest table and the horizon table. The level-following models win only in flat periods and on the first day.
6. **Recommendation and limitations.** See below.

---

## Recommendation

**For forecasting average daily load four weeks ahead, use the time series regression.** **(evaluation notebook)**

- Across a year of 28-day forecasts it was the most accurate (mean MAPE 7.35% vs 10.29% and 11.03%), and significantly so (p = 0.007 vs ARIMA, p = 0.018 vs Holt-Winters).
- It was the most reliable: its worst window was 11.83%, vs 23.14% and 29.29%.
- Over the year it showed essentially no bias.
- It beats the other two at every horizon from the first week on.

**Caveats to state alongside it:**

- On the notebook's single test window it was the weakest (4.48% vs about 3.1–3.3%). That window favors the other models, and the backtest shows the result doesn't generalize.
- Its residuals are strongly autocorrelated (DW 0.37). Treat it as a forecasting tool; its p-values and interval are not trustworthy.
- Its forecast jumps at each month boundary, and it can't react to unusual conditions like a cold spell.

**When to choose a different model:**

- **For next-day forecasts, use Holt-Winters or ARIMA.** **(evaluation notebook)** They are about twice as accurate one day ahead (MAE about 4,300–4,400 MW vs 8,924 MW). ARIMA also gives an interval, but its forecast goes flat after two weeks.
- **If you must judge on the test set alone,** Holt-Winters wins narrowly by MAPE. Present it as a tie with ARIMA, and point out that the backtest reverses the ranking.

**Biggest limitation for all three:** they use only the calendar and past load, so none of them can anticipate a hot or cold spell.

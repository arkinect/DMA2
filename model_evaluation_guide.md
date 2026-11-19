# Model Evaluation Guide

How to read the evaluation output for each model in `energy_demand_forecasting.ipynb`, and how to turn it into a presentation and a recommendation.

For each feature, this guide gives:

- **In general:** what the feature measures and how to read it for any model
- **Here:** the value in this project and what it says about PJM demand

Some figures come from the extra analysis in `energy_demand_forecasting.md`: weekly breakdowns, interval coverage, residual tests and the 13-window backtest. Those are marked **(companion analysis)**. Everything else is printed or plotted in the notebook.

---

## How the evidence fits together

A complete case for each model rests on three kinds of evidence:

1. **Fit and diagnostics:** is the model well specified, and does it leave usable pattern in its residuals (the errors on the training data)? This comes from the model summaries, smoothing parameters, ACF plots and AIC.
2. **Accuracy on the test set:** how close were the forecasts for the 28 held-out days? This comes from ME, MAE, RMSE, MAPE and the forecast plots.
3. **Robustness:** does that accuracy hold up in other periods, or did one test window happen to suit one model? This comes from the backtest **(companion analysis)**.

The models rank differently on 2 and 3. A strong presentation shows both and explains why they differ.

---

## Shared measures

These measures apply to every model.

### Forecast errors (ME, MAE, RMSE, MAPE)

Each error is the actual load minus the forecast for one test day.

| Measure | In general | What counts as good |
|---|---|---|
| **ME** (mean error) | Bias: the average error with signs kept. Positive means the forecasts were too low, negative means too high | Close to 0. Compare it with MAE: if \|ME\| ≈ MAE, almost all the error comes from bias, not random noise |
| **MAE** (mean absolute error) | Average size of the miss, in MW | Lower is better. It's easy to explain: "typically off by X MW" |
| **RMSE** (root mean squared error) | Like MAE, but squaring makes large misses count more | Lower is better. RMSE ÷ MAE is about 1.25 when errors are evenly spread; a higher ratio means a few large misses dominate |
| **MAPE** (mean absolute percentage error) | MAE as a percentage of actual load | Lower is better, and it doesn't depend on units. For daily load, under 3% is very good and 5–10% is typical for multi-week forecasts made without weather data |

**Here:**

| Model | ME | MAE | \|ME\| ÷ MAE | RMSE | RMSE ÷ MAE | MAPE |
|---|---|---|---|---|---|---|
| Regression | −3,451 | 3,826 | **0.90** | 4,556 | 1.19 | 4.48% |
| Holt-Winters | +703 | 2,135 | 0.33 | 3,374 | 1.58 | 2.43% |
| ARIMA | +1,504 | 1,999 | 0.75 | 3,345 | **1.67** | 2.26% |

- **Regression:** 90% of its error is bias. It was too high by a similar amount almost every day, so its errors are consistent but offset.
- **Holt-Winters and ARIMA:** their errors are mostly small, with a few large misses. Those came in the last 4 days, when demand rose and both models kept forecasting the earlier level, so they ended up too low on average.
- **Holt-Winters vs ARIMA:** their RMSE differs by only 29 MW (under 1%), which is effectively a tie on this test window.

### Weekly and annual decomposition

- **In general:** decomposition shows which repeating cycles a model needs to handle. A seasonal effect that is large compared with the noise should be built into the model.
- **Here:**
  - The weekly effect runs from +2,421 MW (Wednesday) to −5,059 MW (Sunday), a swing of about 7,500 MW.
  - The annual effect is about ±20,000 MW.
  - Both are large, which is why all three models include a weekly pattern and the regression also includes month variables.
  - Holt-Winters and ARIMA model the weekly cycle only. They have nothing for the annual cycle and rely on the latest level of the series to carry it, which explains most of the robustness results below.

---

## Model 1: Time series regression

The model is `load_mw ~ trend + C(month) + C(weekday)`. It predicts each day's load from the calendar alone: a day counter, the month and the day of the week.

### Forecast plot (inspection)

- **In general:** check that the forecast follows the actual line's level and shape, look for steps or drift, and see whether the interval is a sensible width.
- **Here:**
  - The weekly shape matches, with weekend dips in the right places.
  - The red line sits above the grey (actual) line for most of the test period.
  - On November 1 the forecast steps up by about 6,000 MW and stays high. That step is the month variable switching from October to November. Actual demand didn't step up.
  - The 95% band is the same width at every horizon, about ±16,000 MW.

### R² and adjusted R²

- **In general:** R² is the share of variation in the training data that the model explains. Adjusted R² lowers it for each extra predictor. A large gap between the two suggests too many predictors.
- **Here:** R² is 0.637 and adjusted R² is 0.631.
  - The calendar alone explains about 64% of the day-to-day variation in load.
  - The other 36% is mostly weather: hot and cold spells that no calendar variable can predict.
  - The small gap shows that 18 predictors on 1,067 days is not overfitting.

### F-statistic

- **In general:** tests whether the predictors together explain anything at all. With hundreds of observations it is nearly always significant, so it is a minimum requirement, not a measure of quality.
- **Here:** F = 102.3 with p = 6.5 × 10⁻²¹⁶. The calendar clearly matters. Mention it once and move on.

### Coefficients

- **In general:** each dummy-variable coefficient is the difference from the baseline category, holding everything else fixed. Here the baselines are January and Monday. The intercept is the baseline's level.
- **Here:**
  - **Intercept 103,200 MW:** the expected load on a January Monday at the start of the series.
  - **Months:**
    - July is the only month above January (+3,563).
    - October (−26,250) and April (−25,520) are the lowest.
    - Summer and winter are high and spring and autumn are low, the same two-peak shape the moving averages showed.
  - **Weekdays:**
    - Saturday is −5,383 and Sunday −6,141 relative to Monday.
    - Tuesday to Thursday are about +1,200 and Friday about −155.
    - These match the decomposition's weekly effect.
  - **Trend +9.11 MW per day:** about +3,300 MW a year, or 3.5% of average load. That's consistent with the decomposition's 7% rise over two years.

### p-values and confidence intervals

- **In general:** p < 0.05 means the coefficient is distinguishable from zero. These p-values are only valid when the residuals are independent (see Durbin-Watson below).
- **Here:**
  - Every month and the trend are highly significant.
  - Tuesday to Friday are **not** significantly different from Monday (p from 0.18 to 0.87). Within the working week, load is roughly flat; only weekends stand out.
  - Because the residuals are autocorrelated, every standard error here is too small. The true uncertainty is larger than the table shows.

### Durbin-Watson

- **In general:** measures how strongly each residual relates to the previous one. It runs from 0 to 4. A value of 2 means no relationship, and below about 1.5 means positive autocorrelation: errors come in runs.
- **Here:** DW = 0.366, which is a lag-1 residual correlation of about 0.82 **(companion analysis)**. That is severe. It means:
  - **Errors come in runs.** When the model is wrong on one day it is wrong in the same direction for several days, because weather spells last several days.
  - **The statistical tests are too confident.** Standard errors, p-values and the prediction interval all assume independent errors.
  - **Useful information is left over.** Yesterday's load strongly predicts today's, and the regression ignores it. Holt-Winters and ARIMA use exactly that information, which is why they are much better one day ahead.

### Residual distribution (Omnibus, Jarque-Bera, skew, kurtosis)

- **In general:** these test whether the residuals are normally distributed. Normal residuals have skew 0 and kurtosis 3, and a significant Jarque-Bera result means they aren't normal. The prediction interval assumes normal residuals.
- **Here:**
  - Skew is 0.49 and kurtosis 3.93, and the Jarque-Bera test is significant (p = 4 × 10⁻¹⁸).
  - Positive skew means the large errors are mostly days when demand was much higher than predicted, such as heat waves and cold snaps.
  - The interval is therefore a little less reliable at the extremes. This is a minor point.

### Condition number warning

- **In general:** a large condition number can mean the predictors are highly correlated with each other (multicollinearity).
- **Here:** 7,560. This is caused by the `trend` variable running from 1 to 1,067 while the dummy variables are 0 or 1. It is a scale effect, not real multicollinearity, and can be ignored. Say so if someone asks.

### AIC and BIC

- **In general:** used to compare models fitted to the same data. They are **not** comparable across model types.
- **Here:** AIC is 22,260. Don't compare it with ARIMA's 20,816. ARIMA is fitted to a differenced series with a different likelihood, so the comparison is meaningless.

### Prediction interval

- **In general:** a well-calibrated 95% interval should contain about 95% of the actual values, and it should usually get wider as the forecast reaches further ahead.
- **Here:** it contains 28 of 28 actuals **(companion analysis)**, but it is ±16,000 MW wide and stays the same width throughout. OLS has no idea that day 28 is harder to forecast than day 1. The interval covers everything because it is wide, not because it is precise.

### Test errors and weekly breakdown

- **Here:**
  - MAPE is 4.48% and ME is −3,451.
  - **(companion analysis)** By week, MAPE is 2.1%, 4.6%, 7.4% and 3.8%. The jump in weeks 2–3 is the November step.
  - Week 4 looks better only because demand rose up to meet the inflated forecast.

### Backtest **(companion analysis)**

Over 13 consecutive 28-day windows covering the last year:

- Mean MAPE is **7.35%**, the best of the three.
- The worst window is **11.8%**, also the best of the three.
- Mean ME is −148, so there is almost no bias over the year.
- It had the lowest error in 5 of the 13 windows.

The November 2026 overestimate is specific to that month, not a consistent bias.

---

## Model 2: Holt-Winters

The model has an additive damped trend and an additive 7-day season, with parameters estimated by statsmodels.

### Forecast plot (inspection)

- **Here:**
  - The forecast follows the actual line closely for three weeks, with the weekly shape repeated exactly.
  - In week 4, demand rises but the forecast stays flat.
  - There is no interval.

### Smoothing parameters

- **In general:** each parameter runs from 0 to 1 and controls how fast one part of the model updates. Near 1, that part follows the latest data closely; near 0, it barely changes. φ (phi) controls how quickly the trend fades out.

| Parameter | Value | What it means here |
|---|---|---|
| α (level) | 0.991 | The level is essentially the most recent day's value. The forecast is "the last observed level plus the usual weekly pattern" |
| β (trend) | 0.000 | The trend is never updated by new data |
| γ (seasonality) | 0.009 | The weekly pattern is effectively fixed. It's estimated from the whole history and barely changes, so the weekly cycle is very stable |
| φ (damping) | 0.800 | This is statsmodels' lowest allowed value (0.8 to 0.995), so the optimizer wanted an even weaker trend. With β = 0 as well, the trend part effectively does nothing |

- **What to say:** the fitted Holt-Winters model is, in practice, "repeat last week's shape, anchored at yesterday's level." The trend part adds nothing, so a version without a trend would likely forecast the same.
- **Evidence across models:** γ ≈ 0 here and ARIMA's seasonal MA ≈ −1 (below) both say the weekly pattern is fixed. Two independent methods reaching the same conclusion is a good point to present.

### Fit on the training data **(companion analysis)**

- **In general:** these are one-day-ahead errors on the training data. Leftover autocorrelation in them means some pattern the model could have used was missed.
- **Here:**
  - Training MAPE is 3.56%.
  - The lag-1 residual autocorrelation is 0.29, much better than the regression's 0.82 but not zero.
  - Ljung-Box tests (explained under ARIMA) find leftover structure (p < 0.001).
  - The model fits well but not perfectly.

### Test errors and weekly breakdown

- **Here:**
  - MAPE is 2.43%, ME is +703 (the lowest bias of the three) and RMSE ÷ MAE is 1.58.
  - **(companion analysis)** By week, MAPE is 1.5%, 1.8%, 1.0% and 5.5%. Weeks 1–3 are excellent; week 4 is where demand rose and the flat level missed it.

### Backtest **(companion analysis)**

- Mean MAPE is **10.29%** and the worst window is **25.9%** (Dec–Jan).
- It had the lowest error in 5 of 13 windows: March–April, April–May, July, August and September.
- It does well when the next 4 weeks resemble the last day, and badly when a window crosses into or out of a summer or winter peak.

---

## Model 3: ARIMA(1,1,1)(1,1,1)₇

### ACF of the raw series (inspection)

- **In general:** the ACF shows how strongly the series relates to itself at each lag. Bars that decay slowly and stay above the shaded band mean the series isn't stationary: it wanders, so it needs differencing. Regular bumps mean seasonality.
- **Here:**
  - It falls from 0.91 at lag 1 to only about 0.28 at lag 35, staying well above the band.
  - There are bumps at lags 7, 14, 21 and 28.
  - So the series is non-stationary with a weekly cycle, which justifies d = 1 (one ordinary difference) and D = 1 (one 7-day seasonal difference).

### ACF and PACF after differencing (inspection)

- **In general:** these suggest the model orders. An ACF that cuts off after lag q suggests an MA(q) term, and a PACF that cuts off after lag p suggests an AR(p) term. At the seasonal lags (7, 14, …): an ACF spike at 7 only, with a PACF that decays across 7, 14, 21, is the classic sign of a seasonal MA(1).
- **Here:**
  - **Seasonal part:** the ACF has a large spike at lag 7 (about −0.48) and little after. The PACF decays across lags 7, 14, 21 and 28 (about −0.42, −0.28, −0.19, −0.17). That is a clear seasonal MA(1).
  - **Ordinary part:** the ACF is +0.31 at lag 1, and the PACF is +0.31 at lag 1 and −0.25 at lag 2. Neither clearly cuts off, so both AR and MA terms are plausible. That justifies testing several candidates instead of choosing one by eye.

### AIC candidate comparison

- **In general:** lower AIC is better. As rules of thumb, an AIC difference under 2 means the models are about equally good, 4–7 means clearly less support for the higher one, and over 10 means essentially no support. AIC can only be compared between models with the same differencing, which is the case here.
- **Here:**
  - The best is (1,1,1)(1,1,1)₇ at 20,816.4. Next is (0,1,1)(1,1,1)₇ at 20,822.9, a difference of 6.5, so the choice is reasonably clear.
  - The three best candidates all include the seasonal AR term, which consistently helps.
  - Models with an AR term but no ordinary MA term, (1,1,0), are the worst.

### Coefficients

- **In general:** these describe how each day's load depends on the previous day and on the same weekday a week earlier. An MA coefficient close to ±1 means the model is at its invertibility limit, which usually means the series was differenced more than it needed.
- **Here:**
  - The ordinary terms (AR −0.22, MA +0.57) and the seasonal AR (+0.17) are all significant and small to moderate in size. They capture short-term carry-over from one day to the next.
  - **The seasonal MA is −0.9999,** right at the limit. It almost exactly cancels the 7-day seasonal difference, so in effect the model treats the weekly pattern as fixed instead of something that drifts. This matches Holt-Winters' γ ≈ 0.
  - It also triggers the "covariance matrix is singular" warning. Because of that, the standard errors in this summary are unreliable; notice σ²'s standard error of 1.7 × 10⁻⁹. Present the coefficient sizes and signs, and don't rely on the p-values.

### σ² (sigma2)

- **In general:** the variance of the one-step-ahead errors. Its square root is the typical size of a one-day-ahead forecast error.
- **Here:** σ² is 1.93 × 10⁷, so the square root is about **4,390 MW**, or about 4.7% of average load. That is the typical miss when forecasting tomorrow, and the uncertainty grows from there.

### Ljung-Box test

- **In general:** tests whether residual autocorrelations up to some lag are all zero. A p-value above 0.05 is what you want: it means no leftover pattern was detected.
- **Here:**
  - In the summary, Q at lag 1 is 0.24 with p = 0.62, so the day-to-day carry-over is fully captured.
  - **(companion analysis)** At lags 7 and 14, p < 0.001, so a small amount of structure is left.

### Residual ACF (inspection)

- **In general:** a well-specified model's residual ACF should show bars inside the shaded band at every lag.
- **Here:**
  - Almost all the bars are inside the band.
  - Small spikes at lags 2 and 5 (about −0.10 to −0.11) just cross it.
  - With about 1,050 residuals, the band is only about ±0.06 wide, so even tiny effects show up as "significant." The leftover structure is statistically detectable but practically minor.

### Residual distribution (Jarque-Bera, skew, kurtosis)

- **Here:**
  - Kurtosis is 5.08 and the Jarque-Bera test is significant, so the residuals have heavy tails.
  - Most days are predicted well, but occasional days (weather events, holidays) are missed by much more than a normal distribution would expect.
  - The 95% interval therefore understates how likely those extreme misses are.

### Heteroskedasticity (H)

- **In general:** tests whether the residual variance changes over time. p > 0.05 means the variance is stable.
- **Here:** H = 0.92 with p = 0.41, so the variance is stable. That's a good result.

### Forecast plot and prediction interval (inspection)

- **In general:** an ARIMA interval should widen as the horizon increases. With both ordinary and seasonal differencing, it widens quickly.
- **Here:**
  - The forecast follows the actual line closely for three weeks, then stays flat when demand rises in week 4, just like Holt-Winters.
  - **(companion analysis)** The interval grows from 17,000 MW wide on day 1 to **136,000 MW** wide on day 28, from about 20,000 to 155,000 MW. It contains all 28 actuals, but by week 4 the range is so wide it's useless.
  - This is honest about how little the model knows a month ahead, and it contrasts with the regression's flat band.

### Test errors and weekly breakdown

- **Here:**
  - MAPE is 2.26% (the best on the test set), ME is +1,504 and RMSE ÷ MAE is 1.67 (the most concentrated errors).
  - **(companion analysis)** By week, MAPE is 1.2%, **0.6%**, 1.5% and 5.7%. It has the best single week of any model and the worst final week.

### Backtest **(companion analysis)**

- Mean MAPE is **11.10%** and the worst window is **30.0%** (Dec–Jan). Both are the weakest of the three.
- It had the lowest error in 3 of 13 windows.

---

## Comparing the models

### Combined forecast plot (inspection)

- Holt-Winters and ARIMA almost overlap for the whole test period.
- The regression runs parallel above them, with the November 1 step clearly visible.
- All three miss the rise in the last 4 days.

**What to say:** the two level-following models agree with each other, and the regression is offset by its month average.

### Test-set ranking

- ARIMA comes first, Holt-Winters a very close second, and the regression third.
- The ARIMA vs Holt-Winters gap is 0.17 percentage points of MAPE and 29 MW of RMSE. **Present it as a tie,** not as a win for ARIMA.

### Accuracy by forecast horizon **(companion analysis)**

Mean MAPE across all 13 backtest windows, split by how far ahead each day was:

| Horizon | Regression | Holt-Winters | ARIMA |
|---|---|---|---|
| Day 1 | 9.21% | 4.08% | **3.54%** |
| Week 1 | **5.99%** | 7.86% | 8.00% |
| Week 2 | **7.71%** | 11.43% | 12.28% |
| Week 3 | **7.54%** | 9.65% | 10.43% |
| Week 4 | **8.14%** | 12.22% | 13.71% |

- **In general:** level-following models are strongest just after the forecast starts, and their accuracy falls off as the horizon grows. Calendar models have the same accuracy at every horizon.
- **Here:**
  - ARIMA and Holt-Winters are far better **for the next day or so**.
  - By the end of the first week, the regression is already ahead on average, and it stays ahead in every later week.
  - The test window, where ARIMA and Holt-Winters stayed accurate for three weeks, was unusually kind to them.

### Robustness over a year **(companion analysis)**

| | Regression | Holt-Winters | ARIMA |
|---|---|---|---|
| Test-set MAPE | 4.48% | 2.43% | **2.26%** |
| Backtest mean MAPE | **7.35%** | 10.29% | 11.10% |
| Backtest worst MAPE | **11.8%** | 25.9% | 30.0% |
| Windows won | 5 | 5 | 3 |

- **In general:** one test window is one sample. If the ranking changes across many windows, the single-window result was partly about timing.
- **Here:**
  - The ranking reverses.
  - Late October to mid-November is one of the flattest periods of the year, which is ideal for models that carry the latest level forward.
  - Across seasonal turns (into winter, out of winter, into summer), those models miss by 14–30%, while the regression never exceeds 12%.

---

## How to present it

A suggested order:

1. **The data and its patterns.** Show the daily series, the 30-day moving average and the two decompositions. Key message: weekly swing of about 7,500 MW, annual swing of about ±20,000 MW, growth of about 3.5% a year.
2. **The three models, and what each assumes:**
   - The regression predicts from the calendar.
   - Holt-Winters and ARIMA carry the latest level forward and add the weekly pattern.
   - Use the Holt-Winters parameters (α ≈ 1, γ ≈ 0) and the ARIMA seasonal MA (≈ −1) to show that both are, in effect, "yesterday's level plus a fixed weekly shape."
3. **Diagnostics, one slide per model:**
   - Regression: R² 0.64, coefficients that make sense, DW 0.37, so its inference isn't reliable.
   - Holt-Winters: parameter interpretation, φ at its limit.
   - ARIMA: ACF/PACF reasoning, AIC choice, clean residual ACF, coefficient at its limit.
4. **The test-set result.** Show the combined forecast plot and error table. ARIMA ≈ Holt-Winters at about 2.3% MAPE, and the regression at 4.5% with a clear bias and the November 1 step.
5. **The twist: robustness.** Show the backtest table and the horizon table. The level-following models win only in flat periods and in the first day or two.
6. **Recommendation and limitations.** See below.

---

## Recommendation

**For forecasting average daily load four weeks ahead, use the time series regression.**

- Across a year of 28-day forecasts it was the most accurate (mean MAPE 7.35% vs 10.29% and 11.10%).
- It was the most reliable: its worst window was 11.8%, vs 26% and 30%.
- Over the year it showed essentially no bias.
- It beats the other two at every horizon beyond the first few days.

**Caveats to state alongside it:**

- On the notebook's single test window it was the weakest (4.48% vs about 2.3%). That window favors the other models, and the backtest shows the result doesn't generalize.
- Its residuals are strongly autocorrelated (DW 0.37). Treat it as a forecasting tool; its p-values and interval are not trustworthy.
- Its forecast jumps at each month boundary, and it can't react to unusual conditions like a cold spell.

**When to choose a different model:**

- **For next-day forecasts, use ARIMA or Holt-Winters.** They are about 2.5 times more accurate one day ahead (3.5–4.1% vs 9.2%). Between the two, ARIMA has slightly better test and day-1 accuracy and provides an interval. Holt-Winters is simpler and did slightly better over the year.
- **If you must judge on the test set alone,** ARIMA wins narrowly. Present it as a tie with Holt-Winters, and point out that the backtest reverses the ranking.

**Biggest limitation for all three:** none uses weather data. Weather drives the remaining error, including the week-4 miss on the test set and the large winter misses in the backtest.

# PJM data

PJM RTO hourly load, actual and forecast, for the 3 years from 2023-11-18 to 2026-11-18.
Pulled from PJM Data Miner 2 (`api.pjm.com`) on 2026-11-18 with RJ's key (`PJM_API_KEY` in `Work\.env`; it is not stored anywhere in this folder).

## Files

| File | Rows | Contents |
|---|---|---|
| `PJM_RTO_load_actual_hourly.csv` | 26,280 | Hourly metered load for the RTO: `hour_beginning_ept`, `hour_beginning_utc`, `actual_load_mw`, `is_verified` |
| `PJM_RTO_load_forecast_vs_actual.csv` | 26,328 | One row per hour: the actual load next to every forecast PJM issued for that hour, one column per issue time |
| `PJM_RTO_load_forecast_all_vintages.csv` | 196,117 | The same forecasts in long form: `hour_beginning_*`, `forecast_made_*` (when PJM issued it), `forecast_load_mw` |

Forecast columns in the side-by-side file: `fcst_D-1_0945` means the forecast issued at 09:45 EPT on the day before the hour's operating day. `fcst_D_0545` means it was issued at 05:45 on the same day, so it only covers the hours after that.
PJM issues forecasts at 05:45, 09:45, 11:45, 17:45 and 23:45 EPT.

## Sources

- **Actual load**: feed `hrl_load_metered` ("Hourly Load: Metered"), `load_area = RTO`.
  - PJM's description: "MW-hour net energy for load as consumed by the service territories within the PJM RTO. Data is supplied by the respective electric distribution companies ... and represents the best quality level of metered load ... company submitted values or PJM generated estimated values substituted where company data is unavailable."
  - It is posted daily at 05:30, about 2 days behind, so the last hour here is 2026-11-16 23:00.
  - "Data adjustments can occur up to 90 days after the actual date."
- **Forecast**: feed `load_frcstd_hist` ("Historical Load Forecasts"), `forecast_area = RTO`. PJM: "Forecasts are provided every six hours starting one day prior to the Effective Date."
- **Not used: `inst_load`**, the "actuals" link from the Data Miner page. PJM: "Loads are calculated from raw telemetry data and are approximate. The displayed values are NOT official PJM Loads." It also keeps only 30 days, so it can't cover 3 years.

## Gaps and quirks (all from PJM's data)

- **Actual:** no missing hours. `is_verified` is False on every row, even in 2023. That flag is the utility's "verified" mark, and PJM hasn't set it on the RTO total.
- **Forecast missing:**
  - 2023-12-09 has no RTO forecast at all.
  - 2023-12-10, 2023-12-25, 2024-01-21 and 2024-06-29 have only same-day forecasts, and none for 00:00-03:00.
- **Spring-forward days** (2024-03-10, 2025-03-09, 2026-03-08): only the 23:45 day-before forecast exists. The 05:45-17:45 day-before ones aren't in the feed. On the day after each one, that same 23:45 forecast also appears, as `fcst_D-2_2345`.
- **Fall-back days** (2024-11-03, 2025-11-02, 2026-11-01): EPT 01:00 appears twice. Use `hour_beginning_utc` to tell the two hours apart or to join files.
- **Latest hours:** 2026-11-17 and 11-18 have forecasts but no actual yet.

## Refresh

From this folder run `python pull_load.py`. It always covers the 3 years ending today.

- Windows that ended more than 100 days ago are read from `raw/` (gzip cache, 1.5 MB). A refresh makes 2 requests, plus 2 more when the start date moves into a new window.
- `--refresh` ignores the cache and re-pulls everything (11 requests).
- Requests go one at a time, 12 s apart (PJM's non-member limit is about 6 a minute), with no retries; any error stops the run.
- `python check.py` re-runs the gap checks offline.

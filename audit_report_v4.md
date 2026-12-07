# Audit report: expanding-window Fed model vs. Polymarket (v4)

Scope: `v4.ipynb`: sections 0–2 of `v3-1.ipynb` (data, cleaning, release-date frame, policy surprise, EDA) are kept as they were, with one change in section 0 (item 5 below), and sections 3–8 are the new backtest. `v3.ipynb` was not used as the base because the penalty window you chose to keep exists only in `v3-1.ipynb`; the v3 daily approach (one training row per meeting and day, 40-day horizon, refit after every announcement) is preserved. All numbers below come from the executed notebook (0 errors, 12 of 12 validation checks passing).

## 1. What the audit of the existing implementation found, and what changed

| # | Finding in v3-1 | Change in v4 |
|---|---|---|
| 1 | **Penalty chosen on 2024 meetings.** The notes said "pre-2024", but the penalty was chosen on all meetings before April 2024 (Polymarket's start), which includes the 2024-01-30 and 2024-03-19 meetings. | The penalty is chosen once, on the 152 meetings announced before 2024-01-01 (validation meetings 2004-11-10 to 2023-12-12), and frozen. An assertion checks that no test meeting enters. |
| 2 | **Penalty grid set after seeing test scores.** The grid (C = 0.001 to 0.1) was widened after the 2024–26 results had been looked at. | One wide grid, fixed in advance: C ∈ {0.0003 … 1} × l1 ratio ∈ {0.1, 0.5, 0.9} (24 candidates). The chosen C = 0.03 is inside it, with l1 ratio 0.5. |
| 3 | **Effective fed funds rate read the same day.** The New York Fed posts day d's rate on the morning of d + 1, so a day-d forecast could use it up to one day early. | Read as of d − 1. The inputs built from it (3 bill and yield gaps, the level, the zero-lower-bound flag, the futures gap) inherit that lag. |
| 4 | **Stale Polymarket quotes were carried forward without limit,** and only "unlisted sub-market" days were audited. | A day is usable only if every sub-market is listed and has a quote observed on that very date. The audit reports unlisted, stale and out-of-range days per meeting. |
| 5 | **A stale cache could label a new meeting "hold".** The loader marked a meeting decided once its end date passed, even if the cached target-rate series did not cover it. | A meeting is decided only if the target series covers the day after its announcement. I refreshed the one stale cached series (`data/fred_DFEDTARU.csv`, backup in the scratchpad): it gained 2026-10-29, which makes the October decision a real "hold" (unchanged 4.00). |
| 6 | Model selection by an online rule, comparisons with the legacy v2 models, robustness variants of the original specification, the 90-day-era notes. | Removed, as requested. v4 keeps one model. Sections 0–2, including the EDA, are kept. |
| 7 | **Rolling refit already existed.** v3-1 also refit after every announcement in 2024–2026 (23 refits), so it did not use one model fitted through 2023. What it froze was the penalty. | Same scheme, kept: after each announcement the decision joins the training data and the model is refit, with the penalty frozen at its pre-2024 minimum. |
| 8 | Scores weighted by day in places; no common eligibility rule across horizons. | Meetings weighted equally everywhere; fixed horizons 30, 14, 7, 1 on the same meetings for both sides; bootstrap resamples whole meetings. |

Not changed: the 29 inputs (25 state inputs, 3 lagged decisions and surprise, days to the meeting), the model family (multinomial logit with elastic net penalty, median fill → winsorize 1%/99% → standardize inside every fit), the 40-day window, the seed.

## 2. Test period

- **Initial training:** the 182 decisions announced before 2024-01-01 (2001-01-30 to 2023-12-12).
- **Test period:** 23 meetings from 2024-01-30 to the meeting of 2026-10-27/28 (announced 2026-10-28): 16 holds, 6 cuts, 1 hike. The model is refit after each announcement (23 refits, 182 to 204 training meetings, 7,280 to 8,160 rows); forecasts cover every day from 40 days before each meeting's first day to the day before it (920 forecasts).
- **Comparison with Polymarket:** the 21 meetings from 2024-04-30 (Polymarket's data start 2024-04-03). The first two test meetings are scored for the model alone.
- **Frozen specification:** C = 0.03, l1 ratio = 0.5 in all 920 test forecasts. At the start of the test the model keeps 26 of 29 inputs (drops `curve_10y_minus_3m`, `core_cpi_yoy_log`, `real_gdp_yoy_log`).

## 3. Leakage checks (all executed in the notebook, section 7)

| Check | Result |
|---|---|
| Inputs are identical when all data after the date is removed (40 random test dates) | PASS, max difference 0 |
| Stock-market inputs recomputed from the price series cut at the date (5 inputs, the trading days among the 40 sampled dates) | PASS, max difference 0 |
| Release-date macro inputs recomputed from the series as published on the vintage day (CPI, core CPI, industrial production; up to 15 random vintages each) | PASS, max difference 0 |
| Lagged decisions and the lagged policy surprise never come from a meeting announced after the row's date, nor from the row's own meeting (asserted on all 8,200 rows) | PASS |
| Each refit trains only on meetings announced before its first forecast date; the training set grows by one meeting per announcement | PASS, 23 refits, 182 to 204 meetings |
| Imputer medians, winsorizing bounds and scaling equal the training-rows statistics (first and last test refit) and differ from all-rows statistics | PASS |
| The penalty was chosen on validation meetings announced before the test period only and is the same in all test forecasts | PASS |
| Best C is inside the candidate grid | PASS (grid 0.0003 to 1) |
| One Polymarket row per meeting and date; usable rows sum to 1 and none was filled with 0 | PASS |
| The realized decision agrees with Polymarket's own resolution at every test meeting | PASS, 21 of 21 |
| Model forecasts exist for every test meeting-day and sum to 1 | PASS, 920 rows |
| Refitting the first test step from scratch reproduces its forecasts | PASS, max difference 7e-6 |

Timing conventions: a forecast date d stands for the evening of d in New York, the time of Polymarket's daily quote. Macro numbers are read from their release day (first prints; log changes recomputed from the vintage as published), market closes and ZQ from the same day, the effective rate from d − 1.

## 4. Polymarket audit and exclusions

- **Unlisted sub-markets:** none. On all 827 quoted days of the 40-day windows every sub-market was already listed, and every meeting has a cut, a hold and a hike market, so no probability was ever treated as 0. The catch-all "Other" is excluded from the normalization.
- **Stale quotes:** 29 of 827 days (3.5%) are excluded: 23 days of the 2026-04-28 meeting (a data gap of up to 9 days), 5 of the 2026-10-27 meeting (up to 2 days) and 1 of the 2026-03-17 meeting. They stay in `forecasts_v4.csv` (with `pm_valid = False`) and are never scored. 798 meeting-days are usable.
- **Normalization:** the raw sum of the quotes of the three classes is between 0.960 and 1.022 on every day, so dividing by it changes a probability by at most about 2%. The comparison uses the normalized probabilities.
- **Not in the comparison:** the two meetings before Polymarket's data start (2024-01-30, 2024-03-19); the 2024-04-30 meeting at the 30-day horizon (its market opened 27 days before); the 2026-04-28 meeting at the 30- and 14-day horizons (stale quotes).
- **Meetings compared at each horizon:** 19 (30 days), 20 (14), 21 (7), 21 (1), the same meetings for both sides. Effect of the stale-quote rule on Polymarket's own log loss: at most 0.013 between the two meeting sets (0.279 with carried quotes, 20 meetings, against 0.292 observed only, 19 meetings, at 30 days; 0.107 against 0.111 at 14 days; identical at 7 and 1 days). The set differs because the rule removes the 2026-04-28 meeting at 30 and 14 days.

## 5. Results (Polymarket-matched meetings; log loss and Brier lower is better; 95% bootstrap intervals over meetings)

| Horizon | Meetings | Log loss: model | Polymarket | Difference [95% CI] | Brier: model / Polymarket | Accuracy: model / Polymarket |
|---|---|---|---|---|---|---|
| 30 days | 19 | 0.758 | 0.292 | +0.466 [0.109, 0.943] | 0.462 / 0.166 | 0.737 / 0.895 |
| 14 days | 20 | 0.622 | 0.111 | +0.511 [0.179, 0.895] | 0.401 / 0.037 | 0.750 / 1.000 |
| 7 days | 21 | 0.533 | 0.087 | +0.446 [0.190, 0.737] | 0.367 / 0.029 | 0.667 / 1.000 |
| 1 day | 21 | 0.487 | 0.051 | +0.437 [0.182, 0.707] | 0.339 / 0.011 | 0.714 / 1.000 |

Daily analysis, meetings weighted equally (every usable day, 21 meetings, 798 meeting-days): log loss 0.601 (model) against 0.166 (Polymarket), difference +0.435 [0.138, 0.807]; Brier 0.383 against 0.080; accuracy 0.739 against 0.948. The gap is about +0.44 from 1–3 days to 31–40 days before the meeting. The model alone on all 23 test meetings: log loss 0.631, 0.545, 0.489, 0.447 at 30, 14, 7 and 1 day.

Reading: Polymarket is better on every metric at every horizon, and the interval of the difference excludes 0 for log loss and Brier at all four horizons. The model's loss is close to or below Polymarket's at several holds (2024-04-30 to 2024-07-30) and above it at others, and far above it at 6 of the 7 moves (log loss at one day: 2.17 against 0.02 at the 2024-09-17 cut, 1.97 against 0.03 at the 2025-09-16 cut, 1.03 against 0.14 at the 2026-09-15 hike). Settle day (descriptive, 80% rule, usable days only): Polymarket settled on the right decision at 20 of 21 meetings and was first at all 7 Fed moves; the model settled on the right decision at 12, at one move (2025-10-28 cut, 18 days out).

Robustness (reported separately, nothing re-tuned): reading every FRED daily series one day late changes the model's log loss at the four horizons to 0.752, 0.624, 0.549 and 0.493 (against 0.758, 0.622, 0.533, 0.487); the largest change of any forecast probability is 0.22, the mean 0.008.

## 6. Limitations

1. **Sample size.** 21 meetings compared, 7 Fed moves, 1 hike. Intervals from 21 meetings are wide, and percentile bootstrap intervals can be too narrow in samples this small. The differences rest mainly on the moves.
2. **Prior exposure to the test period.** The input set, the model family and the 40-day window were developed in earlier versions of this project while the 2024–2026 results were visible. v4 changes none of them and chooses the penalty only on pre-2024 data, but that earlier exposure cannot be undone; the clean out-of-sample test is the meetings after 2026-10-28 (next: 2026-12-08).
3. **Release timing is approximate.** First-print dates come from FRED/ALFRED vintage dates, which can differ from the actual release time by up to a day. Daily yields and spreads are read on the day they refer to (published at the close); the one-day-late check above bounds the effect (≤ 0.016 log loss, at most 0.22 in a probability).
4. **Horizon definition.** The horizon counts days to the meeting's first day. For two-day meetings the announcement comes one day later, so "1 day before" is two days before the announcement, for both sides.
5. **Missing policy surprise.** The lagged policy surprise is empty for 39% of test rows (the previous meeting was announced in the last three days or on the first trading day of a month, or its ZQ price was missing). It is filled with the training median, fitted inside each refit.
6. **Polymarket coverage.** Quotes are daily prices; a day without a quote is excluded, not interpolated. The 30-day horizon loses the meetings whose market opened later or has a data gap.
7. **Elastic net coefficients move** between refits; the model's input list is not a stable finding.
8. **Data cutoff.** The target-rate series runs to 2026-10-29; other daily series to 2026-10-27 or 28. Re-running later, with a stale cache, leaves newer meetings unresolved (by the new guard) rather than mislabeled.

## 7. Files

- `v4.ipynb`: runnable notebook (about 7 to 8 minutes offline with the cached `data/` folder; the expanding-window fits dominate). Sections 0–2 as in v3-1; sections 3–8 new.
- `outputs/forecasts_v4.csv`: 920 rows (23 meetings × 40 days): `forecast_date`, `meeting_date`, `announcement_date`, `days_to_meeting`, `actual_outcome`, `training_meetings`, `training_rows`, `penalty_C`, `penalty_l1_ratio`, model probabilities, matched Polymarket probabilities (empty where Polymarket has none or the quote is not usable), `pm_raw_sum`, `pm_n_submarkets`, `pm_all_listed`, `pm_max_quote_age_days`, `pm_sum_within_5pct`, `pm_valid`, `in_comparison`.
- `outputs/results_by_horizon_v4.csv`: the table of section 5 with bootstrap intervals for each side and for the difference.
- `outputs/results_daily_buckets_v4.csv`: the daily analysis by days-to-meeting bucket, meetings weighted equally.
- `outputs/polymarket_audit_v4.csv`: per-meeting audit of the quotes.
- `audit_report_v4.md`: this report.

# Who Knows First? Macro Data vs. Polymarket on FOMC Rate Decisions

Columbia University, M.S. in Statistics: Advanced Data Analysis capstone (Group 24, Brandon Wei and Carter Hsu, December 2026).

**Question.** Before each FOMC meeting, does a model built only from public macroeconomic and market data put high probability on the right decision (cut, hold or hike) earlier than Polymarket, a prediction market on the same decision?

**Final report:** [`report/Who_Knows_First_Report_Final.docx`](report/Who_Knows_First_Report_Final.docx)

## Main results (21 meetings, April 2024 to October 2026)

| Log loss, 1 day before the meeting | |
|---|---|
| Polymarket | 0.05 |
| XGBoost | 0.37 |
| Elastic-net multinomial logit | 0.49 |
| Random forest | 0.53 |

- Polymarket was more accurate than every model at 30, 14, 7 and 1 day before the meeting; every gap has a 95% bootstrap interval (over meetings) above zero.
- Polymarket settled on the correct decision first at all 7 meetings where the Fed moved.
- The models do well on holds but miss turning points, most clearly the first cut after a pause in September 2024.
- The sample is small (21 meetings, 7 moves, 1 hike), so the results are descriptive of this period.

## Data and method

- **205 scheduled FOMC meetings (2001–2026)** labelled cut / hold / hike from the Fed's target rate.
- **Real-time inputs:** macro series (CPI, core PCE, jobs, industrial production, sentiment, GDP) taken from FRED vintages (ALFRED) as first published and used only from their release day; daily rates, credit spreads, stocks and VIX; fed funds futures and the Kuttner (2001) policy surprise.
- **Polymarket:** daily prices of every outcome from the public Gamma and CLOB endpoints, matched to the model on identical days.
- **Model:** elastic-net multinomial logit on 29 inputs, 40 daily rows per meeting, penalty chosen on pre-2024 meetings only and frozen, refit after every announcement (walk-forward, no look-ahead).
- **Evaluation:** log loss, Brier score and accuracy at fixed horizons; meeting-level bootstrap intervals; an 80% "settle day" race.

## Repository

| Path | Contents |
|---|---|
| `report/` | Final report |
| `capstone_v4.ipynb` | Notebook for the elastic-net logit analysis (data, cleaning, EDA, model, comparison with Polymarket, validation checks) |
| `data/` | Cached raw downloads, so the notebook reruns offline |
| `outputs/` | Forecasts and result tables (`*_v4.csv`) |
| `figures/` | Figures, including one per test meeting |
| `audit_report_v4.md` | Audit of the v4 analysis |
| `literature.md`, `references.md` | Literature notes and references |

The random forest and XGBoost results in the report come from a later notebook version that is not included here; this notebook covers the logit, whose results are unchanged.

## Running it

```bash
pip install -r requirements.txt
jupyter notebook capstone_v4.ipynb
```

With the cached `data/` folder no key is needed. To download FRED data from scratch, get a free API key from fred.stlouisfed.org and set it first:

```bash
export FRED_API_KEY=your_key_here
```

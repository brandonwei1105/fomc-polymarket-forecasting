# Literature considered in the project

Combined from the "Literature to review" section of `v1-1 .ipynb` (the only notebook with a reading list) and the works cited in `v2.ipynb`, `v3.ipynb` and `conclusion.md`. Part C lists methods the notebooks use without citing them yet. **Verified, correctly formatted citations (APA 7) are in [references.md](references.md); use that file for the report.** This file keeps the reasoning for why each work is relevant. Two details in earlier versions of this list were wrong and are corrected below: Kauppi & Saikkonen's pages (777–791) and the Sahm (2019) entry.

## A. Cited or used in the current notebooks (v2, v3, v3-1)

| Reference | Where it is used |
|---|---|
| Kuttner, K. N. (2001). Monetary policy surprises and interest rates: Evidence from the Fed funds futures market. *Journal of Monetary Economics*, 47(3), 523–544. | Section 1.8: the Fed policy surprise (actual minus ZQ-implied change, day-of-month adjustment; next-month contract needed for the last days of a month) |
| Taylor, J. B. (1993). Discretion versus policy rules in practice. *Carnegie-Rochester Conference Series on Public Policy*, 39, 195–214. | Section 2.0: the Taylor-rule gap feature in the first-draft EDA |
| Sahm, C. (2019). *Direct stimulus payments to individuals* [Policy proposal]. The Hamilton Project, Brookings Institution. | Section 2.0: the Sahm-rule gap feature (named in the variable dictionary, not cited) |
| Zou, H., & Hastie, T. (2005). Regularization and variable selection via the elastic net. *Journal of the Royal Statistical Society: Series B*, 67(2), 301–320. | Sections 3.2–3.3 and 4: the elastic net penalty and the variable path (4.8 in v3-1) |
| Kauppi, H., & Saikkonen, P. (2008). Predicting U.S. recessions with dynamic binary response models. *The Review of Economics and Statistics*, 90(4), 777–791. | Sections 3.4 and 4: the "dynamic" in the dynamic multinomial logit (lagged outcomes `prev_move`, `prev_move_2` as inputs). Not cited in the notebooks yet |

## B. Reviewed in v1-1, not cited in the current notebooks

**Prediction markets and the Fed**
- Diercks, A. M., Katz, J. D., & Wright, J. H. (2026). *Kalshi and the Rise of Macro Markets*. Finance and Economics Discussion Series 2026-010, Federal Reserve Board. The closest paper to ours: Kalshi's day-before FOMC forecasts beat fed funds futures.
- Wolfers, J., & Zitzewitz, E. (2004). Prediction markets. *Journal of Economic Perspectives*, 18(2), 107–126. Why market prices aggregate information.
- Wolfers, J., & Zitzewitz, E. (2006). *Interpreting Prediction Market Prices as Probabilities*. NBER Working Paper 12200. Justifies reading a yes-share price as a probability.
- Snowberg, E., Wolfers, J., & Zitzewitz, E. (2013). Prediction markets for economic forecasting. In *Handbook of Economic Forecasting*, Vol. 2A. Survey covering macro-event markets.

**Market-based policy expectations**
- Gürkaynak, R. S., Sack, B. P., & Swanson, E. T. (2007). Market-based measures of monetary policy expectations. *Journal of Business & Economic Statistics*, 25(2), 201–212. Fed funds futures are the best market predictor at short horizons.
- Piazzesi, M., & Swanson, E. T. (2008). Futures prices as risk-adjusted forecasts of monetary policy. *Journal of Monetary Economics*, 55(4), 677–691. Futures contain risk premia; the same may apply to Polymarket.
- Bauer, M. D., & Swanson, E. T. (2023). A reassessment of monetary policy surprises and high-frequency identification. *NBER Macroeconomics Annual*, 37. Policy surprises are predictable from macro and stock data, which bears on our `prev_surprise` input.

**Models of Fed decisions**
- Hamilton, J. D., & Jordà, Ò. (2002). A model of the federal funds rate target. *Journal of Political Economy*, 110(5), 1135–1167. Timing and direction of target changes; motivates the dynamic model.
- Brant, R. (1990). Assessing proportionality in the proportional odds model for ordinal logistic regression. *Biometrics*, 46(4), 1171–1178. Used for the ordered probit of v1, which v2 and v3 no longer use.
- Domingos, P., & Pazzani, M. (1997). On the optimality of the simple Bayesian classifier under zero-one loss. *Machine Learning*, 29, 103–130. Used for the naive Bayes comparison of v1, no longer in the notebooks.

**Stocks and the Fed**
- Bernanke, B. S., & Kuttner, K. N. (2005). What explains the stock market's reaction to Federal Reserve policy? *Journal of Finance*, 60(3), 1221–1257.
- Lucca, D. O., & Moench, E. (2015). The pre-FOMC announcement drift. *Journal of Finance*, 70(1), 329–371.
- Cieslak, A., Morse, A., & Vissing-Jorgensen, A. (2019). Stock returns over the FOMC cycle. *Journal of Finance*, 74(5), 2201–2248.
- Cieslak, A., & Vissing-Jorgensen, A. (2021). The economics of the Fed put. *Review of Financial Studies*, 34(9), 4045–4089. Stock declines predict Fed easing: the reason the stock inputs might carry signal.

**Still missing:** v1-1 says to add "the ML papers we reviewed (the XGBoost and LightGBM ones)". Their titles are not recorded in any notebook.

## C. Methods the notebooks use but do not cite yet (candidates)

- Real-time data (sections 1.7, 2.0): Croushore, D., & Stark, T. (2001). A real-time data set for macroeconomists. *Journal of Econometrics*, 105(1), 111–130.
- Scoring (log loss, Brier; sections 3–4): Brier, G. W. (1950). Verification of forecasts expressed in terms of probability. *Monthly Weather Review*, 78(1), 1–3; and Gneiting, T., & Raftery, A. E. (2007). Strictly proper scoring rules, prediction, and estimation. *Journal of the American Statistical Association*, 102(477), 359–378.
- Bootstrap over meetings (3.4, 4.6): Efron, B. (1979). Bootstrap methods: another look at the jackknife. *Annals of Statistics*, 7(1), 1–26.
- Regularization path (4.8 in v3-1): Friedman, J., Hastie, T., & Tibshirani, R. (2010). Regularization paths for generalized linear models via coordinate descent. *Journal of Statistical Software*, 33(1), 1–22.
- Separation in unpenalized logits (3.4): Firth, D. (1993). Bias reduction of maximum likelihood estimates. *Biometrika*, 80(1), 27–38.
- Robust standard errors (section 6, HC1): White, H. (1980). A heteroskedasticity-consistent covariance matrix estimator and a direct test for heteroskedasticity. *Econometrica*, 48(4), 817–838.
- Assumption tests (2.3): Shapiro, S. S., & Wilk, M. B. (1965), *Biometrika*, 52(3–4), 591–611; Brown, M. B., & Forsythe, A. B. (1974), the median-centred Levene test, *JASA*, 69(346), 364–367; Welch, B. L. (1951), *Biometrika*, 38(3/4), 330–336; Kruskal, W. H., & Wallis, W. A. (1952), *JASA*, 47(260), 583–621.

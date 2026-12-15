# Forecasting CPI and Market Volatility

**ECON 5200 · Causal Machine Learning & Applied Analytics · Lab 21**

## Objective

I found and repaired three errors in an analyst's ARIMA forecast of U.S. consumer prices, modelled the volatility of S&P 500 returns with a GARCH(1,1), and compared forecasters fairly with an expanding-window backtest.

## Methodology

- Pulled U.S. CPI (FRED CPIAUCNS, not seasonally adjusted, monthly, 2000 to June 2026) as published on 9 October 2026. October 2025, which BLS never published, was filled in from its two neighbours.
- Diagnosed the analyst's three steps: the choice of d from an ADF test, the Ljung-Box check of the residuals, and the 24-month forecast.
- Repaired the pipeline with the ADF decision the right way round (d = 1), a SARIMA(2,1,1)(1,1,1,12), and a Ljung-Box test that drops the start-up residuals and counts the estimated terms. I checked that the repaired test rejects a random walk first.
- Fitted a GARCH(1,1) with a constant mean to 6,287 daily S&P 500 log returns (2000 to 2024) and turned its parameters into the half-life of a volatility shock.
- Wrote `backtest_expanding_window`, which scores a forecaster by MAE and MASE at every forecast origin using only the past, and shipped it in `forecast_evaluation.py`.
- Backtested a seasonal naive forecast, an ARIMA(2,1,1) and the SARIMA with a 12-month horizon from each June, 2015 to 2025.

## Key Findings

**The analyst's pipeline had three errors.** The ADF decision was reversed: a p-value of 0.9571 cannot reject a unit root, but the code called CPI stationary and set d = 0. The model then rebuilt the unit root itself, with AR coefficients summing to about 1. The Ljung-Box check passed everything with p = 1.0000, even a random walk whose residuals are correlated at 0.36 a year apart, because the first residual is a huge start-up error that swamps the test. And the model had no seasonal part, so it forecast the same change in CPI for every month of 2027.

**The repair fixes the seasonality but not every residual pattern.** The SARIMA's 2027 forecast follows CPI's usual monthly pattern, with large rises early in the year and small or negative changes in November and December. Its Ljung-Box p-values are 0.0144 at lag 12 and 0.0183 at lag 24, so some structure is still left. On one year (July 2024 to June 2025), the SARIMA had a MASE of 0.3112 against 1.3623 for the seasonal naive forecast.

**Volatility shocks fade slowly.** The GARCH(1,1) estimates were α = 0.1197 and β = 0.8629, a persistence of 0.9826 and a half-life of 39.5 trading days. About a third of the March 2020 spike in variance was still expected to be there three months later. The model's long-run volatility is 1.1628% a day, against a sample standard deviation of 1.2235%.

**Over eleven origins the SARIMA wins, but one year dominates the mean.** Mean MASE was 0.4719 for the SARIMA, 0.6178 for the ARIMA(2,1,1) and 1.6324 for the seasonal naive forecast. The seasonal part cut mean MASE by about 24% and won at 8 of the 11 origins. All three did worst from June 2021, before the inflation surge of 2021–22. Without that origin, the SARIMA's mean MASE falls to 0.3393, so I would report the median and the worst origin beside the mean.

## Repository Contents

| File | Description |
|---|---|
| `lab-ch21-diagnostic.ipynb` | Full lab notebook with rendered output and my answers |
| `src/forecast_evaluation.py` | `compute_mase`, `seasonal_naive`, `sarima_forecaster` and `backtest_expanding_window` |

## Data

- FRED series CPIAUCNS up to June 2026, as published on 9 October 2026. Running the notebook needs a FRED API key.
- S&P 500 daily closes, 2000 to 2024, from a saved copy in the course repository, checked by its MD5 fingerprint.

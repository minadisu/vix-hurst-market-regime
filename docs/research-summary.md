# Research Brief

**Title:** *Identifying Risk-Recovery Regimes in the S&P 500 with VIX Dynamics and the DFA-Hurst Exponent*  
**Status:** Preliminary undergraduate empirical research; not published or peer reviewed.

## Abstract

This study examines whether the persistence of changes in option-implied volatility provides incremental information about equity-market risk conditions. A rolling detrended fluctuation analysis (DFA) exponent is estimated from daily changes in log(VIX), using a 90-trading-day main window, and combined with S&P 500 trend and VIX-state indicators. Using daily observations from 2000 to 2024, the analysis evaluates conditional signals, forward 22- and 60-trading-day outcomes, and nested regression specifications. In the bear-market subsample, the adjusted R² for 60-day forward S&P 500 returns rises from 11.01% in the market-and-VIX specification (M2) to 17.55% after adding VIX-Hurst terms (M3). Supplementary allocation and cross-asset exercises illustrate possible applications but do not validate a tradable forecasting rule. The findings are in-sample and require dependence-aware inference and out-of-sample testing.

## Research question

Does a measure of **volatility persistence** add information beyond conventional equity-market and VIX level/direction variables, conditional on weak equity-market states? The study is not designed as a universal market-bottom prediction model.

## Data and model design

| Component | Specification |
|---|---|
| Main period | Daily observations, 2000–2024 |
| Equity series | S&P 500 price level, returns, moving-average gaps, trailing volatility and drawdowns |
| Volatility series | VIX level, rolling quantiles, and five-/22-day changes |
| Persistence measure | DFA slope of Δlog(VIX), using rolling 45-/60-/90-/120-day windows; 90 days is the main specification |
| Composite state | S&P 500 below MA200; VIX above its trailing 252-day 80th percentile; five-day VIX change below zero; Hurst(90d) above 0.5 |
| Outcomes | Forward 22-/60-day returns, VIX changes, realized volatility, downside-path measure, and recovery classifications |
| Nested models | M1: market controls; M2: M1 plus VIX measures; M3: M2 plus VIX-Hurst terms |

The `mdd_fwd` variable in the scripts measures the *minimum future return relative to the starting price*. It is not the conventional peak-to-trough maximum drawdown.

## Selected results

1. **Hurst distribution:** The reported 90-day DFA-Hurst mean is **0.5402** across 5,978 retained observations; **64.84%** of estimates exceed 0.5.
2. **Composite-state frequency:** The bear/high-VIX/falling-VIX/high-Hurst state occurs on **170 days (2.84%)**. The bear/high-VIX/rising-VIX/high-Hurst state occurs on **225 days (3.76%)**.
3. **Nested-model fit:** In the bear-market subsample, adjusted R² for 60-day forward S&P 500 returns is **11.01% for M2** and **17.55% for M3**. AIC changes from **−2881.91** to **−3008.35**.
4. **Descriptive group differences:** The composite high-and-falling-VIX/high-Hurst signal has a reported mean 60-day forward log return of **5.15%**, compared with **−0.62%** for other bear-market observations. The corresponding high-and-rising-VIX/high-Hurst signal has a mean of **5.18%**. Thus, the reported means do not show a meaningful advantage for the falling-VIX state over the rising-VIX state. These are descriptive comparisons with overlapping forward windows, not matched Hurst-group tests.
5. **Allocation illustration:** The dynamic strategy reports an annualized return of **3.91%**, annualized volatility of **10.83%**, and maximum drawdown of **−34.43%**, versus **6.43%**, **19.29%**, and **−56.78%** for buy-and-hold. Lower volatility is accompanied by lower return and lower average exposure; this is not evidence of alpha.

See the [reported tables](../results/tables/) and [nine figures](../results/figures/).

## Interpretation and further work

The project evaluates a conditional state-identification question and compares nested M1–M3 specifications. The results should be interpreted cautiously. The following checks are important:

- Compare **Hurst > 0.5** with **Hurst ≤ 0.5** within the same bear/high-VIX/falling-VIX state to isolate the incremental information associated with Hurst.
- Account for serial dependence and overlapping forward windows using suitable HAC/event-level procedures or block bootstrap methods. The reported OLS regressions use HAC covariance, but the reported Welch group tests do not.
- Conduct chronologically separated out-of-sample evaluation with stronger benchmark models; avoid selecting thresholds using the full evaluation sample.
- Test alternative Hurst windows and estimators, and distinguish downside relative to the signal-date price from conventional peak-to-trough drawdown.

This brief is a standalone overview linked to the research code and reported outputs. It is not a substitute for peer review.

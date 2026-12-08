# Identifying Risk-Recovery Regimes in the S&P 500
### An Empirical Study of VIX Dynamics and the DFA-Hurst Exponent

**Project type:** Undergraduate empirical research  
**Sample period:** 2000–2024  
**Status:** Preliminary, in-sample analysis; not peer reviewed  
**Tools:** Python, pandas, NumPy, SciPy, statsmodels, Matplotlib

## Overview

This project examines whether the persistence of changes in option-implied volatility contains information about equity-market risk conditions beyond conventional market and VIX indicators. A rolling detrended fluctuation analysis (DFA) exponent is estimated from daily changes in log(VIX), then combined with S&P 500 trend and VIX-state variables to identify conditional market regimes.

The objective is **risk-state identification**, not precise market-bottom prediction or a claim of a profitable trading strategy.

## Research design

- **Equity-market state:** S&P 500 level relative to its 200-day moving average.
- **VIX state:** VIX relative to its trailing 252-day 80th percentile, together with its five-day change.
- **Volatility persistence:** Rolling DFA exponent of Δlog(VIX), estimated over 45-, 60-, 90- and 120-trading-day windows. The 90-day window is the main specification.
- **Composite state:** S&P 500 below its 200-day moving average, VIX above its trailing 252-day 80th percentile, VIX falling over five days, and the 90-day DFA exponent above 0.5.
- **Evaluation:** Forward 22- and 60-trading-day outcomes; nested regression models (M1: market controls; M2: market controls plus VIX measures; M3: M2 plus VIX-Hurst terms); supplementary allocation and cross-asset analyses.

## Selected in-sample findings

| Evidence | Reported result |
|---|---|
| Bear-market regression, 60-day forward S&P 500 returns | Adjusted R² rises from **11.01% (M2)** to **17.55% (M3)** |
| Composite high-and-falling-VIX/high-Hurst state | **170 observations (2.84%)** |
| Mean 60-day forward log return on the composite-signal days | **5.15%**, compared with **−0.62%** on other bear-market days |
| Mean 60-day forward log return for the high-and-rising-VIX/high-Hurst state | **5.18%** |

The two composite states have similar mean forward returns (5.15% and 5.18%). The descriptive comparison therefore does **not** establish that a falling VIX signal outperforms a rising VIX signal. The comparison with other bear-market days is also not a matched high- versus low-Hurst test, and the forward-return observations overlap.

## Illustrative allocation exercise

The reported dynamic-allocation backtest has an annualized return of **3.91%**, annualized volatility of **10.83%**, and maximum drawdown of **−34.43%**. The buy-and-hold benchmark reports **6.43%**, **19.29%**, and **−56.78%**, respectively. The lower volatility coincides with lower return and lower average market exposure; these results do not demonstrate alpha or out-of-sample investability.

## Selected figures

**Figure 1. S&P 500, VIX, DFA-Hurst estimates and composite signals**

<img src="results/figures/Figure1_spx_vix_hurst_signals.png" alt="S&P 500, VIX, DFA-Hurst estimates and composite signals" width="760">

**Figure 4. Nested-model AIC comparison**

<img src="results/figures/Figure4_model_aic_comparison_60d.png" alt="In-sample AIC comparison for the full sample and bear-market subsample" width="760">

**Figure 6. Illustrative strategy drawdowns**

<img src="results/figures/Figure6_strategy_drawdown.png" alt="Buy-and-hold and dynamic-allocation strategy drawdowns" width="760">

[All nine figures](results/figures/) · [All seven result tables](results/tables/)

## Repository structure

| Path | Contents |
|---|---|
| [`src/`](src/) | Main empirical analysis, supplementary strategy application, and optional gold/oil extension |
| [`results/figures/`](results/figures/) | Nine reported research figures |
| [`results/tables/`](results/tables/) | Seven reported result tables in CSV format |
| [`data/`](data/) | Input price and volatility-index data; review the data notes before redistribution |
| [`docs/research-summary.md`](docs/research-summary.md) | Standalone English research brief |
| [`docs/reproducibility.md`](docs/reproducibility.md) | Environment, data dependencies, execution instructions, and verification status |

## Running the scripts

Python 3 is required. The scripts retrieve VIXCLS, GVZCLS and OVXCLS from FRED and therefore require an internet connection.

```bash
python -m pip install -r requirements.txt
python src/01_main_spx_vix_hurst_empirical.py
python src/02_strategy_application.py
python src/03_gold_oil_extension_optional.py
```

Generated files are written to `outputs/`, which is excluded from Git. Previously reported tables and figures are stored under `results/`.

## Limitations

- The reported results are in-sample. A chronological out-of-sample evaluation has not been completed.
- The forward 22- and 60-day outcomes overlap. The regression specifications use HAC covariance, but the reported descriptive group tests use ordinary Welch tests and do not fully address serial dependence.
- The composite-signal comparison does not isolate the incremental contribution of Hurst. A conditional comparison of Hurst-above-0.5 and Hurst-at-or-below-0.5 observations within the same bear/high-VIX/falling-VIX state is still needed.
- The variable `mdd_fwd` measures the minimum future return relative to the signal-date price; it is not the conventional peak-to-trough maximum drawdown.
- Strategy results depend on exposure rules, transaction-cost assumptions and benchmark comparability. They should be treated as illustrative rather than as evidence of a deployable strategy.
- The supplied input data and their redistribution permissions have not been independently verified. See [Data](data/README.md) and the [reproducibility guide](docs/reproducibility.md).

This repository documents an empirical research project and is not investment advice.

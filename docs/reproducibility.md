# Reproducibility and Usage

## 1. Scope

The repository contains three research scripts. The directory layout uses project-relative input and output paths. The scripts retain the reported statistical specifications and strategy rules; the reported outputs have not yet been independently reproduced through a complete end-to-end run.

| Script | Role | Generated output |
|---|---|---|
| `src/01_main_spx_vix_hurst_empirical.py` | Main S&P 500/VIX-Hurst empirical analysis | `outputs/main_empirical/` |
| `src/02_strategy_application.py` | Supplementary S&P 500 strategy application | `outputs/strategy/` |
| `src/03_gold_oil_extension_optional.py` | Optional gold/oil extension | `outputs/gold_oil/` |

## 2. Environment setup

From the repository root (Python 3 recommended):

```bash
python -m venv .venv
python -m pip install -r requirements.txt
```

Activate the virtual environment before running the scripts. Dependencies include NumPy, pandas, SciPy, statsmodels and Matplotlib. The requirements file lists package names but does not pin or certify exact tested versions.

## 3. Input data

- `data/spx.csv`: S&P 500 historical price data.
- `data/GLD.csv` and `data/USO.csv`: gold and oil ETF price data.
- `data/GVZCLS.csv` and `data/OVXCLS.csv`: local reference copies of the gold and oil volatility indices.

The scripts retrieve `VIXCLS` from FRED for scripts 01 and 02. Script 03 retrieves `GVZCLS` and `OVXCLS` from FRED as well; it does not currently use the local copies in `data/`. An internet connection is therefore required for the volatility-index series.

The supplied CSV files may extend through 2025, but the scripts set `END_DATE = "2024-12-31"`. The main study begins in 2000; the asset extension begins in 2009.

## 4. Run

```bash
python src/01_main_spx_vix_hurst_empirical.py
python src/02_strategy_application.py
python src/03_gold_oil_extension_optional.py
```

The scripts write CSV files and figures to subdirectories of `outputs/`, which Git ignores. The previously reported tables and figures are stored under `results/`. Do not replace these reported outputs with newly generated files without checking for differences in data, sample periods and code versions.

## 5. Verification status

- **Available:** Three source scripts, five supplied CSV files, reported Tables 1–7 and Figures 1–9.
- **Checked:** Repository file presence, project-relative path definitions and source-code syntax.
- **Not yet verified:** Complete end-to-end execution with live FRED data, numerical reproduction of all reported tables and figures, exact dependency versions, and out-of-sample forecasting performance.

## 6. Methodological cautions

1. **Overlapping forward outcomes:** Forward 22- and 60-day observations overlap. Group comparisons use ordinary Welch t-tests and may understate uncertainty. The regression specifications use HAC covariance with 22-/60-day lags.
2. **No isolated Hurst control group:** Composite-signal observations are compared with other bear-state observations, not with conditionally matched observations where Hurst is at or below 0.5.
3. **In-sample analysis:** Differences in AIC and adjusted R² do not establish out-of-sample predictive value.
4. **Downside measure:** Forward `mdd_fwd` is the minimum cumulative return relative to the initial signal-date price; it is not the conventional within-window peak-to-trough maximum drawdown.
5. **Strategy comparability:** Index-level backtests, cash weights, transaction-cost assumptions and differences in average exposure limit the interpretation of strategy comparisons.

## 7. Data sharing

The upstream sources, price-adjustment conventions and redistribution permissions for the supplied market data have not been independently verified. Check the original providers' terms before redistributing raw data. The repository does not include the full thesis.

# Data

This directory contains five CSV files supplied as research inputs. Values and observation ordering have been retained, and filenames have been normalized for this project.

| File | Series | Available dates | Format |
|---|---|---|---|
| `spx.csv` | S&P 500 OHLCV | 2000-01-03 to 2025-12-31 | Ascending dates |
| `GLD.csv` | Gold ETF | 2009-01-02 to 2025-12-31 | Descending dates; formatted fields |
| `USO.csv` | Oil ETF | 2009-01-02 to 2025-12-31 | Descending dates; formatted fields |
| `GVZCLS.csv` | Gold volatility index | 2008-07-01 to 2025-12-31 | Some missing observations |
| `OVXCLS.csv` | Oil volatility index | 2008-01-02 to 2025-12-31 | Some missing observations |

## Usage

The supplied price and volatility-index files extend into 2025; the empirical scripts use observations no later than 2024-12-31. The primary S&P 500 study begins in 2000, while the GLD/USO extension begins in 2009.

**VIXCLS is not included as a local CSV.** The main and strategy scripts download VIXCLS from FRED when executed. The gold/oil script also downloads GVZCLS and OVXCLS from FRED rather than reading the local copies in this directory.

## Provenance and permissions

These are user-supplied research inputs. Their precise upstream price-adjustment conventions, data quality and redistribution permissions have not been independently verified. Check the original providers' terms before redistributing these files.

For execution details, see the [reproducibility guide](../docs/reproducibility.md).

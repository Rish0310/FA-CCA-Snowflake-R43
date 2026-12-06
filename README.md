# Financial Analytics (BCB701) – CCA: Equity Portfolio Analysis in Snowflake

**Rishika Gitta · USN 1BY23CB043 · Roll number R = 43**
BMS Institute of Technology and Management · CSBS · Semester VII · AY 2026–27

## Assignment derived from R = 43
- **Basket** (index = (43 + 13k) mod 67): APOLLOHOSP, BOSCHLTD, HDFCBANK, HCLTECH, ADANIENT
- **Crypto:** XRP-USD · **Benchmark:** NIFTY 50 (^NSEI)
- **Parameters:** Rf 6.3% · VaR 95%, 6-day horizon · max weight 45% · credit PD 4%, LGD 30%, EAD ₹6 lakh
- **Window:** 1 Nov 2022 – 31 Oct 2025 (daily)

## Files
| File | Purpose |
|---|---|
| [`CCA_R43_worksheet.sql`](CCA_R43_worksheet.sql) | All Snowflake SQL: setup, loading (stage + COPY INTO), cleaning, log returns, descriptive stats, correlation, covariance, beta, rolling volatility, VaR / Expected Shortfall, credit expected loss, 3-sigma anomaly detection, crypto comparison (Parts A–G) |
| [`CCA_R43_charts_and_portfolio.py`](CCA_R43_charts_and_portfolio.py) | Python charts (base-100, correlation heatmap, candlestick, distributions, rolling volatility, crypto vs stocks) and the 50,000-portfolio simulation with a 45% weight cap (min-variance and max-Sharpe) |
| [`all_prices.csv`](all_prices.csv) | Raw daily OHLCV data for all 7 instruments from Yahoo Finance (5,548 rows) |

## How to run
1. **Snowflake:** upload `all_prices.csv` to the stage `@FA_DB.MARKET.RAW_STAGE`, then run `CCA_R43_worksheet.sql` top to bottom with *Run All*.
2. **Python:** `pip install pandas numpy scipy matplotlib`, then `python CCA_R43_charts_and_portfolio.py` in this folder. Charts are written to `figs/`.

# Research Log — Last Run: 2026-12-25 07:35 ET (pre-market)

**US market CLOSED today (Christmas). Next session: Mon 2026-12-28. No orders today.**
Data = Thu 2026-12-24 close (shortened session). Market-open must not use this log on Monday; Monday's pre-market run replaces it.

## Account Snapshot
- Equity: $100,000.00 (paper, ACTIVE) | Cash: $100,000.00 | Buying power: $400,000.00
- Open P&L: $0.00 | Open positions: 0 / 5

## Global Gate
| Indicator | Value | Rule | Status |
|---|---|---|---|
| SPX Monthly RSI | 67.51 | > 60 | pass |
| SPX Weekly RSI | 50.68 | > 50 | pass (0.68 margin) |
| VIX | 14.82 | < 25 | pass |
| DXY 20d change | +1.97% | < 3% | pass |
| 10Y yield | 5.028% (+0.09 / 20d) | commentary | above 5% |

**Verdict: PASSED** (thin margin on weekly RSI). S&P 500 close 7,430.93.

## Event Risk
- FOMC raised rates 25bp to 4.00-4.25% on 2026-12-09 and signalled further hikes. No Fed meeting within 3 days.
- Holiday week: thin volume, which affects P8 and P10 readings.

## Risk Factors
- No sector ETF has weekly RSI > 60, so **P2 fails for every stock** (max attainable 8/10, or 6/8 for Advance GFS).
- 10Y above 5% with the Fed tightening.
- INVH (ex-div 12-29) and HST (ex-div 12-31): the price drop on ex-date can trip a tight stop.
- No held positions.

## Data Notes
- yfinance was not installed at run start; the first macro read returned nothing (gate showed a false FAILED). Installed from requirements.txt and re-run.
- The scanner's Wikipedia S&P 500 fetch gets HTTP 403 with its default user agent. This run used an out-of-repo wrapper with a generic user agent: 521 tickers, 0 errors. **The repo code is not fixed.**
- Alpaca returned HTTP 429 on many requests; those tickers used the yfinance fallback.

## Scanner Output — 521 scanned, 0 errors, 49 filtered

### Sector ETFs
| ETF | Weekly RSI | Monthly RSI |
|---|---|---|
| XLK | 47.19 | 60.92 |
| XLF | 51.81 | 71.33 |
| XLV | 58.57 | 69.87 |
| XLE | 51.12 | 65.87 |
| XLY | 54.43 | 71.8 |
| XLP | 55.15 | 64.65 |
| XLI | 50.28 | 68.41 |
| XLB | 46.69 | 55.36 |
| XLU | 51.75 | 59.25 |
| XLRE | 57.63 | 64.66 |
| XLC | 59.63 | 66.67 |

### GFS (0)
None.

### ADVANCE GFS (22)
| Ticker | Sector | M-RSI | W-RSI | D-RSI | BRS | Price | Score | Failed | Decision |
|---|---|---|---|---|---|---|---|---|---|
| ZS | Technology | 70.16 | 63.42 | 63.95 | yes | 289.69 | 5/8 | P2, P8 | WATCH |
| BR | Industrials | 63.19 | 60.83 | 63.54 |  | 198.25 | 2/8 | P2, P9 | WATCH |
| CVNA | Consumer_Discretionary | 60.56 | 60.1 | 63.39 |  | 80.67 | 2/8 | P2, P9 | WATCH |
| PG | Consumer_Staples | 72.34 | 75.23 | 62.94 |  | 176.37 | 1/8 | P2, P8, P9 | WATCH |
| DGX | Healthcare | 78.17 | 70.85 | 61.13 |  | 271.57 | 1/8 | P2, P8, P9 | WATCH |
| BRK.B | Financials | 76.29 | 66.91 | 64.36 | yes | 588.2 | 1/8 | P2, P9, P10 | WATCH |
| TMO | Healthcare | 65.64 | 66.39 | 61.39 |  | 727.71 | 1/8 | P2, P8, P9 | WATCH |
| CRL | Healthcare | 81.42 | 65.05 | 61.47 |  | 360.51 | 1/8 | P2, P8, P9 | WATCH |
| CTAS | Industrials | 70.81 | 64.54 | 59.05 |  | 228.26 | 1/8 | P2, P8, P9 | WATCH |
| CAH | Healthcare | 77.85 | 64.53 | 64.57 |  | 278.79 | 1/8 | P2, P8, P9 | WATCH |
| GEN | Technology | 60.91 | 64.07 | 63.06 |  | 32.82 | 1/8 | P2, P8, P9 | WATCH |
| WTW | Financials | 64.42 | 62.74 | 60.52 |  | 355.55 | 1/8 | P2, P8, P9 | WATCH |
| TSN | Consumer_Staples | 60.31 | 62.69 | 60.07 |  | 63.68 | 1/8 | P2, P9, P10 | WATCH |
| OKTA | Technology | 79.74 | 61.91 | 60.81 | yes | 230.47 | 1/8 | P2, P8, P9 | WATCH |
| LH | Healthcare | 70.7 | 74.19 | 59.54 |  | 381.27 | 0/8 | P2, P8, P9, P10 | WATCH |
| MCK | Healthcare | 72.01 | 71.41 | 61.08 |  | 1092.86 | 0/8 | P2, P8, P9, P10 | WATCH |
| MRSH | Financials | 60.1 | 65.69 | 60.44 |  | 214.29 | 0/8 | P2, P8, P9, P10 | WATCH |
| DRI | Consumer_Discretionary | 74.17 | 64.42 | 60.85 |  | 244.85 | 0/8 | P2, P8, P9, P10 | WATCH |
| ICE | Financials | 61.38 | 64.34 | 61.43 |  | 181.78 | 0/8 | P2, P8, P9, P10 | WATCH |
| CPAY | Financials | 70.41 | 64.15 | 60.43 |  | 470.85 | 0/8 | P2, P8, P9, P10 | WATCH |
| CME | Financials | 65.04 | 63.71 | 61.08 |  | 322.16 | 0/8 | P2, P8, P9, P10 | WATCH |
| COR | Healthcare | 68.33 | 62.34 | 60.86 |  | 363.3 | 0/8 | P2, P8, P9, P10 | WATCH |

### BULLISH (76)
| Ticker | Sector | M-RSI | W-RSI | D-RSI | BRS | Price | Score | Failed | Decision |
|---|---|---|---|---|---|---|---|---|---|
| HST | Real_Estate | 65.0 | 53.2 | 40.17 | yes | 23.99 | 8/10 | P2 | CANDIDATE (Mon) |
| STT | Financials | 62.47 | 44.8 | 48.25 | yes | 158.82 | 8/10 | P2 | CANDIDATE (Mon) |
| AIZ | Financials | 76.96 | 59.39 | 49.06 | yes | 305.38 | 7/10 | P2, P8 | CANDIDATE (Mon) |
| MRK | Healthcare | 64.49 | 51.08 | 47.92 | yes | 138.86 | 7/10 | P2, P8 | CANDIDATE (Mon) |
| BNY | Financials | 71.83 | 46.9 | 48.36 | yes | 142.03 | 7/10 | P2, P8 | CANDIDATE (Mon) |
| HAS | Consumer_Discretionary | 63.87 | 55.19 | 40.14 | yes | 107.53 | 6/10 | P2, P7 | CANDIDATE (Mon) |
| INVH | Real_Estate | 62.47 | 53.4 | 65.38 | yes | 28.28 | 6/10 | P2, P8, P10 | CANDIDATE (Mon) |
| PFG | Financials | 61.34 | 44.0 | 44.9 | yes | 99.53 | 6/10 | P2, P8, P10 | CANDIDATE (Mon) |
| JPM | Financials | 66.17 | 42.99 | 48.68 | yes | 311.52 | 6/10 | P2, P8, P10 | CANDIDATE (Mon) |
| C | Financials | 62.48 | 41.22 | 47.67 | yes | 112.27 | 6/10 | P2, P8, P10 | CANDIDATE (Mon) |
| WST | Healthcare | 64.32 | 57.49 | 54.69 | yes | 383.56 | 5/10 | P2, P7, P8 | WATCH |
| COST | Consumer_Staples | 71.04 | 58.3 | 49.5 | yes | 1052.13 | 4/10 | P2, P9 | WATCH |
| FTV | Industrials | 63.06 | 57.05 | 51.44 | yes | 65.05 | 4/10 | P2, P9 | WATCH |
| VEEV | Healthcare | 62.65 | 55.12 | 49.57 | yes | 274.5 | 4/10 | P2, P9 | WATCH |
| SPG | Real_Estate | 67.6 | 54.52 | 47.16 | yes | 223.38 | 4/10 | P2, P9 | WATCH |
| TGT | Consumer_Staples | 63.02 | 53.98 | 41.03 | yes | 157.95 | 4/10 | P2, P9 | WATCH |
| JBL | Technology | 63.05 | 53.2 | 63.87 | yes | 300.92 | 4/10 | P2, P9 | WATCH |
| APH | Technology | 67.9 | 51.11 | 52.55 | yes | 78.44 | 4/10 | P2, P9 | WATCH |
| INCY | Healthcare | 62.86 | 48.99 | 44.77 |  | 114.94 | 4/10 | P2, P9 | WATCH |
| JNJ | Healthcare | 63.09 | 48.69 | 42.48 | yes | 257.65 | 4/10 | P2, P9 | WATCH |
| XYZ | Financials | 69.18 | 47.86 | 45.75 | yes | 74.37 | 4/10 | P2, P9 | WATCH |
| TJX | Consumer_Discretionary | 64.94 | 47.51 | 52.45 | yes | 139.48 | 4/10 | P2, P9 | WATCH |
| IONQ | Technology | 62.18 | 45.82 | 50.55 | yes | 31.06 | 4/10 | P2, P9 | WATCH |
| TEAM | Technology | 62.5 | 44.06 | 39.73 |  | 128.75 | 4/10 | P2, P9 | WATCH |
| CRWD | Technology | 77.68 | 58.12 | 58.74 | yes | 259.54 | 3/10 | P2, P8, P9 | WATCH |
| NTAP | Technology | 66.99 | 57.78 | 65.35 | yes | 206.18 | 3/10 | P2, P8, P9 | WATCH |
| HLT | Consumer_Discretionary | 73.63 | 57.61 | 47.14 | yes | 357.28 | 3/10 | P2, P9, P10 | WATCH |
| CL | Consumer_Staples | 60.92 | 56.8 | 49.45 | yes | 96.34 | 3/10 | P2, P9, P10 | WATCH |
| FAST | Industrials | 72.56 | 56.34 | 50.46 | yes | 52.43 | 3/10 | P2, P8, P9 | WATCH |
| WMT | Consumer_Staples | 70.05 | 56.12 | 52.39 | yes | 124.69 | 3/10 | P2, P8, P9 | WATCH |
| EVRG | Utilities | 64.58 | 53.71 | 52.26 | yes | 84.62 | 3/10 | P2, P9, P10 | WATCH |
| BLK | Financials | 60.37 | 53.17 | 54.52 | yes | 1142.15 | 3/10 | P2, P9, P10 | WATCH |
| TEM | Healthcare | 63.38 | 52.05 | 54.35 | yes | 66.64 | 3/10 | P2, P8, P9 | WATCH |
| UNP | Industrials | 64.74 | 51.91 | 50.52 | yes | 290.04 | 3/10 | P2, P9, P10 | WATCH |
| JCI | Industrials | 61.15 | 51.02 | 54.39 | yes | 142.37 | 3/10 | P2, P8, P9 | WATCH |
| TRMB | Technology | 61.02 | 50.71 | 61.26 | yes | 58.29 | 3/10 | P2, P9, P10 | WATCH |
| AMD | Technology | 60.16 | 50.64 | 52.07 | yes | 481.58 | 3/10 | P2, P8, P9 | WATCH |
| BE | Industrials | 62.0 | 50.22 | 55.43 | yes | 212.48 | 3/10 | P2, P8, P9 | WATCH |
| NI | Utilities | 62.56 | 49.99 | 50.97 | yes | 43.64 | 3/10 | P2, P8, P9 | WATCH |
| ATO | Utilities | 63.44 | 47.18 | 48.62 | yes | 167.05 | 3/10 | P2, P8, P9 | WATCH |
| AFL | Financials | 63.2 | 46.33 | 41.33 | yes | 116.36 | 3/10 | P2, P9, P10 | WATCH |
| WFC | Financials | 67.93 | 46.07 | 52.43 | yes | 79.86 | 3/10 | P2, P9, P10 | WATCH |
| HIG | Financials | 62.52 | 45.43 | 47.07 | yes | 129.3 | 3/10 | P2, P8, P9 | WATCH |
| TWLO | Technology | 60.05 | 43.48 | 42.86 | yes | 176.15 | 3/10 | P2, P9, P10 | WATCH |
| DVA | Healthcare | 61.79 | 42.4 | 51.02 | yes | 165.07 | 3/10 | P2, P8, P9 | WATCH |
| KO | Consumer_Staples | 67.49 | 59.1 | 48.08 | yes | 94.14 | 2/10 | P2, P8, P9, P10 | WATCH |
| XLV | Healthcare | 69.87 | 58.57 | 52.66 | yes | 181.48 | 2/10 | P2, P8, P9, P10 | WATCH |
| EG | Financials | 64.77 | 57.22 | 50.51 | yes | 403.25 | 2/10 | P2, P8, P9, P10 | WATCH |
| LLY | Healthcare | 63.61 | 57.16 | 48.03 | yes | 1349.45 | 2/10 | P2, P8, P9, P10 | WATCH |
| TRV | Financials | 73.05 | 57.05 | 47.31 | yes | 385.98 | 2/10 | P2, P8, P9, P10 | WATCH |
| CB | Financials | 65.06 | 55.58 | 49.45 | yes | 362.73 | 2/10 | P2, P8, P9, P10 | WATCH |
| SBUX | Consumer_Discretionary | 60.77 | 55.4 | 53.53 | yes | 106.66 | 2/10 | P2, P8, P9, P10 | WATCH |
| PSX | Energy | 74.33 | 54.98 | 55.19 | yes | 252.97 | 2/10 | P2, P8, P9, P10 | WATCH |
| WAB | Industrials | 75.62 | 54.39 | 53.61 | yes | 290.98 | 2/10 | P2, P8, P9, P10 | WATCH |
| PWR | Industrials | 63.32 | 54.2 | 59.04 | yes | 667.85 | 2/10 | P2, P8, P9, P10 | WATCH |
| CINF | Financials | 69.06 | 53.48 | 48.42 | yes | 180.43 | 2/10 | P2, P8, P9, P10 | WATCH |
| CSX | Industrials | 71.51 | 52.12 | 50.74 | yes | 49.53 | 2/10 | P2, P8, P9, P10 | WATCH |
| EOG | Energy | 64.6 | 51.7 | 52.83 | yes | 147.79 | 2/10 | P2, P8, P9, P10 | WATCH |
| AEE | Utilities | 64.69 | 51.43 | 51.33 | yes | 109.69 | 2/10 | P2, P8, P9, P10 | WATCH |
| DE | Industrials | 70.64 | 51.15 | 50.88 | yes | 641.26 | 2/10 | P2, P8, P9, P10 | WATCH |
| ETR | Utilities | 61.63 | 51.09 | 54.54 | yes | 106.73 | 2/10 | P2, P8, P9, P10 | WATCH |
| MET | Financials | 62.3 | 48.56 | 44.46 | yes | 92.18 | 2/10 | P2, P8, P9, P10 | WATCH |
| PNW | Utilities | 62.72 | 48.15 | 45.25 | yes | 99.65 | 2/10 | P2, P8, P9, P10 | WATCH |
| APO | Financials | 63.85 | 47.2 | 51.68 | yes | 116.67 | 2/10 | P2, P8, P9, P10 | WATCH |
| AMP | Financials | 62.12 | 46.11 | 50.15 | yes | 484.24 | 2/10 | P2, P8, P9, P10 | WATCH |
| PCAR | Industrials | 60.79 | 44.89 | 52.55 | yes | 107.47 | 2/10 | P2, P8, P9, P10 | WATCH |
| AXP | Financials | 62.81 | 44.09 | 50.37 | yes | 306.5 | 2/10 | P2, P8, P9, P10 | WATCH |
| MAR | Consumer_Discretionary | 75.0 | 58.05 | 44.23 | yes | 403.3 | 1/10 | P2, P7, P9, P10 | WATCH |
| HWM | Industrials | 62.3 | 56.13 | 65.99 | yes | 249.84 | 1/10 | P2, P7, P9, P10 | WATCH |
| SJM | Consumer_Staples | 63.89 | 56.08 | 52.12 | yes | 129.88 | 1/10 | P2, P7, P8, P9 | WATCH |
| TXN | Technology | 61.22 | 54.39 | 53.78 | yes | 293.62 | 1/10 | P2, P7, P8, P9 | WATCH |
| TSLA | Consumer_Discretionary | 67.89 | 52.46 | 55.21 | yes | 393.4 | 1/10 | P2, P7, P8, P9 | WATCH |
| DDOG | Technology | 60.38 | 47.77 | 53.41 | yes | 196.83 | 1/10 | P2, P7, P8, P9 | WATCH |
| HUM | Healthcare | 74.49 | 59.42 | 56.1 | yes | 435.46 | 0/10 | P2, P7, P8, P9, P10 | WATCH |
| GILD | Healthcare | 68.8 | 57.78 | 49.36 | yes | 163.33 | 0/10 | P2, P7, P8, P9, P10 | WATCH |
| MPC | Energy | 71.68 | 51.14 | 48.46 | yes | 366.05 | 0/10 | P2, P7, P8, P9, P10 | WATCH |

### ABCT1 (48, information only)
RVTY, CTAS, CAH, FTNT, DRI, ANET, ICE, CPAY, GEN, CHTR, CME, CBOE, ZS, VZ, WTW, TSN, RSG, FOXA, APP, COR, AJG, ROIV, FOX, EXPD, OKTA, CHD, P, OMC, BR, PLTR, VMRK, MMM, FFIV, ALLE, CVNA, MSCI, VTRS, KR, GM, ECL, DG, HUM, AIZ, GE, VTR, KO, AMZN, CCL

### Filtered Out
| Ticker | From | M-RSI | W-RSI | D-RSI | Reason |
|---|---|---|---|---|---|
| GM | BULLISH | 70.17 | 59.83 | 63.38 | near_resistance (0.67% to 92.28) |
| ECL | BULLISH | 63.35 | 59.74 | 55.54 | near_resistance (3.01% to 316.05) |
| AMZN | BULLISH | 67.49 | 59.09 | 63.72 | near_resistance (0.21% to 274.86) |
| NUE | BULLISH | 69.04 | 58.72 | 61.71 | near_resistance (4.33% to 287.7) |
| TRGP | BULLISH | 77.59 | 58.54 | 61.78 | near_resistance (0.07% to 316.67) |
| AAPL | BULLISH | 74.96 | 57.86 | 53.25 | near_resistance (4.33% to 360.81) |
| MO | BULLISH | 70.07 | 57.64 | 55.05 | near_resistance (3.65% to 80.29) |
| ALL | BULLISH | 69.85 | 57.6 | 56.26 | near_resistance (4.58% to 276.39) |
| SPGI | BULLISH | 62.38 | 57.48 | 57.23 | near_resistance (2.32% to 481.07) |
| CPRT | BULLISH | 65.6 | 57.28 | 66.14 | near_resistance (0.18% to 34.22) |
| WRB | BULLISH | 65.38 | 56.91 | 53.99 | near_resistance (4.97% to 78.58) |
| EQIX | BULLISH | 71.13 | 56.55 | 63.73 | near_resistance (0.59% to 1079.1) |
| ILMN | BULLISH | 65.5 | 56.55 | 58.06 | near_resistance (3.24% to 240.33) |
| DUK | BULLISH | 60.01 | 56.45 | 55.9 | near_resistance (2.93% to 132.99) |
| NDSN | BULLISH | 76.2 | 56.11 | 51.05 | near_resistance (4.3% to 340.56) |
| PGR | BULLISH | 60.76 | 56.06 | 54.91 | near_resistance (4.27% to 240.29) |
| KMI | BULLISH | 73.17 | 55.85 | 64.68 | near_resistance (2.14% to 34.8) |
| EMR | BULLISH | 79.52 | 55.82 | 54.96 | near_resistance (4.8% to 172.25) |
| KIM | BULLISH | 66.87 | 55.66 | 52.85 | near_resistance (4.75% to 26.23) |
| WMB | BULLISH | 61.93 | 55.53 | 63.96 | near_resistance (4.72% to 78.34) |
| ECHO | BULLISH | 61.43 | 55.51 | 62.61 | near_resistance (2.08% to 105.03) |
| URI | BULLISH | 65.48 | 55.43 | 57.35 | near_resistance (2.81% to 1171.57) |
| OKE | BULLISH | 68.62 | 54.87 | 63.13 | near_resistance (4.85% to 99.55) |
| TEL | BULLISH | 65.14 | 54.86 | 58.18 | near_resistance (1.24% to 223.1) |
| GRMN | BULLISH | 62.09 | 54.74 | 56.93 | near_resistance (3.73% to 296.38) |
| D | BULLISH | 61.63 | 54.46 | 55.86 | near_resistance (4.61% to 70.07) |
| VLO | BULLISH | 74.37 | 54.31 | 57.64 | near_resistance (3.77% to 379.28) |
| BALL | BULLISH | 60.55 | 54.21 | 52.5 | near_resistance (4.83% to 67.88) |
| IGV | BULLISH | 65.56 | 53.94 | 59.4 | near_resistance (1.0% to 105.93) |
| NSC | BULLISH | 60.18 | 53.93 | 57.97 | near_resistance (3.28% to 343.34) |
| IEX | BULLISH | 71.42 | 53.34 | 51.11 | near_resistance (4.74% to 242.05) |
| CVX | BULLISH | 65.59 | 52.65 | 53.41 | near_resistance (4.8% to 219.85) |
| AME | BULLISH | 68.58 | 52.5 | 55.29 | near_resistance (1.77% to 245.56) |
| HPE | BULLISH | 63.58 | 52.39 | 58.6 | near_resistance (1.32% to 51.59) |
| PH | BULLISH | 69.75 | 52.16 | 55.43 | near_resistance (2.51% to 978.71) |
| LNT | BULLISH | 62.21 | 52.11 | 52.17 | near_resistance (4.54% to 74.54) |
| SKYD | BULLISH | 69.92 | 51.76 | 69.99 | near_resistance (0.46% to 8.81) |
| TPR | BULLISH | 68.46 | 51.68 | 59.04 | near_resistance (4.2% to 135.22) |
| IBKR | BULLISH | 62.44 | 51.04 | 58.96 | near_resistance (1.05% to 83.74) |
| CNP | BULLISH | 65.12 | 50.99 | 54.79 | near_resistance (3.87% to 42.44) |
| AXON | BULLISH | 64.91 | 50.91 | 64.98 | near_resistance (4.12% to 458.26) |
| ZBRA | BULLISH | 60.37 | 50.62 | 51.15 | near_resistance (3.56% to 337.25) |
| SPY | BULLISH | 73.75 | 50.46 | 56.72 | near_resistance (3.1% to 763.01) |
| SCHW | BULLISH | 66.17 | 50.13 | 60.08 | near_resistance (0.08% to 95.69) |
| QQQ | BULLISH | 64.27 | 49.72 | 56.6 | near_resistance (2.17% to 695.57) |
| NWS | BULLISH | 60.35 | 49.02 | 58.21 | near_resistance (0.54% to 30.58) |
| DELL | BULLISH | 60.77 | 48.58 | 55.3 | near_resistance (4.81% to 387.49) |
| EME | BULLISH | 62.86 | 47.6 | 56.68 | near_resistance (2.24% to 705.33) |
| REG | BULLISH | 61.39 | 45.49 | 47.04 | near_resistance (4.11% to 76.61) |

## Today's Entry Plan

**Decision: HOLD (market closed).** 10 stocks score >= 6 and are reference candidates for Monday, subject to a fresh run. Weekly limit is 3 entries.

| Ticker | Score | Entry | Stop (risk) | T1 | R/R | Shares | Value | Next earnings | Ex-div |
|---|---|---|---|---|---|---|---|---|---|
| HST | 8/10 | 24.0 | 23.77 (0.96%) | 25.25 | 5.43 | 208 | $4,992 | Feb 10 | 12-31 |
| STT | 8/10 | 158.84 | 154.07 (3.0%) | 168.62 | 2.05 | 31 | $4,924 | Jan 15 | none near |
| AIZ | 7/10 | 305.38 | 296.22 (3.0%) | 325.73 | 2.22 | 16 | $4,886 | Feb 9 | none near |
| MRK | 7/10 | 138.86 | 138.12 (0.53%) | 147.53 | 11.72 | 36 | $4,999 | Feb 2 | none near |
| BNY | 7/10 | 142.03 | 140.12 (1.34%) | 150.24 | 4.3 | 35 | $4,971 | Jan 15 | none near |
| HAS | 6/10 | 107.54 | 104.31 (3.0%) | 120.74 | 4.09 | 46 | $4,947 | Feb 9 | none near |
| INVH | 6/10 | 28.28 | 27.43 (3.01%) | 30.37 | 2.46 | 176 | $4,977 | Feb 17 | 12-29 |
| PFG | 6/10 | 99.53 | 96.54 (3.0%) | 109.03 | 3.18 | 50 | $4,976 | Feb 8 | none near |
| JPM | 6/10 | 311.52 | 307.64 (1.25%) | 329.89 | 4.73 | 16 | $4,984 | Jan 14 | 01-06 |
| C | 6/10 | 112.27 | 109.62 (2.36%) | 120.84 | 3.23 | 44 | $4,940 | Jan 14 | none near |

All are BULLISH tier; order type = bracket (market, day). Each is capped at 5% of equity.

Suggested order if still valid Monday:
1. **STT** (8/10): stop 3.0%, R/R 2.05. Earnings Jan 15.
2. **HST** (8/10): R/R 5.43 but the stop is under 1% and ex-div is 12-31.
3. **AIZ** (7/10): stop 3.0%, R/R 2.22. P8 failed (weak green volume).

Caution: MRK's stop (0.5%) is within normal daily noise, so its 11.7 R/R is overstated.

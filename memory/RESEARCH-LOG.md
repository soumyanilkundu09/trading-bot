# Research Log — Last Run: 2026-12-23 07:45 ET (pre-market)

## Account Snapshot
Equity $100,000 | Cash $100,000 | Buying power $400,000 | Open P&L $0 | Open positions 0/5 | Weekly entries 0/3 (PAPER)

## Global Gate
| Indicator | Value | Rule | Result |
|---|---|---|---|
| S&P 500 Monthly RSI | 65.40 | > 60 | pass |
| S&P 500 Weekly RSI | 47.95 | > 50 | **FAIL** |
| VIX | 17.14 | < 25 | pass |
| DXY 20d change | +2.43% | < 3% | pass |
| 10Y yield (Dec 21) | 5.01% (+0.092 over 20d) | commentary | rising, above 5% |

**Verdict: FAILED** (SPX W-RSI 47.95 < 50). Scan and scoring continued; no new entries.

Yahoo returned no close for the S&P 500's Dec 22 bar, so `market_data.py --macro` showed 66.28 / 48.73 (data through Dec 21). The figures above add the reported Dec 22 close of 7,318.07. The verdict is the same either way.

## Event Risk
- **Today 08:30 ET:** November PCE inflation and Q3 GDP (consensus core PCE +0.2% m/m, +3.3% y/y). Not released when this log was written.
- No FOMC meeting within 3 days. Press reports put the market-implied chance of a January hike at about 83%.
- Iran: press reports of expanding attacks on shipping in the Strait of Hormuz and a surge in oil prices.
- Semiconductors: pending chip export-control legislation is pressuring the group.
- Holiday week: early close Thursday Dec 24, market closed Friday Dec 25. Thin liquidity.
- Company earnings dates were **not** checked in this run.

## Risk Factors
- Gate failed: SPX weekly RSI below 50.
- Every sector ETF has weekly RSI < 60, so P2 fails for every stock today.
- Tight stops (noise risk): MRK 1.42%, WFC 0.64%, EQT 0.52%. Their high R/R figures come from the tight stop.
- Where R/R shows about 2.0, T1 is set at 2R and can sit beyond the nearest resistance.
- No held positions.

## Scan Notes
- Coverage: 521 tickers (full S&P 500 + universe.json), 1 error (VYLR, insufficient data).
- Run via a temporary wrapper (repo code unchanged): browser-style User-Agent for the Wikipedia list, retry on Alpaca HTTP 429, and dot-format symbols (BRK.B). Worth adding to tools/.
- yfinance and lxml had to be installed in the run environment (lxml is not in requirements.txt).

## Scanner Output
### Sector ETF Snapshot
| Sector | Weekly RSI | Monthly RSI | P2 (>60) |
|---|---|---|---|
| Technology | 45.74 | 60.1 | fail |
| Financials | 49.17 | 69.46 | fail |
| Healthcare | 56.17 | 66.95 | fail |
| Energy | 50.11 | 65.05 | fail |
| Consumer_Discretionary | 53.13 | 70.83 | fail |
| Consumer_Staples | 52.01 | 63.04 | fail |
| Industrials | 47.27 | 66.98 | fail |
| Materials | 44.1 | 53.62 | fail |
| Utilities | 49.49 | 57.77 | fail |
| Real_Estate | 53.55 | 62.97 | fail |
| Communication_Services | 57.94 | 65.83 | fail |

### GFS
None.

### ADVANCE GFS
| Ticker | Sector | M-RSI | W-RSI | D-RSI | Price | Score | Status | Failed |
|---|---|---|---|---|---|---|---|---|
| ZS | Technology | 69.54 | 62.39 | 61.65 [BRS] | 282.7 | 5/8 | WATCH | P2, P8 |
| BIIB | Healthcare | 71.35 | 79.04 | 63.31 | 298.02 | 2/8 | WATCH | P2, P9 |
| CHTR | Communication_Services | 61.09 | 60.14 | 63.87 [BRS] | 175.68 | 2/8 | WATCH | P2, P9 |
| DPZ | Consumer_Discretionary | 63.1 | 61.15 | 60.47 | 365.23 | 2/8 | WATCH | P2, P9 |
| GEN | Technology | 62.38 | 63.0 | 62.08 | 32.5 | 2/8 | WATCH | P2, P9 |
| IDXX | Healthcare | 69.97 | 70.0 | 62.67 | 724.69 | 2/8 | WATCH | P2, P9 |
| NDAQ | Financials | 72.59 | 68.73 | 61.7 | 113.78 | 2/8 | WATCH | P2, P9 |
| BR | Industrials | 62.92 | 60.21 | 61.72 | 196.71 | 1/8 | WATCH | P2, P9, P10 |
| BRK.B | Financials | 75.95 | 65.99 | 61.79 [BRS] | 583.97 | 1/8 | WATCH | P2, P9, P10 |
| CAH | Healthcare | 76.57 | 63.38 | 60.8 | 275.35 | 1/8 | WATCH | P2, P8, P9 |
| IBM | Technology | 60.7 | 60.15 | 64.03 [BRS] | 280.79 | 1/8 | WATCH | P2, P9, P10 |
| IQV | Healthcare | 62.16 | 60.47 | 61.15 [BRS] | 271.86 | 1/8 | WATCH | P2, P8, P9 |
| OKTA | Technology | 86.75 | 61.13 | 59.17 [BRS] | 225.94 | 1/8 | WATCH | P2, P8, P9 |
| UAE | ETF | 70.41 | 69.59 | 63.54 [BRS] | 22.91 | 1/8 | WATCH | P2, P8, P9 |
| V | Financials | 78.11 | 70.6 | 61.42 | 438.64 | 1/8 | WATCH | P2, P9, P10 |
| VRSN | Technology | 72.71 | 66.85 | 62.82 | 337.8 | 1/8 | WATCH | P2, P8, P9 |
| DIS | Communication_Services | 77.57 | 71.63 | 63.53 | 132.16 | 0/8 | WATCH | P2, P8, P9, P10 |
| DRI | Consumer_Discretionary | 73.8 | 63.53 | 59.96 | 243.61 | 0/8 | WATCH | P2, P8, P9, P10 |
| LYV | Communication_Services | 76.05 | 64.15 | 62.63 | 194.28 | 0/8 | WATCH | P2, P8, P9, P10 |

### BULLISH
| Ticker | Sector | M-RSI | W-RSI | D-RSI | Price | Score | Status | Failed |
|---|---|---|---|---|---|---|---|---|
| STT | Financials | 65.43 | 42.31 | 43.15 [BRS] | 156.35 | 8/10 | QUALIFIES (gate failed) | P2 |
| AIZ | Financials | 75.8 | 57.76 | 43.06 [BRS] | 301.5 | 7/10 | QUALIFIES (gate failed) | P2, P8 |
| ALLE | Industrials | 62.66 | 58.76 | 43.16 [BRS] | 180.6 | 7/10 | QUALIFIES (gate failed) | P2, P10 |
| BE | Industrials | 61.53 | 49.47 | 54.06 [BRS] | 206.98 | 7/10 | QUALIFIES (gate failed) | P2, P8 |
| COST | Consumer_Staples | 70.59 | 57.61 | 47.83 [BRS] | 1047.61 | 7/10 | QUALIFIES (gate failed) | P2, P10 |
| FERG | Industrials | 60.74 | 49.42 | 41.59 [BRS] | 237.28 | 7/10 | QUALIFIES (gate failed) | P2, P8 |
| HIG | Financials | 61.73 | 43.8 | 42.65 [BRS] | 127.92 | 7/10 | QUALIFIES (gate failed) | P2, P10 |
| JPM | Financials | 64.99 | 40.98 | 44.33 [BRS] | 307.53 | 7/10 | QUALIFIES (gate failed) | P2, P10 |
| KIM | Real_Estate | 65.08 | 52.34 | 43.25 [BRS] | 24.58 | 7/10 | QUALIFIES (gate failed) | P2, P8 |
| MRK | Healthcare | 62.27 | 48.73 | 41.15 [BRS] | 136.16 | 7/10 | QUALIFIES (gate failed) | P2, P8 |
| TPR | Consumer_Discretionary | 64.96 | 47.0 | 47.62 [BRS] | 122.44 | 7/10 | QUALIFIES (gate failed) | P2, P10 |
| WFC | Financials | 66.35 | 43.69 | 46.57 [BRS] | 78.31 | 7/10 | QUALIFIES (gate failed) | P2, P10 |
| EQT | Energy | 61.85 | 43.19 | 45.59 [BRS] | 48.4 | 6/10 | QUALIFIES (gate failed) | P2, P8, P10 |
| GILD | Healthcare | 69.45 | 55.74 | 45.48 [BRS] | 161.52 | 6/10 | QUALIFIES (gate failed) | P2, P8, P10 |
| WMT | Consumer_Staples | 68.8 | 54.35 | 46.65 [BRS] | 122.93 | 6/10 | QUALIFIES (gate failed) | P2, P7 |
| BNY | Financials | 70.64 | 45.52 | 45.56 [BRS] | 140.63 | 5/10 | WATCH | P2, P7, P8 |
| HAS | Consumer_Discretionary | 62.3 | 54.45 | 39.86 | 107.53 | 5/10 | WATCH | P2, P7, P8 |
| ALL | Financials | 68.31 | 55.41 | 50.83 [BRS] | 259.33 | 4/10 | WATCH | P2, P9 |
| APH | Technology | 66.81 | 50.27 | 51.0 [BRS] | 77.51 | 4/10 | WATCH | P2, P9 |
| ATO | Utilities | 62.07 | 44.34 | 41.28 [BRS] | 164.68 | 4/10 | WATCH | P2, P9 |
| FAST | Industrials | 71.89 | 52.02 | 42.43 [BRS] | 51.21 | 4/10 | WATCH | P2, P9 |
| FFIV | Technology | 67.58 | 59.5 | 68.71 [BRS] | 444.96 | 4/10 | WATCH | P2, P9 |
| FTV | Industrials | 65.9 | 55.49 | 47.88 [BRS] | 64.39 | 4/10 | WATCH | P2, P9 |
| GPN | Financials | 65.02 | 52.54 | 48.01 [BRS] | 88.86 | 4/10 | WATCH | P2, P9 |
| INCY | Healthcare | 66.17 | 48.04 | 42.94 | 114.05 | 4/10 | WATCH | P2, P9 |
| ITW | Industrials | 61.9 | 50.5 | 46.98 [BRS] | 275.71 | 4/10 | WATCH | P2, P9 |
| JBL | Technology | 62.8 | 52.76 | 63.66 [BRS] | 298.66 | 4/10 | WATCH | P2, P9 |
| KEYS | Technology | 66.05 | 50.55 | 54.31 [BRS] | 315.06 | 4/10 | WATCH | P2, P9 |
| KO | Consumer_Staples | 66.07 | 57.44 | 42.94 [BRS] | 93.28 | 4/10 | WATCH | P2, P9 |
| LLY | Healthcare | 61.76 | 55.41 | 40.14 [BRS] | 1321.77 | 4/10 | WATCH | P2, P7, P8, P10 |
| MPC | Energy | 71.94 | 51.33 | 48.97 [BRS] | 367.2 | 4/10 | WATCH | P2, P7, P8, P10 |
| PSA | Real_Estate | 61.66 | 53.52 | 45.14 [BRS] | 323.26 | 4/10 | WATCH | P2, P9 |
| RL | Consumer_Discretionary | 70.08 | 50.03 | 44.72 | 377.13 | 4/10 | WATCH | P2, P9 |
| SPG | Real_Estate | 66.87 | 53.31 | 43.57 [BRS] | 221.56 | 4/10 | WATCH | P2, P9 |
| TJX | Consumer_Discretionary | 63.75 | 45.89 | 49.03 [BRS] | 137.48 | 4/10 | WATCH | P2, P9 |
| VEEV | Technology | 62.46 | 54.64 | 47.81 [BRS] | 272.94 | 4/10 | WATCH | P2, P9 |
| XYZ | Financials | 69.07 | 47.68 | 44.99 [BRS] | 74.22 | 4/10 | WATCH | P2, P9 |
| BEN | Financials | 65.19 | 46.27 | 40.62 [BRS] | 31.16 | 3/10 | WATCH | P2, P8, P9 |
| DLR | Real_Estate | 60.38 | 46.22 | 51.31 [BRS] | 171.07 | 3/10 | WATCH | P2, P8, P9 |
| DXCM | Healthcare | 61.4 | 50.61 | 51.57 [BRS] | 80.31 | 3/10 | WATCH | P2, P8, P9 |
| EMR | Industrials | 78.78 | 54.3 | 51.96 [BRS] | 161.95 | 3/10 | WATCH | P2, P9, P10 |
| EVRG | Utilities | 67.63 | 49.31 | 43.9 [BRS] | 83.17 | 3/10 | WATCH | P2, P9, P10 |
| HST | Real_Estate | 69.49 | 52.51 | 41.4 [BRS] | 24.09 | 3/10 | WATCH | P2, P9, P10 |
| JCI | Industrials | 68.9 | 49.67 | 51.89 [BRS] | 140.88 | 3/10 | WATCH | P2, P8, P9 |
| L | Financials | 64.32 | 43.3 | 41.81 [BRS] | 105.11 | 3/10 | WATCH | P2, P9, P10 |
| LNT | Utilities | 60.87 | 49.88 | 45.63 [BRS] | 70.36 | 3/10 | WATCH | P2, P9, P10 |
| MAR | Consumer_Discretionary | 74.2 | 56.73 | 40.53 [BRS] | 400.32 | 3/10 | WATCH | P2, P9, P10 |
| MCO | Financials | 64.22 | 50.65 | 50.45 [BRS] | 481.74 | 3/10 | WATCH | P2, P9, P10 |
| MMM | Industrials | 66.72 | 58.93 | 50.56 [BRS] | 184.79 | 3/10 | WATCH | P2, P8, P9 |
| NSC | Industrials | 66.16 | 50.57 | 50.72 [BRS] | 324.3 | 3/10 | WATCH | P2, P8, P9 |
| PGR | Financials | 63.24 | 53.99 | 50.14 [BRS] | 227.44 | 3/10 | WATCH | P2, P9, P10 |
| REG | Real_Estate | 60.06 | 43.04 | 40.66 [BRS] | 72.81 | 3/10 | WATCH | P2, P8, P9 |
| SJM | Consumer_Staples | 61.23 | 52.67 | 43.16 [BRS] | 125.97 | 3/10 | WATCH | P2, P8, P9 |
| SNA | Industrials | 63.7 | 40.13 | 44.95 [BRS] | 346.88 | 3/10 | WATCH | P2, P9, P10 |
| TEM | Microcap | 63.73 | 52.93 | 56.91 [BRS] | 68.23 | 3/10 | WATCH | P2, P8, P9 |
| TRV | Financials | 73.34 | 55.49 | 44.32 [BRS] | 383.75 | 3/10 | WATCH | P2, P9, P10 |
| UNP | Industrials | 63.06 | 49.66 | 43.91 [BRS] | 284.75 | 3/10 | WATCH | P2, P9, P10 |
| WM | Industrials | 62.03 | 55.43 | 47.76 [BRS] | 237.72 | 3/10 | WATCH | P2, P9, P10 |
| WRB | Financials | 66.59 | 52.32 | 44.57 [BRS] | 73.83 | 3/10 | WATCH | P2, P9, P10 |
| XLV | ETF | 66.95 | 56.17 | 44.63 [BRS] | 178.56 | 3/10 | WATCH | P2, P8, P9 |
| AAPL | Technology | 73.32 | 56.2 | 49.04 [BRS] | 341.62 | 2/10 | WATCH | P2, P8, P9, P10 |
| AEE | Utilities | 63.07 | 48.77 | 43.58 [BRS] | 107.82 | 2/10 | WATCH | P2, P8, P9, P10 |
| AMP | Financials | 61.06 | 43.81 | 44.1 [BRS] | 476.05 | 2/10 | WATCH | P2, P8, P9, P10 |
| APO | Financials | 63.32 | 46.08 | 49.03 [BRS] | 115.14 | 2/10 | WATCH | P2, P8, P9, P10 |
| AXON | Microcap | 64.68 | 50.03 | 64.46 [BRS] | 432.1 | 2/10 | WATCH | P2, P7, P9 |
| AXP | Financials | 61.28 | 40.62 | 43.69 [BRS] | 300.32 | 2/10 | WATCH | P2, P8, P9, P10 |
| CB | Financials | 63.86 | 53.88 | 44.99 [BRS] | 359.0 | 2/10 | WATCH | P2, P8, P9, P10 |
| CINF | Financials | 68.11 | 51.81 | 43.37 [BRS] | 178.3 | 2/10 | WATCH | P2, P8, P9, P10 |
| CNP | Utilities | 64.11 | 48.64 | 48.66 [BRS] | 40.13 | 2/10 | WATCH | P2, P8, P9, P10 |
| CSX | Industrials | 69.27 | 49.64 | 43.46 [BRS] | 48.46 | 2/10 | WATCH | P2, P8, P9, P10 |
| CVX | Energy | 65.08 | 51.94 | 51.52 [BRS] | 208.31 | 2/10 | WATCH | P2, P8, P9, P10 |
| DDOG | Technology | 60.36 | 47.74 | 53.34 [BRS] | 196.61 | 2/10 | WATCH | P2, P7, P9 |
| DE | Industrials | 69.27 | 49.52 | 46.84 [BRS] | 630.78 | 2/10 | WATCH | P2, P8, P9, P10 |
| EG | Financials | 66.58 | 53.11 | 40.39 [BRS] | 394.25 | 2/10 | WATCH | P2, P8, P9, P10 |
| EOG | Energy | 63.94 | 50.87 | 50.5 [BRS] | 146.41 | 2/10 | WATCH | P2, P8, P9, P10 |
| GRMN | Consumer_Discretionary | 65.19 | 51.69 | 47.24 [BRS] | 277.83 | 2/10 | WATCH | P2, P8, P9, P10 |
| IONQ | Microcap | 62.58 | 47.08 | 54.12 [BRS] | 32.71 | 2/10 | WATCH | P2, P7, P9 |
| IVZ | Financials | 60.66 | 47.2 | 48.23 [BRS] | 27.92 | 2/10 | WATCH | P2, P8, P9, P10 |
| MNST | Consumer_Staples | 62.35 | 50.46 | 53.45 [BRS] | 44.54 | 2/10 | WATCH | P2, P7, P9 |
| MO | Consumer_Staples | 69.4 | 56.1 | 50.98 [BRS] | 76.41 | 2/10 | WATCH | P2, P8, P9, P10 |
| PNW | Utilities | 63.15 | 48.75 | 45.91 [BRS] | 100.08 | 2/10 | WATCH | P2, P8, P9, P10 |
| PSX | Energy | 74.12 | 54.5 | 53.64 [BRS] | 251.28 | 2/10 | WATCH | P2, P8, P9, P10 |
| ULTA | Consumer_Discretionary | 62.1 | 53.67 | 43.26 [BRS] | 610.34 | 2/10 | WATCH | P2, P8, P9, P10 |
| WAB | Industrials | 72.72 | 52.02 | 48.07 [BRS] | 284.95 | 2/10 | WATCH | P2, P8, P9, P10 |
| XEL | Utilities | 64.25 | 51.68 | 50.35 [BRS] | 78.93 | 2/10 | WATCH | P2, P8, P9, P10 |
| CRWD | Technology | 77.1 | 57.01 | 56.19 [BRS] | 253.45 | 1/10 | WATCH | P2, P7, P8, P9 |
| GDDY | Technology | 62.85 | 53.64 | 53.48 [BRS] | 104.99 | 1/10 | WATCH | P2, P7, P9, P10 |
| GNRC | Industrials | 61.04 | 52.99 | 54.41 [BRS] | 221.55 | 1/10 | WATCH | P2, P7, P8, P9 |
| HPE | Technology | 65.6 | 50.19 | 53.84 [BRS] | 48.52 | 1/10 | WATCH | P2, P7, P8, P9 |
| NI | Utilities | 61.15 | 47.58 | 43.23 [BRS] | 42.95 | 1/10 | WATCH | P2, P7, P8, P9 |
| RJF | Financials | 61.92 | 43.52 | 42.65 [BRS] | 153.18 | 1/10 | WATCH | P2, P7, P9, P10 |
| TSLA | Consumer_Discretionary | 67.75 | 52.26 | 54.81 [BRS] | 392.13 | 1/10 | WATCH | P2, P7, P8, P9 |
| TXN | Technology | 60.97 | 53.95 | 53.21 [BRS] | 292.08 | 1/10 | WATCH | P2, P7, P8, P9 |
| URI | Industrials | 64.25 | 53.4 | 52.68 [BRS] | 1103.92 | 1/10 | WATCH | P2, P7, P8, P9 |
| WST | Healthcare | 67.06 | 56.13 | 50.72 [BRS] | 378.67 | 1/10 | WATCH | P2, P7, P8, P9 |
| PWR | Industrials | 69.8 | 53.34 | 57.27 [BRS] | 657.52 | 0/10 | WATCH | P2, P7, P8, P9, P10 |

### ABCT1 (informational, no plan)
| Ticker | M-RSI | W-RSI | D-RSI |
|---|---|---|---|
| TKO | 73.42 | 64.82 | 67.73 |
| AWK | 60.33 | 64.5 | 51.51 |
| LYV | 76.05 | 64.15 | 62.63 |
| ADP | 66.24 | 63.88 | 53.41 |
| RVTY | 67.55 | 63.7 | 55.31 |
| MTD | 60.33 | 63.65 | 48.87 |
| DRI | 73.8 | 63.53 | 59.96 |
| CAH | 76.57 | 63.38 | 60.8 |
| FTNT | 76.46 | 63.37 | 71.0 |
| CBOE | 65.94 | 63.37 | 55.56 |
| CRL | 80.6 | 63.03 | 55.58 |
| GEN | 62.38 | 63.0 | 62.08 |
| SN | 80.73 | 62.7 | 47.57 |
| ANET | 70.61 | 62.6 | 66.4 |
| DLTR | 71.69 | 62.59 | 53.04 |
| ICE | 60.54 | 62.58 | 56.44 |
| ZS | 69.54 | 62.39 | 61.65 |
| CTAS | 69.77 | 62.35 | 53.87 |
| CPAY | 77.25 | 62.23 | 57.65 |
| MRSH | 62.76 | 62.15 | 51.95 |
| CME | 64.37 | 62.03 | 56.07 |
| APP | 66.02 | 61.74 | 73.27 |
| FOX | 69.82 | 61.24 | 66.79 |
| FOXA | 68.71 | 61.22 | 67.46 |
| COR | 67.92 | 61.2 | 57.82 |
| DPZ | 63.1 | 61.15 | 60.47 |
| OKTA | 86.75 | 61.13 | 59.17 |
| VZ | 64.5 | 61.04 | 69.38 |
| WTW | 63.18 | 61.0 | 55.86 |
| DG | 60.45 | 60.86 | 57.11 |
| EXPD | 81.12 | 60.8 | 52.88 |
| IQV | 62.16 | 60.47 | 61.15 |
| CVNA | 60.7 | 60.35 | 65.14 |
| ROIV | 84.04 | 60.3 | 49.06 |
| PLTR | 72.05 | 60.21 | 67.6 |
| BR | 62.92 | 60.21 | 61.72 |
| AJG | 62.82 | 60.2 | 51.84 |
| IBM | 60.7 | 60.15 | 64.03 |
| CHTR | 61.09 | 60.14 | 63.87 |
| P | 70.35 | 60.13 | 66.36 |
| RSG | 68.94 | 60.08 | 49.57 |
| VTRS | 77.76 | 60.0 | 50.41 |
| CHD | 71.33 | 59.6 | 45.56 |
| FFIV | 67.58 | 59.5 | 68.71 |
| CCL | 66.83 | 59.11 | 58.1 |

### Filtered Out
| Ticker | Tier | Reason |
|---|---|---|
| EXR | BULLISH | near_resistance (4.19% to 162.88) |
| AMZN | BULLISH | near_resistance (0.89% to 275.23) |
| TDY | BULLISH | near_resistance (1.68% to 687.2) |
| TRGP | BULLISH | near_resistance (1.38% to 316.67) |
| GM | BULLISH | near_resistance (2.93% to 91.89) |
| ECL | BULLISH | near_resistance (4.69% to 316.8) |
| NUE | BULLISH | near_resistance (1.8% to 274.23) |
| HUM | BULLISH | gap_down_5d (dates: ['2026-12-16 (2.2%)']) |
| SPGI | BULLISH | near_resistance (3.09% to 481.07) |
| ILMN | BULLISH | near_resistance (3.34% to 240.33) |
| NTAP | BULLISH | near_resistance (0.07% to 200.43) |
| CPRT | BULLISH | near_resistance (0.1% to 33.63) |
| NDSN | BULLISH | near_resistance (4.34% to 340.56) |
| WEC | BULLISH | near_resistance (4.36% to 120.92) |
| VTR | BULLISH | near_resistance (1.54% to 92.08) |
| EQIX | BULLISH | near_resistance (2.36% to 1079.1) |
| VLO | BULLISH | near_resistance (4.02% to 380.67) |
| HWM | BULLISH | near_resistance (1.17% to 246.74) |
| KMI | BULLISH | near_resistance (1.59% to 33.8) |
| ECHO | BULLISH | near_resistance (4.38% to 104.85) |
| WMB | BULLISH | near_resistance (1.7% to 74.83) |
| VST | BULLISH | near_resistance (1.15% to 150.0) |
| IEX | BULLISH | near_resistance (4.91% to 242.05) |
| IGV | BULLISH | near_resistance (2.44% to 105.93) |
| OKE | BULLISH | near_resistance (2.3% to 94.49) |
| TEL | BULLISH | near_resistance (3.52% to 223.89) |
| SKYD | BULLISH | near_resistance (2.08% to 8.81) |
| ESS | BULLISH | near_resistance (2.5% to 281.82) |
| PH | BULLISH | near_resistance (3.85% to 978.71) |
| AME | BULLISH | near_resistance (3.44% to 245.56) |
| IBKR | BULLISH | near_resistance (2.21% to 83.78) |
| SCHW | BULLISH | near_resistance (0.27% to 95.02) |
| TRMB | BULLISH | near_resistance (0.85% to 57.13) |
| INVH | BULLISH | near_resistance (2.24% to 28.05) |
| QQQ | BULLISH | near_resistance (3.95% to 695.57) |
| SPY | BULLISH | near_resistance (4.72% to 763.01) |
| STLD | BULLISH | gap_down_5d (dates: ['2026-12-17 (2.6%)']) |
| EME | BULLISH | near_resistance (4.21% to 705.33) |
| ROK | BULLISH | near_resistance (4.36% to 414.68) |

## Today's Entry Plan
**Trade/hold decision: HOLD (gate failed)** — no new entries.

15 stocks score >= 6, listed for reference only (prices are the Dec 22 close):

| Ticker | Tier | Score | Entry | Stop | Stop % | T1 | R/R | Nearest resistance | Shares | Order |
|---|---|---|---|---|---|---|---|---|---|---|
| STT | BULLISH | 8/10 | 156.35 | 153.95 | 1.54% | 168.62 | 5.11 | 7.84% above | 31 | bracket (not placed) |
| AIZ | BULLISH | 7/10 | 301.5 | 294.16 | 2.43% | 325.73 | 3.3 | 8.04% above | 16 | bracket (not placed) |
| ALLE | BULLISH | 7/10 | 180.6 | 177.9 | 1.5% | 191.96 | 4.21 | 6.29% above | 27 | bracket (not placed) |
| BE | BULLISH | 7/10 | 206.98 | 201.93 | 2.44% | 217.76 | 2.13 | 5.21% above | 24 | bracket (not placed) |
| COST | BULLISH | 7/10 | 1047.61 | 1016.18 | 3.0% | 1110.47 | 2.0 | 5.08% above | 4 | bracket (not placed) |
| FERG | BULLISH | 7/10 | 237.28 | 232.4 | 2.06% | 261.26 | 4.91 | 10.11% above | 21 | bracket (not placed) |
| HIG | BULLISH | 7/10 | 127.92 | 124.08 | 3.0% | 135.6 | 2.0 | 5.44% above | 39 | bracket (not placed) |
| JPM | BULLISH | 7/10 | 307.53 | 298.3 | 3.0% | 329.89 | 2.42 | 7.27% above | 16 | bracket (not placed) |
| KIM | BULLISH | 7/10 | 24.58 | 23.99 | 2.4% | 25.84 | 2.14 | 5.15% above | 203 | bracket (not placed) |
| MRK | BULLISH | 7/10 | 136.16 | 134.22 | 1.42% | 147.53 | 5.86 | 8.35% above | 36 | bracket (not placed) |
| TPR | BULLISH | 7/10 | 122.44 | 119.86 | 2.11% | 132.98 | 4.09 | 8.61% above | 40 | bracket (not placed) |
| WFC | BULLISH | 7/10 | 78.31 | 77.81 | 0.64% | 82.64 | 8.66 | 5.53% above | 63 | bracket (not placed) |
| EQT | BULLISH | 6/10 | 48.4 | 48.15 | 0.52% | 51.95 | 14.2 | 7.35% above | 103 | bracket (not placed) |
| GILD | BULLISH | 6/10 | 161.52 | 156.67 | 3.0% | 171.22 | 2.0 | 5.96% above | 30 | bracket (not placed) |
| WMT | BULLISH | 6/10 | 122.93 | 119.24 | 3.0% | 130.31 | 2.0 | 5.6% above | 40 | bracket (not placed) |

# Research Log — Last Run: 2026-12-24 07:40 ET (pre-market)

## Account Snapshot
Equity $100,000 | Cash $100,000 | Buying power $400,000 | Open P&L $0 | Open positions 0/5 | Weekly entries 0/3 (PAPER)

## Global Gate
| Indicator | Value | Rule | Result |
|---|---|---|---|
| S&P 500 Monthly RSI | 66.73 | > 60 | pass |
| S&P 500 Weekly RSI | 49.44 | > 50 | **FAIL** |
| VIX | 15.58 | < 25 | pass |
| DXY 20d change | +2.12% | < 3% | pass |
| 10Y yield | 5.028% (+0.18 over 20d) | commentary | rising, above 5% |

**Verdict: FAILED** (SPX W-RSI 49.44 < 50, up from 47.95 yesterday). Scan and scoring continued; no new entries.

## Event Risk
- Today is a half session (close 13:00 ET). Market closed Friday Dec 25. Thin liquidity.
- Press reports: US-China trade truce extended six months; semiconductor export restrictions remain a concern. Futures slightly higher pre-market.
- No FOMC meeting within 3 days.
- Company earnings dates were **not** checked in this run.

## Risk Factors
- Gate failed: SPX weekly RSI below 50.
- Every sector ETF has weekly RSI < 60, so P2 fails for every stock today.
- Tight stops under 1% (noise risk): FTV 0.77%, HST 0.54%, WMT 0.52%, BNY 0.81%, FERG 0.99%. Their high R/R comes from the tight stop.
- Where R/R shows 2.0, T1 is set at 2R and can sit beyond the nearest resistance.
- No held positions.

## Scan Notes
- Coverage: 521 tickers (full S&P 500 + universe.json), 1 error (VYLR, insufficient data). Data through the Dec 23 close.
- Run via a temporary wrapper (repo code unchanged): browser-style User-Agent for the Wikipedia list, retry on Alpaca HTTP 429, and dot-format symbols (BRK.B). Worth adding to tools/.
- yfinance and lxml had to be installed in the run environment (lxml is not in requirements.txt).
- Starting state was carried over from the Dec 23 run's branch (claude/gallant-maxwell-99vf94); main does not receive run commits.

## Scanner Output
### Sector ETF Snapshot
| Sector | Weekly RSI | Monthly RSI | P2 (>60) |
|---|---|---|---|
| Technology | 46.82 | 60.72 | fail |
| Financials | 50.08 | 70.07 | fail |
| Healthcare | 57.18 | 68.11 | fail |
| Energy | 50.25 | 65.16 | fail |
| Consumer_Discretionary | 53.6 | 71.17 | fail |
| Consumer_Staples | 53.26 | 63.69 | fail |
| Industrials | 49.27 | 67.98 | fail |
| Materials | 45.36 | 54.45 | fail |
| Utilities | 50.42 | 58.4 | fail |
| Real_Estate | 55.39 | 63.7 | fail |
| Communication_Services | 58.27 | 65.99 | fail |

### GFS
None.

### ADVANCE GFS
| Ticker | Sector | M-RSI | W-RSI | D-RSI | Price | Score | Status | Failed |
|---|---|---|---|---|---|---|---|---|
| ZS | Technology | 69.94 | 63.11 | 63.12 [BRS] | 287.19 | 5/8 | WATCH | P2, P8 |
| BIIB | Healthcare | 71.75 | 79.93 | 64.92 | 300.7 | 2/8 | WATCH | P2, P9 |
| BR | Industrials | 62.97 | 60.31 | 62.0 | 196.96 | 2/8 | WATCH | P2, P9 |
| GEN | Technology | 62.12 | 62.46 | 59.91 | 32.24 | 2/8 | WATCH | P2, P9 |
| IDXX | Healthcare | 69.97 | 69.99 | 62.65 | 724.64 | 2/8 | WATCH | P2, P9 |
| NDAQ | Financials | 72.72 | 69.12 | 62.73 | 114.25 | 2/8 | WATCH | P2, P9 |
| PG | Consumer_Staples | 72.03 | 74.34 | 60.13 | 175.16 | 2/8 | WATCH | P2, P9 |
| BRK.B | Financials | 76.06 | 66.29 | 62.59 [BRS] | 585.3 | 1/8 | WATCH | P2, P9, P10 |
| CAH | Healthcare | 77.63 | 64.35 | 63.95 | 278.21 | 1/8 | WATCH | P2, P8, P9 |
| DGX | Healthcare | 78.03 | 69.88 | 59.8 | 270.55 | 1/8 | WATCH | P2, P8, P9 |
| IQV | Healthcare | 62.24 | 60.6 | 61.55 [BRS] | 272.28 | 1/8 | WATCH | P2, P8, P9 |
| MCK | Healthcare | 78.95 | 70.59 | 59.21 | 1086.32 | 1/8 | WATCH | P2, P8, P9 |
| OKTA | Technology | 87.15 | 61.98 | 61.2 [BRS] | 230.92 | 1/8 | WATCH | P2, P8, P9 |
| PTC | Technology | 64.37 | 69.07 | 59.13 | 196.42 | 1/8 | WATCH | P2, P8, P9 |
| VRSN | Technology | 72.75 | 66.97 | 63.08 | 338.2 | 1/8 | WATCH | P2, P8, P9 |
| DRI | Consumer_Discretionary | 73.49 | 63.05 | 59.04 | 242.91 | 0/8 | WATCH | P2, P8, P9, P10 |
| LYV | Communication_Services | 76.3 | 65.09 | 64.96 | 195.96 | 0/8 | WATCH | P2, P8, P9, P10 |
| MA | Financials | 74.58 | 67.48 | 60.25 | 673.11 | 0/8 | WATCH | P2, P8, P9, P10 |
| V | Financials | 78.27 | 71.03 | 62.54 | 440.44 | 0/8 | WATCH | P2, P8, P9, P10 |

### BULLISH
| Ticker | Sector | M-RSI | W-RSI | D-RSI | Price | Score | Status | Failed |
|---|---|---|---|---|---|---|---|---|
| AIZ | Financials | 76.56 | 58.84 | 47.04 [BRS] | 304.04 | 8/10 | QUALIFIES (gate failed) | P2 |
| COST | Consumer_Staples | 70.51 | 57.48 | 47.57 [BRS] | 1046.79 | 8/10 | QUALIFIES (gate failed) | P2 |
| FTV | Industrials | 66.23 | 56.05 | 49.39 [BRS] | 64.68 | 8/10 | QUALIFIES (gate failed) | P2 |
| HIG | Financials | 61.65 | 43.63 | 42.33 [BRS] | 127.78 | 8/10 | QUALIFIES (gate failed) | P2 |
| HST | Real_Estate | 69.32 | 52.31 | 40.96 [BRS] | 24.05 | 8/10 | QUALIFIES (gate failed) | P2 |
| STT | Financials | 66.08 | 43.18 | 45.24 [BRS] | 157.36 | 8/10 | QUALIFIES (gate failed) | P2 |
| WMT | Consumer_Staples | 69.08 | 54.76 | 47.96 [BRS] | 123.32 | 8/10 | QUALIFIES (gate failed) | P2 |
| XYZ | Financials | 68.8 | 47.26 | 44.08 [BRS] | 73.87 | 8/10 | QUALIFIES (gate failed) | P2 |
| BNY | Financials | 71.17 | 46.15 | 46.81 [BRS] | 141.26 | 7/10 | QUALIFIES (gate failed) | P2, P8 |
| FERG | Industrials | 61.78 | 51.08 | 45.93 [BRS] | 241.31 | 7/10 | QUALIFIES (gate failed) | P2, P8 |
| MRK | Healthcare | 63.67 | 50.25 | 45.54 [BRS] | 137.88 | 7/10 | QUALIFIES (gate failed) | P2, P8 |
| TPR | Consumer_Discretionary | 65.12 | 47.24 | 48.25 [BRS] | 122.78 | 7/10 | QUALIFIES (gate failed) | P2, P10 |
| C | Financials | 61.89 | 40.43 | 45.6 [BRS] | 111.48 | 6/10 | QUALIFIES (gate failed) | P2, P8, P10 |
| EQT | Energy | 61.68 | 42.86 | 44.97 [BRS] | 48.23 | 6/10 | QUALIFIES (gate failed) | P2, P8, P10 |
| GILD | Healthcare | 69.75 | 56.01 | 46.23 [BRS] | 161.97 | 6/10 | QUALIFIES (gate failed) | P2, P8, P10 |
| HAS | Consumer_Discretionary | 62.23 | 54.36 | 39.74 | 107.44 | 6/10 | QUALIFIES (gate failed) | P2, P7 |
| PWR | Industrials | 70.15 | 53.93 | 58.48 [BRS] | 664.55 | 6/10 | QUALIFIES (gate failed) | P2, P8, P10 |
| HWM | Industrials | 66.42 | 55.28 | 64.67 [BRS] | 247.55 | 5/10 | WATCH | P2, P7, P10 |
| JPM | Financials | 65.37 | 41.65 | 45.75 [BRS] | 308.83 | 5/10 | WATCH | P2, P7, P10 |
| LLY | Healthcare | 62.21 | 55.86 | 42.21 [BRS] | 1328.69 | 5/10 | WATCH | P2, P7, P8 |
| ALL | Financials | 68.82 | 56.17 | 52.71 [BRS] | 261.0 | 4/10 | WATCH | P2, P9 |
| ALLE | Industrials | 62.86 | 59.07 | 43.97 [BRS] | 180.96 | 4/10 | WATCH | P2, P9 |
| APH | Technology | 67.72 | 50.97 | 52.29 [BRS] | 78.29 | 4/10 | WATCH | P2, P9 |
| ATO | Utilities | 62.49 | 45.26 | 43.67 [BRS] | 165.42 | 4/10 | WATCH | P2, P9 |
| AXON | Industrials | 64.45 | 49.16 | 61.2 [BRS] | 423.88 | 4/10 | WATCH | P2, P9 |
| INCY | Healthcare | 66.39 | 48.23 | 43.3 | 114.23 | 4/10 | WATCH | P2, P9 |
| ITW | Industrials | 62.88 | 52.23 | 51.13 [BRS] | 278.69 | 4/10 | WATCH | P2, P9 |
| JNJ | Healthcare | 62.31 | 47.9 | 39.72 | 256.15 | 4/10 | WATCH | P2, P9 |
| KEYS | Technology | 65.83 | 50.12 | 53.27 [BRS] | 312.87 | 4/10 | WATCH | P2, P9 |
| PGR | Financials | 63.26 | 54.02 | 50.23 [BRS] | 227.5 | 4/10 | WATCH | P2, P9 |
| SPG | Real_Estate | 67.2 | 53.88 | 45.23 [BRS] | 222.41 | 4/10 | WATCH | P2, P9 |
| TJX | Consumer_Discretionary | 64.72 | 47.04 | 51.49 [BRS] | 138.92 | 4/10 | WATCH | P2, P9 |
| AAPL | Technology | 73.56 | 56.47 | 49.69 [BRS] | 342.27 | 3/10 | WATCH | P2, P8, P9 |
| AMD | Technology | 60.47 | 51.17 | 53.09 [BRS] | 487.45 | 3/10 | WATCH | P2, P8, P9 |
| BEN | Financials | 65.4 | 46.59 | 41.32 [BRS] | 31.24 | 3/10 | WATCH | P2, P8, P9 |
| DLR | Real_Estate | 61.1 | 47.84 | 54.81 [BRS] | 173.78 | 3/10 | WATCH | P2, P8, P9 |
| DVA | Healthcare | 61.32 | 41.03 | 48.12 [BRS] | 163.15 | 3/10 | WATCH | P2, P8, P9 |
| DXCM | Healthcare | 61.57 | 50.84 | 52.16 [BRS] | 80.56 | 3/10 | WATCH | P2, P8, P9 |
| EVRG | Utilities | 68.62 | 50.6 | 47.48 [BRS] | 83.81 | 3/10 | WATCH | P2, P9, P10 |
| FAST | Industrials | 74.27 | 54.69 | 48.11 [BRS] | 52.06 | 3/10 | WATCH | P2, P8, P9 |
| GNRC | Industrials | 61.44 | 53.98 | 56.15 [BRS] | 225.12 | 3/10 | WATCH | P2, P8, P9 |
| HLT | Consumer_Discretionary | 75.24 | 55.32 | 39.25 | 351.89 | 3/10 | WATCH | P2, P9, P10 |
| IEX | Industrials | 70.9 | 52.7 | 49.78 [BRS] | 230.13 | 3/10 | WATCH | P2, P8, P9 |
| IVZ | Financials | 60.86 | 47.53 | 48.91 [BRS] | 28.0 | 3/10 | WATCH | P2, P9, P10 |
| JCI | Industrials | 69.44 | 50.8 | 54.33 [BRS] | 142.67 | 3/10 | WATCH | P2, P8, P9 |
| KIM | Real_Estate | 66.04 | 54.24 | 48.73 [BRS] | 24.83 | 3/10 | WATCH | P2, P8, P9 |
| L | Financials | 64.63 | 43.97 | 43.58 [BRS] | 105.45 | 3/10 | WATCH | P2, P9, P10 |
| LNT | Utilities | 60.94 | 49.99 | 45.96 [BRS] | 70.41 | 3/10 | WATCH | P2, P9, P10 |
| MAR | Consumer_Discretionary | 73.85 | 56.15 | 39.56 | 399.0 | 3/10 | WATCH | P2, P9, P10 |
| MCO | Financials | 64.26 | 50.7 | 50.57 [BRS] | 481.94 | 3/10 | WATCH | P2, P9, P10 |
| NTAP | Technology | 68.51 | 56.9 | 63.77 [BRS] | 202.89 | 3/10 | WATCH | P2, P8, P9 |
| REG | Real_Estate | 60.31 | 43.52 | 41.89 [BRS] | 72.95 | 3/10 | WATCH | P2, P8, P9 |
| RJF | Financials | 62.1 | 43.94 | 43.78 [BRS] | 153.63 | 3/10 | WATCH | P2, P9, P10 |
| SCHW | Financials | 66.07 | 49.72 | 59.31 [BRS] | 95.33 | 3/10 | WATCH | P2, P8, P9 |
| SJM | Consumer_Staples | 62.44 | 54.32 | 47.56 [BRS] | 127.79 | 3/10 | WATCH | P2, P8, P9 |
| SNA | Industrials | 64.47 | 41.82 | 48.68 [BRS] | 349.98 | 3/10 | WATCH | P2, P9, P10 |
| TEM | Microcap | 63.51 | 52.39 | 55.33 [BRS] | 67.24 | 3/10 | WATCH | P2, P8, P9 |
| TRV | Financials | 73.16 | 55.26 | 43.82 [BRS] | 383.14 | 3/10 | WATCH | P2, P9, P10 |
| UNP | Industrials | 64.36 | 51.44 | 49.13 [BRS] | 288.88 | 3/10 | WATCH | P2, P9, P10 |
| WFC | Financials | 67.48 | 45.41 | 50.81 [BRS] | 79.42 | 3/10 | WATCH | P2, P9, P10 |
| WRB | Financials | 66.72 | 52.57 | 45.33 [BRS] | 73.95 | 3/10 | WATCH | P2, P9, P10 |
| XLV | ETF | 68.11 | 57.18 | 48.06 [BRS] | 179.75 | 3/10 | WATCH | P2, P8, P9 |
| AEE | Utilities | 63.74 | 49.91 | 46.95 [BRS] | 108.6 | 2/10 | WATCH | P2, P8, P9, P10 |
| AMP | Financials | 61.38 | 44.54 | 46.01 [BRS] | 478.56 | 2/10 | WATCH | P2, P8, P9, P10 |
| APO | Financials | 63.5 | 46.47 | 49.92 [BRS] | 115.66 | 2/10 | WATCH | P2, P8, P9, P10 |
| AXP | Financials | 61.8 | 41.65 | 46.11 [BRS] | 302.48 | 2/10 | WATCH | P2, P8, P9, P10 |
| CB | Financials | 64.23 | 54.42 | 46.38 [BRS] | 360.16 | 2/10 | WATCH | P2, P8, P9, P10 |
| CINF | Financials | 68.19 | 51.96 | 43.83 [BRS] | 178.49 | 2/10 | WATCH | P2, P8, P9, P10 |
| CSX | Industrials | 70.54 | 51.1 | 47.77 [BRS] | 49.08 | 2/10 | WATCH | P2, P8, P9, P10 |
| CVX | Energy | 65.15 | 52.03 | 51.75 [BRS] | 208.49 | 2/10 | WATCH | P2, P8, P9, P10 |
| DDOG | Technology | 60.21 | 47.5 | 52.56 [BRS] | 195.2 | 2/10 | WATCH | P2, P7, P9 |
| DE | Industrials | 70.21 | 50.65 | 49.63 [BRS] | 638.0 | 2/10 | WATCH | P2, P8, P9, P10 |
| EG | Financials | 67.4 | 54.4 | 44.39 [BRS] | 397.85 | 2/10 | WATCH | P2, P8, P9, P10 |
| EOG | Energy | 63.94 | 50.87 | 50.5 [BRS] | 146.41 | 2/10 | WATCH | P2, P8, P9, P10 |
| GDDY | Technology | 62.33 | 51.69 | 49.78 [BRS] | 102.92 | 2/10 | WATCH | P2, P7, P9 |
| GRMN | Consumer_Discretionary | 66.28 | 52.9 | 51.63 [BRS] | 281.52 | 2/10 | WATCH | P2, P8, P9, P10 |
| IONQ | Microcap | 62.21 | 45.93 | 50.85 [BRS] | 31.2 | 2/10 | WATCH | P2, P7, P9 |
| KO | Consumer_Staples | 66.56 | 58.08 | 44.74 [BRS] | 93.58 | 2/10 | WATCH | P2, P8, P9, P10 |
| MNST | Consumer_Staples | 62.2 | 50.06 | 52.41 [BRS] | 44.39 | 2/10 | WATCH | P2, P7, P9 |
| PCAR | Industrials | 60.13 | 43.58 | 49.27 [BRS] | 106.28 | 2/10 | WATCH | P2, P8, P9, P10 |
| PNW | Utilities | 61.9 | 46.91 | 41.46 [BRS] | 98.8 | 2/10 | WATCH | P2, P8, P9, P10 |
| PSX | Energy | 74.18 | 54.64 | 54.07 [BRS] | 251.76 | 2/10 | WATCH | P2, P8, P9, P10 |
| ULTA | Consumer_Discretionary | 62.38 | 54.1 | 44.13 [BRS] | 612.78 | 2/10 | WATCH | P2, P8, P9, P10 |
| VEEV | Healthcare | 62.39 | 54.46 | 47.25 [BRS] | 272.34 | 2/10 | WATCH | P2, P7, P9 |
| WAB | Industrials | 74.68 | 53.66 | 51.9 [BRS] | 289.07 | 2/10 | WATCH | P2, P8, P9, P10 |
| BE | Industrials | 62.41 | 50.87 | 57.58 [BRS] | 217.36 | 1/10 | WATCH | P2, P7, P8, P9 |
| CL | Consumer_Staples | 60.34 | 55.79 | 46.97 [BRS] | 95.8 | 1/10 | WATCH | P2, P7, P9, P10 |
| CRWD | Technology | 77.45 | 57.71 | 57.7 [BRS] | 257.08 | 1/10 | WATCH | P2, P7, P8, P9 |
| GPN | Financials | 65.36 | 53.08 | 49.45 [BRS] | 89.44 | 1/10 | WATCH | P2, P7, P8, P9 |
| NI | Utilities | 61.62 | 48.41 | 45.94 [BRS] | 43.18 | 1/10 | WATCH | P2, P7, P8, P9 |
| TSLA | Consumer_Discretionary | 67.95 | 52.54 | 55.51 [BRS] | 394.03 | 1/10 | WATCH | P2, P7, P8, P9 |
| TXN | Technology | 61.24 | 54.42 | 53.84 [BRS] | 293.75 | 1/10 | WATCH | P2, P7, P8, P9 |
| WST | Healthcare | 67.06 | 56.13 | 50.72 [BRS] | 378.67 | 1/10 | WATCH | P2, P7, P8, P9 |
| HUM | Healthcare | 74.43 | 59.26 | 55.7 [BRS] | 434.49 | 0/10 | WATCH | P2, P7, P8, P9, P10 |
| MET | Financials | 68.64 | 46.78 | 41.51 [BRS] | 91.28 | 0/10 | WATCH | P2, P7, P8, P9, P10 |
| MPC | Energy | 71.42 | 50.95 | 47.76 [BRS] | 364.85 | 0/10 | WATCH | P2, P7, P8, P9, P10 |

### ABCT1 (informational, no plan)
| Ticker | M-RSI | W-RSI | D-RSI |
|---|---|---|---|
| TKO | 73.41 | 64.79 | 67.6 |
| RVTY | 67.8 | 64.45 | 56.49 |
| CAH | 77.63 | 64.35 | 63.95 |
| DPZ | 63.71 | 64.09 | 65.84 |
| ADP | 66.31 | 63.96 | 53.65 |
| FTNT | 76.73 | 63.91 | 71.95 |
| ANET | 71.33 | 63.77 | 68.47 |
| CRL | 80.88 | 63.72 | 57.6 |
| MTD | 60.33 | 63.66 | 48.88 |
| MRSH | 63.74 | 63.62 | 56.41 |
| CBOE | 66.05 | 63.59 | 56.26 |
| DLTR | 71.99 | 63.53 | 54.15 |
| ICE | 60.92 | 63.4 | 58.76 |
| ZS | 69.94 | 63.11 | 63.12 |
| DRI | 73.49 | 63.05 | 59.04 |
| CME | 64.7 | 62.87 | 58.58 |
| CTAS | 70.09 | 62.81 | 54.91 |
| CPAY | 77.35 | 62.73 | 58.44 |
| GEN | 62.12 | 62.46 | 59.91 |
| VZ | 64.92 | 62.02 | 71.26 |
| OKTA | 87.15 | 61.98 | 61.2 |
| ROIV | 86.94 | 61.78 | 53.8 |
| APP | 65.99 | 61.64 | 72.73 |
| CHTR | 61.41 | 61.64 | 65.85 |
| COR | 68.07 | 61.62 | 58.91 |
| DG | 60.53 | 61.12 | 57.48 |
| EXPD | 81.23 | 61.11 | 53.78 |
| WTW | 63.25 | 61.11 | 56.14 |
| RSG | 69.51 | 60.95 | 52.45 |
| FOXA | 68.57 | 60.9 | 65.9 |
| FOX | 69.67 | 60.88 | 65.16 |
| P | 70.86 | 60.8 | 67.77 |
| AJG | 63.13 | 60.79 | 53.66 |
| PLTR | 72.26 | 60.69 | 68.64 |
| CVNA | 60.87 | 60.66 | 65.83 |
| CHD | 71.83 | 60.66 | 48.15 |
| IQV | 62.24 | 60.6 | 61.55 |
| YUM | 63.77 | 60.5 | 52.96 |
| BR | 62.97 | 60.31 | 62.0 |
| TSN | 66.61 | 60.13 | 56.13 |
| EXR | 62.53 | 60.07 | 53.79 |
| FFIV | 67.79 | 60.06 | 69.39 |
| IBM | 60.62 | 59.98 | 63.39 |
| CASY | 64.79 | 59.85 | 69.14 |
| MMM | 67.12 | 59.58 | 51.68 |
| HUM | 74.43 | 59.26 | 55.7 |
| ALLE | 62.86 | 59.07 | 43.97 |

### Filtered Out
| Ticker | Tier | Reason |
|---|---|---|
| IBM | BULLISH | near_resistance (3.62% to 290.29) |
| MMM | BULLISH | near_resistance (4.82% to 194.4) |
| GM | BULLISH | near_resistance (1.88% to 92.28) |
| AMZN | BULLISH | near_resistance (0.63% to 274.86) |
| NUE | BULLISH | near_resistance (0.05% to 274.23) |
| ECL | BULLISH | near_resistance (4.03% to 316.8) |
| TRGP | BULLISH | near_resistance (1.8% to 316.67) |
| WEC | BULLISH | near_resistance (3.67% to 120.92) |
| TDY | BULLISH | near_resistance (2.52% to 687.2) |
| SPGI | BULLISH | near_resistance (2.62% to 481.07) |
| MO | BULLISH | near_resistance (4.48% to 80.29) |
| VTR | BULLISH | near_resistance (0.38% to 92.08) |
| CPRT | BULLISH | near_resistance (1.12% to 34.22) |
| ILMN | BULLISH | near_resistance (3.68% to 240.33) |
| WM | BULLISH | near_resistance (4.61% to 249.88) |
| EMR | BULLISH | near_resistance (4.79% to 172.25) |
| ECHO | BULLISH | near_resistance (1.8% to 104.85) |
| EQIX | BULLISH | near_resistance (1.61% to 1079.1) |
| NDSN | BULLISH | near_resistance (4.92% to 340.56) |
| URI | BULLISH | near_resistance (3.58% to 1171.57) |
| PSA | BULLISH | near_resistance (4.84% to 341.42) |
| KMI | BULLISH | near_resistance (0.64% to 33.8) |
| VLO | BULLISH | near_resistance (3.68% to 380.67) |
| WMB | BULLISH | near_resistance (1.38% to 74.83) |
| JBL | BULLISH | near_resistance (4.66% to 316.71) |
| TEL | BULLISH | near_resistance (2.6% to 223.89) |
| OKE | BULLISH | near_resistance (1.34% to 94.49) |
| VST | BULLISH | near_resistance (1.41% to 150.0) |
| IGV | BULLISH | near_resistance (2.29% to 105.93) |
| ESS | BULLISH | near_resistance (1.3% to 281.82) |
| NSC | BULLISH | near_resistance (3.93% to 342.99) |
| XEL | BULLISH | near_resistance (4.4% to 82.91) |
| AME | BULLISH | near_resistance (1.87% to 245.56) |
| PH | BULLISH | near_resistance (2.58% to 978.71) |
| HPE | BULLISH | near_resistance (3.6% to 51.76) |
| ZBRA | BULLISH | near_resistance (3.84% to 337.25) |
| INVH | BULLISH | near_resistance (1.06% to 28.05) |
| SKYD | BULLISH | near_resistance (3.95% to 8.81) |
| IBKR | BULLISH | near_resistance (2.02% to 83.78) |
| CNP | BULLISH | near_resistance (4.99% to 42.44) |
| SPY | BULLISH | near_resistance (3.88% to 763.01) |
| QQQ | BULLISH | near_resistance (2.71% to 695.57) |
| STLD | BULLISH | gap_down_5d (dates: ['2026-12-17 (2.6%)']) |
| TRMB | BULLISH | near_resistance (1.26% to 57.13) |
| EME | BULLISH | near_resistance (2.01% to 705.33) |
| ROK | BULLISH | near_resistance (2.95% to 414.68) |
| FRT | BULLISH | near_resistance (4.88% to 114.79) |

## Today's Entry Plan
**Trade/hold decision: HOLD (gate failed)** — no new entries.

17 stocks score >= 6, listed for reference only (prices are the Dec 23 close):

| Ticker | Tier | Score | Entry | Stop | Stop % | T1 | R/R | Nearest resistance | Shares | Order |
|---|---|---|---|---|---|---|---|---|---|---|
| AIZ | BULLISH | 8/10 | 304.04 | 294.92 | 3.0% | 325.73 | 2.38 | 7.13% above | 16 | bracket (not placed) |
| COST | BULLISH | 8/10 | 1046.79 | 1015.39 | 3.0% | 1109.59 | 2.0 | 5.17% above | 4 | bracket (not placed) |
| FTV | BULLISH | 8/10 | 64.68 | 64.18 | 0.77% | 68.06 | 6.76 | 5.22% above | 77 | bracket (not placed) |
| HIG | BULLISH | 8/10 | 127.78 | 123.95 | 3.0% | 135.44 | 2.0 | 5.56% above | 39 | bracket (not placed) |
| HST | BULLISH | 8/10 | 24.05 | 23.92 | 0.54% | 25.25 | 9.23 | 5.01% above | 207 | bracket (not placed) |
| STT | BULLISH | 8/10 | 157.36 | 153.95 | 2.17% | 168.62 | 3.3 | 7.15% above | 31 | bracket (not placed) |
| WMT | BULLISH | 8/10 | 123.32 | 122.68 | 0.52% | 129.81 | 10.14 | 5.26% above | 40 | bracket (not placed) |
| XYZ | BULLISH | 8/10 | 73.87 | 72.87 | 1.35% | 77.67 | 3.8 | 5.15% above | 67 | bracket (not placed) |
| BNY | BULLISH | 7/10 | 141.26 | 140.12 | 0.81% | 150.24 | 7.88 | 6.35% above | 35 | bracket (not placed) |
| FERG | BULLISH | 7/10 | 241.31 | 238.93 | 0.99% | 261.26 | 8.38 | 8.27% above | 20 | bracket (not placed) |
| MRK | BULLISH | 7/10 | 137.88 | 134.22 | 2.65% | 147.53 | 2.64 | 7.0% above | 36 | bracket (not placed) |
| TPR | BULLISH | 7/10 | 122.78 | 119.86 | 2.38% | 132.98 | 3.49 | 8.3% above | 40 | bracket (not placed) |
| C | BULLISH | 6/10 | 111.48 | 109.62 | 1.67% | 120.84 | 5.03 | 8.39% above | 44 | bracket (not placed) |
| EQT | BULLISH | 6/10 | 48.23 | 47.7 | 1.1% | 51.95 | 7.02 | 7.71% above | 103 | bracket (not placed) |
| GILD | BULLISH | 6/10 | 161.97 | 157.11 | 3.0% | 171.69 | 2.0 | 5.67% above | 30 | bracket (not placed) |
| HAS | BULLISH | 6/10 | 107.44 | 104.22 | 3.0% | 120.74 | 4.13 | 12.38% above | 46 | bracket (not placed) |
| PWR | BULLISH | 6/10 | 664.55 | 655.31 | 1.39% | 700.7 | 3.91 | 5.44% above | 7 | bracket (not placed) |

# Research Log — Last Run: 2026-12-22 07:40 ET (pre-market)

## Account Snapshot
Equity $100,000 | Cash $100,000 | Buying power $400,000 | Open P&L $0 | Open positions 0/5 | Weekly entries 0/3 (PAPER)

## Global Gate
| Indicator | Value | Rule | Result |
|---|---|---|---|
| S&P 500 Monthly RSI | 66.28 | > 60 | pass |
| S&P 500 Weekly RSI | 48.73 | > 50 | **FAIL** |
| VIX | 17.76 | < 25 | pass |
| DXY 20d change | +2.23% | < 3% | pass |
| 10Y yield | 5.01% (+0.092 over 20d) | commentary | rising, above 5% |

**Verdict: FAILED** (SPX W-RSI 48.73 < 50). Scan and scoring continued; no new entries.

## Event Risk
- FOMC raised rates 25bp to 4.00–4.25% on Dec 8–9 (second hike of 2026) and projected further hikes in 2027. No FOMC meeting within 3 days (next is late January; exact date not confirmed).
- Holiday week: thin liquidity.
- Company earnings dates were **not** checked in this run.

## Risk Factors
- Gate failed: SPX weekly RSI below 50.
- Every sector ETF has weekly RSI < 60, so P2 fails for every stock today.
- 10Y yield closed the 20-day window at 5.01%.
- Tight stops (noise risk): WFC 0.56%, CF 0.69%, XYZ 0.87%, PWR 1.07%. Their high R/R figures come from the tight stop.
- Where R/R shows about 2.0, T1 is set at 2R and can sit beyond the nearest resistance.
- No held positions.

## Scan Notes
- Coverage: 521 tickers (full S&P 500 + universe.json), 1 error (VYLR, insufficient data). The 2026-12-21 run covered only 137.
- Run via a temporary wrapper (repo code unchanged): browser-style User-Agent for the Wikipedia list (otherwise HTTP 403), retry on Alpaca HTTP 429, and dot-format symbols (BRK.B, BF.B). Worth adding to tools/.
- yfinance and lxml had to be installed in the run environment (lxml is not in requirements.txt).

## Scanner Output
### Sector ETF Snapshot
| Sector | Weekly RSI | Monthly RSI | P2 (>60) |
|---|---|---|---|
| Technology | 47.75 | 61.21 | fail |
| Financials | 48.16 | 68.82 | fail |
| Healthcare | 55.71 | 66.47 | fail |
| Energy | 48.61 | 63.93 | fail |
| Consumer_Discretionary | 52.42 | 70.34 | fail |
| Consumer_Staples | 50.3 | 62.11 | fail |
| Industrials | 47.62 | 67.26 | fail |
| Materials | 43.95 | 53.5 | fail |
| Utilities | 48.44 | 57.07 | fail |
| Real_Estate | 52.05 | 62.41 | fail |
| Communication_Services | 56.91 | 65.33 | fail |

### GFS
None.

### ADVANCE GFS
| Ticker | Sector | M-RSI | W-RSI | D-RSI | Price | Score | Status | Failed |
|---|---|---|---|---|---|---|---|---|
| SN | Consumer_Discretionary | 82.4 | 70.28 | 62.79 | 253.43 | 6/8 | QUALIFIES (gate failed) | P2 |
| ZS | Technology | 69.84 | 62.97 | 63.42 [BRS] | 286.08 | 5/8 | WATCH | P2, P8 |
| HUM | Healthcare | 74.74 | 60.13 | 59.9 [BRS] | 439.85 | 4/8 | WATCH | P2, P8, P10 |
| BIIB | Healthcare | 71.28 | 78.7 | 63.05 | 297.58 | 2/8 | WATCH | P2, P9 |
| CCL | Consumer_Discretionary | 67.39 | 61.18 | 61.96 | 31.11 | 2/8 | WATCH | P2, P9 |
| DPZ | Consumer_Discretionary | 63.15 | 61.47 | 61.24 | 365.83 | 2/8 | WATCH | P2, P9 |
| GEN | Technology | 62.15 | 62.51 | 60.89 | 32.27 | 2/8 | WATCH | P2, P9 |
| IDXX | Healthcare | 69.65 | 69.39 | 60.89 | 719.26 | 2/8 | WATCH | P2, P9 |
| VRSN | Technology | 72.07 | 65.24 | 59.33 | 332.62 | 2/8 | WATCH | P2, P9 |
| A | Healthcare | 75.37 | 68.62 | 60.81 | 186.91 | 1/8 | WATCH | P2, P8, P9 |
| IBM | Technology | 60.78 | 60.35 | 64.78 [BRS] | 281.56 | 1/8 | WATCH | P2, P9, P10 |
| LH | Healthcare | 75.13 | 73.92 | 59.01 | 380.66 | 1/8 | WATCH | P2, P9, P10 |
| UAE | ETF | 70.39 | 69.48 | 63.38 [BRS] | 22.9 | 1/8 | WATCH | P2, P8, P9 |
| WAT | Healthcare | 78.88 | 66.38 | 60.26 | 487.06 | 1/8 | WATCH | P2, P8, P9 |
| WELL | Real_Estate | 77.42 | 65.47 | 61.76 | 255.54 | 1/8 | WATCH | P2, P9, P10 |
| DIS | Communication_Services | 77.31 | 70.66 | 60.9 | 130.73 | 0/8 | WATCH | P2, P8, P9, P10 |
| IQV | Healthcare | 62.19 | 60.53 | 61.41 [BRS] | 272.04 | 0/8 | WATCH | P2, P8, P9, P10 |
| MSI | Technology | 72.3 | 70.64 | 64.47 | 560.44 | 0/8 | WATCH | P2, P8, P9, P10 |
| PTC | Technology | 64.41 | 69.14 | 60.69 | 196.55 | 0/8 | WATCH | P2, P8, P9, P10 |
| TMO | Healthcare | 65.17 | 65.67 | 60.04 | 721.87 | 0/8 | WATCH | P2, P8, P9, P10 |

### BULLISH
| Ticker | Sector | M-RSI | W-RSI | D-RSI | Price | Score | Status | Failed |
|---|---|---|---|---|---|---|---|---|
| STT | Financials | 65.17 | 41.94 | 42.32 [BRS] | 155.94 | 8/10 | QUALIFIES (gate failed) | P2 |
| TPR | Consumer_Discretionary | 65.29 | 47.5 | 48.79 [BRS] | 123.17 | 8/10 | QUALIFIES (gate failed) | P2 |
| XYZ | Financials | 68.53 | 46.87 | 42.77 [BRS] | 73.51 | 8/10 | QUALIFIES (gate failed) | P2 |
| ALLE | Industrials | 62.53 | 58.56 | 42.64 [BRS] | 180.36 | 7/10 | QUALIFIES (gate failed) | P2, P10 |
| AMP | Financials | 60.6 | 42.73 | 41.33 [BRS] | 472.45 | 7/10 | QUALIFIES (gate failed) | P2, P10 |
| BNY | Financials | 70.19 | 45.06 | 44.53 [BRS] | 140.09 | 7/10 | QUALIFIES (gate failed) | P2, P8 |
| COST | Consumer_Staples | 68.99 | 54.51 | 41.88 [BRS] | 1031.04 | 7/10 | QUALIFIES (gate failed) | P2, P10 |
| FERG | Industrials | 61.17 | 50.12 | 42.93 [BRS] | 238.97 | 7/10 | QUALIFIES (gate failed) | P2, P8 |
| HWM | Industrials | 66.29 | 54.92 | 65.18 [BRS] | 246.51 | 7/10 | QUALIFIES (gate failed) | P2, P8 |
| JPM | Financials | 64.54 | 40.15 | 42.64 [BRS] | 305.96 | 7/10 | QUALIFIES (gate failed) | P2, P10 |
| MRK | Healthcare | 62.2 | 48.66 | 40.92 [BRS] | 136.07 | 7/10 | QUALIFIES (gate failed) | P2, P8 |
| PWR | Industrials | 70.04 | 53.75 | 58.37 [BRS] | 662.4 | 7/10 | QUALIFIES (gate failed) | P2, P8 |
| WFC | Financials | 66.29 | 43.61 | 46.32 [BRS] | 78.25 | 7/10 | QUALIFIES (gate failed) | P2, P10 |
| WMT | Consumer_Staples | 67.89 | 52.9 | 42.05 [BRS] | 121.61 | 7/10 | QUALIFIES (gate failed) | P2, P8 |
| CF | Materials | 60.03 | 45.56 | 43.31 [BRS] | 110.91 | 6/10 | QUALIFIES (gate failed) | P2, P8, P10 |
| CHTR | Communication_Services | 61.01 | 59.82 | 63.42 [BRS] | 174.9 | 6/10 | QUALIFIES (gate failed) | P2, P7 |
| ALL | Financials | 67.84 | 54.66 | 49.04 [BRS] | 257.75 | 4/10 | WATCH | P2, P9 |
| APH | Technology | 68.81 | 51.77 | 53.93 [BRS] | 79.2 | 4/10 | WATCH | P2, P9 |
| CDNS | Technology | 62.21 | 50.52 | 56.48 [BRS] | 322.35 | 4/10 | WATCH | P2, P9 |
| CPRT | Industrials | 65.17 | 55.69 | 62.67 [BRS] | 33.42 | 4/10 | WATCH | P2, P9 |
| ITW | Industrials | 61.63 | 49.98 | 45.75 [BRS] | 274.86 | 4/10 | WATCH | P2, P9 |
| NSC | Industrials | 65.39 | 49.43 | 47.8 [BRS] | 321.33 | 4/10 | WATCH | P2, P9 |
| PGR | Financials | 62.35 | 52.1 | 45.47 [BRS] | 224.62 | 4/10 | WATCH | P2, P9 |
| PSA | Real_Estate | 60.99 | 52.09 | 41.41 [BRS] | 320.6 | 4/10 | WATCH | P2, P9 |
| RSG | Industrials | 68.06 | 58.61 | 44.74 [BRS] | 242.72 | 4/10 | WATCH | P2, P9 |
| SHW | Materials | 63.35 | 49.98 | 44.53 | 339.75 | 4/10 | WATCH | P2, P9 |
| SPG | Real_Estate | 66.06 | 51.75 | 39.38 | 219.5 | 4/10 | WATCH | P2, P9 |
| TJX | Consumer_Discretionary | 62.97 | 45.02 | 47.07 [BRS] | 136.34 | 4/10 | WATCH | P2, P9 |
| VEEV | Healthcare | 61.97 | 53.29 | 43.55 [BRS] | 268.88 | 4/10 | WATCH | P2, P9 |
| VLO | Energy | 75.03 | 53.33 | 55.67 [BRS] | 361.02 | 4/10 | WATCH | P2, P7, P8, P10 |
| WEC | Utilities | 62.56 | 54.57 | 45.74 [BRS] | 114.95 | 4/10 | WATCH | P2, P9 |
| WM | Industrials | 61.18 | 53.84 | 42.74 [BRS] | 235.48 | 4/10 | WATCH | P2, P9 |
| AIZ | Financials | 75.6 | 57.45 | 41.93 [BRS] | 300.79 | 3/10 | WATCH | P2, P8, P9 |
| AMD | Technology | 61.36 | 52.81 | 56.24 [BRS] | 504.91 | 3/10 | WATCH | P2, P8, P9 |
| APO | Financials | 63.61 | 46.69 | 50.35 [BRS] | 115.97 | 3/10 | WATCH | P2, P9, P10 |
| BE | Industrials | 61.85 | 49.97 | 55.58 [BRS] | 210.67 | 3/10 | WATCH | P2, P8, P9 |
| CINF | Financials | 67.6 | 50.85 | 40.62 [BRS] | 177.14 | 3/10 | WATCH | P2, P8, P9 |
| DLR | Real_Estate | 60.73 | 46.95 | 53.13 [BRS] | 172.36 | 3/10 | WATCH | P2, P8, P9 |
| DXCM | Healthcare | 61.37 | 50.58 | 51.48 [BRS] | 80.27 | 3/10 | WATCH | P2, P8, P9 |
| EMR | Industrials | 79.18 | 54.77 | 52.85 [BRS] | 162.6 | 3/10 | WATCH | P2, P9, P10 |
| EOG | Energy | 62.65 | 49.08 | 45.76 [BRS] | 143.58 | 3/10 | WATCH | P2, P9, P10 |
| EVRG | Utilities | 66.53 | 47.77 | 39.57 | 82.44 | 3/10 | WATCH | P2, P9, P10 |
| FAST | Industrials | 72.53 | 52.73 | 43.65 [BRS] | 51.45 | 3/10 | WATCH | P2, P8, P9 |
| FTV | Industrials | 65.89 | 55.46 | 47.81 [BRS] | 64.38 | 3/10 | WATCH | P2, P9, P10 |
| GDDY | Technology | 61.73 | 50.02 | 46.9 [BRS] | 101.28 | 3/10 | WATCH | P2, P9, P10 |
| GPN | Financials | 64.42 | 51.55 | 45.48 [BRS] | 87.85 | 3/10 | WATCH | P2, P8, P9 |
| JCI | Industrials | 69.12 | 50.11 | 52.93 [BRS] | 141.59 | 3/10 | WATCH | P2, P8, P9 |
| KIM | Real_Estate | 64.62 | 51.4 | 40.41 [BRS] | 24.46 | 3/10 | WATCH | P2, P8, P9 |
| KO | Consumer_Staples | 65.27 | 56.19 | 39.86 | 92.78 | 3/10 | WATCH | P2, P8, P9 |
| MAR | Consumer_Discretionary | 74.43 | 57.12 | 41.14 [BRS] | 401.18 | 3/10 | WATCH | P2, P9, P10 |
| MCO | Financials | 63.78 | 50.02 | 49.14 [BRS] | 479.35 | 3/10 | WATCH | P2, P9, P10 |
| MNST | Consumer_Staples | 61.37 | 47.98 | 47.19 [BRS] | 43.57 | 3/10 | WATCH | P2, P8, P9 |
| MO | Consumer_Staples | 68.53 | 54.95 | 48.58 [BRS] | 75.8 | 3/10 | WATCH | P2, P8, P9 |
| TRV | Financials | 72.03 | 53.62 | 39.63 | 379.22 | 3/10 | WATCH | P2, P9, P10 |
| TXN | Technology | 62.05 | 55.97 | 56.16 [BRS] | 299.01 | 3/10 | WATCH | P2, P8, P9 |
| ULTA | Consumer_Discretionary | 62.21 | 53.84 | 43.51 [BRS] | 611.3 | 3/10 | WATCH | P2, P9, P10 |
| UNP | Industrials | 62.44 | 48.74 | 41.13 [BRS] | 282.71 | 3/10 | WATCH | P2, P9, P10 |
| VST | Utilities | 66.06 | 53.33 | 65.33 [BRS] | 148.88 | 3/10 | WATCH | P2, P9, P10 |
| WST | Healthcare | 66.97 | 55.9 | 50.1 [BRS] | 377.87 | 3/10 | WATCH | P2, P8, P9 |
| XLV | ETF | 66.47 | 55.71 | 43.13 [BRS] | 178.05 | 3/10 | WATCH | P2, P8, P9 |
| AAPL | Technology | 73.43 | 56.33 | 49.31 [BRS] | 341.92 | 2/10 | WATCH | P2, P8, P9, P10 |
| AEE | Utilities | 62.53 | 47.77 | 40.66 [BRS] | 107.17 | 2/10 | WATCH | P2, P8, P9, P10 |
| AXON | Industrials | 65.06 | 51.5 | 70.22 [BRS] | 445.67 | 2/10 | WATCH | P2, P7, P9 |
| AXP | Financials | 61.09 | 40.29 | 42.84 [BRS] | 299.55 | 2/10 | WATCH | P2, P8, P9, P10 |
| CB | Financials | 62.73 | 52.1 | 40.48 [BRS] | 355.37 | 2/10 | WATCH | P2, P8, P9, P10 |
| CNP | Utilities | 63.55 | 47.74 | 46.34 [BRS] | 39.87 | 2/10 | WATCH | P2, P8, P9, P10 |
| CSX | Industrials | 68.52 | 48.73 | 40.75 [BRS] | 48.09 | 2/10 | WATCH | P2, P8, P9, P10 |
| CVX | Energy | 63.75 | 49.91 | 46.47 [BRS] | 204.35 | 2/10 | WATCH | P2, P8, P9, P10 |
| DE | Industrials | 68.81 | 48.91 | 45.4 [BRS] | 627.09 | 2/10 | WATCH | P2, P8, P9, P10 |
| EXPD | Industrials | 80.81 | 59.89 | 50.42 [BRS] | 199.3 | 2/10 | WATCH | P2, P7, P9 |
| GE | Industrials | 66.11 | 56.72 | 59.36 [BRS] | 349.38 | 2/10 | WATCH | P2, P8, P9, P10 |
| GRMN | Consumer_Discretionary | 65.32 | 51.84 | 47.72 [BRS] | 278.27 | 2/10 | WATCH | P2, P8, P9, P10 |
| IVZ | Financials | 60.61 | 47.11 | 48.07 [BRS] | 27.9 | 2/10 | WATCH | P2, P8, P9, P10 |
| MPC | Energy | 70.91 | 50.55 | 46.43 [BRS] | 362.47 | 2/10 | WATCH | P2, P8, P9, P10 |
| PNW | Utilities | 61.95 | 46.99 | 40.18 [BRS] | 98.85 | 2/10 | WATCH | P2, P8, P9, P10 |
| PSX | Energy | 73.79 | 53.74 | 51.35 [BRS] | 248.64 | 2/10 | WATCH | P2, P8, P9, P10 |
| WAB | Industrials | 72.38 | 51.72 | 47.38 [BRS] | 284.22 | 2/10 | WATCH | P2, P8, P9, P10 |
| XEL | Utilities | 63.43 | 50.44 | 46.73 [BRS] | 78.24 | 2/10 | WATCH | P2, P8, P9, P10 |
| CRWD | Technology | 77.36 | 57.56 | 57.61 [BRS] | 256.14 | 1/10 | WATCH | P2, P7, P8, P9 |
| HPE | Technology | 65.56 | 50.13 | 53.71 [BRS] | 48.45 | 1/10 | WATCH | P2, P7, P8, P9 |
| NTAP | Technology | 67.85 | 55.84 | 61.64 [BRS] | 198.5 | 1/10 | WATCH | P2, P7, P8, P9 |
| RJF | Financials | 61.8 | 43.23 | 41.91 [BRS] | 152.86 | 1/10 | WATCH | P2, P7, P9, P10 |
| SJM | Consumer_Staples | 60.27 | 51.18 | 39.28 | 124.47 | 1/10 | WATCH | P2, P7, P8, P9 |
| TEM | Microcap | 64.36 | 54.42 | 61.81 [BRS] | 71.2 | 1/10 | WATCH | P2, P7, P8, P9 |
| TSLA | Consumer_Discretionary | 67.68 | 52.16 | 54.58 [BRS] | 391.45 | 1/10 | WATCH | P2, P7, P8, P9 |
| TWLO | Technology | 60.41 | 44.02 | 43.51 [BRS] | 178.26 | 1/10 | WATCH | P2, P7, P9, P10 |
| URI | Industrials | 64.37 | 53.6 | 53.19 [BRS] | 1107.33 | 1/10 | WATCH | P2, P7, P8, P9 |
| NI | Utilities | 61.05 | 47.39 | 42.65 [BRS] | 42.9 | 0/10 | WATCH | P2, P7, P8, P9, P10 |

### ABCT1 (informational, no plan)
| Ticker | M-RSI | W-RSI | D-RSI |
|---|---|---|---|
| RVTY | 67.99 | 64.82 | 57.85 |
| BRK.B | 75.44 | 64.58 | 57.92 |
| MTD | 61.02 | 64.4 | 50.81 |
| TKO | 72.92 | 63.59 | 65.39 |
| ANET | 71.18 | 63.54 | 69.78 |
| CRL | 80.72 | 63.33 | 56.67 |
| FTNT | 76.28 | 63.01 | 70.36 |
| ZS | 69.84 | 62.97 | 63.42 |
| GEN | 62.15 | 62.51 | 60.89 |
| DRI | 72.97 | 62.24 | 58.33 |
| CBOE | 65.51 | 62.23 | 53.08 |
| LYV | 75.53 | 62.11 | 57.4 |
| ICE | 60.04 | 61.71 | 53.97 |
| APP | 65.99 | 61.64 | 73.08 |
| ADP | 65.03 | 61.62 | 49.01 |
| CAH | 74.73 | 61.52 | 54.12 |
| DPZ | 63.15 | 61.47 | 61.24 |
| MRSH | 62.24 | 61.3 | 49.34 |
| CCL | 67.39 | 61.18 | 61.96 |
| DLTR | 70.81 | 61.18 | 51.33 |
| CTAS | 69.24 | 61.14 | 52.15 |
| FFIV | 68.16 | 61.05 | 72.84 |
| CHD | 71.99 | 61.0 | 48.5 |
| OKTA | 86.61 | 60.85 | 58.5 |
| CPAY | 76.95 | 60.8 | 55.3 |
| CME | 63.56 | 60.76 | 52.24 |
| WTW | 62.92 | 60.62 | 54.9 |
| IQV | 62.19 | 60.53 | 61.41 |
| PLTR | 72.17 | 60.5 | 68.89 |
| VZ | 64.24 | 60.43 | 68.22 |
| CVNA | 60.72 | 60.38 | 65.25 |
| IBM | 60.78 | 60.35 | 64.78 |
| P | 70.48 | 60.3 | 67.04 |
| HUM | 74.74 | 60.13 | 59.9 |
| AJG | 62.73 | 60.01 | 51.3 |
| EXPD | 80.81 | 59.89 | 50.42 |
| CHTR | 61.01 | 59.82 | 63.42 |
| FOXA | 68.09 | 59.78 | 64.03 |
| FOX | 69.21 | 59.74 | 63.32 |
| GM | 70.08 | 59.62 | 64.97 |
| VTRS | 77.33 | 59.4 | 49.3 |
| MMM | 66.99 | 59.37 | 51.3 |

### Filtered Out
| Ticker | Tier | Reason |
|---|---|---|
| GM | BULLISH | near_resistance (2.47% to 93.69) |
| MMM | BULLISH | near_resistance (4.94% to 194.4) |
| TDY | BULLISH | near_resistance (1.59% to 687.2) |
| ILMN | BULLISH | near_resistance (0.28% to 238.63) |
| ECL | BULLISH | near_resistance (4.38% to 316.8) |
| EXR | BULLISH | near_resistance (4.92% to 162.88) |
| AMZN | BULLISH | near_resistance (2.12% to 275.23) |
| TRGP | BULLISH | near_resistance (2.64% to 316.67) |
| NDSN | BULLISH | near_resistance (3.76% to 340.56) |
| SPGI | BULLISH | near_resistance (3.32% to 481.07) |
| NUE | BULLISH | near_resistance (3.19% to 274.23) |
| JBL | BULLISH | near_resistance (1.67% to 316.71) |
| ECHO | BULLISH | near_resistance (2.64% to 104.85) |
| GNRC | BULLISH | near_resistance (4.54% to 238.84) |
| EQIX | BULLISH | near_resistance (2.26% to 1079.1) |
| IEX | BULLISH | near_resistance (4.24% to 242.05) |
| IGV | BULLISH | near_resistance (0.37% to 105.07) |
| KEYS | BULLISH | near_resistance (1.9% to 335.37) |
| WMB | BULLISH | near_resistance (1.56% to 74.83) |
| KMI | BULLISH | near_resistance (2.1% to 33.8) |
| TEL | BULLISH | near_resistance (2.76% to 223.89) |
| COHR | BULLISH | near_resistance (3.77% to 295.11) |
| AME | BULLISH | near_resistance (1.65% to 245.56) |
| OKE | BULLISH | near_resistance (3.63% to 94.49) |
| PH | BULLISH | near_resistance (3.41% to 978.71) |
| IBKR | BULLISH | near_resistance (0.9% to 83.78) |
| ZBRA | BULLISH | near_resistance (2.28% to 334.89) |
| IONQ | BULLISH | near_resistance (1.78% to 36.85) |
| SKYD | BULLISH | near_resistance (4.57% to 8.81) |
| QQQ | BULLISH | near_resistance (2.6% to 695.57) |
| DDOG | BULLISH | near_resistance (2.12% to 208.54) |
| SPY | BULLISH | near_resistance (4.3% to 763.01) |
| ESS | BULLISH | near_resistance (3.77% to 281.82) |
| SCHW | BULLISH | near_resistance (1.05% to 95.02) |
| TRMB | BULLISH | near_resistance (1.52% to 57.13) |
| EME | BULLISH | near_resistance (2.16% to 705.33) |
| ROK | BULLISH | near_resistance (4.17% to 414.68) |
| STLD | BULLISH | gap_down_5d (dates: ['2026-12-17 (2.6%)']) |

## Today's Entry Plan
**Trade/hold decision: HOLD (gate failed)** — no new entries.

17 stocks score >= 6, listed for reference only:

| Ticker | Tier | Score | Entry | Stop | Stop % | T1 | R/R | Nearest resistance | Shares | Order |
|---|---|---|---|---|---|---|---|---|---|---|
| STT | BULLISH | 8/10 | 155.94 | 153.95 | 1.28% | 168.62 | 6.37 | 8.13% above | 32 | bracket (not placed) |
| TPR | BULLISH | 8/10 | 123.17 | 119.86 | 2.69% | 132.98 | 2.96 | 7.96% above | 40 | bracket (not placed) |
| XYZ | BULLISH | 8/10 | 73.51 | 72.87 | 0.87% | 77.67 | 6.5 | 5.67% above | 68 | bracket (not placed) |
| ALLE | BULLISH | 7/10 | 180.36 | 177.9 | 1.36% | 191.96 | 4.72 | 6.43% above | 27 | bracket (not placed) |
| AMP | BULLISH | 7/10 | 472.45 | 458.28 | 3.0% | 500.79 | 2.0 | 5.35% above | 10 | bracket (not placed) |
| BNY | BULLISH | 7/10 | 140.09 | 135.89 | 3.0% | 150.24 | 2.42 | 7.24% above | 35 | bracket (not placed) |
| COST | BULLISH | 7/10 | 1031.04 | 1006.99 | 2.33% | 1100.88 | 2.9 | 6.77% above | 4 | bracket (not placed) |
| FERG | BULLISH | 7/10 | 238.97 | 232.4 | 2.75% | 261.26 | 3.39 | 9.33% above | 20 | bracket (not placed) |
| HWM | BULLISH | 7/10 | 246.51 | 239.24 | 2.95% | 261.05 | 2.0 | 5.76% above | 20 | bracket (not placed) |
| JPM | BULLISH | 7/10 | 305.96 | 296.78 | 3.0% | 329.89 | 2.61 | 7.82% above | 16 | bracket (not placed) |
| MRK | BULLISH | 7/10 | 136.07 | 134.22 | 1.36% | 147.53 | 6.19 | 8.42% above | 36 | bracket (not placed) |
| PWR | BULLISH | 7/10 | 662.4 | 655.31 | 1.07% | 700.7 | 5.4 | 5.78% above | 7 | bracket (not placed) |
| WFC | BULLISH | 7/10 | 78.25 | 77.81 | 0.56% | 82.64 | 9.98 | 5.62% above | 63 | bracket (not placed) |
| WMT | BULLISH | 7/10 | 121.61 | 118.44 | 2.61% | 129.81 | 2.59 | 6.74% above | 41 | bracket (not placed) |
| SN | ADVANCE GFS | 6/8 | 253.43 | 245.83 | 3.0% | trail (3-bar low) | n/a | 6.27% above | 19 | market (not placed) |
| CF | BULLISH | 6/10 | 110.91 | 110.15 | 0.69% | 118.14 | 9.51 | 6.52% above | 45 | bracket (not placed) |
| CHTR | BULLISH | 6/10 | 174.9 | 169.65 | 3.0% | 185.4 | 2.0 | 5.39% above | 28 | bracket (not placed) |

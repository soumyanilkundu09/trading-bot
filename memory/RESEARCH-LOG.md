# Research Log — Last Run: 2026-12-21 07:35 ET (pre-market)

## Account Snapshot
Equity $100,000 | Cash $100,000 | Buying power $400,000 | Open P&L $0 | Open positions 0/5 | Weekly entries 0/3 (PAPER)

## Global Gate
| Indicator | Value | Rule | Result |
|---|---|---|---|
| S&P 500 Monthly RSI | 64.90 | > 60 | pass |
| S&P 500 Weekly RSI | 47.52 | > 50 | **FAIL** |
| VIX | 17.61 | < 25 | pass |
| DXY 20d change | 1.75% | < 3% | pass |
| 10Y yield | 4.979% (+0.067 over 20d) | commentary | rising slightly |

**Verdict: FAILED** (SPX W-RSI 47.52 < 50). Scan and scoring continued; no new entries.
Note: `rsi_scan.py` printed gate_reason SPX_M=0/W=0/VIX=99 (yfinance was missing in its env); gate values above come from `market_data.py --macro` after installing yfinance. Scanner reported 137 symbols scanned (not ~503), 0 errors.

## Event Risk
Not verified from a calendar source in this run. Dec 21 is the week before Christmas (thin holiday liquidity); check whether an FOMC decision fell within the last week. No macro events confirmed within 3 days.

## Risk Factors
- Gate failed: SPX weekly RSI below 50.
- Sector weekly RSI P2 fails: Technology 47.61, Energy 47.75, Financials 48.05, Industrials 46.8. Consumer Staples 55.55, Healthcare 55.75, Cons. Disc 52.64 (all < 60) — P2 fails for every sector today.
- Scorer data flaws: DDOG T1 ($251.98) is 24% away and below-entry T2 order is inconsistent; WFC stop only 0.77%. Treat plans as reference only.
- No held positions.

## Scanner Output
GFS: none.

**ADVANCE GFS**
| Ticker | M-RSI | W-RSI | D-RSI | Price | Score |
|---|---|---|---|---|---|
| ZS | 69.69 | 62.76 | 62.94 | 284.44 | 5/8 SKIP |

**BULLISH** (scored)
| Ticker | Sector | M | W | D | Price | Score | Status |
|---|---|---|---|---|---|---|---|
| MRK | Healthcare | 62.25 | 48.7 | 41.01 | 136.12 | 7/10 | QUALIFIES (gate failed) |
| WFC | Financials | 66.45 | 43.82 | 46.84 | 78.41 | 7/10 | QUALIFIES (gate failed) |
| COST | Consumer_Staples | 69.91 | 56.5 | 44.64 | 1040.7 | 6/10 | QUALIFIES (gate failed) |
| WMT | Consumer_Staples | 68.0 | 53.09 | 42.44 | 121.76 | 6/10 | QUALIFIES (gate failed) |
| DDOG | Technology | 61.03 | 48.87 | 57.19 | 203.17 | 6/10 | QUALIFIES (gate failed) |
| AXON | Microcap | 64.93 | 51.02 | 69.37 | 441.13 | 4/10 | WATCH |
| IONQ | Microcap | 63.51 | 50.44 | 64.19 | 36.72 | 4/10 | WATCH |
| TJX | Consumer_Discretionary | 65.13 | 47.95 | 53.19 | 140.0 | 4/10 | WATCH |
| TXN | Technology | 62.19 | 56.24 | 56.54 | 299.92 | 3/10 | WATCH |
| AMD | Technology | 61.75 | 53.6 | 57.65 | 512.88 | 3/10 | WATCH |
| XLV | ETF | 66.5 | 55.75 | 43.2 | 178.08 | 3/10 | WATCH |
| IGV | ETF | 65.39 | 53.56 | 59.18 | 104.37 | 3/10 | WATCH |
| TEM | Microcap | 63.62 | 52.67 | 57.86 | 67.72 | 3/10 | WATCH |
| UNP | Industrials | 62.13 | 48.26 | 39.74 | 281.68 | 3/10 | WATCH |
| EOG | Energy | 61.72 | 47.66 | 41.91 | 141.47 | 3/10 | WATCH |
| SPY | ETF | 71.67 | 47.31 | 51.44 | 727.31 | 3/10 | WATCH |
| KO | Consumer_Staples | 66.25 | 57.73 | 42.45 | 93.39 | 2/10 | WATCH |
| VEEV | Technology | 62.15 | 53.85 | 44.81 | 270.39 | 2/10 | WATCH |
| PSX | Energy | 73.51 | 53.08 | 49.39 | 246.41 | 2/10 | WATCH |
| MPC | Energy | 70.33 | 50.1 | 44.98 | 359.77 | 2/10 | WATCH |
| DE | Industrials | 68.35 | 48.31 | 44.02 | 623.45 | 2/10 | WATCH |
| CVX | Energy | 62.55 | 47.86 | 41.15 | 200.66 | 2/10 | WATCH |
| AXP | Financials | 61.71 | 41.42 | 44.93 | 302.11 | 2/10 | WATCH |
| CRWD | Technology | 77.26 | 57.38 | 57.21 | 255.07 | 1/10 | WATCH |
| TSLA | Consumer_Discretionary | 67.89 | 52.47 | 55.37 | 393.46 | 1/10 | WATCH |
| AAPL | Technology | 71.95 | 54.66 | 45.58 | 337.98 | 0/10 | WATCH |

**ABCT1** (informational, no plan): TMO, MA, BRK.B, ZS, ANET, FTNT, APP, VZ, PLTR

**Filtered Out**
| Ticker | Tier | Reason |
|---|---|---|
| PLTR | BULLISH | near_resistance (4.21% to 212.91) |
| AMZN | BULLISH | near_resistance (3.99% to 275.23) |
| SPGI | BULLISH | near_resistance (4.8% to 483.45) |
| EQIX | BULLISH | near_resistance (2.34% to 1079.1) |
| GE | BULLISH | near_resistance (2.87% to 349.11) |
| CPRT | BULLISH | near_resistance (3.47% to 33.41) |
| CDNS | BULLISH | near_resistance (4.61% to 339.14) |
| QQQ | BULLISH | near_resistance (2.62% to 695.57) |
| SCHW | BULLISH | near_resistance (2.67% to 95.27) |

## Today's Entry Plan
**Trade/hold decision: HOLD (gate failed)** — no new entries.
Qualifying for reference only (score >= 6, gate failed):
| Ticker | Score | Entry | Stop | T1 | R/R | Shares | Order |
|---|---|---|---|---|---|---|---|
| MRK | 7/10 | 136.12 | 134.22 | 147.53 | 6.0 | 36 | market (not placed) |
| WFC | 7/10 | 78.41 | 77.81 | 82.64 | 7.1 | 63 | market (not placed) |
| COST | 6/10 | 1040.70 | 1009.48 | 1103.14 | 2.0 | 4 | market (not placed) |
| WMT | 6/10 | 121.76 | 118.11 | 129.81 | 2.2 | 41 | market (not placed) |
| DDOG | 6/10 | 203.17 | 197.07 | 251.98 | n/m | 24 | market (not placed) |

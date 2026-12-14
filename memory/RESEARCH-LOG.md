# Research Log — Last Run: 2026-12-14 07:35 ET (pre-market)

## Account Snapshot
Equity $100,000.00 | Cash $100,000.00 | Buying power $400,000 | Open P&L $0 | Open positions 0/5 | Weekly entries 0/3 (PAPER)

## Global Gate
| Indicator | Value | Requirement | Result |
|---|---|---|---|
| S&P 500 Monthly RSI | 58.64 | > 60 | FAIL |
| S&P 500 Weekly RSI | 41.17 | > 50 | FAIL |
| VIX | 23.56 | < 25 | pass (close to limit) |
| DXY 20d change | +2.16% | < 3% | pass |
| 10Y yield | 4.883% (20d chg -0.271) | commentary | falling |

**Verdict: FAILED** (SPX M-RSI 58.64 < 60, SPX W-RSI 41.17 < 50) — no new entries.
Note: `yfinance` was missing in the container at first; installed it so gate values are real (rsi_scan's own gate line showed placeholder zeros).

## Event Risk
No FOMC/macro calendar source available to this run; not verified. December FOMC is typically mid-month — check before any entry. VIX 23.56 near the 25 danger line.

## Risk Factors
- Gate failed: SPX weekly RSI 41 (bearish zone), monthly slipped below 60.
- Sector weekly RSI (P2): Tech 39.6, Industrials 44.4, Financials 46.1, Cons Disc 49.4, RE 50.5, Staples 56.0, Healthcare 57.2 — all below 60, so P2 fails everywhere.
- No open positions, so none below -7%.
- Data caveat: S&P 500 list fetch (Wikipedia) returned 403; scanner fell back to config/universe.json (137 tickers, not ~503).

## Scanner Output
Scanned 137 | Errors 0 | Filtered 6

### GFS
| Ticker | M | W | D | Price | Score | Decision |
|---|---|---|---|---|---|---|
| BRK.B | 71.7 | 60.2 | 42.3 | 560.69 | 3/10 | SKIP (P2, P8, P9) |

### ADVANCE GFS
| Ticker | M | W | D | Price | Score | Decision |
|---|---|---|---|---|---|---|
| PANW | 78.7 | 62.2 | 61.8 | 439.55 | 5/8 | SKIP (P2, P8) |
| ABNB | 68.5 | 61.7 | 60.0 | 189.57 | 0/8 | SKIP |

### BULLISH
| Ticker | M | W | D | Price | Score |
|---|---|---|---|---|---|
| MRK | 64.8 | 51.3 | 43.2 | 139.18 | 7/10 QUALIFIES (gate failed) |
| ANET | 64.8 | 53.3 | 51.1 | 189.57 | 6/10 QUALIFIES (gate failed) |
| IGV | 62.4 | 47.7 | 43.6 | 96.99 | 5/10 |
| AXON | 63.6 | 45.9 | 58.5 | 394.27 | 5/10 |
| WMT | 69.7 | 56.0 | 44.8 | 124.15 | 4/10 |
| SCHW | 63.1 | 41.8 | 43.2 | 90.36 | 4/10 |
| KO | 67.5 | 59.7 | 44.0 | 94.16 | 3/10 |
| FTNT | 73.6 | 57.7 | 61.6 | 173.06 | 3/10 |
| XLV | 67.8 | 57.2 | 43.6 | 179.47 | 3/10 |
| UNP | 63.7 | 50.4 | 39.9 | 286.65 | 3/10 |
| AMZN | 63.7 | 50.3 | 46.6 | 252.27 | 3/10 |
| DE | 69.1 | 49.2 | 42.7 | 629.28 | 3/10 |
| EQIX | 66.8 | 46.9 | 44.7 | 985.09 | 3/10 |
| TJX | 62.1 | 43.4 | 44.8 | 135.06 | 3/10 |
| ZS | 66.9 | 59.4 | 54.6 | 258.12 | 2/10 |
| AAPL | 72.1 | 54.9 | 40.4 | 338.50 | 2/10 |
| COST | 70.7 | 58.1 | 41.9 | 1048.58 | 1/10 |
| PLTR | 69.2 | 53.8 | 53.3 | 179.74 | 1/10 |
| CRWD | 73.9 | 53.3 | 47.2 | 231.34 | 1/10 |

### ABCT1 (informational, no plan)
PANW, ABNB, BRK.B, LLY, KO, ZS, CSCO

### Filtered Out
| Ticker | From | Reason |
|---|---|---|
| CSCO | BULLISH | near_resistance (3.1% to 121.21) |
| APP | BULLISH | near_resistance (1.3% to 454.15) |
| GE | BULLISH | near_resistance (0.2% to 346.79) |
| VZ | BULLISH | near_resistance (3.42% to 49.56) |
| CPRT | BULLISH | near_resistance (4.34% to 33.41) |
| IONQ | BULLISH | gap_down_5d (2026-12-08, 3.6%) |

## Today's Entry Plan
**Trade/hold decision: HOLD (gate failed)** — no new entries.

Reference only (would qualify if gate passed):
- **MRK** BULLISH 7/10 (Healthcare): entry ~139.18, stop 138.12, T1 147.53, R/R 7.88, 35 shares, market. Fails P2 (sector W-RSI 57.2), P8 (green vol 0.94x). 6.0% to resistance, at support (0.26%).
- **ANET** BULLISH 6/10 (Technology): entry ~189.57, stop 186.75, T1 200.19, R/R 3.77, 26 shares, market. Fails P2 (XLK W-RSI 39.6), P8, P10 (red vol 1.11x).

# Research Log — Last Run: 2026-12-08 07:45 ET (pre-market)

## Account Snapshot
Equity $100,000.00 | Cash $100,000.00 | Buying power $400,000 | Open P&L $0 | Open positions 0/5 | Weekly entries 0/3 (PAPER)

## Global Gate
| Indicator | Value | Rule | Result |
|---|---|---|---|
| SPX Monthly RSI | 62.66 | > 60 | ✅ |
| SPX Weekly RSI | 44.49 | > 50 | ❌ |
| VIX | 22.15 | < 25 | ✅ |
| DXY 20d change | +2.65% | < 3% | ✅ (close to limit; DXY 104.94) |
| US 10Y yield | 5.00% (+0.14 over 20d) | commentary | rising — equity headwind |

**Verdict: FAILED** — SPX W-RSI 44.49 < 50. No new entries.

## Event Risk
No FOMC/major macro event confirmed within 3 days (December FOMC expected ~Dec 15–16, not verified from a data source). 10Y at 5.0% and rising is a headwind.

## Risk Factors
- Gate failed (SPX weekly RSI 44.5 — below the 50 floor).
- Sector weekly RSI (P2): Technology 40.2, Industrials 47.2, Energy 51.4, Financials 52.2, Real Estate 53.6 all < 60. Passing: Consumer Staples 66.3, Healthcare 63.9.
- No open positions, so no held-position risk.
- Data note: S&P 500 list fetch from Wikipedia returned 403; scan covered config/universe.json only (137 tickers, not ~503). yfinance had to be pip-installed this run (it was missing, which first produced a bogus gate of 0/0/99).

## Scanner Output
Sector ETF snapshot (weekly RSI): Tech 40.2 | Industrials 47.2 | Energy 51.4 | Financials 52.2 | Real Estate 53.6 | Healthcare 63.9 | Staples 66.3

### GFS (0)
None.

### ADVANCE GFS (6)
| Ticker | M-RSI | W-RSI | D-RSI | Price | Score | Blockers |
|---|---|---|---|---|---|---|
| ZS | 65.3 | 62.5 | 63.1 | 273.67 | 5/8 | P2 (Tech W-RSI 40.2), P10 (red vol 1.78x) |
| COST | 61.3 | 69.3 | 60.1 | 1096.90 | 3/8 | P8, P9 (0.36% to res) |
| AMGN | 73.4 | 64.9 | 60.6 | 481.18 | 3/8 | P8, P9 (0.22%) |
| LLY | 64.9 | 64.5 | 60.1 | 1428.39 | 3/8 | P8, P9 (0.76%) |
| V | 75.6 | 70.0 | 62.0 | 433.55 | 1/8 | P2, P8, P9 (0.72%) |
| MA | 70.3 | 69.6 | 63.4 | 674.53 | 1/8 | P2, P9 (1.12%), P10 |

### BULLISH (13)
| Ticker | M-RSI | W-RSI | D-RSI | Price | Score | Decision | Blockers |
|---|---|---|---|---|---|---|---|
| JNJ | 72.4 | 53.7 | 46.5 | 267.88 | 6/10 | QUALIFIES (gate failed) | P9 (0.56% to res) |
| PM | 64.5 | 49.7 | 47.1 | 188.95 | 6/10 | QUALIFIES (gate failed) | P9 (0.28% to res) |
| FTNT | 67.7 | 56.2 | 64.3 | 168.40 | 3/10 | WATCH | P2, P9, P10 |
| PSX | 63.7 | 54.5 | 46.6 | 250.18 | 3/10 | WATCH | P2, P8, P9 |
| DE | 60.7 | 54.2 | 52.4 | 661.38 | 3/10 | WATCH | P2, P8, P9 |
| COP | 61.7 | 53.8 | 45.7 | 136.01 | 3/10 | WATCH | P2, P8, P9 (0.99%) |
| CVX | 61.4 | 53.7 | 46.7 | 211.94 | 3/10 | WATCH | P2, P8, P9 (0.4%) |
| MPC | 63.1 | 51.7 | 41.5 | 370.28 | 3/10 | WATCH | P2, P8, P9 |
| EQIX | 60.8 | 49.4 | 49.0 | 1007.67 | 3/10 | WATCH | P2, P8, P9 |
| WFC | 64.8 | 44.3 | 39.9 | 79.85 | 3/10 | WATCH | P2, P8, P9 |
| ANET | 63.5 | 53.8 | 52.4 | 191.17 | 2/10 | WATCH | P2, P8, P9, P10 |
| PLTR | 62.5 | 53.2 | 53.6 | 177.62 | 2/10 | WATCH | P2, P7, P9 |
| CRWD | 74.5 | 56.3 | 53.2 | 245.46 | 0/10 | BELOW THRESHOLD | all failed |

### ABCT1 (informational only)
AMGN, PANW, LLY, ZS, AAPL, ABNB

### Filtered Out
| Ticker | Tier | Reason |
|---|---|---|
| VRTX | BULLISH | near_resistance (4.69% to 571.74) |
| CSCO | BULLISH | near_resistance (1.85% to 112.69) |
| RTX | BULLISH | near_resistance (3.25% to 209.72) |

## Today's Entry Plan
Trade/hold decision: **HOLD (gate failed)** — no new entries.

For reference only, QUALIFIES (gate failed) — both fail P9 (price essentially at resistance), so not attractive even if the gate passed:
- **JNJ** (Healthcare, BULLISH 6/10): entry ~267.88, stop 265.22, T1 273.20, T2 275.86, R/R 2.0, 18 shares (~$4.8k, 4.8%), market/bracket. Resistance 0.56% away.
- **PM** (Consumer Staples, BULLISH 6/10): entry ~188.95, stop 186.38, T1 194.09, T2 196.66, R/R 2.0, 26 shares (~$4.9k, 4.9%). Resistance 0.28% away.

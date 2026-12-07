# Research Log — Last Run: 2026-12-07 07:35 ET (pre-market)

## Account Snapshot
Equity $100,000.00 | Cash $100,000.00 | Buying power $400,000.00 | Open P&L $0 | Open positions 0/5 | Weekly entries 0/3 (PAPER)

## Global Gate — ❌ FAILED
| Indicator | Value | Condition | Result |
|-----------|-------|-----------|--------|
| S&P 500 Monthly RSI | 64.78 | > 60 | ✅ |
| S&P 500 Weekly RSI | 46.27 | > 50 | ❌ |
| VIX | 22.44 | < 25 | ✅ (caution band 18–25) |
| DXY 20d change | +2.94% | < 3% | ✅ (borderline) |
| US 10Y yield | 5.02% (+0.16 over 20d) | commentary | Rising / headwind |

SPX price 7297.07, DXY 104.64. **Failed on: SPX W-RSI 46.27 < 50 → no new entries.**

## Event Risk
- **FOMC meeting Dec 8–9 (decision Wed Dec 9) — within 3 days.** Strategy Part 7 disqualifier; caution for market-open.
- 10Y yield at 5.02% and rising; DXY +2.94% 20d (near 3% limit); VIX 22.4.

## Risk Factors
- Technology sector weekly RSI 41.95 (P2 block for all Tech names).
- Financials W-RSI 52.79, Energy 52.15, Utilities 54.72, Real Estate 54.52 — below the P2 threshold of 60.
- Passing sectors: Consumer Staples 67.01, Healthcare 63.93.
- No open positions, so no held position is below -7%.
- Tooling: `yfinance` was missing at run start (macro gate returned zeros) — installed and macro re-run OK. Wikipedia S&P 500 fetch returned 403, so the scanner covered `universe.json` only (137 tickers, not ~640). Coverage is partial.

## Scanner Output
Scanned 137 | Errors 0 | Filtered 5. Scores use each name's own tier; entry threshold ≥ 6.

### GFS (0)
None.

### ADVANCE GFS (8) — max 8
| Ticker | Sector | M-RSI | W-RSI | D-RSI | Price | Score | Blockers |
|--------|--------|-------|-------|-------|-------|-------|----------|
| AMGN | Healthcare | 73.88 | 66.23 | 63.42 | 485.43 | 3/8 | P8 0.91x, P9 0.6% to res |
| LLY | Healthcare | 64.73 | 64.29 | 59.34 | 1423.51 | 3/8 | P8 0.83x, P9 1.11% (ABCT1) |
| COST | Cons. Staples | 61.95 | 71.76 | 64.11 | 1105.40 | 2/8 | P8, P9 1.01%, P10 1.07x |
| BRK.B | Financials | 63.48 | 69.83 | 61.50 | 581.46 | 1/8 | P2, P8, P9 0.37% |
| V | Financials | 75.35 | 69.42 | 60.46 | 431.01 | 1/8 | P2, P8, P9 1.31% |
| DUK | Utilities | 60.01 | 64.01 | 64.99 | 132.15 | 1/8 | P2, P8, P9 0.06% (ABCT1) |
| MA | Financials | 69.67 | 68.56 | 60.79 | 667.85 | 0/8 | P2, P8, P9 0.02%, P10 |
| CRWD | Technology | 76.85 | 61.63 | 63.13 | 267.36 | 0/8 | P2, P8, P9 1.34%, P10 1.69x (ABCT1) |

### BULLISH (12) — max 10
| Ticker | Sector | M-RSI | W-RSI | D-RSI | Price | Score | Decision | Blockers |
|--------|--------|-------|-------|-------|-------|-------|----------|----------|
| **C** | Financials | 60.56 | 42.44 | 43.71 | 116.56 | **7/10** | QUALIFIES (gate failed) | P2 (Fin W-RSI 52.79), P10 red vol 1.17x |
| **PM** | Consumer Staples | 64.86 | 50.86 | 49.24 | 190.59 | **6/10** | QUALIFIES (gate failed) | P9 (0.25% to res) |
| JNJ | Healthcare | 72.71 | 53.95 | 47.00 | 268.36 | 5/10 | WATCH | P8 0.99x, P9 0.39% |
| JPM | Financials | 61.91 | 43.67 | 39.60 | 317.70 | 5/10 | WATCH | P2, P7 (2.68% from support), P8 |
| PSX | Energy | 63.98 | 55.11 | 48.05 | 251.81 | 3/10 | WATCH | P2, P8, P9 3.94% |
| COP | Energy | 62.33 | 54.86 | 48.11 | 137.32 | 3/10 | WATCH | P2, P8, P9 0.03% |
| CVX | Energy | 61.51 | 53.96 | 47.21 | 212.30 | 3/10 | WATCH | P2, P8, P9 0.23% |
| MPC | Energy | 63.84 | 52.67 | 43.84 | 376.08 | 3/10 | WATCH | P2, P8, P9 2.94% |
| EQIX | Real Estate | 61.36 | 50.27 | 50.75 | 1014.39 | 3/10 | WATCH | P2, P8, P9 1.97% |
| WFC | Financials | 65.58 | 45.32 | 42.32 | 80.57 | 3/10 | WATCH | P2, P8, P9 2.57% |
| PLTR | Technology | 62.51 | 53.31 | 53.90 | 177.95 | 2/10 | WATCH | P2, P7, P9 |
| ANET | Technology | 64.42 | 55.53 | 54.89 | 195.97 | 0/10 | WATCH | P2, P7, P8, P9, P10 |

### ABCT1 (informational — no scoring / no plan)
LLY, DUK, CRWD, FTNT, WMT

### Filtered Out
| Ticker | Tier | Reason |
|--------|------|--------|
| FTNT | BULLISH | near_resistance (4.4% to 186.11) |
| VRTX | BULLISH | near_resistance (4.48% to 571.74) |
| RTX | BULLISH | near_resistance (0.01% to 206.13) |
| DE | BULLISH | near_resistance (4.17% to 697.74) |
| CSCO | BULLISH | near_resistance (2.94% to 112.69) |

## Today's Entry Plan
**Trade/hold decision: HOLD (gate failed — SPX W-RSI 46.27 < 50). No new entries.**

Reference only — plans for names that qualify while the gate is failed:

| Ticker | Tier | Score | Entry ~ | Stop | T1 | T2 | R/R (T1) | Shares | Order |
|--------|------|-------|---------|------|----|----|----------|--------|-------|
| C | BULLISH | 7/10 | 116.56 | 113.06 (-3.0%) | 124.86 | 127.06 | 2.37 | 42 (~$4,896, 4.9%) | market bracket |
| PM | BULLISH | 6/10 | 190.59 | 186.38 (-2.2%) | 199.01 | 203.22 | 2.0 | 26 (~$4,955, 5.0%) | market bracket |

- **C:** weekly RSI 42.4 is above the 40 floor but weak. Financials sector fails P2, the red-candle volume is heavy (1.17x), and the gap support is 5.5% away. Treat it with caution even if the gate clears.
- **PM:** score ≥ 6 but P9 fails (0.25% to resistance), so it is marginal. Enter only on a breakout or pullback.
- FOMC decision Dec 9 would also block entries (Part 7).
- Weekly budget 0/3 and positions 0/5, so there are no budget blocks.

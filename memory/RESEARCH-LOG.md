# Research Log — Last Run: 2026-12-17 07:35 ET (pre-market)

## Account Snapshot
Paper account PA3FLRNK3PUG — Equity $100,000.00 | Cash $100,000.00 | Buying power $400,000 | Open P&L $0 | 0 open positions | Weekly entries 0/3 (new week budget unused)

## Global Gate — FAILED
| Indicator | Value | Requirement | Result |
|---|---|---|---|
| S&P 500 Monthly RSI | 56.5 | > 60 | ❌ |
| S&P 500 Weekly RSI | 39.31 | > 50 | ❌ |
| VIX | 21.96 | < 25 | ✅ |
| DXY 20d change | +2.34% | < 3% | ✅ |
| 10Y yield | 4.895% (20d change -0.171) | commentary | easing |

Gate failed on: SPX M-RSI 56.5 < 60, SPX W-RSI 39.31 < 50. SPX 6974.08. Scan and scoring run regardless; decision is HOLD.

## Event Risk
No FOMC meeting within 3 days (the December meeting is understood to have concluded Dec 16 — not verified from a data source; confirm before market-open). Earnings dates for candidates were not checked by tooling; verify before any entry.

## Risk Factors
- Benchmark in a Bearish Range Shift on weekly (W-RSI 39.3) — broad weakness. Most sector ETF weekly RSIs are 40–54, so P2 fails for almost every name.
- VIX 21.96 is in the caution zone (strategy table: 18–25).
- No held positions → no position-level risk.
- Scanner covered 137 symbols (config/universe.json) — the S&P 500 constituent list was not scanned; this matches the universe configured in the repo.

## Scanner Output
Scanned: 137 | Errors: 0 | Filtered: 5

Sector weekly RSI (from scorer P2): Technology 39.98 | Financials 42.92 | Healthcare ~41.8–46.9 | Consumer Disc./Industrials/Materials 46.9–54.0 | Microcap/ETF: sector data unavailable (P2 scored fail).

### GFS (M>60, W>60, D 39–45)
| Ticker | M-RSI | W-RSI | D-RSI | Price | Score | Decision |
|---|---|---|---|---|---|---|
| MA | 69.9 | 60.61 | 44.22 | 642.68 | 1/10 | WATCH (fails P2, P7, P8, P9) |

### ADVANCE GFS (M>60, W>60, D 59–65)
| Ticker | M-RSI | W-RSI | D-RSI | Price | Score | Decision |
|---|---|---|---|---|---|---|
| PANW | 79.54 | 63.64 | 64.08 | 455.17 | 5/8 | WATCH (fails P2, P8) |

### BULLISH (M>60, W 40–60, D 39–45 or BRS)
| Ticker | Sector | M | W | D | Price | Score | Decision |
|---|---|---|---|---|---|---|---|
| IONQ | Microcap | 61.9 | 44.2 | 51.4 | 29.98 | 8/10 | QUALIFIES (gate failed) |
| TEM | Microcap | 61.2 | 47.7 | 44.3 | 58.38 | 7/10 | QUALIFIES (gate failed) |
| CRWD | Technology | 75.1 | 54.0 | 49.1 | 235.05 | 7/10 | QUALIFIES (gate failed) |
| AXON | Microcap | 63.5 | 45.5 | 57.3 | 391.06 | 6/10 | QUALIFIES (gate failed) |
| ZS | Technology | 67.6 | 59.96 | 55.9 | 262.47 | 5/10 | WATCH |
| IGV | ETF | 62.9 | 48.5 | 46.5 | 97.90 | 5/10 | WATCH |
| VEEV | Healthcare | 61.7 | 52.6 | 40.1 | 266.34 | 4/10 | WATCH |
| SCHW | Financials | 62.5 | 40.8 | 41.8 | 89.51 | 4/10 | WATCH |
| LLY | Healthcare | 62.1 | 55.8 | 39.95 | 1326.23 | 4/10 | WATCH |
| FTNT | Technology | 73.7 | 58.0 | 61.2 | 174.08 | 4/10 | WATCH |
| TSLA | Cons. Disc. | 64.8 | 48.3 | 44.5 | 363.50 | 3/10 | WATCH |
| TJX | Cons. Disc. | 65.1 | 47.8 | 53.0 | 139.84 | 3/10 | WATCH |
| SHW | Materials | 62.3 | 48.3 | 40.4 | 334.79 | 3/10 | WATCH |
| CDNS | Technology | 60.0 | 47.0 | 49.75 | 307.18 | 3/10 | WATCH |
| AMZN | Cons. Disc. | 63.1 | 49.3 | 44.9 | 250.09 | 3/10 | WATCH |
| RTX | Industrials | 61.4 | 50.1 | 44.0 | 196.53 | 2/10 | BELOW THRESHOLD |
| KO | Cons. Staples | 65.8 | 57.1 | 40.1 | 93.10 | 2/10 | BELOW THRESHOLD |
| GE | Industrials | 61.1 | 48.7 | 44.8 | 320.20 | 2/10 | BELOW THRESHOLD |
| PLTR | Technology | 69.6 | 54.7 | 55.5 | 182.88 | 1/10 | BELOW THRESHOLD |
| BRK.B | Financials | 71.0 | 59.0 | 41.55 | 557.78 | 0/10 | BELOW THRESHOLD |

### ABCT1 (M>60, W 59–65; informational, no plan)
PANW, V, TMO, CSCO, MA, ZS, BRK.B

### Filtered Out
| Ticker | Filtered from | Reason |
|---|---|---|
| APP | BULLISH | near_resistance (2.37% to 459.09) |
| ANET | BULLISH | near_resistance (3.77% to 211.78) |
| CPRT | BULLISH | near_resistance (1.74% to 33.41) |
| VZ | BULLISH | near_resistance (3.64% to 49.56) |
| EQIX | BULLISH | near_resistance (4.31% to 1079.1) |

## Today's Entry Plan
**Trade/hold decision: HOLD (gate failed) — no new entries.**

Reference-only plans for names that qualify on score (NOT to be executed while the gate is failed; tools' trade_plan output):
| Ticker | Entry ~ | Stop | T1 | R/R (T1) | Shares | Order | Comment |
|---|---|---|---|---|---|---|---|
| IONQ | 29.98 | 29.79 | 32.51 | 13.3 | 166 | market/bracket | Stop only 0.63% away — very tight, noise risk; sector data unavailable (P2 fail) |
| TEM | 58.38 | 57.87 | 62.14 | 7.4 | 85 | market/bracket | Stop 0.87% away; P8 fail (green vol 0.73x) |
| CRWD | 235.05 | 233.79 | 256.45 | 17.0 | 21 | market/bracket | Stop 0.54% away; P2 fail (Tech W-RSI 39.98), P8 fail |
| AXON | 391.06 | 379.33 | 414.52 | 2.0 | 12 | market/bracket | P2, P7 fail (3.48% from support) |

Note: the R/R figures are inflated by very tight stops; treat with scepticism even if the gate recovers. P8 hard gate must also pass before any order.

# Research Log — Last Run: 2026-12-18 07:35 ET (pre-market)

## Account Snapshot
Paper account: equity $100,000.00 | cash $100,000.00 | buying power $400,000 | open positions 0 | open P&L $0.00

## Global Gate
| Indicator | Value | Requirement | Result |
|-----------|-------|-------------|--------|
| SPX Monthly RSI | 61.96 | > 60 | ✅ |
| SPX Weekly RSI | 44.87 | > 50 | ❌ |
| VIX | 20.71 | < 25 | ✅ |
| DXY 20d change | +2.24% | < 3% | ✅ |
| US 10Y yield | 4.971% (20d chg -0.081) | commentary | falling slightly |

**Verdict: FAILED** — SPX W-RSI 44.87 < 50. No new entries (HOLD).

## Event Risk
No FOMC decision within 3 days (December meeting already concluded; next is late Jan). Dec 18 is a quad-witching Friday (elevated volume/volatility). Earnings dates not verified by the tools — check MU/MRK before any entry.

## Risk Factors
- SPX weekly RSI in the 40–50 zone: broad-market momentum weak; most sector ETFs fail P2.
- VIX 20.7 (caution band), DXY +2.2% over 20d, 10Y near 5%.
- No open positions, so no held-position risk.
- Data caveat: scanner covered 137 tickers (config/universe.json only); the S&P 500 list was not fetched, so coverage is narrower than the ~503 stated in the routine.

## Scanner Output
Scanned: 137 | Errors: 0 | GFS: 0 | ADVANCE GFS: 0 | BULLISH: 24 | ABCT1: 8 | Filtered: 9

### GFS
None.
### ADVANCE GFS
None.

### BULLISH (scored with --tier BULLISH; max 10)
| Ticker | Sector | M-RSI | W-RSI | D-RSI | BRS | Price | Score | Failed | Decision |
|--------|--------|-------|-------|-------|-----|-------|-------|--------|----------|
| MU | Technology | 61.3 | 52.7 | 60.4 | Y | 862.03 | 7/10 | P2, P8 | QUALIFIES (gate failed) |
| MRK | Healthcare | 63.7 | 50.2 | 44.0 | Y | 137.94 | 7/10 | P2, P8 | QUALIFIES (gate failed) |
| CRWD | Technology | 75.8 | 55.1 | 51.7 | Y | 241.13 | 5/10 | P2, P7, P8 | WATCH |
| WFC | Financials | 65.0 | 41.6 | 41.5 | Y | 76.96 | 5/10 | P2, P7, P10 | WATCH |
| VEEV | Technology | 61.5 | 52.3 | 39.4 | N | 265.38 | 4/10 | P2, P9 | WATCH |
| CDNS | Technology | 62.2 | 50.5 | 56.7 | Y | 322.00 | 4/10 | P2, P9 | WATCH |
| LLY | Healthcare | 62.0 | 55.8 | 39.9 | N | 1325.65 | 4/10 | P2, P7, P8, P10 | WATCH |
| AMD | Technology | 61.5 | 53.1 | 56.9 | Y | 507.15 | 3/10 | P2, P8, P9 | WATCH |
| XLV (ETF) | ETF | 66.2 | 55.4 | 42.4 | Y | 177.77 | 3/10 | P2, P8, P9 | WATCH |
| SPY (ETF) | ETF | 63.7 | 45.5 | 48.0 | Y | 719.14 | 3/10 | P2, P8, P9 | WATCH |
| AMZN | Cons. Disc. | 65.5 | 53.5 | 53.4 | Y | 259.49 | 3/10 | P2, P8, P9 | WATCH |
| TSLA | Cons. Disc. | 66.1 | 50.1 | 49.4 | Y | 375.86 | 3/10 | P2, P8, P9 | WATCH |
| TJX | Cons. Disc. | 64.7 | 46.9 | 51.3 | Y | 138.82 | 3/10 | P2, P8, P9 | WATCH |
| TEM | Microcap | 63.2 | 51.7 | 55.5 | Y | 65.82 | 3/10 | P2, P8, P9 | WATCH |
| SHW | Materials | 62.6 | 48.9 | 41.7 | N | 336.47 | 3/10 | P2, P8, P9 | WATCH |
| KO | Cons. Staples | 65.3 | 56.4 | 39.0 | N | 92.81 | 2/10 | P2, P8, P9, P10 | BELOW THRESHOLD |
| SPGI | Microcap | 60.1 | 53.3 | 48.1 | Y | 453.99 | 2/10 | P2, P8, P9, P10 | BELOW THRESHOLD |
| GE | Industrials | 63.8 | 51.8 | 51.4 | Y | 332.02 | 2/10 | P2, P8, P9, P10 | BELOW THRESHOLD |
| RTX | Industrials | 61.4 | 50.1 | 44.1 | N | 196.57 | 2/10 | P2, P8, P9, P10 | BELOW THRESHOLD |
| DE | Industrials | 67.1 | 46.9 | 40.2 | Y | 613.55 | 2/10 | P2, P8, P9, P10 | BELOW THRESHOLD |
| PSX | Energy | 71.8 | 51.6 | 44.6 | Y | 241.25 | 2/10 | P2, P8, P9, P10 | BELOW THRESHOLD |
| PLTR | Technology | 70.9 | 57.7 | 63.0 | Y | 194.75 | 1/10 | P2, P7, P8, P9 | BELOW THRESHOLD |
| TXN | Technology | 60.8 | 54.2 | 53.7 | Y | 290.96 | 1/10 | P2, P7, P8, P9 | BELOW THRESHOLD |
| MPC | Energy | 68.9 | 49.0 | 41.3 | Y | 353.02 | 0/10 | P2, P7, P8, P9, P10 | BELOW THRESHOLD |

### ABCT1 (informational only — no scoring/plan)
PANW, TMO, CSCO, BRK.B, MA, ANET, ZS, FTNT

### Filtered Out
| Ticker | Tier | Reason |
|--------|------|--------|
| FTNT | BULLISH | near_resistance (3.8% to 186.35) |
| APP | BULLISH | near_resistance (2.73% to 462.48) |
| VZ | BULLISH | near_resistance (2.25% to 49.56) |
| EQIX | BULLISH | near_resistance (2.82% to 1079.1) |
| CPRT | BULLISH | near_resistance (2.53% to 33.41) |
| IGV | BULLISH | near_resistance (4.55% to 105.75) |
| DDOG | BULLISH | near_resistance (2.94% to 207.16) |
| AXON | BULLISH | near_resistance (4.39% to 432.94) |
| SCHW | BULLISH | near_resistance (3.55% to 95.27) |

## Today's Entry Plan
**Trade/hold decision: HOLD (gate failed)** — no new entries.

For reference only (QUALIFIES, gate failed; both fail P2 sector and P8 green-volume, and P8 is a hard execution gate):
- **MU** (Technology, BULLISH via BRS): entry ~862.03, stop 850.23 (-1.37%), T1 928.40, R/R 5.6, 5 shares ($4,310), market order. Daily RSI 60.4, so this is extended rather than a pullback; the stop is very tight.
- **MRK** (Healthcare, BULLISH via BRS): entry ~137.94, stop 134.22 (-2.7%), T1 147.53, R/R 2.6, 36 shares ($4,966), market order. Daily RSI 44.0.

# Research Log — Last Run: 2026-12-16 07:35 ET (pre-market)

## Account Snapshot
Equity $100,000.00 | Cash $100,000.00 | Buying power $400,000 | Open P&L $0 | Open positions 0/5 | Weekly entries 0/3 (PAPER)

## Global Gate — ❌ FAILED
| Indicator | Value | Requirement | Result |
|---|---|---|---|
| S&P 500 Monthly RSI | 56.74 | > 60 | ❌ |
| S&P 500 Weekly RSI | 39.51 | > 50 | ❌ |
| VIX | 24.48 | < 25 | ✅ (borderline) |
| DXY 20d change | +2.82% | < 3% | ✅ (borderline) |
| US 10Y yield | 4.859% (20d change −0.262) | commentary only | falling |

Verdict: **FAILED** — SPX M-RSI 56.74 < 60, SPX W-RSI 39.51 < 50. No new entries. Scan and scoring run regardless.

## Event Risk
No FOMC decision within 3 days as far as known (the 2026 schedule has the December meeting on Dec 8–9; next is late January — from memory, not verified by a tool). VIX and DXY both sit just inside their limits, so a macro shock could flip them.

## Risk Factors
- Broad market weak: SPX weekly RSI under 40 is a bearish-range reading.
- Sector P2 blocks (sector weekly RSI): Technology 37.74, Financials 42.1, Healthcare 53.57 — none above 60.
- No open positions, so no held-position stop risk.

## Scanner Output
Scanned 137 tickers, 0 errors. GFS: 0 | Advance GFS: 2 | Bullish: 19 | ABCT1: 5 | Filtered: 3.

### GFS
None.

### Advance GFS (max 8)
| Ticker | Sector | M-RSI | W-RSI | D-RSI | Price | Score | Note |
|---|---|---|---|---|---|---|---|
| PANW | Technology | 78.68 | 62.17 | 60.76 | 439.64 | 5/8 | P2, P8 fail |
| DIS | Comm. Services | 77.12 | 70.48 | 61.10 | 129.72 | 0/8 | SKIP |

### Bullish (max 10)
| Ticker | Sector | M | W | D | Price | Score | Decision |
|---|---|---|---|---|---|---|---|
| SCHW | Financials | 62.23 | 40.33 | 40.43 | 89.14 | 8/10 | QUALIFIES (gate failed) |
| LLY | Healthcare | 63.45 | 57.51 | 43.53 | 1347.18 | 6/10 | QUALIFIES (gate failed) |
| ANET | Technology | 64.97 | 53.55 | 51.65 | 190.44 | 6/10 | QUALIFIES (gate failed) |
| IGV | ETF | 62.20 | 47.40 | 43.44 | 96.66 | 5/10 | WATCH |
| IONQ | Microcap | 61.86 | 44.02 | 50.93 | 29.78 | 5/10 | WATCH |
| PLTR | Technology | 68.96 | 53.21 | 51.81 | 177.99 | 3/10 | WATCH |
| EQIX | Real Estate | 68.68 | 51.12 | 53.29 | 1019.97 | 3/10 | WATCH |
| AMZN | Cons. Disc. | 63.30 | 49.67 | 45.57 | 250.92 | 3/10 | WATCH |
| SHW | Materials | 62.36 | 48.47 | 40.62 | 335.25 | 3/10 | WATCH |
| TJX | Cons. Disc. | 62.93 | 44.56 | 47.26 | 136.28 | 3/10 | WATCH |
| MA | Financials | 69.46 | 59.90 | 42.70 | 640.15 | 2/10 | BELOW |
| KO | Cons. Staples | 66.20 | 57.69 | 41.10 | 93.36 | 2/10 | BELOW |
| APP | Technology | 64.39 | 55.89 | 61.44 | 432.46 | 2/10 | BELOW |
| GE | Industrials | 63.17 | 51.03 | 49.48 | 329.17 | 2/10 | BELOW |
| TSLA | Cons. Disc. | 65.07 | 48.69 | 45.36 | 366.19 | 2/10 | BELOW |
| ZS | Technology | 67.00 | 59.44 | 54.62 | 258.68 | 1/10 | BELOW |
| FTNT | Technology | 73.41 | 57.19 | 59.90 | 171.62 | 1/10 | BELOW |
| CRWD | Technology | 74.01 | 53.36 | 47.65 | 231.75 | 1/10 | BELOW |
| AXON | Microcap | 63.53 | 45.61 | 57.69 | 391.95 | 1/10 | BELOW |

### ABCT1 (informational — no scoring, no trade plan)
PANW, V, MA, CSCO, ZS

### Filtered Out
| Ticker | From tier | Reason |
|---|---|---|
| CSCO | BULLISH | near_resistance (4.62% to 123.91) |
| VZ | BULLISH | near_resistance (3.64% to 49.56) |
| CPRT | BULLISH | near_resistance (2.02% to 33.41) |

## Today's Entry Plan
**Trade/hold decision: HOLD (gate failed)** — no new entries. Reference plans for names that qualify on score:

| Ticker | Score | Entry ~ | Stop | T1 | T2 | R/R (T1) | Shares | Order | Blockers |
|---|---|---|---|---|---|---|---|---|---|
| SCHW | 8/10 | 89.14 | 86.96 (−2.45%) | 93.67 | 95.68 | 2.08 | 56 (~$4,992) | market, bracket | P2 (Fin W-RSI 42.1); weekly RSI 40.33 sits at the 40 line |
| LLY | 6/10 | 1347.18 | 1335.17 (−0.89%) | 1414.87 | 1383.21 | 5.64 | 3 (~$4,042) | market, bracket | P2, P8, P10; T2 is below T1 in scorer output |
| ANET | 6/10 | 190.44 | 186.80 (−1.91%) | 200.19 | 201.36 | 2.68 | 26 (~$4,951) | market, bracket | P2 (Tech W-RSI 37.74), P8, P10 |

Market-open should re-check these only if the gate has passed by then (it will not intraday). Weekly budget is untouched (0/3).

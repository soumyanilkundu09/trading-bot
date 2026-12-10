# Research Log — Last Run: 2026-12-10 07:45 ET (pre-market)

## Account Snapshot
Equity $100,000.00 | Cash $100,000.00 | Buying power $400,000 | Open positions 0 | Open P&L $0 (PAPER, account ACTIVE)

## Global Gate
| Indicator | Value | Condition | Result |
|---|---|---|---|
| S&P 500 Monthly RSI | 63.65 | > 60 | ✅ |
| S&P 500 Weekly RSI | 45.33 | > 50 | ❌ |
| VIX | 21.32 | < 25 | ✅ (caution band 18–25) |
| DXY 20d change | +1.56% (DXY 104.78) | < 3% | ✅ |
| US 10Y yield | 4.937% (−0.061 over 20d) | commentary | easing slightly |

**Verdict: FAILED** — SPX W-RSI 45.33 < 50. No new entries today; scan and scoring continued regardless.

## Event Risk
FOMC December meeting (scheduled Dec 8–9) should already be behind us; no Fed decision inside the 3-day window per the calendar (not verified against a live source). No other major macro event flagged.

## Risk Factors
- Gate failed on weekly SPX momentum (SPX W-RSI 45.3; SPY itself in BULLISH tier with D-RSI 43.8).
- Sector P2 blocks (sector weekly RSI < 60 for nearly all): XLK 41.93, XLF 51.98, XLY 51.39, XLE 51.95, XLI 48.59, XLRE 53.66. Only Healthcare passes P2.
- No open positions, so no held-position stress.
- Data caveats: Wikipedia S&P 500 fetch returned 403, so the scanner fell back to `config/universe.json` only (137 tickers, not ~503). `yfinance` was not installed at session start and was installed ad hoc (first scan's gate values were zeros; re-run is consistent). TEM, CPRT, AXON sit under "Microcap" in universe.json, so P2 sector data was unavailable for them.

## Scanner Output
Scanned 137 | Errors 0 | Filtered 4

**GFS (0)** — none.

**ADVANCE GFS (3)**
| Ticker | Sector | M-RSI | W-RSI | D-RSI | Price | Score | Note |
|---|---|---|---|---|---|---|---|
| ZS | Technology | 68.8 | 62.8 | 61.1 (BRS) | 274.86 | **6/8** | QUALIFIES (gate failed); P2 fail (XLK W-RSI 41.93) |
| MA | Financials | 74.8 | 69.9 | 64.2 | 676.80 | 0/8 | P2, P8, P9 (0.78% to res), P10 fail |
| ABNB | Cons. Disc. | 68.5 | 61.7 | 62.2 | 189.56 | 1/8 | P2, P9 (0.89%), P10 fail |

**BULLISH (25 in scan; 24 stocks scored — IGV, SPY, QQQ are ETFs, not scored)**
| Ticker | Sector | M | W | D | Score /10 | Key fails |
|---|---|---|---|---|---|---|
| MRK | Healthcare | 67.2 | 53.7 | 48.2 | 5 | P8 (0.96x), P9 (3.93%) |
| VEEV | Technology | 62.8 | 55.9 | 44.8 | 4 | P2, P9 (0.14%) |
| CDNS | Technology | 60.7 | 48.0 | 51.1 | 4 | P2, P9 (0.84%) |
| TEM | Microcap | 62.4 | 49.5 | 46.3 | 4 | P2 n/a, P9 (1.38%) |
| FTNT | Technology | 74.0 | 58.7 | 64.0 | 3 | P2, P9 (3.18%), P10 |
| GE | Industrials | 65.7 | 56.2 | 63.1 | 3 | P2, P8, P9 (2.95%) |
| PLTR | Technology | 70.2 | 56.0 | 60.7 | 3 | P2, P8, P9 (3.33%) |
| DE | Industrials | 73.3 | 54.5 | 53.0 | 3 | P2, P8, P9 (2.19%) |
| PSX | Energy | 73.9 | 54.4 | 46.6 | 3 | P2, P8, P9 (2.5%) |
| CVX | Energy | 66.5 | 54.0 | 47.3 | 3 | P2, P8, P9 (0.23%) |
| AMZN | Cons. Disc. | 65.1 | 52.6 | 50.3 | 3 | P2, P8, P9 (0.75%) |
| XOM | Energy | 60.7 | 51.6 | 47.1 | 3 | P2, P8, P9 (0.85%) |
| EQIX | Real Estate | 68.5 | 50.4 | 51.3 | 3 | P2, P8, P9 (0.97%) |
| AXON | Microcap | 64.1 | 47.6 | 65.2 | 3 | P2 n/a, P8, P9 (1.99%) |
| AXP | Financials | 64.2 | 45.6 | 46.9 | 3 | P2, P8, P9 (1.06%) |
| TJX | Cons. Disc. | 63.9 | 45.3 | 48.1 | 3 | P2, P8, P9 (2.84%) |
| EOG | Energy | 65.7 | 52.9 | 47.8 | 2 | P2, P7, P9 |
| MPC | Energy | 71.7 | 51.0 | 40.6 | 2 | P2, P7, P9 (0.3%) |
| CRWD | Technology | 76.4 | 56.5 | 52.7 | 1 | P2, P7, P8, P9 |
| BLK | Financials | 60.2 | 52.9 | 45.9 | 1 | P2, P7, P8, P9 |
| ANET | Technology | 65.8 | 55.2 | 54.2 | 0 | P2, P7, P8, P9, P10 |
| CPRT | Microcap | 62.8 | 49.0 | 50.7 | 0 | P2 n/a, P7, P8, P9, P10 |

**ABCT1 (screen, informational):** BRK.B, PANW, TMO, KO, LLY, ZS, XLV, ABNB, CSCO, AAPL

**Filtered Out**
| Ticker | Tier | Reason |
|---|---|---|
| APP | BULLISH | near_resistance (0.22% to 438.06) |
| VZ | BULLISH | near_resistance (2.42% to 49.56) |
| SCHW | BULLISH | near_resistance (1.99% to 95.27) |
| IONQ | BULLISH | gap_down_5d (2026-12-08, 3.6%) |

## Today's Entry Plan
**Trade/hold decision: HOLD (gate failed)** — no new entries.

Reference only — **ZS (ADVANCE GFS) QUALIFIES (gate failed)**, 6/8:
- Thesis: M/W RSI 68.8/62.8, daily RSI 61.1 with BRS; weekly momentum continuation. P9 passes with 12.56% to resistance, red-candle volume light (0.58x), green volume 1.06x. P2 fails (Technology sector W-RSI 41.93).
- Entry ~$274.86 | Stop $266.61 (3.0%, risk $8.25/sh) | T1: none (Advance GFS trails; 3-bar daily low) | Shares 18 (~$4,947, 4.95% of equity, risk ~$148.50) | Order: limit near open, only if the gate turns PASSED.
- Weekly budget: 0/3 used (week of 2026-12-07 per TRADE-LOG tracker reset); 0/5 positions.

# Research Log — Last Run: 2026-12-11 08:30 ET (pre-market)

## Account Snapshot
Paper account ACTIVE | Equity $100,000 | Cash $100,000 | Buying power $400,000 | Open positions: 0 | Open P&L: $0

## Global Gate
| Indicator | Value | Threshold | Result |
|---|---|---|---|
| S&P 500 Monthly RSI | 58.17 | > 60 | ❌ |
| S&P 500 Weekly RSI | 40.79 | > 50 | ❌ |
| VIX | 25.25 | < 25 | ❌ |
| DXY 20d change | +1.68% (DXY 105.15) | < 3% | ✅ |
| US 10Y yield | 4.929% (−0.174 over 20d) | commentary | easing |

**Verdict: FAILED** — SPX M-RSI 58.2 < 60, SPX W-RSI 40.8 < 50, VIX 25.25 ≥ 25. Scan and scoring continued; no new entries.

## Event Risk
No FOMC decision within 3 days that I can identify (December meeting should already have happened; calendar not verified from a live source). VIX above 25 = elevated-volatility regime. Check earnings dates before any future entry (MRK, AXON, IGV constituents).

## Risk Factors
- Gate failed on all three market-RSI/VIX legs; weekly SPX RSI < 50 is a weak-trend reading.
- Sector P2 blocks: Technology XLK W-RSI 38.8; Industrials 43.6; Consumer Disc. 48.3; Financials 47.2; Energy 50.2; Real Estate 49.7; Healthcare 57.4.
- No open positions, so no position-level risk. Weekly budget: 0/3 used.
- Data caveats: S&P 500 list fetch from Wikipedia returned 403, so the scan covered `config/universe.json` only (137 tickers, 0 errors), not the full ~503. yfinance was missing and was installed this run so macro data could load. The scanner's own gate line (SPX 0 / VIX 99) was bogus because it ran before yfinance was installed; values above are from `market_data.py --macro`.
- Scorer: sector P2 "data unavailable" for ETFs (IGV, XLV).

## Scanner Output
Scanned 137 | GFS 1 | ADVANCE GFS 1 | BULLISH 17 | ABCT1 8 | Filtered 7

### GFS
| Ticker | M-RSI | W-RSI | D-RSI | Price | Score | Status |
|---|---|---|---|---|---|---|
| BRK.B | 72.5 | 61.5 | 44.6 | 563.84 | 3/10 | WATCH (P2, P8, P9 fail) |

### ADVANCE GFS
| Ticker | M-RSI | W-RSI | D-RSI | BRS | Price | Score | Status |
|---|---|---|---|---|---|---|---|
| PANW | 78.7 | 62.1 | 61.7 | yes | 439.18 | 5/8 | WATCH (P2 tech sector 38.8, P8 0.91x) |

### BULLISH (sorted by score)
| Ticker | Sector | M | W | D | Price | Score | Status / blockers |
|---|---|---|---|---|---|---|---|
| MRK | Healthcare | 65.0 | 51.6 | 43.7 | 139.48 | 7/10 | QUALIFIES (gate failed); P2 (sector 57.4), P8 (0.96x) |
| AXON | Industrials* | 63.3 | 44.8 | 56.3 | 385.19 | 7/10 | QUALIFIES (gate failed); P2 (43.6), P8 (0.91x) |
| IGV | ETF | 62.9 | 48.3 | 45.0 | 97.83 | 7/10 | QUALIFIES (gate failed); P2 data n/a, P8 (0.94x) |
| CRWD | Technology | 75.0 | 54.0 | 48.4 | 234.62 | 5/10 | WATCH |
| EOG | Energy | 64.7 | 51.5 | 43.5 | 147.99 | 4/10 | WATCH (P9 0.12% to res) |
| AAPL | Technology | 73.2 | 56.3 | 42.7 | 341.34 | 4/10 | WATCH (P9 0.1%) |
| AMZN | Cons. Disc. | 63.0 | 49.3 | 44.5 | 249.87 | 4/10 | WATCH |
| DE | Industrials | 69.8 | 50.0 | 44.2 | 634.68 | 3/10 | WATCH |
| CVX | Energy | 65.7 | 52.6 | 43.5 | 210.06 | 3/10 | WATCH |
| XLV | ETF | 68.0 | 57.4 | 43.8 | 179.61 | 3/10 | WATCH |
| PSX | Energy | 73.5 | 53.1 | 43.3 | 246.07 | 3/10 | WATCH |
| EQIX | Real Estate | 66.2 | 46.1 | 43.0 | 978.40 | 3/10 | WATCH |
| VEEV | Technology | 62.2 | 54.0 | 40.9 | 270.45 | 2/10 | WATCH |
| ANET | Technology | 64.5 | 52.8 | 50.3 | 188.11 | 2/10 | WATCH |
| FTNT | Technology | 73.4 | 57.2 | 60.9 | 171.39 | 1/10 | WATCH |
| PLTR | Technology | 69.3 | 54.1 | 54.3 | 180.95 | 1/10 | WATCH |
| TJX | Cons. Disc. | 60.8 | 41.9 | 40.8 | 132.99 | 1/10 | WATCH |

*AXON is listed under Microcap in universe.json; scored with sector Industrials (P2 blocked either way — verify the sector mapping).

### ABCT1 (informational — no scoring, no trade plan)
PANW, KO, CL, COST, BRK.B, ZS, ABNB, LLY

### Filtered Out
| Ticker | Tier | Reason |
|---|---|---|
| CSCO | BULLISH | near_resistance (4.2% to 120.98) |
| APP | BULLISH | near_resistance (1.33% to 444.29) |
| VZ | BULLISH | near_resistance (3.22% to 49.56) |
| GE | BULLISH | near_resistance (3.51% to 346.79) |
| CPRT | BULLISH | near_resistance (4.64% to 33.41) |
| SCHW | BULLISH | near_resistance (3.06% to 95.27) |
| IONQ | BULLISH | gap_down_5d (2026-12-08, 3.6%) |

## Today's Entry Plan
**Trade/hold decision: HOLD (gate failed) — no new entries.**

Reference plans for names that qualify on score but are blocked by the gate. All three also fail P8 (daily green-volume), which is a separate hard gate at market-open (`p8_entry_ok`), so none would be executed even if the gate were green.

| Ticker | Entry ~ | Stop | T1 | R/R | Shares | Order | Note |
|---|---|---|---|---|---|---|---|
| MRK | 139.48 | 138.12 | 147.53 | 5.9 | 35 | market/bracket | Stop only 0.98% away — tight; thesis is a pullback bounce in a Healthcare sector at W-RSI 57 |
| AXON | 385.19 | 375.55 | 417.90 | 3.4 | 12 | market/bracket | Sector P2 fail (43.6) |
| IGV | 97.83 | 94.90 | 103.69 | 2.0 | 51 | market/bracket | ETF; P2 not computable |

# Research Log — Last Run: 2026-12-09 07:55 ET (pre-market)

## Account Snapshot
Equity $100,000.00 | Cash $100,000.00 | Buying power $400,000 | Open P&L $0 | Open positions 0/5 | Weekly entries 0/3 (PAPER)

## Global Gate — **FAILED**
| Indicator | Value | Rule | Result |
|---|---|---|---|
| SPX Monthly RSI | 63.62 | > 60 | ✅ |
| SPX Weekly RSI | 45.30 | > 50 | ❌ |
| VIX | 22.65 | < 25 | ✅ |
| DXY 20d change | +1.75% | < 3% | ✅ |
| US 10Y yield (commentary) | 5.00%, +0.02 over 20d | — | elevated, flat |

Failed on: SPX W-RSI 45.3 < 50 (weekly range shift risk). No new entries.

## Event Risk
- **FOMC meeting is scheduled Dec 8–9, 2026 (decision today, per published Fed calendar; not verified by a live source this run).** Strategy Part 7 disqualifies entries within 3 days of a Fed event. Caution at market-open.
- 10Y at ~5.0% is an equity headwind.

## Risk Factors
- Gate failed, FOMC decision day, VIX 22.65 (caution zone).
- Sector weekly RSI: Healthcare (XLV) 63.55 ✅ | Financials (XLF) 52.51 ❌ | Energy (XLE) 51.73 ❌ | Technology (XLK) 41.33 ❌ (P2 blocks all tech names).
- No held positions.
- **Data caveats:** `yfinance` was not installed (installed this session; the scanner's own gate read as zeros, so the gate above comes from the re-run `--macro`). Wikipedia S&P 500 fetch returned 403, so the scan covered only the **137-ticker `config/universe.json`, not the ~503 S&P 500 tickers**. Coverage is partial.

## Scanner Output
Scanned: 137 | Errors: 0 | Market-wide gap days excluded: 12-02, 12-03, 12-04, 12-07

### GFS (daily RSI 39–45)
None.

### ADVANCE GFS
| Ticker | M-RSI | W-RSI | D-RSI | Price | Score | Decision |
|---|---|---|---|---|---|---|
| AMGN | 73.4 | 64.9 | 60.5 | 480.98 | 3/8 | WATCH (P9 0.27% to res, P8) |
| V | 76.0 | 70.9 | 64.2 | 437.20 | 1/8 | WATCH (P2 fin, P8, P9 1.12%) |
| MA | 70.5 | 69.9 | 64.4 | 677.10 | 0/8 | WATCH (P2, P8, P9 0.74%, P10) |

### BULLISH
| Ticker | Sector | M | W | D | BRS | Price | Score | Decision |
|---|---|---|---|---|---|---|---|---|
| JNJ | Healthcare | 72.2 | 53.6 | 46.3 | Y | 267.66 | **6/10** | **QUALIFIES (gate failed)** |
| VRTX | Healthcare | 60.7 | 56.8 | 51.5 | Y | 540.01 | 5/10 | WATCH (P9 2.42%, P10 1.0x) |
| PM | Consumer | 64.4 | 49.5 | 46.6 | Y | 188.56 | 4/10 | WATCH (P2 sector data n/a, P9 0.49%) |
| COP | Energy | 62.1 | 54.4 | 47.4 | Y | 136.77 | 3/10 | WATCH (P2, P8, P9 0.43%) |
| CVX | Energy | 61.5 | 54.0 | 47.5 | Y | 212.40 | 3/10 | WATCH (P2, P8, P9 0.18%) |
| PSX | Energy | 63.2 | 53.5 | 43.8 | Y(rsi zone) | 247.13 | 3/10 | WATCH (P2, P8, P9 3.54%) |
| CSCO | Technology | 72.8 | 59.0 | 69.8 | Y | 117.02 | 2/10 | WATCH (P2, P7, P9) |
| PLTR | Technology | 63.6 | 55.0 | 58.2 | Y | 184.36 | 1/10 | WATCH |
| CRWD | Technology | 75.8 | 59.1 | 57.1 | Y | 257.31 | 0/10 | WATCH (P10 red vol 1.8x, 8.7% above support) |
| ANET | Technology | 63.9 | 54.5 | 53.3 | Y | 193.14 | 0/10 | WATCH |

### ABCT1 (informational, no trade plan)
AMGN, LLY, AAPL, FTNT, ABNB, CRWD

### Filtered Out
| Ticker | Filtered from | Reason |
|---|---|---|
| RTX | BULLISH | near_resistance (3.01% to 209.72) |
| SCHW | BULLISH | near_resistance (1.15% to 95.27) |

## Today's Entry Plan
**Trade/hold decision: HOLD (gate failed). No new entries.**

Reference only, JNJ (BULLISH, 6/10, QUALIFIES (gate failed)):
- Thesis: M-RSI 72.2, W-RSI 53.6, daily RSI 46.3 with BRS. Healthcare sector W-RSI 63.55 passes P2. At support (0.42%), green volume 1.01x, red-candle volume 0.92x.
- Weakness: P9 fails (0.65% to resistance, so R/R is poor), and the Fed decision is today.
- Plan if the gate recovers: entry ~$267.66, stop $265.22, T1 $272.54 (R/R 2.0), T2 $274.98, 18 shares (~$4,818, 4.8% of equity), market order. Do **not** execute while the gate is failed or inside the FOMC window.

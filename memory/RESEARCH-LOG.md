# Research Log — Last Run: 2026-12-15 07:35 ET (pre-market)

> Overwritten every pre-market run. Git history is the archive.

## Account Snapshot
- Equity $100,000.00 (paper, ACTIVE) | Cash $100,000.00 | Buying power $400,000.00
- Open P&L: $0.00 (no open positions) | Weekly entries 0/3 | Open positions 0/5

## Global Gate (P1) — FAILED
| Indicator | Value | Status |
|---|---|---|
| SPX Monthly RSI | 56.74 | ✗ < 60 |
| SPX Weekly RSI | 39.51 | ✗ < 50 |
| VIX | 23.82 | ✓ < 25 (elevated) |
| DXY 20d change | +2.52% | ✓ < 3% (DXY 106.1) |
| 10Y yield | 4.859% (-26bp / 20d) | commentary: easing |
| SPX | 6,984.58 | |

**Verdict: FAILED** — SPX M-RSI 56.74 < 60, SPX W-RSI 39.51 < 50. Scan and scoring ran as normal; no new entries.

## Event Risk
- December FOMC (Dec 8–9) already behind us; no Fed decision within 3 days. No other major macro event identified from tools (no news feed in this run — unverified). VIX 23.8 close to the 25 danger line: caution.

## Risk Factors
- Broad market weak: SPX weekly RSI under 40. Technology sector W-RSI 38.28 (P2 fail), Industrials 43.27, Financials 44.3.
- No held positions.
- Tooling: S&P 500 list fetch (Wikipedia) returned 403, so the scan covered `config/universe.json` only (137 symbols, not ~503). Sector data unavailable for ETFs/Microcap rows (P2 fails automatically).

## Scanner Output
Sector W-RSI (P2 threshold 60): Tech 38.28 | Industrials 43.27 | Financials 44.30 | Cons. Disc. 49.64 | Real Estate 50.40 | Cons. Staples 55.31 | Healthcare 56.08 — all below 60.

### GFS
| Ticker | Sector | M / W / D RSI | Score | Note |
|---|---|---|---|---|
| BRK.B | Financials | 71.89 / 60.44 / 43.01 | 2/10 | P2, P8, P9 (3.42%), P10 fail |

### ADVANCE GFS
None.

### BULLISH
| Ticker | Sector | M / W / D RSI | Score | Key fails |
|---|---|---|---|---|
| MRK | Healthcare | 64.62 / 51.15 / 42.87 | **7/10** | P2 (56.08), P8 (0.98x) — QUALIFIES (gate failed) |
| ANET | Technology | 64.74 / 53.15 / 50.87 (BRS) | **6/10** | P2 (38.28), P8 (0.78x), P10 (1.02x) — QUALIFIES (gate failed) |
| WMT | Consumer_Staples | 68.59 / 54.11 / 40.73 | 5/10 | P2, P7 (3.67%), P10 |
| IGV | ETF | 61.8 / 46.85 / 41.77 | 4/10 | P2 n/a, P7, P8, P10 |
| CL | Consumer_Staples | 60.42 / 56.22 / 43.54 | 3/10 | P2, P8, P9 (1.68%) |
| XLV | ETF | 66.79 / 56.08 / 41.58 | 3/10 | P2 n/a, P8, P9 |
| FTNT | Technology | 72.97 / 56.06 / 58.27 | 3/10 | P2, P9 (0.4%), P10 |
| PLTR | Technology | 68.7 / 52.55 / 50.18 | 3/10 | P2, P8, P9 |
| CRWD | Technology | 72.58 / 52.45 / 45.77 | 3/10 | P2, P8, P9 (1.29%) |
| AMZN | Cons. Disc. | 63.94 / 50.8 / 47.51 | 3/10 | P2, P8, P9 (0.8%) |
| DE | Industrials | 68.72 / 48.75 / 41.96 | 3/10 | P2, P8, P9 (0.16%) |
| TJX | Cons. Disc. | 64.41 / 46.57 / 50.73 | 3/10 | P2, P8, P9 |
| EQIX | Real_Estate | 66.21 / 46.07 / 43.29 | 3/10 | P2, P8, P9 |
| KO | Consumer_Staples | 66.31 / 57.84 / 41.34 | 2/10 | P2, P8, P9 (0.48%), P10 |
| ZS | Technology | 65.98 / 58.48 / 52.96 | 2/10 | P2, P7 (19.75%), P9 |
| APP | Technology | 64.39 / 55.91 / 61.49 | 2/10 | P2, P7 (9.11%), P9 |
| JNJ | Healthcare | 64.12 / 49.44 / 39.56 | 1/10 | P2, P7, P8, P9 |
| AXON | Microcap | 63.53 / 45.63 / 57.76 | 1/10 | P2 n/a, P7, P8, P9 |

### ABCT1 (informational, no entries)
MA, PANW, BRK.B, CSCO, ABNB

### Filtered Out
| Ticker | Tier | Reason |
|---|---|---|
| VZ | BULLISH | near_resistance (2.16% to 49.56) |
| CPRT | BULLISH | near_resistance (2.08% to 33.41) |
| GE | BULLISH | near_resistance (3.13% to 349.11) |
| SCHW | BULLISH | near_resistance (4.63% to 95.27) |
| TSLA | BULLISH | gap_down_5d (2026-12-08, 2.2%) |
| IONQ | BULLISH | gap_down_5d (2026-12-08, 3.6%) |

## Today's Entry Plan
**Trade/hold decision: HOLD (gate failed)** — no new entries.

Reference only (would qualify if gate passed):
- **MRK** (BULLISH, 7/10): entry ~$139.01, stop $138.12 (0.64% — very tight, at support), T1 $147.53, R/R ~9.6, 35 shares (~$4,865), market/bracket. Support is 0.14% away; resistance 6.13% away.
- **ANET** (BULLISH, 6/10): entry ~$189.21, stop $186.75, T1 $200.19, R/R ~4.5, 26 shares (~$4,919). Tech sector W-RSI 38.28 and low green-day volume.

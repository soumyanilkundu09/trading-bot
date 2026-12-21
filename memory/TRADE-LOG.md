# Trade Log — Last Updated: 2026-12-21 07:40 ET (pre-market run)
**Trading mode:** PAPER

> Source of truth for all trade state. Updated by every agent run.
> Sections: Open Positions → Watchlist → Weekly Tracker → Closed Trades.
> Git history is the audit trail — no date-stamped log files.

---

## Open Positions

| Ticker | Sector | Tier | Entry Date | Entry $ | Shares | Stop $ | T1 $ | T2 $ | Status | Thesis |
|--------|--------|------|-----------|---------|--------|--------|------|------|--------|--------|
| _(none yet)_ | | | | | | | | | | |

---

## Watchlist

> Stocks in a valid RSI tier but score < 6. Re-scored each pre-market and daily-summary run.
> Promote when tier != NONE AND scorer returns ENTER (score >= 6). While the gate is failed, score >= 6 is marked QUALIFIES (gate failed).

| Ticker | Sector | Tier | Score | Max | Last Scored | Key Blockers | Notes |
|--------|--------|------|-------|-----|-------------|--------------|-------|
| MRK | Healthcare | BULLISH | 7/10 | 10 | 2026-12-21 | P2 (HC W-RSI 55.75), P8 (0.97x) | QUALIFIES (gate failed). Entry 136.12 stop 134.22 T1 147.53 R/R 6.0 sh 36 (scorer plan) |
| WFC | Financials | BULLISH | 7/10 | 10 | 2026-12-21 | P2 (Fin W-RSI 48.05), P10 (1.19x) | QUALIFIES (gate failed). Entry 78.41 stop 77.81 (0.77% stop - very tight) T1 82.64 sh 63 |
| ZS | Technology | ADVANCE_GFS | 5/8 | 8 | 2026-12-21 | P2 (Tech 47.61), P8 (0.71x) | Below threshold; ABCT1 too |
| COST | Consumer_Staples | BULLISH | 6/10 | 10 | 2026-12-21 | P2 (CS W-RSI 55.55), P8 0.99x, P10 1.09x | QUALIFIES (gate failed). Entry 1040.70 stop 1009.48 T1 1103.14 R/R 2.0 sh 4 |
| WMT | Consumer_Staples | BULLISH | 6/10 | 10 | 2026-12-21 | P2, P8 0.94x, P10 1.04x | QUALIFIES (gate failed). Entry 121.76 stop 118.11 T1 129.81 R/R 2.2 sh 41 |
| DDOG | Technology | BULLISH | 6/10 | 10 | 2026-12-21 | P2 (Tech W-RSI 47.61), P7 (15.9% from support) | QUALIFIES (gate failed). Entry 203.17 stop 197.07 T1 251.98 (T1 far, scorer R/R 8.0 suspect) sh 24 |
| AXON | Microcap | BULLISH | 4/10 | 10 | 2026-12-21 | P2 n/a, P9 4.69% |  |
| IONQ | Microcap | BULLISH | 4/10 | 10 | 2026-12-21 | P2 n/a, P9 1.2% |  |
| TJX | Consumer_Discretionary | BULLISH | 4/10 | 10 | 2026-12-21 | P2, P9 1.09% |  |
| TXN | Technology | BULLISH | 3/10 | 10 | 2026-12-21 | P2, P8, P9 4.33% |  |
| AMD | Technology | BULLISH | 3/10 | 10 | 2026-12-21 | P2, P8, P9 0.33% |  |
| XLV | ETF | BULLISH | 3/10 | 10 | 2026-12-21 | P2 n/a, P8, P9 |  |
| IGV | ETF | BULLISH | 3/10 | 10 | 2026-12-21 | P2 n/a, P8, P9 |  |
| TEM | Microcap | BULLISH | 3/10 | 10 | 2026-12-21 | P2 n/a, P8, P9 |  |
| UNP | Industrials | BULLISH | 3/10 | 10 | 2026-12-21 | P2 (Ind 46.8), P9, P10 |  |
| EOG | Energy | BULLISH | 3/10 | 10 | 2026-12-21 | P2, P9 1.36%, P10 |  |
| SPY | ETF | BULLISH | 3/10 | 10 | 2026-12-21 | P2 n/a, P8, P9 |  |
| KO | Consumer_Staples | BULLISH | 2/10 | 10 | 2026-12-21 | P2, P8, P9 0.51%, P10 |  |
| VEEV | Technology | BULLISH | 2/10 | 10 | 2026-12-21 | P2, P7, P9 0.61% |  |
| PSX | Energy | BULLISH | 2/10 | 10 | 2026-12-21 | P2, P9, P10 |  |
| MPC | Energy | BULLISH | 2/10 | 10 | 2026-12-21 | P2, P9, P10 |  |
| DE | Industrials | BULLISH | 2/10 | 10 | 2026-12-21 | P2, P9 0.64%, P10 |  |
| CVX | Energy | BULLISH | 2/10 | 10 | 2026-12-21 | P2, P9, P10 |  |
| AXP | Financials | BULLISH | 2/10 | 10 | 2026-12-21 | P2, P9, P10 |  |
| CRWD | Technology | BULLISH | 1/10 | 10 | 2026-12-21 | P2, P7, P9 0.54% | was ADVANCE_GFS 9/21; tier now BULLISH |
| TSLA | Consumer_Discretionary | BULLISH | 1/10 | 10 | 2026-12-21 | P2, P7, P9 |  |
| AAPL | Technology | BULLISH | 0/10 | 10 | 2026-12-21 | all but none pass |  |

_Dropped 2026-12-21 (tier decayed / filtered): ASML, LLY, SCHW, NVDA, CSCO, MA (ABCT1 only), CAT, EQIX (filtered)._

---

## Weekly Tracker

Week of: 2026-12-21 (Monday)
Entries this week: 0 / 3
Open positions: 0 / 5
Sector loss tracker: (all clear)

### Entries This Week
| Date | Ticker | Tier | Score | Shares | Entry $ |
|------|--------|------|-------|--------|---------|
| _(none yet)_ | | | | | |

---

## Closed Trades

| # | Open Date | Close Date | Ticker | Sector | Tier | Entry $ | Exit $ | Shares | P&L $ | P&L % | R-Multiple | Exit Reason | Mode |
|---|-----------|-----------|--------|--------|------|---------|--------|--------|-------|-------|-----------|-------------|------|
| _(none yet)_ | | | | | | | | | | | | | |

---

### Rules
- Max 5 open positions (Guardrail 8B). Max 3 new entries per week (Guardrail 8E).
- Each position max 5% of equity, risk max 2% of capital per trade.
- **Tier column is mandatory** — midday scan uses it to pick the correct exit rule.
- GFS / BULLISH: T1 hit → close 50%, trail stop to prior swing low.
- ADVANCE_GFS: no fixed T1. Trail stop using 3-bar daily candle low. Exit on trailing stop or BRS only.
- Exit immediately if daily RSI < 40 (Bearish Range Shift) or stop hit (all tiers).
- 2 consecutive losses in a sector → pause that sector until weekly review re-enables it.

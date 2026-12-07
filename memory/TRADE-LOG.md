# Trade Log — Last Updated: 2026-12-07 07:35 ET (pre-market run)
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
> Promote when tier ≠ NONE AND scorer returns ENTER (score ≥ 6).

| Ticker | Sector | Tier | Score | Max | Last Scored | Key Blockers | Notes |
|--------|--------|------|-------|-----|-------------|--------------|-------|
| C | Financials | BULLISH | 7/10 | 10 | 2026-12-07 | P2 (Fin W-RSI 52.79), P10 (1.17x) | QUALIFIES (gate failed) — SPX W-RSI 46.27 |
| PM | Consumer_Staples | BULLISH | 6/10 | 10 | 2026-12-07 | P9 (0.25% to res) | QUALIFIES (gate failed) — marginal |
| JNJ | Healthcare | BULLISH | 5/10 | 10 | 2026-12-07 | P8 (0.99x), P9 (0.39%) | 1 pt short |
| JPM | Financials | BULLISH | 5/10 | 10 | 2026-12-07 | P2, P7, P8 | Daily RSI 39.6 |
| AMGN | Healthcare | ADVANCE_GFS | 3/8 | 8 | 2026-12-07 | P8, P9 (0.6%) | |
| LLY | Healthcare | ADVANCE_GFS | 3/8 | 8 | 2026-12-07 | P8, P9 (1.11%) | ABCT1 |
| PSX | Energy | BULLISH | 3/10 | 10 | 2026-12-07 | P2, P8, P9 | |
| COP | Energy | BULLISH | 3/10 | 10 | 2026-12-07 | P2, P8, P9 (0.03%) | |
| CVX | Energy | BULLISH | 3/10 | 10 | 2026-12-07 | P2, P8, P9 (0.23%) | |
| MPC | Energy | BULLISH | 3/10 | 10 | 2026-12-07 | P2, P8, P9 | |
| EQIX | Real_Estate | BULLISH | 3/10 | 10 | 2026-12-07 | P2, P8, P9 | |
| WFC | Financials | BULLISH | 3/10 | 10 | 2026-12-07 | P2, P8, P9 | |
| COST | Consumer_Staples | ADVANCE_GFS | 2/8 | 8 | 2026-12-07 | P8, P9, P10 | |
| PLTR | Technology | BULLISH | 2/10 | 10 | 2026-12-07 | P2, P7, P9 | |
| BRK.B | Financials | ADVANCE_GFS | 1/8 | 8 | 2026-12-07 | P2, P8, P9 | |
| V | Financials | ADVANCE_GFS | 1/8 | 8 | 2026-12-07 | P2, P8, P9 | |
| DUK | Utilities | ADVANCE_GFS | 1/8 | 8 | 2026-12-07 | P2, P8, P9 | ABCT1 |
| MA | Financials | ADVANCE_GFS | 0/8 | 8 | 2026-12-07 | P2, P8, P9, P10 | |
| CRWD | Technology | ADVANCE_GFS | 0/8 | 8 | 2026-12-07 | P2, P8, P9, P10 | ABCT1 |
| ANET | Technology | BULLISH | 0/10 | 10 | 2026-12-07 | P2, P7, P8, P9, P10 | |

Dropped (tier decayed to NONE): DDOG, TXN, SCHW, NVDA, CSCO (filtered), CAT, ASML.

**Promoted to Active Trade List (2026-12-07):** none — gate failed (HOLD). C and PM are marked QUALIFIES (gate failed).

---

## Weekly Tracker

Week of: 2026-12-07 (Monday)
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

# Trade Log — Last Updated: 2026-12-15 07:35 ET (pre-market run)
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

> Stocks in a valid RSI tier. Re-scored each pre-market and daily-summary run. Gate FAILED on 2026-12-15 → no new entries.

| Ticker | Sector | Tier | Score | Max | Last Scored | Status | Key Blockers | Notes |
|---|---|---|---|---|---|---|---|---|
| MRK | Healthcare | BULLISH | 7/10 | 10 | 2026-12-15 | QUALIFIES (gate failed) | P2 (56.08), P8 (0.98x) | Support 0.14%; stop very tight |
| ANET | Technology | BULLISH | 6/10 | 10 | 2026-12-15 | QUALIFIES (gate failed) | P2 (38.28), P8, P10 | Tech sector weak |
| WMT | Consumer_Staples | BULLISH | 5/10 | 10 | 2026-12-15 |  | P2, P7, P10 | 1 pt short |
| IGV | ETF | BULLISH | 4/10 | 10 | 2026-12-15 |  | P2 n/a, P7, P8, P10 |  |
| BRK.B | Financials | GFS | 2/10 | 10 | 2026-12-15 |  | P2, P8, P9, P10 | Also ABCT1 |
| CL | Consumer_Staples | BULLISH | 3/10 | 10 | 2026-12-15 |  | P2, P8, P9 |  |
| XLV | ETF | BULLISH | 3/10 | 10 | 2026-12-15 |  | P2 n/a, P8, P9 |  |
| FTNT | Technology | BULLISH | 3/10 | 10 | 2026-12-15 |  | P2, P9, P10 |  |
| PLTR | Technology | BULLISH | 3/10 | 10 | 2026-12-15 |  | P2, P8, P9 |  |
| CRWD | Technology | BULLISH | 3/10 | 10 | 2026-12-15 |  | P2, P8, P9 |  |
| AMZN | Consumer_Discretionary | BULLISH | 3/10 | 10 | 2026-12-15 |  | P2, P8, P9 |  |
| DE | Industrials | BULLISH | 3/10 | 10 | 2026-12-15 |  | P2, P8, P9 (0.16%) |  |
| TJX | Consumer_Discretionary | BULLISH | 3/10 | 10 | 2026-12-15 |  | P2, P8, P9 |  |
| EQIX | Real_Estate | BULLISH | 3/10 | 10 | 2026-12-15 |  | P2, P8, P9 |  |

Dropped (tier decayed / <=2 score noise): KO, ZS, APP, JNJ, AXON, DDOG, TXN, SCHW (filtered), NVDA, CSCO, MA, CAT, ASML, LLY.

---

## Weekly Tracker

Week of: 2026-12-14 (Monday)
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

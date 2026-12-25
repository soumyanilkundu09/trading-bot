# Trade Log — Last Updated: 2026-12-25 07:35 ET (pre-market run)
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

> Stocks in a valid RSI tier. Re-scored each pre-market and daily-summary run.
> Promote when tier ≠ NONE AND scorer returns ENTER (score ≥ 6).
> Listed: score ≥ 4, plus previously tracked names still in a tier. Full scored list: RESEARCH-LOG.md.

| Ticker | Sector | Tier | Score | Max | Last Scored | Key Blockers | Notes |
|--------|--------|------|-------|-----|-------------|--------------|-------|
| HST | Real_Estate | BULLISH | 8/10 | 10 | 2026-12-25 | P2 | PROMOTE (market closed; revalidate 12-28) |
| STT | Financials | BULLISH | 8/10 | 10 | 2026-12-25 | P2 | PROMOTE (market closed; revalidate 12-28) |
| AIZ | Financials | BULLISH | 7/10 | 10 | 2026-12-25 | P2, P8 | PROMOTE (market closed; revalidate 12-28) |
| MRK | Healthcare | BULLISH | 7/10 | 10 | 2026-12-25 | P2, P8 | PROMOTE (market closed; revalidate 12-28) |
| BNY | Financials | BULLISH | 7/10 | 10 | 2026-12-25 | P2, P8 | PROMOTE (market closed; revalidate 12-28) |
| HAS | Consumer_Discretionary | BULLISH | 6/10 | 10 | 2026-12-25 | P2, P7 | PROMOTE (market closed; revalidate 12-28) |
| INVH | Real_Estate | BULLISH | 6/10 | 10 | 2026-12-25 | P2, P8, P10 | PROMOTE (market closed; revalidate 12-28) |
| PFG | Financials | BULLISH | 6/10 | 10 | 2026-12-25 | P2, P8, P10 | PROMOTE (market closed; revalidate 12-28) |
| JPM | Financials | BULLISH | 6/10 | 10 | 2026-12-25 | P2, P8, P10 | PROMOTE (market closed; revalidate 12-28) |
| C | Financials | BULLISH | 6/10 | 10 | 2026-12-25 | P2, P8, P10 | PROMOTE (market closed; revalidate 12-28) |
| ZS | Technology | ADVANCE_GFS | 5/8 | 8 | 2026-12-25 | P2, P8 |  |
| WST | Healthcare | BULLISH | 5/10 | 10 | 2026-12-25 | P2, P7, P8 |  |
| COST | Consumer_Staples | BULLISH | 4/10 | 10 | 2026-12-25 | P2, P9 |  |
| FTV | Industrials | BULLISH | 4/10 | 10 | 2026-12-25 | P2, P9 |  |
| VEEV | Healthcare | BULLISH | 4/10 | 10 | 2026-12-25 | P2, P9 |  |
| SPG | Real_Estate | BULLISH | 4/10 | 10 | 2026-12-25 | P2, P9 |  |
| TGT | Consumer_Staples | BULLISH | 4/10 | 10 | 2026-12-25 | P2, P9 |  |
| JBL | Technology | BULLISH | 4/10 | 10 | 2026-12-25 | P2, P9 |  |
| APH | Technology | BULLISH | 4/10 | 10 | 2026-12-25 | P2, P9 |  |
| INCY | Healthcare | BULLISH | 4/10 | 10 | 2026-12-25 | P2, P9 |  |
| JNJ | Healthcare | BULLISH | 4/10 | 10 | 2026-12-25 | P2, P9 |  |
| XYZ | Financials | BULLISH | 4/10 | 10 | 2026-12-25 | P2, P9 |  |
| TJX | Consumer_Discretionary | BULLISH | 4/10 | 10 | 2026-12-25 | P2, P9 |  |
| IONQ | Technology | BULLISH | 4/10 | 10 | 2026-12-25 | P2, P9 |  |
| TEAM | Technology | BULLISH | 4/10 | 10 | 2026-12-25 | P2, P9 |  |
| CRWD | Technology | BULLISH | 3/10 | 10 | 2026-12-25 | P2, P8, P9 |  |
| LLY | Healthcare | BULLISH | 2/10 | 10 | 2026-12-25 | P2, P8, P9, P10 |  |
| TXN | Technology | BULLISH | 1/10 | 10 | 2026-12-25 | P2, P7, P8, P9 |  |
| DDOG | Technology | BULLISH | 1/10 | 10 | 2026-12-25 | P2, P7, P8, P9 |  |

---

## Weekly Tracker

Week of: 2026-09-21 (Monday)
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

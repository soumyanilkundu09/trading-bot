# Trade Log — Last Updated: 2026-12-09 07:55 ET (pre-market run)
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
| JNJ | Healthcare | BULLISH | 6/10 | 10 | 2026-12-09 | P9 (0.65% to res); gate failed; FOMC today | QUALIFIES (gate failed) |
| VRTX | Healthcare | BULLISH | 5/10 | 10 | 2026-12-09 | P9 (2.42%), P10 (1.0x) | 1 pt short |
| PM | Consumer | BULLISH | 4/10 | 10 | 2026-12-09 | P2 (sector data n/a), P9 (0.49%) | |
| AMGN | Healthcare | ADVANCE_GFS | 3/8 | 8 | 2026-12-09 | P8, P9 (0.27%) | also ABCT1 |
| COP | Energy | BULLISH | 3/10 | 10 | 2026-12-09 | P2 (XLE W 51.7), P8, P9 (0.43%) | |
| CVX | Energy | BULLISH | 3/10 | 10 | 2026-12-09 | P2, P8, P9 (0.18%) | |
| PSX | Energy | BULLISH | 3/10 | 10 | 2026-12-09 | P2, P8, P9 (3.54%) | |
| CSCO | Technology | BULLISH | 2/10 | 10 | 2026-12-09 | P2 (XLK W 41.3), P7, P9 | |
| V | Financials | ADVANCE_GFS | 1/8 | 8 | 2026-12-09 | P2 (XLF W 52.5), P8, P9 | |
| PLTR | Technology | BULLISH | 1/10 | 10 | 2026-12-09 | P2, P7, P8, P9 | |
| MA | Financials | ADVANCE_GFS | 0/8 | 8 | 2026-12-09 | P2, P8, P9, P10 | |
| CRWD | Technology | BULLISH | 0/10 | 10 | 2026-12-09 | P2, P7, P9, P10 | |
| ANET | Technology | BULLISH | 0/10 | 10 | 2026-12-09 | P2, P7, P8, P9, P10 | |

**Dropped 2026-12-09 (tier decayed to NONE or not in scan):** ASML, LLY, DDOG, TXN, SCHW (filtered, near resistance), NVDA, CAT, EQIX. RTX also filtered.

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

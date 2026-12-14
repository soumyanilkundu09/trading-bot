# Trade Log — Last Updated: 2026-12-14 07:35 ET (pre-market run)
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

> Re-scored each pre-market and daily-summary run. Gate FAILED 2026-12-14 → no entries even at score ≥ 6.

| Ticker | Sector | Tier | Score | Max | Last Scored | Key Blockers | Notes |
|---|---|---|---|---|---|---|---|
| MRK | Healthcare | BULLISH | 7/10 | 10 | 2026-12-14 | P2, P8 | QUALIFIES (gate failed); Gate failed — no entry; plan in RESEARCH-LOG |
| ANET | Technology | BULLISH | 6/10 | 10 | 2026-12-14 | P2, P8, P10 | QUALIFIES (gate failed); Gate failed — no entry |
| IGV | ETF | BULLISH | 5/10 | 10 | 2026-12-14 | P2, P7, P8 |  |
| AXON | Industrials | BULLISH | 5/10 | 10 | 2026-12-14 | P2, P7, P8 |  |
| WMT | Consumer_Staples | BULLISH | 4/10 | 10 | 2026-12-14 | P2, P9 (4.56%) |  |
| SCHW | Financials | BULLISH | 4/10 | 10 | 2026-12-14 | P2, P9 |  |
| KO | Consumer_Staples | BULLISH | 3/10 | 10 | 2026-12-14 | P2, P8, P9 |  |
| XLV | ETF | BULLISH | 3/10 | 10 | 2026-12-14 | P2, P8, P9 |  |
| UNP | Industrials | BULLISH | 3/10 | 10 | 2026-12-14 | P2, P8, P9 |  |
| AMZN | Consumer_Discretionary | BULLISH | 3/10 | 10 | 2026-12-14 | P2, P8, P9 |  |
| DE | Industrials | BULLISH | 3/10 | 10 | 2026-12-14 | P2, P8, P9 |  |
| EQIX | Real_Estate | BULLISH | 3/10 | 10 | 2026-12-14 | P2, P8, P9 |  |
| TJX | Consumer_Discretionary | BULLISH | 3/10 | 10 | 2026-12-14 | P2, P8 |  |
| FTNT | Technology | BULLISH | 3/10 | 10 | 2026-12-14 | P2, P9, P10 |  |
| BRK.B | Financials | GFS | 3/10 | 10 | 2026-12-14 | P2, P8, P9 | GFS tier, low score |
| PANW | Technology | ADVANCE_GFS | 5/8 | 8 | 2026-12-14 | P2, P8 | Adv GFS; below threshold |
| ABNB | Consumer_Discretionary | ADVANCE_GFS | 0/8 | 8 | 2026-12-14 | P2, P8, P9, P10 |  |

Dropped (tier decayed): CRWD, DDOG, TXN, NVDA, CSCO, MA, CAT, ASML, LLY (LLY now only ABCT1 / tier NONE). Prior Promoted list cleared.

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

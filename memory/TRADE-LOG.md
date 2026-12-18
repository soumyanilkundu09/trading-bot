# Trade Log — Last Updated: 2026-12-18 07:35 ET (pre-market run)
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
| MU | Technology | BULLISH | 7/10 | 10 | 2026-12-18 | P2, P8; daily RSI 60.4 | QUALIFIES (gate failed) — no entry |
| MRK | Healthcare | BULLISH | 7/10 | 10 | 2026-12-18 | P2, P8 | QUALIFIES (gate failed) — no entry |
| CRWD | Technology | BULLISH | 5/10 | 10 | 2026-12-18 | P2, P7, P8 | Tier decayed from ADVANCE_GFS |
| WFC | Financials | BULLISH | 5/10 | 10 | 2026-12-18 | P2, P7, P10 | Weekly RSI 41.6 |
| VEEV | Technology | BULLISH | 4/10 | 10 | 2026-12-18 | P2, P9 | Daily RSI 39.4 |
| CDNS | Technology | BULLISH | 4/10 | 10 | 2026-12-18 | P2, P9 | |
| LLY | Healthcare | BULLISH | 4/10 | 10 | 2026-12-18 | P2, P7, P8, P10 | Daily RSI 39.9 |
| AMD | Technology | BULLISH | 3/10 | 10 | 2026-12-18 | P2, P8, P9 | |
| XLV | ETF | BULLISH | 3/10 | 10 | 2026-12-18 | P2, P8, P9 | |
| SPY | ETF | BULLISH | 3/10 | 10 | 2026-12-18 | P2, P8, P9 | |
| AMZN | Consumer_Discretionary | BULLISH | 3/10 | 10 | 2026-12-18 | P2, P8, P9 | |
| TSLA | Consumer_Discretionary | BULLISH | 3/10 | 10 | 2026-12-18 | P2, P8, P9 | |
| TJX | Consumer_Discretionary | BULLISH | 3/10 | 10 | 2026-12-18 | P2, P8, P9 | |
| TEM | Microcap | BULLISH | 3/10 | 10 | 2026-12-18 | P2, P8, P9 | |
| SHW | Materials | BULLISH | 3/10 | 10 | 2026-12-18 | P2, P8, P9 | |

Dropped 2026-12-18 (score ≤ 2 or tier decayed): KO, SPGI, GE, RTX, DE, PSX, PLTR, TXN, MPC; DDOG, SCHW (filtered, near resistance); TXN/NVDA/CSCO/MA/CAT/EQIX/ASML no longer in a scored tier.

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

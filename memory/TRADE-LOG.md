# Trade Log — Last Updated: 2026-12-10 07:45 ET (pre-market run)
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
| ZS | Technology | ADVANCE_GFS | 6/8 | 8 | 2026-12-10 | P2 (XLK W-RSI 41.93) | QUALIFIES (gate failed) — SPX W-RSI 45.33 < 50; entry ~274.86, stop 266.61, 18 sh |
| MRK | Healthcare | BULLISH | 5/10 | 10 | 2026-12-10 | P8 (0.96x), P9 (3.93%) | Only sector passing P2 |
| VEEV | Technology | BULLISH | 4/10 | 10 | 2026-12-10 | P2, P9 (0.14%) | At resistance |
| CDNS | Technology | BULLISH | 4/10 | 10 | 2026-12-10 | P2, P9 (0.84%) | |
| TEM | Microcap | BULLISH | 4/10 | 10 | 2026-12-10 | P2 n/a, P9 (1.38%) | |
| FTNT | Technology | BULLISH | 3/10 | 10 | 2026-12-10 | P2, P9, P10 | |
| GE | Industrials | BULLISH | 3/10 | 10 | 2026-12-10 | P2, P8, P9 | |
| PLTR | Technology | BULLISH | 3/10 | 10 | 2026-12-10 | P2, P8, P9 | |
| DE | Industrials | BULLISH | 3/10 | 10 | 2026-12-10 | P2, P8, P9 | |
| PSX / CVX / XOM | Energy | BULLISH | 3/10 | 10 | 2026-12-10 | P2, P8, P9 | Energy W-RSI 51.95 |
| AMZN / TJX | Cons. Disc. | BULLISH | 3/10 | 10 | 2026-12-10 | P2, P8, P9 | |
| EQIX | Real_Estate | BULLISH | 3/10 | 10 | 2026-12-10 | P2, P8, P9 | |
| AXON | Microcap | BULLISH | 3/10 | 10 | 2026-12-10 | P2 n/a, P8, P9 | |
| AXP | Financials | BULLISH | 3/10 | 10 | 2026-12-10 | P2, P8, P9 | |

Dropped (tier decayed to NONE or no longer in scan): CRWD→1/10 kept out, DDOG, TXN, SCHW (now Filtered), NVDA, CSCO (ABCT1 only), MA/ABNB (Advance GFS, 0–1/8, skipped), CAT, ASML, LLY (ABCT1 only).

**Promoted to Active Trade List:** none (gate failed — HOLD).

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

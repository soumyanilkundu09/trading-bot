# Trade Log — Last Updated: 2026-12-11 08:30 ET (pre-market run)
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
| MRK | Healthcare | BULLISH | 7/10 | 10 | 2026-12-11 | P2 (sector W 57.4), P8 (0.96x) | QUALIFIES (gate failed); P8 hard gate also fails |
| AXON | Industrials | BULLISH | 7/10 | 10 | 2026-12-11 | P2 (43.6), P8 (0.91x) | QUALIFIES (gate failed); sector mapping to verify |
| IGV | ETF | BULLISH | 7/10 | 10 | 2026-12-11 | P2 n/a, P8 (0.94x) | QUALIFIES (gate failed) |
| CRWD | Technology | BULLISH | 5/10 | 10 | 2026-12-11 | P2, P7, P8 | Tier decayed from ADVANCE_GFS |
| EOG | Energy | BULLISH | 4/10 | 10 | 2026-12-11 | P2, P9 (0.12%) | |
| AAPL | Technology | BULLISH | 4/10 | 10 | 2026-12-11 | P2, P9 (0.1%) | |
| AMZN | Consumer_Discretionary | BULLISH | 4/10 | 10 | 2026-12-11 | P2, P9 (2.2%) | |
| BRK.B | Financials | GFS | 3/10 | 10 | 2026-12-11 | P2, P8, P9 | |
| DE | Industrials | BULLISH | 3/10 | 10 | 2026-12-11 | P2, P8, P9 | |
| CVX | Energy | BULLISH | 3/10 | 10 | 2026-12-11 | P2, P8, P9 | |
| XLV | ETF | BULLISH | 3/10 | 10 | 2026-12-11 | P2 n/a, P8, P9 | |
| PSX | Energy | BULLISH | 3/10 | 10 | 2026-12-11 | P2, P8, P9 | |
| EQIX | Real_Estate | BULLISH | 3/10 | 10 | 2026-12-11 | P2, P8, P9 | |
| PANW | Technology | ADVANCE_GFS | 5/8 | 8 | 2026-12-11 | P2 (38.8), P8 | Also ABCT1 |
| VEEV / ANET / FTNT / PLTR / TJX | mixed | BULLISH | 1–2/10 | 10 | 2026-12-11 | multiple | Low scores |

**Dropped (tier decayed to NONE or filtered, 2026-12-11):** DDOG, TXN, NVDA, CSCO (filtered), SCHW (filtered), MA, CAT, ASML, LLY (ABCT1 only).

**Promoted to Active Trade List:** none — gate FAILED 2026-12-11 (HOLD). Prior entries (ASML, LLY from 2026-09) cleared as stale.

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

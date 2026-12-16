# Trade Log — Last Updated: 2026-12-16 07:35 ET (pre-market run)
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

> Stocks in a valid RSI tier but score < 6 (or qualifying while the gate is failed). Re-scored each pre-market and daily-summary run.
> Promote when tier != NONE AND scorer returns ENTER (score >= 6) AND the gate passes.

| Ticker | Sector | Tier | Score | Max | Last Scored | Key Blockers | Notes |
|--------|--------|------|-------|-----|-------------|--------------|-------|
| SCHW | Financials | BULLISH | 8/10 | 10 | 2026-12-16 | P2 (Fin W-RSI 42.1) | QUALIFIES (gate failed) |
| LLY | Healthcare | BULLISH | 6/10 | 10 | 2026-12-16 | P2, P8, P10 | QUALIFIES (gate failed) |
| ANET | Technology | BULLISH | 6/10 | 10 | 2026-12-16 | P2 (Tech W-RSI 37.74), P8, P10 | QUALIFIES (gate failed) |
| PANW | Technology | ADVANCE_GFS | 5/8 | 8 | 2026-12-16 | P2, P8 | Also ABCT1 |
| IGV | ETF | BULLISH | 5/10 | 10 | 2026-12-16 | below threshold | |
| IONQ | Microcap | BULLISH | 5/10 | 10 | 2026-12-16 | below threshold | |
| PLTR | Technology | BULLISH | 3/10 | 10 | 2026-12-16 | P2, P8 | |
| EQIX | Real_Estate | BULLISH | 3/10 | 10 | 2026-12-16 | P2, P8 | |
| AMZN | Consumer_Discretionary | BULLISH | 3/10 | 10 | 2026-12-16 | below threshold | |
| SHW | Materials | BULLISH | 3/10 | 10 | 2026-12-16 | below threshold | |
| TJX | Consumer_Discretionary | BULLISH | 3/10 | 10 | 2026-12-16 | below threshold | |

**Promoted to Active Trade List:** none today (gate failed — HOLD).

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

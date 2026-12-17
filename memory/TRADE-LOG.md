# Trade Log — Last Updated: 2026-12-17 07:40 ET (pre-market run)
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
> Promote when tier != NONE AND scorer returns ENTER (score >= 6). Gate FAILED on 2026-12-17: qualifying names are marked "QUALIFIES (gate failed)" — no entries.

| Ticker | Sector | Tier | Score | Max | Last Scored | Key Blockers | Notes |
|--------|--------|------|-------|-----|-------------|--------------|-------|
| IONQ | Microcap | BULLISH | 8/10 | 10 | 2026-12-17 | P2 (no sector data); gate failed | QUALIFIES (gate failed); stop only 0.63% away |
| TEM | Microcap | BULLISH | 7/10 | 10 | 2026-12-17 | P2, P8 (0.73x); gate failed | QUALIFIES (gate failed) |
| CRWD | Technology | BULLISH | 7/10 | 10 | 2026-12-17 | P2 (Tech W-RSI 39.98), P8 (0.91x); gate failed | QUALIFIES (gate failed) |
| AXON | Microcap | BULLISH | 6/10 | 10 | 2026-12-17 | P2, P7 (3.48% from support); gate failed | QUALIFIES (gate failed) |
| ZS | Technology | BULLISH | 5/10 | 10 | 2026-12-17 | P2, P7, P8 | 1 pt short |
| PANW | Technology | ADVANCE_GFS | 5/8 | 8 | 2026-12-17 | P2, P8 | Also ABCT1 |
| IGV | ETF | BULLISH | 5/10 | 10 | 2026-12-17 | P2, P7, P8 | |
| VEEV | Healthcare | BULLISH | 4/10 | 10 | 2026-12-17 | P2, P9 | |
| SCHW | Financials | BULLISH | 4/10 | 10 | 2026-12-17 | P2 (Fin W-RSI 42.92), P9 | |
| LLY | Healthcare | BULLISH | 4/10 | 10 | 2026-12-17 | P2, P7, P8, P10 | |
| FTNT | Technology | BULLISH | 4/10 | 10 | 2026-12-17 | P2, P9 | |
| TSLA | Consumer_Discretionary | BULLISH | 3/10 | 10 | 2026-12-17 | P2, P8, P9 | |
| TJX | Consumer_Discretionary | BULLISH | 3/10 | 10 | 2026-12-17 | P2, P8, P9 | |
| SHW | Materials | BULLISH | 3/10 | 10 | 2026-12-17 | P2, P8, P9 | |
| CDNS | Technology | BULLISH | 3/10 | 10 | 2026-12-17 | P2, P9, P10 | |
| AMZN | Consumer_Discretionary | BULLISH | 3/10 | 10 | 2026-12-17 | P2, P8, P9 | |
| MA | Financials | GFS | 1/10 | 10 | 2026-12-17 | P2, P7, P8, P9 | GFS tier but weak score |

Dropped 2026-12-17 (no longer in a tier, or score <= 2): DDOG, TXN, NVDA, CSCO (now NONE/ABCT1 only), CAT, EQIX (filtered, near resistance), RTX, KO, GE, PLTR, BRK.B, ASML.

**Promoted to Active Trade List (2026-12-17):** none — gate FAILED, HOLD.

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

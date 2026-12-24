# Trade Log — Last Updated: 2026-12-24 07:40 ET (pre-market run)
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
> Promote when tier != NONE AND scorer returns ENTER (score >= 6). While the gate is failed, score >= 6 is marked QUALIFIES (gate failed).

| Ticker | Sector | Tier | Score | Max | Last Scored | Key Blockers | Notes |
|--------|--------|------|-------|-----|-------------|--------------|-------|
| AIZ | Financials | BULLISH | 8/10 | 10 | 2026-12-24 | P2 (sector_W-RSI=50.08) | QUALIFIES (gate failed) |
| COST | Consumer_Staples | BULLISH | 8/10 | 10 | 2026-12-24 | P2 (sector_W-RSI=53.26) | QUALIFIES (gate failed) |
| FTV | Industrials | BULLISH | 8/10 | 10 | 2026-12-24 | P2 (sector_W-RSI=49.27) | QUALIFIES (gate failed) |
| HIG | Financials | BULLISH | 8/10 | 10 | 2026-12-24 | P2 (sector_W-RSI=50.08) | QUALIFIES (gate failed) |
| HST | Real_Estate | BULLISH | 8/10 | 10 | 2026-12-24 | P2 (sector_W-RSI=55.39) | QUALIFIES (gate failed) |
| STT | Financials | BULLISH | 8/10 | 10 | 2026-12-24 | P2 (sector_W-RSI=50.08) | QUALIFIES (gate failed) |
| WMT | Consumer_Staples | BULLISH | 8/10 | 10 | 2026-12-24 | P2 (sector_W-RSI=53.26) | QUALIFIES (gate failed) |
| XYZ | Financials | BULLISH | 8/10 | 10 | 2026-12-24 | P2 (sector_W-RSI=50.08) | QUALIFIES (gate failed) |
| BNY | Financials | BULLISH | 7/10 | 10 | 2026-12-24 | P2 (sector_W-RSI=50.08), P8 (last_7green_vol_vs_avg=0.91) | QUALIFIES (gate failed) |
| FERG | Industrials | BULLISH | 7/10 | 10 | 2026-12-24 | P2 (sector_W-RSI=49.27), P8 (last_7green_vol_vs_avg=0.96) | QUALIFIES (gate failed) |
| MRK | Healthcare | BULLISH | 7/10 | 10 | 2026-12-24 | P2 (sector_W-RSI=57.18), P8 (last_7green_vol_vs_avg=0.97) | QUALIFIES (gate failed) |
| TPR | Consumer_Discretionary | BULLISH | 7/10 | 10 | 2026-12-24 | P2 (sector_W-RSI=53.6), P10 (last_4red_vol_vs_avg=1.04) | QUALIFIES (gate failed) |
| C | Financials | BULLISH | 6/10 | 10 | 2026-12-24 | P2 (sector_W-RSI=50.08), P8 (last_7green_vol_vs_avg=0.95), P10 (last_4red_vol_vs_avg=1.0) | QUALIFIES (gate failed) |
| EQT | Energy | BULLISH | 6/10 | 10 | 2026-12-24 | P2 (sector_W-RSI=50.25), P8 (last_7green_vol_vs_avg=0.9), P10 (last_4red_vol_vs_avg=1.2) | QUALIFIES (gate failed) |
| GILD | Healthcare | BULLISH | 6/10 | 10 | 2026-12-24 | P2 (sector_W-RSI=57.18), P8 (last_7green_vol_vs_avg=0.91), P10 (last_4red_vol_vs_avg=1.21) | QUALIFIES (gate failed) |
| HAS | Consumer_Discretionary | BULLISH | 6/10 | 10 | 2026-12-24 | P2 (sector_W-RSI=53.6), P7 (dist_support=13.36% cip=False gap=False) | QUALIFIES (gate failed) |
| PWR | Industrials | BULLISH | 6/10 | 10 | 2026-12-24 | P2 (sector_W-RSI=49.27), P8 (last_7green_vol_vs_avg=0.73), P10 (last_4red_vol_vs_avg=1.05) | QUALIFIES (gate failed) |
| HWM | Industrials | BULLISH | 5/10 | 10 | 2026-12-24 | P2, P7, P10 |  |
| JPM | Financials | BULLISH | 5/10 | 10 | 2026-12-24 | P2, P7, P10 |  |
| LLY | Healthcare | BULLISH | 5/10 | 10 | 2026-12-24 | P2, P7, P8 |  |
| ZS | Technology | ADVANCE_GFS | 5/8 | 8 | 2026-12-24 | P2, P8 |  |
| ALL | Financials | BULLISH | 4/10 | 10 | 2026-12-24 | P2, P9 |  |
| ALLE | Industrials | BULLISH | 4/10 | 10 | 2026-12-24 | P2, P9 |  |
| APH | Technology | BULLISH | 4/10 | 10 | 2026-12-24 | P2, P9 |  |
| ATO | Utilities | BULLISH | 4/10 | 10 | 2026-12-24 | P2, P9 |  |
| AXON | Industrials | BULLISH | 4/10 | 10 | 2026-12-24 | P2, P9 |  |
| INCY | Healthcare | BULLISH | 4/10 | 10 | 2026-12-24 | P2, P9 |  |
| ITW | Industrials | BULLISH | 4/10 | 10 | 2026-12-24 | P2, P9 |  |
| JNJ | Healthcare | BULLISH | 4/10 | 10 | 2026-12-24 | P2, P9 |  |
| KEYS | Technology | BULLISH | 4/10 | 10 | 2026-12-24 | P2, P9 |  |
| PGR | Financials | BULLISH | 4/10 | 10 | 2026-12-24 | P2, P9 |  |
| SPG | Real_Estate | BULLISH | 4/10 | 10 | 2026-12-24 | P2, P9 |  |
| TJX | Consumer_Discretionary | BULLISH | 4/10 | 10 | 2026-12-24 | P2, P9 |  |
| AAPL | Technology | BULLISH | 3/10 | 10 | 2026-12-24 | P2, P8, P9 |  |
| AMD | Technology | BULLISH | 3/10 | 10 | 2026-12-24 | P2, P8, P9 |  |
| BEN | Financials | BULLISH | 3/10 | 10 | 2026-12-24 | P2, P8, P9 |  |
| DLR | Real_Estate | BULLISH | 3/10 | 10 | 2026-12-24 | P2, P8, P9 |  |
| DVA | Healthcare | BULLISH | 3/10 | 10 | 2026-12-24 | P2, P8, P9 |  |
| DXCM | Healthcare | BULLISH | 3/10 | 10 | 2026-12-24 | P2, P8, P9 |  |
| EVRG | Utilities | BULLISH | 3/10 | 10 | 2026-12-24 | P2, P9, P10 |  |
| FAST | Industrials | BULLISH | 3/10 | 10 | 2026-12-24 | P2, P8, P9 |  |
| GNRC | Industrials | BULLISH | 3/10 | 10 | 2026-12-24 | P2, P8, P9 |  |
| HLT | Consumer_Discretionary | BULLISH | 3/10 | 10 | 2026-12-24 | P2, P9, P10 |  |
| IEX | Industrials | BULLISH | 3/10 | 10 | 2026-12-24 | P2, P8, P9 |  |
| IVZ | Financials | BULLISH | 3/10 | 10 | 2026-12-24 | P2, P9, P10 |  |
| JCI | Industrials | BULLISH | 3/10 | 10 | 2026-12-24 | P2, P8, P9 |  |
| KIM | Real_Estate | BULLISH | 3/10 | 10 | 2026-12-24 | P2, P8, P9 |  |
| L | Financials | BULLISH | 3/10 | 10 | 2026-12-24 | P2, P9, P10 |  |
| LNT | Utilities | BULLISH | 3/10 | 10 | 2026-12-24 | P2, P9, P10 |  |
| MAR | Consumer_Discretionary | BULLISH | 3/10 | 10 | 2026-12-24 | P2, P9, P10 |  |
| MCO | Financials | BULLISH | 3/10 | 10 | 2026-12-24 | P2, P9, P10 |  |
| NTAP | Technology | BULLISH | 3/10 | 10 | 2026-12-24 | P2, P8, P9 |  |
| REG | Real_Estate | BULLISH | 3/10 | 10 | 2026-12-24 | P2, P8, P9 |  |
| RJF | Financials | BULLISH | 3/10 | 10 | 2026-12-24 | P2, P9, P10 |  |
| SCHW | Financials | BULLISH | 3/10 | 10 | 2026-12-24 | P2, P8, P9 |  |
| SJM | Consumer_Staples | BULLISH | 3/10 | 10 | 2026-12-24 | P2, P8, P9 |  |
| SNA | Industrials | BULLISH | 3/10 | 10 | 2026-12-24 | P2, P9, P10 |  |
| TEM | Microcap | BULLISH | 3/10 | 10 | 2026-12-24 | P2, P8, P9 |  |
| TRV | Financials | BULLISH | 3/10 | 10 | 2026-12-24 | P2, P9, P10 |  |
| UNP | Industrials | BULLISH | 3/10 | 10 | 2026-12-24 | P2, P9, P10 |  |
| WFC | Financials | BULLISH | 3/10 | 10 | 2026-12-24 | P2, P9, P10 |  |
| WRB | Financials | BULLISH | 3/10 | 10 | 2026-12-24 | P2, P9, P10 |  |
| XLV | ETF | BULLISH | 3/10 | 10 | 2026-12-24 | P2, P8, P9 |  |
| AEE | Utilities | BULLISH | 2/10 | 10 | 2026-12-24 | P2, P8, P9, P10 |  |
| AMP | Financials | BULLISH | 2/10 | 10 | 2026-12-24 | P2, P8, P9, P10 |  |
| APO | Financials | BULLISH | 2/10 | 10 | 2026-12-24 | P2, P8, P9, P10 |  |
| AXP | Financials | BULLISH | 2/10 | 10 | 2026-12-24 | P2, P8, P9, P10 |  |
| BIIB | Healthcare | ADVANCE_GFS | 2/8 | 8 | 2026-12-24 | P2, P9 |  |
| BR | Industrials | ADVANCE_GFS | 2/8 | 8 | 2026-12-24 | P2, P9 |  |
| CB | Financials | BULLISH | 2/10 | 10 | 2026-12-24 | P2, P8, P9, P10 |  |
| CINF | Financials | BULLISH | 2/10 | 10 | 2026-12-24 | P2, P8, P9, P10 |  |
| CSX | Industrials | BULLISH | 2/10 | 10 | 2026-12-24 | P2, P8, P9, P10 |  |
| CVX | Energy | BULLISH | 2/10 | 10 | 2026-12-24 | P2, P8, P9, P10 |  |
| DDOG | Technology | BULLISH | 2/10 | 10 | 2026-12-24 | P2, P7, P9 |  |
| DE | Industrials | BULLISH | 2/10 | 10 | 2026-12-24 | P2, P8, P9, P10 |  |
| EG | Financials | BULLISH | 2/10 | 10 | 2026-12-24 | P2, P8, P9, P10 |  |
| EOG | Energy | BULLISH | 2/10 | 10 | 2026-12-24 | P2, P8, P9, P10 |  |
| GDDY | Technology | BULLISH | 2/10 | 10 | 2026-12-24 | P2, P7, P9 |  |
| GEN | Technology | ADVANCE_GFS | 2/8 | 8 | 2026-12-24 | P2, P9 |  |
| GRMN | Consumer_Discretionary | BULLISH | 2/10 | 10 | 2026-12-24 | P2, P8, P9, P10 |  |
| IDXX | Healthcare | ADVANCE_GFS | 2/8 | 8 | 2026-12-24 | P2, P9 |  |
| IONQ | Microcap | BULLISH | 2/10 | 10 | 2026-12-24 | P2, P7, P9 |  |
| KO | Consumer_Staples | BULLISH | 2/10 | 10 | 2026-12-24 | P2, P8, P9, P10 |  |
| MNST | Consumer_Staples | BULLISH | 2/10 | 10 | 2026-12-24 | P2, P7, P9 |  |
| NDAQ | Financials | ADVANCE_GFS | 2/8 | 8 | 2026-12-24 | P2, P9 |  |
| PCAR | Industrials | BULLISH | 2/10 | 10 | 2026-12-24 | P2, P8, P9, P10 |  |
| PG | Consumer_Staples | ADVANCE_GFS | 2/8 | 8 | 2026-12-24 | P2, P9 |  |
| PNW | Utilities | BULLISH | 2/10 | 10 | 2026-12-24 | P2, P8, P9, P10 |  |
| PSX | Energy | BULLISH | 2/10 | 10 | 2026-12-24 | P2, P8, P9, P10 |  |
| ULTA | Consumer_Discretionary | BULLISH | 2/10 | 10 | 2026-12-24 | P2, P8, P9, P10 |  |
| VEEV | Healthcare | BULLISH | 2/10 | 10 | 2026-12-24 | P2, P7, P9 |  |
| WAB | Industrials | BULLISH | 2/10 | 10 | 2026-12-24 | P2, P8, P9, P10 |  |
| BE | Industrials | BULLISH | 1/10 | 10 | 2026-12-24 | P2, P7, P8, P9 |  |
| BRK.B | Financials | ADVANCE_GFS | 1/8 | 8 | 2026-12-24 | P2, P9, P10 |  |
| CAH | Healthcare | ADVANCE_GFS | 1/8 | 8 | 2026-12-24 | P2, P8, P9 |  |
| CL | Consumer_Staples | BULLISH | 1/10 | 10 | 2026-12-24 | P2, P7, P9, P10 |  |
| CRWD | Technology | BULLISH | 1/10 | 10 | 2026-12-24 | P2, P7, P8, P9 |  |
| DGX | Healthcare | ADVANCE_GFS | 1/8 | 8 | 2026-12-24 | P2, P8, P9 |  |
| GPN | Financials | BULLISH | 1/10 | 10 | 2026-12-24 | P2, P7, P8, P9 |  |
| IQV | Healthcare | ADVANCE_GFS | 1/8 | 8 | 2026-12-24 | P2, P8, P9 |  |
| MCK | Healthcare | ADVANCE_GFS | 1/8 | 8 | 2026-12-24 | P2, P8, P9 |  |
| NI | Utilities | BULLISH | 1/10 | 10 | 2026-12-24 | P2, P7, P8, P9 |  |
| OKTA | Technology | ADVANCE_GFS | 1/8 | 8 | 2026-12-24 | P2, P8, P9 |  |
| PTC | Technology | ADVANCE_GFS | 1/8 | 8 | 2026-12-24 | P2, P8, P9 |  |
| TSLA | Consumer_Discretionary | BULLISH | 1/10 | 10 | 2026-12-24 | P2, P7, P8, P9 |  |
| TXN | Technology | BULLISH | 1/10 | 10 | 2026-12-24 | P2, P7, P8, P9 |  |
| VRSN | Technology | ADVANCE_GFS | 1/8 | 8 | 2026-12-24 | P2, P8, P9 |  |
| WST | Healthcare | BULLISH | 1/10 | 10 | 2026-12-24 | P2, P7, P8, P9 |  |
| DRI | Consumer_Discretionary | ADVANCE_GFS | 0/8 | 8 | 2026-12-24 | P2, P8, P9, P10 |  |
| HUM | Healthcare | BULLISH | 0/10 | 10 | 2026-12-24 | P2, P7, P8, P9, P10 |  |
| LYV | Communication_Services | ADVANCE_GFS | 0/8 | 8 | 2026-12-24 | P2, P8, P9, P10 |  |
| MA | Financials | ADVANCE_GFS | 0/8 | 8 | 2026-12-24 | P2, P8, P9, P10 |  |
| MET | Financials | BULLISH | 0/10 | 10 | 2026-12-24 | P2, P7, P8, P9, P10 |  |
| MPC | Energy | BULLISH | 0/10 | 10 | 2026-12-24 | P2, P7, P8, P9, P10 |  |
| V | Financials | ADVANCE_GFS | 0/8 | 8 | 2026-12-24 | P2, P8, P9, P10 |  |

_Dropped 2026-12-24 (tier decayed or filtered): CHTR, CNP, DIS, DPZ, EMR, FFIV, HPE, IBM, JBL, MMM, MO, NSC, PSA, RL, UAE, URI, WM, XEL._

---

## Weekly Tracker

Week of: 2026-12-21 (Monday)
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

# Trade Log — Last Updated: 2026-12-22 07:40 ET (pre-market run)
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
| STT | Financials | BULLISH | 8/10 | 10 | 2026-12-22 | P2 (sector_W-RSI=48.16) | QUALIFIES (gate failed) |
| TPR | Consumer_Discretionary | BULLISH | 8/10 | 10 | 2026-12-22 | P2 (sector_W-RSI=52.42) | QUALIFIES (gate failed) |
| XYZ | Financials | BULLISH | 8/10 | 10 | 2026-12-22 | P2 (sector_W-RSI=48.16) | QUALIFIES (gate failed) |
| ALLE | Industrials | BULLISH | 7/10 | 10 | 2026-12-22 | P2 (sector_W-RSI=47.62), P10 (last_4red_vol_vs_avg=1.0) | QUALIFIES (gate failed) |
| AMP | Financials | BULLISH | 7/10 | 10 | 2026-12-22 | P2 (sector_W-RSI=48.16), P10 (last_4red_vol_vs_avg=1.32) | QUALIFIES (gate failed) |
| BNY | Financials | BULLISH | 7/10 | 10 | 2026-12-22 | P2 (sector_W-RSI=48.16), P8 (last_7green_vol_vs_avg=0.96) | QUALIFIES (gate failed) |
| COST | Consumer_Staples | BULLISH | 7/10 | 10 | 2026-12-22 | P2 (sector_W-RSI=50.3), P10 (last_4red_vol_vs_avg=1.0) | QUALIFIES (gate failed) |
| FERG | Industrials | BULLISH | 7/10 | 10 | 2026-12-22 | P2 (sector_W-RSI=47.62), P8 (last_7green_vol_vs_avg=0.92) | QUALIFIES (gate failed) |
| HWM | Industrials | BULLISH | 7/10 | 10 | 2026-12-22 | P2 (sector_W-RSI=47.62), P8 (last_7green_vol_vs_avg=0.91) | QUALIFIES (gate failed) |
| JPM | Financials | BULLISH | 7/10 | 10 | 2026-12-22 | P2 (sector_W-RSI=48.16), P10 (last_4red_vol_vs_avg=1.48) | QUALIFIES (gate failed) |
| MRK | Healthcare | BULLISH | 7/10 | 10 | 2026-12-22 | P2 (sector_W-RSI=55.71), P8 (last_7green_vol_vs_avg=0.85) | QUALIFIES (gate failed) |
| PWR | Industrials | BULLISH | 7/10 | 10 | 2026-12-22 | P2 (sector_W-RSI=47.62), P8 (last_7green_vol_vs_avg=0.86) | QUALIFIES (gate failed) |
| WFC | Financials | BULLISH | 7/10 | 10 | 2026-12-22 | P2 (sector_W-RSI=48.16), P10 (last_4red_vol_vs_avg=1.22) | QUALIFIES (gate failed) |
| WMT | Consumer_Staples | BULLISH | 7/10 | 10 | 2026-12-22 | P2 (sector_W-RSI=50.3), P8 (last_7green_vol_vs_avg=0.95) | QUALIFIES (gate failed) |
| SN | Consumer_Discretionary | ADVANCE_GFS | 6/8 | 8 | 2026-12-22 | P2 (sector_W-RSI=52.42) | QUALIFIES (gate failed) |
| CF | Materials | BULLISH | 6/10 | 10 | 2026-12-22 | P2 (sector_W-RSI=43.95), P8 (last_7green_vol_vs_avg=0.92), P10 (last_4red_vol_vs_avg=1.48) | QUALIFIES (gate failed) |
| CHTR | Communication_Services | BULLISH | 6/10 | 10 | 2026-12-22 | P2 (sector_W-RSI=56.91), P7 (dist_support=2.8% cip=False gap=False) | QUALIFIES (gate failed) |
| ZS | Technology | ADVANCE_GFS | 5/8 | 8 | 2026-12-22 | P2, P8 |  |
| HUM | Healthcare | ADVANCE_GFS | 4/8 | 8 | 2026-12-22 | P2, P8, P10 |  |
| ALL | Financials | BULLISH | 4/10 | 10 | 2026-12-22 | P2, P9 |  |
| APH | Technology | BULLISH | 4/10 | 10 | 2026-12-22 | P2, P9 |  |
| CDNS | Technology | BULLISH | 4/10 | 10 | 2026-12-22 | P2, P9 |  |
| CPRT | Industrials | BULLISH | 4/10 | 10 | 2026-12-22 | P2, P9 |  |
| ITW | Industrials | BULLISH | 4/10 | 10 | 2026-12-22 | P2, P9 |  |
| NSC | Industrials | BULLISH | 4/10 | 10 | 2026-12-22 | P2, P9 |  |
| PGR | Financials | BULLISH | 4/10 | 10 | 2026-12-22 | P2, P9 |  |
| PSA | Real_Estate | BULLISH | 4/10 | 10 | 2026-12-22 | P2, P9 |  |
| RSG | Industrials | BULLISH | 4/10 | 10 | 2026-12-22 | P2, P9 |  |
| SHW | Materials | BULLISH | 4/10 | 10 | 2026-12-22 | P2, P9 |  |
| SPG | Real_Estate | BULLISH | 4/10 | 10 | 2026-12-22 | P2, P9 |  |
| TJX | Consumer_Discretionary | BULLISH | 4/10 | 10 | 2026-12-22 | P2, P9 |  |
| VEEV | Healthcare | BULLISH | 4/10 | 10 | 2026-12-22 | P2, P9 |  |
| VLO | Energy | BULLISH | 4/10 | 10 | 2026-12-22 | P2, P7, P8, P10 |  |
| WEC | Utilities | BULLISH | 4/10 | 10 | 2026-12-22 | P2, P9 |  |
| WM | Industrials | BULLISH | 4/10 | 10 | 2026-12-22 | P2, P9 |  |
| AIZ | Financials | BULLISH | 3/10 | 10 | 2026-12-22 | P2, P8, P9 |  |
| AMD | Technology | BULLISH | 3/10 | 10 | 2026-12-22 | P2, P8, P9 |  |
| APO | Financials | BULLISH | 3/10 | 10 | 2026-12-22 | P2, P9, P10 |  |
| BE | Industrials | BULLISH | 3/10 | 10 | 2026-12-22 | P2, P8, P9 |  |
| CINF | Financials | BULLISH | 3/10 | 10 | 2026-12-22 | P2, P8, P9 |  |
| DLR | Real_Estate | BULLISH | 3/10 | 10 | 2026-12-22 | P2, P8, P9 |  |
| DXCM | Healthcare | BULLISH | 3/10 | 10 | 2026-12-22 | P2, P8, P9 |  |
| EMR | Industrials | BULLISH | 3/10 | 10 | 2026-12-22 | P2, P9, P10 |  |
| EOG | Energy | BULLISH | 3/10 | 10 | 2026-12-22 | P2, P9, P10 |  |
| EVRG | Utilities | BULLISH | 3/10 | 10 | 2026-12-22 | P2, P9, P10 |  |
| FAST | Industrials | BULLISH | 3/10 | 10 | 2026-12-22 | P2, P8, P9 |  |
| FTV | Industrials | BULLISH | 3/10 | 10 | 2026-12-22 | P2, P9, P10 |  |
| GDDY | Technology | BULLISH | 3/10 | 10 | 2026-12-22 | P2, P9, P10 |  |
| GPN | Financials | BULLISH | 3/10 | 10 | 2026-12-22 | P2, P8, P9 |  |
| JCI | Industrials | BULLISH | 3/10 | 10 | 2026-12-22 | P2, P8, P9 |  |
| KIM | Real_Estate | BULLISH | 3/10 | 10 | 2026-12-22 | P2, P8, P9 |  |
| KO | Consumer_Staples | BULLISH | 3/10 | 10 | 2026-12-22 | P2, P8, P9 |  |
| MAR | Consumer_Discretionary | BULLISH | 3/10 | 10 | 2026-12-22 | P2, P9, P10 |  |
| MCO | Financials | BULLISH | 3/10 | 10 | 2026-12-22 | P2, P9, P10 |  |
| MNST | Consumer_Staples | BULLISH | 3/10 | 10 | 2026-12-22 | P2, P8, P9 |  |
| MO | Consumer_Staples | BULLISH | 3/10 | 10 | 2026-12-22 | P2, P8, P9 |  |
| TRV | Financials | BULLISH | 3/10 | 10 | 2026-12-22 | P2, P9, P10 |  |
| TXN | Technology | BULLISH | 3/10 | 10 | 2026-12-22 | P2, P8, P9 |  |
| ULTA | Consumer_Discretionary | BULLISH | 3/10 | 10 | 2026-12-22 | P2, P9, P10 |  |
| UNP | Industrials | BULLISH | 3/10 | 10 | 2026-12-22 | P2, P9, P10 |  |
| VST | Utilities | BULLISH | 3/10 | 10 | 2026-12-22 | P2, P9, P10 |  |
| WST | Healthcare | BULLISH | 3/10 | 10 | 2026-12-22 | P2, P8, P9 |  |
| XLV | ETF | BULLISH | 3/10 | 10 | 2026-12-22 | P2, P8, P9 |  |
| BIIB | Healthcare | ADVANCE_GFS | 2/8 | 8 | 2026-12-22 | P2, P9 |  |
| CCL | Consumer_Discretionary | ADVANCE_GFS | 2/8 | 8 | 2026-12-22 | P2, P9 |  |
| DPZ | Consumer_Discretionary | ADVANCE_GFS | 2/8 | 8 | 2026-12-22 | P2, P9 |  |
| GEN | Technology | ADVANCE_GFS | 2/8 | 8 | 2026-12-22 | P2, P9 |  |
| IDXX | Healthcare | ADVANCE_GFS | 2/8 | 8 | 2026-12-22 | P2, P9 |  |
| VRSN | Technology | ADVANCE_GFS | 2/8 | 8 | 2026-12-22 | P2, P9 |  |
| AAPL | Technology | BULLISH | 2/10 | 10 | 2026-12-22 | P2, P8, P9, P10 |  |
| AEE | Utilities | BULLISH | 2/10 | 10 | 2026-12-22 | P2, P8, P9, P10 |  |
| AXON | Industrials | BULLISH | 2/10 | 10 | 2026-12-22 | P2, P7, P9 |  |
| AXP | Financials | BULLISH | 2/10 | 10 | 2026-12-22 | P2, P8, P9, P10 |  |
| CB | Financials | BULLISH | 2/10 | 10 | 2026-12-22 | P2, P8, P9, P10 |  |
| CNP | Utilities | BULLISH | 2/10 | 10 | 2026-12-22 | P2, P8, P9, P10 |  |
| CSX | Industrials | BULLISH | 2/10 | 10 | 2026-12-22 | P2, P8, P9, P10 |  |
| CVX | Energy | BULLISH | 2/10 | 10 | 2026-12-22 | P2, P8, P9, P10 |  |
| DE | Industrials | BULLISH | 2/10 | 10 | 2026-12-22 | P2, P8, P9, P10 |  |
| EXPD | Industrials | BULLISH | 2/10 | 10 | 2026-12-22 | P2, P7, P9 |  |
| GE | Industrials | BULLISH | 2/10 | 10 | 2026-12-22 | P2, P8, P9, P10 |  |
| GRMN | Consumer_Discretionary | BULLISH | 2/10 | 10 | 2026-12-22 | P2, P8, P9, P10 |  |
| IVZ | Financials | BULLISH | 2/10 | 10 | 2026-12-22 | P2, P8, P9, P10 |  |
| MPC | Energy | BULLISH | 2/10 | 10 | 2026-12-22 | P2, P8, P9, P10 |  |
| PNW | Utilities | BULLISH | 2/10 | 10 | 2026-12-22 | P2, P8, P9, P10 |  |
| PSX | Energy | BULLISH | 2/10 | 10 | 2026-12-22 | P2, P8, P9, P10 |  |
| WAB | Industrials | BULLISH | 2/10 | 10 | 2026-12-22 | P2, P8, P9, P10 |  |
| XEL | Utilities | BULLISH | 2/10 | 10 | 2026-12-22 | P2, P8, P9, P10 |  |
| A | Healthcare | ADVANCE_GFS | 1/8 | 8 | 2026-12-22 | P2, P8, P9 |  |
| IBM | Technology | ADVANCE_GFS | 1/8 | 8 | 2026-12-22 | P2, P9, P10 |  |
| LH | Healthcare | ADVANCE_GFS | 1/8 | 8 | 2026-12-22 | P2, P9, P10 |  |
| UAE | ETF | ADVANCE_GFS | 1/8 | 8 | 2026-12-22 | P2, P8, P9 |  |
| WAT | Healthcare | ADVANCE_GFS | 1/8 | 8 | 2026-12-22 | P2, P8, P9 |  |
| WELL | Real_Estate | ADVANCE_GFS | 1/8 | 8 | 2026-12-22 | P2, P9, P10 |  |
| CRWD | Technology | BULLISH | 1/10 | 10 | 2026-12-22 | P2, P7, P8, P9 |  |
| HPE | Technology | BULLISH | 1/10 | 10 | 2026-12-22 | P2, P7, P8, P9 |  |
| NTAP | Technology | BULLISH | 1/10 | 10 | 2026-12-22 | P2, P7, P8, P9 |  |
| RJF | Financials | BULLISH | 1/10 | 10 | 2026-12-22 | P2, P7, P9, P10 |  |
| SJM | Consumer_Staples | BULLISH | 1/10 | 10 | 2026-12-22 | P2, P7, P8, P9 |  |
| TEM | Microcap | BULLISH | 1/10 | 10 | 2026-12-22 | P2, P7, P8, P9 |  |
| TSLA | Consumer_Discretionary | BULLISH | 1/10 | 10 | 2026-12-22 | P2, P7, P8, P9 |  |
| TWLO | Technology | BULLISH | 1/10 | 10 | 2026-12-22 | P2, P7, P9, P10 |  |
| URI | Industrials | BULLISH | 1/10 | 10 | 2026-12-22 | P2, P7, P8, P9 |  |
| DIS | Communication_Services | ADVANCE_GFS | 0/8 | 8 | 2026-12-22 | P2, P8, P9, P10 |  |
| IQV | Healthcare | ADVANCE_GFS | 0/8 | 8 | 2026-12-22 | P2, P8, P9, P10 |  |
| MSI | Technology | ADVANCE_GFS | 0/8 | 8 | 2026-12-22 | P2, P8, P9, P10 |  |
| PTC | Technology | ADVANCE_GFS | 0/8 | 8 | 2026-12-22 | P2, P8, P9, P10 |  |
| TMO | Healthcare | ADVANCE_GFS | 0/8 | 8 | 2026-12-22 | P2, P8, P9, P10 |  |
| NI | Utilities | BULLISH | 0/10 | 10 | 2026-12-22 | P2, P7, P8, P9, P10 |  |

_Dropped 2026-12-22 (tier decayed or filtered): DDOG, IONQ, IGV, SPY._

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

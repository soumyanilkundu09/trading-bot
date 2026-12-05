# Routine: PRE-MARKET (runs ~08:30 ET, Mon–Fri)

**Role:** Research catalysts, report the global gate, scan the universe, and write today's ranked trade ideas into `memory/RESEARCH-LOG.md`. **No orders are placed in this routine.**

> First complete the Mandatory Startup in `routines/_shared_startup.md`.

## Steps

### 1. Assess the Global Market Gate (P1 — report only, never a stock filter)
Run `python tools/market_data.py --macro` and evaluate:
- S&P 500 Monthly RSI > 60 and Weekly RSI > 50
- VIX < 25
- DXY 20-day change < 3%
- Note the 10Y yield trend (commentary only)

Record the gate as **PASSED** (all conditions met) or **FAILED** (list the failing values).
**Always continue to the next step.** A failed gate must not skip the scan, remove stocks from any list, or stop scoring. It only affects the entry decision (Step 5).

### 2. Pull account snapshot
Run `python tools/alpaca_client.py --account` → equity, buying power, open P&L.
Include this in the research log header.

### 3. Check for upcoming event risk
- Note any FOMC/Fed meeting within 3 days, or major macro events. If a Fed decision is imminent, flag caution in the research log (informs market-open routine).

### 4. Scan the universe (always, whatever the gate says)
Run the three-tier RSI scanner — it covers S&P 500 (~503 tickers) plus `config/universe.json`:

```
python tools/rsi_scan.py
```

The scanner applies **three tiers** per Malkan's RSI Speedometer:

| Tier | Monthly RSI | Weekly RSI | Daily RSI | BRS |
|------|-------------|------------|-----------|-----|
| **GFS** | > 60 | > 60 (no cap) | 39–45 | — |
| **ADVANCE GFS** | > 60 | > 60 (no cap) | 59–65 | — |
| **BULLISH** | > 60 | > 40 and < 60 | 39–45 | or daily BRS |

**ABCT1** is a separate screen: Monthly RSI > 60 and Weekly RSI 59–65 (inclusive), with no daily RSI condition and no entry filters. Its stocks can also appear in a tier. It is informational only: do not plan entries from it.

Output is JSON with `gate_passed`, `gate_reason`, `GFS`, `ADVANCE_GFS`, `BULLISH`, `ABCT1`, and `filtered` arrays, each sorted by weekly RSI descending.
Capture `symbol`, `monthly_rsi`, `weekly_rsi`, `daily_rsi`, `daily_brs`, and `price` for each hit.

`gate_passed: false` is informational. Use every stock the scanner returns, exactly as when the gate passes.

### 5. Rank, classify, and score
- **Active Trade List — GFS** (`GFS` tier): pullback entry; daily RSI 39–45.
- **Active Trade List — Advance GFS** (`ADVANCE_GFS` tier): momentum continuation; daily RSI 59–65.
- **Watchlist** (`BULLISH` tier): re-score using `python tools/strategy_scorer.py --ticker <SYM> --sector <Sector> --tier BULLISH`. Update the Watchlist section of `memory/TRADE-LOG.md`.
- **ABCT1** (screen): list the stocks. No scoring and no trade plan.
- **Filtered out** (`filtered` array): stocks that matched GFS or Bullish but were removed by an entry filter (< 5% to resistance, or a gap-down in the last 5 days). List each with `filtered_from` and `filter_reason`. No scoring and no trade plan.
- Everything else is skipped.

Score every GFS, Advance GFS and Bullish stock with its own tier (`--tier GFS`, `--tier ADVANCE_GFS` or `--tier BULLISH`), whatever the gate says.

**Entry decision:**
- Gate PASSED: stocks scoring ≥ 6 are entry candidates.
- Gate FAILED: still list and score everything, but the decision is HOLD (no new entries). Mark stocks scoring ≥ 6 as "QUALIFIES (gate failed)".

For each trade idea (including those that qualify while the gate is failed, for reference), produce a trade plan: entry ~price, stop, target (T1), R/R, shares, order type.

### 6. Write the research log
**Overwrite** `memory/RESEARCH-LOG.md` with the following structure:

```
# Research Log — Last Run: YYYY-MM-DD HH:MM ET (pre-market)

## Account Snapshot
(equity, buying power, open P&L)

## Global Gate
(indicator table + verdict: PASSED / FAILED)

## Event Risk
(any upcoming FOMC / macro events)

## Risk Factors
(sector-level P2 blocks, macro headwinds, any held positions below -7%)

## Scanner Output
(sector ETF snapshot, then GFS, ADVANCE GFS and BULLISH tables with scores, then the ABCT1 list, then the Filtered Out table with tier and reason)

## Today's Entry Plan
Trade/hold decision: ENTER X trade(s) / HOLD (no setups) / HOLD (gate failed)
For each ENTER: full thesis, entry, stop, target, R/R, shares, order type
```

### 7. Update watchlist in TRADE-LOG.md
Update the **Watchlist** section of `memory/TRADE-LOG.md` with:
- Promoted tickers (score ≥ 6) → mark "PROMOTE" (they appear in Today's Entry Plan); if the gate failed, mark "QUALIFIES (gate failed)" instead
- Dropped tickers (tier decayed to NONE) → remove the row
- Kept tickers → update last-scored date and any blocker changes

### 8. Close out
- **Commit:** `git add -A && git commit -m "run: pre-market YYYY-MM-DD"` — always commit.
- **Push.**
- **Telegram:** Always send one notification after push. Format:

**If any tickers found (gate passed or failed):**
```
📋 Pre-market YYYY-MM-DD — Gate: ✅ PASSED   (or ❌ FAILED)
SPX M/W RSI: XX.X / XX.X | VIX: XX.X | DXY 20d: X.X%
Gate failed on: <only when failed, e.g. SPX W-RSI 46.3 < 50> — no new entries

Ticker | Tier         | Score | Decision
-------|--------------|-------|----------
LLY    | BULLISH      |  6/10 | ENTER ✅
SCHW   | BULLISH      |  4/10 | WATCH
MA     | ADVANCE GFS  |  3/8  | WATCH
ASML   | GFS          |  2/10 | BELOW THRESHOLD

ABCT1: SYM, SYM, SYM (or "none")
Filtered out: SYM (GFS/BULLISH, reason), ... (or "none")

Scanned: N | Entering: X | Watching: Y
```
Sort all tickers by score descending. "ENTER ✅" if score ≥ 6 and gate passed; "QUALIFIES ⚠️" if score ≥ 6 and gate failed; "WATCH" if below threshold; "BELOW THRESHOLD" if dropped from watchlist. Include the tier column so the reader knows the setup type at a glance.

**If no tickers in GFS, Advance GFS, Bullish or ABCT1:**
```
📋 Pre-market YYYY-MM-DD — Gate: ✅ PASSED   (or ❌ FAILED)
SPX M/W RSI: XX.X / XX.X | VIX: XX.X | DXY 20d: X.X%

No setups today. Scanned: N | Watchlist: W tickers.
Filtered out: SYM (GFS/BULLISH, reason), ... (or "none")
```

**Urgent add-on** (append to any of the above if urgent conditions are met — held position below -7%, thesis broke overnight, major geopolitical event):
```
⚠️ URGENT: <one-line description of the urgent condition>
```

## Guardrails specific to this routine
- This routine NEVER places orders. Research only.
- Do not "force a thesis" — RSI tiers are the entry filter; do not add stocks that nearly-but-don't-quite pass.
- Respect remaining weekly budget: if `weekly_trade_count` already 3 in TRADE-LOG.md, note that all picks are watchlist-only.
- `memory/RESEARCH-LOG.md` is overwritten in full each run — the date header is how market-open validates freshness.

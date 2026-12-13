---
name: om-edge
description: Select the top 3 trading-edge symbols from the session's OpenMarket overview data and perform deep multi-timeframe technical analysis (long/short thesis, market structure, support/resistance levels, and actionable trade plans), saving to dated session Markdown and HTML reports. Use whenever the user invokes om_edge, om-edge, asks to pick the best 3 trading opportunities after om_overview, or wants to append intraday edge updates to the current session edge report.
---

# om-edge

Screen the current session's overview data to pick the **3 highest-conviction symbols** with a clear trading edge, run deep multi-timeframe technical and derivatives analysis via OpenMarket, and write or incrementally append the session edge report in Markdown and HTML.

## When to Use

- The user runs `om_edge` or `om-edge`
- The user asks to filter 3 trading opportunities from the latest `om_overview` report
- The user asks to re-check or update the current session's edge setups as price action evolves

## Session & File Naming Rules

Use Beijing time (`Asia/Shanghai`, UTC+8) with the same session mapping as `om-overview`:

- `morning`: 05:00 to 11:59
- `afternoon`: 12:00 to 17:59
- `night`: 18:00 to 23:59, and 00:00 to 04:59 (previous calendar date's `night` session)

Save reports under `reports/` in the project root (`/Users/laserx/Repo/anti/trading-space/reports/`):

- `reports/{date}-{session}-edge.md`
- `reports/{date}-{session}-edge.html`

## Steps

### 1. Load Overview Context & Existing Edge Report

1. Read `reports/{date}-{session}-overview.md` if it exists (including any appended intraday updates). If no overview exists for the current session, check the latest file in `reports/` or run a quick OpenMarket watchlist scan (`watchlist_list` -> `watchlist_get` -> `market_screen`) to build the candidate pool.
2. Check whether `reports/{date}-{session}-edge.md` already exists:
   - If it exists, read it first so you can track the previously selected 3 symbols (triggered, running, invalidated, or superseded) and append an intraday update instead of overwriting.

### 2. Filter Top 3 Trading-Edge Symbols

Rank watchlist symbols by multi-factor edge quality rather than raw 24h price change alone. Favor setups where at least 2 to 3 of the following align:

- **Order-flow confirmation or divergence**: Strong CVD / taker buy ratio trend, or clear price-vs-CVD divergence at a key level
- **Positioning fuel**: Rising contract OI (`open_interest_delta_pct` with `quote: "COIN"`) confirming a breakout, or crowded funding / OI flush setting up a squeeze or reversal
- **Momentum & volatility structure**: Clean RSI regime (reclaim/rejection of 50, or extreme overbought/oversold with divergence), Bollinger Band squeeze/expansion, and tradable ATR%
- **Clean structural location**: Price sitting near a definable swing high/low, VAH/VAL/POC, or EMA 21/55/100/200 inflection zone where invalidation is tight

Select exactly **3 symbols** (clearly ranked #1, #2, #3 by setup quality).

### 3. Deep Technical Analysis per Symbol

For each of the 3 selected symbols, gather multi-timeframe data from OpenMarket (`metric_get` and `points`):

1. **Trend & EMA Stack** (`FIFTEEN_MINUTES`, `HOUR`, `FOUR_HOURS`):
   - `ema` (21, 55, 100, 200), `rsi` (14), `macd` / `macd_histogram`, `stoch_k` / `stoch_d`, `atr` (14), `bb_upper` / `bb_lower` / `bb_width`
2. **Structure & Key Levels**:
   - Pull recent candles via `points` (`TRADE_SIDE_AGNOSTIC_AGG`) on `HOUR` (e.g., `lookback: "7d"`) and `FIFTEEN_MINUTES` (e.g., `lookback: "24h"`) to identify swing highs/lows, trend structure (HH/HL vs. LH/LL), breakout/retest zones, consolidation patterns, Order Blocks (OB), and Equal Highs/Lows (EQH/EQL) as liquidity confluence.
   - Fetch Volume Profile anchors (`poc`, `value_area_high`, `value_area_low`) via `metric_get` (`bars: 24` on `HOUR` for daily profile, or `bars: 72` for 3-day profile).
   - **Methodology note**: Follow the user's simplified SMC preference. Use VAH/VAL/POC, swing ranges, OB, and EQH/EQL strictly as confluence add-ons; **do not** base setups on FVG.
3. **Derivatives & Microstructure**:
   - `cvd`, `taker_buy_ratio`, `open_interest`, `open_interest_delta_pct` (`quote: "COIN"`), `funding_rate`, `long_liquidations`, `short_liquidations`, and `book_imbalance` / `book_wall` when supported by the venue.

### 4. Construct Actionable Analysis for Each Symbol

Every symbol section must cover these 5 concrete components:

1. **方向与评级 (Bias & Conviction)**: Long / Short / Conditional Breakout, plus High / Medium conviction and primary execution timeframe (e.g., 15m/30m trigger within 1H/4H structure).
2. **多空核心依据 (Long/Short Thesis)**: Quantitative synthesis of EMA trend, RSI/MACD momentum, CVD/Taker flow, and OI/Funding positioning.
3. **结构形态 (Market Structure & Pattern)**: Current trend phase, chart pattern or range structure, position relative to POC/VAH/VAL, OB, and any EQH/EQL liquidity pools.
4. **关键支撑与阻力 (Support & Resistance)**: Explicit price levels (`R2`, `R1`, `Current / POC`, `S1`, `S2`) with the structural reason for each level.
5. **交易机会与风控计划 (Trade Setup & Risk Plan)**:
   - Entry trigger and entry zone (avoid blind market chasing; specify pullback, breakout-retest, or sweep confirmation)
   - Stop-loss level (anchored to structure + ATR buffer)
   - Target levels (`T1`, `T2`) and estimated Risk-to-Reward ratio (`R:R`)
   - Clear invalidation condition (what price/flow behavior cancels the thesis)

### 5. Write or Append Reports (Markdown & HTML)

Load the templates from `skills/om-edge/assets/edge-template.md` and `skills/om-edge/assets/edge-template.html`.

- **First run in this session**:
  - Create `reports/{date}-{session}-edge.md` and `reports/{date}-{session}-edge.html`.
- **Subsequent run in the same session (Incremental Append)**:
  - Preserve all previous analysis in `reports/{date}-{session}-edge.md`.
  - Update the header `Last Updated` timestamp and `Update Count`.
  - Append `## 盘中跟踪与变化 @ HH:MM (UTC+8)` at the bottom with:
    1. **原 3 标的跟踪表**: Status of each prior pick (`待触发`, `已触发运行中`, `接近目标`, `结构失效`, `移出观察`), price change, and updated key trigger/stop if trailed.
    2. **变化与新增机会**: Highlight what changed in structure, CVD, or OI; if a symbol is invalidated or a clearly stronger candidate emerged from the updated overview, include a full replacement analysis card for the new symbol.
  - Mirror the appended update block into `reports/{date}-{session}-edge.html` inside `#updates-container` and update the header badge.

### 6. Sync Changes to GitHub (`om-git-sync`)

Whenever this run creates or modifies any file under `reports/`, look up and follow the `om-git-sync` skill to commit the changes locally and push them to GitHub (`origin`).

### 7. Concise Chat Handoff

After writing both files and syncing to GitHub, reply concisely with:

- File paths created or updated (`.md` and `.html`)
- Git commit hash and push status
- A compact summary table or 3-bullet overview of the 3 picks (Symbol, Bias, Entry Zone, Stop, Target, R:R)
- Note whether this was an initial edge report or an intraday append

## Gotchas

- **Respect methodology constraints**: Never force FVG analysis; treat EQH/EQL as confluence add-ons rather than standalone triggers.
- **No fabricated levels**: Every price, indicator value, POC/VAH/VAL, and swing high/low must come directly from OpenMarket tool outputs in the current run.
- **Verify R:R math**: Check that `|Target - Entry| / |Entry - Stop|` is computed accurately and that Long setups have `Stop < Entry < Target` (and Short setups have `Target < Entry < Stop`).
- **Preserve intraday history**: Never overwrite earlier setups in the same session file; append timestamped status updates so the user can review how the thesis evolved.

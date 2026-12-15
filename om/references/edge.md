# Mode: Edge (`om_edge` / `om-edge`)

Select the **3 highest-conviction symbols** from the session's overview data, run deep multi-timeframe technical & derivatives analysis via OpenMarket, and write or incrementally append `<reports_dir>{date}-{session}-edge.{md,html}`.

Read `references/templates.md` when creating a new session file.

## Step 1: Load Overview Context & Existing Edge Report

1. Read `<reports_dir>{date}-{session}-overview.md` (including any appended intraday updates). If missing, inspect the latest overview in `<reports_dir>` or run a quick OpenMarket scan (`watchlist_list` → `watchlist_get` → `market_screen`).
2. Check whether `<reports_dir>{date}-{session}-edge.md` already exists:
   - If it exists, read it first to track the prior 3 picks (`待触发`, `已触发运行中`, `接近目标`, `结构失效`, `移出观察`) and append an intraday update instead of overwriting.

## Step 2: Filter Top 3 Trading-Edge Symbols

Rank symbols by multi-factor edge quality (not raw 24h change alone). Favor setups where at least 2–3 factors align:
- **Order-flow confirmation/divergence**: Strong CVD / taker buy ratio trend, or clear price-vs-CVD divergence at a key level.
- **Positioning fuel**: Rising coin OI (`open_interest_delta_pct` with `quote: "COIN"`) confirming breakout, or crowded funding / OI flush setting up a squeeze/reversal.
- **Momentum & volatility structure**: Clean RSI regime (50 reclaim/rejection or extreme divergence), Bollinger squeeze/expansion, tradable ATR%.
- **Clean structural location**: Price near a definable swing high/low, VAH/VAL/POC, or EMA 21/55/100/200 inflection with tight invalidation.

Select exactly **3 symbols** ranked `#1`, `#2`, `#3`.

## Step 3: Deep Technical Analysis per Symbol

**Rate-limit rule**: Call MCP serially, never in parallel (see `SKILL.md` invariant 7). On `rate_limited` / 429 the next action is `sleep(details.retryAfterMs + 1000)` (fallback `resetAt` − now, else 6000ms), then retry — max 3 attempts per call, then mark the metric `N/A（限流未取到）` and move on.

Gather multi-timeframe data via `metric_get` and `points`:
1. **Trend & EMA Stack** (`FIFTEEN_MINUTES`, `HOUR`, `FOUR_HOURS`): `ema` (21, 55, 100, 200), `rsi` (14), `macd` / `macd_histogram`, `stoch_k` / `stoch_d`, `atr` (14), `bb_upper` / `bb_lower` / `bb_width`.
2. **Structure & Key Levels**:
   - Pull candles via `points` (`TRADE_SIDE_AGNOSTIC_AGG`) on `HOUR` (`lookback: "7d"`) and `FIFTEEN_MINUTES` (`lookback: "24h"`) for swing highs/lows, HH/HL vs. LH/LL structure, breakout/retest zones, OB, and EQH/EQL liquidity confluence.
   - Fetch Volume Profile (`poc`, `value_area_high`, `value_area_low`) via `metric_get` (`bars: 24` on `HOUR` for daily, `bars: 72` for 3-day).
   - **Methodology rule**: Simplified SMC — treat VAH/VAL/POC, swing ranges, OB, and EQH/EQL strictly as confluence add-ons; **never** base setups on FVG.
3. **Derivatives & Microstructure**: `cvd`, `taker_buy_ratio`, `open_interest`, `open_interest_delta_pct` (`quote: "COIN"`), `funding_rate`, `long_liquidations`, `short_liquidations`, and `book_imbalance` / `book_wall` when supported.

## Step 4: Construct 5-Component Setup per Symbol

Every symbol card must include:
1. **方向与评级 (Bias & Conviction)**: Long / Short / Conditional Breakout, High/Medium conviction, primary execution timeframe.
2. **多空核心依据 (Long/Short Thesis)**: Quantitative synthesis of EMA trend, RSI/MACD, CVD/Taker flow, and OI/Funding.
3. **结构形态 (Market Structure & Pattern)**: Trend phase, range/pattern, position vs. POC/VAH/VAL, OB, and EQH/EQL.
4. **关键支撑与阻力 (Support & Resistance)**: Explicit prices (`R2`, `R1`, `Current / POC`, `S1`, `S2`) with structural justification.
5. **交易机会与风控计划 (Trade Setup & Risk Plan)**:
   - Entry trigger & zone (pullback, breakout-retest, or sweep confirmation — avoid blind market chasing)
   - Stop-loss (structure + ATR buffer)
   - Targets (`T1`, `T2`) and verified Risk-to-Reward (`R:R`)
   - Explicit invalidation condition

## Step 5: Write or Append Reports (Markdown & HTML)

- **First run in session**: Create `<reports_dir>{date}-{session}-edge.md` and `<reports_dir>{date}-{session}-edge.html` using `references/templates.md`.
- **Subsequent run in same session (Incremental Append)**:
  - Preserve all earlier sections in `.md`; update header `Last Updated` and `Update Count`.
  - Append `## 盘中跟踪与变化 @ HH:MM (UTC+8)` with:
    1. **原 3 标的跟踪表**: Status (`待触发` / `已触发运行中` / `接近目标` / `结构失效` / `移出观察`), price delta, and trailed stop/trigger if adjusted.
    2. **变化与新增机会**: Structure/CVD/OI shifts; if a pick is invalidated or superseded by a stronger candidate, include a full replacement card.
  - Mirror the appended block inside `#updates-container` in `.html` and update the header badge.

## Step 6: Git Sync & Chat Handoff

- If `git_sync: true` in `AGENTS.md`, commit and push the updated report files (or follow `om-git-sync` if configured).
- Reply concisely with:
  - File paths created/updated (`.md` and `.html`) & whether initial or intraday append
  - Git commit hash & push status (if synced)
  - Compact 3-pick summary (Symbol, Bias, Entry Zone, Stop, Target, R:R)

## Gotchas

- **No FVG**: Never force FVG setups; treat EQH/EQL as confluence add-ons only.
- **No fabricated levels**: Every number must come from OpenMarket tool outputs in this run.
- **Verify R:R math**: Confirm `|Target - Entry| / |Entry - Stop|`, with `Stop < Entry < Target` (Long) or `Target < Entry < Stop` (Short).
- **429 rate limits**: Follow invariant 7 in `SKILL.md`: serial calls, and on 429 sleep `retryAfterMs + 1000` before retrying (max 3 tries, then `N/A`).

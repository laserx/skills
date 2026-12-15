# Mode: Overview (`om_overview` / `om-overview`)

Scan the configured OpenMarket watchlist across momentum, volatility, order-flow, and positioning indicators, then generate or incrementally update `<reports_dir>{date}-{session}-overview.{md,html}`.

Read `references/templates.md` when creating a new session file.

## Step 1: Check Existing Session File

Check whether `<reports_dir>{date}-{session}-overview.md` already exists:
- **Exists**: Read it first and extract the latest snapshot values (timestamp, price, RSI, CVD, OI delta, funding) so you can compute deltas and append changes rather than overwriting prior records.
- **Does not exist**: Treat this run as the initial baseline snapshot for the session.

## Step 2: Fetch Watchlist Dynamically

1. Call OpenMarket `watchlist_list` and locate the configured watchlist (default `Overview`, case-insensitive).
2. Call `watchlist_get` with that watchlist's `id` to retrieve all `EXCHANGE:SYMBOL` entries in list order.
3. Split entries by exchange (e.g., `BINANCE_FUTURES` perpetuals vs. `BINANCE` spot such as `USDCUSDT`). Spot symbols do not support derivatives metrics (`open_interest`, `open_interest_delta_pct`, `funding_rate`) — record `N/A` for those columns instead of failing.

## Step 3: Pull Market Data & Indicators

Batch queries by exchange, but issue them **serially** (never in parallel) to stay within rate limits. Use `HOUR` (1H) as the primary intraday overview timeframe (and `FOUR_HOURS` when confirming higher-timeframe trend).

1. **Snapshot & 24h context**: Call `market_screen` (or `markets`) on each exchange for `lastPrice`, `priceChange24h`, `volume24hUsd`, `volumeChange24h`, and `oiChange24h`.
2. **Core indicator batch (`BINANCE_FUTURES`)**: Call `metric_screen` with `universe: {kind: "symbols", exchange: "BINANCE_FUTURES", symbols: [...]}` (omitting `filter`) on `HOUR`:
   - `rsi` (`params: {"period": 14}`)
   - `atr` (`params: {"period": 14}`) → compute `ATR% = ATR / Price * 100`
   - `cvd` (`params: {"bars": 4}` for recent 4h order-flow delta; optionally `bars: 24` for 24h CVD)
   - `taker_buy_ratio` (`params: {"bars": 4}`)
   - `open_interest` (`quote: "USD"`) and `open_interest_delta_pct` (`params: {"bars": 4}`, `quote: "COIN"`)
   - `funding_rate` (percent per 8h)
   - `ema` (`params: {"period": 21}` and `{"period": 55}`) or `zscore` (`params: {"period": 20}`)
3. **Spot symbols**: Fetch only spot-supported metrics (`price`, `delta_pct`, `rsi`, `atr`, `cvd`) via `metric_get`.
4. **Freshness**: Record the run timestamp in UTC+8 and flag any symbol with unusually stale `data_age_seconds` or skipped reads.

## Step 4: Synthesize Market State & Signal Flags

Classify the watchlist so `references/edge.md` can consume it directly:
- **Regime Summary**: Macro/BTC/ETH tone, breadth (advancers vs. decliners), overall funding temperature, and cross-asset notes (e.g., XAU, XAG, CL, QQQ, KORU if present).
- **Signal Flags**:
  - `RSI_OB` (> 70) / `RSI_OS` (< 30)
  - `CVD_DIV` (price and CVD diverging) / `CVD_SURGE` (taker buy ratio > 0.58 or < 0.42)
  - `OI_BUILD` (coin OI delta > +2%) / `OI_FLUSH` (coin OI delta < -2%)
  - `FUND_EXTREME` (> +0.03% or < -0.01% per 8h)
  - `VOL_EXPAND` (elevated ATR% or 24h volume expansion)
- **Top Edge Candidates Preview**: Nominate 3 to 5 standout symbols with a one-line reason to hand off to `om_edge`.

## Step 5: Write or Append Reports (Markdown & HTML)

- **First run in session**: Create `<reports_dir>{date}-{session}-overview.md` and `<reports_dir>{date}-{session}-overview.html` using `references/templates.md`.
- **Subsequent run in same session (Incremental Append)**:
  - Preserve all earlier sections in `.md`; update header `Last Updated` and `Update Count`.
  - Append `## 盘中更新 @ HH:MM (UTC+8)` containing:
    1. **核心变化摘要** (price movers > 1.5%, RSI crossing 30/50/70, CVD flips, OI acceleration/unwinding, funding spikes).
    2. **变化对比表** (only symbols with meaningful deltas: Prev → Now → Delta).
    3. **候选池调整** (whether top edge candidates shifted).
  - Mirror the appended block inside `#updates-container` in `.html` and update the header's `Last Updated` badge.

## Step 6: Git Sync & Chat Handoff

- If `git_sync: true` in `AGENTS.md`, commit and push the updated report files (or follow `om-git-sync` if configured).
- Reply concisely with:
  - File paths created/updated (`.md` and `.html`)
  - Git commit hash & push status (if synced)
  - 3 to 5 bullet highlights (breadth, biggest anomalies, and 3 to 5 candidates for `om_edge`)

## Gotchas

- **Perp vs. Spot**: Never abort if a spot symbol returns `null` or `metric_not_served` on OI/funding; record `N/A`.
- **Coin OI Delta**: Always pass `quote: "COIN"` for `open_interest_delta_pct`.
- **Series Rate Limits**: Keep `cvd` and `taker_buy_ratio` scoped to watchlist symbols rather than full-venue scans.
- **429 rate limits**: Follow invariant 7 in `SKILL.md`: serial calls, and on 429 sleep `retryAfterMs + 1000` before retrying (max 3 tries, then `N/A`).

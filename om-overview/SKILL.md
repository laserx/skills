---
name: om-overview
description: Collect and organize multi-indicator market snapshots for the OpenMarket Overview watchlist into dated session reports (Markdown and HTML). Use whenever the user invokes om_overview, om-overview, asks for a morning/afternoon/night market overview, wants to scan their OpenMarket Overview watchlist indicators (RSI, ATR, CVD, OI delta, funding), or wants to append an intraday update to the current session overview report.
---

# om-overview

Scan the user's OpenMarket `Overview` watchlist across key momentum, volatility, order-flow, and positioning indicators, then generate or incrementally update the session report in both Markdown and HTML formats.

## When to Use

- The user runs `om_overview` or `om-overview`
- The user asks for a morning, afternoon, or night market overview from OpenMarket
- The user asks to refresh or append intraday changes to the current session's overview document

## Session & File Naming Rules

Use Beijing time (`Asia/Shanghai`, UTC+8) to determine `{date}` (`YYYY-MM-DD`) and `{session}`:

- `morning`: 05:00 to 11:59
- `afternoon`: 12:00 to 17:59
- `night`: 18:00 to 23:59, and 00:00 to 04:59 (for 00:00 to 04:59, use the previous calendar date's `night` session so overnight sessions stay grouped together)

Save reports under `reports/` in the project root (`/Users/laserx/Repo/anti/trading-space/reports/`):

- `reports/{date}-{session}-overview.md`
- `reports/{date}-{session}-overview.html`

If the user explicitly specifies a session name (e.g., `morning`, `afternoon`, `night`) or date, honor the override.

## Steps

### 1. Check Existing Session File

Check whether `reports/{date}-{session}-overview.md` already exists.

- If it exists, read it first and extract the latest snapshot values (timestamp, price, RSI, CVD, OI delta, funding) so you can compute deltas and append changes rather than overwriting prior records.
- If it does not exist, treat this run as the initial baseline snapshot for the session.

### 2. Fetch the OpenMarket Overview Watchlist

Do not hardcode symbols because the user updates their watchlist over time.

1. Call OpenMarket `watchlist_list` and locate the watchlist named `Overview` (case-insensitive).
2. Call `watchlist_get` with that watchlist's `id` to retrieve all `EXCHANGE:SYMBOL` entries in list order.
3. Split entries by exchange (typically `BINANCE_FUTURES` perpetuals vs. `BINANCE` spot such as `USDCUSDT`). Spot symbols do not support derivatives metrics (`open_interest`, `open_interest_delta_pct`, `funding_rate`), so mark those columns `N/A` for spot rows instead of failing.

### 3. Pull Market Data & Indicators

Batch queries by exchange to stay fast and within rate limits. Use `HOUR` (1H) as the primary intraday overview timeframe (and `FOUR_HOURS` when confirming higher-timeframe trend).

1. **Snapshot & 24h context**: Call `market_screen` (or `markets`) on each exchange to get `lastPrice`, `priceChange24h`, `volume24hUsd`, `volumeChange24h`, and `oiChange24h`.
2. **Core indicator batch**: For the `BINANCE_FUTURES` symbol list, use `metric_screen` with `universe: {kind: "symbols", exchange: "BINANCE_FUTURES", symbols: [...]}` (omitting `filter` to return all symbols) across these metrics on `HOUR`:
   - `rsi` (`params: {"period": 14}`)
   - `atr` (`params: {"period": 14}`) and compute `ATR% = ATR / Price * 100` for cross-asset volatility comparison
   - `cvd` (`params: {"bars": 4}` for recent 4h order-flow delta; optionally `bars: 24` for 24h CVD)
   - `taker_buy_ratio` (`params: {"bars": 4}`)
   - `open_interest` (`quote: "USD"`) and `open_interest_delta_pct` (`params: {"bars": 4}`, `quote: "COIN"` so pure price moves do not distort contract positioning)
   - `funding_rate` (unit: percent per 8h)
   - `ema` (`params: {"period": 21}`) and `ema` (`params: {"period": 55}`) or `zscore` (`params: {"period": 20}`) to judge trend alignment and stretch
3. **Spot symbols** (e.g., `BINANCE:USDCUSDT`): Fetch only spot-supported metrics (`price`, `delta_pct`, `rsi`, `atr`, `cvd`) via `metric_get`.
4. **Data freshness**: Note the run timestamp in UTC+8 and flag any symbol whose `data_age_seconds` is unusually stale or skipped.

### 4. Synthesize Market State & Edge Signals

Before writing the report, classify the watchlist into quick-read buckets so `om-edge` can consume it directly:

- **Regime Summary**: Macro/BTC/ETH tone, breadth (advancers vs. decliners), overall funding temperature, and cross-asset notes (commodities/indices like XAU, XAG, CL, QQQ, KORU if present).
- **Signal Flags**: Tag symbols showing notable anomalies:
  - `RSI_OB` (> 70) / `RSI_OS` (< 30)
  - `CVD_DIV` (price and CVD moving in opposite directions) or `CVD_SURGE` (strong taker imbalance > 0.58 or < 0.42)
  - `OI_BUILD` (contract OI delta > +2%) / `OI_FLUSH` (contract OI delta < -2%)
  - `FUND_EXTREME` (funding > +0.03% or < -0.01% per 8h)
  - `VOL_EXPAND` (high ATR% or elevated 24h volume change)
- **Top Edge Candidates Preview**: Briefly nominate 3 to 5 standout symbols with a one-line reason to hand off to `om-edge`.

### 5. Write or Append Reports (Markdown & HTML)

Load the templates from `skills/om-overview/assets/overview-template.md` and `skills/om-overview/assets/overview-template.html`.

- **First run in this session**:
  - Create `reports/{date}-{session}-overview.md` using the Markdown template.
  - Create `reports/{date}-{session}-overview.html` using the HTML template (self-contained single-file HTML with clean dark/light readable styling, scannable table, and color-coded badges).
- **Subsequent run in the same session (Incremental Append)**:
  - Preserve all earlier sections in `reports/{date}-{session}-overview.md`.
  - Update the header metadata `Last Updated` timestamp and `Update Count`.
  - Append a new section `## 盘中更新 @ HH:MM (UTC+8)` at the bottom of the Markdown file containing:
    1. **核心变化摘要**: What shifted materially since the previous snapshot (price movers > 1.5%, RSI crossing 30/50/70, CVD direction flips, OI delta acceleration/unwinding, funding spikes).
    2. **变化对比表**: Only symbols with meaningful deltas (Prev -> Now -> Delta) plus a compact refreshed summary if needed.
    3. **候选池调整**: Whether the top edge candidates changed.
  - Mirror the appended update block into `reports/{date}-{session}-overview.html` inside the `#updates-container` section, and update the HTML header's `Last Updated` badge.

### 6. Sync Changes to GitHub (`om-git-sync`)

Whenever this run creates or modifies any file under `reports/`, look up and follow the `om-git-sync` skill to commit the changes locally and push them to GitHub (`origin`).

### 7. Concise Chat Handoff

After writing both files and syncing to GitHub, reply concisely with:

- File paths created or updated (`.md` and `.html`)
- Git commit hash and push status
- 3 to 5 bullet highlights of the current session (market breadth, biggest movers/anomalies, and 3 to 5 candidates worth passing to `om_edge`)

## Gotchas

- **Perp vs. Spot metrics**: Never abort the scan if a spot symbol returns `null` or `metric_not_served` on OI or funding. Record `N/A` and continue.
- **Notional vs. Coin OI delta**: `open_interest_delta_pct` defaults to USD notional, which moves with price even when no contracts are opened. Always pass `quote: "COIN"` for `open_interest_delta_pct` so positioning changes are genuine.
- **Series metric rate limits**: `cvd` and `taker_buy_ratio` perform one series read per symbol. Keep `metric_screen` calls focused on the watchlist symbols rather than broad venue scans.
- **No silent overwrites**: Never erase earlier snapshots from the same session file. Always append timestamped update sections so intraday progression stays auditable.

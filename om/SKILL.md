---
name: om
description: OpenMarket market-overview and top-3 trading-edge workflow with dated Markdown/HTML session reports and incremental intraday updates. Use when initializing a trading workspace for om, running om_overview / om-overview, running om_edge / om-edge, scanning the OpenMarket Overview watchlist, or appending intraday updates to session reports.
---

# om: OpenMarket Master Workflow Router

Manage OpenMarket session workflows across **Init → Overview → Edge** with dated Markdown and self-contained HTML reports (`reports/{date}-{session}-{overview|edge}.{md,html}`).

> **Progressive Disclosure Rule**: Do NOT load every file in `references/`. Read **only** the guide matching the current request from the routing table below, plus `references/templates.md` when generating new session files.

## Core Invariants

1. **Session & Timezone (`Asia/Shanghai`, UTC+8)**:
   - `morning`: 05:00–11:59 | `afternoon`: 12:00–17:59 | `night`: 18:00–23:59 and 00:00–04:59 (for 00:00–04:59, use the previous calendar date's `night` session). Honor explicit user date/session overrides.
2. **Incremental Append Only (No Silent Overwrites)**: Never erase earlier snapshots or setups in the same session file. Always append a timestamped update section (`## 盘中更新 @ HH:MM (UTC+8)` / `## 盘中跟踪与变化 @ HH:MM (UTC+8)`) and mirror it into the HTML `#updates-container`.
3. **Dynamic Watchlist & Zero Fabricated Data**: Always fetch symbols dynamically via `watchlist_list` → `watchlist_get`. Every price, indicator, POC/VAH/VAL, and swing level must come directly from OpenMarket tool outputs in the current run.
4. **Perp vs. Spot & Coin-Denominated OI**: Never abort on spot symbols lacking derivatives metrics (record `N/A` and continue). Always pass `quote: "COIN"` for `open_interest_delta_pct` so price moves do not distort contract positioning.
5. **Methodology Constraints (Edge)**: Follow simplified SMC — use VAH/VAL/POC, swing ranges, OB, and EQH/EQL strictly as confluence add-ons; **never** base setups on FVG. Always verify R:R math (`Stop < Entry < Target` for Long; `Target < Entry < Stop` for Short).
6. **Repo Anchoring & Git Sync**: Read `watchlist`, `reports_dir`, and `git_sync` from the repo's `AGENTS.md` (`<!-- om:start -->` block). If missing, run `references/init.md` or default to `Overview` / `reports/`. When `git_sync: true`, commit and push report changes after writing.
7. **Rate-Limit Backoff (429) — hard gate**: OpenMarket MCP calls are weight-limited (e.g. 10 weight / 60s). A 429 is never retried blindly.
   - **Serial, not parallel**: issue OpenMarket MCP calls one at a time. A parallel batch that trips the limit turns one 429 into N of them, and each already-queued call burns another attempt. Never `Promise.all` / parallel-fire MCP calls.
   - **On any `rate_limited` / `statusCode: 429`, the very next action MUST be the wait — no other MCP call, no report writing, no re-issue of the batch.**
   - **Wait duration**: `details.retryAfterMs` (fallback `details.resetAt` − now, else 6000). Add slack — the window boundary is inclusive, so sleeping exactly `retryAfterMs` lands back on a 429: wait `retryAfterMs + 1000`.
     - Bash tool: `sleep <ceil(ms/1000)+1>` (e.g. `retryAfterMs: 6000` → `sleep 7`).
     - codemode script: `await new Promise(r => setTimeout(r, ms))`.
   - **Retry at most 3 times per call**, re-reading the fresh `retryAfterMs` each time. After 3 failures, stop: record the symbol/metric as `N/A（限流未取到）`, finish the report with available data, and tell the user which data points were rate-limited. Never spin.

## Routing Table

| User Intent / Command | Read This Reference First |
| --- | --- |
| Initialize a trading repo & write `AGENTS.md` nudge | `references/init.md` |
| Market overview scan or intraday overview refresh (`om_overview` / `om-overview`) | `references/overview.md` |
| Top-3 edge selection, deep MTF analysis, or intraday tracking (`om_edge` / `om-edge`) | `references/edge.md` |
| Markdown & self-contained HTML report templates | `references/templates.md` |

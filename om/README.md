# om

OpenMarket market-overview (`om_overview`) and top-3 trading-edge (`om_edge`) skill with dated Markdown/HTML session reports and incremental intraday updates.

## Prerequisites

- OpenMarket MCP tools available in your agent environment (`watchlist_list`, `watchlist_get`, `market_screen`, `metric_screen`, `metric_get`, `points`).
- An OpenMarket watchlist configured (default name: `Overview`).

## Install

```bash
ln -s /Users/laserx/Repo/skills/om ~/.claude/skills/om
# or:
ln -s /Users/laserx/Repo/skills/om ~/.agents/skills/om
```

## Quickstart

### 1. Initialize a Trading Workspace

Open your trading reports repository in a coding agent and prompt:

> 用 `om` 初始化当前仓库。

The agent runs `references/init.md` to:
1. Verify the target OpenMarket watchlist (default `Overview`).
2. Confirm `reports_dir` (default `reports/`) and `git_sync` (`true`/`false`).
3. Scaffold `reports/`.
4. Insert an idempotent managed nudge (`<!-- om:start --> ... <!-- om:end -->`) into `AGENTS.md`.

### 2. Daily Session Loop

Sessions follow Beijing time (`Asia/Shanghai`, UTC+8): `morning` (05:00–11:59), `afternoon` (12:00–17:59), and `night` (18:00–04:59, overnight grouped under the previous calendar date).

1. **Market Overview**: *"运行 `om_overview`" / "做一下当前时段的市场总览"*
   - Scans the watchlist across RSI, ATR%, CVD, taker buy ratio, coin-denominated OI delta, funding, and EMA alignment.
   - Creates or incrementally appends to `reports/{date}-{session}-overview.{md,html}`.
2. **Top-3 Trading Edge**: *"运行 `om_edge`" / "从刚做的 overview 里挑 3 个最有优势的标的做深度分析"*
   - Ranks top 3 setups across multi-timeframe structure, Volume Profile (`POC`/`VAH`/`VAL`), derivatives flow, and simplified SMC (no FVG).
   - Creates or incrementally appends intraday tracking to `reports/{date}-{session}-edge.{md,html}`.

## Structure

```text
om/
├── README.md
├── SKILL.md
└── references/
    ├── init.md             # Workspace bootstrap & AGENTS.md managed nudge
    ├── overview.md         # om_overview watchlist scan & incremental intraday append
    ├── edge.md             # om_edge top-3 filter, MTF technical analysis & intraday tracking
    └── templates.md        # Self-contained Markdown & HTML report templates
```

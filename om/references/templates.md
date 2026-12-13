# Templates for `om` Reports

## 1. Overview Markdown (`{date}-{session}-overview.md`)

```markdown
# OpenMarket Overview — {date} ({session})

- **Generated**: {date} {HH:MM} (UTC+8)
- **Last Updated**: {date} {HH:MM} (UTC+8)
- **Update Count**: 1
- **Watchlist**: {watchlist_name} ({count} symbols)

## 市场状态摘要 (Regime Summary)
- **宏观与主币**: ...
- **广度与资金温度**: 上涨 X / 下跌 Y · 平均资金费率 ...
- **跨资产备注**: ...

## 指标快照 (1H Primary)

| Symbol | Price | 24h% | RSI(14) | ATR% | CVD(4h) | Taker Buy | OI (USD) | OI Δ(4h, Coin) | Funding(8h) | Signals |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| BTCUSDT | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |

## Edge 候选池预览 (Top 3–5)
1. **SYMBOL** — <one-line anomaly / structure reason>
2. **SYMBOL** — ...
```

## 2. Edge Markdown (`{date}-{session}-edge.md`)

```markdown
# OpenMarket Top 3 Edge — {date} ({session})

- **Generated**: {date} {HH:MM} (UTC+8)
- **Last Updated**: {date} {HH:MM} (UTC+8)
- **Update Count**: 1
- **Source Overview**: `{date}-{session}-overview.md`

## Top 3 速览

| Rank | Symbol | Bias | Conviction | Entry Zone | Stop | T1 / T2 | R:R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| #1 | ... | ... | ... | ... | ... | ... | ... |

## #1 SYMBOL — <Long / Short / Conditional Breakout>

- **方向与评级**: ...
- **多空核心依据**: ...
- **结构形态**: ...
- **关键支撑与阻力**:
  - `R2`: ...
  - `R1`: ...
  - `Current / POC`: ...
  - `S1`: ...
  - `S2`: ...
- **交易机会与风控计划**:
  - **Entry**: ...
  - **Stop**: ...
  - **Targets & R:R**: ...
  - **Invalidation**: ...
```

## 3. Self-Contained HTML Shell (Overview & Edge)

Use a single-file, responsive dark-theme HTML layout with no external dependencies, preserving `#last-updated` and `#updates-container` for clean incremental appends:

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>OpenMarket {Mode} — {date} ({session})</title>
  <style>
    :root { --bg:#0d1117; --card:#161b22; --border:#30363d; --text:#e6edf3; --muted:#8b949e; --green:#3fb950; --red:#f85149; --amber:#d29922; --blue:#58a6ff; }
    body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif; background: var(--bg); color: var(--text); margin: 0; padding: 24px; line-height: 1.55; }
    .container { max-width: 1200px; margin: 0 auto; }
    header { display: flex; justify-content: space-between; align-items: baseline; flex-wrap: wrap; gap: 12px; border-bottom: 1px solid var(--border); padding-bottom: 12px; margin-bottom: 20px; }
    .badge { display: inline-block; padding: 2px 8px; border-radius: 999px; font-size: 12px; background: var(--card); border: 1px solid var(--border); color: var(--muted); }
    .card { background: var(--card); border: 1px solid var(--border); border-radius: 10px; padding: 16px 18px; margin-bottom: 16px; }
    table { width: 100%; border-collapse: collapse; font-size: 13px; overflow-x: auto; display: block; }
    th, td { padding: 8px 10px; border-bottom: 1px solid var(--border); text-align: right; white-space: nowrap; }
    th:first-child, td:first-child, th:last-child, td:last-child { text-align: left; }
    .up { color: var(--green); } .down { color: var(--red); } .warn { color: var(--amber); }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>OpenMarket {Mode} — {date} ({session})</h1>
      <span id="last-updated" class="badge">Last Updated: {date} {HH:MM} UTC+8 · Updates: 1</span>
    </header>
    <main>
      <!-- Initial baseline content cards / tables -->
    </main>
    <section id="updates-container">
      <!-- Subsequent intraday update cards are appended here -->
    </section>
  </div>
</body>
</html>
```

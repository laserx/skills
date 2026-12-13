# Agent Skills

Reusable skills for lightweight agentic coding workflows.

## Skills

| Skill | Path | Description |
| --- | --- | --- |
| `gh-backlog` | [`gh-backlog/`](./gh-backlog/SKILL.md) | GitHub Projects + Issues + Milestones + `docs/` project management workflow aligned with `backlog.md` (`Draft → ADR → Milestone → Task → Plan → PR → Close`). |
| `om-overview` | [`om-overview/`](./om-overview/SKILL.md) | Scan the OpenMarket `Overview` watchlist across RSI, ATR, CVD, OI delta, and funding into dated session Markdown/HTML reports. |
| `om-edge` | [`om-edge/`](./om-edge/SKILL.md) | Select the top 3 trading-edge symbols from the session overview and run deep multi-timeframe technical analysis into dated Markdown/HTML reports. |

## Quickstart: `gh-backlog`

### 1. Prerequisites

- **GitHub CLI (`gh`) v2.99.0+** (required for native `--parent`, `--blocked-by`, `--attach`, and `gh issue artifact`)
- Authenticated with the `project` scope:

```bash
gh --version
gh auth status
gh auth refresh -s project
```

### 2. Link the Skill to Your Coding Agent

Symlink `gh-backlog` into whichever skill directory your agent reads, for example:

```bash
# Claude Code (global)
ln -s /Users/laserx/Repo/skills/gh-backlog ~/.claude/skills/gh-backlog

# Agents / OpenCode / Codex (shared global skills dir)
ln -s /Users/laserx/Repo/skills/gh-backlog ~/.agents/skills/gh-backlog
```

### 3. Initialize a Target Repository

Open your target GitHub repository in your coding agent and prompt:

> 用 `gh-backlog` 初始化当前仓库。

The agent will read `gh-backlog/references/init.md` and walk through:
1. Checking `gh` version, auth scopes, and repo coordinates.
2. Binding or creating a GitHub Project (`project_number`).
3. Creating minimal labels (`size:S|M|L`, `priority:P0|P1|P2`, `hotfix`, `chore`).
4. Scaffolding `docs/drafts/`, `docs/decisions/`, and `docs/specs/` (leaving `docs/guides/` untouched).
5. Writing a short managed nudge block (`<!-- gh-backlog:start --> ... <!-- gh-backlog:end -->`) into `AGENTS.md` without overwriting existing content.

**One-time GitHub Projects UI setup** (after init):
- Enable **Built-in Workflows**: `Pull request linked / opened → In Review` and `Item closed / PR merged → Done`.
- Add a saved view with **Group by: Milestone**.

### 4. Test the Full Loop

1. **Draft**: *"把 `<某个想法>` 先写到 `docs/drafts/` 并调研一下现有代码。"*
2. **ADR (Checkpoint 1)**: *"方案差不多了，按 `gh-backlog` 整理成 ADR 等我确认。"*
3. **Milestone & Breakdown (Checkpoint 2)**: *"基于这个 ADR 创建 Milestone，并先给我看任务拆解预览表。"*
4. **Execute & PR (Checkpoint 3)**: *"认领 `#<num>`，先写实现 Plan 等我确认，确认后开分支实现并提 PR。"*
5. **Close Milestone**: *"这个 Milestone 的 Issue 都关了，做一下收尾审计并同步 `docs/specs/`。"*

## Structure (`gh-backlog`)

`gh-backlog` uses progressive disclosure: `SKILL.md` acts as a slim router and core invariant sheet, while phase details live in `references/` and are loaded on demand.

```text
gh-backlog/
├── SKILL.md
└── references/
    ├── init.md             # Repo bootstrap & AGENTS.md managed nudge
    ├── draft-adr.md        # Phase 0–1: docs/drafts/ & docs/decisions/
    ├── breakdown.md        # Phase 2–3: Milestones, Issues, Sub-issues & Dependencies
    ├── execution.md        # Phase 4: No-Issue-No-Code, Fresh Plan & PR delivery
    ├── milestone-close.md  # Phase 5: Exit Criteria audit, docs/specs/ sync & close
    ├── templates.md        # Markdown templates (Draft, ADR, Spec, Issue, Plan, PR)
    └── gh-commands.md      # Sandbox-safe gh v2.94+ & gh api command reference
```

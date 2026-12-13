# gh-backlog

GitHub-native project management skill aligned with `backlog.md` for human-agent collaboration: **Draft → ADR → Milestone → Task Breakdown → Plan → Code/PR → Milestone Close**.

## Prerequisites

- **GitHub CLI (`gh`) v2.99.0+** (verified on `v2.106.1`; required for native `--parent`, `--blocked-by`, `--attach`, and `gh issue artifact`)
- Authenticated with the `project` token scope:

```bash
gh --version
gh auth status
gh auth refresh -s project
```

## Install

```bash
ln -s /Users/laserx/Repo/skills/gh-backlog ~/.claude/skills/gh-backlog
# or:
ln -s /Users/laserx/Repo/skills/gh-backlog ~/.agents/skills/gh-backlog
```

## Quickstart

### 1. Initialize a Target Repository

Open your target GitHub repository in a coding agent and prompt:

> 用 `gh-backlog` 初始化当前仓库。

The agent runs `references/init.md` to:
1. Check `gh` version, auth scopes, and repo coordinates.
2. Bind or create a GitHub Project (`project_number`) and check `Status` options.
3. Seed minimal labels (`size:S|M|L`, `priority:P0|P1|P2`, `hotfix`, `chore`).
4. Scaffold `docs/drafts/`, `docs/decisions/`, and `docs/specs/` (leaving `docs/guides/` untouched).
5. Insert an idempotent managed nudge (`<!-- gh-backlog:start --> ... <!-- gh-backlog:end -->`) into `AGENTS.md`.

**One-time GitHub Projects UI setup**:
- Enable **Built-in Workflows**: `Pull request linked / opened → In Review` and `Item closed / PR merged → Done`.
- Create a saved view with **Group by: Milestone**.

### 2. Full Workflow Loop

1. **Draft**: *"把 `<某个想法>` 先写到 `docs/drafts/` 并调研一下现有代码。"*
2. **ADR (Checkpoint 1)**: *"方案差不多了，按 `gh-backlog` 整理成 ADR 等我确认。"*
3. **Milestone & Breakdown (Checkpoint 2)**: *"基于这个 ADR 创建 Milestone，并先给我看任务拆解预览表。"*
   - On approval, batch-creates Issues with `--parent` / `--blocked-by`, attaches a single self-contained ADR Review Snapshot Artifact on the hub Issue, and links it from the Milestone description and sibling Issues.
4. **Execute & PR (Checkpoint 3)**: *"认领 `#<num>`，先写实现 Plan Artifact 等我确认，确认后开分支实现并提 PR。"*
   - Enforces **No Issue, No Code** and tiered Plan review (`size:M/L` wait for approval; clear single-scope `size:S` may proceed to PR).
5. **Close Milestone**: *"这个 Milestone 的 Issue 都关了，做一下收尾审计并同步 `docs/specs/`。"*

## Structure

```text
gh-backlog/
├── README.md
├── SKILL.md
└── references/
    ├── init.md             # Repo bootstrap & AGENTS.md managed nudge
    ├── draft-adr.md        # Phase 0–1: docs/drafts/ & docs/decisions/
    ├── breakdown.md        # Phase 2–3: Milestones, Issues, Sub-issues, Dependencies & Hub Snapshot
    ├── execution.md        # Phase 4: No-Issue-No-Code, Fresh Plan Artifact & PR delivery
    ├── milestone-close.md  # Phase 5: Exit Criteria audit, docs/specs/ sync, Hub Snapshot & close
    ├── templates.md        # Templates (Draft, ADR, Spec, Issue, Plan, Snapshot, PR, Durable Refs)
    └── gh-commands.md      # Sandbox-safe gh CLI / API commands & verified v2.106.1 gotchas
```

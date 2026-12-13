# Agent Skills

Reusable, progressive-disclosure skills for lightweight agentic workflows.

## Skills Index

| Skill | Guide | Entrypoint | Summary |
| --- | --- | --- | --- |
| `gh-backlog` | [README](./gh-backlog/README.md) | [SKILL.md](./gh-backlog/SKILL.md) | GitHub Projects + Issues + Milestones + `docs/` workflow aligned with `backlog.md` (`Draft → ADR → Milestone → Task → Plan → PR → Close`). |
| `om` | [README](./om/README.md) | [SKILL.md](./om/SKILL.md) | OpenMarket market-overview (`om_overview`) and top-3 trading-edge (`om_edge`) workflow with dated Markdown/HTML session reports. |

## Linking a Skill

Symlink any skill directory into the path your coding agent reads:

```bash
# Claude Code (global)
ln -s /Users/laserx/Repo/skills/<skill> ~/.claude/skills/<skill>

# Shared agents dir (OpenCode / Codex / etc.)
ln -s /Users/laserx/Repo/skills/<skill> ~/.agents/skills/<skill>
```

## Shared Architecture

Every skill in this repo follows the same lightweight pattern:
- **Slim `SKILL.md` router**: Holds only core invariants and a phase/mode routing table to keep base context minimal.
- **On-demand `references/`**: Detailed steps, templates, and CLI gotchas are loaded only when needed.
- **`init.md` + `AGENTS.md` nudge**: Each skill includes an initialization guide that writes a short, idempotent managed block (`<!-- <skill>:start --> ... <!-- <skill>:end -->`) into a target repository's `AGENTS.md`.

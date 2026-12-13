---
name: gh-backlog
description: GitHub Projects + Issues + Milestones + docs/ project management workflow aligned with backlog.md for human-agent collaboration. Use when initializing a repo for gh-backlog, or managing drafts, ADRs, specs, milestones, task breakdown, issue execution, PR delivery, and milestone closeout via gh CLI.
---

# gh-backlog: Master Workflow Router

Manage software work across **Init → Draft → ADR → Milestone → Breakdown → Execution/PR → Milestone Close** using local Markdown in `docs/` for knowledge and **GitHub Milestones + Issues + Projects (v2)** via `gh` CLI for execution.

> **Progressive Disclosure Rule**: Do NOT load every file in `references/`. Read **only** the phase guide matching the current task from the routing table below, plus `references/templates.md` or `references/gh-commands.md` when drafting files or running `gh` commands.

## Core Invariants

1. **No Issue, No Code**: Every agent code change MUST map to a GitHub Issue and be delivered via a PR containing `Closes #<number>`. Even ad-hoc small fixes require creating an Issue first.
2. **1 Task = 1 Context Window = 1 Branch = 1 PR**: Keep each Issue atomic, verifiable, and reviewable in a single diff. Use native Sub-issues (`--parent`) and unidirectional dependencies (`--blocked-by`, foundations before features, never referencing future tasks).
3. **Search-First**: Before creating any Draft, ADR, Milestone, or Issue, search existing `docs/` files and open/recent GitHub Issues to avoid duplicates.
4. **Body Is Spec, Artifacts Hold Plans, Comments Are Log**: Keep Issue bodies structured (`Goal`, `Acceptance Criteria`, `Refs`). Attach task-scoped `Implementation Plan` (`--type plan`), research/RCA, and interactive HTML mockups via `gh issue artifact`. Use `gh issue comment` for concise progress logs, blockers, and Q&A — never overwrite the body's Acceptance Criteria to log progress.
5. **Fresh-Codebase Plan**: When claiming a task, always inspect the current codebase (and any existing `gh issue artifact list <num>`) before writing the `Implementation Plan`. Never blindly copy implementation assumptions written earlier in an Issue or ADR.
6. **Strict `docs/` Boundaries**:
   - `docs/drafts/` — All unscheduled ideas, RFCs, research notes, and rough task thoughts. Nothing enters GitHub Issues until scoped for a Milestone (or an explicit hotfix).
   - `docs/decisions/` — Append-only Architectural Decision Records (`ADR-NNN-<slug>.md`). Supersede rather than rewrite history.
   - `docs/specs/` — Living technical specifications & contracts shared by humans and agents.
   - Never create or modify `docs/guides/` under this workflow (human-facing guides are out of scope).
7. **Sandbox-Safe CLI Usage**: Always pass multi-line bodies (Issues, Artifacts, Comments, Milestones, PRs) via `--body-file` (writing to `/tmp/*.md` first) rather than inline `\n` escapes or complex nested shell quotes. Use `--attach` for uploading images or videos.
8. **Durable Document References**: A document's identity is its number and content, never a commit SHA. Use a self-contained Artifact snapshot for human review, local relative paths for agent file reads, and `blob/main/<path>` only for live navigation once verified on the remote (see `references/gh-commands.md`). Never label a branch link a snapshot or link an unpushed SHA.

## Phase Routing Table

| User Intent / Stage | Read This Reference First | Human Review Checkpoint |
| --- | --- | --- |
| Initialize a repo & write `AGENTS.md` nudge | `references/init.md` | Confirm Project & labels |
| Capture rough idea / RFC / lock ADR | `references/draft-adr.md` | **CP1**: Approve ADR before `Accepted` |
| Create Milestone & decompose into Issues | `references/breakdown.md` | **CP2**: Approve breakdown preview table before batch-creating Issues |
| Claim Issue, write Plan, code & open PR | `references/execution.md` | **CP3**: Approve Plan before coding (default/M/L; `size:S` may proceed to PR) |
| Audit 100% Milestone, sync specs & close | `references/milestone-close.md` | Confirm Exit Criteria & close |
| Markdown file/artifact/comment templates | `references/templates.md` | — |
| Exact `gh` v2.99+ & `gh api` commands | `references/gh-commands.md` | — |

## Quick Preflight

Before any GitHub mutation, confirm:
- Repo config (`owner`, `repo`, `project_number`, status names) is anchored in `AGENTS.md` (`<!-- gh-backlog:start -->` block). If missing, run `references/init.md` or discover once via `gh repo view` / `gh project list`.
- `gh` is **v2.99.0+** (supports `--parent`, `--blocked-by`, `--attach`, and `gh issue artifact`) and has the `project` token scope (`gh auth status`; if missing, instruct the user to run `gh auth refresh -s project`).

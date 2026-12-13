# Phase 2 & 3: Milestone & Task Breakdown

Read `references/templates.md` and `references/gh-commands.md` for exact templates and `gh` / `gh api` syntax.

## Phase 2: Create Milestone

1. **Search-First**: List existing open milestones via `gh api repos/{owner}/{repo}/milestones` to avoid duplicates.
2. **Create Milestone**:
   - Write the Milestone description to `/tmp/milestone-desc.md` with:
     - `ADR: docs/decisions/ADR-NNN-<slug>.md` (and relevant `docs/specs/...` links)
     - Verifiable **Exit Criteria** (`- [ ] ...`)
   - Create via `gh api repos/{owner}/{repo}/milestones -f title="..." -f state="open" -F description=@/tmp/milestone-desc.md`.
3. **Granularity**: A focused ADR maps 1:1 to a Milestone; a large ADR splits into sequential Milestones (`M1: ...`, `M2: ...`), each delivering an independently verifiable state.

## Phase 3: Decompose into Issues — Checkpoint 2

1. **Gather Inputs**: Read the linked ADR (`Scope & Non-Goals`), relevant `docs/specs/`, and the Milestone's Exit Criteria. Also check existing open Issues in the Milestone (`gh issue list --milestone "<title>"`).
2. **Task Design Rules**:
   - **Atomic**: 1 Task = 1 Context Window = 1 Branch = 1 PR.
   - **Dependency Order**: Foundations before features. Every dependency must point to an earlier task (`id < current id`) — never create circular dependencies or reference future tasks.
   - **Outcome-Oriented ACs**: Every Acceptance Criterion must be objective, testable, and single-line (`- [ ] ...`).
   - **No Premature Implementation Plans**: At creation time, fill only `Goal`, `Acceptance Criteria`, and `Refs`. Leave `Implementation Plan` for Phase 4 when the task is actually claimed.
3. **Checkpoint 2 (Human Review — Mandatory)**:
   - Before calling `gh issue create`, present a compact preview table to the user:
     | Order | Title | Parent | Blocked By | Size | Core AC Summary |
   - **WAIT** for user approval or adjustments.
4. **Batch Create, Publish Review Snapshot & Wire Board**:
   - Create foundational/parent Issues first so their Issue numbers exist for `--parent` and `--blocked-by` (capture each number from the printed URL via `grep -oE '[0-9]+$'`).
   - **Publish Single ADR Review Snapshot**:
     - Choose the Milestone's **hub Issue** (the top-level Parent/Tracking Issue, or the first created Issue if flat).
     - Attach **one** self-contained snapshot of the accepted ADR to the hub Issue using `references/templates.md` §7 (`gh issue artifact create <hub> --type generic --name "ADR-NNN Review Snapshot" --body-file /tmp/adr-snapshot.md`).
     - Do **not** fan duplicate snapshot copies out to every sibling Issue. Instead, wire the hub Artifact URL (`/issues/<hub>/artifacts/<m>`) into the **Milestone description** (via `gh api -X PATCH`) and into every sibling Issue's `## Refs`.
     - Include a `blob/main/<path>` live link only if the ADR is already verified on `origin/main`; otherwise use the local relative path + Artifact URL only.
   - Pass each Issue body via `--body-file /tmp/issue-<n>.md`.
   - Bind `--milestone "<title>"` and labels (`size:S|M|L`, `priority:P0|P1|P2`).
   - Add each Issue to the GitHub Project via `gh project item-add`:
     - No open blockers → set `Status` to `Ready`
     - Has open blockers → keep `Status` in `Backlog`
   - Report created Issue numbers, titles, hub Artifact URL, and links back to the user.

# Phase 0 & 1: Draft & ADR (`docs/drafts/` → `docs/decisions/`)

## Phase 0: Draft (`docs/drafts/`)

Use for rough ideas, RFCs, technical exploration, or unscheduled task thoughts.

1. **Search-First**: Check `docs/drafts/`, `docs/decisions/`, `docs/specs/`, and open GitHub Issues (`gh issue list --state open`) to avoid duplicating an existing thread.
2. **Create or Update Draft**: Write `docs/drafts/<slug>.md` using the Draft template in `references/templates.md`.
3. **Codebase Exploration**: Inspect relevant files, tests, and constraints; capture concrete findings, options, trade-offs, and open questions in the draft.
4. **Keep GitHub Clean**: Do **not** create GitHub Issues, Milestones, or Projects Draft Issues during Phase 0.

## Phase 1: ADR (`docs/decisions/ADR-NNN-<slug>.md`) — Checkpoint 1

Use when an architectural, design, or scope decision is ready to be locked in.

1. **Assign Sequence Number**: Inspect `docs/decisions/` to find the next zero-padded number (`ADR-001`, `ADR-002`, ...).
2. **Draft ADR**: Create `docs/decisions/ADR-NNN-<slug>.md` using the ADR template in `references/templates.md`:
   - Start with `status: Proposed`.
   - Explicitly list **Scope & Non-Goals** so downstream agents do not gold-plate or drift.
   - Outline **Planned Milestones** (1:1 for focused ADRs, or `M1`/`M2` phases for larger efforts).
   - If replacing an older decision, record `supersedes: [ADR-XXX]` and mark the old ADR `Superseded` rather than rewriting its history.
3. **Checkpoint 1 (Human Review)**:
   - Present a concise summary of the Context, Decision, Non-Goals, and Planned Milestones.
   - **WAIT** for user approval before changing `status: Proposed` → `status: Accepted` and moving to Phase 2 (`references/breakdown.md`).
4. **Draft Cleanup**: Once the ADR is accepted, note the ADR link in the source `docs/drafts/<slug>.md` (or remove the draft if fully absorbed).

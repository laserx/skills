# Templates for gh-backlog

## 1. Draft (`docs/drafts/<slug>.md`)

```markdown
---
status: draft
created: YYYY-MM-DD
related_specs: []
---

# <Topic Title>

## Problem / Motivation
<!-- What problem are we exploring and why now? -->

## Codebase Findings
<!-- Relevant files, constraints, existing patterns -->

## Options & Trade-offs
1. **Option A**: ...
2. **Option B**: ...

## Open Questions
- [ ] ...
```

## 2. ADR (`docs/decisions/ADR-NNN-<slug>.md`)

```markdown
---
id: ADR-NNN
status: Proposed # Proposed | Accepted | Implemented | Superseded
date: YYYY-MM-DD
supersedes: []
specs: []
---

# ADR-NNN: <Decision Title>

## Context
<!-- Technical and product forces driving this decision -->

## Decision
<!-- Concrete architectural choice and rationale -->

## Scope & Non-Goals
- **In Scope**: ...
- **Non-Goals**: ...

## Consequences
- **Positive**: ...
- **Trade-offs / Risks**: ...

## Planned Milestones
- `M1: <Milestone Title>` — <Exit criteria summary>
```

## 3. Living Spec (`docs/specs/<domain>.md`)

```markdown
---
status: active
updated: YYYY-MM-DD
adrs: [ADR-NNN]
---

# <Domain / Subsystem> Specification

## Overview
<!-- Purpose and boundaries -->

## Contracts & Interfaces
<!-- Data schemas, APIs, invariants, state machines -->

## Edge Cases & Failure Modes
<!-- Explicit error handling and guarantees -->
```

## 4. Milestone Description

```markdown
ADR: `docs/decisions/ADR-NNN-<slug>.md`
Specs: `docs/specs/<domain>.md`

### Exit Criteria
- [ ] <Verifiable milestone outcome 1>
- [ ] <Verifiable milestone outcome 2>
```

## 5. GitHub Issue Body

```markdown
## Goal
<1–3 sentences describing the concrete outcome of this single task.>

## Acceptance Criteria
- [ ] <Objective, testable outcome 1>
- [ ] <Objective, testable outcome 2>
- [ ] Relevant tests / checks pass

## Refs
- Local path (for agents): `docs/decisions/ADR-NNN-<slug>.md`
- Review snapshot: [ADR-NNN Review Snapshot](https://github.com/<owner>/<repo>/issues/<hub_issue>/artifacts/<artifact_id>)
- Live version (include only after pushed to `main`): [`docs/decisions/ADR-NNN-<slug>.md`](https://github.com/<owner>/<repo>/blob/main/docs/decisions/ADR-NNN-<slug>.md)
```

## 6. Implementation Plan Artifact (Attached via `gh issue artifact create --type plan`)

> Pure task-scoped plan (does not need a repo file path or `sha256` provenance header).

```markdown
### Implementation Plan

**Affected Files**
- `path/to/file_a` — <what changes>
- `path/to/file_b` — <what changes>

**Steps**
1. ...
2. ...

**Verification**
- `<test or check command>`

**Risks / Questions**
- None (or list specific questions for human review before coding)
```

## 7. Document Snapshot Artifact (ADR / Spec Review Snapshot)

Attach via `gh issue artifact create <hub_issue> --type generic --name "ADR-NNN Review Snapshot" --body-file /tmp/adr-snapshot.md`.

```markdown
> **Review snapshot** · <YYYY-MM-DD> · `<path/in/repo.md>`
> content sha256: `<first 16 hex chars>` · provenance commit: `<short-sha or uncommitted>` (informational; snapshot survives history rewrites)
> current version: [<path/in/repo.md>](https://github.com/<owner>/<repo>/blob/main/<path/in/repo.md>) *(omit line if not yet pushed to `main`)*

<Full self-contained Markdown content of the document>
```

Rules:
- The snapshot must be **self-contained** — a human reviewer needs no external link to read it.
- Keep **one** snapshot per document on the Milestone's hub Issue; link sibling Issues to that Artifact URL rather than duplicating copies.
- Record the commit only as plain text — never as the document's identity and never as the sole link.

## 8. Pull Request Body

```markdown
Closes #<issue_number>

## Summary
- <Concise summary of what changed and why>

## Acceptance Criteria Check
- [x] <AC 1>
- [x] <AC 2>

## Verification
- `<command run>` — passed
```

## 9. Durable References (Issue `Refs` & Milestone Descriptions)

| Need | Anchor |
| --- | --- |
| "What does the doc say right now?" | `blob/main/<path>` link (only after verified on remote) |
| "What did I review on `<date>`?" | The self-contained Artifact snapshot (`/issues/<hub>/artifacts/<m>`) |
| "Where does the local agent read it?" | Relative repo path (`docs/decisions/ADR-NNN-<slug>.md`) |
| "Which commit produced this?" | Plain text commit + content `sha256` |

Never label a `blob/main` branch link as a snapshot. Never use a commit SHA as a document identity — resets, rebases, and force-pushes make it unreachable.

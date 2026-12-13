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
- ADR: `docs/decisions/ADR-NNN-<slug>.md`
- Spec: `docs/specs/<domain>.md`
```

## 6. Implementation Plan Artifact (Attached via `gh issue artifact create --type plan`)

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

## 7. Pull Request Body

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

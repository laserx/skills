# Phase 4: Task Execution (Plan → Code → PR)

Read `references/templates.md` and `references/gh-commands.md` for comment/PR templates and exact `gh` commands.

## Step 1: Enforce "No Issue, No Code"

- Never edit repository code without a GitHub Issue.
- If the user requests an ad-hoc fix or small change with no Issue yet:
  1. Search open Issues first (`gh issue list --state open`).
  2. Create a concise Issue via `gh issue create --body-file ...` (attach to the active Milestone or label `hotfix`/`chore`) and add it to the Project board before touching code.

## Step 2: Claim & Verify Readiness

1. Fetch full Issue context and any existing Issue Artifacts:
   ```bash
   gh issue view <num> --json number,title,state,body,comments,labels,milestone,parent,subIssues,blockedBy
   gh issue artifact list <num>
   ```
2. Check `blockedBy`: if any blocking Issue is still `OPEN`, **stop and inform the user** rather than working around an unfinished dependency.
3. Move the Project card to `In Progress`:
   ```bash
   gh project item-edit <project_number> --owner <owner> --url <issue_url> --field "Status" --value "In Progress"
   ```

## Step 3: Fresh-Codebase Plan — Checkpoint 3

1. **Re-research the Current Codebase**: Inspect the actual files, tests, conventions, and recent commits right now. Do **not** blindly rely on implementation guesses made when the Issue or ADR was originally drafted.
2. **Attach Implementation Plan as an Issue Artifact**: Write the plan to `/tmp/plan.md` (Affected Files, Steps, Verification commands, Risks/Questions) and attach it via `gh issue artifact` (use `gh issue artifact edit` if updating an existing Plan artifact; fall back to `gh issue comment` only if the host does not support Issue Artifacts):
   ```bash
   gh issue artifact create <num> --type plan --name "Implementation Plan" --body-file /tmp/plan.md
   ```
   - Attach additional task-scoped research, root cause analyses, or interactive HTML mockups/diagrams the same way (`gh issue artifact create <num> rca.md mockup.html`).
3. **Tiered Checkpoint 3**:
   - **Default (`size:M`, `size:L`, unlabeled, architectural, or multi-module changes)**: **STOP and wait for user approval** on the Plan before modifying any code.
   - **Small, Unambiguous Tasks (`size:S` with crystal-clear single-scope AC, or explicit user go-ahead)**: After attaching the concise Plan artifact, proceed directly to Step 4 so human review happens once on the PR.

## Step 4: Implement & Log Progress

1. Create a dedicated branch from the default branch (e.g., `issue-<num>-<slug>`).
2. Implement strictly within the Issue's Acceptance Criteria and parent ADR's `Non-Goals`.
3. Log short progress notes, scope questions, or blockers via `gh issue comment <num> --body-file /tmp/note.md` (use `--attach './file.png#alt'` when sharing screenshots or recordings). Never overwrite the Issue body's Acceptance Criteria to record progress notes.
4. Run all relevant tests, linters, and build checks to verify every AC item.

## Step 5: Deliver PR

1. Push the branch and open a PR using `--body-file /tmp/pr-body.md` containing `Closes #<num>`, a concise summary, AC verification checklist, and exact verification commands run (add `--attach` for UI screenshots or demo videos if applicable):
   ```bash
   gh pr create --title "<type>: <concise title>" --body-file /tmp/pr-body.md
   ```
2. Let GitHub Projects Built-in Workflows move the card (`PR opened → In Review`, `PR merged → Done`). If Built-in Workflows are disabled, move `Status` to `In Review` manually with `gh project item-edit`.
3. If review reveals the output is off-track, refine the Issue's AC/Plan artifact or address review comments on the same PR rather than opening duplicate Issues.

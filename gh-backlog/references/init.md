# Phase: Init (`gh-backlog` Repo Bootstrap & Nudge Setup)

Use when initializing a repository for `gh-backlog` or updating its managed `AGENTS.md` nudge block.

## Step 1: Preflight Checks

1. Verify CLI version and auth:
   ```bash
   gh --version          # Must be >= 2.99.0 (sub-issues, dependencies, --attach, issue artifacts)
   gh auth status        # Must include 'project' scope
   ```
   If `project` scope is missing, stop and ask the user to run:
   ```bash
   gh auth refresh -s project
   ```
2. Detect repository coordinates:
   ```bash
   gh repo view --json nameWithOwner,defaultBranchRef
   ```

## Step 2: Anchor GitHub Project

1. List existing projects for the owner:
   ```bash
   gh project list --owner <owner> --format json
   ```
2. Ask the user whether to bind an existing Project (`project_number`) or create a new one:
   ```bash
   gh project create --owner <owner> --title "<Repo Name> Backlog"
   ```
3. Inspect and confirm the Project's `Status` options via `gh project field-list <project_number> --owner <owner> --format json` (recommended minimal set: `Backlog`, `Ready`, `In Progress`, `In Review`, `Done`). If `Status` options need to be added or renamed, follow the `updateProjectV2Field` GraphQL mutation notes in `references/gh-commands.md` (all three fields `name`/`color`/`description` are required, and existing `id`s must be preserved to avoid wiping item values).
4. Remind the user of two one-time UI settings in GitHub Projects (cannot be set via `gh` CLI):
   - Enable **Built-in Workflows**: `Pull request linked / opened → In Review` and `Item closed / PR merged → Done`.
   - Create a saved view with **Group by: Milestone** to track phase progress.

## Step 3: Seed Minimal Labels (Idempotent)

Create standard labels only after user confirmation (safe to re-run with `--force`):

```bash
gh label create "size:S" --color "c2e0c6" --description "Small, single-scope task" --force
gh label create "size:M" --color "fef2c0" --description "Standard task requiring Plan approval" --force
gh label create "size:L" --color "f9d0c4" --description "Large task (consider splitting into sub-issues)" --force
gh label create "priority:P0" --color "b60205" --description "Critical / blocker" --force
gh label create "priority:P1" --color "d93f0b" --description "High priority" --force
gh label create "priority:P2" --color "fbca04" --description "Normal priority" --force
gh label create "hotfix" --color "e11d21" --description "Urgent ad-hoc bug fix" --force
gh label create "chore" --color "ededed" --description "Maintenance or tooling change" --force
```

## Step 4: Scaffold `docs/` Directories

Ensure these directories exist (create `.gitkeep` only if empty; never create or touch `docs/guides/`):
- `docs/drafts/`
- `docs/decisions/`
- `docs/specs/`

## Step 5: Write Managed Nudge into `AGENTS.md`

Insert or update the managed block below in `AGENTS.md` **without altering any existing user content**.
- If `<!-- gh-backlog:start -->` ... `<!-- gh-backlog:end -->` already exists, replace only the content between the markers.
- If `CLAUDE.md` already exists as a separate regular file (not a symlink to `AGENTS.md`), either sync the same managed block into `CLAUDE.md` or add a one-line pointer to `AGENTS.md` — preserve existing content in all cases.

### Managed Nudge Block Template

```markdown
<!-- gh-backlog:start -->
## Workflow: gh-backlog

- **Repo**: `<owner>/<repo>` | **Project**: `#<project_number>` (owner: `<owner>`)
- **Statuses**: `Backlog` → `Ready` → `In Progress` → `In Review` → `Done`
- **Docs**: `docs/drafts/` (ideas/RFCs) · `docs/decisions/` (ADRs) · `docs/specs/` (living specs)
- **Hard Rule**: **No Issue, No Code.** Every agent code change requires an existing GitHub Issue and a PR with `Closes #<num>`.
- **When to Load Skill**: Only when creating/updating drafts, ADRs, milestones, issues, plans, or PRs — load the `gh-backlog` skill and read the matching phase guide. Do NOT load `gh-backlog` for unrelated read-only questions.
<!-- gh-backlog:end -->
```

# gh CLI & API Command Reference (gh v2.99.0+)

> **Sandbox Safety**: Always write multi-line Markdown bodies to `/tmp/*.md` and pass `--body-file` (or `-F description=@/tmp/...` for `gh api`). Avoid inline `\n` escapes or deeply nested shell quotes.

## Preflight & Repo Discovery

```bash
# Check gh version (require >= 2.99.0 for --parent, --blocked-by, --attach, and gh issue artifact)
gh --version

# Verify auth & project scope
gh auth status
# If project scope is missing:
gh auth refresh -s project

# Inspect current repo owner/name and available Projects
gh repo view --json nameWithOwner,defaultBranchRef
gh project list --owner <owner> --format json
```

## Milestones (via `gh api`)

`gh` has no top-level `gh milestone` subcommand; use `gh api` with `{owner}/{repo}` placeholders.

```bash
# List open milestones
gh api repos/{owner}/{repo}/milestones --jq '.[] | {number, title, open_issues, closed_issues, due_on, description}'

# Create a milestone (body from file for sandbox safety)
gh api repos/{owner}/{repo}/milestones \
  -f title="M1: Core Pipeline" \
  -f state="open" \
  -F description=@/tmp/milestone-desc.md

# Close a milestone (replace <milestone_number> with numeric ID)
gh api -X PATCH repos/{owner}/{repo}/milestones/<milestone_number> -f state=closed
```

## Issues, Sub-issues & Dependencies (gh v2.94.0+)

```bash
# Search-first: check open issues before creating
gh issue list --state open --json number,title,milestone,labels

# Create an Issue bound to a Milestone
gh issue create \
  --title "Implement state store schema" \
  --milestone "M1: Core Pipeline" \
  --label "size:M,priority:P1" \
  --body-file /tmp/issue-body.md

# Create a Sub-issue with blocking dependency
gh issue create \
  --title "Add WAL migration test" \
  --milestone "M1: Core Pipeline" \
  --parent 10 \
  --blocked-by 11 \
  --label "size:S" \
  --body-file /tmp/subissue-body.md

# Link existing sub-issues or dependencies
gh issue edit 10 --add-sub-issue 11,12
gh issue edit 12 --add-blocked-by 11

# List open Issues in a Milestone (machine-readable)
gh issue list \
  --milestone "M1: Core Pipeline" \
  --state open \
  --json number,title,labels,parent,subIssues,blockedBy

# Inspect full Issue context before claiming
gh issue view 11 \
  --json number,title,state,body,comments,labels,milestone,parent,subIssues,blockedBy

# Log short progress notes or blockers (with optional image/video --attach)
gh issue comment 11 --body-file /tmp/note.md --attach './evidence.png#Test output'
```

## Issue Artifacts (`gh issue artifact`)

Artifacts are **Markdown documents, HTML documents, and links** attached directly to an Issue.

| Source | Becomes | Type |
| --- | --- | --- |
| `.md` / any text file | Markdown document, rendered by GitHub | `generic` |
| `.html` / `.htm` | HTML document (may be interactive) | `embedded_html` |
| URL or `.url` | link | link |

- `--type` sets only a **label**: `plan` currently behaves the same as `generic`.
- Type never changes on `edit`; `edit` replaces content or renames.
- `--json bodyHtml` returns GitHub-rendered HTML; `versions` holds edit history; each artifact has a durable URL `/issues/<n>/artifacts/<m>`.
- **Name rules** (verified):
  - Allowed characters: letters (CJK counts as letters), digits, spaces, periods, hyphens, underscores.
  - **Start & end rule**: must start and end with a letter or digit (e.g., ending with `）` fails validation).
  - Special handling: ASCII parentheses `()` are stripped (`plan (1).md` → `plan 1.md`); `#` is the `file#Name` path/name separator, not an illegal character.

```bash
# Attach an Implementation Plan artifact
gh issue artifact create 11 --type plan --name "Implementation Plan" --body-file /tmp/plan.md

# Attach a self-contained ADR/Spec review snapshot (one per document, on the hub Issue)
gh issue artifact create 10 --type generic --name "ADR-001 Review Snapshot" --body-file /tmp/adr-snapshot.md

# Attach research Markdown and an interactive HTML mockup
gh issue artifact create 11 'rca.md#Root Cause Analysis' mockup.html

# Attach a Markdown artifact with inline media
gh issue artifact create 11 --type generic --name "UI Audit" --body-file /tmp/audit.md --attach './before.png#Before'

# List, view, open in browser, edit (preserves versions history), download, or delete
# IMPORTANT: view / edit / download / delete accept ONLY <artifact-number> or <artifact-url> (NOT the artifact name)
gh issue artifact list 11
gh issue artifact view 11 <artifact-number | artifact-url>
gh issue artifact view 11 <artifact-number> --web
gh issue artifact edit 11 <artifact-number | artifact-url> --body-file /tmp/plan-v2.md
gh issue artifact download 11 <artifact-number | artifact-url> --output /tmp/rt.md
gh issue artifact delete 11 <artifact-number | artifact-url> --yes

# Optional integrity check when mirroring a repo file
shasum -a 256 /tmp/rt.md docs/decisions/ADR-001-x.md
```

## Remote Push Verification (Before Citing `blob/main` or Commit SHAs)

```bash
# Verify HEAD is actually pushed to origin's default branch (works for main, master, etc.)
test "$(git rev-parse HEAD)" = "$(git ls-remote origin HEAD | awk '{print $1}')"
```

## GitHub Projects (v2)

```bash
# Never assume project_number is 1 — discover the actual number first (e.g. #2)
gh project list --owner <owner> --format json

# Create a Project (during init if none exists)
gh project create --owner <owner> --title "<Repo Name> Backlog"

# Inspect fields (including Status fieldId and existing singleSelectOptions)
gh project field-list <project_number> --owner <owner> --format json

# Add an Issue to a Project board (use `|| true` in case auto-add workflow already added it)
gh project item-add <project_number> \
  --owner <owner> \
  --url https://github.com/<owner>/<repo>/issues/11 || true

# Move Issue Status on the board (by readable field & option name)
gh project item-edit <project_number> \
  --owner <owner> \
  --url https://github.com/<owner>/<repo>/issues/11 \
  --field "Status" \
  --value "In Progress"

# List Project items (useful for checking Ready queue)
gh project item-list <project_number> --owner <owner> --format json
```

> Note: `gh project item-edit` updates board state via API, but an already-open Projects web tab may need a manual refresh to show Status column changes.

## Pull Requests & Media Attachments (`--attach`)

```bash
# Open PR linked to Issue (optional --attach rewrites local paths like ![after](./after.png))
gh pr create \
  --title "feat: implement state store schema" \
  --body-file /tmp/pr-body.md \
  --attach './after.png#Updated UI'
```

## Known CLI Gotchas (verified on gh v2.106.1)

- `gh issue create` has **no** `--json` flag — capture the new Issue number from the printed URL:
  `gh issue create ... | grep -oE '[0-9]+$'`
- `gh issue list --json blockedBy` returns `{nodes: [...], totalCount: N}`, **not** a bare array:
  `--jq '.[] | .blockedBy.nodes | map(.number)'`
- `gh issue artifact view|edit|download|delete` accept **only** numeric artifact IDs or artifact URLs, never artifact names; `delete` additionally requires `--yes` in non-interactive shells.
- `gh issue artifact list` and `create` have different tab-separated output layouts (no headers):
  - `list`: `<number>\t<name>\t<type>\t<created>` → number is `$1` (`awk -F'\t' '{print $1}'`)
  - `create`: `created\t<number>\t<name>\t<path>` → number is `$2` (`gh issue artifact create ... | awk -F'\t' '{print $2}'`)
- `gh project create`'s `-t/--template` is **Go output templating**, not a project template.
- Modifying Project `Status` options requires GraphQL `updateProjectV2Field(input: {fieldId, singleSelectOptions: [...]})`:
  - Fetch `fieldId` and existing option IDs first via `gh project field-list <n> --owner <o> --format json`.
  - Every `ProjectV2SingleSelectFieldOptionInput` requires **all three non-null fields**: `name`, `color` (`GRAY`, `BLUE`, `GREEN`, `YELLOW`, `ORANGE`, `RED`, `PINK`, `PURPLE`), and `description` (may be `""`).
  - Passing an existing `id` renames/updates in place; omitting `id` deletes & recreates the option (clearing existing item values); omitting an existing option deletes it.
- `gh project item-edit <n> --owner <o> --url <issue-url> --field Status --value Ready` works directly with `--url`; no GraphQL node ID is needed.

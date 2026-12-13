# Phase 5: Milestone Close & Spec Sync

Use when all Issues in a Milestone are closed (100% complete) or the user asks to wrap up a Milestone.

## Step 1: Audit Milestone Completion

1. Check for any remaining open Issues in the Milestone:
   ```bash
   gh issue list --milestone "<title>" --state open --json number,title
   ```
   If open Issues remain, list them and ask whether to finish, move to the next Milestone, or close as won't-do.
2. Fetch Milestone metadata (Exit Criteria & linked ADR) and closed Issues/PRs:
   ```bash
   gh api repos/{owner}/{repo}/milestones --jq '.[] | select(.title=="<title>")'
   gh issue list --milestone "<title>" --state closed --json number,title,url
   ```
3. Verify every **Exit Criterion** in the Milestone description against the actual merged changes.

## Step 2: Sync Living Specs (`docs/specs/`)

1. Inspect whether any merged PRs introduced or changed public interfaces, schemas, invariants, or runtime contracts.
2. Update the corresponding files in `docs/specs/` so they reflect the actual implemented truth (never touch `docs/guides/`).

## Step 3: Update ADR, Hub Snapshot & Clean Up Drafts

1. Check the linked `docs/decisions/ADR-NNN-<slug>.md`:
   - If all planned Milestones for this ADR are now complete, update its frontmatter `status: Accepted` → `status: Implemented`.
   - If follow-up Milestones remain, leave it `Accepted` and note the completed Milestone.
2. If the ADR or linked Spec changed materially during the Milestone, update the hub Issue's Review Snapshot Artifact via `gh issue artifact edit` (GitHub preserves prior revisions in `versions`) and refresh its `sha256` / `current version` header.
3. Remove or archive any consumed source files in `docs/drafts/` that are now fully represented by the ADR and `docs/specs/`.

## Step 4: Confirm & Close Milestone

1. Present a concise Milestone wrap-up summary to the user (closed Issues, Exit Criteria verification, `docs/specs/` updates, ADR status and hub snapshot update).
2. After confirmation, close the Milestone:
   ```bash
   gh api -X PATCH repos/{owner}/{repo}/milestones/<milestone_number> -f state=closed
   ```

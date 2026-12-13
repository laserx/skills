# Phase: Init (`om` Repo Bootstrap & Nudge Setup)

Use when initializing a repository for OpenMarket session reporting or updating its managed `AGENTS.md` nudge block.

## Step 1: Discover Watchlist & Repo Settings

1. Call OpenMarket `watchlist_list` to verify the target watchlist name (default: `Overview`, case-insensitive).
2. Confirm with the user (or use defaults):
   - `watchlist`: target OpenMarket watchlist name (default `Overview`)
   - `reports_dir`: relative path for dated reports (default `reports/`)
   - `git_sync`: `true` if report updates should be committed & pushed to `origin`, otherwise `false`

## Step 2: Scaffold `reports/` Directory

Ensure `<reports_dir>` exists (create `.gitkeep` only if empty).

## Step 3: Write Managed Nudge into `AGENTS.md`

Insert or update the managed block below in `AGENTS.md` **without altering any existing user content**.
- If `<!-- om:start -->` ... `<!-- om:end -->` already exists, replace only the content between the markers.
- If `CLAUDE.md` already exists as a separate regular file (not a symlink to `AGENTS.md`), either sync the same managed block into `CLAUDE.md` or add a one-line pointer to `AGENTS.md` — preserve existing content in all cases.

### Managed Nudge Block Template

```markdown
<!-- om:start -->
## Workflow: om (OpenMarket Reports)

- **Watchlist**: `<watchlist>` | **Reports Dir**: `<reports_dir>` | **Timezone**: `Asia/Shanghai` (UTC+8) | **Git Sync**: `<true|false>`
- **Reports**: `<reports_dir>{date}-{session}-overview.{md,html}` · `<reports_dir>{date}-{session}-edge.{md,html}`
- **Hard Rules**: Incremental append only (never overwrite same-session snapshots); pass `quote: "COIN"` for `open_interest_delta_pct`; never base edge setups on FVG.
- **When to Load Skill**: Only when running `om_overview`, `om_edge`, refreshing intraday market snapshots, or initializing OpenMarket reporting — load the `om` skill and read only the matching reference guide. Do NOT load `om` for unrelated questions.
<!-- om:end -->
```

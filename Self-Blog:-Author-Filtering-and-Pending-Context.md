[[Self-Blog:-Weekly-Blog-Index]] · Author Filtering and Pending Context

# Week of Feb 26–Mar 5: Author Filtering and Pending Context

[weekly-blog](https://github.com/bh679/weekly-blog)

## Data Quality Fix: Author Filtering Prevents Community Contribution Leakage

The data fetch script had a critical bug — it was pulling ALL commits and PRs for any repo bh679 interacted with, causing unrelated community contributions to leak into blog posts. For example, when bh679 opened a PR on `affaan-m/everything-claude-code`, ALL commits and PRs from that repo (including work by other contributors) appeared in the dataset.

PR #3 fixed this by adding `author=bh679` filtering to both the GitHub commits API call and the PR list command in `.github/scripts/fetch-all-data.sh`. Now only Brennan's own contributions appear in blog posts.

## Pending Context Feature Now Working

The `pending-context.json` mechanism is now functioning end-to-end. Features can be queued via `queue-feature` workflow dispatch with structured metadata (project, feature name/description/PR, framing, commits, screenshots). The blogging agent consumes these entries and writes dedicated feature sections using the framing field as narrative angle.

Fixed an unbound variable error (commit b561ed9) when `pending-context.json` doesn't exist — `PENDING_COUNT` now initializes in both branches of the if/else.

## Schedule Change: Friday Morning Australian Time

Switched from Monday 10:00 AM UTC to Friday 7:00 AM AEST (Thursday 21:00 UTC) via PR #1. This aligns the blog publication with the end of the Australian work week.

## Version Control Enforcement

Pre-commit version check hook now documented in CLAUDE.md (PR #2). The hook enforces V.MM.PPPP version bumps on every commit, consistent with other bh679 projects.

## Coming Up

With author filtering fixed and pending context working, the blog now accurately captures only Brennan's work across all repos. The framing mechanism enables richer storytelling for key features.

---
**Audience:** Developers building automated blogging workflows and multi-repo development tracking systems.

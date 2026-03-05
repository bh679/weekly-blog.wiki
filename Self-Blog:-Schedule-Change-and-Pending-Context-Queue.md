[[Self-Blog:-Weekly-Blog-Index]] · Schedule Change and Pending Context Queue

# Schedule Change and Pending Context Queue

[weekly-blog](https://github.com/bh679/weekly-blog)

## Blog Schedule Moves to Friday 7am AEST

The weekly blog schedule changed from Monday 10am UTC to Friday 7am AEST (Thursday 9pm UTC) this week. This aligns the blog with the end of the work week, capturing the full week's activity before the weekend (PR #1).

- New schedule: Friday 7am AEST / Thursday 9pm UTC
- GitHub Actions workflow updated with new cron schedule
- Better coverage of weekly activity by running at week's end

## Pre-Commit Version Check Hook Documented

The version validation pre-commit hook is now documented in CLAUDE.md (PR #2). This hook enforces V.MM.PPPP version bumps on every commit, ensuring consistent versioning across all repos. The hook is installed locally per clone and not tracked by git.

- Source: `~/Projects/Claude Templates/standards/hooks/pre-commit-version-check.sh`
- Install: `cp ~/Projects/Claude\ Templates/standards/hooks/pre-commit-version-check.sh .git/hooks/pre-commit && chmod +x .git/hooks/pre-commit`
- Enforces V.MM.PPPP version format on all commits

## Pending Context Queue Bug Fix

Fixed an unbound variable error in the data collection script when `pending-context.json` doesn't exist. The `PENDING_COUNT` variable was only set in the if branch, causing a bash failure with `set -u` on the summary line (commit b561ed9).

## Coming Up

The pending context queue is now working correctly, allowing features to be queued for the next blog post with rich framing and screenshots. This week's post included the first queued feature: Cross-Repo Version Gating for CMD.

---
**Repository:** [bh679/weekly-blog](https://github.com/bh679/weekly-blog)
Share this with developers building automated documentation and blogging workflows with Claude Code.

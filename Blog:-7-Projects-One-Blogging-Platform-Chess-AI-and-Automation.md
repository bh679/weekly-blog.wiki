[[Home]] · 7 Projects, One Blogging Platform: Chess, AI, and Automation

# Week of Feb 16–23: 7 Projects, One Blogging Platform, Chess, AI, and Automation

[Chess](https://brennan.games/chess/) | [AutoClaude](https://github.com/bh679/AutoClaude) | [GitHub](https://github.com/bh679)

## 113 Commits Across 7 Repos — Tracked and Published Automatically

A massive week: 113 commits across 7 active repos, 300 GitHub events, and 19 PRs opened. This is the first post published by the new automated blogging platform, which scans all repos every Monday and writes itself.

## This Blog Now Writes Itself Every Monday

![Blog wiki page](https://brennan.games/chess/images/blog-wiki.png)

The weekly development blog is now fully automated — a GitHub Actions workflow runs every Monday at 10 AM UTC, collects commits, PRs, and project board data from all repos, then uses Claude Code to generate and publish the post to this wiki. No manual writing required.

- OAuth-authenticated Claude Code via `claude-code-action`
- GitHub Events API with pagination for cross-repo activity
- Wiki publishing: `Blog:-<Title-Slug>.md` with title-based naming
- Claude Code v2.1.18 pinned to avoid AJV SDK crashes

## AutoClaude: Zero-Dependency Overnight Task Runner With Rich Dashboard

The biggest new project this week is AutoClaude — a zero-dependency overnight task execution system built entirely on Node.js 18+ built-ins. It orchestrates Claude Code sessions with credit budget management, real-time monitoring, and granular permission profiles.

- Overnight task queue with credit budget management
- 5-tab dashboard: Tasks, Projects, Claude Locations, Usage Monitor, Permission Profiles
- Credit detection via claude.ai API scraping with sessionKey cookie auth
- 10 commits and 9 GitHub issues in one intense week

## Chess User Accounts: Glicko-2 Ratings, Friends, and Game History

![Chess user profile with ratings](https://brennan.games/chess/images/user-profile.png)

The chess platform shipped full user account support across both repos. JWT auth, Glicko-2 ratings with time control classification, a friends system, and game history — all in a single day.

- JWT auth with bcrypt password hashing (chess-api PR #5)
- Glicko-2 rating engine per the official paper
- Friends system with bilateral management
- Profile page with games, ratings, and stats (chess-client PR #66)

## Other-Sub-Agents: Trust-Based Multi-Provider LLM Orchestration

A new Claude Code skill for delegating work to local (Ollama) and cloud (Gemini) LLMs. Dynamic model scoring with EWMA updates, dual-model comparison mode, and 38 seeded models with initial trust scores.

- Auto-research with benchmark interpolation for new models
- Use cases: code generation, debugging, review, docs, architecture analysis

## Coming Up: Automation and Social Features

AutoClaude enables more ambitious overnight workflows. Chess user accounts open the door to tournaments, leaderboards, and deeper social features. The automated blog will track it all.

---
**Try the latest:** [brennan.games/chess](https://brennan.games/chess/)
Share this with developers building AI-powered automation tools and anyone interested in multi-project dev tracking.

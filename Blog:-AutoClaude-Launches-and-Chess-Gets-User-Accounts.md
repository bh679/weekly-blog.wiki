[[Home]] · AutoClaude Launches & Chess Gets User Accounts

# Week of Feb 16-23: AutoClaude Launches & Chess Gets User Accounts

[Chess](https://brennan.games/chess/) | [AutoClaude](https://github.com/bh679/AutoClaude) | [GitHub](https://github.com/bh679)

## AutoClaude: Zero-Dependency Overnight Task Runner With Rich Dashboard

The biggest news this week is the debut of AutoClaude — a zero-dependency overnight task execution system built entirely on Node.js 18+ built-ins. It orchestrates Claude Code sessions with credit budget management, real-time monitoring, and granular permission profiles.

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

## Weekly Blog Infrastructure Moved to Wiki Publishing

![Blog wiki page](https://brennan.games/chess/images/blog-wiki.png)

Blog posts now publish as wiki pages using `Blog:-YYYY-MM-DD.md` format. OAuth authentication via claude-code-action tokens, Claude Code v2.1.18 to avoid SDK crashes, and paginated GitHub Events API handling.

## 113 Commits, 300 Events, 25 of 40 Chess Items Done

A massive week: 113 commits across 7 repos, 300 GitHub events, and 19 PRs opened. The chess project board sits at 62.5% completion. Roadmap Agent and Dev Agent remain the active high-priority development items.

## Coming Up: Automation and Social Features

AutoClaude enables more ambitious overnight workflows. Chess user accounts open the door to tournaments, leaderboards, and deeper social features. The other-sub-agents trust scoring experiment will evolve as it runs across different task types.

---
**Try the latest:** [brennan.games/chess](https://brennan.games/chess/)
Share this with developers building AI-powered automation tools and anyone interested in multi-provider LLM orchestration.

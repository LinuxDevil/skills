# loush-skills

Personal collection of Claude Code skills, rules, and workflow tooling I use day to day. Public so I can track and reuse it across machines — not a polished product.

## Skills

| Skill | What it does |
|-------|--------------|
| [`loush-jira-implement`](loush-jira-implement/SKILL.md) | Jira ticket → implementation. Fetches the ticket, maps the codebase, splits into atomic sub-tickets, runs parallel implementation agents, then review + tests. Commits, never pushes. |
| [`loush-pr-review`](loush-pr-review/SKILL.md) | Senior-engineer code review of the current branch against a Jira ticket (and optional Figma). Local markdown output only. |
| [`loush-test-cases`](loush-test-cases/SKILL.md) | Derives and runs a functional test suite for the branch from a Jira ticket + Figma, drives the live app in a browser, reports pass/partial/fail with screenshots. |
| [`loush-bug-fix`](loush-bug-fix/SKILL.md) | Reproduces a reported bug first, root-causes it, fixes minimally, validates the repro now passes. Writes a local report; commits/posts nothing. |

## Usage

These are [Claude Code skills](https://docs.claude.com/en/docs/claude-code). Drop a skill folder into `~/.claude/skills/` (or symlink it) and invoke with its slash command, e.g. `/loush-pr-review`.

Each folder is a self-contained skill: a `SKILL.md` plus any `references/`.

# loush-skills

Personal collection of Claude Code skills, rules, and workflow tooling I use day to day. Public so I can track and reuse it across machines — not a polished product.

## Skills

| Skill | What it does |
|-------|--------------|
| [`loush-jira-implement`](loush-jira-implement/SKILL.md) | Jira ticket → implementation. Fetches the ticket, maps the codebase, splits into atomic sub-tickets, runs parallel implementation agents, then review + tests. Commits, never pushes. |
| [`loush-pr-review`](loush-pr-review/SKILL.md) | Senior-engineer code review of the current branch against a Jira ticket (and optional Figma). Local markdown output only. |
| [`loush-test-cases`](loush-test-cases/SKILL.md) | Derives and runs a functional test suite for the branch from a Jira ticket + Figma, drives the live app in a browser, reports pass/partial/fail with screenshots. |
| [`loush-bug-fix`](loush-bug-fix/SKILL.md) | Reproduces a reported bug first, root-causes it, fixes minimally, validates the repro now passes. Writes a local report; commits/posts nothing. |

## How to run each skill

`loush-jira-implement` already chains the other two — Phase 5 runs `/loush-pr-review` and Phase 6 runs `/loush-test-cases` on the same branch. Run it alone for the full ticket-to-ship pipeline, or run the others standalone.

### `/loush-jira-implement`
- **Run:** `/loush-jira-implement TRN-208` (or a Jira URL, or "implement the search ticket"). Prompts for the ticket if you don't give one.
- **You'll be asked:** the dev URL (for Phase 6), Figma OAuth if a Figma link is on the ticket, the **Phase 2 decomposition approval**, and the **Phase 6 test-plan approval** + a "dev server running?" confirmation.
- **Expect:** sub-tickets in `docs/TICKET-ID/N.md`, parallel implementation agents, a verification + build/lint gate, a review pass with per-sub-ticket fixes, a test run, and `docs/TICKET-ID/SUMMARY.md`. **Commits but never pushes** — you push and open the PR.

### `/loush-pr-review`
- **Run:** `/loush-pr-review` on the branch you want reviewed.
- **You'll be asked:** a Jira ticket URL and an optional Figma link.
- **Expect:** if Figma is given, screens are screenshotted and cached under `.loush/figma/`; a reviewer agent explores the code (graphify) and validates logic (ponytail). Output is local markdown at `.loush/review.md` — findings marked 🔴 / 🟡 / 💭. **Nothing posted to GitHub/Jira/Figma.**

### `/loush-test-cases`
- **Run:** `/loush-test-cases` with the dev server running on the current branch.
- **You'll be asked:** a Jira ticket URL, an optional Figma link, and the local dev URL. **A test-plan approval gate** before any tests run.
- **Expect:** test cases derived from the ticket + design vs. the actual implementation (gaps become their own cases); one browser sub-agent per case drives the live app. Output is local markdown under `.loush/test-cases/` with pass / partial / fail + screenshots.

### `/loush-bug-fix`
- **Run:** `/loush-bug-fix` and hand over the bug (Jira bug URL, or screenshot/video + steps).
- **You'll be asked:** the bug report, any visual evidence, and how to reproduce.
- **Expect:** the bug is **reproduced first** to confirm the root cause, fixed minimally (gated by ponytail), then the original steps are re-run to confirm the fix. Output is a local report. **Commits/posts nothing.**

## Usage

These are [Claude Code skills](https://docs.claude.com/en/docs/claude-code). Drop a skill folder into `~/.claude/skills/` (or symlink it) and invoke with its slash command, e.g. `/loush-pr-review`.

Each folder is a self-contained skill: a `SKILL.md` plus any `references/`.

---
description: Reproduce, root-cause, fix, and validate a single reported bug in a real browser, then report.
argument-hint: ["bug description or JIRA-KEY"]
allowed-tools: Task, Bash, Read, Write, Glob, Grep, mcp__claude-in-chrome__*, mcp__plugin_playwright_playwright__*
---

# loush bug-fix — $ARGUMENTS

Bug-fix orchestrator. Read `.claude/loush-orchestrator-contract.md` first and honour it.
Spawn the worker with the **Task** tool; put all inputs into the Task prompt string.

## Phase 0 — Setup
Gather the bug context from `$ARGUMENTS`: if it's a Jira key, resolve JIRA_CONTENT (Jira MCP →
CLI → paste); otherwise treat the text as the BUG_REPORT and set JIRA_CONTENT="none". Ask the
user for the repro steps / expected-vs-actual if not already clear, and for REPRO_METHOD (the
dev URL or failing command). If a screenshot/video is attached, write a plain-text
VISUAL_DESCRIPTION; else "No visual evidence provided." Determine BRANCH_NAME and GIT_DIFF_STAT.
Build VARIANT_CONTEXT. Start the dev server (contract §5) and confirm REPRO_METHOD is reachable.

## Phase 1 — Fix
Spawn `loush-bug-fixer` (BRANCH_NAME, REPRO_METHOD, BUG_REPORT, JIRA_CONTENT, VISUAL_DESCRIPTION,
VARIANT_CONTEXT, GIT_DIFF_STAT). It reproduces first, root-causes, fixes the root cause,
re-validates in the browser, runs typecheck+lint, passes the ponytail gate, and writes
`.loush/bug-fix/report.md`. It commits nothing.

## Phase 2 — Finish
Stop the dev server. Read the report. If the fix validated, stage the changed files and commit:
`<KEY-or-bug>: <root-cause one-liner>`. Do NOT push. If the report is `blocked`, surface why.

Print: `Bug fix done — see .loush/bug-fix/report.md`

---
description: Review the current branch against its Jira ticket and Figma design — caches design context, then runs a senior-engineer code review.
argument-hint: [JIRA-KEY]
allowed-tools: Task, Bash, Read, Write, Glob, Grep, mcp__claude_ai_Figma__*
---

# loush pr-review — $ARGUMENTS

Review orchestrator. Read `.claude/loush-orchestrator-contract.md` first and honour it.
Spawn workers with the **Task** tool; put all inputs into the Task prompt string.

## Phase 0 — Setup
Resolve `$1` into JIRA_CONTENT (Jira MCP → `jira`/`gh` CLI → ask user to paste). Determine
BRANCH_NAME, BASE_BRANCH, HEAD_SHA. Initialise `.loush/` and write `meta.json` (contract §1),
flow="pr-review". Build VARIANT_CONTEXT (contract §2). Compute GIT_DIFF
(`git diff $BASE_BRANCH...HEAD`) and GIT_DIFF_STAT.

## Phase 1 — Figma context (only if the ticket has a Figma link)
Ensure Figma OAuth is done, then spawn `loush-figma-analyst` (FIGMA_LINK, JIRA_CONTENT,
GIT_DIFF_STAT). It caches `.loush/figma/*` or reuses a valid cache.

## Phase 2 — Code review
Spawn `loush-code-reviewer` (BRANCH_NAME, HEAD_SHA, GIT_DIFF, JIRA_CONTENT, VARIANT_CONTEXT).
It writes `.loush/review.md` with Scope-tagged findings.

Present the review summary. To apply the fixes, run `/loush-feature` (which includes the fix +
final-gate phases) or wire the review-fixers per contract §5–6.

Print: `Review complete for $1 — see .loush/review.md`

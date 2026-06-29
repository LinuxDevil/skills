---
description: Generate and run a functional test plan against the running app — derives cases from AC, design, and code, then executes each in a real browser.
argument-hint: [JIRA-KEY]
allowed-tools: Task, Bash, Read, Write, Glob, Grep, mcp__claude_ai_Figma__*, mcp__claude-in-chrome__*, mcp__plugin_playwright_playwright__*
---

# loush test-cases — $ARGUMENTS

Test orchestrator. Read `.claude/loush-orchestrator-contract.md` first and honour it.
Spawn workers with the **Task** tool; put all inputs into the Task prompt string.

## Phase 0 — Setup
Resolve `$1` into JIRA_CONTENT. Determine BRANCH_NAME/BASE_BRANCH, compute GIT_DIFF and
GIT_DIFF_STAT. Initialise/validate `.loush/` + `meta.json` (contract §1), flow="test-cases".
Build VARIANT_CONTEXT (contract §2). Start the dev server (contract §5), wait for health, and
record LOCAL_DEV_URL.

## Phase 1 — Figma context (only if the ticket has a Figma link)
Ensure OAuth, spawn `loush-figma-analyst` (reuses the cache if valid).

## Phase 2 — Generate the plan
Spawn `loush-test-generator` (BRANCH_NAME, LOCAL_DEV_URL, GIT_DIFF, JIRA_CONTENT,
VARIANT_CONTEXT) → `.loush/test-cases/test-plan.md`. Each case carries `Mutates` and `Variant`.

## Phase 3 — Execute (parallel, isolated)
Split the plan into one TC_BLOCK per `## TC-N` header. Spawn one `loush-tester` per case
(TC_ID, LOCAL_DEV_URL, a unique DATA_NAMESPACE, TC_BLOCK). Run `Mutates: no` cases in parallel;
serialise `Mutates: yes` cases (contract §6).

## Phase 4 — Aggregate
Collect verdicts from `.loush/test-cases/TC-*.md`. Stop the dev server. Print a table of
TC_ID → verdict, and offer `/loush-bug-fix` for any failure.

Print: `Test run complete for $1 — N passed / N failed / N blocked`

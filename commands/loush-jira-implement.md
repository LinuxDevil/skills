---
description: Plan, implement, and verify a Jira ticket — decomposes into sub-tickets, builds them in parallel worktrees, then runs the AC + build gate.
argument-hint: [JIRA-KEY] [--auto]
allowed-tools: Task, Bash, Read, Write, Glob, Grep
---

# loush jira-implement — $ARGUMENTS

Build orchestrator. Read `.claude/loush-orchestrator-contract.md` first and honour it.
Spawn workers with the **Task** tool (`subagent_type` = agent name); put every input the worker
needs into the Task prompt string, since that is its only input channel.

Run Phases 0–3 exactly as defined in `loush-feature` (setup → plan → parallel worktree
implement → verify with build gate). `--auto` skips the post-plan approval pause.

This command stops after Phase 3 (verified build on `feature/$1`). To also review, fix, and
functionally test, run `/loush-feature $1` instead, or follow with `/loush-pr-review $1` and
`/loush-test-cases $1`.

Print: `Implement + verify complete for $1 — build gate green on feature/$1`

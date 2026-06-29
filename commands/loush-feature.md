---
description: Run the full loush feature lifecycle — plan, implement, verify, review, fix, and functionally test — for one Jira ticket.
argument-hint: [JIRA-KEY] [--auto]
allowed-tools: Task, Bash, Read, Write, Glob, Grep, mcp__claude_ai_Figma__*, mcp__claude-in-chrome__*, mcp__plugin_playwright_playwright__*
---

# loush feature lifecycle — $ARGUMENTS

You are the loush orchestrator. Drive the full lifecycle for the ticket in `$1`.
Read `.claude/loush-orchestrator-contract.md` first — it defines `.loush/` lifecycle, variant
handling, worktrees, the review bridge, the final gate, and tester isolation. Honour it exactly.

`--auto` (in `$ARGUMENTS`) means: do not pause for approval between phases. Default is to pause
after planning (Phase 1) and after testing (Phase 7) for the user to confirm.

How to spawn a worker: use the **Task** tool with `subagent_type` set to the agent's name
(e.g. `loush-implementor`). A subagent only sees the prompt string you pass, so put EVERY input
it needs (branch, diffs, file paths, VARIANT_CONTEXT, WORKTREE_PATH, etc.) into that prompt as
literal text. Workers communicate larger artifacts through files under `.loush/` and `docs/`.

## Phase 0 — Setup

1. Resolve the ticket `$1` into JIRA_CONTENT (title, description, acceptance criteria, any
   `## Variants` section). Try in order: a connected Jira MCP tool → `jira issue view $1` →
   `acli`/`gh` → if none work, ask the user to paste the ticket. Save it to
   `docs/$1/ticket.md`.
2. Determine the working branch. If you're on the base branch, create `feature/$1` and switch.
   Record `BASE_BRANCH`.
3. Initialise `.loush/` per contract §1 and write `.loush/meta.json` (branch, head_sha,
   figma fields if the ticket references a Figma link, ticket_id, flow="jira-implement").
4. Build `VARIANT_CONTEXT` (contract §2): if the ticket is an A/B test or has a `## Variants`
   section, fill it in; otherwise set it to `none`.

## Phase 1 — Plan (decompose into sub-tickets)

Analyse the ticket and the codebase (use the `loush` agents' preferred tool, graphify, if
installed; else grep/glob). Decompose the feature into the smallest set of independently
buildable sub-tickets. Write each to `docs/$1/N.md` with these fields:
Task description · Acceptance criteria · Files to modify · Files to create · Must NOT touch ·
Depends on · Similar pattern reference · and, for A/B work, which `variant` this sub-ticket
builds. Ensure "Files to modify/create" sets DO NOT OVERLAP between sub-tickets (required for
parallel safety). Compute the dependency DAG from the "Depends on" fields.

Present the plan (sub-tickets + DAG) to the user. Unless `--auto`, STOP and wait for approval
before Phase 2.

## Phase 2 — Implement (parallel, worktree-isolated)

For each sub-ticket, in topological order (independent ones in parallel, up to ~8 at a time):
1. Create its worktree: `git worktree add ../wt-$1-N -b $1/sub-N <integration-base>` where the
   integration base already contains every committed dependency (contract §3–4).
2. Spawn `loush-implementor` via Task, passing: TICKET_ID=`$1`, N, WORKTREE_PATH, VARIANT_CONTEXT.
3. When it returns, integrate its branch onto `feature/$1` (merge/cherry-pick), resolve any
   conflict, then `git worktree remove`. A sub-ticket starts only after its dependencies are
   integrated. If an implementor reports `blocked`, stop that branch and surface it.

## Phase 3 — Verify (AC + build gate)

Spawn `loush-verifier` via Task with MODE="verify", TICKET_ID=`$1`, ACCEPTANCE_CRITERIA,
VARIANT_CONTEXT, and the paths to all `docs/$1/N-done.md`. It re-checks every criterion against
the code, closes small gaps, writes large ones to `docs/$1/gaps.md`, and runs typecheck+lint.
Do not continue until its build gate passes.

## Phase 4 — Review (the pr-review bridge, contract §7)

1. If the ticket has a Figma link, ensure Figma OAuth is done, then spawn `loush-figma-analyst`
   (FIGMA_LINK, JIRA_CONTENT, GIT_DIFF_STAT). It caches `.loush/figma/*` (skips if meta.json
   says the cache is valid).
2. Compute HEAD_SHA and the full GIT_DIFF (`git diff $BASE_BRANCH...HEAD`). Spawn
   `loush-code-reviewer` (BRANCH_NAME, HEAD_SHA, GIT_DIFF, JIRA_CONTENT, VARIANT_CONTEXT).
   It writes `.loush/review.md` with Scope-tagged findings.

## Phase 5 — Review fixes (parallel, file-scoped)

Parse `.loush/review.md`. Route findings (contract §8): for each sub-ticket whose owned files
have any `Scope: file` finding, spawn `loush-review-fixer` (TICKET_ID, SUB_TICKET_N,
WORKTREE_PATH or the feature checkout, OWNED_FILES, the FINDINGS subset, VARIANT_CONTEXT).
Run these in parallel. Collect each `.loush/review-fixes/N-skipped.md`.

## Phase 6 — Final gate (coordinating pass)

Spawn `loush-verifier` with MODE="final-gate", passing GLOBAL_FINDINGS (all `Scope: cross-file`
+ `Scope: global` findings, plus every `*-skipped.md`). It applies them in one coordinated pass
and runs the FINAL typecheck+lint gate (contract §9). Do not continue until it passes.

## Phase 7 — Functional test

1. Start the dev server (contract §5); record `LOCAL_DEV_URL`. Wait for health.
2. Reuse the cached Figma context. Spawn `loush-test-generator` (BRANCH_NAME, LOCAL_DEV_URL,
   GIT_DIFF, JIRA_CONTENT, VARIANT_CONTEXT) → `.loush/test-cases/test-plan.md`.
3. Split the plan into one `TC_BLOCK` per `## TC-N` header. Spawn one `loush-tester` per case,
   passing TC_ID, LOCAL_DEV_URL, a unique DATA_NAMESPACE, and TC_BLOCK. Run `Mutates: no` cases
   in parallel; serialise `Mutates: yes` cases (contract §6).
4. Aggregate verdicts from `.loush/test-cases/TC-*.md`. Stop the dev server.

Unless `--auto`, present the verdict summary and STOP for user direction before Phase 8.

## Phase 8 — Triage failures (optional)

For each tester verdict that is `failed` or `partially passed`, summarise the gap. Offer to run
`/loush-bug-fix` for each (do not auto-fix without confirmation — failing tests may reflect a
spec gap, not a bug).

## Phase 9 — Report

Write `.loush/feature-report.md`: ticket, sub-tickets built, verifier verdicts, review summary
(blockers/suggestions fixed vs skipped), test verdicts, open gaps from `docs/$1/gaps.md`.
Commit everything on `feature/$1`. Do NOT push or open a PR unless the user asks.

Print: `loush feature lifecycle complete for $1 — see .loush/feature-report.md`

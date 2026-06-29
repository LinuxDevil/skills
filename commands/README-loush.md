# loush — setup and running a feature end to end

loush is a set of Claude Code **subagents** (the workers) driven by **slash commands** (the
orchestrators). The workers do focused jobs in isolated context windows; the orchestrators
decompose the ticket, spawn the workers in order, pass each its inputs, and chain the stages.

## 1. Install the files

```
# from your repo root
mkdir -p .claude/agents .claude/commands

# workers (8 subagents)
cp loush-bug-fixer.md loush-code-reviewer.md loush-figma-analyst.md \
   loush-implementor.md loush-review-fixer.md loush-test-generator.md \
   loush-tester.md loush-verifier.md  .claude/agents/

# orchestrators (5 slash commands)
cp commands/*.md  .claude/commands/

# shared contract (reference doc the orchestrators read — NOT an agent)
cp loush-orchestrator-contract.md  .claude/
```

Subagents and commands are loaded at session start. If you add or edit files on disk while
Claude Code is running, **restart the session** (or use `/agents`) to pick them up.

## 2. Dependencies the agents expect

- **Skills `graphify` and `ponytail`** — these are custom Agent Skills the workers call for
  codebase understanding and minimality checks. Put them under `.claude/skills/graphify/SKILL.md`
  and `.claude/skills/ponytail/SKILL.md`. If you don't have them, the agents now fall back to
  grep/glob and manual judgement and note that they "ran degraded" — they won't hard-fail, but
  they're better with the real skills.
- **MCP connectors:**
  - Figma — `mcp__claude_ai_Figma__*` (only needed for tickets with a design).
  - Browser automation for the tester and bug-fixer — Claude-in-Chrome
    (`mcp__claude-in-chrome__*`) or Playwright (`mcp__plugin_playwright_playwright__*`).
  - Optional: a Jira MCP/CLI so the orchestrator can pull tickets automatically. Without one,
    it will ask you to paste the ticket.
- **Project scripts:** the build gate runs `npm run typecheck` and `npm run lint`. If your repo
  uses different commands, set them in `CLAUDE.md` so the verifier picks them up.

## 3. Run a feature end to end

Inside Claude Code, in your repo:

```
/loush-feature TRN-208
```

That runs the whole lifecycle: resolve the ticket → plan sub-tickets → (you approve the plan) →
implement in parallel worktrees → verify + build gate → Figma + code review → apply review
fixes → final build gate → generate + run functional tests → report. It pauses after the plan
and after testing unless you pass `--auto`:

```
/loush-feature TRN-208 --auto
```

Output lands in `.loush/feature-report.md`, with sub-tickets in `docs/TRN-208/`, the review in
`.loush/review.md`, and test results in `.loush/test-cases/`. Everything is committed to
`feature/TRN-208`; nothing is pushed or opened as a PR unless you ask.

## 4. Run a single stage

- `/loush-jira-implement TRN-208` — plan + implement + verify only.
- `/loush-pr-review TRN-208` — Figma context + code review only.
- `/loush-test-cases TRN-208` — generate + run the functional test plan only.
- `/loush-bug-fix "checkout button does nothing on mobile"` — one-bug reproduce-and-fix.

You can also poke a single worker directly for debugging, but you must hand it the inputs the
orchestrator normally supplies, e.g.:

> Use the loush-code-reviewer subagent. BRANCH_NAME=feature/TRN-208, HEAD_SHA=<sha>,
> JIRA_CONTENT="<paste>", VARIANT_CONTEXT=none, FIGMA_LINK=none. GIT_DIFF: <paste diff>.

## 5. A/B / multi-variant tickets

If the ticket is an experiment, give it a `## Variants` section (base component, variant list,
the assignment hook, and the exposure event). The orchestrator turns that into `VARIANT_CONTEXT`,
which tells every agent that the variants are intentional duplication — so they get built,
reviewed, and tested as separate variants instead of being merged away.

## How input flows (the one thing to internalise)

A subagent starts with a fresh context. The only channel from an orchestrator to a worker is the
prompt string the orchestrator passes when it spawns the worker — so the orchestrator writes
BRANCH_NAME, the diff, file paths, WORKTREE_PATH, VARIANT_CONTEXT, etc. directly into that
prompt. Bigger artifacts (Figma context, the review, the test plan) are passed worker-to-worker
through files under `.loush/` and `docs/`. That's the entire wiring.

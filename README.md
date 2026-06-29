# Loush

Personal collection of Claude Code agents, commands, and skills I use day to day. Public so I
can track and reuse it across machines — not a polished product.

It started as a handful of skills and grew into a small workflow system with three layers:

- **Commands** (`commands/`) — the slash commands I actually type. They orchestrate a flow:
  resolve the ticket, decompose it, spawn the worker agents in order, pass each its inputs, and
  chain the stages.
- **Agents** (`agents/`) — focused worker subagents, each in its own context window. Spawned by
  the commands; never invoked directly.
- **Skills** (`skills/`) — capabilities the agents call mid-task (codebase understanding,
  minimality checks).

Shared conventions that span the agents — `.loush/` lifecycle, A/B variant handling, git
worktree isolation, the review→fix bridge, the final build gate, tester data isolation — live in
[`loush-orchestrator-contract.md`](loush-orchestrator-contract.md). Every command and agent
honours it.

## Commands (what you run)

| Command | What it does |
|---------|--------------|
| [`/loush-feature`](commands/loush-feature.md) | Full ticket-to-tested lifecycle. Resolve ticket → decompose → implement (parallel worktrees) → verify + build gate → Figma + code review → apply fixes → final gate → generate + run functional tests → report. Pauses for plan and test approval (`--auto` to skip). **Commits, never pushes.** |
| [`/loush-jira-implement`](commands/loush-jira-implement.md) | Build half only: decompose → parallel implement → verify + build/lint gate. Stops on a green build on the feature branch. |
| [`/loush-pr-review`](commands/loush-pr-review.md) | Senior-engineer review of the current branch against a Jira ticket (and optional Figma). Findings to `.loush/review.md` marked 🔴 / 🟡 / 💭, each tagged with a routing scope. **Nothing posted to GitHub/Jira/Figma.** |
| [`/loush-test-cases`](commands/loush-test-cases.md) | Derives a functional test plan from the ticket + design vs. the actual implementation (gaps become their own cases), then drives the live app in a browser. Results under `.loush/test-cases/` with pass / partial / fail + screenshots. |
| [`/loush-bug-fix`](commands/loush-bug-fix.md) | Reproduces a reported bug first, root-causes, fixes minimally (ponytail-gated), re-runs the repro to confirm. Local report only. |

`/loush-feature` is the full pipeline. The other four are the individual stages, runnable on
their own.

## Agents (workers — spawned by the commands, not invoked directly)

| Agent | Role |
|-------|------|
| [`loush-implementor`](agents/loush-implementor.md) | Implements one sub-ticket in its own git worktree; commits there. Parallel-safe. |
| [`loush-verifier`](agents/loush-verifier.md) | Verifies sub-tickets against acceptance criteria, closes small gaps, runs the build gate. Also the coordinating pass for cross-file/global review findings and the final gate. |
| [`loush-figma-analyst`](agents/loush-figma-analyst.md) | Caches annotated Figma design context under `.loush/figma/` for the reviewer and test generator. Read-only. |
| [`loush-code-reviewer`](agents/loush-code-reviewer.md) | Writes the branch review to `.loush/review.md` with scope-tagged findings. |
| [`loush-review-fixer`](agents/loush-review-fixer.md) | Applies single-file review findings within one sub-ticket's owned files; reports out-of-scope ones back. |
| [`loush-test-generator`](agents/loush-test-generator.md) | Turns AC + design + implementation into an executable test plan (`Mutates`/`Variant` tagged). |
| [`loush-tester`](agents/loush-tester.md) | Executes one test case in a real browser with an isolated data namespace; reports a verdict + screenshots. |
| [`loush-bug-fixer`](agents/loush-bug-fixer.md) | Reproduce-first root-cause, minimal fix, browser re-validation. |

## Skills (capabilities the agents call)

| Skill | What it does |
|-------|--------------|
| [`graphify`](skills/graphify/SKILL.md) | Codebase understanding — where types live, who calls what, where the analogous pattern is. Agents prefer it over grep. |
| [`ponytail`](skills/ponytail/SKILL.md) | Minimality gate — does this code need to exist, is there a simpler stdlib/platform path, can it be smaller. |

If a skill is missing, the agents fall back to grep/glob and manual judgement and note that they
ran degraded.

## How to run each command

### `/loush-feature`
- **Run:** `/loush-feature TRN-208` (Jira key, URL, or "implement the search ticket"). Add
  `--auto` to skip the approval pauses.
- **You'll be asked / it pauses for:** the ticket if you don't give one; Figma OAuth if the
  ticket has a design link; the **decomposition approval** after planning; and the **test
  verdict review** after the run. The dev server is started and stopped by the orchestrator —
  you don't need to run it.
- **Expect:** sub-tickets in `docs/TICKET-ID/N.md`, parallel implementation in isolated
  worktrees, a verification + build/lint gate, a review pass with per-sub-ticket fixes, a
  coordinated final gate, a functional test run, and `.loush/feature-report.md`. **Commits to
  `feature/TICKET-ID`, never pushes** — you push and open the PR.

### `/loush-jira-implement`
- **Run:** `/loush-jira-implement TRN-208`. Prompts for the ticket if omitted.
- **You'll be asked:** the **decomposition approval** after planning.
- **Expect:** the build half of `/loush-feature` — sub-tickets, parallel implementation,
  verification, and a green build/lint gate on the feature branch. Run `/loush-pr-review` and
  `/loush-test-cases` after it, or just use `/loush-feature` for the whole chain.

### `/loush-pr-review`
- **Run:** `/loush-pr-review` (with a ticket key) on the branch you want reviewed.
- **You'll be asked:** a Jira ticket and an optional Figma link.
- **Expect:** if Figma is given, screens are screenshotted and cached under `.loush/figma/`; the
  reviewer explores the code (graphify) and checks minimality (ponytail). Output is
  `.loush/review.md` — findings 🔴 / 🟡 / 💭 with file/line refs and a routing scope.
  **Nothing posted to GitHub/Jira/Figma.**

### `/loush-test-cases`
- **Run:** `/loush-test-cases` on the current branch.
- **You'll be asked:** a Jira ticket, an optional Figma link, and the local dev URL (the
  orchestrator starts the server for you).
- **Expect:** test cases derived from ticket + design vs. the real implementation (gaps become
  their own cases); one browser sub-agent per case, mutating cases serialised. Output under
  `.loush/test-cases/` with pass / partial / fail + screenshots.

### `/loush-bug-fix`
- **Run:** `/loush-bug-fix` and hand over the bug (Jira bug URL, or screenshot/video + steps).
- **You'll be asked:** the bug report, any visual evidence, and how to reproduce.
- **Expect:** the bug is **reproduced first** to confirm the root cause, fixed minimally
  (ponytail-gated), then the original steps are re-run to confirm. Output is a local report.

## A/B / multi-variant tickets

Give an experiment ticket a `## Variants` section (base component, variant list, the assignment
hook, the exposure event). The orchestrator turns it into `VARIANT_CONTEXT`, which tells every
agent the variants are intentional duplication — so they get built, reviewed, and tested as
separate variants instead of being merged away by the no-duplication / minimality checks.

## Install & usage

These are [Claude Code agents, commands, and skills](https://docs.claude.com/en/docs/claude-code).
Drop the folders into `~/.claude/` (user-level, every project) or a repo's `.claude/`
(project-level), or symlink them:

```
~/.claude/agents/      ← agents/*.md
~/.claude/commands/    ← commands/*.md      (or migrate to ~/.claude/skills/<name>/SKILL.md)
~/.claude/skills/      ← skills/*/SKILL.md  (graphify, ponytail)
~/.claude/loush-orchestrator-contract.md
```

Agents, commands, and skills are loaded at session start — if you edit a file on disk, restart
the session (or use `/agents`) to pick it up. Invoke a command with its slash name, e.g.
`/loush-feature`.

**Dependencies:** Figma MCP (design tickets), Chrome or Playwright MCP (tester + bug-fixer), and
optionally a Jira MCP/CLI (otherwise the orchestrator asks you to paste the ticket). If your
build commands aren't `npm run typecheck` / `npm run lint`, set them in `CLAUDE.md`.

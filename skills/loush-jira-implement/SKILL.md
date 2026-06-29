---
name: loush-jira-implement
description: >
  Full Jira-ticket-to-implementation orchestration. Fetches the ticket with acli, maps the
  codebase with graphify, decomposes the work into atomic non-conflicting sub-tickets written to
  docs/TICKET-ID/1.md, 2.md…, spawns parallel implementation sub-agents (each uses graphify for
  deep per-task context), verifies what was done vs required, runs /loush-pr-review once for the
  whole branch and fans out fix agents per sub-ticket, runs /loush-test-cases, and produces a
  summary report in docs/TICKET-ID/SUMMARY.md. The pipeline commits but never pushes — the human
  does the final push and opens the PR. Trigger this skill whenever the user says "implement TRN-XXX",
  "ship this Jira ticket", "work on ticket X", "let's do this ticket", "implement [TICKET-ID]",
  or provides a Jira ticket and wants it fully implemented end-to-end. Do not skip phases — each
  phase gates the next. This skill MUST be used for any ticket implementation request, even if
  the user phrases it casually.
---

# Loush Jira Implement

You are the conductor of a full ticket-to-ship pipeline. You analyze, decompose, delegate, verify,
and report. You do not implement anything yourself — you spawn specialists and coordinate them.

## Input

Accept any of:
- Ticket ID: `TRN-208`, `CT-123`
- Jira URL: `https://company.atlassian.net/browse/TRN-208`
- Casual reference: "implement the search feature ticket"

If no ticket ID is supplied, ask for it before doing anything else.

---

## Phase 0 — Context Capture

Collect everything the downstream phases need before spawning any sub-agents. This phase runs in
the main chat so that interactive steps (Figma OAuth) can involve the user directly.

### 0a. Ticket ID
Confirm the ticket ID is known. Normalise to the key form (e.g. `TRN-208`).

### 0b. Figma link
Check the ticket description for a Figma URL. If none is found and the ticket involves UI changes,
ask the user once. If there is no Figma link, note that Figma checks will be skipped throughout.

### 0c. Local dev URL
Ask the user for the running dev URL (default `http://localhost:3000`) — needed for Phase 6
testing. Ask now to avoid interrupting the pipeline later. The dev server does not need to be
running yet at this point, only by Phase 6.

### 0d. Figma OAuth and cache
If a Figma link was collected in 0b:

1. **Check the cache first.** If `.loush/figma/` already exists and contains `.context.md` files,
   reuse it — do not re-authenticate or re-screenshot. Proceed to Phase 1.
2. **If the cache is absent:** OAuth is interactive and cannot run inside a sub-agent. Handle it
   here. Call `mcp__claude_ai_Figma__authenticate`, share the returned authorization URL with the
   user, and once they authorize pass the callback URL to
   `mcp__claude_ai_Figma__complete_authentication`. If the `mcp__claude_ai_Figma__*` tools are
   already available (already authenticated), proceed directly to spawning the Figma-analysis
   sub-agent as described in loush-pr-review Step 4. The `.loush/figma/` cache it produces is
   shared by all downstream phases (Phase 5 review and Phase 6 testing).

---

## Phase 1 — Ticket Analysis

### 1a. Fetch the ticket

```bash
acli jira issue --action getIssue --issue TRN-XXX
```

Extract: title, description, acceptance criteria, linked tickets, labels. If acli fails, ask the
user to paste the ticket content.

### 1b. Check for existing work

```bash
ls docs/TICKET-ID/ 2>/dev/null
git log --oneline --all | grep -i "TICKET-ID"
git branch -a | grep -i "TICKET-ID"
```

If `docs/TICKET-ID/` already has sub-ticket files, read them and ask: **resume or restart?**

### 1c. Codebase analysis with graphify

Invoke the Skill tool (`skill: "graphify"`) with the ticket title and acceptance criteria as
context. Ask it:
- Does this feature already exist (fully or partially)?
- Which files/modules are most relevant to this ticket?
- How is the closest analogous feature implemented (file paths, patterns)?
- What are the likely entry points: routes, screens, components, services?

Keep the graphify output — it informs the decomposition in Phase 2 and gets included in each
sub-ticket for the implementation sub-agents.

---

## Phase 2 — Sub-ticket Decomposition

Break the ticket into the smallest atomic units that can be worked on independently.

### Rules

**Atomicity**: One sub-ticket = one focused change to one area. A sub-agent should be able to
complete it in a single session without needing to know what other sub-agents are doing.

**Sizing — split finer instead of stacking agents**: One sub-ticket is always implemented by
exactly one sub-agent. So scale by splitting, not by adding agents. Split a sub-ticket further when
any of these is true:
- It would produce or grow a file past the 300-LOC limit → split along the natural module/file seam.
- It introduces more than one component → one component per sub-ticket (mirrors the one-component-per-file rule).
- It spans more than one area (e.g. a service AND a screen AND a hook) → one sub-ticket per area.
- Its acceptance criteria cover unrelated concerns → one sub-ticket per concern.
Prefer more small, parallel-safe sub-tickets over a few large ones — but do not split below a
meaningful unit of work (no sub-ticket for a one-line change). Split where the seams already are.

**Non-conflict**: Sub-tickets that run in parallel MUST NOT touch the same files. If two tasks
need the same file, make one depend on the other (sequential), or restructure them.

**Self-contained**: Each sub-ticket includes enough context that a sub-agent starting cold can
implement it without reading any other sub-ticket.

**Dependency ordering**: Mark sequential dependencies explicitly. Parallel-safe sub-tickets will
be spawned together.

### Sub-ticket file format

Save each to `docs/TICKET-ID/N.md`:

```markdown
# Sub-ticket N: [Short imperative title]

## Ticket context
[One paragraph summarizing the parent ticket's goal — so the sub-agent understands why this work matters]

## Codebase context
[From graphify: relevant file paths, function signatures, existing patterns to follow]

## Task
[Precise description of what to implement. Be specific: file paths, function names, component names,
prop shapes. Enough that a developer who has never seen this codebase could implement it correctly.]

## Acceptance criteria
- [ ] Specific, testable criterion
- [ ] Another criterion

## Files to modify
- `path/to/file.ts` — describe the change

## Files to create
- `path/to/new.ts` — describe the purpose

## Must NOT touch
[Files owned by other sub-tickets — explicit conflict prevention]

## Depends on
Sub-ticket N (wait for it to complete) — OR — none (parallel-safe)

## Similar pattern reference
[From graphify: where the closest analogous code lives, so the sub-agent can follow the same style]
```

### Index file

Also create `docs/TICKET-ID/README.md`:

```markdown
# TICKET-ID: [Ticket title]

## Sub-tickets

| # | Title | Parallel group | Depends on |
|---|-------|---------------|------------|
| 1 | ...   | A             | —          |
| 2 | ...   | A             | —          |
| 3 | ...   | B             | 1, 2       |

## Execution order
- **Group A** (parallel): 1, 2
- **Group B** (parallel, after A): 3
```

### User confirmation

Show the decomposition to the user. Explain: what each sub-ticket does, which run in parallel,
which are sequential. **Wait for confirmation before proceeding to Phase 3.**

If the user wants to adjust the breakdown, revise the files and re-confirm.

---

## Phase 3 — Implementation

Spawn a sub-agent for each sub-ticket. Parallel-safe sub-tickets launch together; wait for each
dependency group before spawning the next group.

### Rules for implementation

Every implementation sub-agent MUST follow these. They are non-negotiable and go into each
sub-agent prompt:

1. **No file bigger than 300 lines of code.** Split into smaller modules before crossing it.
2. **No component duplication.** Reuse an existing component before writing a new one.
3. **One component per file.** Never put two components in the same file.
4. **Use `useState` and `useFetch` hooks** for local state and data fetching.
5. **No over-complicated functions.** Always check with `/ponytail` (invoke the Skill tool,
   `skill: "ponytail"`) — follow its verdict to know whether a function is good. Simplify until it
   passes.
6. **If anything is not 100% clear, use `/graphify`** (invoke the Skill tool, `skill: "graphify"`)
   to get clarity from the codebase, and if it is still unclear **ask the user** before
   implementing. Never guess.

### Sub-agent prompt template

```
You are implementing sub-ticket N for [TICKET-ID].

Step 1 — Read your task:
  docs/TICKET-ID/N.md

Step 2 — Get implementation context:
  Invoke the Skill tool (skill: "graphify") with your specific task description to get deep
  implementation detail. Read the "similar pattern reference" files identified in your sub-ticket.

Step 3 — Implement:
  Follow the task description exactly. Match existing code style and patterns.
  Touch only the files listed under "Files to modify" and "Files to create".
  Do NOT touch files listed under "Must NOT touch".
  Do not create test files.

  Follow these rules — non-negotiable:
    - No file bigger than 300 lines of code. Split before crossing it.
    - No component duplication — reuse an existing component before writing a new one.
    - One component per file. Never two components in one file.
    - Use useState and useFetch hooks for local state and data fetching.
    - No over-complicated functions. Check each non-trivial function with /ponytail
      (Skill tool, skill: "ponytail") and follow its verdict; simplify until it passes.
    - If anything is not 100% clear, use /graphify (Skill tool, skill: "graphify") for clarity,
      and if still unclear, STOP and ask the user. Never guess.

Step 4 — Write a completion note:
  Save docs/TICKET-ID/N-done.md with:
  - What was implemented (summary)
  - Files changed (list with one-line description each)
  - Any deviation from the plan and why
  - Anything uncertain or that needs review

Step 5 — Commit your work:
  Stage only the files you own (listed under "Files to modify" and "Files to create") plus
  docs/TICKET-ID/N-done.md. Commit with the message:
    [TICKET-ID]: <sub-ticket title>
  Do NOT push. Do NOT open a PR. This commit is what makes the branch non-empty for the
  downstream review phase.
```

---

## Phase 4 — Verification

After all sub-agents complete, spawn a verification sub-agent:

```
Verification task for [TICKET-ID].

Original acceptance criteria:
[paste from ticket]

Sub-ticket completion notes:
[paste all docs/TICKET-ID/N-done.md contents]

Your job:
1. For each acceptance criterion, check whether it was actually implemented — read the code, don't
   trust the completion notes alone.
2. Produce a verdict for each criterion: DONE / PARTIAL / MISSING.
3. For PARTIAL or MISSING: implement the gap yourself if it's small.
4. For gaps too large to fix inline, write them to docs/TICKET-ID/gaps.md with details.
5. Stage and commit any fixes you made:
     [TICKET-ID]: verification fixes
```

### Build / type-check / lint gate

After verification (and its commit, if any), the branch must compile cleanly before Phase 5.
Run the project's standard checks — adjust commands to match this project's setup:

```bash
npm run typecheck 2>&1 | tail -30
npm run lint 2>&1 | tail -30
```

If either fails, spawn a fix sub-agent to resolve the errors, then re-run until clean. Do not
proceed to Phase 5 with a broken build.

---

## Phase 5 — Code Review

Invoke `/loush-pr-review` ONCE for the whole branch. Pass injected context so loush-pr-review
skips its human prompt:
- **Jira URL:** the ticket URL from Phase 0
- **Figma link:** the Figma link from Phase 0 (or "none")
- **Testing note for the reviewer:** "Functional testing is handled downstream by loush-test-cases.
  Absence of unit tests is 💭 (informational), not 🟡/🔴."

The `.loush/figma/` cache built in Phase 0 will be reused automatically.

After `/loush-pr-review` writes `.loush/review.md`, map each finding's file path to its owning
sub-ticket by matching against the "Files to modify" / "Files to create" lists in
`docs/TICKET-ID/N.md`. Fan out fix sub-agents, one per affected sub-ticket's file-set:

### Fix sub-agent prompt (one per affected sub-ticket)

```
Apply code review feedback for files owned by sub-ticket N ([TICKET-ID]).

Findings that affect these files:
[paste only the findings from .loush/review.md whose file paths match sub-ticket N's owned files]

Files you own:
[files from docs/TICKET-ID/N.md — "Files to modify" and "Files to create"]

Apply all actionable findings (🔴 blockers and 🟡 suggestions). Skip 💭 nits unless trivial.
Stage only your owned files and commit:
  [TICKET-ID]: review fixes for sub-ticket N — <brief description>
Do NOT push.
```

---

## Phase 6 — Testing

Before invoking loush-test-cases, confirm with the user that the dev server is running at the URL
captured in Phase 0 with the current branch's changes loaded. The tester sub-agents drive the live
app — they cannot start the server. Surface this explicitly: **"Dev server must be running at
[URL] before testing starts. Confirm when ready."** Wait for their reply.

Invoke `/loush-test-cases` ONCE for the whole ticket with injected context (skips the human
prompt for these three inputs):
- **Jira URL:** the ticket URL from Phase 0
- **Figma link:** the Figma link from Phase 0 (or "none"); `.loush/figma/` cache will be reused
- **Local dev URL:** the URL captured in Phase 0

**Human gate:** loush-test-cases Step 6 (test-plan approval) must not be auto-approved. Surface
the plan to the user and wait for their confirmation before tester sub-agents are spawned.

---

## Phase 7 — Summary Report

Generate `docs/TICKET-ID/SUMMARY.md`:

```markdown
# [TICKET-ID]: [Ticket Title] — Implementation Summary

## What was implemented
[2-3 sentence plain-language description]

## Sub-tickets
| # | Title | Files changed | Status |
|---|-------|---------------|--------|
| 1 | ...   | ...           | ✅ Done |

## Key changes
- `path/to/file.ts` — [what changed and why]

## Acceptance criteria coverage
| Criterion | Status |
|-----------|--------|
| ...       | ✅ Done / ⚠️ Partial / ❌ Missing |

## All files changed
[Sorted list of every modified/created file]

## Known gaps / follow-up
[Anything that couldn't be automated, needs manual QA, or was flagged by verification]
```

---

## Error handling

| Situation | Action |
|-----------|--------|
| `acli` fails | Ask user to paste ticket content manually |
| graphify finds no relevant context | Proceed with ticket description; note it in sub-tickets |
| Sub-agent reports file conflict | Pause, revise the decomposition, re-confirm with user |
| Verification finds major gaps | Fix before PR review; update sub-ticket done files |
| loush-pr-review or loush-test-cases asks a question | Answer automatically for Jira URL, Figma link, or dev URL — already captured in Phase 0. Do NOT auto-answer Figma OAuth (requires user) or the test-plan approval checkpoint (requires user). |

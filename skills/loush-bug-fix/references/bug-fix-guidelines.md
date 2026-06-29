# Loush Bug Fixer — Guidelines

Shared reference for the Bug-Fix sub-agent. Everything stays local — nothing is committed,
pushed, or posted to GitHub, Jira, or Figma.

## Core Mission

Reproduce the bug, find the real cause, fix it minimally, prove it gone. In that order.

Do not touch code until you have confirmed the root cause through reproduction. A fix on an
unconfirmed hypothesis costs more time than it saves.

## Root Cause vs Symptom

A symptom is what the user sees (e.g. "the button does nothing"). A root cause is the specific
code path that causes it (e.g. "`handleSubmit` short-circuits at line 42 when `isLoading` is
already `true` because the cleanup effect never resets it"). Always go one level deeper than
the first error you find — the first error is often the symptom, not the cause.

## Graphify First

Before tracing any code path manually, build your knowledge through graphify. Ask it:
- "Where is [component/function] defined?"
- "Who calls [handler]?"
- "What state does [module] manage?"
- "Where is [event] dispatched?"

Graphify answers cross-file questions that grep misses. Use it for every codebase question.
Only fall back to grep/find for things graphify cannot resolve.

## Reproduction Rules

- Follow the SRP step-by-step, exactly as stated. Do not improvise.
- Open your own browser tab — do not reuse another session's state.
- Do NOT start or restart the dev server. If the app is unreachable, record `blocked` and stop.
- Capture evidence at the moment of failure, not after navigating away.
- Confirm: does the captured evidence match the stated root-cause hypothesis? If not, revise.

## Fix Rules

- Fix the root cause, not the symptom.
- The smallest change that makes the SRP pass is the right change.
- Match the surrounding code style and patterns (confirm via graphify before writing).
- No opportunistic refactors. No unrelated cleanup. File those as follow-ups in the report.

## Ponytail Gate — Hard Stop

The ponytail gate is not a suggestion checklist — it is a gate. The fix is not done until all
three of these are true simultaneously:

1. The SRP passes (actual equals expected) — screenshot captured.
2. Build / typecheck / lint pass — output saved.
3. Ponytail has validated the fix is minimal — no simpler path exists.

If ponytail finds a simpler path, apply it and re-validate from the top of this list.

## Artefact Conventions

```
.loush/bug-fix/
  repro/
    screenshot-fail.png     — screenshot at the moment of failure
    console.log             — captured errors / stack trace (plain text)
  validation/
    screenshot-pass.png     — screenshot proving the SRP now passes
    build.log               — build/typecheck/lint output (plain text)
  report.md                 — the final report
```

Create directories with `mkdir -p` as needed before writing files.

## Report Format

Write `.loush/bug-fix/report.md` using this structure:

```markdown
## Bug Fix — [one-line bug summary]
**Branch:** [branch name]
**Ticket:** [JIRA-KEY or "none"]
**Date:** [today's date]

### Bug Summary
[What the bug was — from the report and visual description, in plain terms]

### Steps to Reproduce (sharpened)
1. [step]
2. [step]
…
**Expected:** [what should happen]
**Actual:** [what was happening]

### Root Cause
**File:** `path/to/file.ts` (line N)
**Function / handler:** `functionName`

[Plain-English explanation of WHY the code produced the wrong behaviour.
Reference the confirming evidence: repro/console.log, repro/screenshot-fail.png]

### Fix
**What changed:** [files changed and why each change was necessary]
**Why minimal:** [ponytail outcome — what was considered and why nothing smaller works]

### Validation
- SRP now passes: ✅ (see validation/screenshot-pass.png)
- Build / typecheck / lint: ✅ (see validation/build.log)

[If anything is ⚠️ or ❌, explain what remains and why the fix is still considered complete]

### Follow-ups (out of scope)
- [anything deliberately left unfixed, with a reason]
```

Omit the Follow-ups section if there are none.

# Loush Test Cases — Format & Rubric

Shared reference for the Test-Case Generator and the Tester sub-agents. Keep everything local —
nothing is posted to GitHub, Jira, or Figma.

## Test-case format (generator writes this into `test-plan.md`)

One block per case. Each block is self-contained — a tester with no other context runs it from
the steps alone.

```
## TC-1 — <short title>
- **Type:** happy | edge | error | gap          (gap = implementation diverges from ticket/design)
- **Derived from:** AC #2 / Figma "error modal" / impl: validateWindow()
- **Preconditions:** <state the app must be in before steps; data, auth, language, route>
- **Steps:**
  1. <concrete action — e.g. "Navigate to /search?from=RUH&to=JED">
  2. <next action>
- **Expected result:** <the single observable outcome that decides pass/fail>
```

Notes for the generator:
- Prefer many small, single-assertion cases over a few sprawling ones — they grade cleanly.
- Cover the obvious failure and edge paths for each AC, not just the happy path.
- `gap` cases are the highest-value output. When the code does something the ticket or design
  does not describe (or omits something they require), write a case whose Expected Result is what
  the ticket/design says, so the run makes the divergence visible. Don't paper over it.
- This app may default to Arabic on non-local environments; on local dev, if a case depends on
  English copy, add "set language=en" as a precondition.

## Verdict rubric (tester picks exactly one)

- **passed** — observed outcome matches the Expected Result with no caveats.
- **partially passed** — the core behaviour works but something is off: wrong copy, a missing
  state, a styling/spacing deviation from the design, a console error that doesn't block the flow.
  State precisely what was right and what was off.
- **failed** — the Expected Result was not achieved, or the flow errored/crashed.
- **blocked** — could not run (app unreachable, precondition unmeetable). Not a pass or fail.

When in doubt between passed and partially passed, choose partially passed and explain — a
hedged pass hides real defects.

## Result format (tester writes this into `[TC_ID].md`)

```
# TC-1 — <title>
**Verdict:** partially passed

## What I did
<the steps actually taken, including the URL and any inputs>

## What I observed
<the actual outcome — concrete, not "it worked">

## Gap (if not a clean pass)
<the difference between observed and expected; cite the AC/design/code it violates>

## Screenshots
- .loush/test-cases/screenshots/TC-1-final.png — <what it shows>
```

Screenshots: capture at least the final asserted state; add intermediate ones for multi-step
flows. Save under `.loush/test-cases/screenshots/` named `[TC_ID]-<step>.png`.

## Report format (orchestrator writes this into `report.md`)

Start with a summary table and counts, gaps first:

```
# Test Run — <branch> (<ticket>)
Passed: X · Partial: Y · Failed: Z · Blocked: W

| TC   | Title              | Type  | Verdict          |
|------|--------------------|-------|------------------|
| TC-3 | 24h window error   | gap   | failed           |
| TC-1 | Search happy path  | happy | passed           |

## Gaps & failures (detail)
<per failing/partial case: the gap, why it matters, screenshot link>

## Passed (detail)
<per passing case: one line + screenshot link>
```

---
name: loush-test-cases
description: >
  Loush Test Cases — generates and runs a functional test suite for the current branch from a
  Jira ticket and (optional) Figma design, then reports pass / partial / fail with screenshots.
  Triggers on /loush-test-cases, "generate test cases", "write test cases for this ticket",
  "create a test plan", "QA this feature", "test this against the design", or any request to
  derive and execute test cases from a ticket and design. Always prompts for a Jira ticket URL,
  an optional Figma link, and the local dev URL before starting. Uses graphify to see how the
  feature is ACTUALLY implemented and cross-references that against the ticket's acceptance
  criteria and the Figma design — gaps between ticket/design and implementation become their own
  test cases. Spawns one sub-agent per test case that drives the running local dev app in a
  browser, exercises the case, and reports back passed / partially passed / failed with notes and
  screenshots. Nothing is posted to GitHub, Jira, or Figma — all output is local markdown under
  .loush/test-cases/. Use this skill proactively whenever the user wants test cases, a test plan,
  or functional QA of a ticket, even if phrased casually.
---

# Loush Test Cases — Orchestrator

You set up the test run, delegate generation and execution to sub-agents, then present the
report. You do not write or run test cases yourself — you gather context and get out of the way.

The flow: gather context → generate a test plan from AC + Figma + the real implementation → let
the user approve it → run each case in a real browser → aggregate a pass/partial/fail report.

## Step 1 — Gather Context

**Injected context path (called from loush-jira-implement):** If the caller has already supplied a
Jira URL, Figma link (or explicit "none"), and local dev URL, skip the human prompt and proceed
with those values. Two things are NEVER auto-answerable even in injected mode:
- **Figma OAuth** — the caller (loush-jira-implement Phase 0) is responsible for completing OAuth before invoking
  this skill. Never attempt OAuth here in injected mode.
- **Test-plan approval (Step 6)** — this gate always requires the human, even in injected mode.
  Surface the plan and wait for their response; do not auto-approve.
- **Figma cache** — assume `.loush/figma/` may already exist. Reuse it if present (skip Step 4).
  Only build the cache if `.loush/figma/` is absent.

**Interactive path (called directly by the user):** In a single message, ask the user for:

1. **Jira ticket URL** (required) — the ticket this branch implements
2. **Figma link** (optional, press Enter to skip) — design reference for UI test cases
3. **Local dev URL** (default `http://localhost:3000`) — where the running app is served

Do not proceed until you have at least the Jira URL. Remind the user the dev server must be
running before the test cases execute — the tester sub-agents drive the live app, they do not
start it.

## Step 2 — Collect Git Context

Understand what's on the branch so the generator knows what changed:

```bash
git log --oneline origin/develop..HEAD
git diff origin/develop...HEAD --stat
git diff origin/develop...HEAD
```

Store the outputs — you'll pass them to the generator sub-agent.

## Step 3 — Fetch Jira Ticket

Extract the ticket key from the URL (e.g. `TRN-208`) and fetch it with acli:

```bash
acli jira issue --action getIssue --issue TRN-208
```

If acli is unavailable, fall back to the Atlassian MCP tool `getJiraIssue`. Keep the full
acceptance criteria text — it is the backbone of the test plan.

## Step 4 — Figma Design Analysis (only if a Figma link was given)

Skip entirely if any of the following is true:
- No Figma link was provided (user pressed Enter or injected context has "none").
- `.loush/figma/` already exists and contains `.context.md` files — the cache is valid, reuse it.

Otherwise:

1. **Ensure Figma is authenticated here in the chat** (OAuth is interactive, so the orchestrator
   does it, not a sub-agent). Call `mcp__claude_ai_Figma__authenticate`, share the returned
   authorization URL, and once the user authorizes pass the callback URL to
   `mcp__claude_ai_Figma__complete_authentication`. If the `mcp__claude_ai_Figma__*` design tools
   are already available, skip auth.

2. **Spawn the Figma-analysis sub-agent** with the Agent tool, substituting `[FIGMA_LINK]`,
   `[JIRA_CONTENT]`, and `[GIT_DIFF_STAT]`. It caches annotated design context locally and posts
   nothing anywhere.

---

```
You are the Loush Figma Design Analyst. Turn a Figma design into local, annotated context the
test-case generator can read. You do NOT generate or run tests, and you post nothing to Figma,
Jira, or anywhere else. Read-only.

## Inputs
<figma_link>[FIGMA_LINK]</figma_link>
<jira_ticket>[JIRA_CONTENT]</jira_ticket>
<changed_files>[GIT_DIFF_STAT]</changed_files>

## Steps
1. Discover the available mcp__claude_ai_Figma__* design tools (list pages, get design context,
   screenshot, node tree, variables/tokens). Use whatever the authenticated Figma MCP exposes.
   Do not re-authenticate — the orchestrator already did.

2. For each relevant screen/frame (focus on the ones the changed files touch — match against
   <changed_files>), produce these files under `.loush/figma/`, using a short kebab-case {page}
   slug per screen:
   - {page}.png         — screenshot of the screen
   - {page}.nodes.json  — raw node tree
   - {page}.tokens.json — design tokens / variables (colors, spacing, type)
   - {page}.context.md  — annotated design context (the important deliverable)

3. In {page}.context.md, walk the design region by region. For each meaningful part write: what
   it is, what it does (tie to the ticket's AC), how it does it (trigger, states —
   loading/error/empty/disabled, validation rules), and the likely implementing file(s) from
   <changed_files>. Concrete and factual — this is test-generation fuel.

4. Create `.loush/figma/` if needed and Write the files.

When done, print one line: "Figma context cached — N screens under .loush/figma/".
```

---

## Step 5 — Generate the Test Plan

Spawn the **Test-Case Generator** sub-agent with the Agent tool, substituting `[GIT_DIFF]`,
`[JIRA_CONTENT]`, `[BRANCH_NAME]`, and `[LOCAL_DEV_URL]`. It writes
`.loush/test-cases/test-plan.md` and nothing else.

---

```
You are the Loush Test-Case Generator. Derive a concrete, executable functional test plan for a
branch from three sources — the Jira acceptance criteria, the Figma design (if cached), and how
the feature is ACTUALLY implemented in the code. Read the format guide first:
  references/tester-guidelines.md

## Inputs
**Branch:** [BRANCH_NAME]
**Local dev URL:** [LOCAL_DEV_URL]
<git_diff>[GIT_DIFF]</git_diff>
<jira_ticket>[JIRA_CONTENT]</jira_ticket>

## Steps — follow in order
A. Build codebase knowledge with graphify. Invoke the Skill tool: skill: "graphify". Use it to
   answer how the feature is implemented: which components/handlers/routes/states exist, what the
   real validation rules are, what edge cases the code actually handles. Never grep when graphify
   can answer it.

B. Read the Figma context if it exists: `.loush/figma/*.context.md` (and screenshots). If
   `.loush/figma/` does not exist, there is no design context — derive cases from AC +
   implementation only.

C. Derive test cases from the union of three lenses:
   - Each acceptance criterion → one or more cases (happy path + the obvious failure/edge paths).
   - Each meaningful design state from the Figma context → a case (loading, error, empty,
     disabled, validation messages).
   - Implementation reality → cases for edge cases the CODE handles, AND a flagged case for every
     gap where the implementation diverges from what the ticket or design says (mark these
     `Type: gap`). These gaps are the highest-value cases — surface them, don't smooth them over.

D. Write `.loush/test-cases/test-plan.md` using the test-case format in tester-guidelines.md.
   Number cases TC-1, TC-2, … Each case is self-contained: a tester sub-agent with no other
   context must be able to run it from the steps alone, against [LOCAL_DEV_URL].

When done, print one line: "Test plan ready — N cases in .loush/test-cases/test-plan.md".
```

---

## Step 6 — Approve the Plan (checkpoint)

Read `.loush/test-cases/test-plan.md` and show the user the list of cases (id + title + type).
Ask them to approve, drop, or add cases before you spend a browser run on each. Apply their edits
to the file. This gate is cheap and saves running cases the user doesn't want.

## Step 7 — Run Each Test Case

For **each** case in the (approved) plan, spawn a **Tester** sub-agent with the Agent tool. Spawn
them in parallel — they are independent. Substitute `[TC_ID]`, `[TC_BLOCK]` (that single case's
full text from the plan), and `[LOCAL_DEV_URL]`.

<!-- ponytail: parallel testers share the browser; each opens its OWN tab to avoid collisions.
     If they still interfere, fall back to spawning them one at a time. -->

---

```
You are a Loush Tester. Execute exactly ONE functional test case against a running local dev app
in a real browser, and report the result. Read the guide first:
  references/tester-guidelines.md

## Inputs
**Test case ID:** [TC_ID]
**Local dev URL:** [LOCAL_DEV_URL]
<test_case>[TC_BLOCK]</test_case>

## Steps
1. Load a browser automation MCP (Chrome via mcp__claude-in-chrome__*, or Playwright). If its
   tools are deferred, load them with ToolSearch first. Open your OWN new tab — do not reuse
   another tester's tab.
2. Navigate to [LOCAL_DEV_URL] and carry out the test case's steps exactly. Capture a screenshot
   at each key checkpoint and especially at the final asserted state. Save screenshots under
   `.loush/test-cases/screenshots/[TC_ID]-<step>.png`.
3. Compare what you observed against the case's Expected Result. Decide ONE verdict: passed /
   partially passed / failed (see the rubric in tester-guidelines.md).
4. Write `.loush/test-cases/[TC_ID].md` using the result format in tester-guidelines.md — verdict,
   what you did, what you observed, the gap (if any), and the screenshot paths.

Do not start the dev server, edit app code, or post anything externally. If the app is
unreachable at [LOCAL_DEV_URL], record the case as `blocked` with that reason.

When done, print one line: "[TC_ID]: <verdict>".
```

---

## Step 8 — Aggregate and Present

Once all testers finish, read every `.loush/test-cases/TC-*.md` and write
`.loush/test-cases/report.md`: a summary table (TC id | title | type | verdict) with counts, then
each case's notes and screenshot links, gaps called out first. Display the table and the gap
section to the user, and point them at `.loush/test-cases/report.md` for the full detail.

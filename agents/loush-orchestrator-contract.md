---
name: loush-orchestrator-contract
description: >
  Shared conventions and orchestrator responsibilities for the loush agent suite.
  This is NOT an agent. It is the contract the four orchestrators
  (loush-pr-review, loush-test-cases, loush-jira-implement, loush-bug-fix)
  must honour so the worker agents compose safely. Every worker agent references
  this file. Read it before editing any orchestrator.
---

This file fixes the cross-agent failure modes that live above the single-agent layer.
Worker agents implement their half of each contract; orchestrators implement the other half.

## 1. `.loush/` lifecycle and cache invalidation

The orchestrator OWNS `.loush/`. At the start of every flow it MUST:

1. If `.loush/meta.json` exists and its `branch` + `head_sha` + `figma_node_id` + `figma_version`
   all match the current run, the caches under `.loush/` are valid — reuse them.
2. Otherwise wipe `.loush/` (`rm -rf .loush`) and recreate it empty.
3. Write `.loush/meta.json`:

   ```json
   {
     "ticket_id": "TRN-208",
     "branch": "feature/trn-208",
     "head_sha": "<git rev-parse HEAD>",
     "figma_link": "https://figma.com/...   | none",
     "figma_node_id": "1:234 | null",
     "figma_version": "<Figma version id> | null",
     "flow": "pr-review | test-cases | jira-implement | bug-fix",
     "created_at": "<iso8601>"
   }
   ```

Worker agents NEVER write `meta.json` and NEVER wipe `.loush/`. `figma-analyst` reads
`meta.json` to decide whether its cache is valid (existence alone is not validity).

## 2. Variant awareness (A/B / multi-variant tickets)

When a ticket is an A/B test or otherwise asks for multiple intentional variants of one
component, the orchestrator MUST pass variant context to every agent that applies the
"no duplication" or ponytail "does this need to exist?" rules.

Format — a `VARIANT_CONTEXT` block (passed to implementor / review-fixer / verifier) and a
`## Variants` section in the parent ticket (read by figma-analyst / test-generator):

```
VARIANT_CONTEXT:
  is_variant_ticket: true
  base_component: CTAButton
  variants: [control, variant-a, variant-b]
  assignment: useExperiment("trn-208-cta") -> bucket
  exposure_event: "cta_exposed"
```

Rule for ALL agents: **a declared variant is intentional duplication.** The
no-component-duplication rule and ponytail's "does this code need to exist?" rung DO NOT
apply to a component/file that `VARIANT_CONTEXT` marks as a variant. Agents must create,
keep, and test each variant separately; they must NOT reuse, merge, or collapse declared
variants. If `is_variant_ticket` is false or absent, the normal dedup/ponytail rules apply.

## 3. Git isolation for parallel implementors (Phase 3 of jira-implement)

Parallel agents MUST NOT share a single git index. The orchestrator:

1. Creates one `git worktree` per sub-ticket on its own branch:
   `git worktree add ../wt-<ticket>-<N> -b <ticket>/sub-<N> <integration-base>`
2. Passes that path as `WORKTREE_PATH` to the implementor. The implementor does ALL work
   and commits INSIDE its worktree (separate index — no lock contention).
3. After an implementor finishes, the orchestrator integrates its branch onto the
   integration branch in **topological order** (see §4), serially, resolving any conflict.
4. Removes the worktree (`git worktree remove`).

If worktrees are unavailable in the environment, the fallback is: implementors do NOT commit;
each writes only `N-done.md`, and the orchestrator stages each sub-ticket's owned files and
commits them **serially** with pathspec commits (`git commit -- <owned files>`).

## 4. Topological scheduling for sub-ticket dependencies

The orchestrator computes a dependency DAG from each sub-ticket's "Depends on" field and
launches implementors so that a sub-ticket starts only after every dependency's branch has
been integrated into its worktree base. Independent sub-tickets run in parallel; dependent
ones are serialised. An implementor that finds a declared dependency missing from its
worktree STOPS and reports — it never proceeds on a guess.

## 5. Dev-server lifecycle

The orchestrator OWNS the running app for `loush-test-cases` and `loush-bug-fix`:
it starts the server, waits for health, passes `LOCAL_DEV_URL` / `REPRO_METHOD`, and tears
it down at the end. Worker agents NEVER start the dev server and record `blocked` if the URL
is unreachable.

## 6. Tester data isolation (Phase 4 of test-cases)

Parallel testers share one backend. To avoid cross-contamination:

- `test-generator` tags every case `**Mutates:** yes | no` (does it create/modify shared
  server state?).
- The orchestrator runs all `Mutates: no` cases fully in parallel, and **serialises**
  `Mutates: yes` cases (or gives each a fresh isolated dataset).
- Each tester receives a unique `DATA_NAMESPACE` (e.g. `tc3-<runid>`) and prefixes any data
  it creates with it, so artifacts never collide.

## 7. The pr-review → jira-implement bridge

`loush-review-fixer` (jira-implement Phase 5) consumes `.loush/review.md`, which is produced
by `loush-code-reviewer` inside `loush-pr-review`. The jira-implement orchestrator MUST
invoke `loush-pr-review` as Phase 4.5 (after verification, before fixers) so that a FRESH
`review.md` exists, generated against the current `head_sha`. Phase 5 must refuse to run if
`review.md` is missing or its `head_sha` (recorded in the review header) does not match the
current HEAD.

## 8. Finding scope and ownership

`code-reviewer` tags every finding with a machine-parseable scope so findings can be routed:

- `Scope: file` + an explicit `File:` path → routed to the review-fixer that owns that file.
- `Scope: cross-file` + a `Files:` list → routed to a single coordinating pass, never split
  across fixers.
- `Scope: global` (architectural, no single file) → routed to the global-findings pass.

The orchestrator routes `file` findings to the owning sub-ticket's `review-fixer`. All
`cross-file` and `global` findings are handled by ONE pass run by `loush-verifier`
(re-invoked) or the orchestrator itself — never silently dropped. Each review-fixer writes
the findings it skipped to `.loush/review-fixes/[N]-skipped.md`; the orchestrator reads these
and ensures every skipped finding is picked up by the coordinating pass.

## 9. Final build gate

After ALL Phase 5 review-fixers finish, the orchestrator MUST re-run the build gate
(typecheck + lint, same as `loush-verifier` Step 5) on the integrated tree and block until
it passes. Review fixes routinely reintroduce type/lint errors; nothing downstream catches
them otherwise.

## 10. Skill availability (graphify / ponytail)

`graphify` and `ponytail` are required skills. If either is unavailable at runtime, the
orchestrator surfaces this once; each worker agent has a defined fallback (grep/glob for
graphify; manual minimality judgement for ponytail) and records in its output that it ran
degraded. Agents never silently stall on a missing skill.

## 11. Figma expectation check

If `meta.json.figma_link` is not `none` but `.loush/figma/` contains no `.context.md` files,
that is an ERROR, not a skip: the design was expected but never analysed (analyst failed or
was skipped). `code-reviewer` and `test-generator` must treat this as blocking and report it,
rather than silently writing "No Figma context — skipped."

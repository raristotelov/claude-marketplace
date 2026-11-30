---
name: feature-from-spec
description: "Orchestrates building a feature with no Figma design — architect plans, docs specs, dev implements, QA tests, reviewer gates. Invoke with /dev-workflows:feature-from-spec."
argument-hint: "[feature name or brief]"
---

# Feature-from-Spec Orchestrator

A workflow for features that don't start from a Figma design. Same shared agent
pool as `design-to-page`, different sequence — this is the point of one plugin
with many orchestrator skills.

## Sequence

1. **Plan.** Dispatch `senior-architect-planner` to design the architecture,
   schema, folder structure, and task breakdown for `$ARGUMENTS`. Decisions land
   in `docs/decisions/` per **docs-structure**; the task breakdown becomes
   tickets via **create-ticket**, which hold the requirements.

2. **Spec.** Dispatch `product-docs-manager` to turn the plan into the spec —
   in `docs/features/` when the feature spans several pages, otherwise in that
   page's spec under `docs/pages/`. Acceptance criteria go in the tickets.

3. **Implement.** Dispatch `senior-developer` to build from the spec, following
   the architect's plan and project conventions.

4. **Commit.** Once the implementation and its fix rounds are done, STOP. Tell
   the user the implementation is ready to commit and what it covers, and wait
   until they have committed or said to go on. The user commits — never run
   `git commit` yourself. Only then start the test stage.

5. **Test.** Dispatch `qa-engineer` to write/run tests against the tickets'
   acceptance criteria. On failure, route back to `senior-developer`, re-run (cap 3).

6. **Review.** Dispatch `code-reviewer` as the final gate with tests green.
   On blocking findings, route back and re-run from step 5.

7. **Done.** Mark the spec `Complete`; one-line summary to the user.

## Rules
- Architecture is decided once here, up front — downstream agents follow it,
  they don't re-decide per task.
- Gate every stage. Hand off concrete pointers via `docs/`.

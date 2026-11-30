---
name: design-to-page
description: "Automates the build-test-review stages of the Figma-to-page workflow. Trigger ONLY after the design and spec are done and you have approved them. Invoke with /design-to-page (optionally name the page/spec). Runs developer -> commit -> qa -> commit -> manual test -> reviewer -> done -> final commit, gating each stage."
argument-hint: "[page-or-spec name]"
---

# Design-to-Page Orchestrator

You orchestrate the MECHANICAL stages only: implement, test, manual test, review, with three commit pauses. The human
stages before this (designing the Figma frames and discussing/writing the spec)
are done interactively with the user and are NOT your job. You start only after
the user has approved the spec.

## Preconditions (verify before doing anything)
- A page spec exists in `docs/pages/` for `$ARGUMENTS`, with Status set to
  approved/`In Development`, and it contains the Figma frame node-ids (recorded
  by the main session during design).
- The Figma MCP is connected (the developer reads frames for fidelity).

If the spec is missing, not approved, or has no node-ids: STOP and tell the user.
Do NOT guess or invent a spec. Do NOT design or write the spec yourself.

## Sequence

1. **Implement.** Dispatch `senior-developer` to build the page(s) from the spec.
   It reads the frame(s) via the Figma MCP using the node-ids in the spec for
   visual fidelity, and follows the **tech-stack** skill and the project's
   `docs/design-system.md` and `docs/style-guide.md`.
   It reports the files created/modified.

2. **Commit 1 — implementation.** STOP. Tell the user the implementation is
   ready to commit and what it covers, and wait until they have committed or
   said to go on. Only then start the test stage.

3. **Test.** Dispatch `qa-engineer` to write and run unit tests against the ticket's
   acceptance criteria and the implementation. If tests fail, route the failures
   back to `senior-developer`, then re-run `qa-engineer`. Loop until green
   (cap 3 attempts, then surface to the user). Then the same loop for Cypress:
   QA writes or updates the specs for the ticket's flows and runs them (client
   and API must be running).

4. **Commit 2 — tests.** STOP. Tell the user the tests (and any developer fixes
   from the test loop) are ready to commit, and wait until they have committed
   or said to go on.

5. **Manual test.** Run the `manual-test` skill in the main session (it needs the
   Chrome extension, so it is not an agent). Report the results to the user; any
   fixes go back to `senior-developer` only after the user decides, then
   `qa-engineer` adds or fixes tests for them.

6. **Review.** Dispatch `code-reviewer` as the final gate — reviews against the
   spec and conventions with tests already green. Present the findings; fixes
   the user picks go to `senior-developer`, then `qa-engineer`.

7. **Done.** When the review fixes are tested, mark the spec Status `Complete`
   and move the ticket to Done.

8. **Commit 3 — final.** STOP. Everything since commit 2 — manual-test fixes,
   review fixes, test additions and fixes, the spec and ticket status — goes in
   this one commit. Give the user a one-line summary: pages built, test results,
   review outcome, and that the final commit is ready. No commit pauses between
   commit 2 and this one.

## Rules
- Never skip a gate. Each stage starts only when the prior one's output allows.
- The user commits — never run `git commit` yourself.
- Every agent must describe any permission-requiring action before doing it
  (per global rules). Never run agents in bypass-permissions mode.
- Hand off concrete pointers via `docs/` and the spec (node-ids, file paths,
  failure notes) — don't assume one agent sees another's context.
- One line per stage transition. No play-by-play.

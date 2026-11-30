---
name: manual-test
description: "Manual test of implemented work in the user's Chrome via the Claude in Chrome extension, so the user can watch it like a human tester. Runs after QA is green and before code review (step of /design-to-page), or on request with /manual-test."
argument-hint: "[ticket, page or flow to test]"
---

# Manual test

Run in the main session — agents don't have the Chrome extension. Test what the ticket and spec say was built; report, never fix.

## Setup

- Get the tab context first; use the app's tab in the session group, or open a new one.
- Use a throwaway test account that matches the project's Cypress test-account convention, so the Cypress cleanup removes it. Take the password from the project's test fixtures; never repeat it in chat.
- If the server code changed, make sure the user has restarted it.
- If something outside the app blocks clicks (e.g. a password-manager popup), stop and ask the user to dismiss it. Never interact with a password manager.

## Visible vs. JavaScript

- **Visible** — every user action under test: clicks, typing, opening popups, submitting. Batch them (`browser_batch`) with a screenshot at the end, so the run stays fast.
- **Files** — generate test files in the scratchpad and attach them with `file_upload` on the real file input. Its cap is 10 MB per call; only for larger files, inject the file with JavaScript.
- **JavaScript** — only for what a user doesn't do: building test data, measuring (sizes, computed styles, element rects), and reading what was sent (`read_network_requests`).

## What to check

- Every acceptance criterion the ticket marks as user-visible: happy path, validation errors, failure states, disabled/loading states.
- Layout against the Figma frames at each design canvas width plus the project's minimum width (see the project's `CLAUDE.md`). If the window can't be resized, load the page in a same-origin iframe at that width and measure.
- Anything that looks off while testing, even outside the ticket's scope — report it, don't fix it.

## Report

- Short: what passed, what failed with the measured evidence, and anything noticed outside scope.
- Mention any real data the run created (test account, uploads) and when it gets cleaned up.
- Fixes go through the user, as for any review finding.

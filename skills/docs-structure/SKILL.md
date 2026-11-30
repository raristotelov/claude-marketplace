---
name: docs-structure
description: "Layout and contents of a project's docs/ folder. Use when creating or updating project documentation, at project kickoff, or when deciding where a piece of information should live."
---

# Docs structure

```
docs/
├── README.md          # index of every doc below; project board number
├── tech-stack.md      # the project's confirmed stack (default per the tech-stack skill)
├── design-system.md   # Figma file link, page structure, canvases, CSS ranges, components
├── style-guide.md     # tokens — colours (Light/Dark if dark mode), typography, spacing
├── pages/<page>.md    # one short spec per page
└── decisions/<topic>.md
```

## Rules
- Update `README.md` whenever a doc is added, renamed or removed.
- `pages/` — added as each page is designed: route, components, fields and actions, errors, styling notes. Page specs carry a Status: Draft, Approved, In Development, Complete.
- `decisions/` — only when a decision's reasoning must be kept.
- `features/` — only for something spanning several pages.
- No `requirements/` — tasks hold requirements.
- `error-handling.md` and `error-messages.md` — only once there are real errors to describe.
- Write streamlined: short bullets, no filler, only what's been decided.

## Page spec template

```markdown
# <Page name>

**Status:** Draft | Approved | In Development | Complete
**Route:** `/<path>`
**Figma:** <frame name> — node-ids per canvas

<one line: what the page is for>

## Components
- `<View>` → `<Form>` …

## Fields and actions
- **Fields:** …
- **Actions:** … → what happens on success

## Errors
- <code> — where it shows. Behaviour and copy per the error docs, once they exist.

## Notes
- Only what the design can't show — behaviour, limits, edge cases.
```

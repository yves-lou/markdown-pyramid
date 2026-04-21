---
description: Gives Claude Code a predictable entry point to your project's markdown notes. Each layer summarises the one below it, so Claude can usually answer from the top without searching or opening deeper files, saves credits and keeps files you weren't working on safe from accidental edits.
when_to_use: When starting a new project, restructuring existing notes, or setting up a cost-aware CLAUDE.md loading rule. Also triggers on "how do I stop Claude from reading everything in my project" and similar cost/scope questions.
---

# markdown-pyramid

A three-layer structure for your project's `.md` files. Claude Code only opens the file it needs, so sessions stay cheap and the rest of your project stays safe from accidental edits.

## The three layers

1. **`INDEX.md`**: one page at the root of your notes. What the project is, what you're working on right now, and a list of the areas below. Rarely changes.
2. **`<area>/README.md`**: one per area of your project (e.g. `design/`, `features/`, `stack/`, `decisions/`). Summary of that area and a list of its pages. Updated as the area evolves.
3. **`<area>/<topic>.md`**: individual topic pages. One per concrete thing (a feature, a design decision, a stack choice). Named descriptively, no number prefix.

Each layer summarises the one below it. Most of the time Claude can answer from the top without opening anything deeper, which is where the savings come from.

## What to do when

Open only the file that matches what the user is asking for:

- **Setting this up in a new project** → open [structure.md](structure.md) and [integration.md](integration.md).
- **Writing a new entry, or updating a project** → open [workflow.md](workflow.md).
- **Curious what this looks like in practice** → open [example.md](example.md).
- **Asking how it saves credits, or about the `CLAUDE.md` rule** → open [integration.md](integration.md).
- **Asking "what's next", "what do we still need to do", or about backlog items** → open the project's `backlog/README.md` first. Only open a backlog item's own page if the user asks about that specific item.

If the user's intent is unclear, ask which of the above first. Opening several at once cancels out the whole point of this skill.

## Rules to follow every time

- **Stay in the layer you were asked about.** When working on a topic page, don't open sibling topic pages. When working on an area's `README.md`, don't open that area's topic pages unless the user explicitly asks about one.
- **Only update upward when asked.** Adding a new topic page? Update only that area's `README.md` with a one-line link. Leave `INDEX.md` alone unless the user says the project's focus or the areas have shifted.
- **Copy from `templates/` when a file doesn't exist yet.** Don't rebuild from memory: copying verbatim is cheaper and more consistent.
- **Preserve what's already there.** Edits add or amend; they never rewrite other files or flatten the pyramid. If an edit would touch files in another layer, ask the user first.
- **Archive, don't delete.** When an area or topic page is retired or superseded, move it to an `archive/` sibling at the root. Don't delete: move.

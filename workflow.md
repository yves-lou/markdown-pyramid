# workflow.md

How to add, update, and archive content inside a markdown-pyramid project. The rhythm that keeps the pyramid working, and keeps sessions cheap.

## The core rhythm

Three layers, one rule: touch the one you need, reflect the change upward only if the layer above now tells the wrong story.

1. Edit the thing you're working on (a topic page).
2. Update its area's `README.md` if (and only if) the change makes the one-line summary there inaccurate.
3. Touch `INDEX.md` only when the project's scope or focus has shifted.

Most sessions only touch layer 1. Some touch 1 + 2. Very few touch all three.

## Adding a new topic page

1. Identify which area it belongs to (design, features, stack, etc.). If none fits, add a new area instead (see next section).
2. Copy [`templates/topic.md`](templates/topic.md) as the starting point: don't rebuild from memory.
3. Name it descriptively: `contact-form.md`, `why-resend.md`, `colour-palette.md`. No number prefix unless you're in a journal-variant area.
4. Fill in the content.
5. Add a one-line entry for the new page in that area's `README.md`, with a link.

**Stop there.** Do not also update `INDEX.md` unless the user explicitly says the project's scope has shifted.

## Adding a new area

1. Create the folder: `notes/<area-name>/`.
2. Copy [`templates/area-readme.md`](templates/area-readme.md) into it as `README.md`.
3. Fill in what this area covers and list any existing pages.
4. Add a one-line entry for the new area in `INDEX.md`.

Adding an area *is* a scope change, so updating `INDEX.md` is appropriate here.

## Updating an existing topic page

Just edit the file. Don't automatically update the area's `README.md` unless:

- Its one-line summary of this page in the README is now wrong, or
- You've added new sections that materially change what the page covers.

Typos, tightening, wording changes don't need a README update.

## Updating an area's `README.md`

Usually happens when:

- A new topic page was just added (part of the add workflow above).
- A topic page was renamed or archived.
- The area's status has shifted (e.g. *in progress* → *shipped*).

If the change alters what `INDEX.md`'s one-liner says about this area, update `INDEX.md` too. Otherwise leave it alone.

## Archiving

When a topic page is superseded or an area is retired:

1. Move the file (or the whole area folder) to an `archive/` sibling at the root of the notes folder.
2. Remove the corresponding one-line entry from its parent's `README.md`.
3. If an entire area is archived, also remove it from `INDEX.md`.

Never delete. Move to archive instead. Git history preserves deletions too, but an archive sibling stays visible without running git commands.

## One-sentence version

Edit the file you're working on. Update the layer above only if its summary of that file is now wrong. Leave untouched layers untouched.

## What Claude should never do

- **Don't rewrite a sibling page for consistency.** ("I updated X, so I'll update Y to match." No. Ask the user first.)
- **Don't open multiple layers speculatively.** If the task is at the topic-page layer, stay there.
- **Don't delete files.** Always move to `archive/`.
- **Don't merge or consolidate topic pages** without explicit user direction.
- **Don't re-order or renumber existing entries** in journal-variant areas. New entries get the next number; past entries stay put.

## Working with the backlog

The `backlog/` area (optional, see [`structure.md`](structure.md)) is the only part of the pyramid that changes often. All other layers change slowly by design.

### Adding a new backlog item

1. Open `backlog/README.md`.
2. Add a bullet under the right priority section (P1 / P2 / P3).
3. If the item needs more than a sentence (a plan, a decision, dependencies), create a new page at `backlog/<item-slug>.md` using [`templates/backlog-item.md`](templates/backlog-item.md). Replace the bullet in the README with a one-line link to the new page.

### Updating priority

Move the item between priority sections inside `backlog/README.md`. That is the only place priority lives; don't also tag priority on the item's own page.

### Finishing an item

1. Remove the entry from the priority section in `backlog/README.md`.
2. Move the file (if it has its own page) into `backlog/archive/`.
3. Leave a one-line "Done [date]" note at the top of the archived file so the record is scannable.

Never delete. Always move to archive.

### Claude's rules for backlogs

- **"What's next" or "what do we still need to do"** → open only `backlog/README.md`.
- **A specific item's own page** → open only that page. Don't also open the rest of the backlog.
- **Marking an item done** → edit `backlog/README.md` and move the file to `archive/`. Don't also re-touch sibling areas.
- **No backlog duplicates in other areas.** If someone asks for "design todos", fetch them from the root backlog filtered by tag, not from a separate `design/TODO.md`.

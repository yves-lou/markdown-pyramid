# structure.md

What files to create, where they live, and what each one is for.

## The folder tree

Everything lives under a single notes folder at your project's root. Common names: `notes/`, `content/`, `docs/`. Pick one and stick with it.

```
notes/
├── INDEX.md
├── <area>/
│   ├── README.md
│   ├── <topic>.md
│   └── <topic>.md
├── <another-area>/
│   └── ...
└── archive/
    └── (superseded files and retired areas)
```

**An area is a concern of your project**: design, features, stack, decisions, integrations. One folder per concern. Inside it: a `README.md` that summarises the area, plus one markdown file per concrete topic within it.

## Example: a typical website project

```
notes/
├── INDEX.md
├── design/
│   ├── README.md                design system: palette, type, spacing
│   ├── colours.md
│   ├── typography.md
│   └── components.md
├── features/
│   ├── README.md                what the site does
│   ├── contact-form.md
│   ├── chat-widget.md
│   └── daily-report.md
├── stack/
│   ├── README.md                how it's built and deployed
│   ├── hosting.md
│   ├── database.md
│   └── env-vars.md
└── decisions/
    ├── README.md                architectural + vendor choices, with reasons
    ├── why-resend.md
    └── why-docker-compose.md
```

Don't force every project into the same areas. Pick the areas your project actually has. A portfolio site might only need `design/` and `content/`. A SaaS might add `auth/`, `billing/`, and `onboarding/` as their own areas.

## What each file is

### `INDEX.md`: the top of the pyramid

One page at the root of your notes. Contains:

- **What the project is** (1–3 sentences).
- **Current focus**: what you're actively working on right now.
- **List of areas**: one line each, pointing at each area folder.

That's it. It does not list topic pages. It does not hold decisions. It rarely changes, only when the project's scope or focus shifts, or a new area is added.

Template: [`templates/index.md`](templates/index.md).

### `<area>/README.md`: the middle layer

One per area. Contains:

- **What this area covers** (1–3 sentences).
- **Status**: what's current, what's next, anything in flux.
- **List of topic pages**: each with a one-line summary.

This is the file Claude reads most often when working on a given concern. If it's written well, most questions about that area get answered without opening a topic page.

Template: [`templates/area-readme.md`](templates/area-readme.md).

### `<area>/<topic>.md`: individual topic pages

One per concrete thing: a feature, a design decision, a stack choice, a third-party integration. Contains:

- **What it is**: the thing itself.
- **How it works**: details, APIs, dependencies, relevant file paths.
- **Open threads**: what's unfinished or still in question.

Topic pages can be rewritten as things change. They're reference material, not a log.

Template: [`templates/topic.md`](templates/topic.md).

## Naming conventions

### Area folders

Lowercase, single word or hyphenated: `design`, `features`, `stack`, `decisions`, `integrations`, `data-model`, `auth`.

### Topic files

Lowercase, hyphenated, descriptive: `contact-form.md`, `why-resend.md`, `colour-palette.md`. No number prefix. Topic pages are not a timeline, they're reference material.

### `INDEX.md` and `README.md`

Always uppercase. Matches the GitHub convention and visually signals "start here."

## Archiving, not deleting

When something is retired or superseded, move it to an `archive/` sibling at the root rather than deleting:

- A whole area that's no longer relevant? Move `notes/<area>/` → `notes/archive/<area>/`.
- A single topic page? Move `notes/<area>/<topic>.md` → `notes/archive/<topic>.md`.

Git history preserves deleted files too, but the archive sibling is visible without running git commands, which matters when you're scanning, not investigating.

## Variant: journaling a project in progress

If you're documenting a project's arc over time (not just its current state), structure an area as a journal instead of reference material:

```
notes/
├── INDEX.md
└── journal/
    ├── README.md               the arc summary
    ├── 01-intro.md
    ├── 02-first-sketch.md
    ├── 03-launch.md
    └── ...
```

- Topic files get a zero-padded number prefix (`01-`, `02-`, …, `99-`) so they sort chronologically.
- Entries are written once and left alone; newer entries supersede older ones rather than rewriting them.
- The `README.md` for a journal area lists entries newest first, with one-line summaries.

Mix and match: most projects have reference areas (`design/`, `features/`, `stack/`) **and** one journal area (`decisions/`, `progress/`) in the same notes folder.

## Variant: tracking a backlog

If you want todos and backlog items inside the pyramid rather than in a separate tool (Linear, GitHub Issues, a sticky note on your monitor), add a dedicated `backlog/` area. Two shapes, depending on item size.

### Small items: just a list

Most backlog items fit on one line. Keep them as bullets in the backlog's `README.md`:

```
notes/
├── INDEX.md
└── backlog/
    ├── README.md
    └── archive/
```

Inside `backlog/README.md`:

```markdown
# Backlog

## P1, next up

- [ ] Write the contact-form copy
- [ ] Hook up Stripe webhooks to the order handler

## P2, soon

- [ ] Benchmark the three PoD providers
- [ ] Draft the return policy

## P3, later

- [ ] Consider a newsletter
- [ ] Animated previews for each print

## Done

See `archive/` for items completed recently.
```

Use consistent priority markers. P1/P2/P3 is one convention, "next up / soon / later" another. Pick one and stick with it.

### Items that need context: their own page

Once an item grows past a sentence and needs a plan, a decision, or a list of dependencies, promote it to its own page:

```
notes/
├── INDEX.md
└── backlog/
    ├── README.md
    ├── rewrite-checkout.md
    └── archive/
        └── migrated-to-r2.md
```

The `README.md` still holds the small items as bullets, plus a one-line link to each page:

```markdown
## P1, next up

- [ ] Write the contact-form copy
- [Rewrite the checkout flow](rewrite-checkout.md)
```

Use [`templates/backlog-readme.md`](templates/backlog-readme.md) for the `README.md` and [`templates/backlog-item.md`](templates/backlog-item.md) for any item that gets its own page.

### Rules for backlogs

- **The backlog changes often. Everything else in the pyramid changes slowly.** That is the rhythm by design.
- **One backlog per project, at the root.** No area-specific backlogs (`design/TODO.md`, `features/TODO.md`). A single backlog is easier to scan than five scattered ones. Tag cross-area items if needed.
- **Done items move to `backlog/archive/`.** Don't delete. The record of what was deprioritised or completed stays visible.
- **`INDEX.md` only mentions the backlog exists.** It does not list backlog items. Details stay one layer down.
- **Daily rhythm.** Add items as they come up. Re-prioritise once a week. Archive done items on the same day you finish them.

## Where this pattern starts to break

- **50+ topic pages in one area.** Consider splitting the area into two at that point, rather than letting a single `README.md` summarise dozens of pages.
- **Projects maintained by more than one person.** The pattern assumes a single voice. For team docs, a wiki or proper docs site will serve you better.
- **Very small projects.** If you have under ~5 markdown files total, you don't need areas: just put them directly under `notes/`.

If you're not sure whether this fits your project, read [`example.md`](example.md), it walks through a real project structured this way.

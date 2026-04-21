# markdown-pyramid

A Claude Code skill that keeps your markdown notes **cheap to load** and **safe from accidental edits**.

## Why it exists

If you're building a project with Claude Code, your `.md` files pile up fast, notes, plans, decisions, journal entries. Without a clear structure, two things happen:

1. **Every session costs more.** Claude has to search across your notes to find what's relevant, or ends up loading more context than it needs. Both burn tokens.
2. **More of your work is exposed to accidental edits.** The wider Claude's attention spreads, the easier it is for an edit to land in a file you weren't working on.

## What it does

Tells Claude to structure your notes as a three-layer pyramid, one folder per *area* of your project (design, features, stack, etc.), each with its own summary and topic pages:

```
notes/
├── INDEX.md                     ← what your project is + current focus
├── design/
│   ├── README.md                ← design system summary
│   ├── colours.md
│   └── typography.md
├── features/
│   ├── README.md                ← what the site does
│   ├── contact-form.md
│   └── chat-widget.md
└── stack/
    ├── README.md                ← how it's built and deployed
    └── hosting.md
```

Each layer summarises the one below it. When you ask Claude a question, it opens only the layer it needs, usually the top. Deeper files stay closed (and safe) unless you explicitly ask about them.

## What you get

- **Cheaper sessions.** Claude reads less, so you pay less: especially on pay-as-you-go API pricing.
- **Safer edits.** Files Claude isn't looking at can't be accidentally rewritten.
- **A system that scales.** Add a hundred topic pages: the top layer stays one page.

## Install

```bash
git clone https://github.com/<your-username>/markdown-pyramid ~/.claude/skills/markdown-pyramid
```

Claude Code auto-discovers the skill. In your next session, try asking:

> *"Set up markdown-pyramid in this project."*

Claude will take it from there.

## Learn more

- [`SKILL.md`](SKILL.md): the instructions Claude follows when the skill runs.
- [`structure.md`](structure.md): full folder layout and file roles.
- [`workflow.md`](workflow.md): how to write an entry, and when to update what.
- [`integration.md`](integration.md): the `CLAUDE.md` rule that makes this work.
- [`example.md`](example.md): a real project structured this way, start to finish.

---

Built by [Malou](https://maloudongelmans.com) while documenting the [Lowphi](https://lowphi.art) imprint.

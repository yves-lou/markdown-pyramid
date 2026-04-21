# integration.md

How to install the skill, wire it into your project with a `CLAUDE.md` rule, and understand how the pieces fit together.

## Install the skill

Claude Code looks for skills in `~/.claude/skills/`. Drop the repo there:

```bash
git clone https://github.com/<your-username>/markdown-pyramid ~/.claude/skills/markdown-pyramid
```

That's it. No registration, no manifest file, no restart. Claude Code auto-discovers the skill, the next time you start a session, `/markdown-pyramid` is available as a slash command, and Claude can also invoke the skill automatically when your request matches its description.

To confirm it's live: run `/markdown-pyramid` in any project. Claude should load `SKILL.md` and respond accordingly.

## Add the `CLAUDE.md` rule

The skill teaches Claude how to *write* the pyramid. The `CLAUDE.md` rule tells Claude how to *read* it, which is where the cost savings actually come from.

Create a `CLAUDE.md` at the root of your project (if you don't already have one). Paste the block below.

````markdown
## Project notes: markdown-pyramid

This project organises its markdown notes in a three-layer pyramid under `notes/`. Read only what you need:

1. **Start at the top.** Always read `notes/INDEX.md` first: the project summary, current focus, and list of areas.
2. **Go one layer down on demand.** Only open an area's `README.md` (`notes/<area>/README.md`) when the user's request concerns that area.
3. **Go to topic pages only when pointed.** Only open individual topic pages (`notes/<area>/<topic>.md`) when the user explicitly asks about one, or when an area's `README.md` names it as relevant to the current task.
4. **Don't search across the whole `notes/` tree.** If you can't figure out where something lives from `INDEX.md`, ask the user rather than scanning every file.

For the full pattern (adding, updating, archiving), run `/markdown-pyramid`.
````

If you chose a folder name other than `notes/` (e.g. `content/`, `docs/`), search-and-replace `notes/` throughout the block.

### If `CLAUDE.md` already exists

Append the block at the bottom of your existing `CLAUDE.md`. Claude reads the whole file top to bottom, so order doesn't change the rule itself. Keep your existing sections intact.

## How the pieces fit together

Two independent parts, each pulling the same direction:

- **The skill** (`~/.claude/skills/markdown-pyramid/`) teaches Claude the *structure*: what files exist, how they relate, how to add and update them. Invoked on demand via `/markdown-pyramid`, or auto-triggered when your request matches its description.
- **The `CLAUDE.md` rule** in your project sets the *loading behaviour* for that project. Every session that starts in this project's directory reads the rule and follows "start at `INDEX.md`, go deeper only on demand."

The skill can work without the rule, Claude will still understand the pattern when invoked. But the rule is what makes **every session** respect the pyramid, not just sessions where you manually call the skill. That's where the day-to-day savings live.

## Verifying and removing

**Verify the skill is installed:**

```bash
ls ~/.claude/skills/markdown-pyramid/
```

Should list `SKILL.md`, `README.md`, `structure.md`, `workflow.md`, `integration.md`, `example.md`, and `templates/`.

**Verify the rule is working:** start a Claude Code session in your project and ask *"What's the current focus of this project?"* Claude should read only `notes/INDEX.md` and answer from there. If it opens other files unprompted, either the rule isn't being loaded (check that `CLAUDE.md` exists at your project root) or the wording needs tightening for your setup.

**Remove the skill:**

```bash
rm -rf ~/.claude/skills/markdown-pyramid/
```

**Remove the rule:** delete the block from `CLAUDE.md`.

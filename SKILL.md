---
name: luke-inject
description: >
  Inject Lukeware working modes (/modo-auto, /modo-manual), coding guidelines, response-format
  rules, critical-partner rules and orchestrator rules (main session delegates to subagents), fork rules (suggest a new session for off-topic or parallel work) into a project's CLAUDE.md so every Claude session in that project follows them automatically. Use this skill whenever the user says
  "luke-inject", "inject lukeware", "add lukeware rules", "set up project rules", "configure lukeware",
  "install lukeware guidelines", "add coding guidelines to CLAUDE.md", "set up response format",
  "add critical partner", "add orchestrator", "add forks", or any variation that means putting Lukeware behavioral rules into a project. Also trigger when the
  user asks to update, check, or remove previously injected Lukeware rules.
---

# luke-inject

Inject the Lukeware Modes, Lukeware Guidelines, Lukeware Response Format, Lukeware Critical Partner, Lukeware Orchestrator and Lukeware Forks into the current project's CLAUDE.md, and install the `/modo-auto` and `/modo-manual` commands.

## What you inject

Six documents, in this order:
1. **Lukeware Modes** — manual (default) and automatic mode, switched with `/modo-auto` and `/modo-manual`.
2. **Lukeware Guidelines** — behavioral rules for coding (think before coding, simplicity, surgical changes, goal-driven execution, safety, honest reporting).
3. **Lukeware Response Format** — reply template (Context / What is being done / Next step) with style and exception rules.
4. **Lukeware Critical Partner** — debate-partner rules for ideas, plans and decisions (evaluate, separate facts from opinions, verify before stating, weigh trade-offs, ask for missing context).
5. **Lukeware Orchestrator** — the main session only plans, delegates to subagents and validates; it runs no shell and edits no files. Subagents default to Sonnet 5.5 with effort low unless the user asks otherwise.
6. **Lukeware Forks** — suggest a fork (new session) for off-topic requests or parallel code work; in automatic mode open it without asking.

Read the canonical source from the `references/` directory of this skill:
- `references/lukeware-modes.md`
- `references/lukeware-guidelines.md`
- `references/lukeware-response-format.md`
- `references/lukeware-critical-partner.md`
- `references/lukeware-orchestrator.md`
- `references/lukeware-forks.md`

## Modes

The user may pass a flag or say what they want. Default is **inject**.

### inject (default)

1. **Locate CLAUDE.md**: check `./CLAUDE.md` first, then `./.claude/CLAUDE.md`. If neither exists, create `./CLAUDE.md`. Never create the `.claude/` folder.
2. **Read the file.**
3. **Detect existing blocks**: search for `# Lukeware Modes`, `# Lukeware Guidelines`, `# Lukeware Response Format`, `# Lukeware Critical Partner`, `# Lukeware Orchestrator` and `# Lukeware Forks` as level-1 headings.
4. **If no block is found**: read the six reference files, prepend them at the top of the file in the order above. Separate the injected content from the original content with a `---` line.
5. **If blocks found**: replace each block in place (see "Block boundaries" below) with the current version from `references/`. If only some blocks exist (for example a v1.0 file without `# Lukeware Modes`), insert each missing block in its place in the order above (right before the start of the next existing block, including its version comment; if no later block exists, right after the end of the previous existing block), without duplicating the others. This makes the operation idempotent: running it twice produces the same file.
6. **Install the commands**: copy `references/commands/modo-auto/` and `references/commands/modo-manual/` to `~/.claude/skills/modo-auto/` and `~/.claude/skills/modo-manual/`. If a target folder exists and its `SKILL.md` has no `<!-- lukeware-command -->` marker, do not overwrite it; warn the user instead.
7. **Report** what changed: "Injected all blocks", "Updated existing blocks" or "Already up to date", plus which commands were installed, updated or skipped. Include the CLAUDE.md path and its new line count.

### --check

1. Locate and read CLAUDE.md (same logic as inject step 1-2).
2. Search for the six headings, and check that `~/.claude/skills/modo-auto/` and `~/.claude/skills/modo-manual/` exist.
3. Report:
   - "All blocks present and up to date" — headings found, content matches `references/`.
   - "All blocks present but outdated" — headings found, content differs.
   - "Missing: [which]" — one or more headings, or command folders, not found.
   - "No CLAUDE.md found" — file does not exist.
4. Do NOT edit anything.

### --remove

1. Locate and read CLAUDE.md.
2. Search for the six headings.
3. If found, **ask the user to confirm** before editing.
4. Strip each block (see "Block boundaries"). Remove trailing separator if it was ours.
5. If the file is now empty, delete it.
6. Report what was removed. Do not delete `~/.claude/skills/modo-auto/` or `modo-manual/`: other projects may use them. Tell the user their paths so they can delete them by hand.

## Block boundaries

- A block starts at its `<!-- lukeware-inject ... -->` comment when that line is directly above the heading; otherwise at the heading.
- It ends right before whichever comes first: the next `<!-- lukeware-inject ... -->` comment, the next `---` line, or the next level-1 heading.
- Replacing or stripping a block always includes its version comment, so old comments never pile up.

## Rules for the injection

- Each block starts with a version comment: `<!-- lukeware-inject v1.4 -->`.
- Keep the original content of CLAUDE.md intact below the separator.
- Never reformat, reorder, or edit the user's existing content.
- If the file has content and blocks are being prepended, always add a `---` separator between the injected blocks and the original content.
- The Lukeware blocks are separated by a single blank line, no extra separator.
- When the original content follows, end the last block with one blank line, then the `---` line, then one blank line before the original content.

## After injection

Tell the user:
1. What was done (injected / updated / already current).
2. The path to CLAUDE.md.
3. That every new Claude session in this project will now follow these rules automatically.
4. That `/modo-auto` and `/modo-manual` are available in new sessions.

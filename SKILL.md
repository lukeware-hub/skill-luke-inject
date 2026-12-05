---
name: luke-inject
description: >
  Inject Lukeware coding guidelines and response-format rules into a project's CLAUDE.md so every
  Claude session in that project follows them automatically. Use this skill whenever the user says
  "luke-inject", "inject lukeware", "add lukeware rules", "set up project rules", "configure lukeware",
  "install lukeware guidelines", "add coding guidelines to CLAUDE.md", "set up response format",
  or any variation that means putting Lukeware behavioral rules into a project. Also trigger when the
  user asks to update, check, or remove previously injected Lukeware rules.
---

# luke-inject

Inject the Lukeware Guidelines and Lukeware Response Format into the current project's CLAUDE.md.

## What you inject

Two documents, in this order:
1. **Lukeware Guidelines** — behavioral rules for coding (think before coding, simplicity, surgical changes, goal-driven execution, safety, honest reporting).
2. **Lukeware Response Format** — reply template (Context / What is being done / Next step) with style and exception rules.

Read the canonical source from the `references/` directory of this skill:
- `references/lukeware-guidelines.md`
- `references/lukeware-response-format.md`

## Modes

The user may pass a flag or say what they want. Default is **inject**.

### inject (default)

1. **Locate CLAUDE.md**: check `./CLAUDE.md` first, then `./.claude/CLAUDE.md`. If neither exists, create `./CLAUDE.md`. Never create the `.claude/` folder.
2. **Read the file.**
3. **Detect existing blocks**: search for `# Lukeware Guidelines` and `# Lukeware Response Format` as level-1 headings.
4. **If blocks not found**: read both reference files, prepend them at the top of the file. Separate the injected content from the original content with a `---` line.
5. **If blocks found**: replace each block in place (from the heading to the next `---` or the next level-1 heading, whichever comes first) with the current version from `references/`. This makes the operation idempotent: running it twice produces the same file.
6. **Report** what changed: "Injected both blocks" or "Updated existing blocks" or "Already up to date". Include the CLAUDE.md path and its new line count.

### --check

1. Locate and read CLAUDE.md (same logic as inject step 1-2).
2. Search for both headings.
3. Report:
   - "Both blocks present and up to date" — headings found, content matches `references/`.
   - "Both blocks present but outdated" — headings found, content differs.
   - "Missing: [which]" — one or both headings not found.
   - "No CLAUDE.md found" — file does not exist.
4. Do NOT edit anything.

### --remove

1. Locate and read CLAUDE.md.
2. Search for both headings.
3. If found, **ask the user to confirm** before editing.
4. Strip each block (heading to next `---` or next level-1 heading). Remove trailing separator if it was ours.
5. If the file is now empty, delete it.
6. Report what was removed.

## Rules for the injection

- Each block starts with a version comment: `<!-- lukeware-inject v1.0 -->`.
- Keep the original content of CLAUDE.md intact below the separator.
- Never reformat, reorder, or edit the user's existing content.
- If the file has content and blocks are being prepended, always add a `---` separator between the injected blocks and the original content.
- The two Lukeware blocks are separated by a single blank line, no extra separator.

## After injection

Tell the user:
1. What was done (injected / updated / already current).
2. The path to CLAUDE.md.
3. That every new Claude session in this project will now follow these rules automatically.

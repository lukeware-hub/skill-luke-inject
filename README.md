# skill-luke-inject

Inject **Lukeware Modes**, **Lukeware Guidelines**, **Lukeware Response Format**, **Lukeware Critical Partner**, **Lukeware Orchestrator** and **Lukeware Forks** into any project's `CLAUDE.md` so every Claude Code session follows them automatically.

## What it does

When you run `/luke-inject`, this skill prepends six rule documents to your project's `CLAUDE.md`:

1. **Lukeware Modes** — manual (default) and automatic mode, switched with `/modo-auto` and `/modo-manual`.
2. **Lukeware Guidelines** — behavioral rules for LLM-assisted coding: think before coding, simplicity first, surgical changes, goal-driven execution, safety, and honest reporting.
3. **Lukeware Response Format** — a reply template (Context / What is being done / Next step) that keeps every Claude response short, clear, and actionable.
4. **Lukeware Critical Partner** — debate-partner rules: when you share an idea, plan or decision, Claude evaluates it critically, verifies facts, weighs trade-offs and asks for missing context instead of agreeing by default.
5. **Lukeware Orchestrator** — the main session only orchestrates and validates: it runs no shell and edits no files, and delegates all execution to subagents (Sonnet 5.5, effort low by default, unless you ask for another model or effort).
6. **Lukeware Forks** — for off-topic requests or parallel code work, Claude suggests a fork (a new session); in automatic mode it opens the fork without asking.

It also installs the `/modo-auto` and `/modo-manual` commands in `~/.claude/skills/`.

The injection is **idempotent**: running it again updates the blocks instead of duplicating them.

## Install

### Option A: From GitHub (recommended)

```bash
claude skill add --from lukeware-hub/skill-luke-inject
```

### Option B: Manual

1. Clone this repo:
   ```bash
   git clone https://github.com/lukeware-hub/skill-luke-inject.git
   ```
2. Copy the `skill-luke-inject/` folder into your Claude skills directory:
   ```bash
   cp -r skill-luke-inject ~/.claude/skills/luke-inject
   ```

### Option C: Claude Code CLI

```bash
claude skill install https://github.com/lukeware-hub/skill-luke-inject
```

After installing, the skill appears in Claude Code's skill list. Verify with:

```bash
claude skill list
```

## Usage

### Inject (default)

Open any project in Claude Code and type:

```
/luke-inject
```

Claude will:
- Find or create `CLAUDE.md` in the project root.
- Prepend the Lukeware rules at the top.
- Report what changed.

### Automatic and manual mode

```
/modo-auto
```

Claude asks one question: until what time automatic mode should run (it recommends an option). Until then it:
- asks nothing, approves its own recommendations, and keeps working through the current plan or spec and the next pending ones;
- stops when nothing is pending, and sends a summary;
- may free RAM, VRAM and disk by stopping processes, services or sessions in the way, never operating system processes and never shutting down the machine.

Even in automatic mode it never deletes data, force-pushes, drops tables, touches credentials or production settings, or installs dependencies: it skips those tasks and lists them in the summary. Claude Code permission prompts still appear unless you pick a permission mode such as auto or bypass in the app.

```
/modo-manual
```

Goes back to normal: Claude asks and confirms again, and sends a summary of what it did.

### Check if already injected

```
/luke-inject --check
```

Reports whether the blocks are present and up to date, without editing anything.

### Remove

```
/luke-inject --remove
```

Strips the Lukeware blocks from `CLAUDE.md` (asks for confirmation first). The `/modo-auto` and `/modo-manual` commands stay in `~/.claude/skills/`; delete them by hand if you no longer want them.

## How it works

The skill uses heading-based detection (`# Lukeware Modes`, `# Lukeware Guidelines`, `# Lukeware Response Format`, `# Lukeware Critical Partner`, `# Lukeware Orchestrator` and `# Lukeware Forks`) to find existing blocks. Each block starts with a version comment (`<!-- lukeware-inject v1.4 -->`). The original content of `CLAUDE.md` stays intact below a `---` separator.

## File structure

```
skill-luke-inject/
├── SKILL.md                              # Skill definition and instructions
├── references/
│   ├── lukeware-modes.md                 # Canonical Lukeware Modes text
│   ├── lukeware-guidelines.md            # Canonical Lukeware Guidelines text
│   ├── lukeware-response-format.md       # Canonical Lukeware Response Format text
│   ├── lukeware-critical-partner.md      # Canonical Lukeware Critical Partner text
│   ├── lukeware-orchestrator.md          # Canonical Lukeware Orchestrator text
│   ├── lukeware-forks.md                 # Canonical Lukeware Forks text
│   └── commands/
│       ├── modo-auto/SKILL.md            # /modo-auto command
│       └── modo-manual/SKILL.md          # /modo-manual command
└── README.md                             # This file
```

## Uninstall

```bash
claude skill remove luke-inject
```

This removes the skill from Claude Code. It does **not** remove the injected blocks from your projects' `CLAUDE.md` files. To remove those, run `/luke-inject --remove` in each project first.

## License

MIT

## Author

Lukeware

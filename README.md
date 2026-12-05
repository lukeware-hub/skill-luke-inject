# skill-luke-inject

Inject **Lukeware Guidelines** and **Lukeware Response Format** into any project's `CLAUDE.md` so every Claude Code session follows them automatically.

## What it does

When you run `/luke-inject`, this skill prepends two rule documents to your project's `CLAUDE.md`:

1. **Lukeware Guidelines** — behavioral rules for LLM-assisted coding: think before coding, simplicity first, surgical changes, goal-driven execution, safety, and honest reporting.
2. **Lukeware Response Format** — a reply template (Context / What is being done / Next step) that keeps every Claude response short, clear, and actionable.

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

### Check if already injected

```
/luke-inject --check
```

Reports whether the blocks are present and up to date, without editing anything.

### Remove

```
/luke-inject --remove
```

Strips the Lukeware blocks from `CLAUDE.md` (asks for confirmation first).

## How it works

The skill uses heading-based detection (`# Lukeware Guidelines` and `# Lukeware Response Format`) to find existing blocks. Each block starts with a version comment (`<!-- lukeware-inject v1.0 -->`). The original content of `CLAUDE.md` stays intact below a `---` separator.

## File structure

```
skill-luke-inject/
├── SKILL.md                              # Skill definition and instructions
├── references/
│   ├── lukeware-guidelines.md            # Canonical Lukeware Guidelines text
│   └── lukeware-response-format.md       # Canonical Lukeware Response Format text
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

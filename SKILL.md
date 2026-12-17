---
name: luke-inject
description: Inject, update, check or remove the lean Lukeware rules block (cost, work, replies, automatic mode) in the global ~/.claude/CLAUDE.md (or a project's with --project). Use for "luke-inject" or "inject lukeware".
disable-model-invocation: true
---

# luke-inject

Writes the single block in `references/lukeware.md` into one CLAUDE.md only, so the block is never paid twice. Read only that file, the target and, for a missing or blank global file, `references/global-base.md`; nothing else.

## Target
Default: `~/.claude/CLAUDE.md`. If it is missing or blank (only whitespace), write the block, a blank line, `---`, a blank line, then `references/global-base.md` verbatim, and stop (this rebuilds the reference global file). With `--project`: `./CLAUDE.md`, else `./.claude/CLAUDE.md`, else create `./CLAUDE.md`; never create `.claude/`.
After injecting, if the other location also holds the block, remove it there (as --remove, without asking) and say so.

## Modes (default: inject)
- **inject**: if `# Lukeware` exists, replace the block; else prepend it, then a blank line, `---`, a blank line and the original content. Also remove any v1.x blocks (`# Lukeware Modes`, `Guidelines`, `Response Format`, `Critical Partner`, `Orchestrator`, `Forks`), each with the `---` line right after it and the blank lines around that `---`. Keep the line endings (LF or CRLF) of the target file. Idempotent.
- **--check**: report `up to date`, `outdated`, `missing` or `no CLAUDE.md`. Edit nothing.
- **--remove**: ask the user, then strip the block and our `---`; delete the file if empty.

## Block boundaries
From the `<!-- lukeware-inject ... -->` line above the heading (else the heading) to just before the next `<!-- lukeware-inject` line, `---` line or other level-1 heading.

## Rules
Never edit, reorder or reformat the user's content. Do not install global skills or commands. Report in one line: action, path, line count; when v1.x left `~/.claude/skills/modo-auto` or `modo-manual`, give their paths so the user can delete them.

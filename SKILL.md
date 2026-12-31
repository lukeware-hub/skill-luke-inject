---
name: luke-inject
description: Reset the global ~/.claude/CLAUDE.md to the lean Lukeware rules and set Sonnet as the default model; or inject, update, check or remove the rules block in one CLAUDE.md (--project for a project's). Use for "luke-inject" or "inject lukeware".
disable-model-invocation: true
---

# luke-inject

Writes the single block in `references/lukeware.md` into one CLAUDE.md only, so the block is never paid twice. Read only that file, the target and, for the global file, `references/global-base.md` and the `model` key of `~/.claude/settings.json`; nothing else.

## Target
Default: `~/.claude/CLAUDE.md`, with the global reset below. With `--project`: `./CLAUDE.md`, else `./.claude/CLAUDE.md`, else create `./CLAUDE.md`; never create `.claude/`.
After injecting, if the other location also holds the block, remove it there (as --remove, without asking) and say so.

## Global reset (inject on the global file)
1. Build the new text with steps 2 and 3. If the file already equals it, skip to step 4; else, if the file has content, copy it to `~/.claude/CLAUDE.md.bak` (overwrite the older copy) before writing.
2. The block, a blank line, `---`, a blank line, then `references/global-base.md` verbatim.
3. Then, unchanged, each part of the old file that is in neither one. Drop only what they replace: any older Lukeware block, the v1.x blocks, and the old base text (the pt-BR line, its four bullets and `## Cost rules (all projects)`). When unsure, keep the part and name it in the report.
4. In `~/.claude/settings.json`, if `model` is not `sonnet` or `claude-sonnet-5-6`, set it to `sonnet` and change no other key. If the file is not valid JSON, leave it and say so.

A second run changes nothing.

## Modes (default: inject)
- **inject** (project file): if `# Lukeware` exists, replace the block; else prepend it, then a blank line, `---`, a blank line and the original content. Also remove any v1.x blocks (`# Lukeware Modes`, `Guidelines`, `Response Format`, `Critical Partner`, `Orchestrator`, `Forks`), each with the `---` line right after it and the blank lines around that `---`. Keep the line endings (LF or CRLF) of the target file. Idempotent.
- **--check**: report `up to date`, `outdated`, `missing` or `no CLAUDE.md`, and for the global file the default model. Edit nothing.
- **--remove**: ask the user, then strip the block and our `---`; delete the file if empty.

## Block boundaries
From the `<!-- lukeware-inject ... -->` line above the heading (else the heading) to just before the next `<!-- lukeware-inject` line, `---` line or other level-1 heading.

## Rules
Never rewrite the user's own content. Do not install global skills or commands. Report in one line: action, path, line count, default model, backup path. The desktop app and each scheduled task keep their own model: remind the user to pick Sonnet 5.6 there; when v1.x left `~/.claude/skills/modo-auto` or `modo-manual`, give their paths so the user can delete them.

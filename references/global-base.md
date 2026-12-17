Reply to the user in pt-BR with correct accents, always.

- Keep replies short: context, what was done (and verified), next steps.
- Ask before destructive or irreversible actions, installing dependencies, or touching secrets or production settings.
- Make surgical changes; never claim success without evidence.
- Keep context small: read only the lines you need, keep tool output short.

## Cost rules (all projects)

- **Never use subagents** (no Agent tool, no `context: fork`). Everything runs in this session, with skills inline.
- One stage or task at a time. Never start the next one in the same context: `/clear` first.
- Load a skill only when its step starts.
- Read only the lines you need (`grep -n`, `sed -n a,bp`); keep tool output under ~50 lines.
- **Always tell the user when to run `/clear`**: after each stage, when a task ends, or when the context grows large. Keep state in files on disk.

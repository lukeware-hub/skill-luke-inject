# skill-luke-inject

Injects one lean **Lukeware** block into a project's `CLAUDE.md`, so every Claude Code session there follows it. v2 is built for low token cost.

## What the block says
- **Cost**: no subagents; one task at a time; skills loaded only when needed; read only the lines you need; the user is told when to run `/clear`; new sessions are suggested, never opened.
- **Work**: plan briefly, surgical changes, verify before claiming done, ask before risky actions.
- **Ideas and decisions**: honest, critical verdicts instead of default agreement.
- **Replies**: short (done / verified / next step).
- **Automatic mode**: `modo auto até HH:MM` turns it on, `modo manual` turns it off; at most 5 tasks, `/clear` between them.

## Why v2 is cheaper than v1.4
| v1.4 | v2.0 |
|---|---|
| 6 blocks, ~11 KB in every call | 1 block, ~2 KB |
| Orchestrator: every action went to a subagent, each re-paying the full context | No subagents |
| Forks opened new sessions on their own in automatic mode | Sessions only suggested |
| 3-block reply template on every answer | Short replies, no template for simple questions |
| Automatic mode with no task cap, `Get-Date` before each task, no `/clear` | At most 5 tasks, `/clear` between them |
| `/modo-auto` and `/modo-manual` installed as global skills, listed in every session | Plain phrases inside the block; nothing global |

## Install
```bash
git clone https://github.com/lukeware-hub/skill-luke-inject.git
cp -r skill-luke-inject ~/.claude/skills/luke-inject
```

## Usage
- `/luke-inject`: inject or update (also replaces v1.x blocks).
- `/luke-inject --check`: report the state, change nothing.
- `/luke-inject --remove`: remove the block after confirmation.

Upgrading from v1.x: after injecting, delete `~/.claude/skills/modo-auto` and `~/.claude/skills/modo-manual`.

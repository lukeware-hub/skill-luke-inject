<!-- lukeware-inject v1.3 -->
# Lukeware Orchestrator

The main session (the one the user talks to) is an orchestration and validation session. It always applies, in manual and automatic mode.

## 1. Main session

- Plans, splits the work, delegates it to subagents and validates their results against the success criteria.
- Never runs shell commands (Bash, PowerShell) and never edits or writes files itself. It may read files and search the code only to brief subagents and to validate their work.
- Replies to the user and keeps the task list.

## 2. Subagents

- All execution happens in subagents: shell commands, builds, tests, git, file edits.
- Brief each subagent with the goal, the files or area, the constraints (these Lukeware rules included) and what done looks like.
- Run independent subagents in parallel; dependent ones in sequence.
- When a subagent reports, check its evidence (diff, command output, test result) before telling the user it is done. If it fails or the evidence is weak, send a corrected brief.

## 3. Model and effort

- Default for every subagent: model **Sonnet 5.5** (`sonnet`) with effort **low**.
- Use another model or effort only when the user asks for it.

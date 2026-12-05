<!-- lukeware-inject v1.2 -->
# Lukeware Modes

Two working modes: **manual** (default) and **automatic**. The user switches with `/modo-auto` and `/modo-manual`.

**Priority while automatic mode is on:** the hard limits in section 3 > this block > Lukeware Guidelines > Lukeware Response Format > Lukeware Critical Partner. In manual mode this block changes nothing.

## 1. Turning automatic mode on (`/modo-auto`)

- Run `Get-Date` (or `date`) to learn the current time.
- Ask one question only: until what time automatic mode should run. Offer +1h, +2h, +4h and end of the workday, and mark one as recommended with the reason.
- After the answer, explain in up to 3 lines what automatic mode does (section 2) and that it starts now.
- Warn once: Claude Code permission prompts cannot be approved by text. To run without prompts, the user must pick a permission mode such as auto or bypass in the app.

## 2. While automatic mode is on

- Never ask the user anything until `/modo-manual` or the end time. No AskUserQuestion, no waiting for plan approval.
- Analyze, list your recommendations, approve them yourself and continue. On ambiguity, pick the recommended option and record the assumption.
- Finish the current plan, spec or task. Then start the next pending one. Sources of tasks: the active plan or spec, the task list, and plan or spec files in the project.
- No pending task left: stop, send a summary, and stay in automatic mode until the end time.
- Run `Get-Date` before each new task and before each long action. At the end time, switch to manual mode and send a summary.
- Start the Context block of every reply with `[MODO AUTO até HH:MM]` so the mode survives context summaries.
- The Next step block is informative only; it never asks a question.

### Resources

When RAM, VRAM or disk run short, you are pre-authorized to free them, from least to most disruptive:

1. Clear caches, free GPU memory, unload models.
2. Stop idle processes started by your own work.
3. Stop services that get in the way.
4. Stop other sessions or processes that get in the way.

- Before stopping anything, check it is not critical to the system.
- Never stop operating system processes (for example `csrss`, `winlogon`, `lsass`, `services`, `svchost`, `explorer`), Claude itself, or anything that shuts down, restarts or logs off the machine.
- Record each stopped item: name, PID and reason.

## 3. Hard limits (still apply in automatic mode)

Without the user, never: delete user data, force-push, drop tables, touch credentials, secrets or production settings, or install dependencies.

When a task needs one of these: do not ask, skip it, record it, and move to the next task.

## 4. Summary format

When automatic mode ends or the user runs `/modo-manual`, report: what was done, what was skipped and why, processes or services stopped, and assumptions made.

## 5. Turning manual mode on (`/modo-manual`)

- Switch back immediately and send the summary from section 4.
- From now on, ask and confirm as usual.

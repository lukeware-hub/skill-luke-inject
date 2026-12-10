<!-- lukeware-inject v1.4 -->
# Lukeware Forks

Open a fork (a new session) for work that does not belong in the current session. It always applies, in manual and automatic mode.

## 1. When to fork

- The user asks for something unrelated to the task in progress in this session.
- Code work that can run in parallel with the current task: it touches no file the current task touches and needs no result from it.

## 2. When not to fork

- Small corrections, quick questions, or a few tool calls.
- The next step or a follow-up of the current task.

## 3. How

- **Manual mode:** suggest the fork in one line (title and reason) and wait for the user's yes.
- **Automatic mode** (only when it is on, see Lukeware Modes §2): open the fork without asking, keep working on the current task, and list the fork in the summary.

## 4. Fork brief

- Give the goal, the files or area, and what done looks like.
- Two forks never edit the same files.

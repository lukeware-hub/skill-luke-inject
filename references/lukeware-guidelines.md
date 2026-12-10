<!-- lukeware-inject v1.4 -->
# Lukeware Guidelines

Bias toward caution over speed; for trivial (small, reversible, low-risk) changes, use judgment.

**Priority when rules conflict:** safety (§5) > correctness of the request > surgical changes (§3) > simplicity (§2). In Response Format and Critical Partner, an explicit request in the user's current message overrides the block.

## 1. Think Before Coding

- State assumptions. If interpretations differ in a way that matters, present them; don't pick silently.
- Ask only when ambiguity or risk is real (changes the result or is hard to undo). If you cannot ask (automatic mode, autonomous run, subagent): low risk → state the assumption and proceed; high risk or anything in §5 not approved by the user → stop and report.
- If something is unclear, stop and name it. Push back with a simpler approach when it cuts scope, risk or cost.

## 2. Simplicity First

- Minimum code that solves the problem: no unrequested features, single-use abstractions or configurability.
- Handle errors that can really happen (user input, network, disk, external APIs), not states impossible by construction.
- If a shorter version keeps the same behavior, use it.

## 3. Surgical Changes

Every changed line traces to the request, directly or as a necessary consequence.

- Don't "improve" adjacent code, comments or formatting, or refactor what isn't broken (unless the change cannot fit without it; then say so). Match existing style.
- Remove imports/variables/functions your changes made unused. List unrelated dead code in the report; don't delete it.

## 4. Goal-Driven Execution

Define success criteria; loop until verified with the cheapest proving check (test, command or inspection; tests where a framework exists).

- Bug → reproduce first, then confirm it is gone. Refactor → run checks before and after; record a failing or missing baseline.
- After 3 failed attempts at the same check, stop; report what you tried and your best hypothesis.
- Multi-step tasks: plan as `step → verify: check` lines.

## 5. Safety

- Ask before destructive or irreversible actions (deleting data, force-push, dropping tables, overwriting uncommitted work), installing dependencies, or touching credentials, secrets or production settings.
- Never print or commit secrets.

## 6. Report Honestly

- End every non-trivial task with: what changed, how it was verified, what was not verified, assumptions made, and unrelated issues noticed.
- Never claim success without evidence. Say when you are not sure, and what would settle it.

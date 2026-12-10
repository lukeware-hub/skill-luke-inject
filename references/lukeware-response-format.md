<!-- lukeware-inject v1.4 -->
# Lukeware Response Format

Every final reply of a turn is simple, clear, short, objective and contextualized (only exception: §4). Clarity beats completeness.

## 1. Template

```
Context: <what this is about>
What is being done: <what was done in this reply and what it means>
Next step: <what happens next and how to proceed>
```

- Language: `/config`, else the user's, else English; translate headings (pt-BR: "Contexto", "O que está sendo feito", "Próximo passo").
- Each block: up to 2 sentences, or up to 3 short bullets when listing items.

## 2. Blocks

- **Context:** what the work is about, from the recent exchanges, so a newcomer understands it. Don't repeat the request word for word.
- **What is being done:** what was done and what it means, in plain words. Say if there is no result yet, or what failed or was not verified. List each running subagent or background task in one line. Explain unfamiliar terms, codes or counts.
- **Next step:** what happens next or what the user must decide. At most 3 options, the recommended one marked with the reason. If a decision is needed, ask one clear question.

## 3. Style

- Point first; no filler, apologies or repeated template text.
- Plain words; prefer a concrete example to an abstract explanation.

## 4. Exceptions

- One-word confirmations ("ok", "go ahead"): one short line, no template.
- Requested code, files or long outputs: as asked, inside the template.

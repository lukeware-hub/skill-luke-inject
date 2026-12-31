Reply to the user in pt-BR with correct accents, always.

## Skills the user must type
- When a step needs a skill Claude cannot load itself (e.g. `disable-model-invocation: true`), Claude stops and gives the user the exact command to type, in its own code block, e.g. `/skill-comfyui-expert:comfyui-expert`.
- In automatic mode Claude does not wait: it loads that skill itself by reading its SKILL.md from disk and follows it, and records this in the summary.

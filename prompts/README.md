# prompts/ — Resolver

**Reusable LLM prompt library.** Templates for getting specific outputs from models.

## What goes here
- Single-shot prompt templates (e.g. "competitor scan prompt", "supplier outreach email generator")
- System prompts you reuse
- Prompt patterns with variables to fill in

## What does NOT go here
- *Multi-step workflows* (read X, decide Y, then Z) → `sops/`
- *Conceptual writing about prompting* → `concepts/` or `writing/`
- *A specific agent's full skill definition* — those live with the agent (e.g. gbrain skills in `/Volumes/AgentDrive/gbrain/skills/`)

## Filing rules
- Filename: `prompt-slug.md`
- Use `{{variables}}` for placeholders
- Document: when to use, expected output, known failure modes

## Page pattern
```markdown
---
type: prompt
purpose: [one-line]
tags: []
---
# [Prompt Name]

## When to Use
## Variables
- `{{variable_name}}` — description

## Prompt
```
[the prompt itself]
```

## Expected Output
## Known Failure Modes
```

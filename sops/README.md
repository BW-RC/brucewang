# sops/ — Resolver

**Standard Operating Procedures** — repeatable how-to workflows.

## What goes here
- Step-by-step procedures (supplier onboarding, content publishing flow, customer ops)
- Runbooks (what to do when X happens)
- Checklists (pre-launch, weekly review, monthly close)
- Process documentation that should be repeatable by anyone

## What does NOT go here
- *Strategic/institutional knowledge* (org structure, vision, internal politics) → `org/`
- *A reusable LLM prompt* → `prompts/`
- *A one-off project plan* → `projects/`
- *A private how-I-do-it note* → `personal/`

## Filing rules
- Filename: `procedure-slug.md`
- Frontmatter `domain:` field (e.g. `domain: supply-chain`)
- Lead with **When to use** — readers should know in 5 seconds whether this SOP applies to them
- Each step is actionable; no vague verbs ("handle X", "deal with Y")

## Disambiguation
- **SOP vs. Org**: SOP is *repeatable how-to*. Org is *institutional knowledge* (strategy, structure, who-decides-what).
- **SOP vs. Prompt**: SOP is for a *human or agent to execute multi-step work*. Prompt is a *single LLM input template*.
- **SOP vs. Project**: SOP is *evergreen* (run any time). Project is *time-bounded work*.

## Page template
See `schema.md` § SOP template.

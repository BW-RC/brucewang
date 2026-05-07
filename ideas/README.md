# ideas/ — Resolver

**Raw possibilities nobody is building yet.**

## What goes here
- Product ideas you've sketched but not started
- Business hypotheses worth tracking
- "What if we…" notes
- Bets you might place later

## What does NOT go here
- *Active work* → `projects/` (graduate idea → project when work starts)
- *A mental model / framework* (teachable) → `concepts/`
- *Personal life ideas* (private reflection) → `personal/`

## Filing rules
- Filename: `idea-slug.md`
- Frontmatter `status:` field tracks lifecycle:
  - `raw` — just a thought
  - `exploring` — researching feasibility
  - `graduated-to-project` — now lives in `projects/`, leave a stub here pointing to it

## Concept vs. Idea
- Could you *teach* it as a framework? → `concepts/`
- Could you *build* it? → `ideas/`

## Page template
See `schema.md` § Idea template.

## Graduation
When an idea becomes a project: create the `projects/<slug>.md` page, update this idea's frontmatter to `status: graduated-to-project`, add a "See: [[projects/<slug>]]" link, keep this page as a historical record of the original hypothesis.

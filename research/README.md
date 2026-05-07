# research/ — Resolver

**Synthesized empirical analysis** — industry research, market analysis, competitor intel, trend reports.

## What goes here
- Industry / market research notes
- Competitor analysis
- Trend reports with your synthesis layered on top
- Customer / segment research
- Technology / supplier landscape scans
- Anything that answers "what is true about [external domain]?"

## What does NOT go here
- *Raw data dumps* (the source PDF, the bulk export) → `sources/`
- *Reusable mental model* (transferable framework) → `concepts/`
- *Long-form essay* (developed argument) → `writing/`
- *Specific company/person profile* → `companies/` or `people/`

## Filing rules
- Filename: `topic-slug.md`
- Frontmatter `topic:` field for grouping
- Cite raw sources from `sources/` — don't duplicate the data
- Synthesize, don't dump

## Disambiguation
- **Research vs. Sources**: research is your *synthesized analysis*. Sources is the *raw input* (PDF, export, transcript).
- **Research vs. Concepts**: research is *empirical and topic-bound* (e.g. "Cold-pressed juice market 2026"). Concepts are *abstract and transferable* (e.g. "Network effects in DTC").
- **Research vs. Companies**: a write-up about *one company* → `companies/<slug>.md`. A write-up about *the competitive landscape they sit in* → `research/`.

## Page template
See `schema.md` § Research template.

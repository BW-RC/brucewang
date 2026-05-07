# people/ — Resolver

**One page per human being.** The most important directory in the brain.

## What goes here
- Anyone you've had a 1:1 or small-group meeting with
- Key colleagues, partners, suppliers, customers, advisors
- Anyone with a strong working relationship or better
- Family, close friends, inner circle
- Notable industry figures you actively track

## What does NOT go here
- The *company* they work at → `companies/`
- A *meeting* with them → `meetings/` (that meeting links back to their page)
- A *deal* you're doing with them → `deals/` (links to their page)
- Their *political/legislative agenda* → `civic/` (the human still gets a `people/` page)
- Random names from mass guest lists with no interaction → don't create
- Single-name entries with no identifying context → don't create

## Filing rules
- Filename: `first-last.md` (lowercase, hyphenated)
- Disambiguate collisions: `david-liu-meta.md` vs `david-liu-crustdata.md`
- All name variants go in frontmatter `aliases:` array
- Before creating: search existing pages by name + aliases. If match → UPDATE, don't create

## Page template
See `schema.md` § Person template.

## Sidecars
Raw API enrichment data: `people/.raw/<slug>.json`

## Notability gate
Tier 1 (key people): full enrichment, all sources.
Tier 2 (notable): web + social + brain cross-reference.
Tier 3 (minor mentions): timeline entry only, no API spend.

When in doubt: does the user benefit from this entry existing? If no, skip.

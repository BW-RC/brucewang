# Schema — Page Conventions and Templates

## Frontmatter

Every page starts with YAML frontmatter:

```yaml
---
type: person | company | deal | meeting | project | idea | concept | writing | research | sop | org | civic | media | program | household | personal | daily | hiring | prompt | source | agent
aliases: ["Alt Name 1", "Alt Name 2"]
tags: [tag1, tag2]
created: 2026-05-07
updated: 2026-05-07
---
```

## Two-Layer Body

Everything below frontmatter follows the Compiled Truth + Timeline pattern, separated by `---`:

```markdown
# [Title]

> Executive summary — one paragraph. If reader sees only this, they know the state of play.

## State
- Key fields (role, stage, status…)

## Open Threads
- Active items (move to Timeline when resolved)

## See Also
- [[link-to-related-page]]

---

## Timeline
- **YYYY-MM-DD** | source — what happened.
```

## Templates by Type

### Person (`people/`)
```markdown
---
type: person
aliases: []
tags: []
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
# [First Last]

> Who they are, why they matter, what to know walking into any interaction.

## State
- **Role:** Current title
- **Company:** [[company-slug]]
- **Relationship:** to me
- **Confidence:** high (5+ interactions) / medium (2-4) / low (1 or inferred)

## What They Believe
- [Belief] — observed: [meeting, YYYY-MM-DD]
- [Belief] — self-described: [interview, YYYY-MM-DD]
- [Belief] — inferred: [pattern, confidence: medium]

## What They're Building
[No data yet]

## What Motivates Them
[No data yet]

## Communication Style
[No data yet]

## Assessment
- **Strengths:**
- **Gaps:**
- **Net read:**
- **Last assessed:** YYYY-MM-DD

## Contact
- Email / Phone / LinkedIn / X / Location

## Open Threads
- [ ]

## See Also
- [[]]

---

## Timeline
- **YYYY-MM-DD** | source — what happened.
```

### Company (`companies/`)
```markdown
---
type: company
aliases: []
tags: []
---
# [Company Name]

> What they do, stage, why they matter.

## State
- **What:** one-line description
- **Stage:** seed / Series A / growth / public / N/A
- **Key people:** [[person-slug]], [[person-slug]]
- **Connection to me:** supplier / customer / partner / competitor / watching

## Open Threads

## See Also

---

## Timeline
```

### Meeting (`meetings/`)
Filename: `YYYY-MM-DD-short-slug.md`
```markdown
---
type: meeting
date: YYYY-MM-DD
attendees: [[person-slug]], [[person-slug]]
tags: []
---
# [Meeting Title] — YYYY-MM-DD

> MY analysis. What was decided, what was left unsaid, what matters given the broader context.

## Attendees
## Key Decisions
## Action Items
- [ ]
## Connections
- [[]]

---

## Full Transcript
```

### Project (`projects/`)
```markdown
---
type: project
status: active | paused | shipped | dead
tags: []
---
# [Project Name]

> One-paragraph status: what it is, where it stands, what's next.

## State
- **Status:**
- **Owner:**
- **Repo / Spec:**
- **Stakeholders:** [[]]

## Goals
## Open Threads
- [ ]

## See Also

---

## Timeline
```

### Concept (`concepts/`) — distilled framework, ≤200 words
```markdown
---
type: concept
aliases: []
tags: []
---
# [Concept Name]

> One-paragraph distillation. What it is, why it matters, when to apply.

## Core Claim
## Mechanism
## Applies When
## Doesn't Apply When
## See Also

---

## Timeline
```

### Idea (`ideas/`) — raw possibility, no one is building yet
```markdown
---
type: idea
status: raw | exploring | graduated-to-project
tags: []
---
# [Idea]

> One-paragraph hypothesis: what + why now.

## The Bet
## Why It Could Work
## Why It Might Fail
## What Would Need to Be True

---

## Timeline
```

### Research (`research/`) — empirical/market analysis (synthesized)
```markdown
---
type: research
topic: [topic-slug]
tags: []
---
# [Research Topic]

> One-paragraph executive summary of findings.

## Question
## Findings
## Evidence
## Open Questions
## Sources
- [[sources/...]]

---

## Timeline
```

### SOP (`sops/`) — repeatable procedure
```markdown
---
type: sop
domain: [area]
tags: []
---
# [Procedure Name]

> When to run this and expected outcome.

## When to Use
## Steps
1.
## Common Failure Modes
## See Also

---

## Timeline (revisions)
```

### Daily (`daily/`)
Filename: `YYYY-MM-DD.md`
```markdown
---
type: daily
date: YYYY-MM-DD
---
# YYYY-MM-DD

## Notes
## Decisions
## Tomorrow
```

## Source Types for Claims

When writing claims about people/companies, label provenance:
- `observed` — you saw it happen (meeting, message)
- `self-described` — they said it about themselves (interview, bio, tweet)
- `inferred` — you're reading between the lines (label confidence: high/medium/low)

## Cross-References

Use Obsidian-style wikilinks: `[[people/yani-rowschild]]` or `[[yani-rowschild]]`.

When entity A mentions entity B, both pages should cross-link.

## File Naming

- All filenames: lowercase, hyphenated, `.md` extension
- People: `first-last.md`
- Companies: `company-name.md`
- Meetings: `YYYY-MM-DD-short-slug.md`
- Daily: `YYYY-MM-DD.md`
- Everything else: `descriptive-slug.md`

## Raw Data Sidecars

Per-entity raw API responses go in `.raw/` next to the entity directory:

```
people/yani-rowschild.md
people/.raw/yani-rowschild.json
```

Bulk multi-entity imports go in `sources/`.

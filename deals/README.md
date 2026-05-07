# deals/ — Resolver

**One page per financial transaction with terms and a decision.**

## What goes here
- Investments (in or out)
- Acquisitions, partnerships with $ flow
- Major contracts (supplier agreements, distribution deals)
- Fundraising rounds (your own or ones you're tracking)
- M&A activity you're tracking
- Any transaction with: counterparty + terms + a decision to make

## What does NOT go here
- The *counterparty* itself → `companies/` or `people/`
- A *meeting* about the deal → `meetings/` (links here)
- *General relationship* with a partner → their `companies/` page
- A *project* delivering on a contract → `projects/`

## Filing rules
- Filename: `[counterparty]-[deal-type]-[YYYY-MM].md`
  - Example: `yanibest-supplier-2026-04.md`
  - Example: `icemonster-series-a-2026.md`
- Cross-link to all involved `people/` and `companies/` pages

## Page template
```markdown
---
type: deal
status: prospecting | negotiating | signed | closed | dead
counterparty: [[company-or-person]]
tags: []
---
# [Deal Name]

> One-paragraph status: what's the deal, where does it stand.

## State
- **Status:**
- **Terms:**
- **Counterparty:** [[]]
- **My side:**
- **Decision needed by:**

## Open Threads
- [ ]

---

## Timeline
```

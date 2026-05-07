# RESOLVER — Master Filing Decision Tree

> **Read this BEFORE creating any new page.** Every piece of knowledge has exactly one home (MECE). When two directories seem to fit, apply disambiguation rules below.

This vault follows the gbrain recommended schema, adapted for Rowschild's world (commercial projects + research + daily ops). Multiple AI agents read/write this vault — discipline keeps it from rotting.

---

## Decision Tree (walk top-to-bottom; first match wins)

| # | If the primary subject is… | File in |
|---|---|---|
| 1 | A specific named person | `people/` |
| 2 | A specific organization (company, fund, supplier, brand) | `companies/` |
| 3 | A financial transaction with terms + a decision (investment, contract, partnership) | `deals/` |
| 4 | A record of a specific meeting/call that happened at a specific time | `meetings/` |
| 5 | Something being actively built (has a repo, spec, team, or active work) | `projects/` |
| 6 | A raw possibility nobody is building yet | `ideas/` |
| 7 | A reusable mental model or thesis (would teach as framework) | `concepts/` |
| 8 | A piece of prose meant to be published (essay, draft, philosophy) | `writing/` |
| 9 | Industry/market analysis, trend research, competitor intel | `research/` |
| 10 | A standard operating procedure (how-to, repeatable workflow) | `sops/` |
| 11 | Your institution's strategy, org, processes, internal dynamics | `org/` |
| 12 | Political/civic landscape (policy, legislation, government) | `civic/` |
| 13 | Public narrative / content ops / social monitoring | `media/` |
| 14 | A major life program (enduring domain containing multiple projects) | `programs/` |
| 15 | Domestic operations (properties, logistics, household) | `household/` |
| 16 | Private notes — health, personal reflection, inner life | `personal/` |
| 17 | Daily journal entries (date-named, free-form) | `daily/` |
| 18 | A hiring pipeline (candidate, role spec, interview notes) | `hiring/` |
| 19 | A reusable LLM prompt template | `prompts/` |
| 20 | A raw data import or bulk snapshot | `sources/` |
| 21 | Agent-produced briefings, digests, research outputs | `agent/` |
| 22 | You don't know where it goes yet | `inbox/` |
| 23 | Dead / no longer relevant | `archive/` |

---

## Disambiguation Rules (tiebreakers)

- **Person vs. Company**: about *them as a human* (beliefs, relationship, trajectory) → `people/`. About *the organization* → `companies/`. Both pages cross-link.
- **Concept vs. Idea**: could you *teach* it as a framework? → `concepts/`. Could you *build* it? → `ideas/`.
- **Concept vs. Personal**: would you share it in a professional talk? → `concepts/`. Private reflection? → `personal/`.
- **Idea vs. Project**: is anyone working on it? Yes → `projects/`. No → `ideas/`. Graduation moment = work starts.
- **Project vs. Program**: a single buildable thing → `projects/`. An enduring multi-project domain → `programs/`.
- **Writing vs. Concept**: concepts are distilled (≤200 words compiled truth). Writing is developed prose (argument, narrative).
- **Writing vs. Media**: writing is the *artifact* (the essay). Media is the *production + distribution infrastructure*.
- **Research vs. Sources**: `research/` is *synthesized* analysis (your structured note on the topic). `sources/` is *raw* dumps (the original PDF, the bulk export).
- **Research vs. Concepts**: research is empirical/external (market data, trends). Concepts are abstract/transferable (mental models).
- **SOPs vs. Org**: `sops/` is repeatable how-to procedures. `org/` is institutional knowledge (strategy, structure, internal dynamics).
- **Daily vs. Personal**: `daily/` is dated journal entries (free-form chronological). `personal/` is curated private notes (not date-keyed).
- **Civic vs. People**: a politician gets a `people/` page. Their *legislative agenda* and *political positioning* go in `civic/`.
- **Sources vs. .raw/ sidecars**: bulk multi-entity imports → `sources/`. Per-entity API responses → `.raw/` sidecar next to the entity (e.g. `people/.raw/jane-doe.json`).
- **Agent vs. Sources**: sources feed *into* the brain. Agent deliverables are synthesized output that feeds *into your reading*.
- **Household vs. Personal**: would a PA execute on it? → `household/` (operational). Private reflection? → `personal/` (inner life).

---

## Identity Rules

- **Canonical slug = filename**. Lowercase, hyphenated.
  - People: `first-last.md` → `people/yani-rowschild.md`
  - Companies: `company-name.md` → `companies/yanibest.md`
  - Disambiguate collisions: `david-liu-meta.md`, `david-liu-crustdata.md`
- **Aliases in frontmatter**:
  ```yaml
  aliases: ["Yani", "Y. Rowschild", "yani@rowschild.com"]
  ```
- **Before creating a new page**: search by name + aliases first. If a match exists → UPDATE, don't create.

## Two-Layer Page Pattern

Every entity page has two layers, separated by `---`:

- **Above the line — Compiled Truth**. Always current, always rewritten. Executive summary + State + Open Threads + See Also.
- **Below the line — Timeline**. Append-only, never rewritten. Reverse-chronological evidence log. Each entry: `**YYYY-MM-DD** | source — what happened.`

When an open thread resolves, move it from Open Threads to Timeline with its resolution.

## When Nothing Fits

File to `inbox/` and flag it. That's a signal the schema needs to evolve — don't force-fit.

---

**See also:** `_index.md` (vault catalog), `schema.md` (page templates), each directory's `README.md` (local resolver).

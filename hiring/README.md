# hiring/ — Resolver

**Hiring pipelines** — candidates, role specs, interview notes.

## What goes here
- Open role specs (job descriptions, requirements, scorecards)
- Candidate pipelines (per-role tracking)
- Interview notes (per-candidate)
- Hiring decision rationale

## What does NOT go here
- *A candidate as a long-term contact* → `people/` (when relationship outlives the hiring process, the page lives in `people/` and the hiring trail stays in `hiring/`)
- *A repeatable interview process* → `sops/`
- *Org structure post-hire* → `org/`

## Filing rules
- Subdirs per role: `hiring/role-supplier-ops-mgr/`
  - Inside: `_index.md` (role spec), `candidates/<name>.md` per candidate, `decisions.md`
- Filename for candidate pages: `first-last.md` (mirror `people/` slug if they're already known)

## Disambiguation
- **Hiring vs. People**: hiring page = *role-context evaluation*. People page = *the human across all contexts*. Cross-link both.
- **Hiring vs. SOPs**: hiring is *a specific role search*. SOPs is *the hiring process template* (e.g. `sops/run-an-engineering-loop.md`).

## Note
Skip if you don't hire from this vault.

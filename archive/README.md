# archive/ — Resolver

**Dead pages, historical record only.**

## What goes here
- Companies that died / pivoted away from your interest
- Relationships that ended (with full timeline preserved)
- Projects that were abandoned (with rationale preserved)
- Old org documents superseded by new ones
- Any page that's no longer active but has historical value

## What does NOT go here
- *Active items* — keep them in their proper directory
- *Sensitive info that should be deleted* — actually delete it, don't archive

## Filing rules
- Preserve the original directory structure: `archive/companies/dead-startup.md`, `archive/projects/abandoned-feature.md`
- Add a frontmatter `archived_at: YYYY-MM-DD` and `archive_reason: ...`
- Cross-references to archived pages still work — readers see they're archived from the path

## When to archive
- Company died / acquired / lost relevance → archive
- Relationship ended → archive (with full timeline preserved)
- Project shipped + no longer maintained → leave in `projects/` with `status: shipped`. Only archive if truly dormant for 12+ months.
- Idea explicitly killed → archive (don't delete — the rationale is valuable)

## Resurrection
If something archived becomes relevant again: move back to its original directory, drop the `archived_at` frontmatter, add a Timeline entry noting resurrection.

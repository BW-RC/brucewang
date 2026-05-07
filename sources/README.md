# sources/ — Resolver

**Raw data imports and bulk snapshots.** Immutable. The agent reads from these but never modifies them.

## What goes here
- Bulk multi-entity exports (LinkedIn connections export, contact CSV)
- Raw PDFs you're researching from
- Saved articles you're processing
- API dumps that span multiple entities
- Periodic captures (e.g. monthly market data)
- Anything that's *input for synthesis*, not the synthesis itself

## What does NOT go here
- *Per-entity API responses* → `<entity-dir>/.raw/<slug>.json` (sidecar)
- *The synthesized findings* → `research/`
- *Single-source content you've already processed* → can be archived

## Filing rules
- Subdirs by source type / date: `sources/articles/2026-05/`, `sources/exports/linkedin-2026-04-15/`
- Keep filenames descriptive: `2026-05-07-cold-press-juice-market-report.pdf`
- Add a brief `_README.md` in each subdir explaining what's there

## Disambiguation
- **Sources vs. .raw/ sidecars**: bulk multi-entity → `sources/`. Per-entity → `.raw/` next to the entity.
- **Sources vs. Research**: sources is *raw input*. Research is *your synthesized analysis* citing sources.

## Note
Subdirs `sources/articles/`, `sources/x/`, `meetings/transcripts/` are tracked by gbrain as `db_only` (machine-generated, .gitignored, restorable from db). See `/Volumes/AgentDrive/gbrain/gbrain.yml`.

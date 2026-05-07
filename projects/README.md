# projects/ — Resolver

**Things being actively built.** Has a repo, spec, team, or active work.

## What goes here
- Commercial projects (Yanibest, IceMonster, Free Fridge, Ayatana Pro, etc.)
- Internal tools you're building
- Multi-step initiatives with active work
- Anything where work is happening *now*

## What does NOT go here
- *Possibilities nobody is building yet* → `ideas/` (graduates to `projects/` when work starts)
- *Enduring multi-project domains* → `programs/` (the umbrella over multiple projects)
- *A meeting about the project* → `meetings/` (links here)
- *People on the project* → `people/` (project page links to them)
- *Companies the project sells to* → `companies/`

## Filing rules
- Filename: `project-name.md` or directory `project-name/` for multi-file projects
- For multi-file projects, use a `_index.md` or `README.md` inside the project dir
- Active sub-pages can include: `sourcing-log.md`, `outreach-tracker.md`, etc.

## Subdirectory pattern (existing convention)
```
projects/yanibest/
├── _index.md          ← project hub
├── sourcing-strategy.md
├── sourcing-log.md
└── outreach-tracker.md
```

## Page template
See `schema.md` § Project template.

## Status field
- `active` — work happening now
- `paused` — explicitly stopped, may resume
- `shipped` — delivered, in maintenance
- `dead` — abandoned (consider moving to `archive/`)

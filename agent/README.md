# agent/ — Resolver

**Agent-produced deliverables** — briefings, digests, research outputs.

## What goes here
- Morning briefings (calendar + tasks + signals digest)
- Person-research briefings (Tier 1 enrichment outputs framed for a meeting)
- Weekly summaries
- Research digests synthesizing multiple sources for the user
- Anything an agent generated *for the user to read*

## What does NOT go here
- *Raw input data* → `sources/`
- *Reusable prompts* → `prompts/`
- *Persistent knowledge about an entity* → `people/`, `companies/`, etc.
- *A specific meeting record* → `meetings/`

## Filing rules
- Subdirs by deliverable type: `agent/briefings/`, `agent/digests/`, `agent/research/`
- Filename: `YYYY-MM-DD-topic-slug.md`
- Brief lifespan — older deliverables can be archived after the user has read them

## Disambiguation
- **Agent vs. Sources**: sources feed *into* the brain (input). Agent deliverables flow *out* (synthesized output for the user).
- **Agent vs. Daily**: agent is *agent-authored output*. Daily is *user-authored journaling*.
- **Agent vs. Research**: agent is *time-bounded synthesis* (briefings). Research is *durable knowledge* about a topic.

## Lifecycle
Agent deliverables decay fast. After the user has consumed them, agents may move them to `archive/agent/<year-month>/` to keep this directory current.

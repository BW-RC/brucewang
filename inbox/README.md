# inbox/ — Resolver

**Unsorted quick captures.** Temporary holding area for things that need to be filed.

## What goes here
- Quick captures where you don't know the right directory yet
- Items the agent is uncertain about (filing failed RESOLVER.md decision tree)
- Bulk dumps awaiting triage

## What does NOT go here
- Anything that has an obvious home elsewhere — file it directly
- Long-term knowledge — `inbox/` is transient

## Filing rules
- Filename: descriptive slug or `YYYY-MM-DD-quick-capture.md`
- Triage regularly: every item should leave `inbox/` within ~7 days
- If it can't be filed after triage, that's a signal the schema needs to evolve — escalate to the user

## When the agent files to inbox
The agent must flag inbox-filed items in the next interaction so the user can guide proper placement.

## Triage workflow
1. Read the item
2. Walk RESOLVER.md decision tree
3. Move to the matched directory
4. If no directory fits → discuss with user about extending the schema (don't silently leave in inbox)

# Maintain the Ledger system map

## Inputs

- Reference: `_meta/schema.md`
- Reference: `_templates/object.md` and `_templates/process.md`
- Working: the card for the task and the source it links to.

## Process

1. Pick a card via [the entry file](AGENTS.md) or start with [change impact](effects/CONTEXT.md).
2. Read the cited source. Update the card and its revision when the behavior changes.
3. From the repository root, run `python3 -I docs/map/_tools/index.py objects/research objects/sec-data objects/operations processes` after adding, removing, or changing cards. Update the change-impact index when the entry path for a change changes.

## Outputs

- Source-linked cards in [objects](objects/CONTEXT.md) and [processes](processes/CONTEXT.md), with generated indexes and a [change-impact index](effects/CONTEXT.md).
- The map covers dependencies visible in the repository. Record any confirmed external consumer on the card for the path it uses. Account-side and sibling-repo consumers have yet to be verified.

## Check

A reviewer runs `python3 -I docs/map/_tools/links.py docs/map` from the repository root and checks the updated card against its source.

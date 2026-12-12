# Find the owning code

## Inputs

- Reference: `../_meta/schema.md`
- Working: the card matching the kind of change.

## Process

1. Open the relevant index and choose the card.

   | Cluster                            | Contains                                              |
   | ---------------------------------- | ----------------------------------------------------- |
   | [Research](research/_index.md)     | Dashboard, HTTP contract, calculations, private saves |
   | [SEC data](sec-data/_index.md)     | Import jobs and published filing data                 |
   | [Operations](operations/_index.md) | Gateway and release configuration                     |

2. Open the owning source linked from the card. Follow only dependencies relevant to the change.

## Outputs

- One owning source location and its immediate dependencies.

## Check

A reviewer follows the card to the cited source and confirms it owns the behavior in question.

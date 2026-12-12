# Assess a change

## Inputs

- Working: the proposed behavior and the source path it changes.
- Reference: `../objects/CONTEXT.md`
- Reference: `../processes/CONTEXT.md`

## Process

1. Pick the row closest to the source of the change. Open the first card before following dependencies.
2. Read the relevant source and tests from each linked card. Update the cards if the change moves an ownership boundary or changes a handoff.

| If you are changing… | Open first | Follow when relevant |
|---|---|---|
| An XBRL parser field, persisted filing field, or generation key | [Published filing generations](../objects/sec-data/published-filings.md) | [Import](../processes/import-ticker.md), [Go financial calculations](../objects/research/financial-calculations.md), [HTTP contract](../objects/research/api-contract.md) |
| Job admission, status, retry, or checkpointing | [SEC import jobs](../objects/sec-data/import-jobs.md) | [Import](../processes/import-ticker.md), [gateway and containers](../objects/operations/gateway.md), [release configuration](../objects/operations/release-config.md) |
| Fiscal periods, statement mapping, comparisons, or forecast math | [Go financial calculations](../objects/research/financial-calculations.md) | [Serve research data](../processes/serve-research.md), [private saves](../objects/research/private-saves.md) for forecast changes |
| An API request, response, or CSV field | [HTTP contract](../objects/research/api-contract.md) | [Dashboard](../objects/research/dashboard.md), [gateway and containers](../objects/operations/gateway.md) for a route or method change |
| A saved analysis payload, revision, or ownership rule | [Private saves](../objects/research/private-saves.md) | [Save or restore](../processes/save-analysis.md), [HTTP contract](../objects/research/api-contract.md), [gateway and containers](../objects/operations/gateway.md) for identity changes |
| A company URL, view, or query refresh | [Dashboard](../objects/research/dashboard.md) | [Serve research data](../processes/serve-research.md), [import](../processes/import-ticker.md) |
| A Cloudflare route, Access rule, or container readiness check | [Gateway and containers](../objects/operations/gateway.md) | [HTTP contract](../objects/research/api-contract.md), [release configuration](../objects/operations/release-config.md), [private saves](../objects/research/private-saves.md) for owner forwarding |
| A release variable, service binding, image, or deployment gate | [Release configuration](../objects/operations/release-config.md) | [Release flow](../processes/release.md), [gateway and containers](../objects/operations/gateway.md), [import jobs](../objects/sec-data/import-jobs.md) for queue state |

## Outputs

- A change-specific list of owning files, affected handoffs, and checks to run.

## Check

A reviewer follows the first card to source and verifies the listed handoff against the implementation.

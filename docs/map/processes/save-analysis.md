---
type: process
universe: live
status: verified
verified_on: 2026-12-12
revision: 02b362bc3e2f
description: Save and restore owner-scoped research selections and model snapshots
consumes: [../objects/research/dashboard.md, ../objects/operations/gateway.md, ../objects/research/financial-calculations.md]
produces: [../objects/research/private-saves.md]
---

# Save or restore an analysis

An analyst saves a view or model snapshot. The gateway supplies the owner in production, and Go validates and writes the record or loads it by owner.

## Why this shape

The stored revision makes concurrent updates detectable. Model saves capture the baseline, assumptions, and the forecast derived from them.

## Steps

1. The shared save control sends changes and includes the current `If-Match` revision for an update or delete. A restore loads the selected record and gives its payload to the view. [Browser save control](../../../frontend/src/Analyst.tsx#L11-L79)
2. The gateway verifies Access, strips incoming owner headers, and sets the owner from the authenticated identity. Go uses a separately configured workspace collection and filters requests by owner. [Gateway](../../../infra/src/gateway.ts#L32-L51), [Go startup](../../../backend/cmd/api/main.go#L45-L51), [workspace handler](../../../backend/internal/httpapi/analyst.go#L156-L204)
3. Go validates writes by view kind. Model writes recompute forecasts from the captured baseline and assumptions. An update matches the current revision and increments it. [Payload validation](../../../backend/internal/httpapi/saved_analysis.go#L15-L70), [conditional write](../../../backend/internal/httpapi/analyst.go#L216-L274)

## If you change this

Review [private saves](../objects/research/private-saves.md) for the read/write contract, the [gateway](../objects/operations/gateway.md) for owner handling, and [financial calculations](../objects/research/financial-calculations.md) for model evaluation.

## Surfaces

| Surface | Role |
|---|---|
| Analyst views | Supply or restore payloads |
| Gateway and Go API | Resolve identity and validate revisions |
| MongoDB workspace collection | Stores saved revisions |

## See

[Analyst guide](../../analyst.md), [workspace integration tests](../../../backend/internal/repository/workspace_integration_test.go)

---
type: object
cluster: research
universe: live
status: verified
verified_on: 2026-12-12
revision: 02b362bc3e2f
entity: backend/internal/httpapi/analyst.go
description: Owner-scoped, revisioned Explore, Compare, and Model saves
---

# Private analyst saves

Analyst saves are revisioned `WorkspaceItem` records in the MongoDB `analyst_workspaces` collection.

## Why this shape

The owner scope keeps each analyst's work private, and revision matching protects edits from overwriting a newer save. Models persist the baseline and assumptions needed to explain the stored forecast.

## Shape

- [Workspace handler](../../../../backend/internal/httpapi/analyst.go#L156-L175) reads the trusted owner and verifies the collection connection. [Revision checks and updates](../../../../backend/internal/httpapi/analyst.go#L217-L275) use `If-Match` on edits and deletes.
- [Saved-payload validation](../../../../backend/internal/httpapi/saved_analysis.go#L15-L70) checks each view's payload and recomputes model forecasts from saved inputs.
- [Storage permissions](../../../../backend/internal/repository/workspace.go#L11-L32) center on the single workspace collection. [The browser save control](../../../../frontend/src/Analyst.tsx#L31) lists and restores saves.

## Connected to

- Receives owner identity from the [gateway](../operations/gateway.md). Uses [financial calculations](financial-calculations.md) for model evaluation and the [HTTP contract](api-contract.md) for payloads.

## If you change this

- Save shapes hit browser restore, Go validation, and OpenAPI. Review compatibility with existing saved payloads.
- Ownership or revision changes hit the gateway handoff and conditional MongoDB operations. Start with [workspace integration tests](../../../../backend/internal/repository/workspace_integration_test.go) and [gateway tests](../../../../infra/src/gateway.test.ts).

## Surfaces

| Surface | Role |
|---|---|
| Go workspace handler | Reads and writes owner-scoped records |
| Analyst views | Save and restore selections or a model snapshot |

## See

[Workspace handler](../../../../backend/internal/httpapi/analyst.go#L156), [analyst guide](../../../analyst.md)

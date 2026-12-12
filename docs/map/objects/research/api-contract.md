---
type: object
cluster: research
universe: live
status: verified
verified_on: 2026-12-12
revision: 02b362bc3e2f
entity: docs/openapi.json
description: Shared HTTP routes, response schemas, and generated browser types
---

# HTTP API contract

OpenAPI describes the public Go and Python endpoints and generates the browser's TypeScript schemas.

## Why this shape

One shared contract keeps the browser types aligned with two independently implemented services.

## Shape

- [OpenAPI paths](../../../openapi.json#L8) include [SEC jobs](../../../openapi.json#L703), [model evaluation](../../../openapi.json#L1340), and [private workspaces](../../../openapi.json#L1379).
- [Go route registration](../../../../backend/internal/httpapi/server.go#L64-L85) and [FastAPI routes](../../../../ingestion/sec_ingestion/app.py#L135-L184) implement the API. [The frontend package script](../../../../frontend/package.json#L6) generates [api.generated.ts](../../../../frontend/src/api.generated.ts).
- The [Go browser client](../../../../frontend/src/api.ts#L15) and [SEC browser client](../../../../frontend/src/sec-api.ts#L10) consume the HTTP responses.

## Connected to

- Owned by the public handlers and consumed by the [dashboard](dashboard.md). The [gateway](../operations/gateway.md) selects the production service.

## If you change this

- An HTTP field change hits its handler and browser consumer. Update the schema and run `npm run generate:api` in `frontend/`.
- Route or method changes also hit the [gateway](../operations/gateway.md) and the local [Vite proxy](../../../../frontend/vite.config.ts#L21) when the prefix changes.
- Use the [Go contract test](../../../../backend/internal/httpapi/contract_test.go), [Python contract test](../../../../ingestion/tests/test_contract.py), and [CI generated-type check](../../../../.github/workflows/ci.yml#L72).

## Surfaces

| Surface                 | Role                                     |
| ----------------------- | ---------------------------------------- |
| Go and FastAPI handlers | Implement the contract                   |
| Browser and CI          | Generate and consume types, detect drift |

## See

[OpenAPI source](../../../openapi.json)

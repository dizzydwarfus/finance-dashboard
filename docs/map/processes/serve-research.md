---
type: process
universe: live
status: verified
verified_on: 2026-12-12
revision: 02b362bc3e2f
description: Turn published SEC data into dashboard statements, metrics, and filing views
consumes: [../objects/sec-data/published-filings.md, ../objects/research/api-contract.md]
produces: [../objects/research/financial-calculations.md, ../objects/research/dashboard.md]
---

# Serve research data

The browser requests one issuer's view. Go computes financial results from published data, while FastAPI serves reported SEC filing and fact views.

## Why this shape

The dashboard can show calculated tables and the underlying reported evidence, each through its owning service.

## Steps

1. The app loads company metadata with the SEC client and metrics with the Go client. The path chooses the production service or the local proxy target. [App queries](../../../frontend/src/App.tsx#L45-L60), [production routing](../../../infra/src/gateway.ts#L12-L23), [Vite proxy](../../../frontend/vite.config.ts#L21)
2. Go handlers dispatch to the financial service. The repository reads published pointers and fetches facts, contexts, and units by accession and generation. [Statement and metric handlers](../../../backend/internal/httpapi/server.go#L191-L240), [repository](../../../backend/internal/repository/mongo.go#L94-L161)
3. The service builds response rows from the reported observations. FastAPI serves filing pages and generation-scoped facts for the Filings view. [Calculation service](../../../backend/internal/service/service.go#L63), [filing and fact endpoints](../../../ingestion/sec_ingestion/app.py#L172-L230), [Filings UI requests](../../../frontend/src/SECPanel.tsx#L42-L45)

## If you change this

Start with [financial calculations](../objects/research/financial-calculations.md) for period or value selection, [published filings](../objects/sec-data/published-filings.md) for raw data, and the [HTTP contract](../objects/research/api-contract.md) when either response changes.

## Surfaces

| Surface | Role |
|---|---|
| Go API | Serves derived research results |
| FastAPI | Serves reported filing data |
| Dashboard | Renders results and offers downloads |

## See

[Financial mapping](../../data-compatibility.md), [verification notes](../../verification.md)

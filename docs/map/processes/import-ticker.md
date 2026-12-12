---
type: process
universe: live
status: verified
verified_on: 2026-12-12
revision: 02b362bc3e2f
description: Submit a ticker, retrieve and parse filings, and publish completed generations
consumes: [../objects/research/dashboard.md, ../objects/operations/gateway.md]
produces: [../objects/sec-data/import-jobs.md, ../objects/sec-data/published-filings.md]
---

# Import a ticker

The browser submits a ticker and selection. Ingestion persists the job, downloads and parses source filings, then makes each complete generation readable.

## Why this shape

The browser can reconnect to a saved job. Readers can continue using the published generation while work is in progress.

## Steps

1. The browser sends the request and idempotency key and polls the returned job ID. In production the gateway forwards SEC operations to the private ingestion Worker. [Browser controls](../../../frontend/src/SECPanel.tsx#L10-L47), [gateway handoff](../../../infra/src/gateway.ts#L43-L51)
2. FastAPI checks the request and submits it to the persistent store. The runner leases work and saves a filing plan. [Job endpoint](../../../ingestion/sec_ingestion/app.py#L239-L269), [runner](../../../ingestion/sec_ingestion/runner.py#L61-L121)
3. Discovery chooses the filing entry point, the runner builds a bundle through the shared SEC client, and Arelle parses it. Completed checkpoints are skipped on resume. [Discovery](../../../ingestion/sec_ingestion/discovery.py#L91), [transport](../../../ingestion/sec_ingestion/transport.py#L97), [runner](../../../ingestion/sec_ingestion/runner.py#L122-L150), [parser](../../../ingestion/sec_ingestion/parser.py#L24)
4. The runner writes generation rows, then updates the filing pointer. The browser refreshes relevant queries when the job reaches a terminal state. [Publication](../../../ingestion/sec_ingestion/runner.py#L223-L242), [query refresh](../../../frontend/src/SECPanel.tsx#L26-L42)

## If you change this

Start with [import jobs](../objects/sec-data/import-jobs.md) for admission, retry, or status, and [published filings](../objects/sec-data/published-filings.md) for stored data or generation visibility.

## Surfaces

| Surface | Role |
|---|---|
| Browser | Submits and polls |
| Ingestion and MongoDB | Persist work and publish it |
| Go and FastAPI readers | Query published generations |

## See

[Ingestion runbook](../../sec-ingestion.md), [runner tests](../../../ingestion/tests/test_runner.py)

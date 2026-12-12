---
type: object
cluster: sec-data
universe: live
status: verified
verified_on: 2026-12-12
revision: 02b362bc3e2f
entity: ingestion/sec_ingestion/store.py
description: Persistent job admission, leasing, checkpoints, and recovery
---

# SEC import jobs

The ingestion API persists each accepted SEC import so the runner can resume work and the browser can poll by job ID.

## Why this shape

Queue progress and per-filing checkpoints live in MongoDB across requests and container lifetimes. Idempotency and per-issuer admission are enforced at submission.

## Shape

- [FastAPI job submission](../../../../ingestion/sec_ingestion/app.py#L239-L269) accepts the request and its idempotency key. [Store submission](../../../../ingestion/sec_ingestion/store.py#L124-L168) persists the job.
- [Runner loop](../../../../ingestion/sec_ingestion/runner.py#L61-L101) leases and processes queued work. [Filing checkpoints](../../../../ingestion/sec_ingestion/runner.py#L137-L144) record downloaded inputs and the target generation.
- [Retry and cancellation](../../../../ingestion/sec_ingestion/store.py#L201-L238) and the [production alarm](../../../../infra/src/sec-coordinator.ts#L4) support recovery.

## Connected to

- The [dashboard](../research/dashboard.md) submits and polls jobs. The runner produces [published filing data](published-filings.md) through [the import flow](../../processes/import-ticker.md).

## If you change this

- Admission or status changes hit the job API, browser polling and controls, and queue recovery. Start with [API tests](../../../../ingestion/tests/test_api.py), [store tests](../../../../ingestion/tests/test_store.py), [runner tests](../../../../ingestion/tests/test_runner.py), and [coordinator tests](../../../../infra/src/sec-coordinator.test.ts).
- Check the accepted-work maintenance gate when changing queue state.

## Surfaces

| Surface | Role |
|---|---|
| FastAPI and runner | Submit, lease, update, and resume work |
| Browser and production coordinator | Read progress and trigger allowed control or recovery operations |

## See

[Queue store](../../../../ingestion/sec_ingestion/store.py), [SEC ingestion runbook](../../../sec-ingestion.md)

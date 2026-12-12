---
type: object
cluster: operations
universe: live
status: verified
verified_on: 2026-12-12
revision: 02b362bc3e2f
entity: infra/src/gateway.ts
description: Cloudflare Access, request routing, and container handoffs
---

# Cloudflare gateway and containers

The production Worker authenticates requests and forwards them to the React/Nginx container, the Go API container, or private ingestion.

## Why this shape

The gateway owns the production Access boundary and request policy. Deployment can replace dashboard instances by release while ingestion keeps a stable Durable Object identity for recovery.

## Shape

- [Access verification](../../../../infra/src/auth.ts#L4) precedes dispatch. [The gateway](../../../../infra/src/gateway.ts#L15-L51) enforces SEC methods, protects mutations, and replaces incoming workspace ownership with authenticated identity.
- [The SEC route allowlist](../../../../infra/src/sec-routes.ts#L1) governs the private service binding. [Dashboard containers](../../../../infra/src/index.ts#L8-L25) and [ingestion container](../../../../infra/src/ingestion.ts#L12-L39) own forwarding and lifecycle.
- [Vite](../../../../frontend/vite.config.ts#L21) and [Compose](../../../../compose.yaml) provide separate local request paths.

## Connected to

- Routes the [HTTP contract](../research/api-contract.md), passes identity to [private saves](../research/private-saves.md), and hands SEC traffic to [import jobs](../sec-data/import-jobs.md).

## If you change this

- SEC route/method changes hit the allowlist, private ingestion entry point, FastAPI handler, and browser request client.
- Identity forwarding changes hit workspace operations. Review [gateway tests](../../../../infra/src/gateway.test.ts), [lifecycle tests](../../../../infra/src/lifecycle.test.ts), and [smoke request coverage](../../../../scripts/smoke.mjs).

## Surfaces

| Surface | Role |
|---|---|
| Cloudflare Access and gateway Worker | Authenticate and classify public requests |
| Dashboard containers and private ingestion Worker | Serve permitted requests |

## See

[Gateway source](../../../../infra/src/gateway.ts), [deployment runbook](../../../deployment.md)

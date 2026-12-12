---
type: process
universe: live
status: verified
verified_on: 2026-12-12
revision: 02b362bc3e2f
description: Validate code, deploy production Workers, and verify service handoffs
consumes: [../objects/operations/release-config.md, ../objects/sec-data/import-jobs.md]
produces: [../objects/operations/gateway.md]
---

# Validate and deploy a release

A manual production run from `main` waits for component checks, deploys the private ingestion Worker and then the dashboard Worker, and runs authenticated smoke checks.

## Why this shape

The workflow exercises container builds before publication, and the maintenance gate protects accepted imports during ingestion replacement.

## Steps

1. CI tests Go, Python, the browser, and the gateway, and verifies the built containers. A manual run from `main` can proceed to production after those jobs pass. [CI checks](../../../.github/workflows/ci.yml#L10-L124), [production gate](../../../.github/workflows/ci.yml#L125-L132)
2. The deploy script prepares Wrangler config, identifies the parser version, and enables maintenance for an existing ingestion deployment. It deploys ingestion before the dashboard and clears maintenance in cleanup. [Deployment sequence](../../../scripts/deploy.mjs#L39-L105)
3. CI runs the smoke script against the published routes. The runbook gives the recovery and rollback paths. [CI smoke step](../../../.github/workflows/ci.yml#L157-L158), [smoke script](../../../scripts/smoke.mjs), [rollback runbook](../../deployment.md#rollback)

## If you change this

Read [release configuration](../objects/operations/release-config.md) for deploy inputs, [gateway and containers](../objects/operations/gateway.md) for routing and readiness, and [import jobs](../objects/sec-data/import-jobs.md) for maintenance state.

## Surfaces

| Surface | Role |
|---|---|
| GitHub Actions | Gates production and runs smoke checks |
| Deploy script and Wrangler | Publish Workers and container configuration |
| Production gateway | Receives smoke requests |

## See

[Deployment runbook](../../deployment.md), [ingestion rollout and recovery](../../sec-ingestion.md#deployment-and-rollout)

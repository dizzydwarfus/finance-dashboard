---
type: object
cluster: operations
universe: live
status: verified
verified_on: 2026-12-12
revision: 02b362bc3e2f
entity: scripts/deploy.mjs
description: CI gates, Wrangler definitions, deployment versions, and smoke checks
---

# Release configuration

GitHub Actions and the deployment script wire three container images into the dashboard and private ingestion Workers.

## Why this shape

The release identifies dashboard instances and parser versions separately. Ingestion replacement uses a maintenance gate to protect accepted work.

## Shape

- [CI workflow](../../../../.github/workflows/ci.yml#L10) checks the Go, Python, React, and infrastructure components and [gates production deployment](../../../../.github/workflows/ci.yml#L125-L158).
- [Dashboard Wrangler config](../../../../infra/wrangler.jsonc) and [ingestion Wrangler config](../../../../infra/wrangler.ingestion.jsonc) define container and service bindings.
- [deploy.mjs](../../../../scripts/deploy.mjs#L39-L91) sets the release key and parser version, acquires maintenance when applicable, then deploys ingestion before the dashboard. [Its cleanup](../../../../scripts/deploy.mjs#L97-L105) clears maintenance and the temporary configuration files.

## Connected to

- Deploys the [gateway](gateway.md) and ingestion container. The maintenance gate reads [import job](../sec-data/import-jobs.md) state.

## If you change this

- Bindings and runtime configuration hit the Wrangler files, Worker entry points, and the deployment script. Review the [runbook](../../../deployment.md) and [smoke checks](../../../../scripts/smoke.mjs).
- Ingestion source or lockfile changes affect parser versioning. Review the [ingestion runbook](../../../sec-ingestion.md#requests-and-recovery) for the effect on resuming saved jobs.

## Surfaces

| Surface | Role |
|---|---|
| GitHub Actions and local deploy script | Validate and publish releases |
| Cloudflare Workers and containers | Run the deployed services |

## See

[Deploy script](../../../../scripts/deploy.mjs), [deployment runbook](../../../deployment.md)

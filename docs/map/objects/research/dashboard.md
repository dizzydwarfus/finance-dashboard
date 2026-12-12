---
type: object
cluster: research
universe: live
status: verified
verified_on: 2026-12-12
revision: 02b362bc3e2f
entity: frontend/src/App.tsx
description: Company navigation, dashboard views, and browser request state
---

# React dashboard

The dashboard shell selects a company and view, then loads the corresponding research or SEC panel.

## Why this shape

The URL carries company, view, and import job selection. React Query controls server state so the UI can refresh published data when an import finishes.

## Shape

- [App.tsx, lines 12–60](../../../../frontend/src/App.tsx#L12-L60) reads the URL and loads company metadata and metrics. [View selection](../../../../frontend/src/App.tsx#L128-L134) mounts the filing, Explore, Compare, and Model views.
- [SECPanel.tsx, lines 26–47](../../../../frontend/src/SECPanel.tsx#L26-L47) polls jobs and requests filing and fact pages. [main.tsx, line 6](../../../../frontend/src/main.tsx#L6) configures the query client.

## Connected to

- Reads [HTTP contracts](api-contract.md) through the dashboard and SEC request clients.
- Renders [financial calculations](financial-calculations.md) and provides UI for [private saves](private-saves.md).

## If you change this

- View or URL changes hit browser navigation and deep links. Start with [dashboard browser tests](../../../../frontend/tests/dashboard.spec.ts) and [SEC browser tests](../../../../frontend/tests/sec.spec.ts).
- For polling or refresh changes, trace [import publication](../../processes/import-ticker.md) and the queries that consume the result.

## Surfaces

| Surface | Role |
|---|---|
| Browser | Renders views, polls jobs, and sends user actions |
| Go and Python HTTP services | Supply view data |

## See

[Dashboard shell](../../../../frontend/src/App.tsx), [analyst guide](../../../analyst.md)

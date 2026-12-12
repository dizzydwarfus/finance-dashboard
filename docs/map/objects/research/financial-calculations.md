---
type: object
cluster: research
universe: live
status: verified
verified_on: 2026-12-12
revision: 02b362bc3e2f
entity: backend/internal/service/service.go
description: Statements, metrics, comparisons, dimensional analysis, and forecasts
---

# Go financial calculations

Go derives statement rows and research views from reported filing facts and evaluates scenarios from supplied model inputs.

## Why this shape

The financial services resolve fiscal periods and fact provenance centrally so multiple views can reuse the same published data. The evaluator takes a baseline and assumptions explicitly.

## Shape

- [service.go](../../../../backend/internal/service/service.go#L56-L63) builds statements and metrics using [observations](../../../../backend/internal/service/service.go#L236), [fiscal periods](../../../../backend/internal/service/service.go#L311), and [fact selection](../../../../backend/internal/service/service.go#L391).
- [explore.go](../../../../backend/internal/service/explore.go#L96) produces pivots and [peer comparisons](../../../../backend/internal/service/explore.go#L207). [segments.go](../../../../backend/internal/service/segments.go#L15) builds a series for a selected fact.
- [model.go](../../../../backend/internal/service/model.go#L101) evaluates scenario forecasts and valuation.

## Connected to

- Reads [published filing generations](../sec-data/published-filings.md) through the repository. Go handlers expose the results to the [dashboard](dashboard.md).
- The evaluator also feeds [private model saves](private-saves.md).

## If you change this

- Period and selection rules hit affected dashboard statements, metrics, or comparisons. Start with [service tests](../../../../backend/internal/service/service_test.go), [explore tests](../../../../backend/internal/service/explore_test.go), and [published-data integration coverage](../../../../backend/internal/repository/mongo_integration_test.go).
- Forecast changes hit evaluation and model saves. Review [model tests](../../../../backend/internal/service/model_test.go) and [saved-payload validation](../../../../backend/internal/httpapi/saved_analysis.go#L44-L66).

## Surfaces

| Surface | Role |
|---|---|
| Go HTTP handlers | Request calculations and serialize results |
| Dashboard | Renders calculations and presents CSV downloads |

## See

[Calculation service](../../../../backend/internal/service/service.go), [financial mapping notes](../../../data-compatibility.md)

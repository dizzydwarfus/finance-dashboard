---
type: object
cluster: sec-data
universe: live
status: verified
verified_on: 2026-12-12
revision: 02b362bc3e2f
entity: ingestion/sec_ingestion/runner.py
description: MongoDB filing pointers and generation-scoped XBRL records
---

# Published filing generations

Ingestion writes immutable filing rows by accession and generation, then makes the completed generation visible through a filing document.

## Why this shape

Readers pin one complete generation even if publishing is interrupted or newer data is being staged.

## Shape

- [Parser entry](../../../../ingestion/sec_ingestion/parser.py#L24) reads a filing bundle. [Runner.publish](../../../../ingestion/sec_ingestion/runner.py#L223-L242) writes facts, contexts, units, labels, and relationships before updating the filing pointer.
- [Go repository queries](../../../../backend/internal/repository/mongo.go#L94-L161) filter to published filings and pair accession with generation. [The FastAPI facts endpoint](../../../../ingestion/sec_ingestion/app.py#L202-L208) uses the same pointer.
- [Company facts publication](../../../../ingestion/sec_ingestion/runner.py#L243-L263) uses its own generation pointer on the issuer.

## Connected to

- Written by [SEC import jobs](import-jobs.md). Read by the SEC filing browser and [Go calculations](../research/financial-calculations.md).

## If you change this

- A persisted filing field can affect Python writes, Go BSON types and queries, and FastAPI output. Review [Go record types](../../../../backend/internal/domain/types.go) and [the HTTP contract](../research/api-contract.md) if the field is exposed.
- Validate publication and compatibility through [parser tests](../../../../ingestion/tests/test_parser.py), [ingestion MongoDB integration tests](../../../../ingestion/tests/test_mongo_integration.py), and [Go MongoDB integration tests](../../../../backend/internal/repository/mongo_integration_test.go).

## Surfaces

| Surface | Role |
|---|---|
| Ingestion runner | Stages and publishes generations |
| Go repository and FastAPI | Read the published data |

## See

[Publication code](../../../../ingestion/sec_ingestion/runner.py#L223), [financial mapping notes](../../../data-compatibility.md)

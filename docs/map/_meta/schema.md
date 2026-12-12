# System map card schema

Use kebab-case filenames. Start cards from the [object template](../_templates/object.md) or [process template](../_templates/process.md).

| Field | Meaning |
|---|---|
| `type` | `object` for an owned boundary or record, `process` for a flow that runs |
| `universe` | `live` for wired behavior, `leftover` for superseded code still present, `ghost` for a named feature with no implementation |
| `status` | `stub`, `verified`, or `stale` |
| `verified_on`, `revision` | Date and Git revision checked against source, required for `verified` |
| `cluster`, `entity` | Object cluster and owning repository-relative path |
| `consumes`, `produces` | Process input and output object-card links relative to the process card |

Cite the owning source with a relative link and line anchor. List first-order dependencies in each card. Where one card covers several closely related implementation types, use the relevant cited entry point for the change.

# JSON columns and document-shaped data

Load when: JSON columns, jsonb, document data, primitive collections EF, schemaless data, nested documents in relational DB.

## Rule

JSON columns are for genuinely variable, document-shaped data owned by
one aggregate. Relational columns remain the answer for anything you
filter, join, constrain, or report on. Choosing JSON to avoid designing
a schema trades design-time pain for query-time and integrity pain.

## When JSON earns its place

- Variable metadata bags whose keys differ per row by design
  (integration payloads, extension attributes with governed keys).
- Deeply nested, read-whole/write-whole structures that always travel
  together (a configuration document, a localized content blob).
- Primitive collections EF maps to JSON (`List<string>` tags, `int[]`
  flags): convenient, and indexed/scan behaviour is provider-specific.

## The costs people forget

- **No constraints**: check constraints and FKs do not reach inside the
  document. Shape validation moves to the application (DTO validation
  on write, schema checks in CI), and invalid documents are discovered
  by readers at runtime.
- **Querying**: filtering inside JSON needs provider operators
  (Postgres `jsonb` containment with GIN indexes, SQL Server
  `OPENJSON`/property indexes) and usually loses the planner love that
  relational columns get. Ad-hoc property filtering over JSON columns
  is a full-scan generator.
- **Updates**: whole-document rewrites on any field change (storage
  churn, WAL pressure, lost-update windows without concurrency tokens
  scoped to the document).
- **Evolution**: schemaless means every reader must tolerate every
  historical shape forever, or you owe versioned documents with
  upcasters on read.

## Operating discipline

- Validate document shape at the boundary with the same DTO rules as
  API input (see the dotnet-http pack): known keys, types, sizes.
- Index the specific paths you query (expression/partial indexes),
  not the whole document by default.
- Keep a relational shadow only where reporting truly needs it, with
  the reconciliation owner named (see `schema-design-and-constraints.md`
  on denormalization).

## Boundaries

Document databases change the answer wholesale. Inside a relational
schema, JSON is a column type with tradeoffs, not a modelling
methodology. If most of the schema is JSON, the storage engine choice
deserves its own design discussion.

## Check before merging

- JSON use justified by variable shape; relational columns considered.
- Write-side schema validation enforced and tested with bad documents.
- Queried paths are indexed; read shapes have compatibility tests.
- Document versioning/upcasting plan exists for long-lived rows.

# Indexes, plans and parameterization

Load when: indexes, query plans, execution plans, slow queries, parameter sniffing, missing indexes, covering indexes, filtered indexes.

## Rule

Indexes are designed from the queries you run, in the shape you run
them, and verified against actual execution plans on production-shaped
data. Adding indexes from intuition ("this column looks queryable")
trades write speed and storage for guesses.

## Designing from predicates

- Index the columns your `WHERE` filters equality on first, then range
  columns, in the order the query consumes them; put frequently
  selected columns as included/covering columns to turn random heap
  lookups into index-only scans (provider syntax varies; see
  `../providers/`).
- Filtered/partial indexes (provider support varies) index the rows
  your predicate actually selects (active-only, tenant-scoped), keeping
  the index small enough to stay cached.
- Sort order is part of the index: an index built for
  `(CustomerId, CreatedAt DESC)` serves the common "my recent orders"
  query and its paging without a sort step.
- Every index taxes writes and storage. A table with twelve indexes
  and one hot query has the ratio backwards; review indexes against
  `sys.index_usage_stats`/pg_stat_user_indexes periodically.

## Reading plans

- Get the actual plan (SSMS actual plan, `EXPLAIN ANALYZE` on Postgres)
  on production-shaped data volumes. Estimated plans on empty dev
  databases are fan fiction.
- Look for scans where seeks were expected, sorts spilling to tempdb/
  temp files, key lookups per row, and parameter-sensitive plans.
- **Parameter sniffing** (SQL Server): a cached plan compiled for a
  selective parameter value serves unselective executions badly.
  `OPTION (RECOMPILE)`, query hints, or restructuring the query are
  the escapes; diagnose before prescribing.

## Parameterization hygiene

- Literal values in SQL text (`WHERE Status = 5` interpolated per call)
  defeat plan caching and invite injection. EF/Dapper parameters
  everywhere; the plan cache is indexed by SQL text shape.
- Ad-hoc values that are genuinely structural (tenant schema names)
  go through allow-lists, never concatenation (dotnet-security pack).

## Boundaries

ORM-generated queries deserve the same plan review as hand SQL; EF does
not auto-create the indexes your predicates need beyond keys and FKs
(conventions create some; verify, do not assume).

## Check before merging

- New queries ship with logged SQL and a plan skim on representative data.
- New indexes justify themselves by a named query and are measured.
- No literal-interpolated values in SQL text.
- Existing index usage stats reviewed when adding the twelfth index.

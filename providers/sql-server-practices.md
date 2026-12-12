# SQL Server provider practices

Load when: SQL Server, EF Core SqlServer, filtered indexes, included columns, deadlock graphs, parameter sniffing, temporal tables, Always On.

## Rule

SQL Server rewards plans you designed for: covering indexes, filtered
indexes for hot predicates, and awareness of plan-cache pollution are
configuration you own, not defaults the ORM handles for you.

## Indexing shapes that pay

- **Included columns**: `HasDatabaseGeneratedOption` aside, include the
  selected columns on narrow keys to turn key lookups into index-only
  scans for hot read queries.
- **Filtered indexes**: `HasFilter("IsActive = 1")` indexes the working
  set your queries actually touch; ideal for status-flagged tables
  where most rows are dormant.
- **Sort order in the index**: match composite keys to predicate order
  plus the `ORDER BY` you page with (see
  `../sql/indexes-and-query-plans.md`).

## Plan cache realities

- Parameter sniffing: a plan compiled for a selective parameter hurts
  unselective executions sharing the cache entry. `OPTION (RECOMPILE)`
  via EF hints/`FromSql`, or query restructuring, are the targeted
  escapes after diagnosis.
- Query store is your flight recorder: enable it, read regressed-query
  views during incidents instead of re-running plans by hand.
- Deadlock graphs (`XML deadlock graph` in error logs / query store)
  name the victim and the cycle; fix ordering (see
  `../ef-core/transactions-and-concurrency.md`), do not just retry hopium.

## Operational notes

- Readable secondaries (Always On) change routing and staleness
  guarantees; EF connection strings route reads deliberately, and
  read-your-write flows must stay on the primary.
- Temporal tables and system-versioned history are provider features
  with schema consequences (history tables, retention); model them
  deliberately, not by accident from a template.
- Collation is a query-semantics setting (case/accent sensitivity,
  sort orders in indexes); per-column collations are a design choice
  with index implications.

## Check before merging

- Hot queries verified with actual plans and query store in mind.
- Covering/filtered indexes justified by named queries.
- Sniffing-prone queries diagnosed before hinted.
- Read routing (if any) keeps read-your-write flows on primary.

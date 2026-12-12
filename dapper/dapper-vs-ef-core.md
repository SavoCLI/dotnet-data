# EF Core vs Dapper: choosing the data tool

Load when: Dapper vs EF Core, micro-ORM, raw SQL, query control, choosing data access, reporting queries.

## Rule

EF Core owns the write model and the schema; Dapper (or parameterized
raw SQL) owns hand-shaped reads. Picking per query shape, not per
religion, gets you change tracking where it pays and SQL control where
it matters.

## Decision shapes

| Shape | Reach for |
| --- | --- |
| CRUD with aggregates, transactions, migrations | EF Core |
| Complex reporting/analytic queries, CTEs, window functions EF cannot translate well | Dapper/raw SQL |
| High-throughput read endpoints with fixed SQL | Dapper (or EF projections with compiled queries) |
| Bulk insert/copy pipelines | Provider bulk APIs, Dapper multi-row patterns, staging tables |
| Stored-procedure-centric legacy schema | Dapper over the procedures |

## Dapper mechanics that matter

- Multi-mapping (`Query<TFirst, TSecond, ...>` with `splitOn`) stitches
  joined rows into graphs in memory; the SQL shape is yours, so the
  join order and column aliases are yours to keep sane.
- Buffered vs streamed (`buffered: false` + `yield`/async enumeration):
  buffered materialises everything (simple, memory-costly); streamed
  overlaps reading with processing and must fully consume or dispose
  the reader.
- Parameters are objects/dynamic bags; every value is parameterized,
  identifiers still need allow-lists (see the dotnet-security pack).
- No identity map, no lazy loading surprises: what the SQL returns is
  what you get, which is both the speed and the responsibility.

## Mixing both in one codebase

Hybrid is normal and healthy: EF for writes and migrations, Dapper for
the three reporting queries EF butchers. Keep the boundary explicit
(read models in their own project area), share the connection string
and migrations ownership, and never let two ORMs fight over schema
ownership. Some teams go EF-only with raw SQL escapes; that is fine
until the raw SQL count argues otherwise.

## Boundaries

Neither tool fixes a missing index or an N+1 access pattern; the SQL
still has to be good. Dapper's speed reputation comes from thin
mapping, not magic: badly shaped SQL in Dapper is exactly as slow.

## Check before merging

- Tool choice per query shape is stated; hybrids have a clear boundary.
- Raw SQL is parameterized; identifiers allow-listed.
- Dapper streaming reads are fully consumed/disposed.
- EF still owns migrations and write-side invariants.

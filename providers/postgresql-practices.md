# PostgreSQL provider practices

Load when: PostgreSQL, Npgsql, partial indexes, JSONB, upsert, advisory locks, LISTEN NOTIFY, uuidv7 Postgres.

## Rule

Postgres rewards declarative integrity: constraints, partial indexes,
and atomic upserts do work an application-level check-then-act cannot
do safely under concurrency. Lean on the database for the guarantees,
and use `EXPLAIN (ANALYZE)` as your plan reader.

## Shapes that pay

- **Partial indexes**: `WHERE` predicates in `CREATE INDEX` matching
  hot filters (active rows, per-tenant recent rows) keep indexes small
  and cache-hot.
- **Upserts**: `INSERT ... ON CONFLICT DO UPDATE` (EF/Npgsql upsert
  patterns or raw SQL) make idempotent ingestion race-free where
  check-then-insert duplicates under concurrency.
- **JSONB + GIN**: document-shaped columns with GIN indexes serve
  containment/key queries without an EAV schema; validate document
  shape at the app boundary since the column will not.
- **Advisory locks** (`pg_advisory_xact_lock`): cheap cross-process
  mutexes for migration leaders and singleton job runners, scoped to
  the transaction to avoid leaked locks.

## Identity and time

- `uuidv7` as a column type is available in PostgreSQL 18+; on earlier
  versions generate UUID v7 in the app (`Guid.CreateVersion7()` in
  .NET 9+) for time-ordered ids. See `../modelling/keys-and-identities.md`.
- `timestamptz` everywhere for instants; `timestamp` only for wall-clock
  local semantics deliberately. Npgsql maps them distinctly and mixing
  them is a class of off-by-timezone bugs.

## Boundaries and traps

- `LISTEN/NOTIFY` is a notification hint, not a durable queue: messages
  are lost if nobody listens, and payloads are small. Durable work
  belongs in tables/queues, with notify as a wake-up optimisation.
- `SELECT ... FOR UPDATE` patterns and serializable transactions need
  deadlock retry handling (see
  `../ef-core/transactions-and-concurrency.md`); lock waits are
  observable in `pg_stat_activity` during incidents.
- `ANALYZE`/`VACUUM` health underpins plan quality; autovacuum tuning
  for churning tables is operations work, scheduled before it is urgent.

## Check before merging

- Plans verified with `EXPLAIN (ANALYZE, BUFFERS)` on realistic data.
- Upserts/constraints replace check-then-act races.
- `timestamptz` for instants; advisory locks are xact-scoped.
- No durable workflow built on LISTEN/NOTIFY alone.

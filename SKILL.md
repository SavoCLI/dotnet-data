# .NET Data

Data access done properly, one small guide at a time. This file is the
router: keep it lean, load the detail only when a topic is in play.

## When this skill runs

At **initial design/planning**, before schemas and queries harden:
aggregate boundaries, key strategy, query shapes, tenancy model, and
migration strategy are data decisions that are cheap early and
expensive once data exists.

And at **review** (`savo stage review` or `savo stage quality-control`),
even if it was not loaded earlier: re-read the guides for the areas that
changed and audit the generated SQL, migration SQL, and data-layer tests
against them. Data code drifts silently; review is where the drift gets
caught. Run it at both.

## Stage discipline

- **Research**: route from the task signals below. Identify the query
  shapes, write patterns, and consistency needs before choosing tools.
- **Confirm**: name the data decisions in the plan: EF vs Dapper per
  shape, tenancy strategy, key generation, migration phases, and the
  queries that will be plan-checked.
- **Execute**: log SQL for new hot queries, keep tracking scoped to
  writes, and test migrations/data behaviour against the real engine.
- **Quality control / review**: re-read changed-area guides, inspect
  plans for hot queries, and verify migration SQL by reading it.

## Routing table

| When the task mentions | Load |
| --- | --- |
| change tracking, AsNoTracking, DetectChanges, identity map, detached entities | `ef-core/change-tracking.md` |
| N+1, query performance, client evaluation, projections in queries, split queries, lazy loading | `ef-core/query-performance.md` |
| migrations, schema evolution, expand/contract, data migrations, zero-downtime deploys | `ef-core/migrations-and-schema-evolution.md` |
| transactions, isolation levels, optimistic concurrency, rowversion, deadlocks, execution strategy | `ef-core/transactions-and-concurrency.md` |
| bulk updates, ExecuteUpdate/Delete, set-based operations, bulk insert, COPY | `ef-core/bulk-operations.md` |
| Dapper vs EF Core, micro-ORM, raw SQL, reporting queries | `dapper/dapper-vs-ef-core.md` |
| DTO projections, Select shapes, AutoMapper/Mapster, mapping entities | `mapping/dto-projections.md` |
| indexes, query plans, covering/filtered indexes, parameter sniffing | `sql/indexes-and-query-plans.md` |
| aggregates, value objects, owned types, soft delete, audit fields, entity design | `modelling/entity-design.md` |
| primary keys, Guid v7/UUIDv7, identity columns, natural keys, composite keys | `modelling/keys-and-identities.md` |
| multi-tenancy, tenant isolation, query filters, tenant context in jobs | `tenancy/multi-tenancy-data-isolation.md` |
| connection pooling, pool sizing, timeouts, transient faults, retries | `resilience/connection-pooling-and-execution-strategy.md` |
| result caching, cache invalidation, stale reads, cache keys | `caching/query-and-result-caching.md` |
| data-layer tests, migration tests, EF InMemory vs real engine | `testing/data-layer-testing.md` |
| SQL Server, filtered indexes, query store, parameter sniffing, Always On | `providers/sql-server-practices.md` |
| PostgreSQL, Npgsql, partial indexes, JSONB, upsert, advisory locks, uuidv7 | `providers/postgresql-practices.md` |
| transactional outbox, inbox dedupe, dual writes, at-least-once effects | `reliability/transactional-outbox-and-inbox.md` |
| schema design, normalization, denormalization, check/unique constraints, foreign keys | `sql/schema-design-and-constraints.md` |
| JSON columns, jsonb, document data, primitive collections, schemaless shapes | `modelling/json-columns-and-document-data.md` |
| seed data, reference data, HasData, idempotent seeding, lookup tables | `ef-core/seed-and-reference-data.md` |
| backups, restore drills, point-in-time recovery, disaster recovery, RPO/RTO | `operations/backup-restore-and-recovery.md` |

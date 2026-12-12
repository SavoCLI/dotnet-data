# dotnet-data

A Savo skill pack for doing data access properly in .NET. It is a set
of small, single-topic guides an LLM loads on demand through Savo, so
only the context a task actually needs enters the conversation: EF
Core change tracking and query performance, migrations and schema
evolution, transactions and optimistic concurrency, set-based bulk
operations, EF Core vs Dapper choices, DTO projections, indexes and
query plans, entity and aggregate design, key strategies, multi-tenancy
isolation, connection pooling and resilience, result caching,
data-layer testing, and SQL Server / PostgreSQL provider practices.

This pack runs at two moments that matter. At **initial design and
planning**, because aggregate boundaries, key generation, tenancy
strategy, query shapes, and migration phases are data decisions that
are cheap before data exists and painful after. And again at
**review** (quality-control and final-review stages), where changed
queries get their generated SQL read, migration SQL gets read by a
human, and data-layer tests get checked against the real engine
semantics they claim to prove.

## Install and use

```bash
savo install github:SavoCLI/dotnet-data
savo install github:SavoCLI/dotnet-data -g    # global
savo get-skills data
savo read dotnet-data ef-core/query-performance.md
savo stage review                             # load at review time
```

In a task prompt, ask the LLM to use Savo (`savo introduce`), then let
it route by tag and load guides as topics come up. The guides are small
on purpose: each states a rule, the mechanism that makes the naive
approach fail, the shape to use instead, where it stops applying, and
the checks to run before merging.

## Categories

| Category | Guides |
| --- | --- |
| `ef-core/` | Change tracking, query performance and N+1s, migrations/expand-contract, transactions/concurrency, set-based bulk operations, seed and reference data |
| `dapper/` | EF Core vs Dapper by query shape, hybrid boundaries |
| `mapping/` | DTO projections in SQL, mapper-library discipline |
| `sql/` | Index design from predicates, execution plans, parameterization, schema design and constraints |
| `modelling/` | Aggregates/value objects/soft delete, key strategies incl. UUIDv7, JSON columns and document data |
| `tenancy/` | Shared/schema/database isolation, query filters, job tenant context |
| `resilience/` | Connection pooling maths, timeouts, execution strategies |
| `caching/` | Result caching keys, TTLs, and invalidation ownership |
| `testing/` | Data-layer tests against real engines, migration tests |
| `providers/` | SQL Server practices (filtered indexes, query store), PostgreSQL practices (partial indexes, upserts, JSONB) |
| `reliability/` | Transactional outbox/inbox, at-least-once effects with dedupe |
| `operations/` | Backup, restore drills, point-in-time recovery, RPO/RTO |

## Stance

The database is a program, not a storage bucket for objects: generated
SQL is reviewed like code, migrations are phased like deployments,
constraints in the schema are authorities the application relies on,
and tenancy/concurrency guarantees are enforced in data predicates,
not hoped for in service code. ORMs are productivity tools with
blunt edges; this pack is about knowing where the edges are.

Part of the `SavoCLI` skill family. See the `savo-skills` contributor
guide (`Creating-A-Skill.md`) for how guides like these are written and
kept small.

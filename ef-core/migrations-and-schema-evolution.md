# Migrations and schema evolution

Load when: EF migrations, schema changes, expand contract, data migrations, rollback, migration locking, zero-downtime deploys.

## Rule

Schema evolves in phases so old and new code can run against it
simultaneously: expand (additive, backward-compatible), migrate data,
contract (remove old) only after every instance has moved. A migration
that requires stop-the-world deploys is a design smell, not rigor.

## Expand-and-contract in practice

1. **Expand**: add new columns/tables as nullable or with defaults;
   deploy code that writes both shapes (or reads new, falls back old)
   where dual-write is feasible.
2. **Backfill**: move data in batched, resumable jobs with progress
   logging, not one giant transaction in the deploy step.
3. **Contract**: switch reads fully to the new shape, deploy, then a
   later release drops the old columns/indexes. Two releases minimum
   for breaking shapes on live systems.

## Migration mechanics

- Generate migrations from the model (`dotnet ef migrations add`),
  review the generated SQL by hand before committing; scaffolding is
  not review. Rename/drop operations need explicit intent in the
  migration, because the diff-based scaffolder guesses.
- Data migrations (seed transformations, backfills) belong in reviewed
  code with idempotent, batched statements, not in `Up()` magic strings
  nobody can test.
- DDL locks tables. Large table alterations (index builds, column
  adds on huge tables) need provider-specific online options
  (`CONCURRENTLY` on Postgres, online index builds on SQL Server) and
  off-peak windows where those do not exist.
- Applied-migration state lives in the database (`__EFMigrationsHistory`);
  concurrent app instances racing `Database.Migrate()` at startup need
  a leader/lock or a dedicated migration job, never "every replica
  migrates on boot and hopes".

## Boundaries

Greenfield databases can afford cleaner cuts. The expand/contract
discipline pays once anything real runs on the schema; keep it even
when the first deploy feels too small to matter.

## Check before merging

- Migration SQL read; destructive ops are in their own later release.
- Backfills are batched, resumable, and tested on production-shaped data.
- Startup migration is single-instance (job or advisory lock).
- Rollback story written: what happens if the deploy after this aborts?

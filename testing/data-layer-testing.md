# Testing the data layer

Load when: data tests, EF tests, migration tests, Testcontainers database, query tests, seeding tests.

## Rule

Test data behaviour against the real engine semantics you ship. EF
InMemory certifies almost nothing about SQL translation, constraints,
or transactions; SQLite proves relational behaviour with SQLite
dialect; Testcontainers prove your provider. Pick per failure class,
not per convenience.

## What belongs at this layer

- **Translation**: the hot queries from `../ef-core/query-performance.md`
  execute against the real provider without client evaluation, with
  the expected SQL shape (log assertions or plan checks).
- **Constraints and concurrency**: unique indexes reject duplicates,
  concurrency tokens conflict under stale writes, FK cascades behave
  as modelled.
- **Migrations**: apply from empty and from previous release; test data
  backfills for correctness and idempotency; down-migrations where
  downgrades are supported.
- **Tenancy predicates**: cross-tenant reads/writes/raw SQL return
  nothing/wrong-row protection (see
  `../tenancy/multi-tenancy-data-isolation.md`).

## Isolation mechanics

- Fresh database or schema per test class via Testcontainers fixtures
  (see the dotnet-testing pack), per-test transaction rollback only
  where the pattern is sound (single context, no commits inside).
- Seed through production factories/builders (dotnet-testing pack's
  builders guide), not raw inserts that bypass invariants.
- Respawn/cleanup strategies that truncate between tests are fine;
  shared mutable databases across parallel tests are flake farms.

## Boundaries

Repository fakes belong in unit tests; this layer exists because fakes
cannot prove mappings. Do not let "the repository tests pass" substitute
for provider tests when EF mappings change.

## Check before merging

- New queries tested on the shipping provider (or honestly labelled).
- Migration tests cover upgrade from previous schema.
- Concurrency/tenancy cases include the failure paths, not only happy path.
- Fixtures isolate data and dispose containers reliably in CI.

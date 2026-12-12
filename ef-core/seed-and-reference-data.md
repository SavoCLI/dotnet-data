# Seed and reference data

Load when: seed data, HasData, reference data, lookup tables, seeding in migrations, idempotent seeding, environment data.

## Rule

Seed data is production data with a code address. Make it idempotent,
versioned like schema, environment-aware by injection rather than by
editing migrations per environment, and distinct from test data.

## Shapes

- **Model seed (`HasData`)**: declarative rows baked into migrations.
  Right for tiny, stable reference data (status enums-as-rows, country
  codes) whose identity is part of the model. Diff-generated, reviewed
  like schema.
- **Runtime seeders**: code that runs at startup/migration time and
  upserts reference rows by natural key. Right for larger sets,
  environment-specific rows (integration endpoints per env), and data
  that arrives from files/feeds. Must be idempotent: re-running is a
  no-op, partial runs resume.
- **Data migrations**: transformations of existing rows belong in
  migration code (see `migrations-and-schema-evolution.md`), not in
  seeders that also run on fresh databases.

## Operating discipline

- Seed by natural/upsert keys, never by "insert if table empty":
  partially-seeded tables and version upgrades both break emptiness
  checks into duplicates or misses. Upsert on the natural key and
  update changed columns deliberately.
- Version reference data like API contracts: renaming a lookup code
  breaks stored foreign keys and downstream consumers. Add new codes,
  deprecate old ones, remove in a contract release.
- Environment differences are injected (options/files per env), never
  forked seeder classes per environment that drift apart.
- Secrets never seed: credentials, API keys, and admin passwords are
  provisioned by the secret store at deploy (dotnet-security pack),
  not seeded rows with known defaults.

## Boundaries

Test fixtures and demo data are synthetic and generated (dotnet-testing
pack), never production seeders run against shared databases. Seeders
that create demo tenants/users in production-shaped environments are
a finding, not a convenience.

## Check before merging

- Seeder idempotency proven by running it twice in tests.
- Natural-key upserts; no empty-table heuristics.
- Reference-code changes follow expand/contract versioning.
- No secrets or demo identities in production seed paths.

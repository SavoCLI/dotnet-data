# Entity and aggregate design for data

Load when: entity design, aggregates, value objects, owned types, many-to-many, soft delete, audit fields, domain modeling with EF.

## Rule

Model the persistence schema to serve the domain invariants, not the
other way around. Entities carry behaviour and protect invariants;
the EF mapping is a translation layer (`IEntityTypeConfiguration`),
not a reason to make the domain anemic.

## Shapes that hold

- **Aggregates**: one aggregate root per transaction boundary. Children
  are reachable only through the root, which is where invariants get
  checked; cross-aggregate references are by id, not object graphs, so
  loading stays bounded and transactions stay sane.
- **Value objects**: replace stringly-typed concepts (`EmailAddress`,
  `Money`, `Sku`) with small types owning validation and formatting.
  Map them as owned types or converters; equality is by value, and the
  type catches misuse at compile time that a bare `string` wave-through.
- **Owned types / complex types**: EF-owned types flatten into the
  owner's table for true 1:1 value parts. Modern EF complex types
  (`.NET 8+`) are the cleaner spelling for value-object columns;
  reach for owned entities only when lifecycle is truly part-of-child.
- **Many-to-many**: explicit join entities when the link carries data
  (timestamps, roles, quantities); skip-object join tables only for
  pure association sets, reachable via the owning side's navigation.

## Cross-cutting columns

- **Audit fields** (`CreatedAt`, `UpdatedBy`): set via `SaveChanges`
  interceptors (`ISaveChangesInterceptor`) reading injected clock/user
  abstractions, not scattered assignments and never client-supplied.
- **Soft delete**: query filters + delete behaviour conversion are a
  system-wide decision. Global filters silently hide rows from every
  query including admin/restore paths; document which contexts bypass
  (`IgnoreQueryFilters`) and test the bypass paths are privileged.
- **Concurrency tokens** live on aggregate roots you actually contend
  (see `../ef-core/transactions-and-concurrency.md`).

## Boundaries

Rich domain models pay a mapping tax (constructors, private setters,
backing fields) that EF fluent configuration handles. If the model
ends up fighting the mapper in every file, the model is probably a
transaction script wearing entity clothing; simplify the domain
instead of adding reflection hacks.

## Check before merging

- Aggregates have single roots and transaction boundaries are explicit.
- Value objects own validation; primitives are not everywhere.
- Audit/soft-delete behaviour is interceptor/filter-driven, tested,
  and bypass paths are privileged and logged.
- Cross-aggregate references are by id.

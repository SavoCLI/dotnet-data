# DTO projections and mapping

Load when: DTO projections, Select projections, AutoMapper, Mapster, mapping entities to DTOs, serialization cycles, over-fetching.

## Rule

Project to the shape the caller needs, in the query where possible.
An entity is a persistence shape; a DTO is a contract shape. Mapping
between them should be explicit, tested, and placed so the database
only returns columns someone will actually send.

## Projection first

```csharp
var page = await db.Orders
    .AsNoTracking()
    .Where(o => o.CustomerId == customerId)
    .OrderByDescending(o => o.CreatedAt)
    .Select(o => new OrderSummary(
        o.Id,
        o.Total,
        o.Lines.Count(Line => Line.Shipped)))
    .ToListAsync(cancellationToken);
```

- `Select` into DTOs/anonymous types runs in SQL: column-exact,
  untracked, no fix-up tax. This is the default for read endpoints.
- Constructor projections and member-init shapes both translate;
  computation-heavy mapping (calling domain methods) flips to client
  evaluation, so keep projections to translatable expressions and do
  expensive shaping after materialisation, explicitly.
- Graph DTOs with nested collections may need split queries or
  per-shape queries; measure round trips instead of shipping cartesian
  explosions (see `../ef-core/query-performance.md`).

## Mapper libraries, honestly

AutoMapper/Mapster remove boilerplate and centralize conventions
(naming, flattening, `ReverseMap`). Their costs: convention magic that
hides mismatches until runtime, profile sprawl, and allocations in
hot mapping paths. Acceptable for cold/moderate mapping with tests
pinning every map; for hot paths or contracts, hand-written projections
or compiled explicit mappers reviewed like code are sturdier. Whatever
the tool, every map gets a round-trip test: entity -> DTO -> expected
fields, including nulls and nested shapes.

## Boundaries

Mapping is not validation: a DTO arriving from the wire still gets
bound and validated at the API boundary (dotnet-http pack), then mapped
to commands/entities. Reference cycles (parent <-> children) are a DTO
design problem; break them in the contract instead of asking the
serializer for `PreserveReferences` band-aids.

## Check before merging

- Read endpoints project DTOs in SQL; entities never cross the wire.
- Every mapper/profile has field-level tests including null cases.
- Split-query/projection decisions are explicit for graph shapes.
- No client-evaluation surprises: projections checked against logged SQL.

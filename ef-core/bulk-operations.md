# Bulk set-based operations

Load when: bulk update, ExecuteUpdate, ExecuteDelete, batch inserts, SaveChanges slow, set-based operations, COPY/bulk insert.

## Rule

Row-at-a-time ORM operations have per-row round trips and change
tracking overhead. Set-based SQL (`UPDATE ... WHERE`, bulk insert APIs)
moves the work to the server in one statement. Use EF's set-based
operations for bulk shapes, and provider bulk paths when EF's batching
cannot keep up.

## EF Core set-based surface

```csharp
await db.Products
    .Where(p => p.CategoryId == categoryId && p.Discontinued)
    .ExecuteUpdateAsync(setters => setters.SetProperty(p => p.Price, p => p.Price * 1.05m));
```

- `ExecuteUpdateAsync`/`ExecuteDeleteAsync` translate to single
  `UPDATE`/`DELETE` statements with `WHERE` from your `IQueryable`.
  They bypass the identity map and change tracking by design: tracked
  instances in the same context go stale, so clear/change context
  strategy after bulk writes.
- Setter expressions (`SetProperty`) are translatable property
  assignments; anything untranslatable fails fast, which is good.
- Return values report affected rows; use them for assertions and
  idempotency checks, not as assumptions.

## Inserts and large saves

- `AddRange` + one `SaveChanges` still round-trips per entity in most
  providers (batching helps network chatter, not server work).
  Provider bulk insert paths (SqlBulkCopy, Npgsql COPY, `DbContext`
  batch extensions) or staging-table + `INSERT ... SELECT` are the
  high-volume shapes.
- Chunk tracked saves (disable auto-detect changes, save per batch,
  clear the tracker with `ChangeTracker.Clear()`) when you must stay
  in the ORM; unbounded graphs are memory incidents.
- Import pipelines should stream-parse rows into bounded batches
  rather than materialising the whole file as entities.

## Boundaries

Set-based writes skip domain behaviour attached to entity mutation
(interceptors, domain events, audit hooks in the tracker). If those
behaviours are requirements, either invoke them explicitly around the
bulk op or stay row-based for the affected slice. Bulk endpoints also
need authorization at the statement scope: a bulk delete is one
mistyped predicate from an incident.

## Check before merging

- Bulk predicates are parameterized and tested for row counts.
- Tracked instances are refreshed/cleared after set-based writes.
- Batches are bounded in size and memory; progress is logged.
- Domain side effects skipped by bulk ops are handled explicitly.

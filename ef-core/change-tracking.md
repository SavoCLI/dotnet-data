# EF Core change tracking

Load when: change tracking, AsNoTracking, DetectChanges, identity map, tracked entities, attach/update detached, SaveChanges cost.

## Rule

Tracking is a service you pay for per entity per request: identity
resolution, relationship fix-up, snapshots, and change detection.
Use it when you will mutate and save through the context; skip it for
read-only paths, projections, and anything you hand straight to a caller.

## Mechanics that matter

- **Identity map**: within one context, an entity key resolves to one
  instance. Two queries for the same row return the same object (if
  tracking), which is why in-memory mutations leak between "separate"
  reads in one request scope.
- **Snapshots and DetectChanges**: tracked entities carry original
  values; `SaveChanges` runs detection (or it runs on demand when you
  inspect `ChangeTracker`). Large graphs pay detection over every
  tracked entry; disconnected or read-only graphs should not be tracked.
- **`AsNoTracking`**: no identity map, no fix-up, no snapshots. The same
  row materialises as distinct instances per query, which breaks
  reference-identity assumptions. `AsNoTrackingWithIdentityResolution`
  restores identity without full change tracking for cyclic DTO graphs.
- **Detached updates**: `db.Update(entity)` on a detached graph marks
  everything modified; `Attach` marks unchanged. Update-on-detached
  with stale original values surfaces as concurrency failures or
  silent overwrites; prefer load-modify-save inside one context for
  anything contentious.

## Operating discipline

- One context per request/operation (scoped in ASP.NET Core); sharing a
  context across concurrent operations is a slicing of every guarantee
  above (`InvalidOperationException` is the kind version).
- Long-lived contexts (singletons, static contexts) accumulate tracked
  graphs until memory and DetectChanges become the story of the outage.
- `AutoDetectChangesEnabled = false` plus explicit `DetectChanges()` at
  save time is the bulk-processing lever for large tracked graphs.

## Boundaries

Tracking buys relationship fix-up and update generation. If the code
only reads and projects, tracking is pure overhead. If it only writes
through set-based operations (`ExecuteUpdate`), tracking is irrelevant
by design; see `bulk-operations.md`.

## Check before merging

- Read-only/projection queries use `AsNoTracking` (or projections).
- No long-lived/singleton `DbContext`; no concurrent use of one context.
- Detached graphs are loaded fresh or attached deliberately, with
  concurrency tokens intact.
- Bulk tracked saves disable auto-detect changes or chunk the work.

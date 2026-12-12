# EF Core query performance

Load when: N+1 queries, EF query performance, client evaluation, projections, split queries, Include vs filtered include, IQueryable pitfalls.

## Rule

EF Core generates SQL; your job is to make the generated SQL the query
you meant, executed once, returning only the columns you need, over a
context that is not quietly evaluating in client memory. Most EF
performance incidents are visible in one round of query logging.

## The failure shapes

- **N+1**: lazy loading or per-item queries turn one screen into
  hundreds of round trips. Prefer eager loading with `Include` for the
  fixed graph, or a projection that fetches exactly the DTO shape in
  one query. Lazy loading proxies hide the cost until production.
- **Client evaluation**: methods/translations the provider cannot turn
  into SQL either throw (strict paths) or silently pull tables into
  memory (older behaviours). Log SQL in development
  (`LogTo` sensitive-data gate kept off in prod) and read it.
- **Over-fetching**: returning entities where a DTO projection suffices
  pays for every column, tracking, and fix-up. `Select` projections are
  untracked, column-exact, and shaped for the caller.
- **Cartesian explosion**: multiple collection `Include`s multiply rows
  in one `JOIN`. `AsSplitQuery()` trades more round trips for sane
  result materialisation; choose per graph shape, not by habit.
- **Deferred execution surprises**: an `IQueryable` passed around and
  enumerated twice (Count then ToList, Any then loop) runs twice.
  Materialise once at the boundary (`ToListAsync`) with a cancellation
  token.

## Query construction discipline

- Filters first, ordering second, paging last, always with a stable
  `OrderBy` before `Skip/Take` (see the dotnet-http pack pagination).
- `AsNoTracking` for read paths (see `change-tracking.md`); projections
  for anything crossing a process boundary.
- Compiled queries (`EF.CompileAsyncQuery`) amortise translation for
  fixed-shape hot queries; they do not fix bad SQL, they regenerate it
  faster.
- Parameters everywhere; interpolated `FromSql` binds values, raw
  concatenation is injection (see the dotnet-security pack).

## Boundaries

One-off admin queries can be ugly; hot endpoints cannot. When EF's
translation cannot express the needed shape efficiently (complex
window logic, provider-specific operators), drop to parameterized raw
SQL or Dapper for that path (`../dapper/dapper-vs-ef-core.md`) instead
of fighting the translator.

## Check before merging

- SQL logged and read for every new hot query; round-trip count known.
- No lazy loading in request paths; projections for DTO responses.
- No `IQueryable` enumerated more than once; tokens forwarded.
- Split-query decision made explicitly for multi-collection includes.

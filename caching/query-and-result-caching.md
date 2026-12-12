# Caching query results safely

Load when: query caching, result caching, cache invalidation, EF caching, stale data, cache keys, distributed cache.

## Rule

A cache is a second copy of the truth with an invalidation problem.
Cache read models whose staleness you can bound and name, key them by
everything that shapes the result (tenant included), and expire or
invalidate on write paths you control. Caching to hide a slow query
without fixing it mortgages the incident.

## Keys and shapes

- Key = query identity + parameters + tenant/principal scope +
  schema/data version. A cache key missing the tenant is a
  cross-tenant leak with a TTL (see
  `../tenancy/multi-tenancy-data-isolation.md`).
- Cache DTOs/read models, not tracked entities; deserialized entities
  detached from their context invite update accidents.
- Absolute TTL for correctness-bound data, sliding only where
  hit-pattern staleness is acceptable. Stampede protection
  (single-flight/locking per key) on expensive recomputations.

## Invalidation that actually happens

- Write-through on the paths you own (invalidate on save) plus TTL as
  backstop for paths you do not (other services writing the same tables).
- Tag/version-based invalidation (per-aggregate version stamps in keys)
  scales better than key enumeration; write paths bump versions they
  own.
- Second-level EF caches are provider/module-specific and notoriously
  easy to mis-scope; prefer explicit application-level caching of read
  models where the key design is visible in code review.

## Boundaries

HTTP-layer caching (ETag/output cache in the dotnet-http pack) and
data-layer caching stack: an aggressive HTTP cache in front of a stale
data cache compounds the effective TTL. Budget staleness end to end.

## Check before merging

- Cache key includes tenant/principal and parameters; tested cross-tenant.
- TTL and invalidation owner named per cached shape.
- Cached payloads are DTOs, sized sanely, with stampede protection
  on expensive entries.
- Staleness bound is documented where users can observe it.

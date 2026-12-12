# Multi-tenancy data isolation

Load when: multi-tenancy, tenant isolation, query filters, tenant resolution, background jobs tenant context, cross-tenant leaks.

## Rule

Tenant isolation is a data-layer property, not a UI filter. Every query,
cache key, job, and export must carry the tenant context from the
authenticated principal, and the schema strategy (shared table, schema
per tenant, database per tenant) is chosen by isolation and operational
cost, not fashion.

## Strategies

- **Shared database, tenant column**: cheapest operations, one schema
  to migrate. Isolation depends on every query filtering by tenant:
  global query filters help for the happy path and silently fail for
  raw SQL, set-based operations, joins, and any context created without
  the filter setup.
- **Schema per tenant** (Postgres `search_path`, SQL Server schemas):
  stronger separation, migration fan-out per tenant, connection and
  `search_path` discipline required.
- **Database per tenant**: strongest isolation and noisy-neighbour
  control, highest operational cost (backups, migrations, pooling per
  tenant). Reserved for regulated/high-value tenants or huge scale
  differences.

## Enforcement mechanics

- Resolve tenant server-side from authentication claims (never a
  client-supplied tenant id used as authority), stamp it into the
  DbContext via interceptor/query filter, and include it in every
  cache key and message envelope.
- Background jobs and consumers re-establish tenant context from the
  message/job payload, which is tenant-scoped data; a job without
  tenant context running unfiltered queries is a cross-tenant breach
  queued for later.
- Raw SQL, `ExecuteUpdate/Delete`, and Dapper paths bypass EF query
  filters by nature: they need explicit tenant predicates, reviewed
  like authorization code (see the dotnet-security pack's IDOR guide).
- Admin/support cross-tenant access goes through explicit, logged
  bypass paths (`IgnoreQueryFilters` guarded by policy), never by
  "temporarily removing the filter".

## Boundaries

Row-level security (Postgres RLS, SQL Server views/predicates) can be a
defense-in-depth seatbelt under app-level filtering, at real
operational complexity. It complements, not replaces, application
checks, and must be tested with the app's actual roles.

## Check before merging

- Tenant comes from claims; query filters/interceptors cover EF paths.
- Raw SQL and set-based ops carry explicit tenant predicates.
- Jobs/messages carry and restore tenant context.
- Cross-tenant tests exist for read, write, export, and job paths.

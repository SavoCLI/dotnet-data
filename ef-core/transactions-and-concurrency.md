# Transactions, isolation and optimistic concurrency

Load when: transactions, isolation levels, optimistic concurrency, rowversion, deadlocks, execution strategy, retrying SaveChanges.

## Rule

Decide what concurrent writers must be protected from, then choose the
cheapest mechanism that provides it: optimistic concurrency tokens for
lost updates, transactions for multi-statement atomicity, and isolation
levels only as high as the anomaly you actually fear.

## Optimistic concurrency

- Map a concurrency token (`[Timestamp]`/`[ConcurrencyCheck]`, commonly
  a `byte[]` rowversion on SQL Server or `xmin` on Postgres handled by
  the provider) so `SaveChanges` fails with `DbUpdateConcurrencyException`
  on stale writes instead of silently overwriting.
- Handle it as a domain outcome: reload, merge per your rules, or
  surface 409 Conflict. Retrying blindly replays the same stale graph.
- Last-write-wins is a legitimate choice for low-contention reference
  data; make it explicitly (no token) rather than by forgetting.

## Transactions and isolation

- `SaveChanges` is one transaction per call by default. Multi-call
  atomicity uses explicit transactions (`BeginTransactionAsync`) or
  ambient `TransactionScope` sparingly; distributed flows escalate to
  MSDTC/2PC latency and availability costs quickly.
- Isolation: read-committed (default) prevents dirty reads; repeatable
  read and serializable prevent phantoms/repeatable-read anomalies at
  the price of deadlocks and retries. Choose by named anomaly, and
  expect to handle `DbUpdateException`/deadlock retries where you
  raise the level.
- Execution strategies (`EnableRetryOnFailure`) wrap transient-fault
  retries including transaction replays. Retrying a unit of work means
  re-running its delegate from scratch; code inside must be
  re-executable (re-query, re-apply), not a captured stale graph.

## Deadlocks and lock ordering

- Consistent resource ordering (touch rows in key order) prevents most
  deadlocks; where order is data-driven, retry logic is the seatbelt.
- Keep transactions short; holding locks across HTTP calls, user think
  time, or file IO serialises everyone behind you.
- Command timeouts bound the damage of a stuck transaction; see
  `../resilience/connection-pooling-and-resilience.md`.

## Boundaries

Optimistic concurrency does not replace uniqueness constraints:
two writers with fresh tokens can still insert the same natural key.
Constraints in the schema are the authority; tokens protect updates.

## Check before merging

- Contended entities carry concurrency tokens; conflicts map to 409s.
- Transactions are short, ordered consistently, and never span IO waits.
- Retry strategies wrap re-executable units of work, with budgets.
- Isolation level is justified by a named anomaly, not cargo-culted.

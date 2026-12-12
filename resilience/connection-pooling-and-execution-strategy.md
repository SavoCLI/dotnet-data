# Connection pooling, timeouts and execution strategies

Load when: connection pooling, connection strings, timeouts, execution strategy, transient faults, EnableRetryOnFailure, pool exhaustion.

## Rule

Connections are pooled, bounded, and timed. Pool exhaustion, leaked
connections, and retry storms are configuration failures with code
symptoms; size the pool from concurrency math, set every timeout
deliberately, and retry only re-executable units of work.

## Pooling essentials

- Providers pool connections by default (SqlClient, Npgsql). The pool
  is per-process, keyed by the full connection string: varying one
  character (password rotation mid-deploy, app-name casings) forks
  pools and doubles server-side connections.
- `Maximum Pool Size` is a budget you grant **per instance**: 100
  instances × 100 pool = disaster maths against the server's limits.
  Size from peak concurrent queries your latency budget allows, and
  watch pool-wait timeouts as the signal you sized wrong.
- `Minimum Pool Size` warms the pool for latency-sensitive starts;
  idle pruning and lifetime settings differ per provider, so read your
  provider's options instead of copying connection strings.

## Timeouts at every layer

- Connect timeout, command timeout, and transaction lifetime are
  separate knobs; the defaults (15s/30s class values) are rarely the
  ones your SLO would choose. Set them from budgets: a request that
  must finish in 800ms cannot afford a 30s command timeout.
- Cancellation tokens from the HTTP request should reach EF/Dapper
  calls; a client that gave up should not keep a connection and locks.

## Execution strategies

`EnableRetryOnFailure` (or Polly around the data layer) retries
transient faults, but only within the strategy's transaction rules:
retried units must re-execute from scratch (fresh context/query),
never resume a half-applied graph. User-initiated transactions under a
retrying strategy need the strategy's transaction handling, not
hand-rolled nested retries that double-retry into storms. Circuit
breaking (Polly) belongs around failing downstreams, layered above
per-command timeouts, not instead of them.

## Boundaries

Pooling does not fix leaked undisposed connections/contexts: `await
using` contexts, queries fully consumed or disposed (see Dapper
streaming), and no long-held open transactions.

## Check before merging

- Pool size reasoned per instance against server limits; connection
  strings canonical (no per-call variation).
- Command/connect timeouts derive from the endpoint budget.
- Retries wrap re-executable units with bounded attempts/jitter.
- Cancellation tokens flow into every data call.

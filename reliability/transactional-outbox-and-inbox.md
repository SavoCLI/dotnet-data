# Transactional outbox and inbox

Load when: transactional outbox, inbox pattern, exactly-once effects, dual writes, event publication atomicity, message dedupe.

## Rule

A database commit and a message publish cannot be atomic together, so
do not pretend otherwise: write the event to an outbox table in the same
transaction as the domain change, publish from the outbox, and dedupe
on the consumer. The dual-write (save, then send) loses events exactly
when it matters most.

## The pattern

1. Domain change and outbox row commit in one transaction: the state
   change and the intention to publish are atomic.
2. A relay (polling publisher with `FOR UPDATE SKIP LOCKED` claiming,
   or change-data-capture) reads unpublished rows in commit order,
   publishes to the broker, and marks rows dispatched (or deletes
   them) in a second transaction.
3. Consumers record processed message ids in an inbox table within
   their own transaction, skipping duplicates on redelivery.

Delivery is at-least-once end to end. "Exactly once" is a property of
the dedupe + idempotent handler combination, not of the transport.

## Mechanics that matter

- **Ordering**: outbox rows publish in commit order per aggregate;
  consumers that need per-aggregate sequencing check sequence numbers
  instead of assuming broker order, especially with parallel relays.
- **Relay throughput**: batch claiming with row locks, index on
  `(dispatched_at)`/id for the pending scan, and retention/cleanup of
  dispatched rows (archive or delete on a schedule, not unbounded growth).
- **Poison events**: an event that always fails publishing must not
  block the relay queue forever; attempts counter, backoff, dead-letter
  state with alerting, and a replay path.
- **Payloads are contracts**: outbox rows carry versioned event DTOs,
  not entities. Schema evolution follows the messaging rules
  (additive changes, upcasters/consumers tolerant of old versions).

## Boundaries

If the downstream is same-database (another schema/table), a shared
transaction may make the outbox unnecessary. If both writes are yours
and loss is acceptable, simpler might win. The outbox earns its keep
the moment a commit and a publish must agree.

## Check before merging

- Domain write and outbox insert share one transaction, tested by
  forced publisher failure (event still not lost).
- Relay claims rows safely under concurrency and bounds retries.
- Consumers dedupe by message id before applying effects.
- Dispatched-row retention/cleanup is scheduled and monitored.

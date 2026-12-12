# Schema design: constraints, normalization, deliberate denormalization

Load when: schema design, normalization, denormalization, check constraints, unique constraints, foreign keys, integrity in database.

## Rule

Constraints in the database are the authority every writer obeys,
including the ones you did not foresee. Application checks are UX and
early feedback; unique/check/FK constraints are guarantees. Design the
schema normalized by default, denormalize on measured evidence.

## Constraint shapes

- **Unique constraints** on natural business keys (tenant + external id,
  SKU per catalogue) turn application race conditions into database
  rejections. Catch the violation and translate it to a domain conflict
  (409), do not let raw constraint exceptions become 500s.
- **Check constraints** for invariants the domain also enforces
  (`Quantity >= 0`, status in set, `EndDate >= StartDate`): cheap,
  always on, visible in plans and bulk operations alike.
- **Foreign keys** on for integrity, with deliberate delete behaviour
  (`RESTRICT` default thinking; `CASCADE` only where children are
  truly owned parts, because cascades delete faster than reviewers
  read). Deferred constraints where multi-row transactions need
  temporary inconsistency inside the transaction only.
- **NOT NULL** by default; nullable means "unknown/absent is a state",
  and needs a query-semantics decision (three-valued logic surprises
  are a perennial source of missing rows).

## Normalization, honestly

Start normalized to about 3NF: one fact in one place, updates in one
join away. Denormalize for measured read patterns (reporting
projections, counters, search documents) with the write cost and
reconciliation story written down: who updates the copy, when, and how
drift is detected. Denormalized copies maintained by triggers nobody
remembers are future incidents.

## Provider specifics

Exclusion constraints (Postgres ranges), filtered/partial indexes,
and check-constraint enforcement in bulk paths vary; see
`../providers/` for the provider-shaped versions of these rules.

## Boundaries

Constraints cannot express cross-aggregate workflows or money rules
that need application logic; those stay in domain code with
transactions (see `../ef-core/transactions-and-concurrency.md`).
Constraints also cannot be retrofitted casually onto dirty data:
clean first (expand-and-contract, see
`../ef-core/migrations-and-schema-evolution.md`).

## Check before merging

- Every business invariant has a constraint or a named reason it cannot.
- Delete behaviours are chosen per relationship, not inherited defaults.
- Denormalized copies name their writer, refresh path, and drift check.
- Constraint violations surface as domain conflicts, not 500s.

# Keys and identities

Load when: primary keys, Guid, sequential Guid, UUID v7, identity columns, natural keys, composite keys, client-generated ids.

## Rule

Keys are forever and get embedded in URLs, logs, caches, and partner
systems. Choose for insert locality, enumerability resistance, and
sorting story before the first table ships, because changing keys later
is a data migration project, not a refactor.

## Options and their physics

- **Sequential Guids (UUID v7)**: globally unique, client-generable
  (offline inserts, distributed creation), and time-ordered so indexes
  insert near the right edge instead of scattering across pages.
  `.NET 9+` exposes `Guid.CreateVersion7()`. Prefer this for
  distributed/external ids.
- **Random Guids (v4)**: unique and unguessable enough, but random
  insert positions fragment indexes and defeat range locality. Fine
  where insert pattern is already random or volume is low.
- **Database identity/sequence** (`IDENTITY`, sequences, Postgres
  `GENERATED ALWAYS AS IDENTITY`): compact, ordered, single-writer
  friendly. Not client-generable, and sequential ids are enumerable:
  authorization must never lean on unguessability (see the
  dotnet-security pack's object-level authorization guide).
- **Natural keys**: real-world unique attributes (SKU, ISO codes) make
  good alternate keys/uniqueness constraints, poor primary keys once
  formats change or merges arrive. Model them as unique indexes over
  surrogate PKs unless immutability is contractual.

## Composite keys

Use them when the key is genuinely compound in the domain (tenant +
external id). They leak into every FK and API route; most "composite"
keys are really a surrogate id plus a unique composite alternate key.
Decide which one the API exposes and keep it stable.

## Boundaries

External systems will quote your ids back at you. Never embed meaning
(tenant, sequence hints, type tags) in public ids unless that meaning
is the documented contract, and never let id generation become an
information oracle about other tenants' volumes beyond your design.

## Check before merging

- Key strategy picked for locality and generation point, stated in the PR.
- Sequential ids are never treated as authorization (object-level
  checks still apply).
- Natural keys are unique-constrained alternates, not assumed PKs.
- Ids crossing trust boundaries are parsed/validated as the chosen type.

# Backup, restore and recovery drills

Load when: backups, restore drills, point-in-time recovery, disaster recovery, RPO, RTO, migration rollback safety.

## Rule

A backup that has never been restored is a hypothesis. Recovery is a
rehearsed procedure with measured RTO/RPO, tested restores on schedule,
and migrations whose rollback story is written before they ship.

## Backup shapes

- **Base backups + WAL/archive logs** for point-in-time recovery
  (Postgres WAL archiving, SQL Server log backups): the difference
  between "restore to yesterday" and "restore to 14:03, before the bad
  deploy".
- **Snapshots** (managed DB/volume snapshots) are fast to take and
  easy to over-trust: verify they include transaction-log consistency
  for your engine, and that snapshot retention spans your detection
  window for logical corruption (a bad migration discovered on day 3
  needs backups older than day 3).
- **Cross-region copies** where RTO/RPO demands surviving region loss;
  test the failover, not just the copy's existence. Encrypted backups
  need key escrow tested too: a restore that cannot decrypt is a
  well-preserved loss.

## The restore drill

1. Restore the latest backup to an isolated environment on schedule
   (weekly at minimum for tier-one data), automatically where possible.
2. Run smoke checks: row counts per critical table, checksum/sample
   queries, application boot against the restored data.
3. Measure actual RTO (time to usable) and achieved RPO (data-loss
   window) against objectives; alert when drills fail or drift.
4. Rotate drill targets so old backups are proven too, not only the
   newest.

## Migration interplay

- Expand-and-contract migrations (see
  `../ef-core/migrations-and-schema-evolution.md`) make rollbacks
  mostly "redeploy previous code", because schema stays compatible.
  Irreversible steps (dropped columns, transformed data) are scheduled
  in contract releases after backups prove out.
- Before destructive migrations: verified backup taken and labelled
  with the migration id, so recovery can target pre-migration state.

## Boundaries

Backups are not replication: synchronous replicas share your logical
corruption instantly, and async replicas lag by design margins.
Replication serves availability; backups serve time travel. You need
both stated separately.

## Check before merging

- Destructive migrations name their pre-migration backup and rollback path.
- Restore drill schedule exists with measured RTO/RPO vs objectives.
- Backup encryption keys are escrowed and restore-tested.
- Retention spans the corruption-detection window, not just storage cost.

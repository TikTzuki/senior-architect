# Change Data Capture

**Rule: change capture tells you *that* a row changed and in what commit order, never *why*, and
only for as long as the source keeps its log.** Polling by timestamp cannot even promise the first
part; log-based capture promises it at the cost of a log that someone must keep draining.

Part of the data-architecture set: [analytics on the production database](analytics-on-production-database.md) ·
[analytics pipeline correctness](analytics-pipeline-correctness.md) ·
[analytics semantics](analytics-semantics.md) ·
**change data capture** (this file) · [raw data landing zone](raw-data-landing-zone.md) ·
[tables on object storage](tables-on-object-storage.md) ·
[federated data access](federated-data-access.md) ·
[data contracts](data-contracts.md) · [stream processing](stream-processing.md) ·
[versioned metrics](versioned-metrics.md) · [data quality checks](data-quality-checks.md) ·
[deletion across copies](deletion-across-copies.md) · [ML training data](ml-training-data.md)

## Contents

- [The anti-pattern](#the-anti-pattern)
- [Why development hides it](#why-development-hides-it)
- [Where timestamp polling loses rows](#where-timestamp-polling-loses-rows)
- [Log-based capture and its own failure modes](#log-based-capture-and-its-own-failure-modes)
- [A row change is not a business event](#a-row-change-is-not-a-business-event)
- ["Connector running" is not health](#connector-running-is-not-health)
- [Review checklist](#review-checklist)

## The anti-pattern

```sql
-- every minute
SELECT * FROM orders
WHERE updated_at > :cursor
ORDER BY updated_at
LIMIT 10000;
-- cursor := max(updated_at) in batch; save cursor; then write batch to the warehouse
```

It looks incremental, cheap and complete. It is none of the three once the table is large, the
writers are concurrent, and the target occasionally fails.

## Why development hides it

- **One writer, short transactions.** Locally a row's `updated_at` and its commit are microseconds
  apart, so a cursor on the timestamp never overtakes an uncommitted row.
- **No hard deletes in the fixtures**, so nobody notices that a `SELECT` cannot return a row that
  no longer exists.
- **The consumer is never down for long.** Log retention, slot lag and re-snapshots only appear
  when a consumer stops for hours on a busy primary.
- **Every change is made by the application.** The manual `UPDATE` an operator runs during an
  incident, and what downstream does with it, is never in a test.

## Where timestamp polling loses rows

**1. Transactions that commit behind the cursor.** In PostgreSQL `now()` and `DEFAULT now()` give
the *transaction start* time, not the commit time. A transaction that begins at 09:59:58 and
commits at 10:00:05 writes rows stamped 09:59:58. A poll at 10:00:00 cannot see them yet, moves
the cursor to 10:00:00, and every later poll filters them out. The rows are lost permanently and
silently. The longer your longest write transaction, the wider the gap. If you must poll, trail
the cursor behind the current time by more than the longest transaction you allow, and dedupe the
overlap you re-read.

**2. Ties at the batch boundary.** A bulk update stamps thousands of rows with one timestamp. With
`LIMIT`, a batch can end in the middle of a tie, and `> :cursor` then skips the rest. Page on a
composite key, `(updated_at, id) > (:ts, :id)`, never on the timestamp alone.

**3. Cursor saved before the write.** Saving the cursor and then writing the batch means a failed
write skips that batch for good. Advance the cursor only after the target write commits, ideally
in the same transaction as the write, and make the write idempotent so a re-read is harmless.

**4. Deletes are invisible.** A hard-deleted row is simply absent from the next poll, so the copy
keeps it forever. Polling forces soft deletes on the source or full reconciliation on the target;
see [analytics-pipeline-correctness](analytics-pipeline-correctness.md).

**5. The poll is load on the primary.** A short interval on a large table is an index scan every
minute competing with transactions; see
[analytics-on-production-database](analytics-on-production-database.md).

## Log-based capture and its own failure modes

Log-based CDC (PostgreSQL logical decoding, MySQL row-based binlog, SQL Server and Oracle change
logs, typically read by a connector such as Debezium) reads the write-ahead log instead of
querying tables. Each change carries a source position (LSN or binlog file and offset), arrives in
commit order, and includes deletes. To emit the *previous* values of non-key columns, PostgreSQL
needs `REPLICA IDENTITY FULL` on the table and MySQL needs `binlog_row_image = FULL`; without them
"before" images are partial.

That solves polling's correctness problems and introduces new ones:

**1. The seam between snapshot and stream.** A new pipeline first copies existing rows, then
follows the log from the position the copy started at. Rows that change while a multi-hour
snapshot runs arrive twice, once from each side, and possibly in the wrong order. The target must
apply by key and source position, so a snapshot row never overwrites a newer streamed change.

**2. A stopped consumer fills the primary's disk.** A PostgreSQL replication slot keeps every WAL
segment its consumer has not confirmed. A consumer down over a weekend on a busy database keeps
WAL growing until the primary runs out of disk, and the usual emergency fix, dropping the slot,
discards the position and forces a full re-snapshot. Cap it with `max_slot_wal_keep_size`
(PostgreSQL 13+), which invalidates the slot rather than the database, and alert on slot lag in
bytes long before the cap. MySQL fails the opposite way: binlog expiry deletes changes the
connector has not read yet, and the connector must re-snapshot.

**3. Redelivery after restart.** Connectors confirm their position periodically, not per event, so
a restart replays everything since the last confirmation. Every consumer must be idempotent on
the source position or business key; see
[message-delivery-semantics](message-delivery-semantics.md).

**4. Failover loses the slot.** Before PostgreSQL 17, logical slots lived only on the primary. After
a failover the new primary has no slot, and changes written between the last confirmed position
and the promotion are not captured. Plan for it explicitly: synchronized failover slots where
available, or a documented re-snapshot after promotion.

**5. Source DDL reaches consumers unannounced.** A renamed column or a new enum value goes through
the log like any other change. Consumers either break or, worse, silently drop the column. Treat
the captured tables as a published contract; see [api-contracts](api-contracts.md).

## A row change is not a business event

A captured change says `status` went from `PENDING` to `COMPLETED` on order 1001. It cannot say
whether a payment was captured or an operator corrected a stuck record by hand. A downstream
consumer that sends a receipt on every `COMPLETED` row will email a customer for money they never
paid, because CDC cannot tell intent from data repair.

- **Feeding analytics and search with CDC is fine.** Those consumers want the state, not the intent.
- **Triggering workflows from table changes is not.** Emit the intent explicitly, as a domain event
  written by the application, typically through an outbox table in the same transaction.
- **The two combine well.** CDC on the *outbox* table delivers application-authored events with
  log-based ordering and no polling; see [message-delivery-semantics](message-delivery-semantics.md)
  and [event-sourcing-and-cqrs](event-sourcing-and-cqrs.md).

## "Connector running" is not health

A connector can report `RUNNING` while its slot is hours behind and the primary's disk is filling.
Measure the pipeline, not the process:

```sql
-- PostgreSQL: bytes of WAL each slot is holding back
SELECT slot_name, active,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), confirmed_flush_lsn)) AS retained
FROM pg_replication_slots;
```

- **Retained log per slot**, in bytes, against the disk headroom and the retention cap
- **End-to-end lag** in time, from source commit to applied at the destination
- **Destination applied position**, so consumers know which source position the data reflects
- **Reconciliation at a position**: row counts and monetary totals at the target match the source
  as of the same position, which is the only evidence that nothing was lost or doubled

## Review checklist

- [ ] No incremental extraction pages on a timestamp alone; ties are broken by a unique key
- [ ] Any timestamp cursor trails "now" by more than the longest write transaction, with dedupe
- [ ] The cursor or offset advances only after the target write commits
- [ ] Deletes are captured (log-based, tombstones or soft delete), not silently missed
- [ ] Snapshot-plus-stream applies by key and source position; older never overwrites newer
- [ ] Replication slots have a WAL cap and a lag alert; MySQL binlog retention exceeds the
      longest tolerable consumer outage
- [ ] Consumers are idempotent on source position or business key
- [ ] Failover behaviour for logical slots is designed, not discovered
- [ ] Workflows are triggered by application-authored events (outbox), not by raw row changes
- [ ] Monitoring covers retained log bytes, lag, applied position and reconciliation, not
      connector status

---

*Synthesized from TechCraft's Data Architecture series, part P3
([collection](https://www.patreon.com/collection/2451327)). From the post: the
uncommitted-write gap in `updated_at` polling, composite cursors, the cursor-before-write and
hard-delete failures, the snapshot/stream overlap, the replication slot that fills the primary's
disk and the forced re-snapshot, redelivery after restart, the manual-correction example of a row
change without intent, and monitoring position, lag and log headroom. This repository's: the
transaction-start timestamp root cause and the trailing cursor, before-image settings, the MySQL
binlog-expiry inverse, slot loss on failover, source DDL as a contract, CDC on the outbox, the
slot query, and the checklist.*

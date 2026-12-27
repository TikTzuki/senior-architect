# Tables on Object Storage

**Rule: an object store is consistent per object; a table is many objects.** Without a table
format, readers see half-written batches and files deleted under them. With one, you gain atomic
snapshots and take on commit conflicts and maintenance that, done wrong, breaks the same readers.

Part of the data-architecture set: [analytics on the production database](analytics-on-production-database.md) ·
[analytics pipeline correctness](analytics-pipeline-correctness.md) ·
[analytics semantics](analytics-semantics.md) ·
[change data capture](change-data-capture.md) · [raw data landing zone](raw-data-landing-zone.md) ·
**tables on object storage** (this file) ·
[federated data access](federated-data-access.md) ·
[data contracts](data-contracts.md) · [stream processing](stream-processing.md) ·
[versioned metrics](versioned-metrics.md) · [data quality checks](data-quality-checks.md) ·
[deletion across copies](deletion-across-copies.md) · [ML training data](ml-training-data.md)

## Contents

- [The anti-pattern](#the-anti-pattern)
- [Why development hides it](#why-development-hides-it)
- [A directory of files is not a table](#a-directory-of-files-is-not-a-table)
- [What a table format fixes](#what-a-table-format-fixes)
- [What a table format adds or leaves open](#what-a-table-format-adds-or-leaves-open)
- [Review checklist](#review-checklist)

## The anti-pattern

```
writers (every pod, every 30 s)            readers
   │  PUT s3://lake/clicks/user_id=8812/part-<uuid>.json   (40 KB)
   │  PUT ...                                              spark.read.json("s3://lake/clicks/")
   ▼                                                       trino: SELECT ... FROM clicks
 s3://lake/clicks/   ← "the table" is whatever the prefix lists right now
```

Each `PUT` succeeds and is immediately readable. Strong per-object consistency, which S3 and
GCS both provide, is real. It is also not the guarantee a table needs.

## Why development hides it

- **A few hundred files.** Listing and planning are instant, so file count never looks like a
  cost.
- **One writer that never crashes mid-batch**, so no reader ever sees part of a write.
- **No concurrent maintenance.** Nothing compacts or deletes files while a test query runs.
- **One producer version.** Every file has the same schema, so schema-on-read seems to just work.

## A directory of files is not a table

**1. Partial batches are visible.** A job that writes 100 files and dies after 73 leaves 73 files
that every reader listing the prefix will include: the dataset is 27% short and nothing says
so. The retry writes all 100 again, and now 73 batches' worth of rows are duplicated. A
`_SUCCESS` marker or manifest file helps only readers that check it; it is a convention, not
an enforcement.

**2. Readers race writers and cleanup.** A query that lists the prefix while a writer is midway
reads a mixture of old and new files. An overwrite or compaction that deletes old files while a
long query is still reading them fails that query, or makes it silently skip data, depending on
the engine.

**3. Small files make planning the bottleneck.** Thousands of files per partition mean thousands
of list and metadata calls to the store and the catalog, a driver holding the whole file list in
memory, and a per-file open and footer read that can cost more than the data. Engines can fail
in planning before reading a single row. The usual causes are partitioning on a
high-cardinality key (`user_id`) and streaming writers committing every few seconds. File sizes
of a few hundred megabytes after compaction are a typical target; every commit interval is a
trade between freshness and file count.

**4. Nothing rejects a schema change.** A producer that starts writing `amount` as `"120000 VND"`
or switches timestamps from ISO-8601 to epoch seconds succeeds at every write. Files with
different types for the same column then make readers fail, or cast to `NULL` and under-count,
depending on the engine. Schema-on-read did not remove the contract, it moved the breakage to
every consumer; see [raw-data-landing-zone](raw-data-landing-zone.md).

## What a table format fixes

Iceberg, Delta Lake and Hudi redefine the table as *the files listed by the current metadata
snapshot*, not the files under a prefix:

- A write adds files, then commits a new snapshot by atomically swapping one pointer in the
  catalog or log. Files from a crashed write are never referenced, so they are invisible.
- A reader resolves the current snapshot once and reads exactly that file list, however many
  commits happen during the query (snapshot isolation).
- Schema changes are metadata operations checked for compatibility, and old snapshots allow time
  travel and rollback of a bad load.

That solves failure modes 1, 2 and 4 at the table level. It changes the rest of the job rather
than ending it.

## What a table format adds or leaves open

**1. Concurrent writers conflict.** Commits are optimistic. Appends to disjoint files usually
both succeed, but two `MERGE`, `UPDATE`, `DELETE` or overwrite jobs touching the same files
conflict, and one fails or retries. A streaming upsert and a backfill on the same partitions can
retry each other into a stall. Give each table, or each partition range, one writer, or route
writes through one job.

**2. Maintenance is a production dependency.** Every update writes new files and leaves the old
ones referenced by older snapshots. Without scheduled compaction, snapshot expiry, orphan-file
removal and manifest rewriting, metadata and file counts grow until planning slows and storage
costs climb. Deleted rows also stay physically present in old snapshots until they expire, which
matters for erasure requests; see [data-retention-and-history](data-retention-and-history.md).

**3. Over-eager cleanup breaks readers and writers.** Expire snapshots or vacuum with a retention
shorter than your longest query or your rollback window, and running queries fail with missing
files and rollback stops being possible. Run orphan-file removal with too short a minimum age
and it deletes files a write in progress has not committed yet, corrupting that write. Retention
must exceed the longest query, the rollback window and the longest write.

**4. ACID is per table and knows nothing about meaning.** Two tables committed by separate jobs can
be observed at inconsistent points. Two copies of the same payment with different event ids are
both valid rows in a valid snapshot. Deduplication, reconciliation and cross-table consistency
remain pipeline work; see [analytics-pipeline-correctness](analytics-pipeline-correctness.md).

**5. A scan engine is not a serving layer.** Queries over object storage pay for remote metadata
reads and file opens on every run. That suits batch, ML and ad-hoc work; dashboards with many
concurrent users and second-level latency targets still need a serving store or materialized
results in front.

## Review checklist

- [ ] Readers query a table format or honour a commit marker, never "whatever the prefix lists"
- [ ] A failed write cannot leave partially visible data, and its retry cannot duplicate rows
- [ ] Partitioning uses low-cardinality keys (date, hour, region), not user or entity ids
- [ ] Streaming commit intervals and compaction keep files at a sensible size
- [ ] Producer schema changes are checked before landing, not discovered by readers
- [ ] Each table or partition range has one writer; conflicting `MERGE`/overwrite jobs are
      serialized
- [ ] Compaction, snapshot expiry, orphan removal and manifest rewrite are scheduled and owned
- [ ] Snapshot and vacuum retention exceed the longest query, rollback window and longest write
- [ ] Erasure accounts for data still held in unexpired snapshots
- [ ] High-concurrency dashboards are served from a serving store, not lake scans

---

*Synthesized from TechCraft's Data Architecture series, parts P6 and P7
([collection](https://www.patreon.com/collection/2451327)). From the posts: per-object versus
table-level consistency, the 73-of-100 partial batch and its retry duplicates, small files
breaking planning and high-cardinality partitioning, schema-on-read moving breakage to readers,
the snapshot and atomic-commit mechanism, optimistic commit conflicts, the four maintenance tasks
and premature cleanup, table ACID not deduplicating, and keeping a serving layer for
high-concurrency BI. This repository's: the commit-marker caveat, streaming commit interval as a
file-count trade, orphan removal corrupting in-flight writes, retention bound by the longest write,
unexpired snapshots and erasure, and the checklist.*

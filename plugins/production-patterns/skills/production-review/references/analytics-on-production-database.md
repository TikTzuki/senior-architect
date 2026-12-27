# Analytics on the Production Database

**Rule: a read can take down a write path.** A report that only `SELECT`s, holds no lock, and
returns the right number can still push checkout past its timeout, because it competes for the
same memory, disk, connections and vacuum horizon as every transaction.

Part of the data-architecture set: **analytics on the production database** (this file) ·
[analytics pipeline correctness](analytics-pipeline-correctness.md) ·
[analytics semantics](analytics-semantics.md) ·
[change data capture](change-data-capture.md) · [raw data landing zone](raw-data-landing-zone.md) ·
[tables on object storage](tables-on-object-storage.md) ·
[federated data access](federated-data-access.md) ·
[data contracts](data-contracts.md) · [stream processing](stream-processing.md) ·
[versioned metrics](versioned-metrics.md) · [data quality checks](data-quality-checks.md) ·
[deletion across copies](deletion-across-copies.md) · [ML training data](ml-training-data.md)

## Contents

- [The anti-pattern](#the-anti-pattern)
- [Why development hides it](#why-development-hides-it)
- [How a read starves the write path](#how-a-read-starves-the-write-path)
- [A replica moves the problem, it does not remove it](#a-replica-moves-the-problem-it-does-not-remove-it)
- [Guardrails that belong in the diff](#guardrails-that-belong-in-the-diff)
- [When to move reports off the transactional schema](#when-to-move-reports-off-the-transactional-schema)
- [Review checklist](#review-checklist)

## The anti-pattern

```
            ┌──────────── app role, app pool ────────────┐
checkout ──►│                                            │
transfer ──►│            PRIMARY (OLTP)                  │
dashboard ─►│  SELECT date_trunc('day', created_at), ... │
 (refresh   │  FROM transactions t JOIN refunds r ...    │
  every 60s)│  WHERE created_at > now() - interval '90d' │
            │  GROUP BY 1 ORDER BY 1                     │
            └────────────────────────────────────────────┘
```

The dashboard connects with the application's credentials, through the application's pool, to
the primary. Nothing bounds how long its query may run, how much memory it may take, or how
many copies of it may be in flight when five people open the page at 11:00.

## Why development hides it

- **Everything fits in memory.** A dev or staging database with a few hundred thousand rows
  serves the 90-day aggregate from cache in milliseconds. The query plan that matters, the one
  that sorts and hashes tens of millions of rows and spills to disk, only exists at
  production volume.
- **No concurrency with the write path.** Load tests exercise checkout; nobody load-tests the
  finance dashboard at the same time, at peak, with three tabs auto-refreshing.
- **The query is correct.** Review checks the SQL's logic, and the logic is fine. The failure
  is in *where* it runs and *with what limits*, which no unit test asserts.
- **The incident has no culprit in the deploy log.** Nothing shipped. The report got slower
  week by week as the table grew, until one peak hour it crossed the line.

## How a read starves the write path

Each of these is a separate failure mode; in a real incident they stack.

**1. Working-set eviction.** OLTP latency depends on the hot pages (current accounts, recent
orders, index upper levels) staying in memory. A report that walks months of history pulls
cold pages through the cache. PostgreSQL protects `shared_buffers` from a plain large
sequential scan with a small ring buffer, but index and bitmap scans over history, and the OS
page cache underneath, are not protected. The symptom is OLTP queries whose plans did not
change suddenly doing physical reads.

**2. Memory spill competing with WAL.** Sorts and hash joins get `work_mem` *per plan node, per
worker*, so one query with four hash nodes and parallel workers can claim many multiples of it.
When that is not enough, intermediate results spill to temp files. Temp I/O shares the disk
with WAL writes, and every commit waits on a WAL flush, so a report's spill shows up as
**commit latency** on unrelated transactions.

**3. Connection hold time.** A report that runs for 40 seconds holds its connection for 40
seconds. If it shares the application pool, a handful of concurrent refreshes empties it and
checkout requests queue for a connection, not for the database. Pool sizing and isolation are
covered in [connection-pools-and-latency](connection-pools-and-latency.md).

**4. Held-back vacuum.** A long-running query keeps its snapshot open, and vacuum cannot remove
row versions that snapshot might still see. On a high-churn table (balances, job queues,
sessions) a 30-minute report means 30 minutes of dead tuples that index scans must step over.
The cost lands after the report finishes, as bloat. See [storage-engines](storage-engines.md).

**5. Retry amplification.** Once the write path's p99 crosses client timeouts, clients retry,
offered load multiplies, and the database stays saturated after the report itself is gone. See
[timeouts-and-retries](timeouts-and-retries.md).

## A replica moves the problem, it does not remove it

Sending reports to a streaming replica isolates CPU, memory and disk from the primary. That is
usually the right first move, and
[replication-and-sharding](replication-and-sharding.md) routes analytics there for that reason.
It introduces its own trade-off, which needs to be chosen deliberately.

The replica is constantly replaying WAL from the primary. When the primary vacuums away row
versions that a long report on the replica is still reading, replay and the query conflict.
PostgreSQL resolves it one of three ways, and you can have at most two of the three outcomes
you want:

| Setting                                                      | Long reports survive | Replica stays fresh | Primary stays lean |
|--------------------------------------------------------------|:--------------------:|:-------------------:|:------------------:|
| Default (`max_standby_streaming_delay` ~30s)                 | no: cancelled with *conflict with recovery* | yes | yes |
| Large or `-1` `max_standby_streaming_delay`                  | yes                  | **no**: replay pauses, lag grows | yes |
| `hot_standby_feedback = on`                                  | mostly (lock conflicts can still cancel) | yes                 | **no**: replica snapshots hold back primary vacuum |

The third row is the trap: it looks free, but it exports failure mode 4 back to the primary.
A report on the "isolated" replica now bloats the primary's hottest tables.

Two more costs that are easy to miss:

- **Shared failover target.** If the reporting replica is also the promotion candidate, then at
  failover you promote a node whose cache is warm with history, not with the OLTP working set,
  and which may be the most lagged replica you have. Keep reporting replicas out of the
  promotion set, or accept that RPO and warm-up time get worse.
- **Same schema, same coupling.** A replica is the transactional schema, byte for byte. Reports
  that join it break on every migration and keep needing OLTP-shaped indexes the write path
  then pays to maintain.

## Guardrails that belong in the diff

Isolation starts with a separate identity for analytical access, so limits can attach to it:

```sql
CREATE ROLE reporting LOGIN CONNECTION LIMIT 8;
ALTER ROLE reporting SET default_transaction_read_only = on;
ALTER ROLE reporting SET statement_timeout = '60s';
ALTER ROLE reporting SET idle_in_transaction_session_timeout = '30s';
ALTER ROLE reporting SET work_mem = '64MB';            -- bounded, not the app default
ALTER ROLE reporting SET application_name = 'bi-dashboards';  -- fallback; tools may override
```

- **Role-level limits beat per-query discipline.** A BI tool, a notebook and an analyst's
  client will not all remember to `SET statement_timeout`; a role setting applies to all of them.
- **`CONNECTION LIMIT` is a bulkhead.** It caps how much of `max_connections` analytics can
  take, independent of which pool or tool connects.
- **`application_name` makes the culprit visible** in `pg_stat_activity` and
  `pg_stat_statements` during an incident, instead of "the app role is slow".
- **Dashboards should cache or materialize**, not recompute a 90-day aggregate on every page
  refresh. A refresh interval shorter than the query's runtime guarantees overlapping copies.
- **On a replica, alert on lag and on conflict cancellations** (`pg_stat_database_conflicts`),
  so whichever trade-off you picked above is observed, not assumed.

## When to move reports off the transactional schema

Guardrails and a replica protect the write path. They do not help when the problem is the
*shape* of the data. Move analytical reads to a store with its own model (a reporting schema
fed by the application or by CDC, or a warehouse) when the evidence says so:

| What the evidence points to       | Typical signal                                                                                   |
|-----------------------------------|--------------------------------------------------------------------------------------------------|
| **The model is wrong**            | The question needs history, or data from several services, that no one transactional schema holds |
| **The coupling is wrong**         | Ordinary feature migrations break dashboards; OLTP tables carry indexes only reports use          |
| **The growth curve is wrong**     | Report runtime tracks table size even after indexing, so every month it is closer to its timeout  |
| **Isolation is not holding**      | Write-path p99 or error rate still moves with report schedules despite role limits and a replica   |

If the numbers must also be signed off by finance or audit, that is a separate requirement:
the new store needs reconciliation against the source, which a query on a replica cannot provide.

Do not move earlier than the evidence. A small internal system aggregating last week's data
hourly, single domain, no audit requirement, is served by a reporting role plus a replica; a
warehouse and its pipeline would add a failure surface with no pain to justify it.

When you do move a report to a new source, run old and new side by side and compare them
before switching: totals per business day, row counts per partition, and a freshness watermark.
"The new query is faster" is not evidence that it is right. What can go wrong in that new path
is the subject of [analytics-pipeline-correctness](analytics-pipeline-correctness.md).

## Review checklist

- [ ] Analytical or dashboard queries do not run on the primary with application credentials
- [ ] Analytics connects as its own role with `statement_timeout`, connection limit, bounded
      `work_mem` and read-only default
- [ ] Analytics does not share the application's connection pool
- [ ] Dashboards cache or materialize results; refresh interval is longer than query runtime
- [ ] A reporting replica's conflict strategy is chosen explicitly; `hot_standby_feedback` is
      not enabled without accounting for primary bloat
- [ ] Replica lag and recovery-conflict cancellations are monitored and alerted
- [ ] The reporting replica is not the failover promotion candidate (or the RPO impact is accepted)
- [ ] Long-running read transactions on high-churn tables are bounded (vacuum horizon)
- [ ] Moving a report to a new store is gated on side-by-side totals, completeness and freshness

---

*Synthesized from TechCraft's Data Architecture series, part P1
([collection](https://www.patreon.com/collection/2451327)). From the post: the incident framing of
a read-only dashboard degrading payment latency, the replica conflict trade-off, escalating
isolation by evidence, the per-role timeout / separate reporting user / connection cap guardrails,
the "not every system needs a warehouse" counter-example, and verifying totals, completeness and
freshness before cutover. This repository's: the ring-buffer, vacuum-horizon, WAL-contention and
failover-target analysis, the role SQL, the evidence table, and the checklist.*

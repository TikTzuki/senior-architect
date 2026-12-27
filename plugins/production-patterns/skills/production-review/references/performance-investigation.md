# Performance Investigation

**Rule: optimize the step that actually holds the response, proven on the affected requests. Judge
the change on the same requests, failures included.** An index that makes a query four times faster
can leave the endpoint exactly as slow. A fix that improves the p99 of successful requests can be
an outage.

Part of the performance set: **performance investigation** (this file) ·
[capacity and saturation](capacity-and-saturation.md) · [load testing](load-testing.md) ·
[query observability](query-observability.md). Related:
[network and latency](network-and-latency.md) for fan-out and tail amplification,
[connection pools and latency](connection-pools-and-latency.md) for what sits between a query and a
response, [timeouts and retries](timeouts-and-retries.md) for deadlines.

## Contents

- [The anti-pattern](#the-anti-pattern)
- [Why development hides it](#why-development-hides-it)
- [Where investigations go wrong](#where-investigations-go-wrong)
- [Judging the change](#judging-the-change)
- [Review checklist](#review-checklist)

## The anti-pattern

```text
PR: add index on invoice_lines(invoice_id)
Why: GET /invoices/{id} is slow (p95 1.4 s) and database CPU is high.
Evidence: EXPLAIN ANALYZE on staging, 70 ms → 15 ms.
Result after deploy: p99 of 200 responses down 18%. Closing the incident.
```

The endpoint calls a tax service and a document service in parallel with the query. Both take
longer than 70 ms, so the query was never what the user waited for. The "p99 of 200 responses"
improved because the next deploy's lower client timeout turned the slowest requests into 504s, and
504s are not in that chart.

## Why development hides it

- **One request at a time.** Locally, there is no pool to wait for, no lock to queue behind, and
  every dependency answers in milliseconds, so the database looks like the only cost.
- **A single trace is all there is.** There is no distribution of requests to compare, no tail, and
  no group of requests that failed.
- **Failures are not part of the picture.** Local runs succeed or crash; they don't time out, get
  rejected by a limiter or come back as a partial result.

## Where investigations go wrong

**1. Speeding up a step that is not on the critical path.** In a sequential request, a step's
possible gain is capped by its share of the total: removing 30 ms from 1,400 ms is about 2%. With
parallel branches, a branch that finishes early has *slack* and gains nothing at all when it gets
faster.

```
auth 30 → { db 70 | tax 140 | docs 110 } → render 25        = 30 + 140 + 25 = 195 ms
db 70 → 15                                                  = 195 ms   (no change)
tax 140 → 80                                                = 30 + 110 + 25 = 165 ms
```

Cutting the tax call by 60 ms gives back 30. Once it drops below 110 ms, the document call is the
new critical path. Draw the dependency graph, including hidden sequential steps (a discount
computed from the database result is a chain, not a branch), before choosing what to optimize. The
database work still matters for load and connection hold time; it does not matter for this
endpoint's latency. See [network and latency](network-and-latency.md).

**2. Reading "repository time" as SQL time.** A timer around `repository.find…()` measures pool
acquisition, the network round trip, execution, fetching rows and building objects. Separate them:
the pool's acquire-time metric, server-side execution from `pg_stat_statements` or the slow log,
and the rest is transfer and hydration. The breakdown is in
[connection pools and latency](connection-pools-and-latency.md#where-the-other-290-ms-went).

**3. Concluding from a sample.** One slow trace, or a pool gauge reading `pending = 0` at the moment
someone looked, says little about the incident. Use time series covering the incident window,
filtered to the affected pool and endpoint, and latency distributions over the affected group of
requests. Count the timed-out and failed requests in that group too.

**4. Reading cumulative counters as if they were the incident.** `pg_stat_statements` accumulates
since its last reset, possibly weeks ago. Take two snapshots that bracket the window and subtract:

```sql
-- snapshot at t1 and t2 into a table, then
SELECT s2.queryid, s2.calls - s1.calls AS calls,
       s2.total_exec_time - s1.total_exec_time AS total_ms,
       (s2.total_exec_time - s1.total_exec_time) / NULLIF(s2.calls - s1.calls, 0) AS mean_ms
FROM   stmt_t2 s2 JOIN stmt_t1 s1 USING (queryid, dbid, userid)
ORDER  BY total_ms DESC;
```

A `queryid` identifies a normalised statement only together with its `dbid` and `userid`. Then
rank according to the goal. Sort by total time to reduce database load: a 3 ms lookup called
80,000 times outweighs a 600 ms report called 90 times. To make one endpoint faster, find the
statements on *its* critical path, whatever their rank.

**5. Measuring only the successes.** The p99 of successful responses improves when the slowest
requests become timeouts, 503s from a limiter, or fallbacks. Account for every request that
arrived in the window:

```
arrived = good (correct and within target) + slow + errors + timeouts + rejected
SLI     = good / arrived
```

If 80,000 arrived and 78,900 were good, the SLI is 98.6% however fast those 78,900 were.

**6. Diagnostics that change the system.** `EXPLAIN ANALYZE` executes the statement. On an `UPDATE`
or `DELETE`, wrap it in `BEGIN … ROLLBACK`, and remember that it still takes locks and load. Timers
not placed in `finally` blocks drop exactly the calls that threw or timed out. Metric labels built
from ids (`product_id`, `user_id`) create a time series per value and can take down the monitoring
system you are relying on.

**7. Describing the workload by request counts.** "90% reads" counts HTTP requests by verb. It says
nothing about what each one costs, so it is a poor basis for choosing a cache or a replica. Units
change at every layer. One order is one business operation, several HTTP attempts when retries
happen, a dozen SQL statements, some rows, many buffer pages and some WAL. A ratio means something
only with its unit, boundary and time window stated. Cost is skewed: an export that is 5% of calls
can be most of the rows read, and checkout can stall on one inventory row while touching almost
nothing. Two kinds of skew need opposite fixes:
- **A hot tenant** scanning large ranges evicts everyone's cache and saturates read I/O. It calls
  for quotas, isolation or moving the work elsewhere.
- **A hot row** that every request updates serialises on its lock. No cache or replica helps; the
  fix has to shorten or restructure the critical section without breaking correctness. See
  [lock contention](lock-contention.md).

Use the peak window, not a 24-hour average, and include the background jobs that never pass the
gateway. Know where PostgreSQL's statistics stop:
- `blks_hit` counts shared-buffer hits, not the OS page cache;
- `rows` counts rows returned or affected, not rows scanned;
- `pg_stat_statements` normalises away literal values such as tenant ids, and evicts rare
  statements beyond `pg_stat_statements.max`, so pair it with traces; see
  [query observability](query-observability.md).

Group hot spots by bounded categories or top-K lists, never per-tenant metric labels. And remember
the fix has a cost: a covering index for the export slows every write and adds WAL that replicas
must replay.

## Judging the change

Compare before and after on the same endpoint, traffic mix and time of day, and give one of three
verdicts:

- **Better:** the tail latency of the affected group dropped, and errors, timeouts and rejections
  did not rise. Results are still correct, and the load did not move to a downstream system or
  another tenant.
- **Worse:** any of those got worse, including "faster, but wrong under concurrency" or "faster,
  but the replica now lags".
- **Inconclusive:** the sample is too small, the traffic mix changed, or telemetry is missing. That
  is a result. It is not a pass.

## Review checklist

- [ ] The dependency graph of the slow request is drawn; the change targets its critical path
- [ ] Repository or client timings are split into pool wait, execution and transfer before blaming SQL
- [ ] Evidence covers the incident window and the affected group, not one trace or snapshot
- [ ] `pg_stat_statements` evidence is a delta between two snapshots, keyed by queryid, dbid and userid
- [ ] Statements are ranked by total time for load and by critical-path membership for latency
- [ ] Before/after includes errors, timeouts, rejections and fallbacks, not only successes
- [ ] `EXPLAIN ANALYZE` on writes runs inside a rolled-back transaction, off peak
- [ ] Timers sit in `finally`; metric labels never carry ids
- [ ] Workload claims state unit, boundary and window, and split cost by operation and tenant
- [ ] A hot row is not "fixed" with a cache or replica; a hot tenant gets isolation or quotas
- [ ] The verdict is better, worse or inconclusive; inconclusive is not merged as a win

---

*Synthesized from TechCraft's Database Optimization series, parts P1, P2 and P4
([collection](https://www.patreon.com/collection/2555584)). From the posts: the slow endpoint
whose time sat in a downstream call, repository time versus SQL time, reading pool gauges over time,
idle-in-transaction and lock waits as evidence, deltas between `pg_stat_statements` snapshots and
queryid scope, ranking by total versus per-call time by goal, timing in try-finally and avoiding id
metric labels, `EXPLAIN ANALYZE` executing writes, counting every request rather than successes,
GO / NO-GO / INCONCLUSIVE, critical path and slack in parallel fan-out with critical-path
migration, and hidden sequential dependencies (P1, P2), and the misleading read/write ratio, units
at each measurement boundary, a small share of calls consuming most rows, hot tenant versus hot row,
the peak window and background jobs, the blind spots of PostgreSQL statistics, bounded hot-spot
monitoring, and the write and WAL cost of a read fix (P4). The P4 post's statistics queries and
workload record are code blocks or images that were not read. This repository's: the invoice example and its
numbers, the delta query, the arrival accounting formula as written here, and the checklist.*

# Query Observability

**Rule: know what each signal can prove before you act on it.** A point-in-time snapshot, a
cumulative counter and a sampled trace answer different questions. Telemetry is least complete in
exactly the window you are investigating. Measure that gap, and label a conclusion by the evidence
behind it.

Part of the performance set: [performance investigation](performance-investigation.md) ·
[capacity and saturation](capacity-and-saturation.md) · [load testing](load-testing.md) ·
**query observability** (this file). Related: [lock contention](lock-contention.md#diagnosing),
[connection pools and latency](connection-pools-and-latency.md).

## Contents

- [The anti-pattern](#the-anti-pattern)
- [Why development hides it](#why-development-hides-it)
- [Three kinds of signal](#three-kinds-of-signal)
- [Failure modes](#failure-modes)
- [Evidence each change needs](#evidence-each-change-needs)
- [Review checklist](#review-checklist)

## The anti-pattern

```text
Post-incident note, GET /statements/export slow after Tuesday's release:
  1. top 20 statements by total_exec_time unchanged   → "not a query problem"
  2. pg_stat_activity at 14:05 shows nobody waiting   → "no lock contention"
  3. traces for the window show p99 of 900 ms         → "within SLO, resolved"
```

Each line misreads its kind of signal:
1. The export statement runs about 40 times a day, so it can never reach a top-20 list ranked by
   total time, however slow it gets.
2. One snapshot shows that nobody was waiting at 14:05. It says nothing about 14:04.
3. The tail sampler shed spans when the collector filled during the spike, so the slowest exports
   are missing from that p99.

All three conclusions were drawn from real data, and all three are unsupported.

## Why development hides it

- **Every request is traced.** Sampling and collector limits only bite under production volume.
- **Stats are fresh.** Locally, nobody has reset or evicted `pg_stat_statements` mid-window.
- **One plan per statement.** Small test data gives every parameter the same plan, so a query id
  looks like one behaviour.

## Three kinds of signal

| Kind | Examples | Proves | Cannot prove |
|---|---|---|---|
| Snapshot | `pg_stat_activity`, `pg_blocking_pids()`, a pool `pending` gauge | who waits on whom *now* | how long anyone waited, or what happened between samples |
| Cumulative counter | `pg_stat_statements`, `pg_stat_database` | totals between two readings | percentiles, per-request cost, lock-wait history |
| Sampled event | traces, slow-query log, lock-wait log | the path of the requests that were kept | that they represent the ones that were dropped |

A row with `wait_event_type = 'Lock'` shows a backend waiting at that instant. Its `query_start` is
when the statement started, not when the wait did. Measuring the actual wait needs something built
for it:
- `log_lock_waits`, which logs a wait once it exceeds `deadlock_timeout` and logs the total when the
  lock is finally granted;
- a wait-event sampler such as the `pg_wait_sampling` extension, which estimates aggregate wait share
  rather than per-request time.

Join signals only within the same time window, the same target database and the same group of
requests. A replica's graph does not explain the primary's write latency. A pool gauge read at one
instant does not belong to the same requests as a 15-minute p99.

## Failure modes

**1. Losing evidence where the incident is.** Head sampling decides before a request is slow. Tail
sampling buffers spans in the collector and drops them when the collector fills, which happens
during the incident. Take a day with 2,000,000 requests and 1,600 missing traces. The day looks
99.92% covered. If all 1,600 fall in a 40,000-request incident window, that window is 4% blind, and
the missing requests are probably the slowest. Count requests at an independent layer, such as
gateway access logs, and compute coverage per window. Watch the collector's refused records,
exporter queue failures and send errors. Mark a window with too large a gap as degraded rather than
quietly averaging over it. Coverage is how much arrived; whether the sample represents the
population is a separate question.

**2. Ranking by total time and calling it the SLA problem.** `total_exec_time` sums across sessions;
ten sessions running for a minute add up to ten minutes. `mean_exec_time` is a mean, not a
percentile. Two different lists come out of it:
- A 3 ms lookup run 5,000,000 times a day is 15,000 s of database time. Tuning it lowers load.
- A 1.5 s statement run 30 times a day is 45 s and never appears in the top 20. If it sits on a path
  that must finish in a second, it is the SLA breach.

**3. Subtracting snapshots across a reset or eviction.** Deltas from two readings are valid only if
nothing reset in between. Read `pg_stat_statements_info` at both ends. A changed `stats_reset` means
the counters restarted. A rising `dealloc` means entries were evicted because there were more
distinct statements than `pg_stat_statements.max`. Either way, the subtraction is unreliable, and
rare statements may be missing entirely.

**4. Assuming one query id means one behaviour.** Normalisation strips literal values such as
tenant or account ids, so a statement's row mixes small and huge parameter sets. Those can have
different plans and different reasons for being slow. Trace three identities:
- the business operation, with its route and outcome;
- a deterministic application fingerprint of the statement;
- the engine's id.

In PostgreSQL 14 and later, a `pg_stat_statements` row is keyed by `userid`, `dbid`, `queryid` and
`toplevel`, and `queryid` may change across major versions. Treat a fingerprint-to-`queryid` mapping
as a candidate until the same execution is seen on both sides in the same window.

**5. Reading buffer counters as disk.** `shared_blks_hit` counts pages found in PostgreSQL's shared
buffers. `shared_blks_read` counts pages requested from the OS, which may come from its page cache
without touching disk. Claims about disk need OS-level I/O metrics.

**6. Collecting what you cannot keep.** Raw SQL parameters carry personal data, and ids in metric
labels multiply series. Keep outcomes for every request, keep pool and database aggregates with few
labels, and give traces a budget. Turn plan capture and parameter logging on narrowly, for a set
time, with security approval.

## Evidence each change needs

Decide what a fix needs to be justified, then check whether the evidence you have is that kind:

| Proposed change | Needs | Not enough |
|---|---|---|
| Add or change an index | a plan for the affected parameter group showing scan work dominates its time | a slow-log line; a top-by-total ranking |
| Enlarge the pool | acquire wait dominating, with database CPU, I/O and lock headroom | `pending > 0` at one instant |
| Throttle or reshape a job | blocker chains that recur across samples, plus measured wait durations | one snapshot naming a blocker |
| Declare it resolved | the SLO met over all requests in the window, with coverage measured | a p99 over sampled successes |

Write the conclusion with its grade: measured per request, counted in aggregate, seen in a
snapshot, or inferred. List what is still unknown, including the uncovered part of the window. When
nothing in the "Needs" column is met, the verdict is inconclusive, and the next step is better
evidence, not a change. A fix that throttles one workload to save another also needs the throttled
workload's own deadline checked.

## Review checklist

- [ ] Every signal used is labelled snapshot, cumulative counter or sampled event, and read as such
- [ ] Lock-wait durations come from a wait log or sampler, not a single `pg_stat_activity` row
- [ ] Telemetry coverage is computed per window against an independent request count
- [ ] Collector drops and refusals are monitored; gappy windows are marked degraded
- [ ] Top-by-total and SLA-breaching statements are reviewed as separate lists
- [ ] `pg_stat_statements` deltas check `stats_reset` and `dealloc` at both ends
- [ ] Business operation, fingerprint and engine id are linked; unverified links stay candidates
- [ ] Buffer reads are not presented as disk reads without OS I/O evidence
- [ ] Raw parameters are off by default; metric labels carry no ids
- [ ] Each proposed change cites the kind of evidence that change needs

---

*Synthesized from TechCraft's Database Optimization series, parts P6 and P7
([collection](https://www.patreon.com/collection/2555584)). From the posts: green infrastructure
metrics during a slow checkout; measurement boundaries and double counting; a table of evidence
sources and their limits; snapshot semantics of `pg_stat_activity`; business operation, fingerprint
and `queryid` identities and the `pg_stat_statements` key; total versus mean versus SLA impact;
`pg_stat_statements_info` reset and dealloc; buffer counters versus disk; head and tail sampling
losing incident traces; a whole-day gap hiding an incident-window gap; collection policy for
sensitive and high-cardinality data; and separating observed facts from hypotheses (P6). An independent
gateway ledger to count requests missing from sampled traces, and parameter groups of one statement
with different plans (P7). The posts' SQL, trace diagrams and evidence records are images or code
blocks that were not read. This repository's: the export example and all figures, the three-kinds
table, `log_lock_waits` and wait sampling as ways to measure lock-wait time, the evidence-per-change
table, and the checklist.*

# Load Testing

**Rule: a benchmark is a controlled comparison, and the candidate must do the same work as the
baseline.** That means the same offered load, the same mix, data of the same shape and the same
guarantees. Score every scheduled request, not just those that were sent and succeeded.

Part of the performance set: [performance investigation](performance-investigation.md) ·
[capacity and saturation](capacity-and-saturation.md) · **load testing** (this file) ·
[query observability](query-observability.md)

## Contents

- [The anti-pattern](#the-anti-pattern)
- [Why development hides it](#why-development-hides-it)
- [The generator is part of the experiment](#the-generator-is-part-of-the-experiment)
- [Score over what was scheduled](#score-over-what-was-scheduled)
- [Faster by doing less](#faster-by-doing-less)
- [Same data, same state](#same-data-same-state)
- [Review checklist](#review-checklist)

## The anti-pattern

```text
Benchmark: POST /transfers, 120 s at 200 req/s, baseline vs candidate
p95 (2xx):   610 ms → 240 ms
Verdict:     ship it
```

The run's own ledger:

```
                       baseline   candidate
scheduled                24,000      24,000
actually sent            24,000      21,100   ← generator out of free virtual users
correct, under 500 ms    22,560      20,400
score (over scheduled)    94.0%       85.0%
```

The candidate stalled less often but harder. A few multi-second stalls each pinned a virtual user in
the generator's fixed pool until it timed out. When the pool ran dry, the generator skipped schedule
slots. Those 2,900 skips fell in the seconds when the server was slowest, so the worst period was the
least sampled, and the p95 of what remained improved. The candidate made fewer good transfers. The honest verdict is inconclusive.

## Why development hides it

- **The generator is trusted.** Its CPU, sockets and virtual-user headroom go unmonitored, so its
  failures look like the server's successes.
- **Synthetic data is uniform.** Rows spread evenly across tenants plan, cache and lock nothing like
  production, where a few tenants and keys dominate.
- **One run each, back to back.** The second run inherits the first one's warm cache.

## The generator is part of the experiment

**Closed loops hide overload.** A client that waits for each response before sending the next stops
sending while the server stalls. The requests it would have sent during a 2 s stall never exist, so
their queueing is never recorded. This is coordinated omission. Generate open-arrival load on a
schedule (k6's `constant-arrival-rate`, for example) and record two intervals per request:
- from the scheduled time to completion;
- from the actual send to completion.

The gap between the two is the generator's own lag.

**An open generator can still fall behind.** It falls behind when its virtual users, CPU or
connections run out. Treat k6's `dropped_iterations` as a failed run, not a footnote. pgbench with
`-R` measures latency from each transaction's scheduled start. With `-R` and `-L` together, it skips
transactions that are already later than the limit and reports them separately. Read that count.

**Watch both sides in the same window.** Watch the generator's resources, scheduling lag and drops.
Watch the system under test: application threads, pool, database sessions, locks, WAL rate and bloat.
A falling request rate can come from either side.

## Score over what was scheduled

Keep a funnel per run:

```
scheduled → sent → finished (any outcome) → correct → correct and on time
```

The score is correct-and-on-time divided by scheduled. A percentile over 2xx responses rewards a
system or a generator that drops the hard cases.

Pick the layer that matches the claim:
- `pg_stat_statements` sees statement time in the database;
- pgbench sees database transactions;
- k6 sees HTTP from the client.

None of them shows a business operation completing correctly, so check that separately. Take database
statistics as the difference between snapshots at the start and end of the run, and confirm nothing
reset them in between; see [query observability](query-observability.md).

## Faster by doing less

Most fake wins come from one of three shortcuts:
- **Less work:** fewer requests sent, or a mix shifted towards cheap ones (small baskets, small
  tenants).
- **Unfinished work:** a `202 Accepted` counted as done while the write sits in a queue, or a fast run
  that leaves WAL, replica lag, dead tuples or a backlog to pay off after the window.
- **Weaker guarantees:** a uniqueness constraint, a balance check or an idempotency guard removed or
  relaxed.

Write the target down before running so none of these can pass:

```
load:        200 scheduled transfers/s, 120 s, open arrival
mix:         production distribution of amounts, accounts and tenants
pass:        ≥ 99.5% of scheduled requests correct within 500 ms
invariants:  ledger balances; no transfer applied twice
after:       replica lag and backlog back to baseline within 5 min
```

## Same data, same state

| Differs between runs | Distorts |
|---|---|
| Skew: hot tenants, hot keys, contention rate | lock waits, cache residency |
| Planner statistics: selectivity, distinct counts | plan choice |
| Physical state: bloat, dead tuples, index layout | pages read per row |
| Size distribution: payload, items per request, row width | serialization, I/O |
| Operation mix: reads, writes, exports, background jobs | which resource saturates |
| Age profile: hot versus archived data, partitioning | working-set size |

**Cache state is part of the setup.** A cold baseline after a restart followed by a warm candidate
measures the cache, not the code. For steady-state questions, warm both the same way. For recovery
questions, start both cold. Alternate run order and repeat enough to see the spread between runs
before calling a difference real.

## Review checklist

- [ ] Load is open-arrival on a schedule; dropped or skipped requests fail the run
- [ ] Latency is recorded from the scheduled time as well as the send time
- [ ] The generator's resources and lag are monitored next to the system under test
- [ ] Results show the scheduled → sent → finished → correct → on-time funnel
- [ ] The score is correct-and-on-time over scheduled, not a percentile of 2xx
- [ ] A written target covers load, mix, pass criterion, invariants and recovery
- [ ] Skew, statistics, physical state, sizes, mix and data age match between runs
- [ ] Cache state is controlled; run order alternates; runs are repeated
- [ ] Post-run debt (WAL, replica lag, backlog, dead tuples) is measured until it settles

---

*Synthesized from TechCraft's Database Optimization series, parts P3 and P5
([collection](https://www.patreon.com/collection/2555584)). From the posts: a p99 improvement
produced by requests the generator never sent; scheduled slots versus started attempts versus on-time
business completions; a written benchmark contract and the kinds of fake win it blocks; closed versus
open loop; k6 `dropped_iterations` and pgbench `-R`/`-L` semantics; coordinated omission and timing
from the scheduled start; keeping data shape equal between runs; cold versus warm cache; which layer
each tool measures; snapshot deltas; and watching the generator and the system together. The posts'
diagrams, SQL and decision records are images or code blocks that were not read. This repository's:
the transfer example and its figures, the feedback from server stalls to generator skips that
under-samples the worst period, the grouping of fake
wins, the target block, the distortion table, run-order alternation, and the checklist.*

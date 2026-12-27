# Capacity and Saturation

**Rule: capacity is set by how long each request occupies the scarcest resource, not by how fast it
responds when idle.** Near that limit, waiting grows without bound while completions stay flat. State
capacity as goodput at a given offered load, and find where it stops rising before traffic does.

Part of the performance set: [performance investigation](performance-investigation.md) ·
**capacity and saturation** (this file) · [load testing](load-testing.md) ·
[query observability](query-observability.md). Related:
[server concurrency model](server-concurrency-model.md) for bounded queues,
[rate limiting](rate-limiting.md#rate-limiting-is-not-load-shedding) for load shedding,
[connection pools and latency](connection-pools-and-latency.md#bigger-pools-make-it-worse).

## Contents

- [The anti-pattern](#the-anti-pattern)
- [Why development hides it](#why-development-hides-it)
- [Work and waiting](#work-and-waiting)
- [What sets the ceiling](#what-sets-the-ceiling)
- [The waiting curve](#the-waiting-curve)
- [Counting what got through](#counting-what-got-through)
- [Finding the knee](#finding-the-knee)
- [After the peak](#after-the-peak)
- [Review checklist](#review-checklist)

## The anti-pattern

```text
PR: call the three rate providers in GET /quote in parallel instead of in sequence
Latency: 400 ms → 160 ms at baseline.
Capacity note: "2.5× faster, so the same cluster takes 2.5× the traffic."
```

The time removed was spent waiting on remote providers, which costs this system nothing. Each quote
still runs 25 ms of pricing SQL on a database that is already at 70% CPU at peak. At 2.5× the
traffic, that database would need 175% CPU. The ceiling has not moved.

## Why development hides it

- **Nothing competes.** A single client never queues behind a lock, a pool slot or a core, so all of
  its response time looks like work.
- **Generators back off with the server.** A fixed set of virtual users that wait for each reply
  sends less as the system slows, so overload never builds; see [load testing](load-testing.md).
- **Short runs end before the backlog does.** Nobody measures how long the queues take to drain.

## Work and waiting

Response time is the time spent working on the resource that runs out plus the time spent waiting
for a turn. In a typical service stack, a request can wait in several places:
- the proxy's accept queue;
- the application executor;
- the connection pool;
- database locks and I/O;
- downstream calls.

Around a pool, keep three intervals apart:
- **executor wait:** queued for a thread, before `getConnection()` is ever called;
- **acquire wait:** from asking for a connection to getting one or timing out;
- **hold:** from getting the connection to returning it, which includes SQL, driver time and anything
  else the code does meanwhile.

A request that spends 1.1 s in the executor, 600 ms acquiring and 35 ms holding is not fixed by a
faster query. PostgreSQL sees none of the first two intervals, because they happen before the request
reaches it. Moving the bottleneck's queue elsewhere, for example by adding application threads when
the database is the limit, does not remove it; the wait moves into the pool and the lock table.

## What sets the ceiling

**The occupancy time on the bottleneck sets the ceiling.** Removing a network wait improves latency
but not capacity. Halving the time a hot lock is held can double capacity while hardly moving idle
latency. Ask how long each request holds the resource that runs out first.

**Little's law turns occupancy into a rate.** In a steady state, work in flight = completion rate ×
mean time in the system. For a pool, the most borrows it can sustain per second is slots divided by
mean hold time:

| Slots | Mean hold | Borrow ceiling | Against 400 borrows/s |
|---:|---:|---:|---|
| 48 | 160 ms | 300/s | queue grows without limit |
| 96 | 160 ms | 600/s | fits, but doubles database connections |
| 48 | 60 ms | 800/s | fits on the same connections |

Shortening hold time is usually the cheaper fix; see
[connection pools and latency](connection-pools-and-latency.md). A longer acquire timeout adds no
capacity; it only keeps threads waiting longer and fills the queues above the pool sooner.

The law also checks dashboards: 800 completions/s at a mean of 250 ms means about 200 in flight, so a
gauge showing 12 measures another boundary or drops failures. It holds only when:
- the rate and time count the same unit, such as borrows with hold time or attempts with attempt time;
- they share one boundary;
- the system is steady, with no backlog growing.

Use the mean. "Requests/s × p99 latency = pool size" is wrong twice: p99 is not a mean, and a request
holds a connection for only part of its life.

## The waiting curve

For one queue with variable service time, mean time in the system is roughly service time ÷
(1 − utilization). With 20 ms of work per request (a ceiling of 50/s):

| Arrivals/s | Utilization | Mean time in system |
|---:|---:|---:|
| 30 | 60% | 50 ms |
| 37.5 | 75% | 80 ms |
| 42.5 | 85% | 133 ms |
| 47.5 | 95% | 400 ms |
| 49 | 98% | 1,000 ms |

The work stays at 20 ms; the rest is queueing. Plan peak utilization of the bottleneck well short of
saturation, because the last few percent cost the most.

## Counting what got through

"RPS" hides four rates:
- **offered:** what clients tried to send;
- **admitted:** what the system accepted, including work still queued;
- **completed:** what finished in the window;
- **goodput:** what finished correctly, once, within the target.

An endpoint offered 600/s that completes 380/s well, rejects 140/s and times out 80/s does not handle
600 RPS. Count HTTP attempts and business intents apart, and give each command an id the server
deduplicates on. Then a timeout can be resolved by looking the command up, not by resubmitting.
Without that, 150 new orders a second can become 400 attempts a second as clients retry timeouts,
each retry adding load to the bottleneck that caused it. See
[timeouts and retries](timeouts-and-retries.md) and
[payment state and idempotency](payment-state-and-idempotency.md).

## Finding the knee

Step offered load with an open-arrival generator for 90 s per step and keep every outcome:

| Offered/s | Offered | Completed | Rejected + timed out | Completed/s | p99, completed |
|---:|---:|---:|---:|---:|---:|
| 150 | 13,500 | 13,480 | 20 | 149.8 | 110 ms |
| 250 | 22,500 | 22,410 | 90 | 249.0 | 140 ms |
| 350 | 31,500 | 29,000 | 2,500 | 322.2 | 410 ms |
| 450 | 40,500 | 29,500 | 11,000 | 327.8 | 1,900 ms |

Completions flatten near 325/s, and the knee lies between 250 and 350 offered. Past it, extra load
turns into rejections, timeouts and queueing. The p99 of completed requests understates the damage
because it leaves the failures out. The safe operating point is the highest load that meets the SLO
over all offered requests, and it sits below the knee. The table shows that something saturates.
Naming which resource needs the executor, pool, lock and I/O evidence described in
[performance investigation](performance-investigation.md).

## After the peak

A backlog of 6,000 with 150/s still arriving and 350/s of capacity drains in 30 s on paper. In
practice, lock queues release gradually, caches are cold and earlier retries keep landing, so
recovery takes several times longer. Measure it in every overload test. Shed load early with a
bounded queue rather than queueing past the point where callers have given up, and count shed
requests in the SLO's denominator.

## Review checklist

- [ ] Capacity claims name the bottleneck resource and how long each request holds it
- [ ] Executor wait, acquire wait and hold time are measured separately
- [ ] The pool's ceiling (slots ÷ mean hold time) covers the peak borrow rate; no size from rate × p99
- [ ] Little's law inputs share a unit and a boundary, in a steady state
- [ ] Peak utilization of the bottleneck leaves headroom below saturation
- [ ] Throughput is reported as offered, completed and goodput, with rejections and timeouts
- [ ] Commands carry a dedupe id; a timeout leads to a lookup, not a resubmit
- [ ] The safe load is the highest that meets the SLO over all offered requests
- [ ] Overload tests measure recovery after load drops

---

*Synthesized from TechCraft's Database Optimization series, parts P3 and P8
([collection](https://www.patreon.com/collection/2555584)). From the posts: a large latency gain
with an unchanged ceiling; time on the bottleneck versus waiting; offered, admitted and completed
rates and goodput; attempt versus command identifiers; where queues sit in an application stack;
Little's law with mean time and its conditions; the single-queue waiting curve; the saturation knee
in a stepped test; PostgreSQL not seeing pool waits; retry amplification; and slow recovery (P3).
Executor wait, acquire wait and hold time, the pool ceiling as slots over hold time, and a longer
acquire timeout adding no capacity (P8). The posts' formulas, diagrams, SQL and decision records
are images or code blocks that were not read. This repository's: the quote example, every figure
and table here, the arrangement, and the checklist.*

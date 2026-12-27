# Connection Pools

**Rule: a database does not scale with connection count.** Size the pool from what the database can
run in parallel, not from request concurrency, and hold a connection only for database work.

Part of the storage set: [storage engines](storage-engines.md) ·
[indexes & query plans](indexes-and-query-plans.md) · [replication & sharding](replication-and-sharding.md) · [replica placement & quorums](replica-placement-and-quorums.md) ·
[session consistency](session-consistency.md) · **connection pools** (this file) ·
[query round trips](query-round-trips.md)

## Contents

- [The anti-pattern](#the-anti-pattern)
- [Why development hides it](#why-development-hides-it)
- [Connections are not free](#connections-are-not-free)
- [Bigger pools make it worse](#bigger-pools-make-it-worse)
- [Sizing a pool](#sizing-a-pool)
- [Pool exhaustion is a cascade](#pool-exhaustion-is-a-cascade)
- [Review checklist](#review-checklist)

## The anti-pattern

```python
# "Traffic doubled, so double the pool."
POOL_SIZE = 500          # across 20 app instances = 10,000 connections
```

A database runs a few dozen queries usefully at once. The other connections do not add throughput;
they move the queue from the pool into the database, where it costs memory and contention.

## Why development hides it

One user means one connection and no queue. The pool is never saturated, so its size is irrelevant
and any number works.

## Connections are not free

The thread-side view of the same constraint is in
[server-concurrency-model](server-concurrency-model.md): a pooled thread blocked on I/O and a pooled
connection held open are the same resource-exhaustion shape.

A database connection is not a cheap handle. In PostgreSQL it is an OS **process**; in MySQL a
thread. Each carries several megabytes of private memory, and every one participates in internal
bookkeeping — lock tables, snapshot visibility, and scheduling.

> A database does not scale with the number of connections.

Past a modest count, throughput *falls* as connections rise: the same CPUs now context-switch
between far more workers, contend on internal latches, and thrash cache. The database spends its
time coordinating instead of executing.

This is why a **pool** exists — borrow and return a small set of long-lived connections rather than
creating and destroying them. Connection setup (TCP, TLS, auth, session state) costs milliseconds,
which is significant when the query costs one.

## Bigger pools make it worse

The counterintuitive result that matters most in review: **for a CPU-bound database, a smaller pool
is usually faster.**

With 8 cores, 8 concurrent queries use the machine fully. 500 concurrent queries do not run 60×
faster — they run the same total work with 60× the context switching, lock contention and memory
pressure, and every individual query gets slower. Throughput plateaus, then declines, while latency
climbs across the board.

Queueing in the pool is not the enemy. **A short queue in front of a healthy database beats a long
queue inside a sick one**, because a saturated database slows every query, including the ones that
were already running.

## Sizing a pool

Start from the database's capacity, not the app's concurrency:

```
pool_size  ≈  (core_count × 2) + effective_spindle_count
```

For a typical 8-core server on SSD, that lands near 16–20 — far below what most teams configure.
Then remember pools are **per instance**: 20 app instances × 20 connections = 400 connections at the
database, which must fit under `max_connections` with headroom for admin sessions and replication.

- **Use a connection proxy** (PgBouncer, ProxySQL, RDS Proxy) when many instances or serverless
  functions must share a small server-side pool. Transaction-mode pooling multiplexes far more
  clients onto few connections — with the caveat that session state, prepared statements and
  advisory locks behave differently.
- **Separate pools by workload.** Give reports and background jobs their own small pool so a slow
  analytical query cannot starve request traffic — see
  [circuit-breakers-and-bulkheads](circuit-breakers-and-bulkheads.md).
- **Set an acquisition timeout.** Failing fast when the pool is exhausted is better than every
  request hanging. Raising it adds no capacity; see
  [capacity and saturation](capacity-and-saturation.md#what-sets-the-ceiling).
- **Budget for the worst moment.** Size for pods at the autoscaler's maximum plus deploy surge, not
  today's count. Of 120 slots, say 40 go to jobs, other services and admin, leaving 80. Four pods at
  16 use 64. Six pods at the autoscaler's limit need 96, and two surge pods during a deploy at that
  scale make 128.

## Pool exhaustion is a cascade

The failure is never contained to the slow thing:

```
one slow query (or a lock wait, or a transaction holding a connection across an HTTP call)
      ↓ connections held longer than usual
pool exhausted
      ↓ every request waits to acquire, including trivial ones
health check can't get a connection  →  instance marked unhealthy  →  removed
      ↓ its traffic shifts to remaining instances
their pools exhaust  →  full outage from one slow query
```

Two consequences for review. First, **never hold a pooled connection across a network call** — this
is the same rule as [lock-contention](lock-contention.md), and pool exhaustion is how it usually
manifests. Second, **health checks should not depend on the same pool as request traffic**, or a
saturated pool takes down healthy instances.

Tell a **leak** (a connection never returned, so the slot is gone until restart) from a **long hold**
(returned, but kept across slow non-database work such as an HTTP call inside a transactional
method). Leak detection only logs a stack trace when a hold passes its threshold. It does not reclaim
the connection or cancel anything. The pool's acquire timer usually records only successful
acquisitions, so its percentiles improve as the slowest waits turn into timeouts. Read it together
with the timeout counter.

Why a fast query can still make a slow endpoint is in [query round trips](query-round-trips.md).

## Review checklist

- [ ] Pool size is derived from database cores, not from request concurrency
- [ ] Total connections across all instances fit under `max_connections` with headroom
- [ ] A connection proxy is used where many instances or serverless functions connect
- [ ] Background jobs and reports use a separate pool from request traffic
- [ ] Connection acquisition has a timeout; exhaustion fails fast rather than hanging
- [ ] The connection budget holds at autoscaler maximum plus deploy surge, jobs and admin slots
- [ ] Acquire-time percentiles are read alongside the acquire-timeout count
- [ ] Health checks do not consume the request pool
- [ ] No pooled connection is held across an HTTP call, queue publish, or sleep

---

*Synthesized from TechCraft's Database Internals parts P18–P20
([collection](https://www.patreon.com/collection/2115129)), Backend Internals part P5, and
Database Optimization part P8 ([collection](https://www.patreon.com/collection/2555584)) for the
autoscale and deploy-surge connection budget, leak versus long hold, leak detection only logging,
and success-only acquire timing (its code samples are images that were not read). The "a database does not scale with
connections" framing and the smaller-pool-is-faster result are TechCraft's; the review structure
and checklist are this repository's. Round-trip latency moved to
[query round trips](query-round-trips.md).*

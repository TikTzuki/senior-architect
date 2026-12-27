# Federated Data Access

**Rule: a unified query layer unifies syntax, not capacity.** Every live federated query still lands
on each source's connections, rate limits, latency and failures. And a source that did not answer
must never be read as a source that said "no".

Part of the data-architecture set: [analytics on the production database](analytics-on-production-database.md) ·
[analytics pipeline correctness](analytics-pipeline-correctness.md) ·
[analytics semantics](analytics-semantics.md) ·
[change data capture](change-data-capture.md) · [raw data landing zone](raw-data-landing-zone.md) ·
[tables on object storage](tables-on-object-storage.md) · **federated data access** (this file) ·
[data contracts](data-contracts.md) · [stream processing](stream-processing.md) ·
[versioned metrics](versioned-metrics.md) · [data quality checks](data-quality-checks.md) ·
[deletion across copies](deletion-across-copies.md) · [ML training data](ml-training-data.md)

## Contents

- [The anti-pattern](#the-anti-pattern)
- [Why development hides it](#why-development-hides-it)
- [How live federation fails](#how-live-federation-fails)
- [Choose placement per source](#choose-placement-per-source)
- [Make absence explicit](#make-absence-explicit)
- [Review checklist](#review-checklist)

## The anti-pattern

```sql
-- one federated query per screen load, joining four live systems
SELECT c.customer_id, k.kyc_status, p.segment, t.spend_90d,
       COALESCE(s.is_listed, false) AS sanctioned          -- the bug is here
FROM   core.customers c
JOIN   core.kyc k            ON k.customer_id = c.customer_id   -- OLTP primary
JOIN   crm.profiles p        ON p.customer_id = c.customer_id   -- SaaS API connector
JOIN   lake.payments_90d t   ON t.customer_id = c.customer_id   -- lakehouse scan
LEFT JOIN screening.api s    ON s.customer_id = c.customer_id   -- partner API, 50 req/s
WHERE  c.customer_id IN (:candidates);
```

It reads like one database. It is four systems with four capacity limits, four failure modes, and
one `COALESCE` that converts "the screening service timed out" into "this customer is clear".

## Why development hides it

- **One user, a handful of rows.** Fan-out is invisible at one screen load per minute.
- **Sources are local or mocked**, with no connection caps, rate limits or quotas.
- **Every source is up.** Nothing exercises the path where one of four answers is missing.
- **The query layer hides the plan.** Whether a filter ran at the source or after pulling the table
  across the network is not visible unless someone reads the federated plan.

## How live federation fails

**1. Fan-out multiplies load onto every source.** Load on a source is roughly
*concurrent users × entities per view × refresh rate*. Two hundred analysts each refreshing a view
of 25 candidates once a second is 5,000 lookups per second, against a partner limited to 50 and a
core database that grants analytics 30 connections. The query layer does not create capacity; it
only makes it easy to spend someone else's.

**2. Pushdown is not guaranteed.** A federated engine pushes filters and aggregations to a source
only when that source's connector supports them. Where it cannot, it pulls the whole table, or
whole API pages, across the network and filters locally. A query that is cheap against one source
can be a full extract against another. Read the federated plan for every source, not just the
result.

**3. Latency is the slowest source, every time.** The query returns when the last source answers,
so its latency is the worst of the sources, and its p99 is worse than any single source's p99.
See [network-and-latency](network-and-latency.md).

**4. A missing answer becomes a default.** A distributed SQL engine such as Trino usually fails
the whole query when a connector errors; that is the safe case. Silent absence comes from the
layers around it: a connector or wrapper over an HTTP API that maps a timeout or a 404 to an empty
result, a partial-results setting, a cached view that quietly served nothing, or an application
that fans out calls itself and merges whatever came back in time. The `LEFT JOIN` then yields
`NULL`s that look exactly like "no record exists", and a `COALESCE(flag, false)` or a "treat missing
as zero" turns the outage into a decision: not sanctioned, no outstanding debt, KYC fine. Test what
each source path returns when the source is down. This is the data form of failing open; see
[designing-for-failure](designing-for-failure.md).

**5. Retries hit a source while it is recovering.** Every federated query that failed is retried by
users and schedulers at once, the moment the source comes back. Without a breaker and a bounded
catch-up rate, recovery becomes the next outage; see
[circuit-breakers-and-bulkheads](circuit-breakers-and-bulkheads.md).

**6. Automation driven by metadata has a wide blast radius.** Catalogs that act on metadata (grant
or revoke access by classification, route pipelines, mark data certified) turn one stale tag or
wrong lineage edge into an organization-wide effect. Metadata that drives automation is production
data: changes to it need review, staged rollout and an audit trail like code.

## Choose placement per source

"Virtualize everything" and "copy everything" are both wrong as policies. Decide for each source,
from four facts about it:

- **Its capacity:** connections, request rate, quota, and what else depends on it
- **The freshness the consumer actually needs**, stated in minutes, not "real time"
- **The volume and change rate** of what the view reads
- **The failure semantics the decision requires** when this source is unavailable

From those, typical choices are:

| Source situation                                                  | Placement                                               |
|-------------------------------------------------------------------|---------------------------------------------------------|
| Large history, heavy joins, minutes of lag acceptable             | Materialize into a serving table, refreshed incrementally |
| Small, slow-changing, behind a strict API limit                   | Replicate on a schedule or via CDC; never call per view |
| Point lookups that must be fresh, from a source with headroom     | Live call with a short timeout and a last-known-good cache with a TTL |
| A check whose absence must block a decision                       | Cache results under an explicit validity policy; missing or expired means "unknown" |

## Make absence explicit

The fix for failure mode 4 is in the data model, not the query:

- **Three states, not two.** A check returns `yes`, `no` or `unknown`. `unknown` is never coalesced
  into `no`, and the type should make that impossible to do by accident.
- **Every response says how it was assembled.** For each source: whether it answered live, from
  cache or not at all, and the as-of time of the data used.

```json
{ "decision": "REVIEW_REQUIRED",
  "sources": {
    "kyc":       { "status": "live",    "as_of": "2026-12-27T09:14:02Z" },
    "screening": { "status": "missing", "reason": "timeout" },
    "spend_90d": { "status": "materialized", "as_of": "2026-12-27T09:05:00Z" } } }
```

- **The decision maps missing inputs explicitly.** A missing enhancing source can degrade to a
  warning. A missing gating source sends the case to manual review or blocks it. Write that
  mapping down per source; do not let the query engine's default decide it.

## Review checklist

- [ ] Each federated source has a stated capacity budget, and peak fan-out fits within it
- [ ] The federated plan was checked per source for pushdown; no silent full extracts
- [ ] Strictly rate-limited or OLTP sources are replicated or materialized, not queried per view
- [ ] Live calls have short timeouts, a breaker, and bounded catch-up after recovery
- [ ] No `COALESCE`/default turns a missing source into a negative answer
- [ ] Checks are three-state (`yes`/`no`/`unknown`), and `unknown` is handled explicitly
- [ ] Responses carry per-source status and as-of times
- [ ] Gating sources fail closed (review or block); enhancing sources degrade visibly
- [ ] Metadata that drives access or routing is reviewed and audited like code

---

*Synthesized from TechCraft's Data Architecture series, part P9
([collection](https://www.patreon.com/collection/2451327)). From the post: "logical unity is not
unified physics", the federated risk-view example with source connection and rate limits, the
fan-out arithmetic, partial results defaulting a sanctions check to safe, per-source placement,
the provenance envelope and decision states, breaker and bounded catch-up during an outage, and
metadata automation as production data. This repository's: the `LEFT JOIN`/`COALESCE` mechanism,
pushdown as a per-connector property, slowest-source latency, three-state checks, and the
checklist.*

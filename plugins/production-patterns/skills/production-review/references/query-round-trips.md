# Query Round Trips

**Rule: a 10 ms query does not make a 10 ms API.** Latency is the whole pipeline, and sequential
round trips dominate it. Count round trips per request the way you count queries per page.

Part of the storage set: [storage engines](storage-engines.md) ·
[indexes & query plans](indexes-and-query-plans.md) · [replication & sharding](replication-and-sharding.md) · [replica placement & quorums](replica-placement-and-quorums.md) ·
[session consistency](session-consistency.md) · [connection pools](connection-pools-and-latency.md) ·
**query round trips** (this file). Related: [network and latency](network-and-latency.md#latency-adds-up-then-multiplies)
for the same arithmetic between services.

## Contents

- [The anti-pattern](#the-anti-pattern)
- [Why development hides it](#why-development-hides-it)
- [Where the other 290 ms went](#where-the-other-290-ms-went)
- [Move the computation to the data](#move-the-computation-to-the-data)
- [Review checklist](#review-checklist)

## The anti-pattern

```python
orders = db.query("SELECT * FROM orders WHERE customer_id = ?", customer_id)
for order in orders:                                   # 30 orders
    order.items = db.query("SELECT * FROM order_items WHERE order_id = ?", order.id)
```

The diagnostic dead end that comes with it:

```
Slow query log:  SELECT ... FROM order_items WHERE order_id = ?   →  9.8 ms   ✅
API p99:                                                             310 ms   ❌
```

Every query is fast. The endpoint is slow. Staring at the slow query log will never explain it,
because the time is not in the queries. It is in the 31 round trips, one for the orders and one per
order, each about 10 ms once network and driver time are added.

## Why development hides it

On localhost a round trip is ~0.05 ms, so 60 sequential queries cost 3 ms and look free. The same 60 round trips at 1 ms across a network are 60 ms, and at 5 ms to
another AZ they are 300 ms. **The code did not change — the distance did.**

ORMs hide the loop as well: a lazily loaded relation issues its query from an attribute access, so
the code shows no query at all.

## Where the other 290 ms went

A request's latency is the sum of every step, and the query is often the smallest:

| Contributor                            | Typical cost                                       |
|----------------------------------------|----------------------------------------------------|
| Query execution                        | the number in your slow log                        |
| Network round trip, app ↔ database     | 0.5–2 ms same AZ; 5–20 ms cross-AZ or cross-region |
| **× number of sequential queries**     | the actual problem                                 |
| Connection acquisition                 | ~0 when warm, unbounded when the pool is exhausted |
| Result serialization / deserialization | grows with row and column count                    |
| ORM hydration into objects             | often exceeds query time on large result sets      |
| TLS, proxy hops, service mesh          | per hop, per call                                  |

> Latency is not query time. It is the sum of every step in the system.

The multiplier is **sequential round trips**. 60 queries at 10 ms each is 600 ms of waiting even
though each query is "fast" — and this is exactly the N+1 shape from
[indexes-and-query-plans](indexes-and-query-plans.md), where each individual query is properly
indexed and the *count* is the defect.

It gets worse across services: an N+1 inside a service call that is itself inside a loop multiplies
round trips by the product, not the sum. Latency is the one cost that compounds with distance, and
distance is a deployment decision made after the code was written.

Two more items that hide in plain sight. **Serialization**: `SELECT *` returning wide rows or large
JSON columns spends real time encoding, transferring and hydrating data the caller discards —
another reason page-width matters, see [storage-engines](storage-engines.md). And **fetching to
count or filter in application code**: pulling 100,000 rows to compute a sum moves the whole dataset
across the wire to do work the database would have done in one pass.

## Move the computation to the data

The general fix is to reduce round trips and let the database do set work:

- **Batch.** `WHERE id = ANY(:ids)` instead of a query per id. One round trip.
- **Aggregate in SQL.** `COUNT`, `SUM`, `GROUP BY` server-side rather than in application code.
- **Use joins or CTEs** to express in one statement what a loop expresses in N.
- **Paginate with keyset**, not large `OFFSET` — deep offsets read and discard everything skipped.
- **Select the columns you need**, so serialization and hydration cost what the data is worth.
- **Insert and update in bulk** rather than row at a time.
- **Assert query counts in tests** for hot endpoints. It is the only reliable way to catch round-trip
  regressions, since none of them look wrong in code review.

## Review checklist

- [ ] Hot endpoints assert query counts in tests
- [ ] Loops do not issue per-item queries; batching or joins are used
- [ ] Aggregation happens in SQL, not by fetching rows into the application
- [ ] Pagination is keyset-based on large tables
- [ ] Wide `SELECT *` on hot paths is justified against serialization and hydration cost
- [ ] Cross-AZ or cross-region round trips are counted, not assumed negligible

---

*Synthesized from TechCraft's Database Internals parts P18–P20
([collection](https://www.patreon.com/collection/2115129)) and Backend Internals part P5. The
"latency is the sum of every step, not query time" framing is TechCraft's; the review structure,
the ORM note and the checklist are this repository's. Split out of
[connection pools](connection-pools-and-latency.md).*

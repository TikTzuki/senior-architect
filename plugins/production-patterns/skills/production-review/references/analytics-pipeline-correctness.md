# Analytics Pipeline Correctness

**Rule: a pipeline's success status certifies transport, not truth.** Exit code 0 means bytes
moved and no step crashed. It says nothing about whether rows were doubled, dropped, filed under
the wrong day, or summed at the wrong grain, and those are the failures that reach a finance report.

Part of the data-architecture set: [analytics on the production database](analytics-on-production-database.md) ·
**analytics pipeline correctness** (this file) · [change data capture](change-data-capture.md) ·
[raw data landing zone](raw-data-landing-zone.md) ·
[tables on object storage](tables-on-object-storage.md) ·
[federated data access](federated-data-access.md) ·
[data contracts](data-contracts.md) · [stream processing](stream-processing.md) ·
[versioned metrics](versioned-metrics.md) · [data quality checks](data-quality-checks.md) ·
[deletion across copies](deletion-across-copies.md) · [ML training data](ml-training-data.md)

## Contents

- [The anti-pattern](#the-anti-pattern)
- [Why development hides it](#why-development-hides-it)
- [Ways a green pipeline produces a wrong number](#ways-a-green-pipeline-produces-a-wrong-number)
- [Make correctness part of "success"](#make-correctness-part-of-success)
- [Review checklist](#review-checklist)

## The anti-pattern

```sql
-- nightly job: append yesterday's changes, then rebuild the revenue table
INSERT INTO wh.orders SELECT * FROM staging.orders_cdc;          -- append, no key

INSERT INTO wh.daily_revenue
SELECT date_trunc('day', o._loaded_at) AS day,                   -- load time
       SUM(o.amount)                                             -- parent measure...
FROM wh.orders o
JOIN wh.order_items i ON i.order_id = o.id                       -- ...after a child join
WHERE o.status <> 'CANCELLED'
GROUP BY 1;
```

The orchestrator shows every task green. Monitoring checks that the job ran, finished on time,
and wrote a non-zero number of rows. Nothing checks whether the number it wrote is true.

## Why development hides it

- **Fixtures are one-to-one.** Test orders have one item each, so a parent-child join returns
  one row per order and `SUM(amount)` is right by coincidence.
- **Nothing is redelivered.** Locally a change arrives exactly once, in order. In production the
  CDC connector restarts, the job is retried, a backfill re-runs last week.
- **Everything happens in one day and one time zone.** No test row is created at 23:58 and
  loaded at 00:20, so load time and business time never disagree.
- **There is one consumer.** The person who wrote the query is the person who reads the result,
  so the definition of "revenue" is never contested.

## Ways a green pipeline produces a wrong number

**1. Grain drift and join fan-out.** A measure belongs to a grain: `amount` is per order. When an
upstream team adds a one-to-many child (items, splits, attempts) and the pipeline joins it before
aggregating, every order is repeated once per child and the sum inflates. Nothing errors; the
total is simply larger. Aggregate each side to the target grain *before* joining, and declare
the grain as a uniqueness test that fails the run.

The same multiplication happens between two *sibling* facts of one parent. Joining captures to
refunds on `order_id` pairs every capture with every refund: two captures and three refunds give
six rows, each capture counted three times and each refund twice. Facts at different grains are
not joined to each other; they are stacked at the grain they share, one signed money movement:

```sql
SELECT 'capture' AS source, capture_id AS movement_id, order_id, +amount AS signed_amount
FROM captures_deduped
UNION ALL
SELECT 'refund', refund_id, order_id, -amount FROM refunds_deduped
-- unique key (source, movement_id); net per order = SUM(signed_amount)
```

**2. Duplicate loads.** CDC and most queues are at-least-once, and every retry, connector restart
or backfill can deliver a change again. An append-only load turns each redelivery into an extra
row, and `SUM`/`COUNT` count it. Loads must be idempotent: `MERGE` on the business key, or
overwrite whole partitions so a re-run replaces rather than adds. The general dedupe argument is
in [message-delivery-semantics](message-delivery-semantics.md).

**3. Updates applied in arrival order.** Two updates to the same order (`PAID` then `REFUNDED`)
can reach the warehouse out of order across partitions or retries. "Last arrival wins" leaves the
row `PAID`. Order by the source's own position (log sequence number, row version, or a monotonic
`updated_at` from the source), and ignore an incoming change older than what is stored.

**4. The wrong time axis.** A transaction has several times: when the customer acted, when the
source row changed, when it counts for accounting, and when the pipeline loaded it. Grouping by
load time moves late rows into the next day, or the next fiscal year at a year-end boundary.
Bucket by the business time the report is about, choose the day boundary's time zone explicitly,
and re-process a lookback window so late arrivals land in the right period. The time-axis
argument is developed in [temporal-data](temporal-data.md).

Late arrivals have a second trap once a period is closed and its figures reported. A refund that
arrives in September for an August order must not silently change August's published total. Book
it in the period it took effect, and change a closed period only through an explicit, recorded
adjustment, so last month's report reads the same when it is re-run.

**5. Dimensions overwritten in place.** Facts are attributed through dimensions: customer region,
merchant tier, product category. If the dimension table is updated in place (type 1 in the usual
slowly-changing-dimension terms), moving a customer from the North region to the South
re-attributes all of that customer's past revenue to the South, and last year's regional report
changes without a single fact changing. Dimensions used for historical attribution must be
versioned with validity periods (type 2), and facts joined to the version valid at the fact's
business time. Overwriting is right only for corrections with no analytical history, such as a
mistyped name.

**6. Deletes that never arrive.** A pipeline that loads from periodic snapshots or from
`updated_at > :last_run` never sees a hard-deleted row, so the warehouse keeps counting it. A
soft-delete flag that the downstream query ignores has the same effect. Capture deletes from the
log or as tombstones, and treat deletion and erasure as data the pipeline must carry. See
[data-retention-and-history](data-retention-and-history.md).

**7. Meaning lost in a row change.** CDC records that `status` became `CANCELLED`, not *why*:
a fraud rejection, a duplicate order merged into another, and an authorization that expired
before capture each count differently against gross and net revenue. If a report depends on the
reason, the reason must be a column or a domain event the producer owns, not something
reverse-engineered from row diffs downstream; see [change-data-capture](change-data-capture.md).

**8. One name, several definitions.** When every team computes "revenue" from raw tables, each
picks its own filter, time basis and refund window. Two dashboards disagree, both queries are
"correct", and the organization argues about numbers instead of acting. A metric used for
decisions needs one owned definition that states its grain, time basis and inclusion rules.

**9. Keys that agree in meaning but not in shape.** One system stores a customer as a UUID string,
another as a 64-bit integer, a third as a zero-padded string, or the same code in different case.
Joins across them do not fail: implicit casts, trimmed zeros and case-sensitive comparison quietly
drop or mismatch rows, and the totals are simply off. Normalize keys to one canonical type and
form at the boundary, and assert join coverage (the share of rows that found a match) so a drop
in matches fails the run instead of shrinking a report.

## Make correctness part of "success"

The fix is not a better orchestrator. It is moving data checks *into* the definition of done:

```
extract ─► load to staging ─► ASSERT ─┬─ pass ─► publish (swap into reporting tables)
                                      └─ fail ─► keep yesterday's tables, alert the owner
```

This write-audit-publish shape means a bad batch is never visible to consumers. A run that fails
its assertions leaves the last good data in place and pages someone, instead of publishing wrong
numbers with a green tick. Tell consumers too: a dashboard that says it is showing yesterday's
certified figures because today's batch failed reconciliation is far better than one that looks
fresh and is wrong.

For money, the gate has no automatic tolerance. An unexplained monetary difference between source
and output fails closed: no job, rule or threshold waives it. A legitimate difference, such as a
known manual adjustment, is accepted only through an exception that a named owner approves and
that expires. Each check writes its result (counts, totals, checksums, run id, time) to a durable
record, so "was this figure reconciled?" has an answer that does not depend on anyone's memory.

Assertions worth having, in order of how often they catch real incidents:

- **Uniqueness at the declared grain:** no duplicate business keys in the output table.
- **Reconciliation against the source:** row counts and monetary totals per business day match the
  source system within a stated tolerance. A difference fails the run; it is not a warning.
- **Completeness:** every expected partition, source and business day is present.
- **Freshness watermark:** the newest business timestamp is within the agreed delay, so a stuck
  pipeline is distinguishable from a quiet day.
- **Contract checks on input:** the upstream columns, types and cardinality the pipeline relies on
  are verified before transformation, so an upstream schema change fails loudly at the boundary.

Ownership follows from this. The platform team owns that the pipeline runs and the checks
execute. The domain team that produces the data owns what the numbers mean and fixes them when
reconciliation fails, because only they know whether a difference is a bug or a business event.

## Review checklist

- [ ] Every output table declares its grain, and a uniqueness test on it fails the run
- [ ] Parent-level measures are aggregated before joining child tables
- [ ] Facts at different grains are stacked as signed movements, never joined to each other
- [ ] Loads are idempotent (`MERGE` on business key or partition overwrite); re-running a day
      does not change its totals
- [ ] Out-of-order changes are resolved by source position or version, not arrival order
- [ ] Reports bucket by business time, with an explicit time zone and a reprocessing lookback
- [ ] Closed, published periods change only through explicit adjustments
- [ ] Dimensions used for historical attribution are versioned (type 2), joined at business time
- [ ] Hard deletes and soft-delete flags are propagated and respected downstream
- [ ] Row-count and monetary reconciliation against the source gates publication
- [ ] Unexplained monetary differences fail closed; exceptions are owner-approved and expire
- [ ] Each reconciliation result is stored with its run id as evidence
- [ ] Join keys are normalized to one type and form; join coverage is asserted
- [ ] A failing batch leaves the previous good data visible (write-audit-publish)
- [ ] Freshness is measured on business timestamps, not job completion time
- [ ] Decision metrics have one owned definition (grain, time basis, inclusion rules)

---

*Synthesized from TechCraft's Data Architecture series, parts P2, P4 and P10
([collection](https://www.patreon.com/collection/2451327)). From the posts: the "green pipeline,
wrong revenue" framing, the grain, duplicate and time-axis failure points, CDC losing the reason
for a change, conflicting team definitions of revenue, gating completion on uniqueness, missing
rows and reconciled totals, handing data-meaning ownership to the producing domain (P2), and the
sibling-fact fan-out with its signed-movement fix, versioned dimensions, protecting closed periods
from late events, and holding consumers on the last certified data (P4), and identifier-type
mismatches across systems, fail-closed monetary deltas with expiring exceptions, and stored
reconciliation evidence (P10). This repository's: the
out-of-order and delete-propagation failure modes, write-audit-publish, the freshness and
input-contract assertions, and the checklist.*

# Analytics Semantics

**Rule: a correctly loaded row can still count towards the wrong thing.** Historical attribution, the
reason behind a change, metric definitions and key shapes have to be modelled explicitly. A pipeline
cannot infer them from row changes, and no transport check will notice when they are wrong.

Part of the data-architecture set: [analytics on the production database](analytics-on-production-database.md) ·
[analytics pipeline correctness](analytics-pipeline-correctness.md) · **analytics semantics** (this file) ·
[change data capture](change-data-capture.md) · [raw data landing zone](raw-data-landing-zone.md) ·
[tables on object storage](tables-on-object-storage.md) ·
[federated data access](federated-data-access.md) ·
[data contracts](data-contracts.md) · [stream processing](stream-processing.md) ·
[versioned metrics](versioned-metrics.md) · [data quality checks](data-quality-checks.md) ·
[deletion across copies](deletion-across-copies.md) · [ML training data](ml-training-data.md)

## Contents

- [The anti-pattern](#the-anti-pattern)
- [Why development hides it](#why-development-hides-it)
- [Ways a correct load means the wrong thing](#ways-a-correct-load-means-the-wrong-thing)
- [Review checklist](#review-checklist)

## The anti-pattern

```sql
-- quarterly revenue by region, re-run for the board pack
SELECT c.region, SUM(p.amount) AS revenue
FROM wh.payments p
JOIN wh.customers c ON c.customer_code = p.customer_ref   -- current row only; codes differ in shape
WHERE p.status <> 'CANCELLED'                             -- every cancellation treated alike
GROUP BY c.region;
```

The load behind this query is idempotent, deduplicated and reconciled to the cent. The figures still
move:
- last quarter's North revenue falls when customers relocate;
- payments whose `customer_ref` is zero-padded miss the join without an error;
- a duplicate order merged into another is excluded the same way as a fraud rejection.

Every pipeline check passes, because none of these is a transport error.

## Why development hides it

- **Dimensions don't change during a test.** Nobody moves a customer between regions mid-fixture,
  so overwriting and versioning give the same answer.
- **There is one source system.** Every key has the same type and form, so joins never drop rows.
- **Cancellations are rare and alike.** Test data has one reason for cancelling, so a status code
  looks like enough.
- **There is one consumer.** The author of the query reads the result, so no one contests what
  "revenue" means.

## Ways a correct load means the wrong thing

**1. Dimensions overwritten in place.** Facts are attributed through dimensions: customer region,
merchant tier, product category. If the dimension table is updated in place (type 1 in the usual
slowly-changing-dimension terms), moving a customer from the North region to the South
re-attributes all of that customer's past revenue to the South, and last year's regional report
changes without a single fact changing. Dimensions used for historical attribution must be
versioned with validity periods (type 2), and facts joined to the version valid at the fact's
business time. Overwriting is right only for corrections with no analytical history, such as a
mistyped name.

**2. Meaning lost in a row change.** CDC records that `status` became `CANCELLED`, not *why*:
a fraud rejection, a duplicate order merged into another, and an authorization that expired
before capture each count differently against gross and net revenue. If a report depends on the
reason, the reason must be a column or a domain event the producer owns, not something
reverse-engineered from row diffs downstream; see [change-data-capture](change-data-capture.md).

**3. One name, several definitions.** When every team computes "revenue" from raw tables, each
picks its own filter, time basis and refund window. Two dashboards disagree, both queries are
"correct", and the organization argues about numbers instead of acting. A metric used for
decisions needs one owned definition that states its grain, time basis and inclusion rules, and
changing it is a versioned release; see [versioned metrics](versioned-metrics.md).

**4. Keys that agree in meaning but not in shape.** One system stores a customer as a UUID string,
another as a 64-bit integer, a third as a zero-padded string, or the same code in different case.
Joins across them do not fail: implicit casts, trimmed zeros and case-sensitive comparison quietly
drop or mismatch rows, and the totals are simply off. Normalize keys to one canonical type and
form at the boundary, and assert join coverage (the share of rows that found a match) so a drop
in matches fails the run instead of shrinking a report.

## Review checklist

- [ ] Dimensions used for historical attribution are versioned (type 2), joined at business time
- [ ] In-place dimension updates are limited to corrections with no analytical history
- [ ] Reasons that change how a row counts are producer-owned columns or events, not inferred from diffs
- [ ] Decision metrics have one owned, versioned definition (grain, time basis, inclusion rules)
- [ ] Join keys are normalized to one type and form at the boundary
- [ ] Join coverage is asserted, so a drop in matches fails the run

---

*Synthesized from TechCraft's Data Architecture series, parts P2, P4 and P10
([collection](https://www.patreon.com/collection/2451327)). From the posts: CDC losing the reason
for a change and conflicting team definitions of revenue (P2), versioned dimensions (P4), and
identifier-type mismatches across systems (P10). This repository's: the regional revenue example,
the coverage assertion, and the checklist. Split out of
[analytics pipeline correctness](analytics-pipeline-correctness.md).*

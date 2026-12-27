# Data Quality Checks

**Rule: a check that passes on wrong data certifies it, and a check that fires on right data gets
muted.** Either is worse than no check, because people trust it. Check completeness against what
was expected, check volumes and business invariants alongside row-level rules, test each rule
against data you know is good, and publish a data state separately from the job status.

Part of the data-architecture set: [analytics on the production database](analytics-on-production-database.md) ·
[analytics pipeline correctness](analytics-pipeline-correctness.md) ·
[analytics semantics](analytics-semantics.md) ·
[change data capture](change-data-capture.md) · [raw data landing zone](raw-data-landing-zone.md) ·
[tables on object storage](tables-on-object-storage.md) ·
[federated data access](federated-data-access.md) · [data contracts](data-contracts.md) ·
[stream processing](stream-processing.md) · [versioned metrics](versioned-metrics.md) ·
**data quality checks** (this file) ·
[deletion across copies](deletion-across-copies.md) · [ML training data](ml-training-data.md)

Where the publication gate sits, and the reconciliation it runs, are in
[analytics pipeline correctness](analytics-pipeline-correctness.md#make-correctness-part-of-success).
This lesson is about the checks themselves, and how they fail.

## Contents

- [The anti-pattern](#the-anti-pattern)
- [Why development hides it](#why-development-hides-it)
- [How checks fail](#how-checks-fail)
- [A data state, separate from the run status](#a-data-state-separate-from-the-run-status)
- [Review checklist](#review-checklist)

## The anti-pattern

```python
# daily settlement load
for prefix in list_prefixes("s3://settlements/", known=CONFIG.provider_prefixes):
    load(prefix)

checks = [
    not_null("merchant_id"),
    positive("amount"),
    accepted_values("currency", ["VND", "USD"]),
    unique("payment_id", table="settlement_lines"),   # lines, not payments
]
```

A provider starts writing to a new prefix. It is never listed, so the load succeeds on everything
it was told about. Every row passes `positive` and `not_null`. The uniqueness check has failed every
day since launch, because a payment has several settlement lines, so someone muted it in the first
week.

## Why development hides it

- **Fixtures contain only the expected inputs.** The new region, file prefix or source shard does
  not exist yet.
- **Row rules pass on aggregate failures.** A third of the rows missing, or every row loaded twice,
  leaves each individual row valid.
- **Nobody runs the rule against real data before enabling it.** A wrong-grain rule is discovered
  through alerts in production, and it is discovered by muting.

## How checks fail

**1. Completeness measured against what was found.** A job that discovers its inputs, by listing
partitions, prefixes, tenants or shards from configuration, and then checks it loaded all of them,
can only confirm that it loaded what it found. Compare against an independent expectation: the
source's manifest or control totals, a registry of active partitions, or the set of keys present
on the same day last week. A key that stops appearing is a finding, not a quieter day.

**2. Row rules only.** `amount > 0`, `NOT NULL` and accepted values catch malformed rows. They do
not catch a 40% drop, a tripled load or a broken join. Add two other kinds of check:
- **Volume against a baseline** that respects seasonality: compare a Monday with recent Mondays,
  and a sale day with its own expectation, not with yesterday.
- **Business invariants** that hold whatever the volume: refunded never exceeds captured per
  payment; every order marked delivered has a shipment; balance movements sum to the change in
  balance; every active entitlement has a paying subscription.

**3. A rule at the wrong grain.** Uniqueness of `order_id` on an order-line table, or of
`payment_id` on settlement lines, fails every day. The alert is muted or the rule deleted. Months
later a replay duplicates every line, and nothing fires. Before enabling a rule, run it against a
recent period you know is correct; it must pass there. And muting a rule needs an owner and an
expiry, the same as any other exception.

**4. One position only.** Checks only at ingestion miss what the transformation breaks. Checks only
on the final table find the problem after it has spread into every intermediate table. Run cheap
structural checks at the source and invariants and reconciliation before publication.

**5. Every alert at the same severity.** A thousand checks paging at the same level means none of
them are read. Route by consumer impact. A check guarding payouts or financial reporting blocks
publication and pages. One guarding an executive report alerts the team channel for same-day
handling. One on an exploratory table opens a ticket.

## A data state, separate from the run status

A job's exit code says the code ran. Consumers need to know whether the data is usable, so the
dataset publishes its own state for each partition or period:

| State | Meaning |
|---|---|
| passed | freshness, completeness and invariants all hold |
| late | content checks pass, but the freshness target was missed |
| degraded | non-critical checks failed; usable with a visible warning |
| blocked | a completeness or invariant check failed; not published to critical consumers |
| recovering | the defect is fixed, but backfill or reconciliation has not finished |
| revoked | was published, then withdrawn: a late file, an FX correction, a superseding load |

Each consumer declares the minimum state it accepts, and the platform enforces it. An exploratory
dashboard may read `degraded` with a banner. A payout run refuses anything but `passed`. The
`recovering` state exists so that "the bug is fixed" is not taken to mean "the data is correct
again".

For data that moves money, one label can hide which property is missing. Publish the properties
separately (available, fresh, reconciled, approved by its owner), and let each consumer state the
combination it needs. A risk engine may need only fresh. A payout run needs reconciled and approved
for its own cycle. `revoked` has to reach consumers that already read the data. A payout that
checks status once, at scheduling time, will still pay from a period revoked an hour later, so
check at execution time and stop exports and calls against a revoked period.

## Review checklist

- [ ] Completeness is compared against an independent expected set, not the job's own discovery
- [ ] Volumes are checked against a seasonality-aware baseline
- [ ] Business invariants are asserted, not only row-level rules
- [ ] Each rule's grain matches the table's grain, verified on a known-good period first
- [ ] Muted or disabled rules have an owner and an expiry
- [ ] Structural checks at the source; invariants and reconciliation before publication
- [ ] Alerts are routed by consumer impact; critical checks block publication
- [ ] Datasets publish a data state separate from job status; consumers declare a minimum state
- [ ] A fixed defect stays `recovering` until backfill and reconciliation complete
- [ ] Money-moving consumers check reconciled and approved status at execution, and honour revocation

---

*Synthesized from TechCraft's Data Architecture series, parts P16 and P20
([collection](https://www.patreon.com/collection/2451327)). From the posts: job success versus data
correctness, the missing partition that a discovery rule never listed and that a weekend dip
disguised, layers of observability from infrastructure up to business truth, static rules missing
large failures, business invariants, the wrong-grain uniqueness rule that caused alert fatigue and
was switched off before a duplicating replay, consumer-dependent quality, published data quality
states with consumers gated on them, severity routing, and the source-versus-consumer and
block-versus-continue trade-offs (P16), and independent assurance properties with a revoked state
gating financial execution (P20). This repository's: the settlement example, the independent
expected set, the known-good-period test, expiring mutes, checking status at execution time rather
than at scheduling, and the checklist. The post's gate formula for financial execution (P20) is in
an image that was not read.*

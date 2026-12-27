# ML Training Data

**Rule: a training row may only contain what the production system knew at the moment of the
decision.** Join features as of when they became known, not when they became true. Compute features
the same way offline and online. And label a row only once its outcome has had time to happen.

Part of the data-architecture set: [analytics on the production database](analytics-on-production-database.md) ·
[analytics pipeline correctness](analytics-pipeline-correctness.md) ·
[analytics semantics](analytics-semantics.md) ·
[change data capture](change-data-capture.md) · [raw data landing zone](raw-data-landing-zone.md) ·
[tables on object storage](tables-on-object-storage.md) ·
[federated data access](federated-data-access.md) · [data contracts](data-contracts.md) ·
[stream processing](stream-processing.md) · [versioned metrics](versioned-metrics.md) ·
[data quality checks](data-quality-checks.md) · [deletion across copies](deletion-across-copies.md) ·
**ML training data** (this file)

The two time axes this lesson relies on are covered in
[temporal data](temporal-data.md#bitemporal-two-axes).

## Contents

- [The anti-pattern](#the-anti-pattern)
- [Why development hides it](#why-development-hides-it)
- [What a row may know](#what-a-row-may-know)
- [What a label may claim](#what-a-label-may-claim)
- [Offline has to behave like online](#offline-has-to-behave-like-online)
- [Review checklist](#review-checklist)

## The anti-pattern

```sql
-- training set for a merchant-onboarding risk model
SELECT a.application_id, a.decided_at,
       m.chargeback_rate_30d,          -- current value, computed this morning
       m.tier,                         -- current tier, upgraded after approval
       k.review_outcome,               -- set by an analyst after the decision
       (l.first_loss_at IS NOT NULL) AS label
FROM   applications a
JOIN   merchant_stats m  ON m.merchant_id = a.merchant_id
LEFT JOIN kyc_reviews k  ON k.application_id = a.application_id
LEFT JOIN losses l       ON l.merchant_id = a.merchant_id
WHERE  a.decided_at > now() - interval '18 months';
```

Offline metrics look excellent, because three of the features describe what happened *after* the
decision. In production, at decision time, none of them exist yet, and the model performs worst on
exactly the cases it scored as safe.

## Why development hides it

- **Offline evaluation uses the same leaked table.** The test split inherits the leak, so it
  confirms it.
- **Current-state tables are the easy join.** A dimension that holds only today's values is what
  the warehouse offers by default.
- **Recent rows are labelled negative by omission.** A merchant approved last week has had no time
  to cause a loss, and the query counts that as "good".

## What a row may know

**Current values leak the future.** Joining facts to a current-state dimension attaches today's tier,
status or rolling statistic to a decision made months ago. Process outcomes leak the same way. A
manual review result, a final delivery status or a ticket resolution recorded after the decision
cannot be an input to predicting what it records.

**True before is not known before.** A merchant's upgrade takes effect on 10 March but is entered on
22 March. For an application decided on 16 March, the upgrade was already true but not yet known,
so a training row for that decision must show the old tier. That requires features stored with both
axes, as in [temporal data](temporal-data.md#bitemporal-two-axes), and a join that bounds both:

```sql
LEFT JOIN merchant_tier t
  ON  t.merchant_id = a.merchant_id
  -- true at the decision
  AND t.valid_from <= a.decided_at AND (t.valid_to IS NULL OR t.valid_to > a.decided_at)
  -- the belief held at the decision: recorded by then, not yet replaced
  AND t.recorded_at <= a.decided_at AND (t.superseded_at IS NULL OR t.superseded_at > a.decided_at)
```

On a three-row history (the original belief, its correction, and the new tier), this returns
`standard` for the 16 March decision and `gold` for one on 25 March, one row each. Filtering on
current beliefs only (`superseded_at IS NULL`) returns `gold` for both: the leak. Use `LEFT JOIN`
and count rows where nothing matched, rather than letting an inner join silently drop decisions
that had no known value.

**Known means readable by the serving path.** `recorded_at` must be the time the production decision
path could have read the value, not when the source system wrote it. If the warehouse stamps an
earlier time than serving actually sees, the cutoff must subtract the real ingestion delay. If
`recorded_at` is already arrival time, subtracting again over-trims.

Audit a sample of training rows by listing each feature's effective and recorded times against the
decision time. A feature recorded after the decision is a leak.

## What a label may claim

**Outcomes need time to happen.** A label is final only after its observation window, and often a
correction window after that. Rows inside the window are *pending*. Rows where observation stopped
early, because an account closed or a loan was repaid ahead of schedule, are *censored*. Keep both
explicit. Dropping pending rows, or counting them as negative, skews training towards older
customers, whose behaviour differs most from new ones.

**Labels reflect the policy that produced them.** Fraud labels exist only for reviewed transactions,
and "urgent" only for tickets someone escalated. A model trained on them learns the old process's
blind spots and then applies them automatically, which produces more data with the same bias.
Record which policy produced each label, and keep a small randomised or reviewed sample outside the
policy's influence to measure against.

## Offline has to behave like online

**Two implementations drift.** Batch SQL computes a 30-day window in UTC; the online service uses a
local-time window, a different default for missing data, or an older code version. The model was
evaluated on one feature and is served another. Parity is about behaviour, not shared
infrastructure. Compute both paths for the same sample of entity × decision time, classify every
difference, and treat an unexplained one as blocking for a high-risk model. This is the same rule
as for monetary deltas in [versioned metrics](versioned-metrics.md#releasing-a-new-version). A
feature store distributes a definition consistently; it does not make a wrong definition right.

**A model is more than its weights.** Its behaviour depends on the data it saw, the code that
shaped that data, and the rules that decided what it was allowed to see. A release pins all three.
A rollback that restores only the artifact, while features have moved on to a new definition,
creates a new mismatch of its own.

## Review checklist

- [ ] Training features are joined on both axes: true at the decision and believed at the decision
- [ ] The join is a `LEFT JOIN` with a count of unmatched rows, not a silently dropping inner join
- [ ] No feature is the outcome of a process that runs after the decision
- [ ] `recorded_at` means readable by the serving path; any extra cutoff lag is justified
- [ ] Offline and online feature logic are parity-tested on the same entity × decision sample
- [ ] Missing-value defaults, windows and time zones match between offline and online
- [ ] Labels have an observation and correction window; pending and censored rows are explicit
- [ ] Each label records the policy that produced it; a sample outside the policy is kept
- [ ] Releases pin data, code and visibility rules together, and roll back together

---

*Synthesized from TechCraft's Data Architecture series, part P19
([collection](https://www.patreon.com/collection/2451327)). From the post: AI-ready as a contract
rather than a storage format, the default model trained on post-decision delinquency, point-in-time
correctness and common leaks from current-state joins, separate effective, known, decision,
observation and label-maturity times, a known-at condition on as-of joins, training-serving skew
and behavioural parity, feature stores distributing wrong definitions consistently, label states
including pending and censored, the feedback loop from a past policy, a parity audit with
classified differences and unknowns blocking release, and a reproducibility manifest with a joint
rollback unit. This repository's: the onboarding example and dates, the bitemporal join written
against [temporal data](temporal-data.md) and tested on a fixture, the `LEFT JOIN` and unmatched
count, the cutoff caveat, the randomised sample outside the policy, and the checklist. The post's
as-of conditions and rollback unit are in images that were not read.*

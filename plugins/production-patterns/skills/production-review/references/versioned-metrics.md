# Versioned Metrics

**Rule: a shared metric definition is a versioned interface. Editing it in place rewrites every
past report that used it.** Give each metric one owner, an explicit grain and time basis, and
releases that state what changed and why the numbers moved.

Part of the data-architecture set: [analytics on the production database](analytics-on-production-database.md) ·
[analytics pipeline correctness](analytics-pipeline-correctness.md) ·
[analytics semantics](analytics-semantics.md) ·
[change data capture](change-data-capture.md) · [raw data landing zone](raw-data-landing-zone.md) ·
[tables on object storage](tables-on-object-storage.md) ·
[federated data access](federated-data-access.md) · [data contracts](data-contracts.md) ·
[stream processing](stream-processing.md) · **versioned metrics** (this file) ·
[data quality checks](data-quality-checks.md) ·
[deletion across copies](deletion-across-copies.md) · [ML training data](ml-training-data.md)

## Contents

- [The anti-pattern](#the-anti-pattern)
- [Why development hides it](#why-development-hides-it)
- [Failure modes](#failure-modes)
- [Releasing a new version](#releasing-a-new-version)
- [Review checklist](#review-checklist)

## The anti-pattern

```sql
-- ticket: "revenue includes internal test merchants"
CREATE OR REPLACE VIEW metrics.revenue AS
SELECT date_trunc('day', created_at) AS day, SUM(amount) AS revenue
FROM   payments
WHERE  status = 'SETTLED'
  AND  merchant_type <> 'TEST'          -- the fix
GROUP  BY 1;
```

Today's number is now right, and the ticket is closed. Every chart, board deck and campaign
analysis built on `metrics.revenue` for the last three years has changed too. Nobody can reproduce
last quarter's reported figure, and nobody was told.

## Why development hides it

- **A metric change is a one-line SQL diff.** It reviews like a bug fix, not like an interface
  change with consumers.
- **Tests compare against today's expectation.** Nothing checks that historical outputs were kept,
  or that they moved by an explained amount.
- **The past is not in the test data.** A fixture covering one week cannot show that a published
  quarter changed.

## Failure modes

**1. An in-place edit restates history silently.** A view or semantic model that is replaced
recomputes every period it covers. Corrections are legitimate; silent ones are not. Reports already
sent, targets already set and audits already passed now disagree with the system of record.

**2. One name covers several quantities.** Order value at checkout, cash settled net of refunds,
and revenue recognised under accounting policy are all correct and all different. Calling them all
"revenue" guarantees three numbers in one meeting. Give them distinct names and document how they
relate. The goal is to explain differences, not force them to agree. See also
[analytics semantics](analytics-semantics.md) mode 3.

**3. The time basis is unstated.** "Revenue today" by `created_at`, `paid_at` and `recognised_at`
are three numbers. So are days closed in UTC and in local time, and figures using two FX rate
snapshots. The definition names its timestamp, its time zone for closing a day, its FX version, and
whether a period is still open or closed. That way a late correction is not mistaken for a bug; see
[stream processing](stream-processing.md#provisional-and-final-figures).

**4. Allocation across grains is a business rule, not a join.** A semantic engine can refuse a
fan-out join, but it cannot decide how an order-level shipping fee or basket discount is split
across items when someone breaks revenue down by category: evenly, by item value, or not at all.
Encode the rule in the model, and test that allocated parts add back to the order total.

**5. Ratios are averaged.** The average of daily conversion rates is not the period's conversion
rate. A ratio aggregates as the sum of numerators over the sum of denominators, at every level of
roll-up. Define the numerator and denominator as metrics in their own right, not the ratio's output.

**6. An outage falls back to the old SQL.** When the semantic service is down, a dashboard that
silently queries a copied raw-SQL definition stays green and shows the wrong version. Serve the last
certified result, labelled with its as-of time, instead.

**7. A slow layer gets bypassed.** If metric queries take tens of seconds, analysts copy the
generated SQL into their own notebooks, and the definitions start to drift. Pre-aggregate the common
grains and route queries to them; measure latency as part of the layer's contract.

## Releasing a new version

Treat a definition change as a release with consumers, not a fix.

```
net_settled_v1 = captures − refunds
net_settled_v2 = captures − refunds − disputes_lost      (effective 2027-01-01)

merchant M, January:  captures 2,400   refunds 300   disputes lost 150
v1 = 2,100   v2 = 1,950   expected delta = −150, all attributed to DISPUTES_LOST
```

- **Pick a restatement policy before shipping.** You can recompute history and publish the deltas.
  You can apply the change forward only, from an effective date, freezing the past. Or you can run
  both versions through a transition, with a bridge table that explains the difference. Not
  choosing still restates history, by accident.
- **Shadow-run the new version** against the old on production data for at least one full
  reporting cycle. Attribute every difference to a reason code (a policy change, an excluded
  segment, a late correction, an FX version, a known defect). An unattributed monetary difference
  blocks the cutover; it does not get rounded away.
- **Pin consumers to a version** (`net_settled@2`) and retire old versions by measured use, as in
  [data contracts](data-contracts.md#retiring-a-version).
- **The domain owner approves meaning; CI approves mechanics.** A pull request that passes every
  test but was approved only by someone who doesn't own the accounting policy produces a metric
  that is consistently wrong.

## Review checklist

- [ ] Shared metric definitions are not replaced in place; changes are versioned releases
- [ ] Each change states its restatement policy: restate with deltas, forward-only, or bridged
- [ ] New versions shadow-run a full cycle; unexplained monetary differences block cutover
- [ ] Distinct quantities have distinct names; no bare "revenue"
- [ ] Each metric states its timestamp, closing time zone, FX version and open/closed status
- [ ] Order-level amounts split across items use a declared allocation that sums back
- [ ] Ratios aggregate as sum of numerators over sum of denominators
- [ ] Outages serve the last certified result with its as-of time, never a stale copy of the SQL
- [ ] Each metric has a domain owner who approves changes to its meaning

---

*Synthesized from TechCraft's Data Architecture series, part P15
([collection](https://www.patreon.com/collection/2451327)). From the post: three revenue figures
from one warehouse, the metric as a contract rather than a tool, grain fan-out and the allocation
decision a semantic engine cannot make, multiple time axes with provisional versus closed labels,
consistency versus uniformity, the test-account hotfix that rewrote history, a versioned release
with an expected delta, three restatement strategies, shadow runs with reason codes and unexplained
deltas blocking cutover, latency pushing users to bypass the layer, and serving a certified
snapshot instead of falling back to old SQL. This repository's: the view example, the ratio
aggregation rule, the release figures, pinned consumer versions, and the checklist.*

# Stream Processing

**Rule: a streaming job that is running is not a streaming job that is current.** Measure a stream
by how far behind real time its output is, size it to recover from a backlog, and label every
figure it emits as provisional or final.

Part of the data-architecture set: [analytics on the production database](analytics-on-production-database.md) ·
[analytics pipeline correctness](analytics-pipeline-correctness.md) ·
[analytics semantics](analytics-semantics.md) ·
[change data capture](change-data-capture.md) · [raw data landing zone](raw-data-landing-zone.md) ·
[tables on object storage](tables-on-object-storage.md) ·
[federated data access](federated-data-access.md) · [data contracts](data-contracts.md) ·
**stream processing** (this file) ·
[versioned metrics](versioned-metrics.md) · [data quality checks](data-quality-checks.md) ·
[deletion across copies](deletion-across-copies.md) · [ML training data](ml-training-data.md)

Delivery guarantees, idempotent handlers and the outbox live in
[message delivery semantics](message-delivery-semantics.md); this lesson assumes them.

## Contents

- [The anti-pattern](#the-anti-pattern)
- [Why development hides it](#why-development-hides-it)
- [How streams fail while looking healthy](#how-streams-fail-while-looking-healthy)
- [Recovery headroom is a sizing input](#recovery-headroom-is-a-sizing-input)
- [Provisional and final figures](#provisional-and-final-figures)
- [Is streaming needed at all](#is-streaming-needed-at-all)
- [Review checklist](#review-checklist)

## The anti-pattern

```yaml
# alerting for the card-risk stream
- alert: RiskJobDown
  expr: up{job="risk-features"} == 0
- alert: RiskJobErrors
  expr: rate(risk_features_errors_total[5m]) > 0
# nothing on how old the features are
```

```java
// features computed per 5-minute window, keyed by card
stream.keyBy(Txn::cardId)
      .window(TumblingProcessingTimeWindows.of(Duration.ofMinutes(5)))   // processing time
      .aggregate(new SpendAggregator());                                // state kept forever
```

Every panel is green while the model scores a card against behaviour from twenty minutes ago.

## Why development hides it

- **Input never exceeds capacity.** The local replay runs at a fixed, comfortable rate.
- **Events arrive in order and on time.** No phones reconnecting after an hour offline, no retries,
  no backfill.
- **The job runs for minutes.** Keyed state never has time to grow, and no checkpoint is large.
- **Nothing restarts.** Recovery from a checkpoint, and the side effects replayed after it, are
  never exercised.

## How streams fail while looking healthy

**1. Falling behind is not an error.** When arrivals exceed throughput, the backlog grows steadily.
CPU sits below its limit, there are no exceptions, and liveness checks pass. A consumer handling
5,000 events/s against 6,000 arriving falls behind by a sixth of the wall clock: after two hours its
output describes the world twenty minutes ago. Alert on **event-time lag**, which is now minus the
event time of the newest record processed, per partition, against a stated freshness budget. Record
counts alone don't say how old the output is.

**2. Windows on the wrong clock.** A window on processing time puts an event in the bucket of when
it *arrived*: a payment made at 10:00 and delivered at 10:07 is counted at 10:07. After a backlog
or a replay, whole hours of history are bucketed into the minutes when they were reprocessed.
Business windows use event time, with a watermark that states how late data may be.

**3. Late data after the window closes is dropped silently.** Once the watermark passes, most
engines discard late records by default. Decide explicitly how late an event can arrive and still
be counted. Route anything later to a side output, count it, and correct the affected window, as an
update or a correcting entry, with downstream told which one.

**4. Ordering is per partition only.** A log orders records within a partition, not across a topic.
If the key is `customer_id` but the ordering the logic needs is per `payment_id`, events about one
payment can still interleave with others; if it is the reverse, a hot customer pins one partition.
Choose the key from the scope over which order matters, and handle the cases where order is still
violated.

**5. Keyed state grows without bound.** Per-key state with no expiry keeps every card, session or
device ever seen. Checkpoints grow, checkpoint I/O spikes at peak, recovery slows, and eventually
memory runs out. Every keyed state has a TTL tied to the logic that reads it.

**6. Exactly-once stops at the engine's edge.** Engine-level exactly-once covers its own state and
sinks that join its transactions. After a restore from checkpoint, records are processed again, and
any call that already left the engine, such as blocking a card, sending a notice or posting to a
ledger, happens twice. Give each external effect a key derived from the input
(`decision_id = hash(event_id, rule_version)`) and an effect record checked before acting; see
[message delivery semantics](message-delivery-semantics.md#why-exactly-once-is-a-myth).

## Recovery headroom is a sizing input

A stream is not sized for normal load; it is sized to catch up after its worst expected incident.

```
backlog          = (arrival − degraded throughput) × incident duration
catch-up time    = backlog ÷ (recovered throughput − arrival)
```

With 6,000 events/s arriving and throughput degraded to 4,500 for one hour, the backlog is 5.4
million events. Recovered at 7,500/s, catch-up takes another hour, during which the output stays
stale. Provisioned at 6,600/s, with 10% headroom, it takes two and a half hours. And if arrivals
peak again before then, it never catches up. Write the incident you are sizing for, and the
resulting catch-up time, into the design. Throttle catch-up against the sinks and sources it
touches; see [event replay](event-replay-and-projection-rebuild.md).

## Provisional and final figures

A fast path and a corrected batch path producing the same metric without labels gives two numbers
that disagree, and no way to tell which one to use. Every emitted figure carries its status:

| Status | Meaning | Who may act on it |
|---|---|---|
| provisional | computed from what has arrived; late data can still change it | bounded, reversible automated actions |
| final | window closed, late data applied, reconciled against the source | finance, reporting, irreversible actions |
| stale | event-time lag above the freshness budget | nobody automatically: fall back to a conservative rule or manual review |

Consumers read the status, not the timestamp, and code paths that need finality reject anything
else. A risk rule that sees `stale` should degrade toward caution, not keep using old features as
if they were current.

## Is streaming needed at all

Streaming keeps computation, state and failure running continuously. Batch over a bounded input
gives completeness checks, simple reprocessing, predictable cost, and failures contained to one
run. The case for streaming is a decision that is actually made within the data-latency window,
usually an automated one. A report read once each morning does not benefit from second-level
latency. Ask for the slowest latency that still meets the decision's window, and pay for streaming
only below it.

## Review checklist

- [ ] Event-time lag per partition is alerted against a stated freshness budget
- [ ] Business windows use event time with an explicit watermark and allowed lateness
- [ ] Late records beyond the watermark go to a counted side output with a correction path
- [ ] The partition key matches the scope over which ordering matters
- [ ] Every keyed state has a TTL
- [ ] External side effects carry a deterministic key and are recorded before or with the action
- [ ] Capacity covers catch-up from a stated incident in a stated time
- [ ] Emitted figures carry provisional / final / stale status; finance reads only final
- [ ] A stale input makes automated decisions more conservative
- [ ] The decision window that justifies streaming is written down

---

*Synthesized from TechCraft's Data Architecture series, part P13
([collection](https://www.patreon.com/collection/2451327)). From the post: data versus decision
versus action latency, the stream that silently fell behind under a promotion peak, event time
versus processing time and the decisions late data forces, per-partition ordering, the limit of
engine exactly-once for external effects with an effect ledger, state store growth and checkpoint
pressure, the fast/correct hybrid with labelled data states, the recovery-budget idea, and choosing
the slowest latency that meets the decision window. This repository's: the alerting and windowing
anti-pattern, the numbers and the lag arithmetic, state TTL, the deterministic decision key, the
status table and who may act on each status, and the checklist. The post's recovery formula is in
an image that was not read.*

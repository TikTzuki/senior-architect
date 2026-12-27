# Deletion Across Copies

**Rule: a deletion is done when every copy is unreachable and cannot come back, not when the source
row is gone.** Track a deletion request to each copy. Check that each one actually took effect. And
keep a suppression record that stops replays, backfills and restores from bringing the data back.

Part of the data-architecture set: [analytics on the production database](analytics-on-production-database.md) ·
[analytics pipeline correctness](analytics-pipeline-correctness.md) ·
[analytics semantics](analytics-semantics.md) ·
[change data capture](change-data-capture.md) · [raw data landing zone](raw-data-landing-zone.md) ·
[tables on object storage](tables-on-object-storage.md) ·
[federated data access](federated-data-access.md) · [data contracts](data-contracts.md) ·
[stream processing](stream-processing.md) · [versioned metrics](versioned-metrics.md) ·
[data quality checks](data-quality-checks.md) · **deletion across copies** (this file) ·
[ML training data](ml-training-data.md)

Keeping personal data out of append-only history in the first place (a separate PII store,
crypto-shredding) is in [data retention and history](data-retention-and-history.md#erasure-when-history-is-append-only).

## Contents

- [The anti-pattern](#the-anti-pattern)
- [Why development hides it](#why-development-hides-it)
- [Failure modes](#failure-modes)
- [Two deadlines, not one](#two-deadlines-not-one)
- [Closing a request](#closing-a-request)
- [Review checklist](#review-checklist)

## The anti-pattern

```python
def erase_customer(customer_id):
    db.execute("DELETE FROM customers WHERE id = %s", [customer_id])
    bus.publish("customer.erased", {"id": customer_id})
    requests.mark(customer_id, status="COMPLETED")      # done
    mailer.send_confirmation(customer_id)
```

The source row is gone and an event went out. Meanwhile the customer is still in a cache until its
TTL expires, in a search index, in the lake's raw files, in warehouse history, in the feature store,
in a CRM synced last week, in a marketing audience exported yesterday, and in last night's backup.
A month later the marketing audience is rebuilt, and a campaign email reaches them.

## Why development hides it

- **Development has one store.** Deleting the row deletes everything there is.
- **Nobody replays old data locally.** The backfill or restore that brings a deleted customer back
  only happens in production, months later.
- **"Published" looks like "done".** The handler that acknowledges the event is never checked
  against the store it was meant to clean.

## Failure modes

**1. Copies nobody listed.** Data that leaves the source multiplies: change streams, raw files,
warehouse history, BI extracts, feature stores, training sets, search indexes, caches, SaaS tools,
logs that captured payloads, and analysts' downloads. A deletion process that knows only some of
them completes on paper. The inventory comes from lineage and runtime reads, including the
consumers outside the platform; see [data contracts](data-contracts.md#retiring-a-version).

**2. Deleted data comes back.** A consumer that restarts from an old offset, a backfill from a
historical snapshot, or a restore from backup reapplies records written before the deletion.
Downstream stores that apply "last write wins" by arrival order resurrect the customer. Each
boundary needs a durable suppression list of erased subjects, with the time or version of the
erasure, checked on ingest: records about a suppressed subject, older than the erasure, are
dropped. Deletion has to be monotonic, so that no later processing step can undo it. Key the list
by an opaque subject token or a keyed hash, never by the email or name, or the list becomes a copy
of what it is meant to remove.

**3. Masking columns is not anonymising.** Setting `email` and `phone` to null while keeping a stable
`customer_id`, exact timestamps, postcode and device fingerprint leaves the person identifiable by a
join to any unmasked table. Assess identifiability on the combination of fields a consumer can join.
Then drop or coarsen quasi-identifiers, or replace the join key with a token scoped to that
consumer.

**4. A legal hold that never ends.** An `is_on_hold = true` flag with no owner, reason or end date
blocks deletion forever. A hold records who imposed it, which data it covers, why, and when it
must be reviewed.

**5. Proof that keeps the data.** An audit record of the erasure that stores the name or email
being erased recreates the problem. Record the request id, subject token, policy version and the
outcome per copy, and no personal data.

## Two deadlines, not one

Physical erasure from immutable storage takes time: Parquet files must be rewritten, logs compacted,
indexes rebuilt, backups aged out. Hiding the data from use can be done quickly. Treat these as two
separate deadlines:

- **Unreachable, within hours:** evicted from caches, removed from search, suppressed in serving
  APIs, feature lookups and audience exports, filtered out of the semantic layer.
- **Physically erased, within days to weeks:** compaction, file rewrites (`DELETE` followed by
  maintenance in the table format, see [tables on object storage](tables-on-object-storage.md)),
  re-indexing, and backups expiring on their normal schedule, with the suppression list covering
  any restore in the meantime.

## Closing a request

A request is a state machine, not a flag, and "done" means something different for each kind of
copy. Close the request when every row of the inventory has its own evidence:

| Kind of copy | Evidence that it is done |
|---|---|
| Serving stores: cache, search, feature lookups, APIs, audiences | a probe for the subject returns nothing |
| Derived data: indexes, aggregates, segments, training sets | rebuilt or purged after the request |
| Immutable storage: raw files, history tables, logs | erased by the physical deadline, or key destroyed |
| Every ingest path: consumers, backfills, restores | the subject is on the suppression list, and a restore drill showed it applied |
| External tools: SaaS syncs, partner copies | the receiving system acknowledged the deletion |

A copy whose status is unknown keeps the request open. "Command published" is not evidence for any
row.

## Review checklist

- [ ] The deletion handler does not mark a request complete on publish; it tracks each copy
- [ ] The copy inventory includes caches, search, feature stores, SaaS syncs, exports and logs
- [ ] A durable suppression list, keyed by token or keyed hash, is checked at every ingest path
- [ ] Downstream writes cannot resurrect a subject erased after the record was written
- [ ] Anonymised outputs are assessed on joinable quasi-identifiers, not masked columns alone
- [ ] "Unreachable" and "physically erased" have separate deadlines and checks
- [ ] Legal holds carry owner, scope, reason and review date
- [ ] Erasure evidence contains no personal data

---

*Synthesized from TechCraft's Data Architecture series, part P18
([collection](https://www.patreon.com/collection/2451327)). From the post: the deleted customer still
receiving marketing email, the inventory of downstream copies, security versus privacy versus
lifecycle, resurrection through late events and backfills with a monotonic deletion rule and a
suppression ledger, re-identification through unmasked join keys, logical inaccessibility versus
physical erasure with separate targets, patterns for immutable storage, legal holds without an
expiry, and closing a deletion request only on acknowledgements, probes, rebuilt derivatives, active
suppression and a restore drill, with suppression applied at every processing boundary and audit
evidence that holds no personal data. This repository's: the handler example, the per-copy evidence
table, the keyed suppression list, consumer-scoped tokens, and the checklist. The post's monotonic
deletion rule, state machine and closing record are in images that were not read.*

# Data Contracts

**Rule: a schema check proves the payload still parses. It does not prove any consumer still
computes the right answer.** A dataset or topic that other teams read needs a contract covering
meaning, quality, freshness and ownership, not just shape. Every change must be checked against how
consumers actually use the data.

Part of the data-architecture set: [analytics on the production database](analytics-on-production-database.md) ·
[analytics pipeline correctness](analytics-pipeline-correctness.md) ·
[analytics semantics](analytics-semantics.md) ·
[change data capture](change-data-capture.md) · [raw data landing zone](raw-data-landing-zone.md) ·
[tables on object storage](tables-on-object-storage.md) ·
[federated data access](federated-data-access.md) · **data contracts** (this file) ·
[stream processing](stream-processing.md) ·
[versioned metrics](versioned-metrics.md) · [data quality checks](data-quality-checks.md) ·
[deletion across copies](deletion-across-copies.md) · [ML training data](ml-training-data.md)

Related: [event schema evolution](event-schema-evolution.md) covers keeping a stored event history
readable; [API contracts](api-contracts.md) covers request/response breakage. This lesson is about
datasets and streams shared across team boundaries.

## Contents

- [The anti-pattern](#the-anti-pattern)
- [Why development hides it](#why-development-hides-it)
- [Changes that pass the registry and still break](#changes-that-pass-the-registry-and-still-break)
- [What the contract has to say](#what-the-contract-has-to-say)
- [Retiring a version](#retiring-a-version)
- [Review checklist](#review-checklist)

## The anti-pattern

```diff
 // shipment event, producer side
 enum DeliveryState {
   IN_TRANSIT = 1;
   DELIVERED  = 2;
   RETURNED   = 3;
+  HANDED_TO_LOCKER = 4;   // parcel in a pickup locker, customer not yet collected
 }
```

The schema registry accepts it: the change is additive and backward compatible. Downstream, nothing
crashes, and every consumer still produces a wrong number:

```sql
-- on-time delivery report
SELECT carrier, AVG(CASE WHEN state = 'DELIVERED' THEN 1 ELSE 0 END) AS delivered_rate ...
-- courier payout job
... WHERE state IN ('DELIVERED', 'RETURNED')          -- locker drops: courier unpaid
-- cleansing step
CASE WHEN state IN (<known values>) THEN state ELSE 'OTHER' END   -- new value vanishes into OTHER
```

## Why development hides it

- **The producer's tests use the producer's code.** Nobody runs the consumers' filters, joins and
  `CASE` branches against the new value before release.
- **Compatibility tooling checks bytes, not branches.** "Backward compatible" means old data
  decodes under the new schema. It says nothing about old *logic* reading new data.
- **Consumers are invisible.** The catalog lists who registered; the notebook, the CSV export and
  the other team's dbt model that query the table directly are not listed.
- **The wrong figure looks plausible.** A delivery rate that drops four points is a business story,
  not an alert.

## Changes that pass the registry and still break

**An added value is misrouted, not rejected.** Exhaustive matching that throws on unknown values is
the loud failure; see [API contracts](api-contracts.md#three-breakages-that-pass-every-schema-check).
The quiet one is more common in data. Equality filters exclude the new value, `ELSE` branches absorb
it, and cleansing jobs remap it to `OTHER`. A fallback keeps the pipeline running and hides the
value in the aggregate at the same time. So a fallback needs a counter: the number of rows that took
it, alerted when it is above zero.

**Format behaviour differs, and none of it is a business decision.** An Avro reader that meets an
enum symbol not in its schema fails, unless the reader schema declares an enum `default`, which
then silently substitutes it. Protobuf proto3 enums are open: the unknown number is kept and
surfaces as an unrecognised value. proto2 closed enums move it to unknown fields and read the field
as its default. In JSON, mapping is up to each reader. Whatever the format does, it is not "what the
payout job should do with a locker drop".

**An added column breaks positional consumers.** `SELECT *` into a fixed-column table, `INSERT`
without a column list, and CSV exports read by column index all shift or fail when a column appears.
Consumers must name the columns they use.

**Meaning moves under a stable type.** A nullable `refund_reason` where null once meant "no refund"
starts meaning "not yet classified". A `delivered_at` begins to be filled with the promised date
at order time and overwritten later. The type is unchanged and every check passes. A changed
meaning gets a new field; it never reuses the old one (see
[event schema evolution](event-schema-evolution.md#shape-changes-and-meaning-changes)).

## What the contract has to say

Keep it in the producer's repository, versioned with the code that emits the data, and checked in
CI. Beyond the schema it states:

- **Meaning per field:** unit, currency, time zone, what null means versus zero or empty, the grain
  of a row, and which business event creates it.
- **Closed or open value sets.** For each enum, whether consumers must handle values not yet listed,
  and what the producer promises before adding one: notice and a sample.
- **Quality rules** that run on the producer side before publication: uniqueness at the grain,
  referential checks, and reconciliation totals where money is involved. This uses the same gate
  as [analytics pipeline correctness](analytics-pipeline-correctness.md).
- **Freshness and delivery:** how stale data may get, ordering guarantees, late-data policy,
  retention.
- **Owner and consumers:** a producing team that answers for it, and consumers that register what
  they read. Registration feeds impact analysis; it does not grant a veto. A contract that lets any
  single consumer block every change freezes the producer.
- **The published surface.** Fields not in the contract are internal and may change without notice.
  Consumers build only on published fields.

A contract change is reviewed like an API change. The producer's CI runs registered consumers'
example queries or contract tests against sample data that contains the new value or field.

## Retiring a version

Unlike an event store, a shared table or topic can actually drop its old version. The proof that it
is safe comes from observation, not from the catalog:

1. Find readers from **query logs and topic consumer groups**, not only from registrations.
   Lineage parsed statically from SQL is a starting point, not an inventory. It draws false edges,
   linking every table a job reads to every table it writes, and it misses edges that run through
   dynamic SQL, temporary tables or Python and Scala code. Compare declared lineage with what was
   actually read over recent months. Some consumers are outside the platform entirely: manual
   CSV downloads, BI extracts, spreadsheets, reverse-ETL syncs to SaaS tools. State which of those
   you can see and which you are assuming, and ask the owners of critical consumers to confirm
   the change on record.
2. Publish the new version **alongside** the old one, through an adapter view or parallel topic.
   Write both only if a reconciliation between them runs and a rollback is planned. Otherwise
   dual-writing doubles the places where data can diverge.
3. Move consumers one by one, watching fallback counts, rejected rows and reconciliation totals.
4. Remove the old version only after **measured reads of it have been zero** for a full business
   cycle, including month-end jobs that run once a month.

Without step 4, v1, v2 and v3 run in parallel for good, each one a separate thing to keep correct.

## Review checklist

- [ ] Shared datasets and topics have a contract in the producer repo, checked in CI
- [ ] The contract states unit, time zone, null semantics, grain and the creating event per field
- [ ] Each enum is declared open or closed; adding a value comes with notice and a sample
- [ ] Every fallback for unknown values (`ELSE`, `OTHER`, default) increments an alerted counter
- [ ] Consumers name their columns; no `SELECT *` or positional reads of shared data
- [ ] A changed meaning gets a new field, never the existing one
- [ ] Consumers are found from query logs and consumer groups, not only registrations
- [ ] Static lineage is checked against runtime reads; exports outside the platform are listed
- [ ] Old versions are removed only after measured zero reads over a full business cycle
- [ ] Dual-writes, if any, have reconciliation and a rollback plan

---

*Synthesized from TechCraft's Data Architecture series, parts P12 and P17
([collection](https://www.patreon.com/collection/2451327)). From the posts: schema versus contract,
the silently misrouted new enum value with consumers diverging, compatibility being directional and
layered (structural, behavioural, semantic), meaning changes under a stable type, what a contract
contains beyond schema, producer and consumer obligations, the consumer-veto risk, retiring on
measured zero reads, and dual-write only with reconciliation and rollback (P12), and static-parser
false and missing lineage edges, declared versus runtime lineage, consumers outside the warehouse,
and recorded acknowledgement from critical consumers (P17). This repository's: the
shipment example, the fallback counter, the Avro and Protobuf behaviour as stated here, positional
consumers, the business-cycle rule, and the checklist.*

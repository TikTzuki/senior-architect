# Raw Data Landing Zone

**Rule: decide per field what may cross into the analytics boundary, and keep what crosses
replayable.** Landing everything spreads secrets and personal data to every analyst and backup;
landing only aggregates throws away the evidence you need when a definition changes.

Part of the data-architecture set: [analytics on the production database](analytics-on-production-database.md) ·
[analytics pipeline correctness](analytics-pipeline-correctness.md) ·
[analytics semantics](analytics-semantics.md) ·
[change data capture](change-data-capture.md) · **raw data landing zone** (this file) ·
[tables on object storage](tables-on-object-storage.md) ·
[federated data access](federated-data-access.md) ·
[data contracts](data-contracts.md) · [stream processing](stream-processing.md) ·
[versioned metrics](versioned-metrics.md) · [data quality checks](data-quality-checks.md) ·
[deletion across copies](deletion-across-copies.md) · [ML training data](ml-training-data.md)

## Contents

- [The anti-pattern](#the-anti-pattern)
- [Why development hides it](#why-development-hides-it)
- [Two opposite failures](#two-opposite-failures)
- [Placing each transformation](#placing-each-transformation)
- [What makes landed data replayable](#what-makes-landed-data-replayable)
- [Review checklist](#review-checklist)

## The anti-pattern

```python
# "ELT: load everything, model later"
for event in source.read_changes():
    raw_bucket.put(f"payments/{event.id}.json", json.dumps(event.payload))  # whole payload
# granted: role analytics_read → raw_bucket/*   (40 people, 3 BI tools, 1 notebook cluster)
```

The payload carries whatever the producing service put in it: a customer email, an IP address, a
card fingerprint, and one day a provider API secret that a developer logged into a metadata field.
All of it is now readable by everyone with analytics access, copied into backups, query result
caches and extracts.

The opposite version is just as common: transform in flight to a daily aggregate, load only the
aggregate, and delete the source rows to save storage.

## Why development hides it

- **Fixtures contain no real secrets or personal data**, so nothing sensitive is visibly flowing.
- **One engineer has access**, so "who can read the raw zone" is never a question.
- **Definitions have not changed yet.** Nobody has asked to recompute last year under a new rule,
  so the missing line-level history is not missed.
- **Nothing is malformed.** Every test event parses, so nobody decides what happens to the one
  that does not.

## Two opposite failures

**Over-landing.** Everything that crosses the boundary inherits the analytics platform's access
model, which is broad by design, and its copy count, which grows quietly. A leaked secret there
cannot be "deleted back": it has been read, cached and backed up, and the only fix is rotating
it. Personal data landed raw widens the scope of every erasure request to the lake, its backups
and every extract made from it; see [data-retention-and-history](data-retention-and-history.md).

**Under-landing.** Keeping only pre-aggregated results makes the first definition permanent.
When finance changes how refunds count, when a new metric needs a field that was dropped, or when
an auditor asks for the transactions behind a total, there is nothing to recompute from. The cost
of storage saved is paid later as numbers that cannot be explained or corrected.

## Placing each transformation

Ask of each transformation whether the harm is the data *existing* downstream, or the data being
*interpreted* wrongly downstream.

- **Harm by existence: transform before the boundary.** Secrets and credentials are dropped.
  Personal identifiers that analysts need only for joining are replaced with tokens. Payloads
  that are too large to be worth moving are trimmed. This runs in the source's trust zone, before
  anything is written outside it.
- **Harm by interpretation: transform after landing.** Deduplication, joins across sources,
  currency conversion and business metrics change as understanding changes. They belong where
  they can be re-run from landed data.
- **Heavy work that would starve the warehouse** can run on a separate engine before loading;
  that is a cost and isolation decision, not a correctness one.

Two details that decide whether the boundary actually holds:

- **Allowlist, not denylist.** Extract an explicit list of fields. A filter that removes known
  sensitive keys lets through the next sensitive field someone adds to the payload.
- **Tokenize with a keyed function.** A plain hash of an email is reversible by hashing candidate
  emails. Use a keyed HMAC (or a token vault) so tokens join consistently but cannot be inverted
  without the key, which stays in the source zone.

## What makes landed data replayable

Raw data earns its storage only if a pipeline can rebuild outputs from it and prove the result.
That needs, for every landed batch:

- **Its source position and load time**, so a rebuild knows exactly what it covers
- **Immutability or explicit versions**, so a rebuild reads what the original run read
- **The schema as it was at landing**, because the source schema will have moved on
- **Counts and checksums**, so a partially written batch is detectable
- **An owner, a purpose and a retention period**, after which it is deleted, not kept by habit
- **Access that expires.** Temporary grants to sensitive zones, for an investigation or a
  contractor, carry an end date and are revoked automatically; a shared role with no expiry is how
  read access to personal data outlives the reason it was granted

**Quarantine without losing count.** Malformed records should neither crash the pipeline nor
disappear. Route them to a quarantine area with a reason, and enforce the balance
`input = accepted + quarantined` per batch. A batch where those do not add up has lost data,
whatever its status says. Alert on the quarantine *rate*, since a schema change upstream shows up
as a sudden jump.

**Replay against pinned inputs.** A recomputation is only comparable to the original if it uses
the same inputs: the landed partitions, the transformation code version, and the version of any
reference data such as exchange rates or tax tables, which change after the fact. Write the result
beside the live data, reconcile it, and switch consumers over atomically, as described in
[event-replay-and-projection-rebuild](event-replay-and-projection-rebuild.md). Replaying in place
over live tables shows readers a mix of old and new logic, and duplicates rows if it fails midway.

## Review checklist

- [ ] Extraction projects an explicit allowlist of fields; nothing lands "whole payload"
- [ ] Secrets and credentials are removed before data leaves the source's trust zone
- [ ] Personal identifiers needed for joins are tokenized with a keyed function or vault
- [ ] Line-level data is kept (governed) rather than only aggregates, when definitions may change
- [ ] Landed batches record source position, load time, schema version, counts and checksums
- [ ] Raw zones have an owner, a purpose, least-privilege access and an enforced retention period
- [ ] Temporary access to sensitive data has an expiry and is revoked automatically
- [ ] Malformed records go to quarantine with a reason; `input = accepted + quarantined` is checked
- [ ] Replays pin data partitions, code version and reference-data version
- [ ] Replays write beside live data and switch atomically after reconciliation

---

*Synthesized from TechCraft's Data Architecture series, parts P5 and P10
([collection](https://www.patreon.com/collection/2451327)). From the posts: the leaked provider
secret in a "load everything" raw zone, the opposite loss of signal from aggregating and deleting
raw data, deciding transformation placement per transformation, dropping secrets and tokenizing PII
before loading, quarantine with a count balance, the properties of governed raw data, and replay
from pinned inputs into a shadow partition with an atomic switch (P5), and temporary access that
outlived its purpose (P10). This repository's: the
existence-versus-interpretation test, allowlist extraction, keyed tokenization, reference-data
versioning as a replay input, and the checklist.*

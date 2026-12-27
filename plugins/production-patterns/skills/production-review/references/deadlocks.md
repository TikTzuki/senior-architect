# Deadlocks

**Rule: every deadlock is two transactions taking the same locks in opposite orders.** Acquire locks
in one global order to make them rare, and retry the victim the database kills, because it has
already rolled it back cleanly.

Related: [locks & long transactions](lock-contention.md) for contention in general,
[transaction isolation](transaction-isolation.md) for retrying serialization failures,
[optimistic vs pessimistic locking](optimistic-vs-pessimistic-locking.md).

## Contents

- [The anti-pattern](#the-anti-pattern)
- [Why development hides it](#why-development-hides-it)
- [Deadlock is not a bug](#deadlock-is-not-a-bug)
- [Deadlock: always the same cause](#deadlock-always-the-same-cause)
- [Seeing them](#seeing-them)
- [Review checklist](#review-checklist)

## The anti-pattern

```python
def transfer(from_id, to_id, amount):
    with db.transaction():
        db.execute("UPDATE accounts SET balance = balance - ? WHERE id = ?", amount, from_id)
        db.execute("UPDATE accounts SET balance = balance + ? WHERE id = ?", amount, to_id)
```

A transfer from A to B locks A, then B. A transfer from B to A running at the same moment locks B,
then A. Each now waits for the other. The database breaks the cycle by killing one, and this code
reports the killed transfer to the user as a server error, although re-running it would succeed.

## Why development hides it

The two opposite transfers must overlap within a few milliseconds. Tests run one request at a time,
and manual testing never sends A→B and B→A together, so the opposite orderings never meet. Under
production concurrency they meet daily, at a rate that grows with traffic on the busiest accounts.

## Deadlock is not a bug

Worth stating plainly, because teams treat a deadlock as a defect to eliminate: **a deadlock is the
price of concurrency, and the database resolving it is correct behaviour.** The engine detects the
cycle and kills one transaction precisely so the other can proceed — without that, both would wait
forever.

So the goal is not zero deadlocks. It is (a) reduce their frequency by ordering lock acquisition,
and (b) **always retry the victim**, because the database has already rolled it back cleanly. Code
that surfaces `40P01` to the user as an error is treating a survivable event as a failure.

## Deadlock: always the same cause

Two transactions acquire the same locks in opposite orders:

```
T1: lock account A ──▶ wants B
T2: lock account B ──▶ wants A     both wait forever; the database kills one
```

Every deadlock is this, however it is dressed up. The fix is correspondingly simple:

**Acquire locks in a consistent, globally defined order.** For a transfer between accounts, lock
the lower ID first regardless of which is sender:

```python
first, second = sorted([from_id, to_id])
db.execute("SELECT ... FROM accounts WHERE id IN (?,?) ORDER BY id FOR UPDATE", first, second)
```

Sources of accidental inconsistent ordering worth checking in review:

- A multi-row `UPDATE ... WHERE id IN (...)` — row order follows the plan, not your list. Add
  `ORDER BY` to a preceding `SELECT ... FOR UPDATE` to pin it.
- Foreign keys taking locks on the parent row you did not mention.
- A trigger touching a second table you did not know about.
- Two code paths that update the same pair of tables in opposite order.

Deadlocks cannot be eliminated entirely, so **retry on `40P01` regardless** — the database has
already rolled one transaction back, and re-running it usually succeeds.

## Seeing them

PostgreSQL logs every deadlock it resolves with both statements and the locks each waited for,
which usually names the two code paths directly. `pg_stat_database.deadlocks` counts them per
database; alert on the rate rather than on single events. On MySQL, `SHOW ENGINE INNODB STATUS`
prints the latest deadlock with both transactions' lock sets. A rising rate after a release points
at a new code path that takes the same locks in a different order.

## Review checklist

- [ ] Multi-row locks are acquired in a deterministic order (sorted key, explicit `ORDER BY`)
- [ ] Multi-row `UPDATE`s are preceded by an ordered `SELECT ... FOR UPDATE` where order matters
- [ ] Foreign keys and triggers that take extra locks are known for hot tables
- [ ] Code paths that update the same tables do so in the same order
- [ ] Deadlocks (`40P01`) are retried with the full transaction re-run, with a bounded retry count
- [ ] The deadlock rate is monitored, and the logged statements are reviewed when it rises

---

*Originally written from established practice, then reconciled against TechCraft's Database
Internals series ([collection](https://www.patreon.com/collection/2115129)). The "deadlock is the
price of concurrency, not a bug" framing comes from that series. The transfer example, the
monitoring notes and the checklist are this repository's. Split out of
[locks & long transactions](lock-contention.md).*

# Database Internals — The Make-or-Break Domain at 25–30 LPA

> [!WARNING]
> At senior backend interviews in product companies (25–30 LPA), database internals are not optional knowledge. They are the primary filter. Candidates who survive rounds 3 and 4 are those who can reason from first principles — not recite definitions.

---

## Why Interviewers Probe Database Depth

Senior engineers own production systems. A wrong index choice, a misconfigured isolation level, or a sharding strategy that creates hotspots — these are not academic mistakes. They cause outages, data corruption, and financial loss. Interviewers at companies like Razorpay, Zepto, Meesho, PhonePe, Cred, Coinbase, and Swiggy are specifically looking for candidates who have felt this pain and reasoned through it.

The difference between a 15 LPA offer and a 28 LPA offer often comes down to one question: **"Walk me through how you'd investigate a slow query in production."** The depth of your answer determines which band you land in.

---

## What Gets Tested at Senior Level

| Topic | Surface-level (Junior) | Deep-level (Senior Target) |
|---|---|---|
| Indexes | "Use an index to speed up queries" | B+ Tree structure, selectivity, composite column ordering, covering indexes, EXPLAIN plan reading |
| Transactions | "ACID properties" | MVCC implementation, isolation level anomalies, lock escalation, deadlock scenarios |
| Partitioning | "Split large tables" | Partition pruning internals, global vs local indexes, shard key hotspots, cross-shard query cost |
| Replication | "Master-slave setup" | WAL shipping, replication lag impact on read-your-writes, synchronous vs async tradeoffs |
| CAP / ACID | "Can't have all three" | PACELC, 2PC blocking problem, consistency model spectrum, real system placement |

---

## Module Index

| # | File | Core Concepts | Estimated Interview Weight |
|---|---|---|---|
| 01 | [Indexing & Query Optimization](./01-indexing-optimization.md) | B+ Tree, EXPLAIN ANALYZE, composite indexes, covering indexes, statistics | Very High |
| 02 | [Isolation Levels & Locking](./02-isolation-levels-locks.md) | MVCC, anomalies, deadlocks, SELECT FOR UPDATE, advisory locks | Very High |
| 03 | [Partitioning & Replication](./03-partitioning-replication.md) | Range/hash/list partitioning, sharding, streaming replication, lag | High |
| 04 | [CAP, ACID, BASE](./04-cap-acid-base.md) | CAP theorem, PACELC, 2PC, consistency models, system placement | High |

---

## Confidence Milestones

Before your interview, you should be able to do each of the following without notes:

**Indexing**
- [ ] Sketch a B+ Tree and explain a range scan on it
- [ ] Given a query, identify whether the composite index `(a, b, c)` will be used
- [ ] Read a PostgreSQL `EXPLAIN ANALYZE` output and identify the bottleneck
- [ ] Explain index bloat and when to run `REINDEX CONCURRENTLY`

**Isolation & Locking**
- [ ] Write a SQL scenario demonstrating write skew
- [ ] Explain how MVCC avoids read-write conflicts without locking
- [ ] Describe a payment processing deadlock and how to prevent it
- [ ] Distinguish `SELECT FOR UPDATE` from `SELECT FOR SHARE` with a real use case

**Partitioning & Replication**
- [ ] Design a monthly range-partitioned table with pruning
- [ ] Explain the read-your-writes problem and two solutions
- [ ] Explain why consistent hashing reduces shard rebalancing cost

**CAP / ACID**
- [ ] Place PostgreSQL, Cassandra, DynamoDB, and Redis on the CAP triangle with justification
- [ ] Explain why 2PC blocks on coordinator failure
- [ ] Give a real business scenario where eventual consistency is acceptable and one where it is not

---

> [!TIP]
> Work through each module in order. Isolation levels build on indexing knowledge (MVCC uses index-like structures). CAP theory builds on replication. Do not skip to the end.

---

## Preparation Strategy

**Week 1 — Foundations:** Complete modules 01 and 02. Run every SQL example in a local PostgreSQL instance. Read actual EXPLAIN ANALYZE output.

**Week 2 — Scale:** Complete modules 03 and 04. Draw architecture diagrams. Practice explaining 2PC failure modes out loud.

**Week 3 — Integration:** Practice the 8–10 interview questions per module without looking at answers. Time yourself. Record and listen back.

---

> [!NOTE]
> This is not a PostgreSQL tutorial. This is a production-engineer's reference. The goal is not familiarity — it is mastery sufficient to defend architectural decisions under pressure from a principal engineer interviewer.

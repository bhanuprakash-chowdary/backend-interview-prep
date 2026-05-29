# CAP Theorem, ACID, BASE & Consistency Models

> [!WARNING]
> System design rounds at 25–30 LPA companies always probe whether you understand CAP beyond the acronym. "You can only have 2 of 3" is the wrong answer — it misrepresents what CAP actually says. Know the theorem precisely, know its limitations, and be ready to place real systems correctly on the consistency spectrum.

---

## 1. ACID Properties — Beyond the Acronym

ACID is not just a checklist. Each property has a specific implementation mechanism. Interviewers who know databases will ask how each is implemented.

### Atomicity — All-or-Nothing

Not just crash recovery. Atomicity means that within a transaction, either ALL statements succeed and commit, or the entire transaction is rolled back — even if rollback is triggered mid-transaction by application logic.

```sql
-- All three updates succeed or none do
BEGIN;
UPDATE accounts SET balance = balance - 500 WHERE id = 1;  -- deduct
UPDATE accounts SET balance = balance + 500 WHERE id = 2;  -- credit
INSERT INTO transfers(from_id, to_id, amount, ts) VALUES (1, 2, 500, NOW());
COMMIT;
-- If any statement fails: entire transaction is rolled back
-- Account balances remain unchanged, no transfer record exists
```

**Implementation:** PostgreSQL uses an **undo log** (stored as old row versions in the heap via MVCC). On rollback, the transaction's changes are made invisible by marking `xmax` with the transaction's XID. No physical undo is needed — MVCC already keeps old versions.

### Consistency — Application-Defined Invariants

> [!NOTE]
> The C in ACID is the least well-defined. It does NOT mean "strong consistency" in the distributed systems sense. It means: a transaction must leave the database in a state that satisfies all defined constraints and invariants.

The database enforces: `NOT NULL`, `UNIQUE`, `CHECK`, `FOREIGN KEY` constraints. The database does NOT enforce application-level invariants like "a user cannot spend more than their credit limit" — the application must enforce that in transaction logic.

```sql
-- Database-enforced consistency
ALTER TABLE orders ADD CONSTRAINT positive_total CHECK (total > 0);
ALTER TABLE order_items ADD CONSTRAINT fk_order FOREIGN KEY (order_id) REFERENCES orders(id);

-- Application-enforced consistency (DB cannot know about this rule):
-- "An order can only be cancelled if it was placed within the last 24 hours"
-- Must be checked in application code within the transaction
```

### Isolation — What We Covered in Module 02

Isolation ensures concurrent transactions do not see each other's intermediate states. The isolation level determines how strictly this is enforced. In PostgreSQL, isolation is implemented via MVCC — transactions see snapshots, not live data.

### Durability — Surviving Crashes

A committed transaction must survive system crashes. When the database returns `COMMIT` to the application, the data is persistent.

**Implementation: Write-Ahead Logging (WAL)**

```
Every change is first written to the WAL (a sequential append-only log on disk)
BEFORE being applied to the actual data files.

On commit:
1. WAL record is written and fsync'd to disk (WAL segment file)
2. Commit record written to WAL
3. Application receives COMMIT acknowledgment
4. Data pages may still be only in memory (buffer cache) — written later

On crash recovery:
1. PostgreSQL finds the last checkpoint in WAL
2. Replays WAL records forward — reapplies all committed transactions
3. Rolls back uncommitted transactions (using MVCC visibility rules)
```

```sql
-- PostgreSQL durability settings (postgresql.conf)
fsync = on                    -- ensures WAL writes reach disk (never disable in production)
synchronous_commit = on       -- wait for WAL fsync before returning COMMIT
wal_sync_method = fdatasync   -- OS-level sync method (fdatasync, fsync, open_sync)

-- Performance vs durability tradeoff:
synchronous_commit = off      -- COMMIT returns without waiting for WAL fsync
-- Risk: last ~wal_writer_delay ms (default 200ms) of transactions may be lost on crash
-- Benefit: 2-5x write throughput improvement
-- Use case: session data, non-critical logs, analytics events
```

**Group commit:** PostgreSQL batches WAL flushes across multiple concurrent transactions — one fsync covers multiple commits. Under high concurrency, this dramatically reduces the number of costly disk syncs.

### How Each ACID Property is Implemented

| Property | PostgreSQL Implementation | MySQL InnoDB Implementation |
|---|---|---|
| Atomicity | MVCC (old row versions = implicit undo) | Undo log (separate undo tablespace) |
| Consistency | Constraints, triggers + MVCC snapshot | Constraints + undo log |
| Isolation | MVCC snapshots + SSI for SERIALIZABLE | MVCC + next-key locking |
| Durability | WAL (redo log) + fsync + group commit | InnoDB redo log + doublewrite buffer |

---

## 2. CAP Theorem — What It Actually Says

**Brewer's Theorem (2000):** In the presence of a **network partition** (some nodes cannot communicate with others), a distributed data system must choose between:
- **Consistency:** Every read returns the most recent write (or an error)
- **Availability:** Every request receives a response (not necessarily the latest data)

> [!NOTE]
> The C in CAP means "linearizability" — not just eventual consistency. It means: if write W completes, every subsequent read (from any node) reflects W. This is much stronger than ACID's Consistency.

> [!WARNING]
> **Common misstatement:** "You can only have 2 of 3 properties." The actual claim is: **during a network partition, you must sacrifice either C or A.** When there is no partition, a system can provide both consistency and availability. CAP says nothing about normal operation.

### The Real CAP Tradeoff

```
Normal operation (no partition):     Consistent AND Available ✓

Network partition occurs:
  Option 1 (CP): Refuse requests from isolated nodes → Consistent but unavailable
  Option 2 (AP): Allow requests on all nodes → Available but potentially inconsistent

There is no CA system in the presence of partitions.
"CA" means "I don't tolerate partitions" — only valid for single-server databases.
```

### CA, CP, AP — With Examples

| Category | Behavior During Partition | Examples |
|---|---|---|
| CA (single site) | No partition tolerance — single node | Traditional single PostgreSQL instance |
| CP | Refuses writes/reads from isolated nodes to maintain consistency | ZooKeeper, etcd, HBase, CockroachDB |
| AP | Continues serving requests, may return stale data | Cassandra, DynamoDB (eventually consistent), CouchDB |

```
CA systems are not distributed databases — they're single-server.
In a real distributed system, you ALWAYS have to handle partitions.
CA is not a meaningful category for multi-node systems.
```

---

## 3. PACELC — The More Useful Model

CAP only addresses behavior during partition. **PACELC** (Daniel Abadi, 2012) extends it:

**P**artition → choose **C** (consistency) or **A** (availability)  
**E**lse (normal operation) → choose **L** (latency) or **C** (consistency)

The PACELC insight: even without a partition, replicating data to multiple nodes introduces a tradeoff between latency (respond quickly before all nodes confirm) and consistency (wait for all nodes to confirm before responding).

| System | Partition behavior | Normal behavior | Classification |
|---|---|---|---|
| DynamoDB (default) | AP: returns stale data | EL: low latency, eventual consistency | AP/EL |
| DynamoDB (strong consistent) | CP | EC | CP/EC |
| Cassandra (quorum reads) | CP | EC | CP/EC |
| Cassandra (eventual) | AP | EL | AP/EL |
| PostgreSQL (single) | CA (no partition) | EC (synchronous) | CA/EC |
| CockroachDB | CP | EC | CP/EC |
| MySQL (async replica) | AP | EL | AP/EL |

> [!TIP]
> In system design interviews, use PACELC instead of CAP when discussing distributed databases. It shows deeper understanding and gives a more complete picture — especially relevant for systems like DynamoDB where normal operation tradeoffs (read latency vs consistency) are the primary design concern.

---

## 4. BASE — The AP Alternative to ACID

**BASE = Basically Available, Soft state, Eventually consistent**

Coined as the antithesis of ACID for AP distributed systems:

| Property | Meaning |
|---|---|
| **B**asically Available | System appears to work — may return stale or partial results, but does not fail |
| **S**oft state | System state may change over time even without new inputs (convergence in progress) |
| **E**ventually consistent | Given no new updates, all replicas will converge to the same value — eventually |

### BASE vs ACID

| Dimension | ACID | BASE |
|---|---|---|
| Consistency guarantee | Strong (transactions fully isolated) | Eventual (replicas converge over time) |
| Availability | May sacrifice availability for consistency | Prefers availability over consistency |
| Transaction support | Full multi-row, multi-table transactions | Usually single-row or limited transactions |
| Performance model | Strong guarantees = higher latency | Weak guarantees = lower latency |
| Use cases | Financial, inventory, booking, payroll | Social feeds, activity logs, caches, analytics |
| Examples | PostgreSQL, MySQL, Oracle | Cassandra, DynamoDB, Redis |

### How "Eventual" is Eventual?

Eventual consistency does not specify a time bound. In practice:
- Same-datacenter replication: milliseconds (near-real-time)
- Cross-region async replication: tens of milliseconds to seconds
- Cassandra default: milliseconds in healthy cluster; seconds during node failures
- "Eventual" under failure: could be minutes or longer until a failed node recovers

**Bounded staleness** (DynamoDB, Cosmos DB): offer a stronger guarantee — reads are never more than T seconds (or K versions) behind. Stronger than pure eventual, weaker than strong consistency.

---

## 5. Consistency Models Spectrum

From strongest to weakest:

```
STRICT LINEARIZABILITY (strongest)
   ↓  Every read reflects the most recent write, globally ordered
   ↓  As if all operations execute on a single processor in real time

SEQUENTIAL CONSISTENCY
   ↓  All nodes see operations in the same order, but that order need not
   ↓  match real time — a read might reflect a write from "the past" of
   ↓  the global clock but consistent with all observed orderings

CAUSAL CONSISTENCY
   ↓  Causally related operations seen in causal order by all nodes
   ↓  Unrelated (concurrent) operations may be seen in different orders
   ↓  "If you saw my message, you see everything I saw before sending it"

READ-YOUR-WRITES (client monotonic)
   ↓  A client always sees its own writes — even if other clients don't yet
   ↓  Most applications expect this as a minimum

MONOTONIC READS
   ↓  A client never sees data go backwards — once you read version V,
   ↓  you won't read a version older than V in a subsequent read

EVENTUAL CONSISTENCY (weakest guarantee)
   ↓  No ordering guarantees except that all replicas will converge
   ↓  A client may see stale or out-of-order reads
```

### Consistency Models vs Use Cases

| Model | Use Case | Example Systems |
|---|---|---|
| Linearizability | Distributed locks, leader election, financial balances | etcd, ZooKeeper, CockroachDB |
| Sequential | Distributed counters where order matters | Custom with vector clocks |
| Causal | Social media (replies after posts, comments after articles) | MongoDB causal sessions |
| Read-your-writes | Any user-facing write → read flow | Most web apps (handled at routing layer) |
| Monotonic reads | Pagination, streaming feeds | Most apps (sticky replica routing) |
| Eventual | Activity logs, like counts, recommendations | Cassandra, DynamoDB |

---

## 6. Real System Examples — Placed on the Spectrum

### PostgreSQL

**Single instance:** Full ACID, linearizable (single-threaded commit), CA on the CAP triangle.

**With streaming replication + async replica reads:**
- Writes: consistent (go to primary)
- Reads from replica: eventually consistent (replication lag)
- Classification: CP for primary operations, AP for replica reads
- PACELC: CA/EC (no real partition tolerance in single-primary setup)

### Cassandra

**Architecture:** Peer-to-peer, no single primary. Tunable consistency via quorum reads/writes.

```
Consistency level ONE: read from any one replica
→ Fast, stale possible (AP, eventual consistency)

Consistency level QUORUM: read from majority (floor(N/2)+1)
→ Slower, consistent if write was quorum too (CP)

Consistency level ALL: read from all replicas
→ Slowest, strongly consistent, unavailable if any node down
```

PACELC classification: AP/EL by default. Can be CP/EC with QUORUM.

### DynamoDB

**Eventually consistent reads (default):** Any replica responds → AP, low latency.

**Strongly consistent reads (option):** Routes to leader replica → CP, higher latency.

**Transactions (TransactWriteItems/TransactGetItems):** ACID across items, uses 2-phase locking. At additional cost.

**PACELC:** AP/EL by default. CP/EC with strong consistency. Transactions: CP/EC.

### Redis

**Standalone:** Not distributed — single-threaded operations are atomic, consistent.

**Redis Sentinel (High Availability):** AP — during failover, there's a window where the elected primary might not have all data from the old primary. Writes to the old primary before failover detection are lost.

**Redis Cluster:** AP with hash slot routing. During partition, partitioned nodes may serve stale data.

**PACELC:** AP/EL — prioritizes availability and low latency. Not suitable for data that cannot tolerate loss.

### Kafka

**Partition leader election:** CP — uses controller (ZooKeeper or KRaft) for consensus on leader election. During partition, ISR (In-Sync Replicas) list determines who can become leader.

**Producer acknowledgments:**
```
acks=0: fire and forget → AP, may lose messages
acks=1: leader ack → partial durability
acks=all: all ISR replicas ack → CP, durable
```

---

## 7. When to Choose What

| Business Scenario | Consistency Requirement | Recommendation |
|---|---|---|
| Payment debit/credit | Strong — no lost updates, no phantom reads | PostgreSQL SERIALIZABLE or SELECT FOR UPDATE |
| Bank account balance read | Strong — cannot show stale balance to user | Read from primary, never from replica |
| E-commerce inventory deduction | Strong for last item; eventual OK for abundance | Atomic UPDATE with CHECK, pessimistic lock |
| Social media like count | Eventual — off by a few is fine | Cassandra or Redis counter, eventual consistency |
| User's own post visible immediately | Read-your-writes | Route own post reads to primary briefly |
| Friend's activity feed | Eventual — slight staleness OK | Replica reads, async fan-out |
| Flight seat availability display | Strong for booking, eventual for display | Show from replica; book via serializable tx |
| Session/cart data | Read-your-writes minimum | Redis or sticky replica session |
| Analytics/reporting | Eventual — slight lag fine | Replica or analytical store (Redshift, BigQuery) |
| Distributed lock | Linearizable — must be globally unique | Redis Redlock (with caveats) or etcd |

> [!TIP]
> In interviews, do not say "use eventual consistency for scalability." Always frame it as: "The business tolerance for inconsistency in this specific case is X because Y. Given that, eventual consistency is acceptable because Z." Show that it's a deliberate tradeoff, not laziness.

---

## 8. Two-Phase Commit (2PC)

2PC achieves distributed atomicity — ensuring a transaction spanning multiple databases/services either commits on all nodes or rolls back on all nodes.

### The Protocol

```
Participants: Node A (payment-db), Node B (inventory-db), Node C (notification-db)
Coordinator: Transaction manager

Phase 1 — Prepare:
  Coordinator → "PREPARE" → Node A
  Coordinator → "PREPARE" → Node B
  Coordinator → "PREPARE" → Node C
  Each node:
    - Writes changes to its WAL/undo log
    - Acquires all necessary locks
    - Responds PREPARED (yes) or ABORT (no)

Phase 2 — Commit:
  If ALL nodes say PREPARED:
    Coordinator → "COMMIT" → all nodes → nodes commit and release locks
  If ANY node says ABORT:
    Coordinator → "ABORT" → all nodes → nodes rollback

Recovery:
  If a node crashes after PREPARE but before receiving COMMIT/ABORT:
    It holds locks indefinitely, waiting to hear from coordinator
    This is the BLOCKING problem
```

### The Blocking Problem

2PC is a **blocking protocol**. If the coordinator crashes after sending PREPARE but before sending COMMIT/ABORT:

1. All participant nodes are in PREPARED state — they have acquired locks
2. They cannot proceed without hearing from the coordinator
3. Locks are held indefinitely — the system is blocked until the coordinator recovers
4. Other transactions that need those locks are also blocked

This is why 2PC has limited availability — a coordinator failure can freeze the entire distributed transaction.

```sql
-- PostgreSQL supports 2PC via PREPARE TRANSACTION / COMMIT PREPARED
BEGIN;
-- ... operations ...
PREPARE TRANSACTION 'payment-order-12345'; -- Phase 1
-- coordinator checks all participants...
COMMIT PREPARED 'payment-order-12345';     -- Phase 2
-- or:
ROLLBACK PREPARED 'payment-order-12345';

-- In-doubt transactions (coordinator crashed after PREPARE):
SELECT * FROM pg_prepared_xacts; -- shows transactions stuck in prepared state
-- These hold locks and must be resolved manually or by recovered coordinator
```

### Why Microservices Don't Use 2PC

1. **Availability:** 2PC requires synchronous coordination — all participants must be available simultaneously. In a microservices architecture with 10+ services, the probability of all being available at the exact moment of a transaction is low.

2. **Coupling:** 2PC requires a transaction coordinator that knows about all participants — tight coupling violates service independence.

3. **Performance:** Holding locks across network calls is extremely slow. Lock hold time = 2x network RTT minimum.

4. **Operational complexity:** Handling in-doubt transactions in a distributed system is operationally brutal.

**What microservices use instead:**

| Pattern | Mechanism | Guarantee |
|---|---|---|
| Saga Pattern | Chain of local transactions + compensating transactions on failure | Eventual consistency with rollback |
| Outbox Pattern | Write to local DB + outbox table in same transaction; async relay to message broker | At-least-once delivery |
| Event Sourcing | Append-only event log as source of truth | Eventual consistency |
| Idempotent APIs | Each service accepts retries safely (via idempotency key) | At-least-once with idempotency |

---

## 9. Interview Questions

<details>
<summary><strong>Q1: "CAP says you can only have 2 of 3." Is this correct? What does CAP actually claim?</strong></summary>

**Answer:** This is an imprecise statement that misrepresents the theorem. The correct claim is:

**During a network partition, a distributed system must choose between Consistency and Availability.** Partition Tolerance is not really a choice — in any real distributed system, network partitions will occur, so the system must be designed to handle them. The actual choice is: when a partition happens, does the system refuse to answer (choosing consistency) or answer with potentially stale data (choosing availability)?

During normal operation (no partition), a system can provide both consistency and availability. The theorem says nothing about normal operation.

The "CA" category (no partition tolerance) effectively means a single-node system — not a real distributed system. Once you have multiple nodes communicating over a network, you must handle partitions.

The C in CAP specifically means **linearizability** — not just consistency in the ACID sense. It means every read reflects the most recent write globally. This is much stronger than most applications require.

**Better framing:** "During a partition, I have to choose: do I return an error (consistent but unavailable) or a potentially stale result (available but inconsistent)? The answer depends on which failure mode is more acceptable for this business case."

</details>

<details>
<summary><strong>Q2: Explain PACELC and why it is a better model than CAP for modern distributed databases.</strong></summary>

**Answer:** CAP only addresses behavior during network partitions — a relatively rare event. PACELC extends CAP to cover the common case: normal operation without partitions.

**PACELC:** If **P**artition → choose **C** or **A**. **E**lse → choose **L**atency or **C**onsistency.

The insight: even without a partition, replicating data introduces a latency-vs-consistency tradeoff. If a write must be confirmed by all replicas before returning success, it's consistent but slow. If it returns after just one replica confirms, it's fast but other replicas are momentarily inconsistent.

**Why it matters for modern databases:**

DynamoDB running normally (no partition): do you read from the closest replica immediately (low latency, possibly stale) or route to the leader and wait for confirmation (consistent, higher latency)? This is the EL vs EC choice — CAP says nothing about it.

Cassandra: even in healthy operation, quorum reads are more consistent but slower than single-replica reads. This normal-operation tradeoff is invisible in CAP.

**Classification examples:**
- DynamoDB (default): AP (partition) / EL (normal) — "AP/EL"
- PostgreSQL primary: CP (partition) / EC (normal) — "CP/EC" (synchronous writes)
- Cassandra (ONE): AP/EL; Cassandra (QUORUM): CP/EC

PACELC is more useful for system design discussions because normal-operation latency vs consistency is the primary design concern in practice — partitions are rare events.

</details>

<details>
<summary><strong>Q3: How does PostgreSQL ensure durability? What happens if the server crashes immediately after returning COMMIT?</strong></summary>

**Answer:** PostgreSQL durability is implemented via **Write-Ahead Logging (WAL)**.

Before any data modification is flushed to the data files, the change is recorded in the WAL (a sequential append-only log on disk). When `COMMIT` executes:

1. The commit record is written to the WAL buffer
2. WAL is flushed to disk via `fsync()` (if `synchronous_commit = on`, which is the default)
3. Only after the fsync completes does PostgreSQL return `COMMIT` to the client

If the server crashes immediately after returning `COMMIT`:
- The WAL flush completed before the crash — the commit record is on disk
- On restart, PostgreSQL performs crash recovery:
  1. Reads the control file to find the last checkpoint
  2. Replays WAL records from the checkpoint forward
  3. Reapplies committed transactions that hadn't been flushed to data files
  4. The committed transaction is fully recovered
- The client's data is not lost

**The risk with `synchronous_commit = off`:** PostgreSQL returns `COMMIT` without waiting for WAL fsync. In the window between the commit acknowledgment and the WAL flush (up to `wal_writer_delay = 200ms`), a crash would lose those transactions. The database remains consistent (no partial transactions) but some committed transactions disappear — the application thinks they succeeded.

</details>

<details>
<summary><strong>Q4: A payment service spans two databases (payment-db and ledger-db). How do you ensure atomicity without 2PC? What pattern do you use?</strong></summary>

**Answer:** The standard approach for microservices is the **Outbox Pattern** combined with idempotent consumers.

**Outbox Pattern:**
```sql
-- In payment-db: single local transaction (ACID)
BEGIN;
  INSERT INTO payments(id, amount, status) VALUES (uuid, 500, 'pending');
  INSERT INTO outbox(event_type, payload) VALUES (
    'PAYMENT_CREATED',
    '{"paymentId": "uuid", "amount": 500, "orderId": "order-123"}'
  );
COMMIT;
-- Payment record and outbox event are atomically committed together
-- No distributed transaction needed
```

A relay process (or CDC via Debezium) reads new outbox events and publishes them to a message broker (Kafka). The ledger service consumes the event and creates the ledger entry idempotently (using `paymentId` as idempotency key — ignore duplicates).

**Why this works:** The local transaction on payment-db is ACID. The outbox event is published asynchronously — eventual consistency between the two databases. If the ledger service crashes, the event is retried. Because of idempotency, retries are safe.

**Tradeoff:** The two databases are eventually consistent, not atomically consistent. If the ledger service is down for 5 minutes, ledger entries are delayed. This is acceptable for most payment audit use cases (the payment is committed; the ledger eventually reflects it) but not for real-time balance checks.

**For real-time balance checks:** Consider a single database that holds both payment and ledger tables — local ACID transaction eliminates the distributed atomicity problem entirely. Microservice decomposition is not always the right answer.

</details>

<details>
<summary><strong>Q5: Place PostgreSQL, Cassandra, DynamoDB, and Redis on the CAP triangle. Justify each placement.</strong></summary>

**Answer:**

**PostgreSQL (single instance):** **CA** — A single server has no network partitions between its components. It provides strong consistency (linearizable reads/writes) and availability (as long as the server is up). It does not tolerate node failures gracefully. In a replicated setup (primary + replicas), it becomes CP: during partition, the primary continues operating (CP), but replicas that can't reach primary either serve stale data (AP) or refuse reads (CP depending on configuration).

**Cassandra (default, consistency ONE):** **AP** — Peer-to-peer, multi-master architecture. During a partition, any node can accept writes and reads. Data is replicated asynchronously — reads may return stale data. Cassandra explicitly chooses availability over consistency by default. Can be tuned to CP behavior with QUORUM consistency level.

**DynamoDB (eventually consistent reads, default):** **AP** — During partition, DynamoDB routes reads to any replica and returns quickly, potentially with stale data. Prefers availability. With strongly consistent reads, it becomes CP. With transactions, it provides ACID but at higher cost.

**Redis (Sentinel/Cluster):** **AP** — Redis Sentinel uses async replication. During failover, there's a brief window where data written to the old primary (before detection) is lost. Redis Cluster with async replication similarly prioritizes availability. Redis is not designed as a source-of-truth database for critical data — it's a cache/data structure server where stale or lost data is acceptable.

**Additional context to mention:** The C in CAP is linearizability — a very strong guarantee. Most applications only need weaker guarantees (causal consistency, read-your-writes). CAP forces a binary choice that doesn't reflect the nuanced spectrum of real-world systems, which is why PACELC is more useful for actual system design.

</details>

<details>
<summary><strong>Q6: What is write skew in the context of eventual consistency? Give a distributed example.</strong></summary>

**Answer:** In a distributed system with eventual consistency, write skew manifests as concurrent writes to different nodes that, when each node's updates converge, violate an application invariant — even though each write was valid when made against the local node's state.

**Example: Distributed inventory across two DCs**

```
DC-1 sees: inventory = 1, DC-2 sees: inventory = 1 (replica lag of 500ms)

User A (request to DC-1): reads inventory = 1, places order, decrements to 0
User B (request to DC-2, concurrent): reads inventory = 1 (stale), places order, decrements to 0

After convergence: both orders are placed, but inventory went to -1
This is distributed write skew — both writes were valid against their local view
```

**Contrast with ACID write skew:** In a single ACID database at SERIALIZABLE isolation, SSI would detect and prevent this. In an eventually consistent distributed system, there's no cross-node conflict detection by default.

**Solutions for distributed write skew:**
1. **Conditional writes (DynamoDB):** `UpdateItem` with `ConditionExpression: inventory > 0` — each node evaluates the condition, but under eventual consistency, both nodes could still pass the condition against stale data
2. **Reservations with TTL:** Reserve inventory (soft lock) before committing — convert to distributed lock problem
3. **Route all writes for same entity to same node** — eliminates distributed write skew for that entity (consistent hash routing)
4. **Vector clocks + merge functions (CRDTs):** Design data types that merge without conflicts (e.g., use a set of reservations, merge is union)
5. **Accept overselling + compensate** — allow it to happen, detect it post-fact, compensate (refund, waitlist). Many real e-commerce systems do this.

</details>

<details>
<summary><strong>Q7: Explain the Saga pattern for distributed transactions. What are its failure modes?</strong></summary>

**Answer:** The Saga pattern decomposes a distributed transaction into a sequence of local transactions, each on a single service. If any step fails, previously completed steps are undone via **compensating transactions**.

**Types of Saga:**

**Choreography-based:** Each service publishes events and subscribes to others. No central coordinator.
```
Order Service: CREATE order → publishes "OrderCreated"
Payment Service: listens, CHARGE payment → publishes "PaymentCharged"
Inventory Service: listens, RESERVE items → publishes "ItemsReserved"
Shipping Service: listens, CREATE shipment → publishes "ShipmentCreated"

Failure: ItemsReserved fails → Inventory publishes "ItemsReservationFailed"
Payment Service listens → REFUND payment (compensating tx)
Order Service listens → CANCEL order (compensating tx)
```

**Orchestration-based:** Central saga orchestrator tells each service what to do.

**Failure modes:**

1. **Compensating transaction failure:** The rollback itself fails. What do you do when a refund fails? Must retry, alert, require manual intervention.

2. **Partial compensation visibility:** Between the original action and its compensation, the system is in an inconsistent intermediate state — other sagas or users may see incomplete data (dirty reads at business logic level).

3. **Idempotency requirement:** Steps must be idempotent — if a message is delivered twice (at-least-once delivery), the second execution must be safe.

4. **Isolation violations (write skew between sagas):** Two concurrent sagas may see each other's partial state and make decisions based on it. Sagas do NOT provide ACID isolation between themselves.

5. **Semantic rollback ambiguity:** Some operations cannot be truly undone (email sent, physical goods shipped). Compensating transactions are logical undos (credit back, arrange return) not true rollbacks.

Sagas provide eventual consistency with rollback, not ACID atomicity. Use them when the business accepts eventual consistency and compensating actions can be defined.

</details>

---

## 10. Revision Cheatsheet

```
ACID IMPLEMENTATION
├── Atomicity:   MVCC old versions (PostgreSQL) / undo log (MySQL)
├── Consistency: DB constraints + application invariants
├── Isolation:   MVCC snapshots (PostgreSQL) / next-key locks (MySQL InnoDB)
└── Durability:  WAL → fsync → crash recovery replays WAL

CAP THEOREM (precise statement)
├── During partition: choose Consistency (refuse) or Availability (stale)
├── C in CAP = linearizability (NOT ACID consistency)
├── PA tolerates partition: all nodes answer (possibly stale)
├── PC tolerates partition: majority/leader answers, others refuse
└── "CA" = single node, no real partition tolerance

PACELC (better for modern systems)
├── P → C or A (same as CAP)
├── E(lse) → L(atency) or C(onsistency)
├── Normal operation tradeoff: fast+stale vs slow+consistent
├── DynamoDB default: AP/EL
├── Cassandra QUORUM: CP/EC
└── PostgreSQL primary: CP/EC

CONSISTENCY MODEL SPECTRUM (strongest to weakest)
├── Linearizability: global real-time order (etcd, ZooKeeper)
├── Sequential: consistent order, not necessarily real-time
├── Causal: causally related ops ordered (MongoDB sessions)
├── Read-your-writes: see your own writes (most web apps require this)
├── Monotonic reads: never go backward
└── Eventual: converge eventually, no ordering guarantee

SYSTEM PLACEMENT
├── PostgreSQL (single): CA (no real partition) / CP in replicated
├── Cassandra (ONE): AP/EL
├── Cassandra (QUORUM): CP/EC
├── DynamoDB (eventual): AP/EL
├── DynamoDB (strong): CP/EC
├── Redis: AP (async replication, potential data loss on failover)
└── ZooKeeper/etcd: CP (refuse if majority not reachable)

2PC
├── Phase 1 (Prepare): all participants lock + write to WAL
├── Phase 2 (Commit/Abort): coordinator decision → all commit or all rollback
├── Blocking problem: coordinator crash after PREPARE = locks held forever
└── Microservices alternative: Saga + Outbox Pattern + idempotency

MICROSERVICE CONSISTENCY PATTERNS
├── Outbox Pattern: write + outbox in same local ACID tx
├── CDC (Change Data Capture): Debezium reads WAL, publishes events
├── Saga (choreography): events trigger next step + compensating tx
├── Saga (orchestration): central coordinator directs steps
└── All provide: eventual consistency, not ACID isolation
```

**Battle-tested interview insight:** When a system design interviewer asks "how do you ensure consistency across services?", the worst answer is "use 2PC" (shows you don't understand its operational costs) and the second-worst is "use eventual consistency" (shows you're not reasoning about business requirements). The best answer: "I'd first ask what the business tolerance is for inconsistency in this specific workflow. For payment deduction, I'd keep it in one ACID database. For cross-service coordination where eventual consistency is acceptable, I'd use the Outbox pattern with idempotent consumers." Show the reasoning, not just the pattern name.

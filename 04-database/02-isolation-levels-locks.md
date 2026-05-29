# Isolation Levels, Locking & Concurrency Control

> [!WARNING]
> Transaction anomalies and deadlocks are production realities, not academic exercises. At 25–30 LPA interviews, expect to be given a scenario ("two users buying the last item") and asked to reason through the anomaly, the correct isolation level, and the locking strategy — without looking at documentation.

---

## 1. Why Isolation Levels Exist

Databases are concurrent systems. Multiple transactions execute simultaneously, and without controls, they interfere with each other in ways that corrupt data or produce incorrect reads. The SQL standard defines isolation levels as points on a spectrum between maximum concurrency (more anomalies allowed) and maximum safety (fewer anomalies, more blocking).

The fundamental tension:
- **More isolation** = fewer anomalies + more locking + less throughput
- **Less isolation** = more throughput + risk of data anomalies

Every production system implicitly chooses a point on this spectrum. Most engineers don't know what they chose — and that's how bugs happen.

---

## 2. Transaction Anomalies — With SQL Examples

### Dirty Read

Reading data written by a transaction that has not yet committed. If that transaction rolls back, the read data never actually existed.

```sql
-- Transaction A: updating a payment
BEGIN;
UPDATE payments SET amount = 5000 WHERE id = 99;
-- NOT YET COMMITTED

-- Transaction B (READ UNCOMMITTED isolation):
SELECT amount FROM payments WHERE id = 99;
-- Returns 5000 — data that may not exist if A rolls back

-- Transaction A:
ROLLBACK; -- 5000 never existed
-- Transaction B acted on phantom data
```

**Real-world damage:** A reporting query reads an in-flight transfer and reports inflated revenue.

### Non-Repeatable Read

The same row read twice within a transaction returns different values because another transaction committed a change between the reads.

```sql
-- Transaction A:
BEGIN;
SELECT price FROM products WHERE id = 42;
-- Returns 100

-- Transaction B (commits between A's reads):
UPDATE products SET price = 150 WHERE id = 42;
COMMIT;

-- Transaction A reads again:
SELECT price FROM products WHERE id = 42;
-- Returns 150 — different value, same row, same transaction

COMMIT;
```

**Real-world damage:** A checkout flow reads price, calculates tax, reads price again for final total — values don't match. Order is created at wrong price.

### Phantom Read

The same query executed twice within a transaction returns a different set of rows because another transaction inserted or deleted rows matching the query predicate.

```sql
-- Transaction A:
BEGIN;
SELECT COUNT(*) FROM seats WHERE flight_id = 500 AND status = 'available';
-- Returns 1 (one seat left)

-- Transaction B (commits between A's counts):
UPDATE seats SET status = 'booked' WHERE id = 777 AND flight_id = 500;
COMMIT;

-- Transaction A decides to book:
SELECT * FROM seats WHERE flight_id = 500 AND status = 'available' FOR UPDATE;
-- Returns 0 rows — the seat was just taken
-- But A already "decided" to book based on the earlier count
```

**Real-world damage:** Overbooking scenarios, inventory overselling.

### Lost Update

Two transactions read the same value, both compute a new value based on it, and both write back — one write overwrites the other.

```sql
-- Both transactions read balance = 1000
-- Transaction A: balance = 1000 + 200 = 1200, writes 1200
-- Transaction B: balance = 1000 - 500 = 500, writes 500
-- Final balance: 500 (A's deposit of 200 was lost)

-- Transaction A:
BEGIN;
SELECT balance FROM accounts WHERE id = 1; -- reads 1000
-- application calculates new_balance = 1000 + 200

-- Transaction B (concurrent):
BEGIN;
SELECT balance FROM accounts WHERE id = 1; -- also reads 1000
UPDATE accounts SET balance = 500 WHERE id = 1; -- 1000 - 500
COMMIT;

-- Transaction A (continues):
UPDATE accounts SET balance = 1200 WHERE id = 1; -- overwrites B's write
COMMIT;
-- Net result: 500 deposit processed, 200 deposit lost
```

### Write Skew

Two transactions read overlapping data, check a condition, then write to disjoint data — both writes are individually valid but the combined result violates an invariant.

```sql
-- Invariant: at least one doctor must be on-call at all times
-- Current state: doctors Alice and Bob are both on-call

-- Transaction A (Alice requesting leave):
BEGIN;
SELECT COUNT(*) FROM doctors WHERE on_call = true; -- returns 2, OK to approve
UPDATE doctors SET on_call = false WHERE name = 'Alice';
COMMIT;

-- Transaction B (Bob requesting leave, concurrent):
BEGIN;
SELECT COUNT(*) FROM doctors WHERE on_call = true; -- also returns 2 (before A commits)
UPDATE doctors SET on_call = false WHERE name = 'Bob';
COMMIT;

-- Result: both doctors off-call, invariant violated
-- Neither transaction saw a problem individually
```

> [!WARNING]
> Write skew is the hardest anomaly to detect and the one most often missed in code reviews. It is NOT prevented by `REPEATABLE READ` in PostgreSQL — only `SERIALIZABLE` prevents it.

---

## 3. Isolation Levels — Standard SQL

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read | Write Skew |
|---|---|---|---|---|
| READ UNCOMMITTED | Possible | Possible | Possible | Possible |
| READ COMMITTED | Prevented | Possible | Possible | Possible |
| REPEATABLE READ | Prevented | Prevented | Possible* | Possible* |
| SERIALIZABLE | Prevented | Prevented | Prevented | Prevented |

*PostgreSQL's REPEATABLE READ prevents phantom reads via MVCC snapshot; MySQL InnoDB prevents them via gap locking.

### READ UNCOMMITTED

Allows dirty reads. Virtually never used in practice. PostgreSQL does not implement it — queries run at READ COMMITTED even if this level is set.

### READ COMMITTED (PostgreSQL default)

Each statement within the transaction gets a fresh snapshot. Prevents dirty reads. Does NOT prevent non-repeatable reads or phantoms.

```sql
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
BEGIN;
-- Each SELECT gets a new snapshot of committed data
SELECT balance FROM accounts WHERE id = 1; -- sees current committed state
-- ... other statements ...
SELECT balance FROM accounts WHERE id = 1; -- may see different value if committed between
COMMIT;
```

**Use case:** Default for OLTP. Acceptable when reads don't need to be consistent across statements within a transaction.

### REPEATABLE READ (MySQL InnoDB default)

The transaction gets a snapshot at the start of the first statement. All reads in the transaction see the same snapshot. Prevents dirty reads and non-repeatable reads.

```sql
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
BEGIN;
SELECT balance FROM accounts WHERE id = 1; -- snapshot taken here
-- Even if another transaction commits a change to account 1:
SELECT balance FROM accounts WHERE id = 1; -- same value as first read
COMMIT;
```

**Use case:** Analytics queries that run multiple SELECTs and need a consistent view. Reports that span multiple tables.

### SERIALIZABLE

Transactions execute as if they ran serially — one after another. All anomalies prevented. Highest overhead due to conflict detection.

```sql
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
BEGIN;
-- PostgreSQL uses SSI (Serializable Snapshot Isolation)
-- If a serialization conflict is detected, one transaction is rolled back with:
-- ERROR: could not serialize access due to read/write dependencies among transactions
-- Application must retry
COMMIT;
```

**Use case:** Financial transactions, inventory allocation, any operation where correctness trumps throughput.

---

## 4. PostgreSQL Isolation Internals — MVCC 🏗️

### Multi-Version Concurrency Control

PostgreSQL does NOT use read locks for SELECT. Instead, it maintains multiple versions of each row. Every transaction sees a consistent snapshot of the database as it existed at a point in time — concurrent writes never block reads.

### How MVCC Works

Each row in PostgreSQL has hidden system columns:

```sql
-- See MVCC metadata (not visible in normal SELECT *)
SELECT xmin, xmax, ctid, * FROM orders LIMIT 5;
-- xmin: transaction ID that inserted this row version
-- xmax: transaction ID that deleted/updated this row version (0 if current)
-- ctid: physical location (page, offset) of this row version
```

**Transaction ID (XID):** A monotonically increasing 32-bit integer assigned to every transaction.

**Visibility rule:** A row version is visible to transaction T if:
- `xmin` is committed AND `xmin < T's snapshot XID`
- AND (`xmax` is 0, or `xmax` is not committed, or `xmax >= T's snapshot XID`)

```
Timeline:
Tx 100: INSERT INTO orders VALUES (1, 'pending')   -- xmin=100, xmax=0
Tx 150: UPDATE orders SET status='paid' WHERE id=1 -- creates new version: xmin=150, xmax=0
                                                    -- old version: xmin=100, xmax=150

Tx 130 (snapshot taken at XID 130):
  - Old version (xmin=100, xmax=150): xmin committed + before snapshot, xmax=150 NOT yet committed at snapshot time → VISIBLE
  - New version (xmin=150): xmin=150 is AFTER snapshot → NOT VISIBLE
  → Transaction 130 sees 'pending' even after Tx 150 commits
```

### PostgreSQL READ COMMITTED vs REPEATABLE READ: Snapshot Timing

| Level | Snapshot Taken | Effect |
|---|---|---|
| READ COMMITTED | At start of each statement | Each statement sees latest committed data |
| REPEATABLE READ | At start of first statement in transaction | Entire transaction sees same snapshot |
| SERIALIZABLE | At start of first statement + conflict tracking | Same as REPEATABLE READ + write conflict detection |

### Serializable Snapshot Isolation (SSI)

PostgreSQL 9.1+ implements true SSI — not locking-based serializability. It tracks read-write dependencies between concurrent transactions and aborts one if a cycle is detected (which would indicate a non-serializable execution).

The write skew example from Section 2 is caught by SSI:

```sql
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
-- Both transactions run concurrently
-- SSI detects: A read doctors, B read doctors, A wrote doctors, B wrote doctors = cycle
-- One transaction gets: ERROR: could not serialize access due to read/write dependencies
-- Application retries — the retry will see the correct state
```

---

## 5. MySQL InnoDB Isolation Specifics

MySQL InnoDB prevents phantom reads at REPEATABLE READ using **next-key locking** — a combination of record locks and gap locks.

### Lock Types in InnoDB

**Record Lock:** Locks a specific index record.

**Gap Lock:** Locks the gap between index records (prevents inserts into a range).

**Next-Key Lock:** Record lock + gap lock before the record. Covers `(-∞, value]`.

```sql
-- MySQL: REPEATABLE READ
BEGIN;
SELECT * FROM orders WHERE amount > 1000 FOR UPDATE;
-- Acquires next-key locks on all qualifying records AND all gaps
-- No other transaction can insert a row with amount > 1000 until this tx commits
-- Prevents phantom reads
```

> [!NOTE]
> MySQL's gap locking approach can cause more lock contention than PostgreSQL's MVCC approach. Two transactions with overlapping but non-conflicting ranges may block each other due to gap locks. This is a common source of production deadlocks in MySQL.

---

## 6. Locking Deep Dive

### Shared (S) vs Exclusive (X) Locks

| Lock Type | Purpose | Compatibility |
|---|---|---|
| Shared (S) | Read lock — "I'm reading this, don't change it" | Compatible with other S locks |
| Exclusive (X) | Write lock — "I'm modifying this, nobody else" | Incompatible with S and X locks |

### Intent Locks

Intent locks are table-level signals that allow efficient compatibility checking. Before acquiring a row-level lock, the database acquires an intent lock at the table level.

| Lock | Meaning |
|---|---|
| IS (Intent Shared) | "I want to acquire S locks on some rows" |
| IX (Intent Exclusive) | "I want to acquire X locks on some rows" |
| SIX (Shared + Intent Exclusive) | Table-level S + intending to modify some rows |

```
Compatibility matrix:
     IS   IX   S    SIX  X
IS   ✓    ✓    ✓    ✓    ✗
IX   ✓    ✓    ✗    ✗    ✗
S    ✓    ✗    ✓    ✗    ✗
SIX  ✓    ✗    ✗    ✗    ✗
X    ✗    ✗    ✗    ✗    ✗
```

### SELECT FOR UPDATE vs SELECT FOR SHARE

```sql
-- SELECT FOR UPDATE: acquires exclusive row lock
-- Blocks other SELECT FOR UPDATE, SELECT FOR SHARE, and UPDATE/DELETE on same rows
SELECT * FROM inventory WHERE product_id = 42 FOR UPDATE;

-- SELECT FOR SHARE: acquires shared row lock
-- Allows other readers (SELECT FOR SHARE) but blocks writers (FOR UPDATE, UPDATE)
SELECT * FROM inventory WHERE product_id = 42 FOR SHARE;
```

**Use SELECT FOR UPDATE when:** You intend to UPDATE the row based on what you read (inventory allocation, seat booking, balance deduction). Prevents lost updates.

**Use SELECT FOR SHARE when:** You need to read data that must not be deleted/modified while you hold a reference (e.g., reading a parent record before inserting a child, ensuring referential integrity).

### SKIP LOCKED — Queue-Like Processing

```sql
-- Process the next available job without waiting for locked ones
-- Enables multiple workers to dequeue jobs in parallel without blocking each other

SELECT * FROM jobs
WHERE status = 'pending'
ORDER BY created_at
LIMIT 1
FOR UPDATE SKIP LOCKED;

-- Worker A picks job 1 (locks it)
-- Worker B immediately picks job 2 (skips locked job 1)
-- No blocking between workers
```

This pattern is how `pg_boss`, Sidekiq's PostgreSQL backend, and similar job queue libraries work.

### NOWAIT — Fail Fast

```sql
-- Instead of waiting indefinitely for a lock, fail immediately if locked
SELECT * FROM accounts WHERE id = 1 FOR UPDATE NOWAIT;
-- If row is locked: ERROR: could not obtain lock on row in relation "accounts"
-- Application can immediately try a different strategy or retry
```

Used in tight latency SLAs where waiting is worse than retrying.

---

## 7. Deadlocks

### How Deadlocks Happen

A deadlock occurs when two (or more) transactions each hold a lock the other needs, and each is waiting for the other to release.

```sql
-- Transaction A:
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1; -- locks row 1
-- waiting for row 2...

-- Transaction B (concurrent):
BEGIN;
UPDATE accounts SET balance = balance + 100 WHERE id = 2; -- locks row 2
UPDATE accounts SET balance = balance + 100 WHERE id = 1; -- BLOCKED waiting for row 1

-- Transaction A continues:
UPDATE accounts SET balance = balance + 100 WHERE id = 2; -- BLOCKED waiting for row 2
-- Circular wait: A waits for B, B waits for A → DEADLOCK
```

### Deadlock Detection

PostgreSQL uses a **wait-for graph**. When a transaction waits for a lock, the system checks if adding this wait creates a cycle in the graph. If yes, the deadlock is detected.

- Detection runs periodically (controlled by `deadlock_timeout`, default 1 second)
- If deadlock_timeout elapses, the system checks for deadlock
- If detected, PostgreSQL aborts one transaction (the "victim") with `ERROR: deadlock detected`

```
ERROR: deadlock detected
DETAIL: Process 23451 waits for ShareLock on transaction 47382; 
        blocked by process 23460.
        Process 23460 waits for ShareLock on transaction 47381;
        blocked by process 23451.
HINT: See server log for query details.
```

### Victim Selection

PostgreSQL selects the transaction that has done the least work (cheapest to abort and retry).

### Deadlock Prevention Strategies

**Strategy 1: Consistent Lock Ordering (Most Important)**

Always acquire locks in the same order across all transactions. If all code that touches accounts 1 and 2 always locks the lower ID first:

```sql
-- Consistent order: always lock smaller ID first
-- In application code:
long id1 = Math.min(fromAccountId, toAccountId);
long id2 = Math.max(fromAccountId, toAccountId);

BEGIN;
SELECT * FROM accounts WHERE id = id1 FOR UPDATE; -- lock lower ID first
SELECT * FROM accounts WHERE id = id2 FOR UPDATE; -- then higher ID
UPDATE accounts SET balance = balance - amount WHERE id = fromAccountId;
UPDATE accounts SET balance = balance + amount WHERE id = toAccountId;
COMMIT;
```

**Strategy 2: Acquire All Locks at Once**

```sql
-- Lock all needed rows in a single SELECT to prevent partial lock state
SELECT * FROM accounts WHERE id IN (1, 2) ORDER BY id FOR UPDATE;
-- ORDER BY ensures consistent acquisition order even in a single statement
```

**Strategy 3: Application-Level Timeouts**

```sql
-- Set lock timeout: fail if can't acquire lock within N milliseconds
SET lock_timeout = '5s';
-- Returns: ERROR: canceling statement due to lock timeout
```

**Strategy 4: Retry with Exponential Backoff**

Since PostgreSQL aborts the deadlock victim, applications MUST handle `deadlock detected` errors with retry logic.

### Real Scenario: Payment Processing Deadlock

```sql
-- Two concurrent transfers: A→B for 100, B→A for 50

-- Thread 1 (A→B):
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 'A'; -- locks A
UPDATE accounts SET balance = balance + 100 WHERE id = 'B'; -- blocks on B

-- Thread 2 (B→A):
BEGIN;
UPDATE accounts SET balance = balance - 50 WHERE id = 'B';  -- locks B
UPDATE accounts SET balance = balance + 50 WHERE id = 'A';  -- blocks on A
-- DEADLOCK

-- Fix: always acquire locks in alphabetical/numeric order
-- Thread 1 and Thread 2 would both lock A before B → no cycle
```

### Reading Deadlock Logs in PostgreSQL

```sql
-- Enable deadlock logging
SET log_min_duration_statement = 0;

-- In postgresql.conf:
-- log_lock_waits = on
-- deadlock_timeout = 1s

-- Check logs:
-- LOCATION: DeadLockReport, deadlock.c:1147
-- LOG: process 23460 acquired ShareLock on transaction 47382 after 1003.456 ms
-- CONTEXT: while updating tuple (0,42) in relation "accounts"
```

---

## 8. Advisory Locks (PostgreSQL)

Advisory locks are application-level locks managed by PostgreSQL but with semantics defined by the application. The database enforces the lock but has no idea what resource it represents.

```sql
-- Acquire session-level advisory lock (released on session close or explicit unlock)
-- Argument is any 64-bit integer (you define what it means)
SELECT pg_advisory_lock(12345); -- blocks until acquired

-- Release explicitly
SELECT pg_advisory_unlock(12345);

-- Non-blocking version: returns true if acquired, false if already locked
SELECT pg_try_advisory_lock(12345);

-- Transaction-level advisory lock (auto-released on COMMIT/ROLLBACK)
SELECT pg_advisory_xact_lock(12345);
SELECT pg_try_advisory_xact_lock(12345);
```

**Use case: Distributed job locking across application servers**

```sql
-- Prevent two app servers from processing the same job
-- Hash the job ID to a bigint lock key

-- In Java:
long lockKey = jobId; // or hash of resource name

-- In SQL:
SELECT pg_try_advisory_xact_lock(lockKey);
-- If returns true: we have the lock, process the job
-- If returns false: another server is processing it, skip
```

**Use case: Application-level distributed mutex**

```sql
-- Use a deterministic hash of a resource name as lock ID
SELECT hashtext('resource:payment:order-12345'); -- returns bigint

SELECT pg_advisory_lock(hashtext('resource:payment:order-12345'));
-- Process payment
SELECT pg_advisory_unlock(hashtext('resource:payment:order-12345'));
```

> [!NOTE]
> Advisory locks are cheaper than row locks for coordinating non-database resources (external API calls, file processing). They do not prevent SQL-level data races — they are a coordination primitive for application logic.

---

## 9. Optimistic vs Pessimistic Concurrency

### Pessimistic Concurrency — Lock First

Assume conflicts WILL happen. Lock the resource before reading/modifying.

```sql
-- Pessimistic: lock the row before reading
BEGIN;
SELECT * FROM inventory WHERE product_id = 42 FOR UPDATE; -- blocked if locked
-- Now safe to modify — no other transaction can touch this row
UPDATE inventory SET quantity = quantity - 1 WHERE product_id = 42;
COMMIT;
```

**When to use:** High contention (many concurrent writes to same rows), short transactions, cannot tolerate retries (e.g., interactive user flows).

**Cost:** Lock held for duration of transaction. Under high contention, significant queuing occurs.

### Optimistic Concurrency — Version Column

Assume conflicts are RARE. Read without locking. On write, verify nothing changed.

```sql
-- Schema: add version column
ALTER TABLE inventory ADD COLUMN version INTEGER DEFAULT 0 NOT NULL;

-- Application reads:
SELECT quantity, version FROM inventory WHERE product_id = 42;
-- Returns: quantity=5, version=7

-- Application attempts update, checking version hasn't changed:
UPDATE inventory
SET quantity = quantity - 1, version = version + 1
WHERE product_id = 42 AND version = 7;
-- Returns rows_affected = 1: success
-- Returns rows_affected = 0: conflict — another transaction modified the row, retry
```

**When to use:** Low contention (rare concurrent writes to same rows), long read phases, acceptable to retry on conflict (e.g., batch processing, background jobs).

**Cost:** No lock held during read. On conflict, entire operation must retry. Under high contention, retry storms can occur.

### Decision Framework

| Factor | Use Pessimistic | Use Optimistic |
|---|---|---|
| Contention level | High — many writers to same row | Low — rare concurrent writes |
| Transaction duration | Short | Long read phase, short write |
| Retry tolerance | Cannot retry (user-facing, side effects) | Can retry (idempotent, background) |
| Write probability | Will definitely write after read | May or may not write |
| Example | Seat booking, inventory deduction | Profile updates, config changes |

---

## 10. Lost Update Problem — Critical for Payment Systems

### The Scenario

Two concurrent users both add items to their cart (stored as JSON in the database). Each reads the current cart, adds their item, and writes back.

```sql
-- Schema: users(id, cart JSONB)
-- User has cart: ["item_A"]

-- Thread 1: adds item_B
BEGIN;
SELECT cart FROM users WHERE id = 1; -- reads ["item_A"]
-- application: add item_B → ["item_A", "item_B"]
UPDATE users SET cart = '["item_A", "item_B"]' WHERE id = 1;
COMMIT;

-- Thread 2 (concurrent, started before Thread 1 committed):
BEGIN;
SELECT cart FROM users WHERE id = 1; -- also reads ["item_A"]
-- application: add item_C → ["item_A", "item_C"]
UPDATE users SET cart = '["item_A", "item_C"]' WHERE id = 1;
COMMIT;

-- Final state: ["item_A", "item_C"] — item_B was lost
```

### Solution 1: SELECT FOR UPDATE (Pessimistic)

```sql
BEGIN;
SELECT cart FROM users WHERE id = 1 FOR UPDATE;
-- Thread 2 blocks here until Thread 1 commits
UPDATE users SET cart = '["item_A", "item_B"]' WHERE id = 1;
COMMIT;
-- Now Thread 2 unblocks, reads ["item_A", "item_B"], adds item_C correctly
```

### Solution 2: Atomic UPDATE (Best for balance operations)

```sql
-- No read-modify-write cycle — atomic at database level
UPDATE accounts
SET balance = balance - 100
WHERE id = 1 AND balance >= 100; -- precondition check included
-- rows_affected = 0: balance insufficient (or row locked by concurrent tx)
-- rows_affected = 1: success
```

### Solution 3: Compare-And-Swap (CAS) with Version

```sql
UPDATE users
SET cart = '["item_A", "item_B"]', version = version + 1
WHERE id = 1 AND version = 7; -- CAS check
```

### Solution 4: JSONB Append (PostgreSQL-specific atomic operation)

```sql
-- Append to JSONB array atomically — no read needed
UPDATE users
SET cart = cart || '["item_B"]'::jsonb
WHERE id = 1;
-- PostgreSQL executes the read + append + write atomically under the row lock
```

---

## 11. Interview Questions

<details>
<summary><strong>Q1: Explain write skew. Give a real-world example. What isolation level prevents it and how?</strong></summary>

**Answer:** Write skew occurs when two concurrent transactions each read overlapping data, verify a constraint, and then write to disjoint rows — where each individual write is valid but the combined effect violates the invariant.

**Classic example:** Two concurrent users both want to book the last available seat on a flight. Each reads `available_seats = 1`, concludes they can book, and each updates a different booking row to 'confirmed'. Result: two bookings for one seat.

Another: Financial risk management — two risk traders each check that their trade doesn't exceed the firm's total exposure limit. Both reads show exposure is under limit. Both execute their trades. Combined exposure exceeds limit.

**Prevention:** Only `SERIALIZABLE` isolation prevents write skew. PostgreSQL's Serializable Snapshot Isolation (SSI) detects the read-write dependency cycle and aborts one transaction.

```sql
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
-- SSI tracks: Tx A read seats, Tx B read seats, Tx A wrote booking, Tx B wrote booking
-- Cycle detected → one transaction aborted with "could not serialize access"
```

`REPEATABLE READ` does NOT prevent write skew because both transactions read a consistent snapshot (no anomaly in their individual reads) and write to different rows (no write-write conflict).

</details>

<details>
<summary><strong>Q2: You're building a payment service. User clicks "Pay" and your code does: read balance, check sufficient funds, deduct balance. Under READ COMMITTED (PostgreSQL default), what can go wrong? How do you fix it?</strong></summary>

**Answer:** The classic lost update / race condition:

1. Two concurrent payment requests for same account
2. Both read balance = 1000
3. Both check: 1000 >= 500 ✓
4. Both deduct: write 500
5. Final balance: 500 instead of 0 (one deduction was silently lost)

Under READ COMMITTED, the second UPDATE simply overwrites the first because there's no conflict detection.

**Fix 1: Atomic UPDATE with precondition check (recommended)**
```sql
UPDATE accounts
SET balance = balance - 500
WHERE id = 1 AND balance >= 500;
-- rows_affected = 0: insufficient funds or concurrent modification → retry/fail
-- Database handles the read-modify-write atomically under row lock
```

**Fix 2: SELECT FOR UPDATE (pessimistic)**
```sql
BEGIN;
SELECT balance FROM accounts WHERE id = 1 FOR UPDATE;
-- Only one transaction can hold this lock — second blocks
IF balance >= 500 THEN
  UPDATE accounts SET balance = balance - 500 WHERE id = 1;
END IF;
COMMIT;
```

**Fix 3: Serializable isolation + application retry**
```sql
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
-- SSI detects the conflict and aborts one transaction
-- Application must catch serialization failure and retry
```

For high-throughput payment systems, Fix 1 (atomic UPDATE) is preferred because it avoids explicit locking while being correct.

</details>

<details>
<summary><strong>Q3: Explain MVCC. How does PostgreSQL avoid read-write conflicts without read locks?</strong></summary>

**Answer:** Multi-Version Concurrency Control maintains multiple versions of each row simultaneously. When a transaction reads data, it sees a consistent snapshot of the database as it existed at a specific point in time — determined by a snapshot transaction ID.

**Key mechanics:**
- Every row has `xmin` (the XID that created it) and `xmax` (the XID that deleted/updated it, 0 if current)
- When a transaction starts (or each statement in READ COMMITTED), a snapshot is taken — a list of currently active transactions
- A row version is visible if `xmin` is committed and before the snapshot, and `xmax` is either 0, uncommitted, or after the snapshot

**Why this avoids read locks:** Readers look at old versions of rows — they never need to wait for writers. Writers create new versions — they never block readers. Only writer-writer conflicts require coordination (UPDATE/DELETE on the same row still requires the first writer to commit before the second proceeds).

**The cost:** Dead tuples accumulate (old versions not yet cleaned up). VACUUM reclaims them by marking them as free space. This is why high-UPDATE/DELETE workloads need properly tuned auto-vacuum.

</details>

<details>
<summary><strong>Q4: Two transactions deadlock. PostgreSQL kills one. What error does the application see, and what must the application code do?</strong></summary>

**Answer:** The aborted transaction receives:
```
ERROR: deadlock detected
DETAIL: Process X waits for ShareLock on transaction Y; blocked by process Z.
        Process Z waits for ShareLock on transaction X; blocked by process Y.
```

The entire transaction is rolled back — no partial state. The application MUST:

1. **Catch the deadlock error** — in JDBC: `PSQLException` with `SQLState = 40P01`; in Spring: `DeadlockLoserDataAccessException`
2. **Retry the entire transaction** — partial state was rolled back, so start fresh from the beginning
3. **Implement bounded retry with backoff** — typically 3–5 retries with exponential backoff + jitter

```java
// Spring example
@Retryable(
  value = DeadlockLoserDataAccessException.class,
  maxAttempts = 3,
  backoff = @Backoff(delay = 50, multiplier = 2, random = true)
)
@Transactional
public void transferFunds(long from, long to, BigDecimal amount) {
  // ...
}
```

**Prevention is better than retry:** Fix the root cause by ensuring consistent lock ordering so the deadlock never occurs.

</details>

<details>
<summary><strong>Q5: When would you use SELECT FOR UPDATE SKIP LOCKED and what problem does it solve?</strong></summary>

**Answer:** `SKIP LOCKED` solves the thundering herd problem in queue-based systems.

**Without SKIP LOCKED:** Multiple worker threads all query for the next pending job. They all select the same row (under a shared scan), then compete for the `FOR UPDATE` lock. All but one block — they queue up behind the winner. When the winner commits, the blocked workers unblock, see the row is gone, and re-query — all selecting the same next row again. This serializes workers even though they could be parallel.

**With SKIP LOCKED:** Each worker queries for the next pending job. Workers that encounter an already-locked row skip it immediately and find the next unlocked row. Workers run fully in parallel with zero blocking.

```sql
-- Each worker runs this in a loop:
BEGIN;
SELECT id, payload FROM jobs
WHERE status = 'pending'
ORDER BY priority DESC, created_at ASC
LIMIT 1
FOR UPDATE SKIP LOCKED;

-- Process the job...
UPDATE jobs SET status = 'completed' WHERE id = :id;
COMMIT;
```

Used in: PGMQ, pg_boss, any PostgreSQL-backed job queue.

**Caveat:** Job ordering is "best effort" — a lower-priority job might be processed before a higher-priority one if the higher-priority job is temporarily locked by a slow worker.

</details>

<details>
<summary><strong>Q6: What is the difference between READ COMMITTED and REPEATABLE READ in PostgreSQL's actual implementation?</strong></summary>

**Answer:** The difference is when the MVCC snapshot is taken:

**READ COMMITTED:** Snapshot is taken at the beginning of each individual SQL statement. If your transaction has 5 SELECT statements, each gets a fresh snapshot of all committed data at the moment it executes. A concurrent committed UPDATE between statement 1 and statement 2 will be visible to statement 2 but not statement 1.

**REPEATABLE READ:** Snapshot is taken at the beginning of the first statement in the transaction. All subsequent statements in the same transaction see the same snapshot — regardless of what other transactions commit during the transaction's lifetime.

**Practical implication:**
```sql
-- REPEATABLE READ transaction
BEGIN;
SELECT COUNT(*) FROM orders WHERE user_id = 5; -- returns 10, snapshot taken
-- Another transaction inserts 2 more orders for user 5, commits
SELECT COUNT(*) FROM orders WHERE user_id = 5; -- still returns 10 (same snapshot)
COMMIT;

-- READ COMMITTED transaction
BEGIN;
SELECT COUNT(*) FROM orders WHERE user_id = 5; -- returns 10
-- Another transaction inserts 2 more orders for user 5, commits
SELECT COUNT(*) FROM orders WHERE user_id = 5; -- returns 12 (new snapshot)
COMMIT;
```

**Note on writes:** Even in REPEATABLE READ, if your transaction tries to UPDATE a row that another committed transaction already updated, PostgreSQL will either show you the updated version and recheck your WHERE condition (for UPDATE/DELETE) or raise an error (for SERIALIZABLE). This prevents lost updates within the same isolation level.

</details>

<details>
<summary><strong>Q7: Explain optimistic vs pessimistic locking. Under what real-world conditions would you choose each?</strong></summary>

**Answer:**

**Pessimistic locking** acquires locks before reading data, preventing any concurrent modification until the lock is released. Appropriate when:
- Contention is high (many concurrent writers targeting the same rows)
- The cost of retry is unacceptable (payment with external API call that cannot be easily undone)
- Transactions are short (lock held for milliseconds)
- Example: deducting inventory for an e-commerce flash sale — thousands of concurrent buyers competing for the same SKU

**Optimistic locking** reads without locking, then checks on write that the data hasn't changed (via version column or CAS). Appropriate when:
- Contention is low (most of the time, no concurrent modification)
- Transactions have a long read/compute phase before writing
- Operations are idempotent (retry is safe)
- Example: updating a user's profile settings — concurrent edits are rare; if they happen, retry is acceptable

**Hybrid approach for high-throughput systems:** Optimistic at the application level (no DB lock during business logic), atomic UPDATE at the database level as the "CAS check" — no explicit transaction needed for simple deductions.

</details>

<details>
<summary><strong>Q8: What is the difference between a gap lock and a record lock in MySQL InnoDB? Why does MySQL need gap locks that PostgreSQL doesn't?</strong></summary>

**Answer:**

**Record lock:** Locks a specific index record. Prevents other transactions from inserting, updating, or deleting that exact record.

**Gap lock:** Locks the gap between two index records (or before the first, or after the last). Prevents other transactions from inserting any row in that gap. Does NOT lock existing records.

**Next-key lock:** The combination of a record lock + gap lock before the record. Used by default in InnoDB REPEATABLE READ.

**Why MySQL needs gap locks:** MySQL's REPEATABLE READ uses a snapshot for reads but acquires next-key locks for `SELECT FOR UPDATE` and DML. Without gap locks, another transaction could insert a row matching the query predicate between the range scan and the write, causing a phantom read.

```sql
-- MySQL REPEATABLE READ:
SELECT * FROM orders WHERE amount BETWEEN 100 AND 200 FOR UPDATE;
-- Acquires next-key locks on all records in [100, 200] AND on the gaps before/after
-- No new rows with amount in (100, 200) can be inserted by concurrent transactions
```

**Why PostgreSQL doesn't need gap locks:** PostgreSQL's REPEATABLE READ uses a MVCC snapshot — phantom reads don't occur because the snapshot was taken at transaction start. New inserts by other transactions are simply not visible in the snapshot. PostgreSQL only needs gap locks for SERIALIZABLE (SSI), and it uses a lightweight "rw-anti-dependency" tracking mechanism rather than physical gap locks.

**Production implication:** MySQL gap locks can cause unexpected lock contention. Two transactions scanning overlapping but non-identical ranges may deadlock due to conflicting gap locks, even if they don't touch the same rows.

</details>

---

## 12. Revision Cheatsheet

```
ANOMALIES & PREVENTION
├── Dirty Read:       read uncommitted data → READ COMMITTED prevents
├── Non-repeatable:   same row, different value → REPEATABLE READ prevents
├── Phantom Read:     same query, different rows → REPEATABLE READ* prevents
├── Lost Update:      two txns overwrite each other → FOR UPDATE or atomic UPDATE
└── Write Skew:       read overlap, write disjoint, breaks invariant → SERIALIZABLE only

ISOLATION LEVELS (PostgreSQL)
├── READ COMMITTED (default): fresh snapshot per statement
├── REPEATABLE READ: single snapshot for entire transaction
└── SERIALIZABLE: SSI — detects rw-dependency cycles, aborts conflicting tx

MVCC MECHANICS
├── Each row has xmin (creator XID) and xmax (deleter/updater XID)
├── Snapshot = set of committed XIDs at snapshot time
├── Visibility: xmin committed + in snapshot, xmax not committed or after snapshot
├── Reads never block writes; writes never block reads
└── Dead tuples accumulate → VACUUM reclaims them

LOCKING PRIMITIVES
├── SELECT FOR UPDATE: exclusive row lock, blocks concurrent writers
├── SELECT FOR SHARE: shared row lock, blocks writers but not readers
├── SKIP LOCKED: skip locked rows → parallel queue workers
├── NOWAIT: fail immediately if locked → no waiting
└── Advisory locks: pg_advisory_lock(bigint) for application coordination

DEADLOCK HANDLING
├── Detection: PostgreSQL checks wait-for graph after deadlock_timeout (1s)
├── Resolution: abort the cheaper (victim) transaction
├── Application: catch SQLState 40P01, retry entire transaction
├── Prevention: consistent lock ordering (always lock lower ID first)
└── Diagnosis: log_lock_waits = on, check pg_locks, pg_stat_activity

OPTIMISTIC vs PESSIMISTIC
├── Pessimistic: SELECT FOR UPDATE → serialize access, no retries
├── Optimistic: version column CAS → parallel reads, retry on conflict
├── High contention → pessimistic
└── Low contention, idempotent ops → optimistic

MYSQL vs POSTGRESQL
├── MySQL: gap locks prevent phantoms in REPEATABLE READ
├── PostgreSQL: MVCC snapshot prevents phantoms in REPEATABLE READ
├── MySQL gap locks: source of phantom deadlocks from overlapping ranges
└── PostgreSQL SSI: lightweight conflict tracking, no physical gap locks
```

**Battle-tested interview insight:** When given a concurrency scenario, always ask: "What isolation level is this running under?" Most production bugs occur because engineers assume SERIALIZABLE behavior but the database is running READ COMMITTED. State your assumptions explicitly, then reason through what anomaly could occur and what the minimal fix is — extra locking has cost, so don't over-engineer.

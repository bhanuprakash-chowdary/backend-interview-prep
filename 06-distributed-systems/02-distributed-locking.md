# Distributed Locking

> A synchronized block protects one JVM. In a world of 50 pods, it protects nothing.
> Distributed locking is the difference between a double charge and a correct payment.

---

## 1. Why Distributed Locking

In a single JVM: `synchronized`, `ReentrantLock`, `Semaphore` — they work because all threads share memory.

In a distributed system, you have N pods, each with their own heap. A `synchronized` method in Pod 1 has zero awareness of Pod 2.

**When multiple pods can race on shared mutable state:**

```
Pod 1: Read inventory = 1 → Process → Decrement to 0 → Write
Pod 2: Read inventory = 1 → Process → Decrement to 0 → Write
Result: Inventory = 0, but two orders processed. Oversell.
```

This is the fundamental race condition that distributed locks solve.

---

## 2. Use Cases — Where Distributed Locks Are Non-Negotiable

| Use Case | What Races Without a Lock | Consequence |
|---|---|---|
| Payment processing | Two pods process same payment event from Kafka | Double charge to customer |
| Cron job execution | Multiple pods pick up the same scheduled job | Duplicate emails, duplicate reports |
| Inventory decrement | Two pods read stock=1, both sell it | Oversell, order fulfillment failure |
| Seat booking | Two users book same seat simultaneously | Double booking |
| Idempotency check + action | Check + write are not atomic without lock | Race condition on idempotency key creation |
| Leader election | Multiple pods claim leadership | Split-brain, conflicting decisions |

> [!WARNING]
> In payment systems, the absence of a distributed lock on payment processing is a Severity 1 production bug. It will cause double charges that trigger customer complaints, chargebacks, and regulatory scrutiny.

---

## 3. Redis-Based Distributed Lock

### 3.1 Simple SETNX Approach (Single Node)

`SETNX` = SET if Not eXists. If key doesn't exist, set it and return 1. If it exists, return 0.

```
SETNX lock:payment:txn_123 "pod-1-uuid"  → 1 (acquired)
EXPIRE lock:payment:txn_123 30           → 1 (TTL set)
--- do work ---
DEL lock:payment:txn_123                 → release
```

**Critical bug:** `SETNX` and `EXPIRE` are two separate commands. If the process crashes between them, the lock has no TTL and is permanent (deadlock).

**Fix:** Use the atomic `SET key value NX PX milliseconds` command (Redis 2.6.12+):

```
SET lock:payment:txn_123 "pod-1-unique-uuid" NX PX 30000
```

`NX` = only set if not exists, `PX 30000` = expire in 30 seconds. One atomic command.

**The owner must store a unique value:** When releasing, verify the lock still belongs to you before deleting (Lua script for atomicity):

```lua
-- Lua script for atomic check-and-delete
if redis.call("get", KEYS[1]) == ARGV[1] then
    return redis.call("del", KEYS[1])
else
    return 0
end
```

### 3.2 Redlock Algorithm (Multi-Node)

Single Redis node is a single point of failure. If the Redis node goes down after lock acquisition but before work completes — client thinks it has the lock, Redis has no record of it, another client acquires the same lock. Concurrent execution.

**Redlock** (Antirez, 2016): Acquire the lock on the majority of N independent Redis nodes (N=5 recommended).

**Algorithm:**

```
1. Record start time T1
2. Attempt to acquire lock on all 5 Redis nodes sequentially
   (use small connection timeout per node, e.g., 5ms)
3. Count successful acquisitions
4. Lock is acquired if:
   a. At least 3 nodes (N/2 + 1) responded with success
   b. Total elapsed time < lock TTL
   (validity time = TTL - elapsed - clock drift)
5. If not acquired: release from any nodes that did respond, retry
6. To release: release from ALL nodes
```

```java
// Redisson Redlock implementation
@Bean
public RedissonClient redissonClient() {
    // Connect to 5 independent Redis instances
    Config config = new Config();
    config.useSingleServer().setAddress("redis://redis1:6379");
    // ... (in practice, use 5 separate RedissonClient instances)
    return Redisson.create(config);
}

public void processPaymentWithRedlock(String transactionId) {
    // Redisson abstracts multi-node Redlock
    RLock lock1 = redissonNode1.getLock("payment:" + transactionId);
    RLock lock2 = redissonNode2.getLock("payment:" + transactionId);
    RLock lock3 = redissonNode3.getLock("payment:" + transactionId);

    RedissonRedLock redLock = new RedissonRedLock(lock1, lock2, lock3);

    boolean acquired = false;
    try {
        // Try to acquire within 100ms, hold for 30 seconds
        acquired = redLock.tryLock(100, 30_000, TimeUnit.MILLISECONDS);
        if (!acquired) {
            throw new LockAcquisitionException("Could not acquire distributed lock for: " + transactionId);
        }
        processPayment(transactionId);
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
        throw new RuntimeException("Interrupted while acquiring lock", e);
    } finally {
        if (acquired) {
            redLock.unlock();
        }
    }
}
```

### 3.3 Martin Kleppmann's Critique of Redlock

Martin Kleppmann (author of *Designing Data-Intensive Applications*) published "How to do distributed locking" arguing Redlock is fundamentally unsafe for cases requiring correctness (as opposed to efficiency).

**The core argument:**

```
Timeline of disaster:

T=0:   Client 1 acquires lock, TTL=30s
T=20s: Client 1 pauses for GC (stop-the-world pause, 15 seconds)
T=30s: Lock expires. Redis removes the key.
T=31s: Client 2 acquires the same lock.
T=35s: Client 1 GC finishes. Resumes work. THINKS it holds the lock.
       Client 1 and Client 2 both hold the lock simultaneously.
```

**The same failure happens with a single Redis node.** Redlock doesn't solve the fundamental problem — it only adds fault tolerance against Redis node failures, not against process pauses.

**Antirez's counterargument:** Redlock is designed for efficiency (avoid duplicate work), not safety (prevent data corruption). If you need safety, you need **fencing tokens**.

### 3.4 Fencing Tokens — The Correct Solution

```
                     ┌─────────────┐
Client 1 ───acquire─►│  Lock Server│──►token=33──► Client 1
                     │  (Redis/    │
Client 2 ───acquire─►│  ZooKeeper) │──►token=34──► Client 2
                     └─────────────┘

Client 1 (with old lock, expired):
  WRITE to storage with token=33 → REJECTED (storage saw token=34 already)

Client 2 (with new lock):
  WRITE to storage with token=34 → ACCEPTED
```

**Every lock acquisition returns a monotonically increasing token.** The storage backend (database, API) rejects any write whose token is less than the highest token it has seen. Even if Client 1's lock expired and its GC pause ends, its writes are rejected.

**Implementation in storage:**

```sql
-- Lock table with fencing token
CREATE TABLE distributed_operations (
    operation_id    VARCHAR(255) PRIMARY KEY,
    fencing_token   BIGINT NOT NULL,
    result          JSONB,
    processed_at    TIMESTAMP
);

-- Only accept write if fencing token is greater than what we've seen
INSERT INTO distributed_operations (operation_id, fencing_token, result)
VALUES (:operationId, :fencingToken, :result)
ON CONFLICT (operation_id) DO UPDATE
  SET result = EXCLUDED.result,
      fencing_token = EXCLUDED.fencing_token
  WHERE distributed_operations.fencing_token < EXCLUDED.fencing_token;

-- Returns 0 rows updated if fencing token was stale → client detects and aborts
```

---

## 4. Database-Based Distributed Lock

### 4.1 SELECT FOR UPDATE on a Lock Table

```sql
-- Lock table
CREATE TABLE distributed_locks (
    lock_name   VARCHAR(255) PRIMARY KEY,
    owner       VARCHAR(255),
    acquired_at TIMESTAMP,
    expires_at  TIMESTAMP
);

-- Acquire lock (within a transaction)
BEGIN;
SELECT * FROM distributed_locks
  WHERE lock_name = 'payment:txn_123'
  FOR UPDATE SKIP LOCKED;  -- Skip if locked (non-blocking)

-- If no row returned, another process has the lock
INSERT INTO distributed_locks (lock_name, owner, acquired_at, expires_at)
VALUES ('payment:txn_123', 'pod-1-uuid', NOW(), NOW() + INTERVAL '30 seconds')
ON CONFLICT (lock_name) DO NOTHING;
-- Check if insert succeeded (affected rows = 1 means acquired)
COMMIT;
```

`FOR UPDATE SKIP LOCKED` is PostgreSQL/MySQL syntax — skips rows locked by another transaction rather than blocking. Perfect for job queues and lock implementations.

### 4.2 Advisory Locks (PostgreSQL)

PostgreSQL session-level and transaction-level advisory locks — not tied to a table row, just a 64-bit integer key.

```sql
-- Session-level advisory lock (released when connection is closed)
SELECT pg_try_advisory_lock(hashtext('payment:txn_123'));  -- Returns true/false

-- Transaction-level advisory lock (released on COMMIT/ROLLBACK)
SELECT pg_try_advisory_xact_lock(hashtext('payment:txn_123'));

-- Release session-level lock
SELECT pg_advisory_unlock(hashtext('payment:txn_123'));
```

```java
// Spring JDBC advisory lock
@Service
public class AdvisoryLockService {

    @Autowired
    private JdbcTemplate jdbcTemplate;

    public boolean tryAcquireLock(String lockName) {
        long lockKey = lockName.hashCode();
        Boolean acquired = jdbcTemplate.queryForObject(
            "SELECT pg_try_advisory_lock(?)",
            Boolean.class,
            lockKey
        );
        return Boolean.TRUE.equals(acquired);
    }

    public void releaseLock(String lockName) {
        long lockKey = lockName.hashCode();
        jdbcTemplate.execute("SELECT pg_advisory_unlock(" + lockKey + ")");
    }
}
```

### 4.3 When Database Locks Are Better Than Redis

| Scenario | Prefer DB Lock | Prefer Redis Lock |
|---|---|---|
| Lock must be transactional with DB write | Yes — lock and write in same transaction | No — two separate systems can't be atomic |
| You already have a DB but no Redis | Yes — fewer moving parts | No — adds infrastructure |
| You need lock audit trail | Yes — store in DB table | No — Redis doesn't persist by default |
| High-throughput, low-latency locking | No — DB locking adds query overhead | Yes — Redis is microseconds |
| Lock TTL-based auto-expiry | Possible with cron cleanup | Yes — native EXPIRE |

> [!NOTE]
> For payment idempotency, a DB-level advisory lock or `INSERT ON CONFLICT` is often preferable to Redis. The lock lifecycle matches the transaction boundary, eliminating the TOCTOU (time-of-check to time-of-use) window.

---

## 5. ZooKeeper / etcd Based Locks

### 5.1 ZooKeeper Ephemeral Nodes

ZooKeeper uses **ephemeral nodes** — nodes that are automatically deleted when the client session ends (disconnect, crash, timeout).

```
Lock acquisition:
1. Client creates an ephemeral sequential node under /locks/payment-txn-123/
   → Creates /locks/payment-txn-123/lock-0000000001
2. Client lists children of /locks/payment-txn-123/
3. If client's node has the lowest sequence number → lock acquired
4. Otherwise → watch the node with the next lower sequence number (avoid herd)
5. When that node is deleted (owner released lock) → client's watcher fires → retry step 3

Lock release:
- Explicitly delete the ephemeral node
- OR: client disconnects → ZooKeeper auto-deletes the ephemeral node → lock released
```

**This solves the GC pause problem:** If the lock holder is paused and its ZooKeeper session expires, ZooKeeper automatically releases the lock. No TTL miscalculation.

### 5.2 Apache Curator Framework

```java
@Service
public class ZooKeeperLockService {

    private final CuratorFramework curator;

    public ZooKeeperLockService(CuratorFramework curator) {
        this.curator = curator;
    }

    public void processWithLock(String resourceId, Runnable work) throws Exception {
        InterProcessMutex lock = new InterProcessMutex(
            curator,
            "/locks/" + resourceId
        );

        if (lock.acquire(10, TimeUnit.SECONDS)) {
            try {
                work.run();
            } finally {
                lock.release();
            }
        } else {
            throw new LockAcquisitionException(
                "Could not acquire ZooKeeper lock for: " + resourceId
            );
        }
    }
}
```

**ZooKeeper vs Redis for Distributed Locks:**

| Dimension | Redis (Redisson) | ZooKeeper (Curator) |
|---|---|---|
| Performance | Microseconds per operation | Milliseconds (TCP round-trip to ZK) |
| Auto-release on crash | Only via TTL expiry (GC pause risk) | Yes — ephemeral node deleted on session expiry |
| Fairness | No — any waiter can acquire on release | Yes — sequential nodes guarantee FIFO |
| Fencing tokens | Manual implementation needed | Built-in via sequence numbers |
| Operational complexity | Simple (Redis already in stack) | High (separate ZK ensemble needed) |
| Correctness under GC pause | Unsafe (needs fencing tokens) | Safer (session expiry) |

---

## 6. Required Lock Properties

A correct distributed lock must guarantee:

| Property | Requirement | How to Achieve |
|---|---|---|
| **Mutual exclusion** | Only one client holds the lock at a time | Atomic SET NX or ZK ephemeral node |
| **No deadlock** | Lock is always eventually released even if holder crashes | TTL-based expiry (Redis) or session expiry (ZK) |
| **Fault tolerance** | Lock service failure doesn't permanently block | Redis HA (Sentinel/Cluster), ZK quorum |
| **Owner-only release** | Only the lock acquirer can release it | Store unique value; verify before DEL (Lua) |
| **Fencing** | Stale lock holders cannot corrupt data | Monotonic token; storage validates token |

---

## 7. Common Pitfalls

### Pitfall 1: Lock Expiry While Business Logic Is Still Running

```
T=0:   Acquire lock, TTL=30s
T=25s: Payment processing starts (DB query is slow)
T=30s: Lock EXPIRES
T=31s: Another pod acquires same lock
T=35s: Original pod finishes, releases lock (releases the OTHER pod's lock!)
```

**Solutions:**
1. **Lock renewal (Watchdog pattern):** Background thread extends TTL while work is in progress.
   ```java
   // Redisson does this automatically via watchdog
   RLock lock = redissonClient.getLock("payment:" + txnId);
   lock.lock(); // No TTL — Redisson watchdog renews every 10s (default 30s TTL)
   ```
2. **Make TTL much larger than expected processing time.**
3. **Use fencing tokens** — even if lock expires, storage rejects stale writes.

### Pitfall 2: GC Stop-the-World Pause

```
T=0:   Acquire lock
T=15s: JVM GC pause (30-second full GC — rare but possible with large heaps)
T=30s: Lock expires during GC pause
T=31s: Another pod acquires lock
T=45s: GC pause ends. Original pod resumes, believes it holds the lock.
```

This is the exact scenario Kleppmann describes. Redisson's watchdog **cannot renew the lock during a GC pause** because the watchdog thread is also paused.

**Mitigation:**
- Minimize GC pauses (tune GC, use G1GC/ZGC, reduce heap pressure)
- Use fencing tokens for any shared state write
- ZooKeeper ephemeral nodes (session expires, lock released)

### Pitfall 3: Releasing Another Pod's Lock

If you delete the lock key without checking ownership:

```java
// WRONG — deletes whoever currently holds the lock
redisTemplate.delete("lock:" + resourceId);

// CORRECT — Lua script for atomic check-and-delete
String luaScript = """
    if redis.call('get', KEYS[1]) == ARGV[1] then
        return redis.call('del', KEYS[1])
    else
        return 0
    end
    """;
redisTemplate.execute(new DefaultRedisScript<>(luaScript, Long.class),
    Collections.singletonList("lock:" + resourceId),
    uniqueOwnerId);
```

---

## 8. Production Implementation in Spring Boot

### Custom `@DistributedLock` Annotation

```java
// Annotation definition
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface DistributedLock {
    String key();             // SpEL expression for lock key
    long waitTime() default 5_000;     // milliseconds
    long leaseTime() default 30_000;   // milliseconds (0 = watchdog)
    TimeUnit timeUnit() default TimeUnit.MILLISECONDS;
}
```

```java
// AOP Aspect
@Aspect
@Component
@Slf4j
public class DistributedLockAspect {

    private final RedissonClient redissonClient;
    private final ExpressionParser parser = new SpelExpressionParser();

    public DistributedLockAspect(RedissonClient redissonClient) {
        this.redissonClient = redissonClient;
    }

    @Around("@annotation(distributedLock)")
    public Object around(ProceedingJoinPoint joinPoint,
                         DistributedLock distributedLock) throws Throwable {

        String lockKey = resolveKey(distributedLock.key(), joinPoint);
        RLock lock = redissonClient.getLock("distributed-lock:" + lockKey);

        boolean acquired = false;
        try {
            acquired = lock.tryLock(
                distributedLock.waitTime(),
                distributedLock.leaseTime(),
                distributedLock.timeUnit()
            );

            if (!acquired) {
                throw new LockAcquisitionException(
                    "Could not acquire distributed lock for key: " + lockKey
                );
            }

            log.debug("Acquired distributed lock: {}", lockKey);
            return joinPoint.proceed();

        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new LockAcquisitionException("Interrupted while acquiring lock: " + lockKey, e);
        } finally {
            if (acquired && lock.isHeldByCurrentThread()) {
                lock.unlock();
                log.debug("Released distributed lock: {}", lockKey);
            }
        }
    }

    private String resolveKey(String keyExpression, ProceedingJoinPoint joinPoint) {
        MethodSignature signature = (MethodSignature) joinPoint.getSignature();
        StandardEvaluationContext context = new StandardEvaluationContext();

        String[] paramNames = signature.getParameterNames();
        Object[] args = joinPoint.getArgs();
        for (int i = 0; i < paramNames.length; i++) {
            context.setVariable(paramNames[i], args[i]);
        }

        return parser.parseExpression(keyExpression).getValue(context, String.class);
    }
}
```

```java
// Usage — clean and declarative
@Service
public class PaymentService {

    @DistributedLock(
        key = "'payment:' + #request.transactionId",
        waitTime = 3_000,
        leaseTime = 0  // 0 = Redisson watchdog (auto-renew)
    )
    public PaymentResponse processPayment(PaymentRequest request) {
        // Guaranteed: only one pod executes this for a given transactionId
        return doProcessPayment(request);
    }

    @DistributedLock(
        key = "'inventory:' + #productId + ':' + #warehouseId",
        waitTime = 1_000,
        leaseTime = 10_000
    )
    public void decrementInventory(String productId, String warehouseId, int quantity) {
        inventoryRepository.decrement(productId, warehouseId, quantity);
    }
}
```

```yaml
# application.yml — Redisson configuration
spring:
  data:
    redis:
      host: redis-master
      port: 6379

redisson:
  config: |
    singleServerConfig:
      address: "redis://redis-master:6379"
      connectionPoolSize: 64
      connectionMinimumIdleSize: 10
      retryAttempts: 3
      retryInterval: 1500
      timeout: 3000
```

---

## 9. Interview Questions

**Q1: Why can't you use a single Redis SETNX for a distributed lock in a multi-master Redis setup?**

*Answer:* In a multi-master (Redis Cluster) setup, a `SETNX` is processed by a single master shard. If that master crashes before replicating to the replica, and the replica is promoted, the lock record is lost. Another client can acquire the same lock while the original holder still believes it has it. This is the race condition Redlock is designed to address — by requiring majority consensus across N independent masters, the lock cannot be lost unless a majority of masters simultaneously fail.

---

**Q2: Describe the exact scenario where a distributed lock with TTL fails to provide mutual exclusion, even when implemented correctly.**

*Answer:* Stop-the-world GC pause. Client 1 acquires lock with TTL=30s. At T=25s, a full GC pause begins and lasts 15 seconds. At T=30s, the TTL expires and the lock is deleted. At T=31s, Client 2 acquires the same lock. At T=40s, Client 1's GC pause ends — it resumes execution believing it holds the lock. Both clients are now executing the critical section concurrently. The only correct solution is fencing tokens: Client 2's write includes a higher fencing token, so even if Client 1 attempts to write, the storage layer rejects it.

---

**Q3: In a payment service, would you use Redis distributed lock or database lock for preventing duplicate payment processing? Justify.**

*Answer:* Database advisory lock or `INSERT ON CONFLICT` is preferable. Here's why: The payment record write and the idempotency check need to be atomic. With Redis lock + DB write, there's a gap between lock acquisition and DB write — they're in different systems, so they cannot be in the same transaction. If Redis locks and the DB write fails, you need compensating cleanup. With a DB-level approach, the idempotency check and payment record creation happen in a single ACID transaction — atomicity is guaranteed. Redis locks are superior for high-throughput non-transactional resources (inventory decrement, rate limiting), but for transactional correctness, DB-level locking wins.

---

**Q4: Redisson's RLock with leaseTime=0 — what does this mean and what are the risks?**

*Answer:* `leaseTime=0` activates Redisson's watchdog mechanism. The lock is given a default TTL (30 seconds), and a background daemon thread automatically renews the TTL every 10 seconds as long as the JVM is running and the lock is held. Risk: If the JVM is paused (GC, thread starvation), the watchdog thread is also paused and cannot renew. If the pause exceeds the remaining TTL window, the lock expires. Mitigation: Use G1GC or ZGC to minimize pause times, and still use fencing tokens for write correctness. The watchdog is appropriate for operations that must complete (long ETL jobs, critical sections) but should not be a substitute for fencing.

---

**Q5: How do you handle lock acquisition failure in a payment flow? What should happen to the request?**

*Answer:* Strategy depends on the context. (1) Synchronous API call: Return HTTP 409 Conflict with a Retry-After header. The client (mobile app, calling service) should retry after the suggested interval. The idempotency key ensures the retry is safe. (2) Kafka consumer: Do not commit the offset. Return the message to the partition (don't ack). The consumer will re-receive the message after `max.poll.interval.ms`. This naturally retries without data loss. (3) Asynchronous job: Send to a retry queue or mark as PENDING for a separate reconciliation job. Never drop the payment silently — always ensure it will be retried or manually inspected.

---

## 10. Revision Cheatsheet

```
DISTRIBUTED LOCK HIERARCHY
├── Single Redis node (SETNX + PX): simplest, single point of failure
├── Redlock (N=5 Redis nodes): fault tolerant, but unsafe under GC pause
│   └── Requires: N/2+1 majority, remaining TTL > elapsed + drift
├── Database (SELECT FOR UPDATE / pg_advisory_lock): transactional, slower
│   └── Best when lock must be atomic with a DB write
└── ZooKeeper ephemeral nodes: auto-release on session expiry, FIFO fairness
    └── Best for: leader election, exactly-once job scheduling

LOCK PROPERTIES (must memorize)
├── Mutual exclusion: atomic acquisition (SETNX, ZK create)
├── No deadlock: TTL (Redis) or session expiry (ZK)
├── Fault tolerance: Redis HA / ZK quorum
└── Owner-only release: unique value + Lua atomic check-and-delete

FENCING TOKENS (Kleppmann correction)
├── Lock server returns monotonic integer on each acquisition
├── Client includes token in every storage write
└── Storage rejects writes with token < max seen (last-writer-wins on token)

COMMON PITFALLS
├── GC pause → lock expires → two holders → fencing tokens fix this
├── TTL too short → expiry during processing → watchdog or larger TTL
├── Releasing another pod's lock → Lua atomic check-and-delete
└── SETNX + EXPIRE not atomic → use SET key val NX PX ms (single command)

REDISSON PATTERNS
├── lock.lock()                  → watchdog (leaseTime=0), auto-renew
├── lock.tryLock(wait, lease)    → explicit TTL, returns false if unavailable
└── @DistributedLock annotation  → AOP wrapper with SpEL key resolution
```

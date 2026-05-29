# 03 — Synchronization & Locks

> [!NOTE]
> The explicit lock API in `java.util.concurrent.locks` gives you capabilities `synchronized` simply cannot provide — timed acquisition, interruptible waiting, multiple condition variables, and fair ordering. Senior engineers know when to use each and why. The `synchronized` vs `ReentrantLock` question is almost universal in senior interviews.

---

## 1. The Lock Hierarchy — From Intrinsic to Explicit

```
Java Locking Hierarchy:
───────────────────────
Level 1: Intrinsic Locks (synchronized)
  - Built into every Java object (Object header)
  - Implicit: acquired on method/block entry, released on exit
  - Limited: no timeout, no interruptibility, single condition

Level 2: Explicit Locks (java.util.concurrent.locks)
  - ReentrantLock: drop-in synchronized replacement with more power
  - ReadWriteLock: read-write separation
  - StampedLock: optimistic reads (Java 8+)

Level 3: Non-Blocking (java.util.concurrent.atomic)
  - AtomicInteger, AtomicLong, AtomicReference, LongAdder
  - CAS (Compare-And-Swap) — hardware instruction
  - No blocking, no context switches
  - Best throughput, but limited operation types

Level 4: Higher-Level Synchronizers
  - Semaphore, CountDownLatch, CyclicBarrier, Phaser
  - Coordination primitives built on AQS (AbstractQueuedSynchronizer)
```

---

## 2. synchronized Internals — JVM Implementation

Every Java object has a **mark word** in its header (first 8 bytes on 64-bit JVM). This mark word is used for lock state.

```
Object Header Mark Word States:
────────────────────────────────
Unlocked:           [hashcode | 0 | 01]
Biased Lock:        [thread_id | epoch | 1 | 01]
Thin Lock:          [lock_record_ptr | 00]
Fat (Inflated) Lock:[pointer_to_monitor | 10]
Marked for GC:      [forwarding_ptr | 11]
```

### Lock Progression (JVM Optimizations)

**Biased Locking (Java 6-14, disabled by default in Java 15+):**  
If a lock is acquired only by one thread repeatedly, the JVM biases it to that thread. Future acquisitions require no atomic operations — just a check of the thread ID in the mark word. Revocation is expensive (requires STW or safepoint).

**Thin Lock (Lightweight Lock):**  
Low-contention scenario. Uses CAS to store a pointer to the acquiring thread's stack frame in the mark word. If CAS fails (contention), escalates to fat lock.

**Fat Lock (Inflated/Monitor Lock):**  
High-contention. Full `ObjectMonitor` is allocated. Threads queue in a wait set or entry list. Context switches are involved.

```java
// Bytecode: monitorenter / monitorexit
public void synchronizedMethod() {
    synchronized (this) {
        // monitorenter: attempt to acquire 'this' monitor
        doWork();
        // monitorexit: release monitor
    }
    // Additional monitorexit in exception handler (finally block semantics)
}
```

**Lock Elimination by JIT:**

```java
public String buildString() {
    StringBuffer sb = new StringBuffer(); // synchronized internally
    sb.append("Hello");
    sb.append(" World");
    return sb.toString();
    // JIT detects sb never escapes this method scope
    // Lock operations on sb are ELIMINATED entirely at runtime
}
```

---

## 3. ReentrantLock — Deep Dive

```java
import java.util.concurrent.locks.ReentrantLock;
import java.util.concurrent.locks.Condition;

public class AccountService {
    private final ReentrantLock lock = new ReentrantLock(); // Unfair by default
    private final ReentrantLock fairLock = new ReentrantLock(true); // Fair
    private BigDecimal balance;

    // Basic usage — must unlock in finally
    public void transfer(BigDecimal amount) {
        lock.lock();
        try {
            // Critical section
            balance = balance.subtract(amount);
        } finally {
            lock.unlock(); // ALWAYS in finally — even if exception thrown
        }
    }

    // tryLock — non-blocking acquisition attempt
    public boolean tryTransfer(BigDecimal amount) {
        if (lock.tryLock()) {
            try {
                balance = balance.subtract(amount);
                return true;
            } finally {
                lock.unlock();
            }
        }
        return false; // Could not acquire lock immediately
    }

    // tryLock with timeout — deadlock prevention
    public boolean timedTransfer(BigDecimal amount) throws InterruptedException {
        if (lock.tryLock(500, TimeUnit.MILLISECONDS)) {
            try {
                balance = balance.subtract(amount);
                return true;
            } finally {
                lock.unlock();
            }
        }
        return false; // Timeout expired
    }

    // lockInterruptibly — can be cancelled via Thread.interrupt()
    public void interruptibleTransfer(BigDecimal amount) throws InterruptedException {
        lock.lockInterruptibly(); // Throws InterruptedException if interrupted while waiting
        try {
            balance = balance.subtract(amount);
        } finally {
            lock.unlock();
        }
    }
}
```

### Fair vs Unfair Lock — Performance Tradeoff

| Property | Unfair Lock (default) | Fair Lock |
|---|---|---|
| Acquisition order | Not guaranteed — newcomer may barge ahead | FIFO — longest-waiting thread gets lock first |
| Throughput | Higher (30-100x in high-contention scenarios) | Lower |
| Starvation risk | Yes — a high-frequency thread can monopolize | No — fairness guarantee |
| Use case | Default for most throughput-sensitive code | Required when starvation is unacceptable (e.g., shared DB connection where all queries are equal) |

**Why is unfair faster?** When a lock is released, waking a queued thread requires a context switch. An unfair lock allows the thread currently running (cache hot) to re-acquire before the sleeping thread wakes — avoiding the context switch entirely.

### Condition Variables — Replacing wait/notify

```java
public class BoundedQueue<T> {
    private final ReentrantLock lock = new ReentrantLock();
    private final Condition notFull = lock.newCondition();  // Separate condition per state
    private final Condition notEmpty = lock.newCondition();
    private final Object[] items;
    private int head, tail, count;

    public void put(T item) throws InterruptedException {
        lock.lock();
        try {
            while (count == items.length) {
                notFull.await(); // wait() equivalent — releases lock
            }
            items[tail] = item;
            tail = (tail + 1) % items.length;
            count++;
            notEmpty.signal(); // notify() equivalent — wake ONE consumer
        } finally {
            lock.unlock();
        }
    }

    public T take() throws InterruptedException {
        lock.lock();
        try {
            while (count == 0) {
                notEmpty.await();
            }
            T item = (T) items[head];
            head = (head + 1) % items.length;
            count--;
            notFull.signal(); // Wake ONE producer (not all — we know exactly who to wake)
            return item;
        } finally {
            lock.unlock();
        }
    }
}
```

**Key advantage over `synchronized`:** With `wait()`/`notify()`, you have a single condition per monitor. Using `notifyAll()` wakes ALL waiting threads (producers AND consumers) even if only one needs to wake. With `Condition`, you have separate `notFull` and `notEmpty` — `signal()` on `notEmpty` wakes ONLY a consumer. This eliminates unnecessary wakeups under high contention.

---

## 4. ReadWriteLock — Concurrent Read Access

```java
import java.util.concurrent.locks.ReentrantReadWriteLock;

public class CachedData<K, V> {
    private final Map<K, V> cache = new HashMap<>();
    private final ReentrantReadWriteLock rwLock = new ReentrantReadWriteLock();
    private final Lock readLock = rwLock.readLock();
    private final Lock writeLock = rwLock.writeLock();

    public V get(K key) {
        readLock.lock(); // Multiple readers can hold simultaneously
        try {
            return cache.get(key);
        } finally {
            readLock.unlock();
        }
    }

    public void put(K key, V value) {
        writeLock.lock(); // Exclusive — blocks all readers and other writers
        try {
            cache.put(key, value);
        } finally {
            writeLock.unlock();
        }
    }
}
```

### Rules of ReadWriteLock

- Multiple threads can hold the **read lock** simultaneously
- The **write lock** is exclusive — blocks all readers and other writers
- A thread holding the write lock can downgrade to read lock (acquire read, then release write)
- A thread holding the read lock **cannot** upgrade to write lock (would deadlock)

### Read Starvation Risk

```
High read traffic scenario:
Reader-1, Reader-2, Reader-3 hold read lock
Writer-1 waiting (fair mode or not, readers keep arriving)
Reader-4 arrives and acquires read lock
Reader-5 arrives...
Writer-1 may wait indefinitely → WRITE STARVATION

Default ReentrantReadWriteLock: writers have priority over subsequent readers
(not absolute — fair mode helps but reduces throughput)
```

### StampedLock — Optimistic Reads (Java 8+)

```java
import java.util.concurrent.locks.StampedLock;

public class Point {
    private double x, y;
    private final StampedLock lock = new StampedLock();

    // Optimistic read — NO lock acquired
    public double distanceFromOrigin() {
        long stamp = lock.tryOptimisticRead(); // Returns a stamp (version)
        double curX = x, curY = y;            // Read values
        if (!lock.validate(stamp)) {           // Was there a write during our read?
            stamp = lock.readLock();           // Fallback to real read lock
            try {
                curX = x;
                curY = y;
            } finally {
                lock.unlockRead(stamp);
            }
        }
        return Math.sqrt(curX * curX + curY * curY);
    }

    // Write path
    public void move(double deltaX, double deltaY) {
        long stamp = lock.writeLock();
        try {
            x += deltaX;
            y += deltaY;
        } finally {
            lock.unlockWrite(stamp);
        }
    }
}
```

### Lock Comparison Table

| Lock Type | Read Concurrent | Write Exclusive | Upgrade | Downgrade | Optimistic Read | Reentrant |
|---|---|---|---|---|---|---|
| `synchronized` | No | Yes | N/A | N/A | No | Yes |
| `ReentrantLock` | No | Yes | N/A | N/A | No | Yes |
| `ReentrantReadWriteLock` | Yes | Yes | No | Yes | No | Yes |
| `StampedLock` | Yes | Yes | No | Yes | **Yes** | No |

> [!WARNING]
> `StampedLock` is NOT reentrant. A thread holding a write lock calling a method that tries to acquire another lock on the same `StampedLock` will deadlock. This has surprised teams in production.

---

## 5. Atomic Classes — CAS Internals

### How CAS Works

```java
// AtomicInteger.incrementAndGet() — conceptually:
public final int incrementAndGet() {
    for (;;) {
        int current = get();                      // Read current value
        int next = current + 1;                   // Compute new value
        if (compareAndSet(current, next))         // CAS: if memory still == current, write next
            return next;
        // CAS failed (another thread changed value) — retry
    }
}

// compareAndSet maps to a single CPU instruction:
// CMPXCHG on x86 — atomic compare-and-swap
// Lock-free: no mutex, no context switch, no OS involvement
// But: under high contention, CAS retries are expensive (spinning)
```

```java
AtomicInteger counter = new AtomicInteger(0);
counter.incrementAndGet();              // Thread-safe i++
counter.compareAndSet(5, 6);           // CAS: if current==5, set to 6
counter.getAndUpdate(x -> x * 2);      // Apply function atomically
counter.accumulateAndGet(10, Integer::sum); // Accumulate with a BinaryOperator
```

### The ABA Problem

```java
// ABA problem scenario:
// Thread-1 reads value A
// Thread-2 changes A → B → A (back to original)
// Thread-1's CAS succeeds (sees A == A) — but missed the intermediate changes

// Example: Lock-free stack
// Thread-1 reads top = Node(A) → next = Node(B)
// Thread-2 pops A, pops B, pushes A back (with different data or pointers)
// Thread-1's CAS(top, A_new) succeeds — but Node(B) is now garbage/reused

// Fix: AtomicStampedReference — add a version stamp
AtomicStampedReference<Node> top = new AtomicStampedReference<>(initialNode, 0);

// CAS now: if (reference == expected AND stamp == expectedStamp) → update
top.compareAndSet(expectedRef, newRef, currentStamp, currentStamp + 1);
// Even if value goes A→B→A, stamp goes 0→1→2 — CAS catches it
```

### LongAdder vs AtomicLong — High Contention Performance

```java
// AtomicLong: single cell, all threads contend on one memory location
AtomicLong atomicCounter = new AtomicLong();
atomicCounter.incrementAndGet(); // Under high contention: many CAS retries

// LongAdder: multiple cells (striped) — threads update different cells
// Final sum = base + sum(all cells)
LongAdder adder = new LongAdder();
adder.increment(); // Thread picks a cell based on thread identity — minimal contention
adder.sum();       // Read: sums all cells (slightly expensive but rare)
```

| Metric | `AtomicLong` | `LongAdder` |
|---|---|---|
| Write under low contention | Faster (single cell) | Slightly slower |
| Write under high contention | Degrades (CAS retries) | Scales well (striped cells) |
| Read (get current value) | O(1), exact | O(cells), approximate under contention |
| Memory | ~8 bytes | ~8-64 bytes depending on contention |
| Use case | CAS operations needing current value | Counters, statistics, throughput metrics |

**Production rule:** Use `LongAdder` for high-throughput counters (request count, bytes processed). Use `AtomicLong` when you need to read AND conditionally update (CAS logic).

---

## 6. Semaphore — Counting Lock

```java
// Connection pool with max 10 concurrent connections
Semaphore permits = new Semaphore(10);

public void executeQuery(String sql) throws InterruptedException {
    permits.acquire(); // Blocks until permit available. Decrements count.
    try {
        try (Connection conn = connectionPool.getConnection()) {
            conn.execute(sql);
        }
    } finally {
        permits.release(); // Return permit. Increments count.
    }
}

// Non-blocking acquisition
if (permits.tryAcquire(100, TimeUnit.MILLISECONDS)) {
    try {
        executeQuery(sql);
    } finally {
        permits.release();
    }
} else {
    throw new ServiceUnavailableException("Connection pool exhausted");
}
```

### Rate Limiting with Semaphore

```java
// Leaky bucket style: max 100 concurrent requests to downstream API
public class RateLimitedClient {
    private final Semaphore concurrencyLimit = new Semaphore(100);

    public Response callApi(Request request) throws InterruptedException {
        if (!concurrencyLimit.tryAcquire(1, TimeUnit.SECONDS)) {
            throw new RateLimitException("Too many concurrent API calls");
        }
        try {
            return httpClient.execute(request);
        } finally {
            concurrencyLimit.release();
        }
    }
}
```

**Binary Semaphore as Mutex:** `new Semaphore(1)` acts as a mutex, but unlike `ReentrantLock`, it's NOT reentrant. The same thread calling `acquire()` twice deadlocks itself. Also, any thread can `release()` — unlike locks, which can only be released by the owner.

---

## 7. CountDownLatch vs CyclicBarrier vs Phaser

### CountDownLatch

```java
// One-time countdown: wait for N events, then proceed
CountDownLatch startGate = new CountDownLatch(1);  // "Ready, set, go"
CountDownLatch endGate = new CountDownLatch(5);     // Wait for 5 workers to finish

// Worker threads
for (int i = 0; i < 5; i++) {
    executor.submit(() -> {
        startGate.await(); // All workers wait for the signal
        try {
            doWork();
        } finally {
            endGate.countDown(); // Signal completion
        }
    });
}

// Start all workers simultaneously
startGate.countDown(); // Count: 1 → 0, all workers released

// Wait for all workers to complete
endGate.await(30, TimeUnit.SECONDS);
```

### CyclicBarrier

```java
// N threads wait for each other, then ALL proceed together. Reusable.
CyclicBarrier barrier = new CyclicBarrier(4, () -> {
    // Barrier action — runs once when all threads arrive
    log.info("All threads reached checkpoint — proceeding to next phase");
});

Runnable phaseWorker = () -> {
    for (int phase = 0; phase < 3; phase++) {
        executePhase(phase);
        barrier.await(); // Wait until ALL 4 threads reach this point
        // All 4 threads proceed together to next phase
    }
};
```

### Phaser (Java 7+) — Dynamic Party Registration

```java
// Phaser: flexible replacement for both. Parties can join/deregister dynamically.
Phaser phaser = new Phaser(1); // 1 registered party (main thread)

for (Task task : tasks) {
    phaser.register(); // Register new party
    executor.submit(() -> {
        try {
            task.execute();
        } finally {
            phaser.arriveAndDeregister(); // Done — deregister
        }
    });
}

phaser.arriveAndAwaitAdvance(); // Main thread waits for all tasks
```

### Comparison Table

| Feature | `CountDownLatch` | `CyclicBarrier` | `Phaser` |
|---|---|---|---|
| Reusable | No (single use) | Yes (can reset) | Yes (phases) |
| Direction | Multiple → one (count down) | N wait for N | Flexible |
| Barrier action | No | Yes (Runnable on completion) | Override `onAdvance()` |
| Dynamic parties | No | No | Yes (register/deregister) |
| Interruption propagates | Yes | Yes (BrokenBarrierException) | Yes |
| Use case | Startup gate, test synchronization | Phased parallel computation | Pipeline stages, dynamic tasks |

---

## 8. Lock-Free Programming — When and Why

Lock-free algorithms guarantee system-wide progress even if individual threads are delayed indefinitely. They use CAS operations instead of blocking.

```java
// Lock-free stack using AtomicReference and CAS
public class LockFreeStack<T> {
    private final AtomicReference<Node<T>> top = new AtomicReference<>();

    public void push(T item) {
        Node<T> newHead = new Node<>(item);
        Node<T> oldHead;
        do {
            oldHead = top.get();
            newHead.next = oldHead;
        } while (!top.compareAndSet(oldHead, newHead)); // Retry if CAS fails
    }

    public T pop() {
        Node<T> oldHead;
        Node<T> newHead;
        do {
            oldHead = top.get();
            if (oldHead == null) return null;
            newHead = oldHead.next;
        } while (!top.compareAndSet(oldHead, newHead));
        return oldHead.item;
    }
}
```

### VarHandle (Java 9+) — Low-Level Atomic Operations

```java
import java.lang.invoke.MethodHandles;
import java.lang.invoke.VarHandle;

public class OptimizedCounter {
    private volatile int count = 0;
    private static final VarHandle COUNT;

    static {
        try {
            COUNT = MethodHandles.lookup()
                .findVarHandle(OptimizedCounter.class, "count", int.class);
        } catch (ReflectiveOperationException e) {
            throw new ExceptionInInitializerError(e);
        }
    }

    public int incrementAndGet() {
        return (int) COUNT.getAndAdd(this, 1) + 1; // Single CAS instruction
    }
}
```

`VarHandle` provides `Unsafe`-level performance without the safety risks of `sun.misc.Unsafe`. Used internally by `java.util.concurrent` classes in Java 9+.

---

## 9. Production Lock Patterns

### Lock Ordering for Multi-Resource Acquisition

```java
// Problem: Acquiring locks in different orders causes deadlock
// Fix: Establish a canonical ordering

public class TransferService {
    // Assign a stable ID to each resource
    public void transfer(Account from, Account to, BigDecimal amount) {
        // Always acquire lower ID first — deterministic ordering
        Account first  = from.getId() < to.getId() ? from : to;
        Account second = first == from ? to : from;

        synchronized (first) {
            synchronized (second) {
                if (from.getBalance().compareTo(amount) >= 0) {
                    from.debit(amount);
                    to.credit(amount);
                }
            }
        }
    }
}
```

### Avoiding Excessive Lock Scope

```java
// BAD: Entire method locked — incluces expensive I/O inside critical section
public synchronized ProcessResult processOrder(Order order) {
    validateOrder(order);               // Pure computation — doesn't need lock
    Order enriched = fetchDetails(order); // DB call — SHOULD NOT be locked
    synchronized (this) {               // Only THIS needs the lock
        return updateState(enriched);
    }
}

// GOOD: Minimize lock scope
public ProcessResult processOrder(Order order) {
    validateOrder(order);               // No lock needed
    Order enriched = fetchDetails(order); // No lock needed
    synchronized (this) {
        return updateState(enriched);   // Only critical section locked
    }
}
```

---

## 10. Real Interview Questions

**Q1: "When would you use ReentrantLock instead of synchronized?"**

Choose `ReentrantLock` when you need: (1) `tryLock()` with timeout — for deadlock prevention without lock ordering; (2) `lockInterruptibly()` — when threads need to be cancelled while waiting; (3) Multiple condition variables — `synchronized` only has one wait-set per monitor; (4) Fair locking — `new ReentrantLock(true)` for FIFO ordering; (5) Lock diagnostics — `getQueueLength()`, `isHeldByCurrentThread()` for monitoring. For straightforward mutual exclusion, `synchronized` is simpler and the JVM can optimize it with biased/thin locking.

---

**Q2: "Explain CAS. What is the ABA problem?"**

CAS (Compare-And-Swap) is an atomic CPU instruction that reads a memory location, compares it to an expected value, and only writes a new value if the comparison matches — all atomically. In Java, `AtomicInteger.compareAndSet(expected, update)` maps directly to `CMPXCHG` on x86. The ABA problem occurs when a value changes from A to B and back to A between the read and CAS check — the CAS succeeds because the value looks unchanged, but the semantic state has changed (e.g., a reused node in a lock-free list). Fix: `AtomicStampedReference` — pair the value with a monotonically increasing version stamp.

---

**Q3: "How does StampedLock differ from ReentrantReadWriteLock? What is optimistic reading?"**

`ReentrantReadWriteLock` has two modes: read (shared) and write (exclusive). `StampedLock` adds a third: optimistic read. An optimistic read acquires no lock — it reads a "stamp" (version), reads data, then validates the stamp. If no write occurred during the read, validation succeeds with no synchronization overhead at all. If validation fails (write occurred), fall back to a real read lock. This eliminates read-lock contention entirely for read-dominated workloads where writes are rare. Tradeoff: `StampedLock` is not reentrant — the thread cannot re-acquire a lock it already holds.

---

**Q4: "What is the difference between CountDownLatch and CyclicBarrier?"**

`CountDownLatch`: countdown from N to 0, then all waiting threads are released. Cannot be reset. Typically one thread (or event) decrements, many threads wait. `CyclicBarrier`: N threads all wait at the barrier, then all are released together. Can be reset and reused. Typically all parties are equal participants. Use `CountDownLatch` for "wait until initialization is complete" or "wait until N services are ready." Use `CyclicBarrier` for phased parallel computation where all workers must synchronize between phases.

---

**Q5: "LongAdder vs AtomicLong — when does LongAdder win?"**

Under low contention, `AtomicLong` is slightly faster (fewer objects, direct CAS on single cell). Under high contention — many threads incrementing simultaneously — `AtomicLong` degrades because all threads spin on the same cache line. `LongAdder` maintains a dynamically-sized array of cells, each on a separate cache line. Threads hash to different cells — most increments complete with a single successful CAS. Final sum requires reading all cells. Production rule: use `LongAdder` for throughput metrics, request counters, byte counters. Use `AtomicLong` when you need read-modify-CAS operations (e.g., "if count < limit, increment and proceed").

---

**Q6: "A thread holds a read lock and tries to acquire a write lock. What happens?"**

Deadlock. `ReentrantReadWriteLock` does not support lock upgrading. The thread holding the read lock cannot acquire the write lock without releasing the read lock first, because the write lock requires exclusive access (no active readers). If it tries without releasing, it waits for "all readers to release" — including itself — and deadlocks. To upgrade: release read lock, acquire write lock (accept that state may change between the two). `StampedLock` has the same limitation.

---

**Q7: "How would you implement a connection pool with a maximum concurrency limit?"**

```java
public class ConnectionPool {
    private final Semaphore semaphore;
    private final BlockingQueue<Connection> pool;

    public ConnectionPool(int maxConnections) {
        this.semaphore = new Semaphore(maxConnections);
        this.pool = new ArrayBlockingQueue<>(maxConnections);
        for (int i = 0; i < maxConnections; i++) {
            pool.offer(createConnection());
        }
    }

    public Connection acquire(long timeout, TimeUnit unit) throws Exception {
        if (!semaphore.tryAcquire(timeout, unit)) {
            throw new TimeoutException("No connection available within timeout");
        }
        return pool.poll(); // Semaphore guarantees pool is non-empty
    }

    public void release(Connection conn) {
        pool.offer(conn);
        semaphore.release();
    }
}
```

---

## Revision Cheatsheet

```
LOCK HIERARCHY (most primitive → most flexible)
────────────────────────────────────────────────
synchronized → ReentrantLock → ReadWriteLock → StampedLock → Atomic/CAS

REENTRANTLOCK KEY METHODS
──────────────────────────
lock()                → Block until acquired
tryLock()             → Return immediately (true/false)
tryLock(timeout)      → Timed acquisition
lockInterruptibly()   → Can be cancelled by interrupt
newCondition()        → Multiple condition variables

FAIR vs UNFAIR
──────────────
Unfair (default): Higher throughput, starvation possible
Fair:             FIFO ordering, lower throughput

CAS SUMMARY
────────────
compareAndSet(expected, update) → atomic read-compare-write
ABA problem → use AtomicStampedReference (add version stamp)
LongAdder > AtomicLong at high contention (striped cells)

STAMPED LOCK MODES
───────────────────
writeLock()         → Exclusive write
readLock()          → Shared read
tryOptimisticRead() → No lock, just stamp
validate(stamp)     → Check for concurrent write
NOT reentrant — double acquire = deadlock

SYNCHRONIZER CHEATSHEET
────────────────────────
CountDownLatch: N → 0, one-shot, many-wait
CyclicBarrier:  N wait for N, reusable, barrier action
Phaser:         dynamic parties, multiple phases

SEMAPHORE RULES
───────────────
Any thread can release (unlike locks)
Binary semaphore: NOT reentrant
Use for: concurrency limits, rate limiting, resource pools
```

> You are now ahead of ~88% of candidates who know synchronized and AtomicInteger but cannot explain CAS, ABA, StampedLock optimistic reads, or why LongAdder scales better than AtomicLong under contention.

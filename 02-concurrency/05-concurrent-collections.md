# 05 — Concurrent Collections

> [!NOTE]
> The collections you reach for in concurrent code determine correctness, performance, and whether your system survives production load. `Collections.synchronizedList()` is a trap. `ConcurrentHashMap`'s `computeIfAbsent()` atomicity is frequently misunderstood. BlockingQueue is the backbone of the producer-consumer pattern that appears in virtually every backend system.

---

## 1. Why Synchronized Wrappers Are Not Enough

```java
// Collections.synchronizedList — wraps every method in synchronized(this)
List<String> syncList = Collections.synchronizedList(new ArrayList<>());

syncList.add("a"); // synchronized — fine
syncList.get(0);   // synchronized — fine

// BUT: compound operations are NOT atomic
if (!syncList.contains("a")) { // ← releases lock after this
    syncList.add("a");          // ← acquires lock again — race condition window!
}
// Between contains() and add(), another thread can add "a"

// Iteration is not safe either
for (String s : syncList) { // Throws ConcurrentModificationException if modified
    process(s);
}
// Must manually synchronize:
synchronized (syncList) {
    for (String s : syncList) { process(s); } // Still inefficient
}
```

**The fundamental problem:** `synchronizedList` serializes every single operation. Under high read concurrency, all threads queue up for the lock even though reads don't conflict. `ConcurrentHashMap` and `CopyOnWriteArrayList` solve this through different techniques.

---

## 2. ConcurrentHashMap — Deep Dive

### Java 7: Segment-Based Lock Striping

```
Java 7 ConcurrentHashMap (16 segments by default):
┌──────────────────────────────────────────────────────────────┐
│  Segment[0]  │  Segment[1]  │  ...  │  Segment[15]          │
│  (own lock)  │  (own lock)  │       │  (own lock)            │
│  [bucket0]   │  [bucket1]   │       │  [bucket15]            │
│  [bucket16]  │  [bucket17]  │       │  ...                   │
└──────────────────────────────────────────────────────────────┘
Hash of key → determines which segment → lock only that segment
16 threads can write simultaneously (one per segment)
```

### Java 8+: CAS + Bin-Level Synchronization

```
Java 8 ConcurrentHashMap:
- No segments — uses the array bucket itself as the lock
- Empty bucket: CAS (lock-free) insertion
- Occupied bucket: synchronized on the first node of the bucket chain
- Each bucket can be independently locked → up to N_buckets concurrent writes
- When bucket chain > 8 entries: converts to TreeNode (Red-Black Tree) → O(log n)
```

```java
// Key operations and their thread-safety guarantees
ConcurrentHashMap<String, Integer> map = new ConcurrentHashMap<>();

map.put("key", 1);          // Atomic
map.get("key");             // Lock-free read (volatile read)

// computeIfAbsent — atomic read-compute-put (if absent)
// The function is NOT called if the key already exists
// If called, it's called at most once and the result is atomically inserted
LoadingCache<String, UserProfile> cache = new ConcurrentHashMap<>();
UserProfile profile = map.computeIfAbsent("userId123",
    id -> userService.fetchProfile(id)); // Called only if absent — atomic

// compute — atomic read-modify-write
map.compute("counter", (key, oldValue) -> {
    if (oldValue == null) return 1;
    return oldValue + 1; // Runs under lock on that bucket
});

// merge — combine with existing value or insert if absent
map.merge("key", 1, Integer::sum);
// Equivalent to: map.compute(key, (k, v) -> v == null ? value : remappingFn(v, value))
```

### Size() Is Approximate Under Concurrency

```java
int size = map.size(); // Not guaranteed to be exact during concurrent modifications
// Under high write concurrency, size() reads a counter that's updated via CAS
// May be slightly stale — acceptable for monitoring, not for business logic

// mappingCount() — better for large maps (returns long)
long count = map.mappingCount();

// For exact semantics: drain to a snapshot
// (but this is expensive — rethink the requirement)
```

### computeIfAbsent — The Subtle Atomicity Guarantee

```java
// WRONG: classic check-then-act race condition
if (!map.containsKey(userId)) {
    map.put(userId, new UserSession(userId)); // Two threads can both create
}

// CORRECT: computeIfAbsent is atomic — function called at most once per key
UserSession session = map.computeIfAbsent(userId, id -> new UserSession(id));
```

> [!WARNING]
> In Java 8, there is a known bug (JDK-8161372): `computeIfAbsent` can enter an infinite loop if the mapping function itself calls `computeIfAbsent` on the same map. Fixed in Java 9. In Java 8 production code, avoid recursive calls into the same map inside the mapping function.

### Null Handling

```java
// ConcurrentHashMap does NOT permit null keys or null values
map.put(null, "value"); // NullPointerException
map.put("key", null);   // NullPointerException

// Unlike HashMap which allows one null key and null values
// Reason: in concurrent context, you can't distinguish between
// "key not present" and "key mapped to null" without additional locking
```

---

## 3. CopyOnWriteArrayList

```java
// Every write creates a COPY of the entire array
CopyOnWriteArrayList<EventListener> listeners = new CopyOnWriteArrayList<>();

// Write: O(n) — copies entire array, writes to copy, replaces reference atomically
listeners.add(new MyListener()); // Expensive if called frequently

// Read: O(1) — no locking, iterates snapshot
for (EventListener listener : listeners) { // Thread-safe iteration
    listener.onEvent(event);               // No ConcurrentModificationException
    // Safe even if another thread adds a listener concurrently
    // Iterator sees the snapshot at time of iteration start
}
```

### When CopyOnWriteArrayList Is Right (and Wrong)

| Scenario | Verdict | Reason |
|---|---|---|
| Event listener registries | Excellent | Listeners registered at startup, fired frequently (high read) |
| Security filter chains | Excellent | Filters added rarely, evaluated on every request |
| Observable/observer lists | Good | Mostly reads, infrequent subscribe/unsubscribe |
| Request processing queue | Terrible | Frequent writes → O(n) copy on every add → GC pressure |
| Cache invalidation list | Bad | Too many writes |

```java
// Spring's ApplicationEventMulticaster uses this pattern internally
// Your service discovering registered beans at startup, then iterating on every request
// is a perfect CopyOnWriteArrayList use case
```

---

## 4. BlockingQueues — The Backbone of Producer-Consumer

### Queue Types

| Queue | Bounded | Ordering | Special Feature |
|---|---|---|---|
| `ArrayBlockingQueue(n)` | Yes | FIFO | Array-backed, pre-allocated — better GC |
| `LinkedBlockingQueue()` | No (2^31-1) | FIFO | Separate head/tail locks (higher throughput) |
| `LinkedBlockingQueue(n)` | Yes | FIFO | Bounded — preferred over array for most uses |
| `PriorityBlockingQueue` | No | Priority | Natural order or Comparator |
| `DelayQueue` | No | Expiry time | Elements available only after their delay expires |
| `SynchronousQueue` | Zero capacity | N/A | Direct handoff — put blocks until a take arrives |

### Method Semantics — Critical Interview Question

| Method | Behavior When Queue Full (offer/put) | Behavior When Empty (poll/take) |
|---|---|---|
| `add(e)` / `remove()` | Throws `IllegalStateException` | Throws `NoSuchElementException` |
| `offer(e)` / `poll()` | Returns `false` / `null` | Returns `false` / `null` |
| `offer(e, t, u)` / `poll(t, u)` | Blocks up to timeout | Blocks up to timeout |
| `put(e)` / `take()` | **Blocks indefinitely** | **Blocks indefinitely** |

```java
BlockingQueue<Task> queue = new ArrayBlockingQueue<>(100);

// Producer
queue.put(task);          // Blocks if full — natural backpressure
queue.offer(task);        // Returns false if full — non-blocking
queue.offer(task, 500, TimeUnit.MILLISECONDS); // Timed — best for most production use

// Consumer
Task task = queue.take();               // Blocks if empty — waits for work
Task task = queue.poll();               // Returns null if empty
Task task = queue.poll(1, TimeUnit.SECONDS); // Timed poll — good for graceful shutdown
```

### SynchronousQueue — The Zero-Capacity Handoff

```java
// SynchronousQueue: no storage — a put() blocks until a take() is called
// Perfect for:
// 1. Thread rendezvous (one thread passes directly to another)
// 2. Thread pool with Executors.newCachedThreadPool() (direct handoff)

SynchronousQueue<Request> handoff = new SynchronousQueue<>();

// Thread-1 (producer): will block until Thread-2 is ready to receive
handoff.put(request);

// Thread-2 (consumer): will block until Thread-1 is ready to deliver
Request req = handoff.take();
// At this point, both threads are synchronized — Thread-1 knows Thread-2 has the request
```

### DelayQueue — Scheduled Execution

```java
class DelayedTask implements Delayed {
    private final long executeAt; // epoch millis

    @Override
    public long getDelay(TimeUnit unit) {
        return unit.convert(executeAt - System.currentTimeMillis(), TimeUnit.MILLISECONDS);
    }

    @Override
    public int compareTo(Delayed other) {
        return Long.compare(this.getDelay(TimeUnit.MILLISECONDS),
                           other.getDelay(TimeUnit.MILLISECONDS));
    }
}

DelayQueue<DelayedTask> scheduler = new DelayQueue<>();
scheduler.put(new DelayedTask(System.currentTimeMillis() + 5000)); // 5s delay

// Consumer thread: take() blocks until first task's delay has expired
DelayedTask task = scheduler.take(); // Waits up to 5 seconds
task.execute();
```

**Production use cases for DelayQueue:** Retry scheduling with backoff, session expiration, lease renewal, cache TTL management, message rescheduling.

---

## 5. ConcurrentLinkedQueue — Non-Blocking Queue

```java
// Lock-free queue using CAS (Michael-Scott algorithm)
ConcurrentLinkedQueue<Task> queue = new ConcurrentLinkedQueue<>();

queue.offer(task); // Non-blocking — always returns true (unbounded)
queue.poll();      // Non-blocking — returns null if empty
queue.peek();      // Non-blocking — look without removing

// Characteristics:
// - Unbounded (no backpressure mechanism)
// - No blocking operations — no put()/take()
// - Weakly consistent iterator — may or may not see concurrent modifications
// - size() is O(n) — traverses the entire queue
```

### ConcurrentLinkedQueue vs BlockingQueue

| Property | `ConcurrentLinkedQueue` | `BlockingQueue` |
|---|---|---|
| Blocking | Never | Yes (put/take) |
| Bounded | Never (unbounded) | Optional |
| Backpressure | None | Yes (blocking or rejection) |
| Throughput | Higher at very low contention | Better suited for producer-consumer coordination |
| Use case | Lock-free work accumulation | Thread pool work queues, pipelines |

**Use `ConcurrentLinkedQueue` when:** Tasks are submitted asynchronously and you have other mechanisms to limit input rate. Use `BlockingQueue` when producers should slow down when consumers can't keep up.

---

## 6. Producer-Consumer Pattern — Full Implementation

```java
public class OrderProcessingPipeline {
    private final BlockingQueue<Order> inboundQueue;
    private final BlockingQueue<ProcessedOrder> outboundQueue;
    private final ExecutorService producerPool;
    private final ExecutorService consumerPool;
    private volatile boolean running = true;

    public OrderProcessingPipeline(int queueCapacity, int consumerCount) {
        this.inboundQueue = new ArrayBlockingQueue<>(queueCapacity);
        this.outboundQueue = new LinkedBlockingQueue<>(queueCapacity);
        this.producerPool = Executors.newFixedThreadPool(2);
        this.consumerPool = Executors.newFixedThreadPool(consumerCount);
    }

    public void start() {
        // Producer: ingests orders from external source
        producerPool.submit(() -> {
            while (running) {
                try {
                    Order order = orderSource.nextOrder();
                    if (!inboundQueue.offer(order, 100, TimeUnit.MILLISECONDS)) {
                        metrics.increment("order.queue.full"); // Queue full — backpressure
                        log.warn("Inbound queue full, dropping or retrying order: {}", order.getId());
                    }
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                    break;
                }
            }
        });

        // Consumer: processes orders
        for (int i = 0; i < consumerPool.getCorePoolSize(); i++) {
            consumerPool.submit(() -> {
                while (running || !inboundQueue.isEmpty()) { // Drain on shutdown
                    try {
                        Order order = inboundQueue.poll(500, TimeUnit.MILLISECONDS);
                        if (order != null) {
                            ProcessedOrder result = processOrder(order);
                            outboundQueue.put(result);
                        }
                    } catch (InterruptedException e) {
                        Thread.currentThread().interrupt();
                        break;
                    }
                }
            });
        }
    }

    public void shutdown() {
        running = false;
        producerPool.shutdown();
        consumerPool.shutdown();
        try {
            consumerPool.awaitTermination(30, TimeUnit.SECONDS); // Drain queue
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

### Thread Pool Using BlockingQueue as Work Queue

```java
// This is literally what ThreadPoolExecutor does internally
// Understanding it makes you understand thread pools at a deeper level:

public class SimpleThreadPool {
    private final BlockingQueue<Runnable> workQueue;
    private final List<Thread> workers;

    public SimpleThreadPool(int threads, int queueCapacity) {
        this.workQueue = new ArrayBlockingQueue<>(queueCapacity);
        this.workers = new ArrayList<>(threads);

        for (int i = 0; i < threads; i++) {
            Thread worker = new Thread(() -> {
                while (!Thread.currentThread().isInterrupted()) {
                    try {
                        Runnable task = workQueue.take(); // Block waiting for work
                        task.run();
                    } catch (InterruptedException e) {
                        Thread.currentThread().interrupt(); // Restore interrupted status
                        break;
                    }
                }
            }, "worker-" + i);
            worker.start();
            workers.add(worker);
        }
    }

    public boolean submit(Runnable task) {
        return workQueue.offer(task); // Non-blocking — returns false if full
    }
}
```

---

## 7. Disruptor Pattern — Ultra-High Throughput

The LMAX Disruptor is a ring buffer data structure designed for inter-thread messaging at single-digit microsecond latency. It is used in LMAX's trading platform, Log4j 2's async logging, and high-frequency trading systems.

### Why It Outperforms BlockingQueue

```
BlockingQueue problems:
1. Producer and consumer contend on the same lock (or CAS head/tail)
2. Each entry is separately allocated on the heap — cache misses
3. Memory barriers for every operation — expensive on multi-core

Disruptor design:
1. Pre-allocated ring buffer — all slots allocated upfront, no GC pressure
2. Single sequence counter — producers CAS on a sequence number, not the slot
3. Cache-line padding — sequence numbers padded to 64 bytes to prevent false sharing
4. No locks — pure CAS + memory barriers only when needed

Throughput: BlockingQueue ≈ 5-10M msg/sec
            Disruptor    ≈ 20-100M msg/sec
```

```java
// Log4j 2 uses Disruptor for async logging
// In log4j2.xml:
// <AsyncLogger name="com.example" level="debug"/>
// Every log call publishes to the ring buffer — non-blocking in your app thread
// Background thread reads from ring buffer and writes to disk/console
```

> [!TIP]
> You don't need to implement Disruptor in an interview. Know what it is, why it exists, and what problem it solves. Being able to say "for ultra-low latency inter-thread communication, I'd look at LMAX Disruptor — it avoids lock contention and GC pressure through pre-allocated ring buffers" signals senior-level awareness.

---

## 8. Real Interview Questions

**Q1: "Why can't you use Collections.synchronizedList() for a concurrent check-then-act operation?"**

`synchronizedList` wraps each individual method in a `synchronized` block, but compound operations are not atomic. A check (`contains`) and a subsequent action (`add`) are two separate synchronized calls with a window between them where another thread can modify the list. To perform atomic compound operations, you must manually `synchronized` on the list object for the entire duration of the check and the action. This is expensive and error-prone. Prefer `CopyOnWriteArrayList` for read-heavy workloads or `ConcurrentHashMap` for map operations where atomic compound operations (`computeIfAbsent`, `putIfAbsent`) are available.

---

**Q2: "Explain ConcurrentHashMap's internal locking model in Java 8."**

Java 8 removed segment-based locking. Each bucket (array slot) in the internal table acts as its own lock. For an empty bucket, insertion uses a CAS operation — completely lock-free. For a non-empty bucket, the JVM locks on the first node of the bucket chain using `synchronized`. This means concurrent writes to different buckets proceed without contention, and reads (`get`) are always lock-free (they use `volatile` reads of bucket contents). When a chain grows beyond 8 nodes, it converts to a `TreeNode` (red-black tree) for O(log n) performance. `size()` uses a `baseCount` with `CounterCell` striping (similar to `LongAdder`) — it's accurate but requires reading all cells.

---

**Q3: "What is the difference between put() and offer() on a BlockingQueue?"**

`put()` blocks indefinitely if the queue is full — it releases the calling thread to wait until space is available. `offer()` returns `false` immediately if full without blocking. `offer(e, timeout, unit)` blocks for up to the specified duration. In production code: use `offer(e, timeout)` rather than `put()` in producers — it allows you to log, alert, apply backpressure logic, or retry when the queue is full. Blind `put()` can cause producers to hang indefinitely with no visibility into the issue.

---

**Q4: "When would you use CopyOnWriteArrayList over ArrayList with synchronization?"**

When the read-to-write ratio is very high and iteration is the dominant operation. `CopyOnWriteArrayList` provides: (1) Lock-free iteration — no need to synchronize externally; (2) No `ConcurrentModificationException` — iterators see a snapshot from creation time; (3) Simple API. The cost is O(n) writes. Classic use cases: event listener registries in application frameworks, security filter chains registered at startup. Avoid it when writes are frequent — the copy-on-write cost dominates and GC pressure from discarded arrays becomes significant.

---

**Q5: "How would you implement a thread-safe cache that computes values lazily and only once?"**

```java
public class SafeCache<K, V> {
    private final ConcurrentHashMap<K, V> cache = new ConcurrentHashMap<>();
    private final Function<K, V> loader;

    public SafeCache(Function<K, V> loader) {
        this.loader = loader;
    }

    public V get(K key) {
        // computeIfAbsent is atomic — loader called at most once per key
        // Even if two threads call get(key) simultaneously for the same absent key,
        // only one will call loader. The other blocks until it completes.
        return cache.computeIfAbsent(key, loader);
    }
}
```

Caveat: The Java 8 CHM bug (potential infinite loop in `computeIfAbsent` if the loader calls `computeIfAbsent` on the same map) — mitigated in Java 9+. For production, also consider Guava `LoadingCache` or Caffeine for TTL, eviction, and refresh-ahead.

---

**Q6: "What's SynchronousQueue useful for?"**

SynchronousQueue has zero storage capacity — a `put` blocks until a consumer calls `take`, and vice versa. It implements a rendezvous: two threads synchronize at the point of handoff. Use cases: (1) `Executors.newCachedThreadPool()` uses it so tasks go directly to idle threads or create new threads — no queuing delay; (2) Pipeline stages where you want to guarantee a consumer receives the item before the producer continues; (3) Thread coordination where you need acknowledgment of receipt. It is NOT useful when you want buffering — use `ArrayBlockingQueue` for that.

---

## Revision Cheatsheet

```
WHY SYNCHRONIZED WRAPPERS FAIL
────────────────────────────────
Each method is synchronized independently
Compound operations (check-then-act, iterate-and-modify) are NOT atomic
Need external synchronization for compound ops → defeats concurrency

CONCURRENTHASHMAP
──────────────────
Java 8: CAS for empty buckets, synchronized on first node for non-empty
No null keys or values (NullPointerException)
get() → always lock-free
computeIfAbsent() → atomic, function called at most once per key
size() → approximate (striped counters, read at point in time)

COPYONWRITEARRAYLIST
──────────────────────
Write: O(n) — full array copy
Read: O(1), lock-free, iterator sees snapshot
Use: read-heavy, write-rare (event listeners, filter chains)
Avoid: frequent writes

BLOCKINGQUEUE METHOD DECISION
───────────────────────────────
put() / take()          → block forever (simple pipelines)
offer(e, t, u) / poll(t, u) → timed (production preference)
offer(e) / poll()       → non-blocking, returns false/null

QUEUE TYPE SELECTION
──────────────────────
ArrayBlockingQueue(n)   → bounded FIFO, pre-allocated
LinkedBlockingQueue(n)  → bounded FIFO, separate head/tail locks
PriorityBlockingQueue   → unbounded, priority-ordered
DelayQueue              → timed execution, scheduling
SynchronousQueue        → zero capacity, direct handoff

PRODUCER-CONSUMER SHUTDOWN
───────────────────────────
Set volatile running = false
Use poll(timeout) not take() → can check running flag
Drain queue before shutdown: while (!queue.isEmpty()) { ... }
awaitTermination() on executor
```

> You are now ahead of ~87% of candidates who know that ConcurrentHashMap exists but cannot explain its locking model, null handling rationale, or why computeIfAbsent has a Java 8 recursion bug. Combining this with the CompletableFuture file makes you formidable in any senior Java interview.

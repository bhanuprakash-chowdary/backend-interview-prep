# Java Memory Model — The Contract Between Your Code and the CPU

> [!NOTE]
> Every senior Java concurrency question is rooted in the Java Memory Model (JMM). Without understanding JMM, you cannot explain why `volatile` exists, why double-checked locking was broken for years, or why `synchronized` does more than just mutual exclusion. This is the theoretical foundation that makes everything else in concurrency make sense.

---

## 1. Why JMM Matters

At 25+ LPA companies, concurrency bugs are production catastrophes. A misunderstood `volatile` caused a major financial platform to serve stale exchange rates for hours. A missing `happens-before` relationship caused a configuration cache to serve old values after an update. Interviewers at these companies ask JMM questions because they have felt the pain.

"Why is double-checked locking broken without `volatile`?" is not an academic question. It is a question about whether you understand instruction reordering, CPU caches, and the guarantees that the JMM provides.

---

## 2. The Problem JMM Solves — Why We Need a Memory Model at All

Modern CPUs and compilers do not execute your code in the order you wrote it.

### 2.1 CPU Caches

```
Thread 1 (CPU Core 1)          Thread 2 (CPU Core 2)
       │                               │
       ▼                               ▼
  L1 Cache (fast,                 L1 Cache (fast,
   private to core)                private to core)
       │                               │
       ▼                               ▼
  L2 Cache (shared or private)   L2 Cache
       │                               │
       └──────────────┬────────────────┘
                      ▼
                Main Memory (RAM) — slow
```

When Thread 1 writes `x = 1`, the write may stay in Core 1's L1 cache and **not be flushed to main memory** immediately. Thread 2, running on Core 2, may read `x` from its own cache or from main memory and see the **stale value 0**. Without explicit synchronization, there is **no guarantee** Thread 2 will ever see the write from Thread 1.

### 2.2 Instruction Reordering

Both compilers (javac, JIT) and CPUs reorder instructions for performance. This reordering is invisible within a single thread (as-if-serial semantics) but becomes visible across threads.

```java
// Written as:
int a = 1;
int b = 2;

// CPU may execute as:
int b = 2;
int a = 1;
// Single-threaded: identical result
// Multi-threaded: another thread reading both a and b in sequence
//                 might see (a=0, b=2) or (a=1, b=0) — violating programmer expectation
```

**JMM's job:** Define exactly which reorderings are allowed and which synchronization mechanisms prevent them.

---

## 3. Happens-Before — The Foundation of Thread Safety

The JMM defines thread safety in terms of **happens-before** relationships. If action A happens-before action B, then:
1. All writes performed by A are visible to B
2. A appears to execute before B (from B's perspective)

Happens-before is **transitive**: if A hb B and B hb C, then A hb C.

### 3.1 The Six Happens-Before Rules

| Rule | Description |
|------|-------------|
| **Program Order Rule** | Each action in a thread happens-before every action that comes later in that thread's program order |
| **Monitor Lock Rule** | An unlock on a monitor happens-before every subsequent lock on that same monitor |
| **Volatile Variable Rule** | A write to a volatile field happens-before every subsequent read of that same volatile field |
| **Thread Start Rule** | `Thread.start()` on a thread happens-before any action in the started thread |
| **Thread Join Rule** | All actions in a thread happen-before any action in another thread that successfully returns from `join()` on that thread |
| **Transitivity Rule** | If A hb B and B hb C, then A hb C |

```java
// Demonstration of Monitor Lock Rule:
int sharedData = 0;
Object lock = new Object();

// Thread 1:
synchronized(lock) {
    sharedData = 42; // Write
} // Unlock — happens-before Thread 2's lock

// Thread 2:
synchronized(lock) {  // Lock — everything from Thread 1's unlock is visible here
    assert sharedData == 42; // Guaranteed to see 42
}
```

---

## 4. volatile — Deep Dive

### 4.1 What volatile Guarantees

`volatile` provides two guarantees:

1. **Visibility:** A write to a volatile variable is immediately made visible to all threads. Reads always fetch from main memory, never from CPU cache.
2. **Ordering:** Writes to volatile variables cannot be reordered with preceding reads/writes. Reads from volatile variables cannot be reordered with subsequent reads/writes. This is implemented via **memory barriers**.

**What volatile does NOT guarantee:** Atomicity on compound operations.

```java
volatile int count = 0;

// WRONG — not thread-safe:
count++;
// This is: read count → increment → write count
// Three operations. volatile makes read/write individually visible
// but doesn't make the read-increment-write atomic as a unit.
// Two threads can both read 0, both increment to 1, both write 1 → lost update.

// Correct for atomicity: use AtomicInteger
AtomicInteger count = new AtomicInteger(0);
count.incrementAndGet(); // CAS — atomic
```

### 4.2 Double-Checked Locking — The Classic Broken Pattern

```java
// BROKEN — Java 5 and earlier, Java 5+ without volatile:
class Singleton {
    private static Singleton instance; // NOT volatile

    public static Singleton getInstance() {
        if (instance == null) {            // Check 1 (unsynchronized)
            synchronized (Singleton.class) {
                if (instance == null) {    // Check 2 (synchronized)
                    instance = new Singleton(); // PROBLEM IS HERE
                }
            }
        }
        return instance;
    }
}

// Why is it broken? Object creation is NOT atomic:
// instance = new Singleton() decomposes to:
// 1. Allocate memory for Singleton object
// 2. Initialize fields (run constructor)
// 3. Assign reference to `instance`
//
// JIT/CPU can reorder steps 2 and 3:
// 1. Allocate memory
// 3. Assign reference (instance is now non-null, but uninitialized!)
// 2. Initialize fields
//
// Thread B does Check 1, sees instance != null (step 3 done),
// returns it, and uses an UNINITIALIZED object.
```

```java
// CORRECT — volatile prevents the reordering:
class Singleton {
    private static volatile Singleton instance; // volatile is REQUIRED

    public static Singleton getInstance() {
        if (instance == null) {
            synchronized (Singleton.class) {
                if (instance == null) {
                    instance = new Singleton(); // volatile write = full memory barrier
                    // Steps 1 → 2 → 3 are ordered. 3 cannot happen before 2.
                }
            }
        }
        return instance;
    }
}
```

> [!TIP]
> Battle-tested interview insight: Most candidates say "volatile prevents reordering." Push further: explain *which specific reordering* — the constructor steps being reordered relative to the reference assignment. The interviewer wants to know you understand the mechanism, not just the rule.

### 4.3 Memory Barriers Inserted by volatile

```
Write to volatile X:
  [LoadLoad barrier]  ← ensures prior loads complete
  [LoadStore barrier] ← ensures prior loads/stores complete
  Write X
  [StoreStore barrier] ← ensures this store completes before later stores
  [StoreLoad barrier]  ← most expensive — ensures all threads see this write

Read from volatile X:
  [LoadLoad barrier]  ← ensures this read is not moved before earlier reads
  [LoadStore barrier]
  Read X
```

`StoreLoad` barrier (full fence) is the most expensive — it flushes the write buffer and invalidates cache lines. This is why volatile reads/writes are slower than regular reads/writes, but faster than `synchronized`.

### 4.4 When NOT to Use volatile

```java
// volatile is INSUFFICIENT for:
volatile long counter;
counter++;          // Not atomic — three steps

volatile long balance;
if (balance > 0) { // read
    balance -= amount; // write — not atomic with the read
}

// volatile IS sufficient for:
volatile boolean stopFlag;       // simple flag written by one thread, read by others
volatile ConfigSnapshot config;  // fully constructed immutable object reference swap
```

---

## 5. final Field Semantics

`final` fields have a special guarantee in the JMM: **safe publication**. A properly constructed object (constructor completes before reference is shared) with `final` fields guarantees that all threads see the correctly initialized values of those fields, **without any synchronization**.

```java
// Safe publication with final:
class ImmutableConfig {
    private final String host;
    private final int port;
    private final List<String> endpoints; // the list reference is final, not the list itself

    ImmutableConfig(String host, int port, List<String> endpoints) {
        this.host = host;
        this.port = port;
        this.endpoints = Collections.unmodifiableList(new ArrayList<>(endpoints));
        // Constructor completes here — JMM guarantees final fields
        // are visible to all threads that obtain a reference to this object
    }
}

// This is safe — no volatile or synchronized needed:
ImmutableConfig config = new ImmutableConfig("localhost", 8080, list);
sharedReference = config; // Publish — other threads see fully initialized final fields
```

> [!WARNING]
> The safe publication guarantee ONLY applies if the reference doesn't escape during construction:
> ```java
> class UnsafePublish {
>     final int value;
>     static UnsafePublish instance; // Don't do this
>
>     UnsafePublish(int v) {
>         instance = this; // Escaping 'this' before constructor completes
>         this.value = v;  // Another thread reading instance.value may see 0
>     }
> }
> ```

---

## 6. Common Visibility Bugs

### 6.1 Stale Read Without volatile

```java
// Classic visibility bug:
class StopTask implements Runnable {
    private boolean stopped = false; // NOT volatile

    @Override
    public void run() {
        while (!stopped) { // May read from CPU cache — NEVER sees update
            doWork();
        }
    }

    public void stop() {
        stopped = true; // Written to Core 1's cache — may not reach main memory
    }
}

// Thread 1 calls stop()
// Thread 2 running run() may loop FOREVER — it reads stale 'false' from its cache
```

```java
// Fix:
private volatile boolean stopped = false; // Forces main memory read on each iteration
```

### 6.2 Publication Without Synchronization

```java
// Bug: Partially constructed object visible to other threads
class DataHolder {
    int[] data;
    boolean ready = false;

    void init() {
        data = new int[]{1, 2, 3}; // Write 1
        ready = true;               // Write 2
        // CPU/JIT may reorder: ready=true BEFORE data is assigned
    }

    void consume() {
        if (ready) {          // Sees ready=true
            use(data[0]);     // data may still be null — NPE
        }
    }
}

// Fix: make ready volatile, or use synchronized for both init() and consume()
```

---

## 7. synchronized vs volatile vs AtomicInteger

| | `synchronized` | `volatile` | `AtomicInteger` |
|--|---------------|------------|-----------------|
| Visibility | Yes | Yes | Yes |
| Ordering/Barriers | Full fence on enter/exit | Read/write barriers | CAS includes memory barrier |
| Atomicity | Yes (entire block) | No (individual read/write only) | Yes (single variable ops) |
| Mutual exclusion | Yes (only one thread enters) | No | No (CAS-based, no blocking) |
| Performance | Slowest (contention + barrier) | Fast (no locking) | Fast (CAS, no OS involvement) |
| Blocking | Yes (threads wait for lock) | No | No |
| Use case | Multi-step compound operations, object state changes | Flags, single-reference swaps, stop conditions | Counters, statistics, CAS-based algorithms |
| Java package | Language keyword | Language keyword | `java.util.concurrent.atomic` |

```java
// When to use each:

// volatile: single writer, multiple readers, simple flag or reference swap
volatile boolean cacheInvalidated = false;
volatile ServiceConfig currentConfig = null; // atomic reference swap

// AtomicInteger: concurrent counter, statistics, CAS-based retry loops
AtomicInteger requestCount = new AtomicInteger(0);
requestCount.incrementAndGet();

// synchronized: multi-step operation that must be atomic as a unit
synchronized void transfer(Account from, Account to, BigDecimal amount) {
    from.debit(amount);
    to.credit(amount);
    // Both operations must happen atomically — volatile can't do this
}
```

---

## 8. Instruction Reordering Examples

```java
// Example: Can x and y both be 0 after both threads finish?
int x = 0, y = 0;
int a = 0, b = 0;

// Thread 1:        // Thread 2:
a = 1;              b = 1;
x = b; // reads b   y = a; // reads a

// Intuition says: either a=1 happens before y=a reads it, or not. x=y=0 seems impossible.
// Reality: CPU can reorder "x = b" before "a = 1" in Thread 1's instruction stream.
//          (They are independent in Thread 1 — reorder is safe from Thread 1's view)
// Result: x=0 (reads b=0 before Thread 2 writes b=1)
//         y=0 (reads a=0 before Thread 1 writes a=1)
// Both x and y are 0 — THIS IS REAL AND HAPPENS ON x86/ARM

// Fix: volatile on a and b prevents the reordering
volatile int a = 0;
volatile int b = 0;
```

---

## 9. Production Reality

### 9.1 Double-Checked Locking in Spring Singletons

Spring's singleton beans are created with double-checked locking internally in `DefaultSingletonBeanRegistry`. The volatile flag is `singletonObjects` (a `ConcurrentHashMap`). Spring handles this correctly — but if you implement your own singleton registry, you must understand this pattern.

### 9.2 Lazy Initialization Holder (Better Than DCL)

```java
// The Initialization-on-Demand Holder pattern
// Thread-safe, no volatile, no synchronized, lazy initialization
class ExpensiveService {
    
    private ExpensiveService() {
        // Heavy initialization
    }
    
    // JVM guarantees class initialization is atomic and happens-before first use
    private static class Holder {
        static final ExpensiveService INSTANCE = new ExpensiveService();
        // Class loaded lazily — only when Holder.INSTANCE is first accessed
    }
    
    public static ExpensiveService getInstance() {
        return Holder.INSTANCE; // ClassLoader guarantees visibility
    }
}
```

**Why this works without volatile:** JVM guarantees that class initialization (the `static final` field assignment in `Holder`) happens-before any code that reads `Holder.INSTANCE`. The class loader's synchronization mechanism provides the necessary happens-before relationship.

### 9.3 StampedLock vs ReadWriteLock

```java
// ReadWriteLock — classic, pessimistic reads
ReadWriteLock rwLock = new ReentrantReadWriteLock();
// Read: multiple readers can hold the read lock simultaneously
// Write: exclusive — no readers or writers during write
// Problem: writers can starve under heavy read load

// StampedLock (Java 8+) — optimistic reads
StampedLock stampedLock = new StampedLock();

// Optimistic read (NO lock acquisition — just a stamp):
long stamp = stampedLock.tryOptimisticRead();
double x = this.x;
double y = this.y;
if (!stampedLock.validate(stamp)) {
    // Someone wrote while we were reading — fall back to read lock
    stamp = stampedLock.readLock();
    try {
        x = this.x;
        y = this.y;
    } finally {
        stampedLock.unlockRead(stamp);
    }
}
// No lock acquired in the common case — dramatically faster under read-heavy workload
```

| | `synchronized` | `ReentrantReadWriteLock` | `StampedLock` |
|--|---------------|--------------------------|---------------|
| Reader concurrency | No | Yes | Yes |
| Optimistic reads | No | No | Yes |
| Reentrant | Yes | Yes | No |
| Condition support | Yes | Yes | No |
| Best for | General use | Read-heavy, infrequent writes | Read-heavy, very frequent reads |

---

## 10. Interview Questions

**Q1: A flag `running` is read by Thread 2 but only written by Thread 1. It is not volatile. Is this a bug?**

<details><summary>Answer</summary>

Yes, this is a bug in the JMM. Without `volatile`, there is no happens-before relationship between Thread 1's write and Thread 2's read. Thread 2 may read a stale value from its CPU cache indefinitely. In practice:
- On x86 (strong memory model): this may work most of the time due to cache coherence
- On ARM/PowerPC (weaker memory model): the stale read is more likely and happens sooner
- With JIT optimization: the JIT may hoist the read out of a loop entirely if it doesn't see a volatile annotation, caching it in a register — Thread 2 then **never** sees the update

Fix: `volatile boolean running`. This forces every read of `running` to go to main memory and prevents the JIT from hoisting it.
</details>

---

**Q2: Why is the following `LazyInit` NOT thread-safe without volatile?**

```java
class LazyInit {
    private static LazyInit instance;
    public static LazyInit get() {
        if (instance == null) instance = new LazyInit();
        return instance;
    }
}
```

<details><summary>Answer</summary>

Three problems:
1. **Not atomic:** Two threads can both see `instance == null` and both create a new `LazyInit`. Different threads may use different instances (no shared state issue here, but wastes resources and breaks identity equality).
2. **Visibility:** One thread's write to `instance` may not be visible to another thread (no volatile, no synchronized).
3. **Partial construction:** The reference may be assigned before the constructor fully completes due to instruction reordering. A second thread may obtain a non-null but uninitialized instance.

Fix options in order of preference:
1. Initialization-on-Demand Holder pattern (simplest, most idiomatic)
2. `volatile` + double-checked locking
3. `synchronized` on the whole method (correct but prevents concurrent access always)
4. `enum` singleton pattern (Joshua Bloch's Effective Java recommendation)
</details>

---

**Q3: What does `volatile` guarantee for a 64-bit `long` or `double`?**

<details><summary>Answer</summary>

On 32-bit JVMs, reads and writes of `long` and `double` (64-bit types) are NOT guaranteed to be atomic. The JVM may perform two 32-bit operations. A thread can read the high 32 bits from one write and the low 32 bits from another write — a "word tearing" bug.

`volatile` guarantees **atomic** read/write for all types including `long` and `double`. This is one often-overlooked use case for `volatile` even without multithreaded concerns: `volatile long` guarantees you never read a torn value.

On modern 64-bit JVMs running on 64-bit hardware, `long` and `double` reads/writes are usually atomic in practice — but this is a hardware guarantee, not a JMM guarantee. `volatile` is the only way to get the JMM guarantee.
</details>

---

**Q4: What is the difference between `happens-before` and "executed before"?**

<details><summary>Answer</summary>

"Executed before" is about wall-clock time — action A happened at time T1 and action B happened at time T2 > T1.

"Happens-before" is about **visibility guarantees** — if A happens-before B, then all writes done by A and all operations ordered-before A are visible to B and all operations ordered-after B.

Critically: happens-before does NOT require A to execute before B in real time. It is a guarantee about visibility and ordering from the perspective of the program's observable effects.

Two actions can execute at the same real time and still have a happens-before relationship if they are in the same thread (program order rule). Two actions can execute sequentially in real time but have no happens-before relationship if they are in different threads without synchronization.

This distinction matters for lock-free algorithms — you need happens-before guarantees between threads, and real-time ordering alone doesn't provide them.
</details>

---

**Q5: Can you use volatile for a List field that is read and written by multiple threads?**

<details><summary>Answer</summary>

`volatile` on a List field guarantees **visibility of the reference** — when you swap the reference with a new List, other threads will see the new reference. It does NOT make the List's contents thread-safe.

```java
volatile List<String> list = new ArrayList<>();

// Thread 1:
list.add("item"); // NOT thread-safe — mutating the underlying list
                  // volatile doesn't protect the list's internal state

// Thread 2:
int size = list.size(); // May see concurrent modification

// Safe usage of volatile List:
// Only replace entire references, never mutate the list after publishing it:
List<String> newList = new ArrayList<>(list);
newList.add("item");
list = newList; // volatile write — other threads see the new reference atomically
                // (Copy-on-write pattern)
```

For mutable shared collections, use `CopyOnWriteArrayList` or a `synchronized` collection, not just `volatile`.
</details>

---

## 11. Revision Cheatsheet

| Concept | Key Rule | Common Mistake |
|---------|----------|---------------|
| Happens-before | Transitive visibility and ordering guarantee | Confusing with "executes before" in real time |
| volatile visibility | Forces main memory read/write, prevents cache reads | Thinking volatile makes compound ops atomic |
| volatile ordering | Prevents reordering across volatile write/read | Thinking any write/read provides ordering |
| volatile on long/double | Guarantees atomic 64-bit access | Forgetting that non-volatile long/double can be torn on 32-bit JVMs |
| Double-checked locking | Requires volatile on the singleton field | Using without volatile — broken due to constructor reordering |
| Initialization Holder | JVM class loading provides happens-before | Doesn't work if the class can be loaded by multiple ClassLoaders |
| final fields | Safe publication without sync (if no `this` escape) | Mutating collections that are `final` references (reference is safe, content is not) |
| synchronized | Both mutex AND memory barrier (full fence) | Thinking it only provides mutual exclusion, not visibility |
| Program Order Rule | Per-thread ordering is always preserved | Reordering is only visible across threads |
| Memory barriers | volatile write → StoreLoad fence (expensive) | Thinking volatile is "almost free" — it isn't, but cheaper than synchronized |

---

> You are now ahead of ~80% of candidates who use `volatile` and `synchronized` without understanding the JMM contract that makes them work.

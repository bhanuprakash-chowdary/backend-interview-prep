# Java Backend — Rapid Revision Cheatsheet

> [!TIP]
> **Use this file 30 minutes before your interview.** Scan tables, don't re-read prose. If something feels fuzzy, that's your cue — spend 2 minutes on that section only.

---

## 1. JVM Memory Areas

| Area | What's Stored | Size Limit | Shared? | GC Collected? |
|------|--------------|------------|---------|---------------|
| **Heap** | Objects, arrays, class instances | `-Xmx` (default ~256MB) | Yes (all threads) | Yes |
| **Young Gen (Eden + S0/S1)** | Newly created objects | ~1/3 of heap | Yes | Minor GC |
| **Old Gen (Tenured)** | Long-lived objects, promoted from young | ~2/3 of heap | Yes | Major/Full GC |
| **Metaspace** | Class metadata, method bytecode | Native memory (no hard limit by default) | Yes | On class unloading |
| **Stack** | Local variables, method call frames, references | `-Xss` (default 512KB-1MB) | No (per thread) | No — frame popped |
| **PC Register** | Address of current bytecode instruction | Small, fixed | No (per thread) | No |
| **Native Method Stack** | Native (JNI) method frames | Platform-dependent | No (per thread) | No |
| **Code Cache** | JIT-compiled native code | `-XX:ReservedCodeCacheSize` | Yes | On deoptimization |

> [!NOTE]
> **PermGen → Metaspace (Java 8+):** PermGen had a fixed size and caused `OutOfMemoryError: PermGen space`. Metaspace uses native memory — configure with `-XX:MaxMetaspaceSize` in production.

---

## 2. GC Algorithms Comparison

| Algorithm | Throughput | Pause Time | Use Case | JVM Flag |
|-----------|-----------|------------|----------|----------|
| **Serial GC** | Low | High (stop-the-world) | Single-core, small heaps, CLI tools | `-XX:+UseSerialGC` |
| **Parallel GC** | High | High (stop-the-world, multi-thread) | Batch jobs, throughput > latency | `-XX:+UseParallelGC` |
| **CMS (deprecated)** | Medium | Low (concurrent phases) | Low-latency apps; removed Java 14 | `-XX:+UseConcMarkSweepGC` |
| **G1 GC** | High | Predictable (~200ms default) | **Default Java 9+**, general-purpose | `-XX:+UseG1GC` |
| **ZGC** | Very High | Ultra-low (<10ms) | Large heaps (TB-scale), Java 15+ production | `-XX:+UseZGC` |
| **Shenandoah** | High | Ultra-low (<10ms) | Red Hat-driven, heap-size independent | `-XX:+UseShenandoahGC` |
| **Epsilon GC** | N/A | None (no GC at all) | Performance testing, short-lived jobs | `-XX:+UseEpsilonGC` |

**G1 GC Key Tuning Knobs:**
```
-XX:MaxGCPauseMillis=200       # Target max pause (soft goal)
-XX:G1HeapRegionSize=16m       # Region size (1MB-32MB, power of 2)
-XX:InitiatingHeapOccupancyPercent=45  # When to start concurrent marking
```

---

## 3. Collections Big-O Cheatsheet

| Collection | get/access | add/put | remove | contains | Ordered? | Null? | Notes |
|-----------|-----------|---------|--------|----------|----------|-------|-------|
| **ArrayList** | O(1) | O(1) amort / O(n) insert | O(n) | O(n) | Yes (index) | Yes | Best for random access |
| **LinkedList** | O(n) | O(1) | O(1) at ptr | O(n) | Yes (insert) | Yes | Good for queue/deque ops |
| **HashMap** | O(1) avg | O(1) avg | O(1) avg | O(1) avg | No | Yes (1 null key) | Java 8: treeifies at 8 nodes |
| **LinkedHashMap** | O(1) | O(1) | O(1) | O(1) | Insertion | Yes | LRU cache pattern |
| **TreeMap** | O(log n) | O(log n) | O(log n) | O(log n) | Sorted (natural) | No | Red-black tree |
| **HashSet** | N/A | O(1) avg | O(1) avg | O(1) avg | No | Yes (1 null) | Backed by HashMap |
| **TreeSet** | N/A | O(log n) | O(log n) | O(log n) | Sorted | No | Backed by TreeMap |
| **LinkedHashSet** | N/A | O(1) | O(1) | O(1) | Insertion | Yes | Predictable iteration |
| **PriorityQueue** | O(1) peek | O(log n) | O(log n) | O(n) | Heap order | No | Not thread-safe |
| **ArrayDeque** | O(1) | O(1) amort | O(1) | O(n) | Insertion | No | Preferred over Stack/LinkedList |
| **ConcurrentHashMap** | O(1) | O(1) | O(1) | O(1) | No | No | Segment/bucket locking |
| **CopyOnWriteArrayList** | O(1) | O(n) | O(n) | O(n) | Yes | Yes | Read-heavy, rare writes |

> [!WARNING]
> **HashMap treeification:** When a bucket exceeds 8 entries (and table size >= 64), Java 8 converts the linked list to a red-black tree. This prevents O(n) worst case on hash collisions (HashDoS attack mitigation).

---

## 4. Concurrency Primitives Quick Reference

| Primitive | Purpose | Key Method(s) | Thread-Safe | Notes |
|-----------|---------|---------------|-------------|-------|
| **synchronized** | Mutual exclusion on object monitor | `synchronized(obj)` | Yes | Reentrant; can deadlock |
| **volatile** | Visibility guarantee across CPUs | Field declaration | Partial | No atomicity for compound ops |
| **ReentrantLock** | Flexible mutex with try/timed lock | `lock()`, `unlock()`, `tryLock()` | Yes | Must unlock in finally |
| **ReentrantReadWriteLock** | Multiple readers OR one writer | `readLock()`, `writeLock()` | Yes | Read-heavy optimization |
| **StampedLock** | Optimistic read + read/write | `tryOptimisticRead()`, `validate()` | Yes | Java 8; no reentrant |
| **AtomicInteger/Long** | Lock-free atomic ops on primitives | `getAndIncrement()`, `compareAndSet()` | Yes | CAS-based |
| **AtomicReference** | Lock-free atomic ops on objects | `compareAndSet()` | Yes | ABA problem possible |
| **Semaphore** | Control concurrent access (N permits) | `acquire()`, `release()` | Yes | Rate limiting, connection pools |
| **CountDownLatch** | One-time gate — wait for N events | `countDown()`, `await()` | Yes | Not reusable |
| **CyclicBarrier** | N threads wait for each other | `await()` | Yes | Reusable; can trigger action |
| **Phaser** | Flexible multi-phase sync | `arrive()`, `awaitAdvance()` | Yes | Replaces both above |
| **Exchanger** | Two threads swap objects | `exchange(V)` | Yes | Handoff point |
| **BlockingQueue** | Thread-safe producer-consumer queue | `put()`, `take()`, `offer()`, `poll()` | Yes | `LinkedBlockingQueue`, `ArrayBlockingQueue` |
| **ThreadLocal** | Per-thread storage | `get()`, `set()`, `remove()` | N/A | Memory leak risk in thread pools |
| **CompletableFuture** | Async pipeline composition | `thenApply()`, `thenCompose()` | Yes | Non-blocking chains |

---

## 5. Thread States

```
                          ┌──────────────────────────────────────────┐
                          │                                          │
    new Thread()          │  start()       CPU scheduled            │
    ─────────────► NEW ──►│─────────► RUNNABLE ◄──────────────────►│
                          │                │                         │
                          │                │ I/O, sleep, lock        │
                          │                ▼                         │
                          │  ┌─────────────────────────────────┐    │
                          │  │   BLOCKED (waiting for lock)    │    │
                          │  │   WAITING (wait(), join())       │    │
                          │  │   TIMED_WAITING (sleep(n),      │    │
                          │  │     wait(timeout), join(n))      │    │
                          │  └─────────────────────────────────┘    │
                          │                │                         │
                          │     lock acquired / notified             │
                          │                │                         │
                          │                ▼                         │
                          │           TERMINATED                     │
                          │        (run() completed)                 │
                          └──────────────────────────────────────────┘
```

| State | Trigger | Exit Condition |
|-------|---------|----------------|
| **NEW** | `new Thread()` | `start()` called |
| **RUNNABLE** | `start()` / unblocked | Completes, blocks, or yields |
| **BLOCKED** | Waiting for `synchronized` monitor | Lock acquired |
| **WAITING** | `wait()`, `join()`, `LockSupport.park()` | `notify()`, `notifyAll()`, thread ends |
| **TIMED_WAITING** | `sleep(n)`, `wait(n)`, `join(n)` | Timeout or interrupt |
| **TERMINATED** | `run()` returns or throws | Final state |

---

## 6. Lock Types Comparison

| Feature | `synchronized` | `ReentrantLock` | `ReadWriteLock` | `StampedLock` | `AtomicInteger` |
|---------|---------------|-----------------|-----------------|---------------|-----------------|
| **Reentrant** | Yes | Yes | Yes | No | N/A |
| **Try-lock** | No | Yes (`tryLock()`) | Yes | Yes | N/A |
| **Timed lock** | No | Yes (`tryLock(n,u)`) | Yes | Yes | N/A |
| **Interruptible** | No | Yes | Yes | Yes | N/A |
| **Fair mode** | No | Yes (constructor) | Yes | No | N/A |
| **Condition variables** | `wait()/notify()` | `newCondition()` | Per lock | No | N/A |
| **Read concurrency** | No | No | Yes | Yes | N/A |
| **Optimistic read** | No | No | No | Yes | N/A |
| **Lock-free** | No | No | No | No | Yes (CAS) |
| **Performance** | Good | Slightly better | Better (read-heavy) | Best (read-heavy) | Best (single var) |
| **Requires finally** | No | YES — critical | YES | YES | No |

> [!WARNING]
> Always unlock `ReentrantLock` in a `finally` block. Failing to do so causes permanent deadlock if an exception occurs.

---

## 7. CompletableFuture API Quick Reference

| Method | Input | Output | Use Case |
|--------|-------|--------|----------|
| `supplyAsync(Supplier)` | `Supplier<T>` | `CF<T>` | Start async computation |
| `runAsync(Runnable)` | `Runnable` | `CF<Void>` | Fire-and-forget async task |
| `thenApply(Function)` | `T → U` | `CF<U>` | Transform result (sync) |
| `thenApplyAsync(Function)` | `T → U` | `CF<U>` | Transform result (async) |
| `thenAccept(Consumer)` | `T → void` | `CF<Void>` | Consume result, no return |
| `thenRun(Runnable)` | `void → void` | `CF<Void>` | Run after completion, no input |
| `thenCompose(Function)` | `T → CF<U>` | `CF<U>` | **Flat-map** — chain async tasks |
| `thenCombine(CF, BiFunction)` | Two CFs + combiner | `CF<V>` | Combine two independent results |
| `allOf(CF...)` | Array of CFs | `CF<Void>` | Wait for ALL to complete |
| `anyOf(CF...)` | Array of CFs | `CF<Object>` | Respond to FIRST completion |
| `exceptionally(Function)` | `Throwable → T` | `CF<T>` | Handle exception, provide fallback |
| `handle(BiFunction)` | `(T, Throwable) → U` | `CF<U>` | Handle both result and exception |
| `whenComplete(BiConsumer)` | `(T, Throwable) → void` | `CF<T>` | Side effect on completion |
| `get()` | — | T | Block until done (throws checked) |
| `join()` | — | T | Block until done (throws unchecked) |
| `complete(T)` | T | boolean | Manually complete future |
| `completeExceptionally(Throwable)` | Throwable | boolean | Manually fail future |

```java
// Production pattern: parallel service calls with timeout
CompletableFuture<UserProfile> userFuture = CompletableFuture
    .supplyAsync(() -> userService.getProfile(userId), executor);

CompletableFuture<AccountBalance> balanceFuture = CompletableFuture
    .supplyAsync(() -> accountService.getBalance(userId), executor);

CompletableFuture<DashboardResponse> result = userFuture
    .thenCombine(balanceFuture, DashboardResponse::new)
    .orTimeout(2, TimeUnit.SECONDS)
    .exceptionally(ex -> DashboardResponse.fallback());
```

---

## 8. Top 20 Java Interview One-Liners

| # | Question | Answer |
|---|----------|--------|
| 1 | What is `volatile`? | Guarantees visibility across CPU caches — reads/writes go to main memory; does NOT provide atomicity for compound operations. |
| 2 | What is CAS (Compare-And-Swap)? | Atomic hardware instruction: "if memory[addr] == expected, set it to newValue, else fail" — used by all `Atomic*` classes; basis of lock-free algorithms. |
| 3 | What is escape analysis? | JVM optimization that determines if an object can be allocated on the stack instead of heap — reduces GC pressure; happens in JIT compilation. |
| 4 | What is false sharing? | Two threads modifying different variables that share a CPU cache line, causing unnecessary cache invalidation; fix with `@Contended` or padding. |
| 5 | What is the happens-before relationship? | JMM guarantee that all actions before a write are visible after a corresponding read — ensures predictable memory ordering between threads. |
| 6 | What is the difference between `wait()` and `sleep()`? | `wait()` releases the monitor lock and must be called in a `synchronized` block; `sleep()` holds all locks and is purely a timer. |
| 7 | What is a memory leak in Java? | Objects are reachable via references (usually in static collections, thread locals, listeners) but never used again — GC can't collect reachable objects. |
| 8 | What is string interning? | `String.intern()` adds string to the string pool (in heap since Java 7) — identical literals share the same object reference. |
| 9 | What is the difference between `==` and `equals()`? | `==` compares references (memory addresses); `equals()` compares logical value — critical for String, Integer (-128 to 127 cache), etc. |
| 10 | What is the diamond problem in Java? | Interface default method conflict when a class implements two interfaces with the same default method — resolved by overriding in the implementing class. |
| 11 | What is a `ForkJoinPool`? | Work-stealing thread pool for recursive divide-and-conquer tasks; backing pool for `CompletableFuture.supplyAsync()` and parallel streams. |
| 12 | What is `ThreadLocal`'s memory leak risk? | In thread pools, threads are reused — `ThreadLocal` values persist across tasks if not `remove()`d, causing data leaks between requests. |
| 13 | What is the difference between `HashMap` and `Hashtable`? | `Hashtable` is legacy, synchronized on every method (slow), no nulls; `HashMap` is unsynchronized, allows null key/value — use `ConcurrentHashMap` instead. |
| 14 | What is `var` in Java 10+? | Local variable type inference — compiler infers the type from the right-hand side; only for local variables, not fields or method signatures. |
| 15 | What is sealed class (Java 17)? | `sealed class Shape permits Circle, Rectangle` — restricts which classes can extend it; enables exhaustive pattern matching. |
| 16 | What is the difference between `Callable` and `Runnable`? | `Callable<V>` returns a result and can throw checked exceptions; `Runnable` returns void and cannot throw checked exceptions. |
| 17 | What is soft vs weak reference? | `SoftReference` is collected only under memory pressure (good for caches); `WeakReference` is collected at any GC cycle (good for canonical maps). |
| 18 | What is a `Phaser` vs `CyclicBarrier`? | `Phaser` supports dynamic party registration and multiple phases; `CyclicBarrier` is fixed-party, single-phase with optional action at barrier. |
| 19 | What is method inlining? | JIT optimization that replaces a method call with the method body to avoid call overhead — happens for hot methods under 35 bytecodes. |
| 20 | What is `record` in Java 16? | Immutable data carrier with auto-generated constructor, `equals()`, `hashCode()`, `toString()` and accessor methods — replaces boilerplate POJOs. |

---

## 9. Common Java Gotchas

- **Integer caching:** `Integer a = 127; Integer b = 127; a == b` is `true`. `Integer a = 128; Integer b = 128; a == b` is `false`. Always use `.equals()`.
- **String `+` in loops:** Creates O(n) intermediate strings. Use `StringBuilder` in loops, or `String.join()`, `collectors.joining()`.
- **Checked exceptions in lambdas:** Lambdas don't declare checked exceptions — you must wrap in try-catch or use a custom functional interface.
- **`ConcurrentModificationException`:** Iterating a collection while modifying it. Use `Iterator.remove()`, `removeIf()`, or a copy.
- **`NullPointerException` in unboxing:** `Integer x = null; int y = x;` → NPE on unboxing. Null map values cause silent NPEs.
- **`HashMap` not thread-safe:** Concurrent modification can cause infinite loops in Java 7 (resize race). Always use `ConcurrentHashMap` in multithreaded code.
- **`static` field memory leaks:** Static collections (especially in frameworks/plugins) hold references preventing GC of entire class hierarchies.
- **`finalize()` is evil:** Called at unpredictable time, may never be called, revives objects — use `Cleaner` (Java 9+) or try-with-resources instead.
- **`Arrays.asList()` is fixed-size:** Returns a fixed-size list backed by the array — `add()`/`remove()` throws `UnsupportedOperationException`. Use `new ArrayList<>(Arrays.asList(...))`.
- **`List.of()` is immutable and null-hostile:** `List.of(1, null, 3)` throws NPE. `List.of()` throws on `add()`/`set()`.
- **`Calendar` and `Date` are broken:** Mutable, not thread-safe, confusing API. Always use `java.time.*` (Java 8+).
- **`double` arithmetic:** `0.1 + 0.2 != 0.3`. Use `BigDecimal` for financial calculations (Razorpay — critical!).
- **Overriding `equals()` without `hashCode()`:** Breaks HashMap/HashSet contract — equal objects must have equal hash codes.
- **`Optional.get()` without `isPresent()`:** Still throws `NoSuchElementException` — defeats the purpose. Use `orElse()`, `orElseThrow()`, `ifPresent()`.
- **Thread pool starvation:** Submitting blocking tasks to `ForkJoinPool` or a small fixed pool starves other tasks — use separate pools for blocking I/O.

---

## 10. Java 8–17 Key Features Timeline

| Version | Key Feature | Practical Use |
|---------|-------------|---------------|
| **Java 8** | Lambda expressions & functional interfaces | Shorter callbacks, event handlers |
| **Java 8** | Stream API | Bulk data processing without loops |
| **Java 8** | `Optional<T>` | Explicit null handling in APIs |
| **Java 8** | `java.time` (JSR-310) | Immutable, thread-safe date/time |
| **Java 8** | Default/static interface methods | API evolution without breaking changes |
| **Java 8** | `CompletableFuture` | Async non-blocking pipelines |
| **Java 9** | Module system (JPMS) | Encapsulation of JDK internals |
| **Java 9** | `List.of()`, `Map.of()` | Immutable collection factories |
| **Java 9** | `StackWalker` | Efficient stack frame inspection |
| **Java 10** | `var` (local type inference) | Less boilerplate in local declarations |
| **Java 11** | HTTP Client (standard) | Modern async HTTP without Apache HC |
| **Java 11** | `String.isBlank()`, `strip()`, `lines()` | Better string utilities |
| **Java 12** | Switch expressions (preview) | Assignment from switch, no fall-through |
| **Java 13** | Text blocks (preview) | Multi-line strings for JSON/SQL/HTML |
| **Java 14** | `record` (preview) | Immutable data classes |
| **Java 14** | Helpful NullPointerException messages | Shows which variable was null |
| **Java 15** | Sealed classes (preview) | Controlled inheritance hierarchies |
| **Java 16** | `record` (standard) | Replace Lombok `@Value` / DTOs |
| **Java 16** | `instanceof` pattern matching | Eliminate explicit cast after check |
| **Java 17** | Sealed classes (standard) | ADT-style class hierarchies |
| **Java 17** | Enhanced switch with patterns | Exhaustive type switching |
| **Java 17** | Stronger encapsulation of JDK internals | `--add-opens` required for reflection |

> [!TIP]
> **Interview pattern:** When asked "What's your favorite Java 8+ feature?" — answer: **CompletableFuture + Streams** because they directly solved real production problems (async calls, batch data transformation). Never say "lambdas" — too generic.

---

*Last updated: Pre-interview revision. Cross-reference with `02-spring-cheatsheet.md` for Spring-specific details.*

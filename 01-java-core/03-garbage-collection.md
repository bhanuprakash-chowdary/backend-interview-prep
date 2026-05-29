# Garbage Collection — Production-Critical JVM Behavior

> [!NOTE]
> GC is a TOP interview topic at 25+ LPA companies. Production engineers at Razorpay, PhonePe, and Swiggy have all debugged latency spikes caused by GC pauses. They ask about GC not to test textbook knowledge but to find out if you understand how to tune it for real workloads.

---

## 1. Why GC Matters in Production

Your service processes 5,000 requests/second. Each request creates 200 short-lived objects. The GC runs a Young GC every 500ms, taking 15ms. Your p99 latency jumps to 200ms every second — all your SLOs are breached. **This is not hypothetical.** It is a daily occurrence at high-scale companies.

GC problems manifest as:
- Latency spikes at regular intervals (GC pause pattern)
- Gradual OOM as Old Gen fills with objects you forgot to expire
- Full GC cascades under high load — positive feedback loop
- Container OOM kills from uncontrolled native memory + heap

If you cannot explain G1GC's region model and how to tune `-XX:MaxGCPauseMillis`, you cannot own production services at scale.

---

## 2. GC Algorithm Comparison

| Algorithm | Java Version | Stop-the-World Pauses | Throughput | Heap Footprint | Best For |
|-----------|-------------|----------------------|-----------|----------------|---------|
| Serial | All | Full GC pause | Moderate | Low | Single-threaded, tiny heaps, CLI tools |
| Parallel (Throughput) | All (default Java 8) | Young + Full GC pause | Highest | Low | Batch jobs, offline processing, throughput > latency |
| CMS | Java 6-8 (deprecated Java 9, removed Java 14) | Short initial mark/remark pauses | High | High (fragmentation) | Low-latency web apps — superseded by G1 |
| G1GC | Java 7+ (default Java 9+) | Short, predictable pauses | High | Moderate | General-purpose, balanced latency/throughput |
| ZGC | Java 11+ (production Java 15+) | Sub-millisecond (< 1ms) | Slightly lower than G1 | High (colored pointers) | Ultra-low latency, large heaps |
| Shenandoah | Java 12+ (Red Hat) | Sub-millisecond | Similar to ZGC | High | Same as ZGC, different implementation |

**Choosing between them:**
- Default Spring Boot service with 2-4 GB heap: **G1GC**
- Payment processing / trading systems needing < 1ms GC pause: **ZGC**
- Batch Spark/Flink jobs: **Parallel GC** (throughput, not latency, matters)
- Microservice in container with 512MB heap: **Serial or G1GC**

---

## 3. G1GC Deep Dive — Production-Critical

G1GC is the most important collector to understand for senior Java interviews. It is the default in Java 9+ and the standard in most production environments.

### 3.1 Region-Based Heap

```
Traditional generational heap (CMS/Parallel):
┌────────────────────────────┬─────────────────────────────────┐
│       Young Generation     │         Old Generation           │
│  ┌─────────┬─────┬──────┐  │                                 │
│  │  Eden   │ S0  │  S1  │  │                                 │
│  └─────────┴─────┴──────┘  │                                 │
└────────────────────────────┴─────────────────────────────────┘
(Contiguous memory regions — fixed sizes)

G1GC heap:
┌───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┐
│ E │ E │ E │ S │ O │ O │ E │ S │ O │ H │ H │ E │ O │ O │ E │ O │
└───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┘
E=Eden, S=Survivor, O=Old, H=Humongous (spans multiple regions)

Key: Regions can switch roles. A region that was Old Gen can become Eden after being collected.
```

**Default region size:** Heap / 2048, range 1MB-32MB (always power of 2). For a 4GB heap: ~2MB regions.

**Why regions?** G1 selects which regions to collect based on **garbage density** — it collects regions with the most garbage first (hence "Garbage First"). This allows G1 to meet a pause time target by only collecting enough regions to fit within the time budget.

### 3.2 Remembered Sets and Card Tables

**The problem:** When collecting the Young Generation, G1 must find all references from Old Gen regions → Young Gen regions. Scanning the entire Old Gen defeats the purpose of generational collection.

**Card Tables:** The heap is divided into 512-byte **cards**. When a write happens (a reference update), the JVM marks that card as "dirty" (a card table entry). This is the **write barrier** — a small overhead on every reference write.

**Remembered Sets (RSet):** Each G1 region has a Remembered Set — a table of cards in other regions that contain references INTO this region. During Young GC, G1 only scans the cards in RSets of collected regions, not the entire Old Gen.

**Overhead:** RSets consume memory (~10-20% of heap in some applications). Under heavy reference churn (large graphs of interconnected old objects), RSet maintenance can consume significant CPU time.

### 3.3 GC Cycle Types

**Young GC (Evacuation Pause) — Stop-the-World:**
```
Trigger: Eden fills up
Process:
  1. STW — all application threads pause
  2. Identify live objects in Eden + filled Survivor regions
  3. Copy live objects to empty Survivor or Old regions
  4. Reclaim evacuated regions
Duration: Usually 10-200ms depending on heap size and live object count
```

**Concurrent Marking (mostly concurrent):**
```
Trigger: Heap usage crosses G1HeapWastePercent (default 45%)
Process:
  1. Initial Mark (STW, piggybacks on Young GC)
  2. Root Region Scan (concurrent)
  3. Concurrent Mark (concurrent — application runs during this)
  4. Remark (STW — short)
  5. Cleanup (STW — very short, then concurrent)
```

**Mixed GC (Stop-the-World):**
```
Trigger: Concurrent marking completes
Process: Collect ALL Young regions + some Old regions (selected by garbage density)
Goal: Reclaim Old Gen without a Full GC
Duration: Similar to Young GC — G1 limits how many Old regions it collects per cycle
```

**Full GC (Serial Mark-Compact) — AVOID IN PRODUCTION:**
```
Trigger: 
  - G1 cannot evacuate objects fast enough (allocation failure)
  - Humongous object allocation when heap is fragmented
  - Explicit System.gc()
Process: Single-threaded mark-compact of ENTIRE heap
Duration: Can be 10-60 SECONDS for large heaps
Impact: Every request hangs. This is a production incident.
```

### 3.4 Humongous Objects

Objects larger than **50% of a G1 region size** are considered "Humongous" and allocated directly in the Old Generation (contiguous regions).

```java
// With 2MB G1 regions:
// Objects > 1MB are humongous

byte[] bigArray = new byte[1_500_000]; // Humongous — 1.5MB, goes straight to Old Gen
                                       // Never goes through Young Gen
                                       // Only collected during Full GC or mixed GC

// Problem: Kafka consumers reading large messages create humongous objects
// frequently → Old Gen fills up → frequent Full GCs

// Mitigation:
// 1. Increase region size: -XX:G1HeapRegionSize=4m (less objects become humongous)
// 2. Process large messages in chunks
// 3. Reuse byte[] buffers instead of allocating new ones
```

### 3.5 Pause Time Target

```bash
-XX:MaxGCPauseMillis=200  # Default: 200ms
```

G1 attempts to meet this target by:
1. Adjusting Young Gen size (larger Young Gen → fewer GC cycles but longer pauses)
2. Limiting the number of Old Gen regions collected in each Mixed GC

> [!WARNING]
> `MaxGCPauseMillis` is a **goal**, not a guarantee. If the heap is nearly full, G1 must collect what it must collect, even if it exceeds the target. Observe actual pause times in GC logs — don't assume the target is met.

```bash
# Tuning example for a 4GB service with 200ms pause target:
-Xms4g -Xmx4g
-XX:+UseG1GC
-XX:MaxGCPauseMillis=200
-XX:G1HeapRegionSize=4m          # 4MB regions (4GB/1024 would give 4MB)
-XX:InitiatingHeapOccupancyPercent=45  # Start concurrent marking at 45% heap usage
-XX:G1ReservePercent=10          # Reserve 10% for evacuation headroom
```

---

## 4. ZGC — Ultra-Low Latency

ZGC (Java 11+ experimental, Java 15+ production) achieves sub-millisecond GC pauses even for multi-terabyte heaps.

### 4.1 How ZGC Achieves Low Latency

**Colored pointers:** ZGC stores metadata about objects directly in the 64-bit pointer (using unused upper bits on x86-64). This allows concurrent relocation without stopping application threads.

**Load barriers:** Every pointer dereference runs a small code snippet (load barrier) that checks if the object has been relocated and fixes the pointer if needed. This is different from write barriers (used by G1) — ZGC's barrier runs on reads, not writes.

**Concurrent phases:**
```
ZGC cycle:
  Pause Mark Start (< 1ms STW)    ← very short
  Concurrent Mark (concurrent)    ← application runs
  Pause Mark End (< 1ms STW)      ← very short  
  Concurrent Prepare Reloc        ← application runs
  Pause Relocate Start (< 1ms STW) ← very short
  Concurrent Relocate             ← application runs
  
Total STW: < 3ms for the entire cycle
```

### 4.2 ZGC vs G1GC Trade-offs

| | G1GC | ZGC |
|--|------|-----|
| Pause time | 10-200ms (typical), can spike to seconds | Sub-millisecond (< 1ms) |
| Throughput | Higher (less overhead) | 10-15% throughput reduction (load barriers) |
| Memory overhead | RSets (~10-20%) | Colored pointers + multi-mapped memory (moderate) |
| Heap support | Up to ~64GB practical | Up to 16TB |
| Java version | Java 9+ | Java 15+ (production) |
| Warm-up | Standard JIT | Standard JIT + barrier overhead until JIT-compiled |

**When to choose ZGC:**
- Payment systems, trading platforms where GC-induced latency spikes breach SLOs
- Interactive services with p99 SLO < 100ms
- Large heaps (> 32GB) where G1GC pause times are unacceptably long

**When to stay with G1GC:**
- Standard API services where 200ms GC pause is acceptable
- Limited heap (< 8GB) where G1GC overhead is minimal
- Applications where throughput is more important than individual request latency

---

## 5. GC Tuning — Systematic Approach

### 5.1 Heap Sizing

```bash
# Production best practice: -Xms == -Xmx
-Xms8g -Xmx8g

# WHY:
# 1. Prevents heap resizing latency spikes at runtime
# 2. Pre-allocates memory at startup — no surprise OOM later
# 3. Predictable memory footprint for container resource limits
# 4. OS allocates physical pages only when needed (demand paging) — 
#    setting Xms=Xmx doesn't mean all 8GB is immediately in RAM

# Container sizing rule of thumb:
# Container limit = Xmx + (Off-heap: ~512MB for Netty, codec, Metaspace, etc.)
# Example: 4GB container limit → -Xmx3g -Xms3g
```

### 5.2 Young Gen Sizing

```bash
# G1GC manages Young Gen size dynamically between:
-XX:G1NewSizePercent=5    # Minimum Young Gen size (default: 5% of heap)
-XX:G1MaxNewSizePercent=60 # Maximum Young Gen size (default: 60% of heap)

# For services with many short-lived objects (typical REST APIs):
# Let G1 manage it automatically — don't pin Young Gen size

# For services with predictable allocation rates:
-XX:NewRatio=2  # Old:Young = 2:1, so Young = 1/3 of heap
```

### 5.3 GC Logging (Java 9+)

```bash
-Xlog:gc*:file=/var/log/app/gc-%t.log:time,uptime,level,tags:filecount=5,filesize=20m

# What to look for in GC logs:

# Normal Young GC:
[2.456s][info][gc] GC(0) Pause Young (Normal) (G1 Evacuation Pause) 256M->128M(4096M) 12.345ms
#                                                                    before  after  heap   pause

# Warning signs:
# 1. Pause time consistently > MaxGCPauseMillis target → heap too small or live set too large
# 2. Increasing heap usage after each cycle → memory leak
# 3. Full GC appearing → allocation failure, humongous objects, or heap too small
# 4. "to-space exhausted" → insufficient free regions for evacuation → precursor to Full GC
```

### 5.4 GC Diagnosis Commands

```bash
# Real-time GC activity:
jstat -gc <pid> 1000  # Print GC stats every 1 second

# Column meanings:
# S0C/S1C: Survivor 0/1 Capacity
# EC: Eden Capacity  
# OC: Old Gen Capacity
# MC: Metaspace Capacity
# YGC: Young GC count
# YGCT: Young GC total time
# FGC: Full GC count
# FGCT: Full GC total time

# Heap histogram (what's consuming memory):
jmap -histo <pid> | head -30

# Full heap dump for analysis in Eclipse MAT or VisualVM:
jmap -dump:format=b,file=/tmp/heap.hprof <pid>

# GC overhead check:
# If FGCT/GCT > 5% — GC overhead is problematic
# If FGC rate > 1 per 30 minutes — Full GCs are too frequent
```

---

## 6. Memory Leak Patterns

### 6.1 Static Collections Growing Unbounded

```java
// Classic leak:
class MetricsRegistry {
    private static final Map<String, Counter> counters = new HashMap<>();

    public static void register(String name, Counter counter) {
        counters.put(name, counter); // Grows forever — never cleaned up
    }
}

// At 10,000 requests/second with per-request metrics names (e.g., including request ID):
// Map grows by 10,000 entries/second → OOM in minutes

// Fix: Use bounded caches, eviction policies
private static final Map<String, Counter> counters = 
    Collections.synchronizedMap(
        new LinkedHashMap<String, Counter>(1000, 0.75f, true) {
            @Override
            protected boolean removeEldestEntry(Map.Entry<String, Counter> eldest) {
                return size() > 1000; // Bounded
            }
        }
    );
```

### 6.2 ThreadLocal Leaks

```java
// ThreadLocal leak with thread pools:
class RequestContext {
    private static final ThreadLocal<Request> CURRENT = new ThreadLocal<>();

    public static void set(Request r) { CURRENT.set(r); }
    public static Request get() { return CURRENT.get(); }
    // MISSING: public static void clear() { CURRENT.remove(); }
}

// Problem: Thread pool threads are long-lived. The Request object set for
// one request remains in the thread's threadLocals map forever.
// At 100 threads, each holding one Request object... and Request objects
// hold references to user data, session state, etc. → leak

// Fix: Always remove() in a finally block:
try {
    RequestContext.set(request);
    processRequest(request);
} finally {
    RequestContext.remove(); // Critical
}
```

### 6.3 Listener and Callback Leaks

```java
// Observable holds reference to all listeners:
class EventBus {
    private final List<EventListener> listeners = new CopyOnWriteArrayList<>();

    public void subscribe(EventListener listener) {
        listeners.add(listener);
    }
    // No unsubscribe? Every subscriber lives as long as EventBus lives.
}

// Spring/Guava EventBus: if you use @Subscribe and don't unregister,
// the component (and everything it references) is GC-rooted by the EventBus.

// Fix: Always unregister listeners in destroy/close methods.
// Or use WeakReference-based subscription (listeners collected when no other refs exist)
```

### 6.4 Finding Leaks with Heap Dumps

```bash
# Step 1: Trigger heap dump
jmap -dump:live,format=b,file=/tmp/heap.hprof <pid>
# 'live' flag forces a Full GC first — only live objects in dump

# Step 2: Open in Eclipse Memory Analyzer (MAT)
# Run "Leak Suspects Report" — identifies objects with large retained heap

# Step 3: Look for:
# - Object instance counts growing over time (take 2 dumps 10 min apart, compare)
# - Large retained heap in unexpected classes (e.g., HashMap$Entry, ArrayList)
# - Dominators — objects whose elimination would free the most memory

# In VisualVM: Heap dump → Classes tab → sort by instances or size
```

---

## 7. GC Interview Gotchas

### Gotcha 1: System.gc() Does NOT Guarantee GC

```java
System.gc(); // Suggestion to JVM — can be ignored
// -XX:+DisableExplicitGC makes this a complete no-op
// Library code calling System.gc() (like old RMI) is often why this flag is set

// Does guarantee GC: jmap -dump:live (forces GC before dump)
// No Java API guarantees GC — you cannot force it from application code
```

### Gotcha 2: finalize() Is NOT Guaranteed to Run

```java
class Resource {
    @Override
    protected void finalize() throws Throwable {
        closeConnection(); // MAY NEVER BE CALLED
    }
}
// Problems:
// 1. Finalization is done by a low-priority Finalizer thread — may be slow
// 2. If JVM exits, finalizers may not run
// 3. Objects with finalizers take 2 GC cycles to collect (one to queue, one to collect)
// 4. Finalizer can resurrect objects (call this.anything from finalize())

// Java 9+: Deprecated finalize()
// Correct pattern: implement Closeable/AutoCloseable and use try-with-resources
```

### Gotcha 3: Reference Types

| Reference Type | GC Behavior | Use Case |
|----------------|------------|---------|
| Strong | Never collected while reachable | Normal references |
| Soft (`SoftReference`) | Collected when JVM needs memory (before OOM) | Memory-sensitive caches |
| Weak (`WeakReference`) | Collected at next GC cycle when no strong refs | Canonicalizing mappings (WeakHashMap), non-preventing caches |
| Phantom (`PhantomReference`) | Reference is cleared before finalize(), used with ReferenceQueue | Pre-mortem cleanup, off-heap resource tracking |

```java
// WeakHashMap: keys are weakly referenced
// When key has no other strong references, the entry is automatically removed
Map<Widget, CachedData> cache = new WeakHashMap<>();
// When Widget object is no longer referenced elsewhere, its entry disappears from cache

// SoftReference for a cache:
SoftReference<byte[]> cache = new SoftReference<>(new byte[1024 * 1024]);
byte[] data = cache.get(); // May return null if GC cleared it
if (data == null) {
    data = loadFromDisk();
    cache = new SoftReference<>(data);
}
```

---

## 8. Production Scenarios

### Scenario 1: Microservice with Frequent Full GCs

**Symptoms:**
- `jstat -gc` shows `FGC` count increasing rapidly
- Latency spikes every 10-15 minutes, lasting 5-30 seconds
- GC log shows: `[gc] GC(x) Pause Full (Allocation Failure) 3800M->2100M(4096M) 18234ms`

**Diagnosis steps:**
```bash
# 1. Check live object size at Full GC time:
# GC log: "3800M->2100M" — 2100MB is your live set. If live set is close to Xmx, heap is too small.

# 2. Check for humongous objects:
# GC log: "Humongous regions: N" — if high, large objects are causing issues

# 3. Check for heap fragmentation (G1 "to-space exhausted"):
# GC log: "To-space exhausted" — not enough free regions for evacuation

# 4. Take heap histogram:
jmap -histo <pid> | head -50
# Look for unexpected large counts of big objects
```

**Fixes:**
1. **Heap too small:** Increase `-Xmx`. Live set (2.1GB) should be < 60% of heap.
2. **Humongous objects (Kafka messages):** Increase `-XX:G1HeapRegionSize` or chunk large payloads.
3. **Memory leak:** Object count grows over time → find and fix the leak.
4. **G1 fragmentation:** Add `-XX:G1ReservePercent=20` (more headroom for evacuation).

### Scenario 2: Kafka Consumer with Large Messages

```java
// Problem: Consumer reads 2MB Avro messages, deserializes them
// Each message creates a 2MB byte[] → Humongous in G1 (> 50% of 2MB region = 1MB threshold)
// Humongous objects go straight to Old Gen → Old Gen fills up → Mixed GC → Full GC

// Solution 1: Larger G1 regions
// -XX:G1HeapRegionSize=8m  → objects must be > 4MB to be humongous
// 2MB objects are no longer humongous

// Solution 2: Streaming deserialization (avoid large byte[] allocation)
InputStream stream = message.valueStream(); // Process without materializing full byte[]

// Solution 3: Buffer reuse with object pool
// Pre-allocate a pool of 4MB ByteBuffers, reuse them for deserialization
// No new large object allocation per message
```

---

## 9. Real Company-Style Questions

**Q1: Your service has 4GB heap with G1GC. GC logs show Young GC every 2 seconds taking 50ms. Is this normal? How would you tune it?**

<details><summary>Answer</summary>

50ms Young GC every 2 seconds is within typical range but worth evaluating:

**Assessment:**
- 50ms pauses meet default `MaxGCPauseMillis=200` comfortably
- 2-second frequency means allocation rate is consuming Eden in 2 seconds
- Total GC overhead: 50ms/2000ms = 2.5% — acceptable (< 5% is generally fine)

**If you want to reduce frequency or pause duration:**
```bash
# Increase Eden size (fewer GCs but longer pauses):
-XX:G1NewSizePercent=30  # Minimum 30% of heap for Young Gen

# Or reduce pause target (G1 uses smaller Young Gen to meet the target):
-XX:MaxGCPauseMillis=30  # G1 shrinks Young Gen → more frequent but shorter pauses

# Check what's being allocated (too many large temporary objects?):
jcmd <pid> VM.native_memory detail
async-profiler -e alloc -d 30 -f alloc.html <pid>  # Allocation profiler
```

**Real decision:** if SLO is p99 < 100ms, 50ms GC pause is a risk. Consider reducing MaxGCPauseMillis to 20ms. If SLO is p99 < 500ms, current state is fine.
</details>

---

**Q2: Explain what "to-space exhausted" means in G1GC and how to fix it.**

<details><summary>Answer</summary>

"To-space exhausted" means G1 ran out of free regions to evacuate live objects into during a Young or Mixed GC. G1 copies live objects from Eden/Survivor to Survivor or Old regions. If there are no free destination regions, the evacuation fails.

G1's response: abandon the concurrent collection, promote all objects to Old Gen immediately (in-place), and then fall back to a Full GC (serial mark-compact) to regain space.

**Causes:**
1. Live set is too large relative to heap size — heap needs to be bigger
2. Humongous objects filling Old Gen prematurely
3. Insufficient evacuation reserve (`G1ReservePercent` too low)
4. Object promotion rate exceeding Old Gen reclaim rate — Mixed GC can't keep up

**Fixes:**
```bash
-XX:G1ReservePercent=20     # Default 10%, increase for more evacuation headroom
-XX:InitiatingHeapOccupancyPercent=35  # Start marking earlier (default 45%)
                                        # More time for Old Gen reclamation
# Increase heap if live set is genuinely growing
-Xmx8g -Xms8g  # More total space
```
</details>

---

**Q3: What is the difference between a Soft Reference, Weak Reference, and Phantom Reference? Give a production use case for each.**

<details><summary>Answer</summary>

**Soft Reference:** Cleared by GC only when JVM needs memory (before throwing OOM). Lives longer than weak refs.
- Use case: In-process image/data cache. `new SoftReference<>(computedData)`. JVM reclaims it under memory pressure but keeps it for fast cache hits normally.
- Reality: Not as useful as it sounds — GC may clear all soft refs simultaneously under pressure, defeating cache purpose. Caffeine/Guava caches with explicit eviction are usually better.

**Weak Reference:** Cleared at the next GC cycle when no strong references remain. Objects are collected aggressively.
- Use case: `WeakHashMap` — keys are weakly referenced. When the key object has no other live strong references, the map entry is automatically removed. Used in interning pools, canonicalizing maps.
- Spring uses WeakReference for `ConversionService` caches to prevent holding strong refs to user types.

**Phantom Reference:** The object has already been finalized (finalize() has run). The `PhantomReference.get()` always returns `null`. You only know about it through the `ReferenceQueue`.
- Use case: Resource cleanup WITHOUT finalize(). Create a `PhantomReference` to a native resource handle. When the Java wrapper object is collected, the phantom reference is enqueued. A background thread reads the queue and frees the native resource (direct memory, file descriptor).
- Example: Java's NIO `DirectByteBuffer` cleanup uses phantom references to release native memory when the buffer object is GC'd.
</details>

---

**Q4: Your heap dump shows millions of instances of `char[]` and `String`. How do you investigate?**

<details><summary>Answer</summary>

Millions of `String`/`char[]` instances suggest either:
1. **String interning overuse** — check for excessive `intern()` calls
2. **Log buffering** — logging framework building large message strings
3. **JSON/XML parsing** — every field creates a String
4. **String concatenation in loops** — `String s = ""; for (...) s += item;` creates O(n) Strings

**Investigation with Eclipse MAT:**
```
1. Open heap dump
2. OQL query: SELECT s FROM java.lang.String s WHERE s.value.length > 10000
   → Finds suspiciously large strings
3. "Dominator tree" → find what's retaining the most String memory
4. "Group by value" on String instances → find duplicate strings (intern() candidates)
```

**Investigation with jmap:**
```bash
jmap -histo <pid> | grep -E "String|char\[\]"
# Compare instance count at t=0 and t=30min — is it growing?
```

**Common fix:** If Strings are all identical duplicates (e.g., 1M copies of "GET", "POST"), consider `String.intern()` or replacing with an `enum`. If growing over time, something is accumulating String references — check static caches and log buffers.
</details>

---

## 10. Revision Cheatsheet

| Concept | Key Fact | Production Implication |
|---------|----------|----------------------|
| Young GC | STW, copies live objects from Eden → Survivor → Old | Fast (few live objects die young), frequent, short pauses |
| Old Gen collection (G1 Mixed) | Concurrent mark + STW evacuation of worst regions | Triggered when heap > IHOP threshold (default 45%) |
| Full GC (G1) | Serial mark-compact of entire heap, single-threaded | Minutes-long pause — NEVER acceptable in production |
| G1 regions | Heap divided into equal-sized regions (1-32MB) | Objects > 50% of region size become Humongous |
| Humongous objects | Go directly to Old Gen, bypass Young Gen | Kafka large messages → frequent Full GCs if not handled |
| MaxGCPauseMillis | G1 target, NOT guarantee | Monitor actual pauses in GC log |
| -Xms == -Xmx | Prevents heap resize latency | Always equal in production |
| UseContainerSupport | Reads cgroup limits | Critical for Docker/k8s — without it JVM reads host memory |
| System.gc() | Hint, not guarantee | DisableExplicitGC is common in production |
| finalize() | Not guaranteed to run, deprecated Java 9 | Use try-with-resources / AutoCloseable instead |
| Soft Reference | Cleared before OOM | Memory-sensitive caches |
| Weak Reference | Cleared at next GC | WeakHashMap, canonicalization |
| Phantom Reference | Post-finalization, always returns null | Native resource cleanup |
| ThreadLocal leak | Thread pool threads hold stale references | Always remove() in finally block |
| ZGC | Sub-millisecond pauses, Java 15+ production | Use for payment/trading systems; 10-15% throughput cost |

---

> You are now ahead of ~80% of candidates who know GC exists but have never tuned it, read a GC log, or debugged a Full GC in production.

# Java Performance Tuning — Measure, Diagnose, Fix

> [!NOTE]
> "How do you profile a Java service in production?" is the question that separates engineers who can run a service from those who can own one. Every senior engineering role at Razorpay, PhonePe, Swiggy, and CRED involves production incidents. The ability to diagnose and resolve them under pressure is not optional. It is the job.

---

## 1. The Mindset — Measure First, Optimize Second

> [!WARNING]
> **The first rule of performance engineering:** Never optimize without measuring. Premature optimization introduces bugs, increases complexity, and often optimizes the wrong thing. The second rule: measure under production-like load, not on your laptop.

**Performance engineering workflow:**

```
Define SLO → Establish baseline → Identify bottleneck → 
Hypothesize fix → Benchmark fix → Deploy → Verify SLO met
```

**The four categories of performance problems:**
1. **Throughput:** Requests per second you can sustain
2. **Latency:** p50/p95/p99/p999 response time distribution
3. **Memory:** Heap usage, GC overhead, leak growth rate
4. **CPU:** Utilization, throttling, hot methods

Every performance problem falls into one of these. Your toolchain for each is different.

---

## 2. Profiling Tools

### 2.1 JFR — Java Flight Recorder (Production-Safe)

JFR is built into the JVM (Java 11+, OpenJDK). Overhead is typically < 1-2% — safe for production use.

```bash
# Start JFR recording on a running process:
jcmd <pid> JFR.start duration=60s filename=/tmp/recording.jfr

# Stop and dump:
jcmd <pid> JFR.stop name=recording filename=/tmp/recording.jfr

# Start with JVM flags:
java -XX:StartFlightRecording=duration=60s,filename=/tmp/recording.jfr \
     -XX:FlightRecorderOptions=stackdepth=64 \
     -jar app.jar

# View with JMC (Java Mission Control):
# Download from: https://jdk.java.net/jmc/
```

**What JFR captures:**
- CPU samples (method call trees — who is burning CPU)
- GC events (pause times, allocation rates, live set)
- Thread state (runnable, blocked, waiting — and why)
- Lock contention (which locks are hotly contested)
- I/O events (file reads, socket connects)
- Heap allocation samples (which code allocates the most)
- JIT compilation events (which methods were compiled, deoptimized)
- Class loading events

### 2.2 async-profiler — Flame Graphs

async-profiler is the **go-to tool** for CPU and allocation profiling. It uses `perf_events` on Linux to sample the native call stack — capturing both Java frames AND native (JVM, OS) frames. Eliminates the "safepoint bias" problem of traditional sampling profilers.

```bash
# CPU profiling for 30 seconds, output flame graph:
./profiler.sh -d 30 -f /tmp/flamegraph.html <pid>

# Allocation profiling (what is allocating the most):
./profiler.sh -e alloc -d 30 -f /tmp/alloc.html <pid>

# Lock profiling (what is blocking threads):
./profiler.sh -e lock -d 30 -f /tmp/locks.html <pid>

# Start/stop with JVM:
java -agentpath:/path/to/libasyncProfiler.so=start,event=cpu,file=/tmp/result.html
```

**Reading flame graphs:**
```
Width of a frame = proportion of samples where that frame was in call stack
Y-axis = call stack depth (callee on top of caller)
Color = typically package (Java = green, JVM = yellow, native = red)

Hot path = wide frames at the bottom
Bottleneck = wide frames at a specific level, narrow above it
                → lots of time spent there but not in callees → it's the work being done
```

### 2.3 Tool Comparison

| Tool | Overhead | Use Case | Safepoint Bias | Platform |
|------|---------|---------|---------------|---------|
| JFR | < 1-2% | Production continuous recording | No | JDK 11+ |
| JMC | N/A (viewer) | Analyzing JFR recordings | N/A | Desktop |
| async-profiler | < 5% | Deep CPU/alloc/lock profiling | No | Linux/macOS |
| VisualVM | 5-15% | Dev/staging — heap, threads, CPU | Yes (partial) | All |
| YourKit | 5-20% | Deep profiling in dev | Depends | All |
| jstack | Near zero (one-shot) | Thread dump — deadlocks, blocked threads | Yes | All |
| jmap | Stops JVM briefly | Heap histogram, heap dump | N/A | All |
| jstat | Near zero | GC statistics over time | N/A | All |

> [!TIP]
> Battle-tested insight: In a production incident with high CPU, the first tool to use is `async-profiler -e cpu`. It gives you a flame graph in 30 seconds and tells you exactly which methods are burning CPU. Junior engineers run `jstack` repeatedly — useful for thread state but not for CPU time distribution.

---

## 3. JVM Flags for Production

### 3.1 Heap Sizing

```bash
# Always set Xms == Xmx in production
-Xms4g -Xmx4g
# Prevents runtime heap resizing (unpredictable latency spikes)
# OS demand-paging means physical memory is used as needed (not all 4GB upfront)

# Container-aware heap sizing (Java 10+)
-XX:+UseContainerSupport           # Default in Java 10+
-XX:MaxRAMPercentage=75.0          # Heap = 75% of container memory limit
                                   # Leaves 25% for Metaspace, code cache, stacks, etc.
# Example: 4GB container → -Xmx3g effective

# Alternative: explicit cap for container
-Xms512m -Xmx2g  # Min/max — useful for services with variable load + memory autoscaling
```

### 3.2 GC Flags

```bash
# Default in Java 9+: G1GC
-XX:+UseG1GC

# Pause time target (goal, not guarantee)
-XX:MaxGCPauseMillis=200       # Default: 200ms
-XX:MaxGCPauseMillis=50        # Aggressive: may increase GC frequency

# For ultra-low latency (Java 15+):
-XX:+UseZGC
-XX:SoftMaxHeapSize=3g         # ZGC hint: try to stay below 3GB (for 4GB max)

# G1 region size (set explicitly for predictability)
-XX:G1HeapRegionSize=4m        # Default: auto-calculated (heap/2048)

# Concurrent marking trigger
-XX:InitiatingHeapOccupancyPercent=40  # Default: 45%. Lower → more frequent GC cycles
                                        # but prevents Full GC under sudden load spikes
```

### 3.3 GC Logging (Java 9+)

```bash
# Unified logging format
-Xlog:gc*:file=/var/log/app/gc.log:time,uptime,level,tags:filecount=5,filesize=20m

# Decoded: log all GC events to rotating file (5 files x 20MB)
# with timestamp, JVM uptime, log level, and tag context

# Additional useful GC log tags:
-Xlog:gc+heap=debug             # Heap occupancy before/after each GC
-Xlog:gc+age=trace              # Object age distribution (why objects get promoted)
-Xlog:safepoint                 # All safepoint pauses (not just GC)
```

### 3.4 OOM and Crash Diagnostics

```bash
# Heap dump on OOM (critical in production — allows post-mortem analysis)
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/var/dumps/    # Directory (timestamp added automatically)

# Run script on OOM (e.g., page on-call, restart service)
-XX:OnOutOfMemoryError="kill -9 %p; systemctl restart myservice"

# Error logging
-XX:ErrorFile=/var/log/app/jvm_crash_%p.log

# Metaspace cap
-XX:MaxMetaspaceSize=256m
```

### 3.5 JIT and Compilation Flags

```bash
# Tiered compilation (default Java 8+)
-XX:+TieredCompilation

# Lower compile threshold (compile sooner — faster warm-up, more CPU at startup)
-XX:CompileThreshold=5000       # Default: 10000 (C2), 1500 (C1 only)

# Code cache size (stores JIT-compiled code)
-XX:ReservedCodeCacheSize=256m  # Default: 240MB. Increase for large applications.
# If code cache fills: JIT stops compiling → deoptimization → performance cliff

# Print JIT compilation log (DEBUG only — massive output)
-XX:+PrintCompilation
```

---

## 4. Latency Optimization

### 4.1 Warm-Up Period

```java
// Services receiving traffic before JIT compiles hot paths:
// - Request handling code interpreted (Tier 0) or C1-compiled → slower
// - After 10k invocations per method: C2 compiles with full optimization

// Mitigation 1: Synthetic warm-up traffic on startup
@PostConstruct
public void warmUp() {
    // Send representative requests to trigger JIT compilation of hot paths
    for (int i = 0; i < 500; i++) {
        try {
            processRequest(new SyntheticRequest()); // Warms up JIT
        } catch (Exception ignored) {}
    }
    log.info("JIT warm-up complete");
}

// Mitigation 2: AppCDS (Application Class Data Sharing)
# Step 1: Generate class list
java -XX:DumpLoadedClassList=classes.lst -jar app.jar
# Step 2: Create shared archive
java -Xshare:dump -XX:SharedClassListFile=classes.lst \
     -XX:SharedArchiveFile=app.jsa -jar app.jar
# Step 3: Run with archive
java -Xshare:on -XX:SharedArchiveFile=app.jsa -jar app.jar
# Result: Class loading is 2-5x faster; JIT profiles can also be shared (JEP 310)
```

### 4.2 Object Allocation in Hot Paths

```java
// PROBLEM: Object creation in hot paths → GC pressure
// Every 10,000 allocations/second of 1KB objects = 10MB/s allocation rate
// Young Gen of 1GB exhausted in ~100 seconds → GC every 100 seconds

// Bad: Creating objects in a tight loop
for (Request req : incomingRequests) {
    Response resp = new Response();           // Allocation per request
    JsonNode node = objectMapper.readTree(req.body); // Many internal allocations
    List<String> tags = new ArrayList<>();    // Allocation per request
}

// Better: Reuse where possible
private final Response reusableResponse = new Response(); // Single object
private final ObjectMapper objectMapper = new ObjectMapper(); // Thread-unsafe — use pool

// Pattern: Object pooling with Apache Commons Pool
ObjectPool<PooledParser> pool = new GenericObjectPool<>(
    new PooledParserFactory(), // factory to create new instances
    config                     // max pool size, eviction policy
);
PooledParser parser = pool.borrowObject();
try {
    parser.parse(data);
} finally {
    pool.returnObject(parser); // Return to pool, not GC'd
}
```

### 4.3 String Operations

```java
// String concatenation in a loop — O(n^2) allocations:
String result = "";
for (String part : parts) {
    result += part; // Creates new String each time — N intermediate Strings
}

// StringBuilder — single buffer, amortized O(1) append:
StringBuilder sb = new StringBuilder(estimatedSize); // Pre-size if known
for (String part : parts) {
    sb.append(part); // In-place, no new String object per append
}
String result = sb.toString(); // One final allocation

// Java 8+: String.join() / StringJoiner — idiomatic
String result = String.join(", ", parts);

// Java compiler auto-optimizes simple cases:
String s = "Hello " + name + "!"; // Compiled to StringBuilder by javac
// But NOT in loops — javac doesn't optimize loop concatenation
```

### 4.4 CPU Cache Friendliness

```java
// Cache-friendly: sequential array access
int[] arr = new int[1_000_000];
int sum = 0;
for (int i = 0; i < arr.length; i++) {
    sum += arr[i]; // Sequential — CPU prefetcher predicts and preloads cache lines
}
// Each cache line = 64 bytes = 16 ints
// Loading arr[0] pulls arr[0..15] into cache → next 15 reads are free

// Cache-unfriendly: random pointer chasing (linked list)
Node current = head;
while (current != null) {
    sum += current.value;
    current = current.next; // next could be anywhere in heap → cache miss per node
}
// Each node access = potential cache miss → ~100 CPU cycles vs ~5 for array hit

// Practical implication:
// ArrayList iteration is faster than LinkedList iteration even at O(n) for both
// because of CPU cache effects (10-20x speed difference for large lists)
```

---

## 5. Memory Optimization

### 5.1 Object Pooling

```java
// When object pooling helps:
// - Object creation is expensive (heavy initialization, native resources)
// - Objects are short-lived but frequently created (e.g., ByteBuffers for serialization)

// When pooling hurts:
// - Objects are simple (String, Integer) — JIT already optimizes them
// - Pool size too large → objects age into Old Gen, creating GC pressure there
// - Pooling adds complexity and potential leaks (objects not returned to pool)

// ByteBuffer pool for serialization:
private static final ObjectPool<ByteBuffer> BUFFER_POOL = 
    new GenericObjectPool<>(new ByteBufferFactory(4096)); // 4KB buffers

// Effective for: Netty ByteBuf pool, JDBC Connection pool, Thread pool
```

### 5.2 Primitive vs Boxed Types

```java
// int: 4 bytes on stack, 0 JVM overhead
// Integer: 16 bytes (object header) + 4 bytes (value field) = 20 bytes, on heap

// For 1 million elements:
// int[1_000_000] = 4 MB
// Integer[1_000_000] = ~20 MB (object headers) + 4 MB (references) = 24 MB
//                    + additional GC overhead and cache misses

// Use primitive arrays/IntStream when processing numeric data at scale
int[] rawData = new int[1_000_000]; // 4 MB
IntStream.of(rawData).sum();        // No boxing

// Avoid auto-boxing in hot paths:
Map<String, Integer> map = new HashMap<>();
map.put("count", map.getOrDefault("count", 0) + 1); 
// getOrDefault returns Integer, +1 creates new Integer → at least 2 Integer objects
// For high-frequency counters: use LongAdder or AtomicLong
```

### 5.3 Off-Heap Memory

```java
// DirectByteBuffer: allocated outside JVM heap
// Used by: Netty, NIO channels, Kafka, serialization frameworks

ByteBuffer direct = ByteBuffer.allocateDirect(1024 * 1024); // 1MB off-heap
// Pros: 
//   - No GC pressure (not on Java heap)
//   - Zero-copy I/O (DMA can read directly from this buffer)
//   - Survives GC without moving (useful for native library interop)
// Cons:
//   - Allocation is slow (OS system call)
//   - Not garbage collected in normal GC — freed by Cleaner/PhantomReference
//   - Total direct memory bounded by -XX:MaxDirectMemorySize (default = Xmx)

// Setting direct memory limit (important for Netty-based services):
-XX:MaxDirectMemorySize=512m

// Checking direct memory usage:
jcmd <pid> VM.native_memory summary | grep "Internal"
```

---

## 6. Thread Pool Sizing

### 6.1 The Formula

```
CPU-bound tasks (no I/O, pure computation):
    Thread pool size = N_CPU + 1
    (+1 to keep CPU busy when one thread is paused/preempted)

I/O-bound tasks (HTTP calls, DB queries, file I/O):
    Thread pool size = N_CPU × (1 + W/S)
    Where:
        W = Wait time (time spent waiting for I/O)
        S = Service time (CPU computation time)
    
    Example: DB query takes 50ms, CPU processing takes 5ms
    W/S = 50/5 = 10
    Pool size = 4 CPUs × (1 + 10) = 44 threads
```

```java
// Spring Boot default thread pool (Tomcat):
server.tomcat.threads.max=200  # Default: 200 — often too high or too low
server.tomcat.threads.min-spare=10

// For async processing:
@Bean
public Executor taskExecutor() {
    int cpus = Runtime.getRuntime().availableProcessors();
    ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
    executor.setCorePoolSize(cpus * 2);      // I/O bound: 2x CPU count as baseline
    executor.setMaxPoolSize(cpus * 10);       // Allow burst
    executor.setQueueCapacity(500);           // Bounded queue — backpressure
    executor.setKeepAliveSeconds(60);
    executor.setThreadNamePrefix("async-worker-");
    executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
    // CallerRunsPolicy: if pool full, calling thread executes the task
    // Provides backpressure without losing tasks
    executor.initialize();
    return executor;
}
```

### 6.2 Thread Pool Anti-Patterns

```java
// Anti-pattern 1: Unbounded thread pool
ExecutorService pool = Executors.newCachedThreadPool();
// Creates unlimited threads — under load: thousands of threads → OOM

// Anti-pattern 2: Unbounded queue
ExecutorService pool = Executors.newFixedThreadPool(10);
// Default LinkedBlockingQueue = unbounded
// Under load: queue grows until OOM (jobs are being accepted faster than processed)

// Anti-pattern 3: Wrong rejection policy
// AbortPolicy (default): throws RejectedExecutionException when pool full
// → caller must handle the exception — what do you do? Drop the request? Retry?

// Production-safe ThreadPoolExecutor:
ThreadPoolExecutor executor = new ThreadPoolExecutor(
    10,                              // Core threads
    50,                              // Max threads
    60, TimeUnit.SECONDS,            // Keep-alive for idle threads above core
    new LinkedBlockingQueue<>(1000), // BOUNDED queue — backpressure
    new ThreadFactory() { ... },     // Named threads for diagnostics
    new CallerRunsPolicy()           // Backpressure: slow down the caller
);
```

---

## 7. HikariCP Connection Pool Tuning

```java
// HikariCP is the default in Spring Boot. It is also the fastest JDBC pool.

@Bean
public DataSource dataSource() {
    HikariConfig config = new HikariConfig();
    config.setJdbcUrl("jdbc:postgresql://...");
    
    // Pool size: key tuning parameter
    // Rule of thumb for PostgreSQL: connections = (cpu_cores * 2) + effective_spindle_count
    // For a 4-core app talking to a 4-core DB: ~10 connections is often sufficient
    config.setMaximumPoolSize(20);       // Default: 10
    config.setMinimumIdle(5);            // Maintain 5 idle connections
    
    // Timeouts
    config.setConnectionTimeout(30_000);  // Max wait for a connection from pool (30s)
    config.setIdleTimeout(600_000);       // Close idle connections after 10 min
    config.setMaxLifetime(1800_000);      // Retire connections after 30 min (DB firewall)
    
    // Validation
    config.setConnectionTestQuery("SELECT 1"); // Or use setKeepaliveTime
    config.setKeepaliveTime(30_000);           // Send keepalive every 30s (prevents stale connections)
    
    // Pool name for monitoring
    config.setPoolName("main-db-pool");
    
    return new HikariDataSource(config);
}

// Monitoring HikariCP:
// HikariCP exposes JMX MBeans and Micrometer metrics:
// hikaricp.connections.active  — how many are in use right now
// hikaricp.connections.pending — how many threads are waiting for a connection
// hikaricp.connections.acquire — time to get a connection (should be < 1ms normally)
// If pending > 0 frequently: pool too small OR DB is slow
```

---

## 8. Benchmarking with JMH

### 8.1 Why System.nanoTime() Is Wrong

```java
// This "benchmark" is meaningless:
long start = System.nanoTime();
for (int i = 0; i < 1_000_000; i++) {
    myMethod(i);
}
long elapsed = System.nanoTime() - start;
System.out.println("Time: " + elapsed / 1_000_000 + "ms");

// Problems:
// 1. JVM is cold — no JIT compilation yet. First run is interpreted.
// 2. Dead code elimination: if myMethod's result isn't used, JIT removes the entire loop
// 3. Constant folding: if myMethod always returns same value for same input, JIT caches
// 4. No warm-up: JIT hasn't compiled the code being measured
// 5. System.nanoTime() has resolution issues on some platforms
// 6. OS scheduling: other processes can interrupt during measurement
```

### 8.2 JMH Setup

```xml
<!-- pom.xml -->
<dependency>
    <groupId>org.openjdk.jmh</groupId>
    <artifactId>jmh-core</artifactId>
    <version>1.37</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.openjdk.jmh</groupId>
    <artifactId>jmh-generator-annprocess</artifactId>
    <version>1.37</version>
    <scope>test</scope>
</dependency>
```

```java
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@State(Scope.Thread)             // State shared within one thread's benchmark
@Fork(2)                         // Run in 2 separate JVM processes
@Warmup(iterations = 5, time = 1, timeUnit = TimeUnit.SECONDS)
@Measurement(iterations = 10, time = 1, timeUnit = TimeUnit.SECONDS)
public class StringConcatBenchmark {
    
    @Param({"10", "100", "1000"})  // Run with different list sizes
    private int listSize;
    
    private List<String> words;
    
    @Setup
    public void setup() {
        words = IntStream.range(0, listSize)
            .mapToObj(i -> "word" + i)
            .collect(Collectors.toList());
    }
    
    @Benchmark
    public String concatenation() {
        String result = "";
        for (String w : words) result += w;
        return result; // Return value prevents dead code elimination
    }
    
    @Benchmark
    public String stringBuilder() {
        StringBuilder sb = new StringBuilder();
        for (String w : words) sb.append(w);
        return sb.toString(); // Return value prevents dead code elimination
    }
    
    @Benchmark
    public String stringJoin() {
        return String.join("", words); // Return value prevents DCE
    }
}

// Run with:
// java -jar target/benchmarks.jar StringConcatBenchmark
```

**JMH handles:**
- Multiple warm-up iterations (JIT compiles before measurement)
- Multiple measurement iterations (statistical significance)
- Fork into separate JVMs (isolated from benchmark runner)
- Blackhole consumption (prevents dead code elimination)
- Result statistics (avg, min, max, stddev)

---

## 9. Production Debugging Scenarios

### Scenario 1: High CPU — Thread Dump Analysis

```bash
# Step 1: Quick check — is CPU from Java or JVM internals?
top -H -p <pid>  # Show thread-level CPU usage

# Step 2: Get thread dump and CPU snapshot together
jstack <pid> > /tmp/threads.txt
# In thread dump, look for:
# - "RUNNABLE" threads with meaningful stack traces (actual work being done)
# - Many threads in BLOCKED state (lock contention)
# - Threads in infinite loops (tight loop with no sleep)

# Thread dump analysis:
# "RUNNABLE" with: java.util.regex.Pattern → regex backtracking (catastrophic regex)
# "RUNNABLE" with: HashMap.get → hot HashMap, possible hash collision
# "BLOCKED" on: java.lang.Object.wait → lock contention
# Multiple threads in: sun.misc.Unsafe.park → waiting for locks (virtual threads in Java 21)

# Step 3: async-profiler for precise CPU attribution
./profiler.sh -d 30 -e cpu -f /tmp/cpu.html <pid>
# Open cpu.html in browser → flame graph shows CPU distribution by call stack
```

### Scenario 2: Memory Leak — Heap Dump Analysis

```bash
# Step 1: Watch heap growth
jstat -gcutil <pid> 5000  # Every 5 seconds, check heap %
# If Old Gen (O column) % keeps growing after Full GC → memory leak

# Step 2: Take heap histograms over time (lightweight)
jmap -histo:live <pid> > /tmp/histo1.txt
# Wait 10 minutes
jmap -histo:live <pid> > /tmp/histo2.txt
# Compare: which classes grew in instance count?

# Step 3: Full heap dump (heavier — pauses JVM briefly)
jmap -dump:format=b,live,file=/tmp/heap.hprof <pid>

# Step 4: Analyze with Eclipse MAT
# "Leak Suspects Report" → automatically identifies leak candidates
# "Dominator Tree" → shows what's retaining the most memory
# "OQL" query: SELECT * FROM java.util.HashMap h WHERE h.size > 10000
#              → find abnormally large HashMaps

# Common findings:
# Large HashMap in static field → static cache growing unbounded
# Thousands of thread objects → thread leak (threads not being shut down)
# Many byte[] objects → large string or payload accumulation
```

### Scenario 3: Slow Requests — Async-Profiler Flame Graph

```bash
# Profile wall clock time (not just CPU — includes blocking):
./profiler.sh -d 30 -e wall -f /tmp/wall.html <pid>
# Wall clock profiling captures both CPU and waiting time
# Shows: "Thread X spent 60% of time in SocketInputStream.read"
# → Network I/O is the bottleneck

# Profile specific thread:
./profiler.sh -d 30 -e cpu -t -f /tmp/threads.html <pid>
# -t: show per-thread breakdown in flame graph
# Identify which request handler thread is slow
```

---

## 10. Real Company-Style Questions

**Q1: Your Spring Boot service has 20% CPU usage normally. After a deployment, CPU jumps to 95%. The service still responds but slowly. How do you diagnose?**

<details><summary>Answer</summary>

**Immediate triage (first 5 minutes):**
```bash
# Check GC overhead — high GC can cause high CPU
jstat -gcutil <pid> 1000
# If GCT/uptime > 10%: GC is the problem (possible memory leak in new deployment)

# Check if it's a compilation spike (JIT recompiling after deployment)
jcmd <pid> VM.compilation_stats
# If recent large compilation count: wait 2-3 minutes for JIT to complete warm-up

# Check thread count
jcmd <pid> Thread.print | grep -c "java.lang.Thread.State"
# Unexpected thread count? Thread leak in new deployment.
```

**If not GC/JIT:**
```bash
# async-profiler flame graph
./profiler.sh -d 30 -e cpu -f /tmp/cpu.html <pid>
# Opens flame graph — look for:
# - New code path (method from recent deployment) at the top
# - Regex operations (Pattern matching)
# - JSON serialization/deserialization
# - Logging (synchronous, with expensive string formatting)
# - Database connection pool exhaustion causing thread spin
```

**Common causes of CPU spike post-deployment:**
1. New regex with catastrophic backtracking on user input
2. Uncached computation now runs per-request
3. Missing index causing full table scan (DB query changed)
4. Log level accidentally set to DEBUG
5. JIT recompilation after code change (transient — wait 2 minutes)
6. Memory leak in new code causing frequent GC → high CPU
</details>

---

**Q2: How do you size a thread pool for a service that makes external HTTP calls?**

<details><summary>Answer</summary>

Use Little's Law and the I/O wait formula:

```
Thread pool size = N_CPU × (1 + Wait/Service)
```

**Gathering the numbers:**
- `N_CPU`: `Runtime.getRuntime().availableProcessors()` — say 4 cores
- `Service time` (CPU processing per request): typically 1-10ms for REST API work
- `Wait time` (HTTP call latency): measure with your monitoring (say p95 = 100ms)

**Calculation:** 4 × (1 + 100/5) = 4 × 21 = 84 threads

**Practical approach:**
1. Start with a reasonable estimate (2x CPU for I/O-heavy)
2. Load test and monitor `hikaricp.connections.pending` and thread pool queue depth
3. Tune upward if queue depth > 0 under normal load
4. Set an upper bound (max pool size) to prevent runaway thread creation under load

**Important:** This formula assumes all threads are doing the same work. If your service mixes CPU-intensive and I/O-intensive work, use separate thread pools for each.

**With Virtual Threads (Java 21+):** The formula becomes irrelevant. Virtual threads are cheap (few KB vs 1MB for platform threads) — you can have millions. Use a thread-per-request model and let the JVM manage scheduling. HikariCP pools still needed for DB connections.
</details>

---

**Q3: A service's p99 latency is 500ms normally but spikes to 5 seconds every 30 seconds. What is the likely cause and how do you confirm?**

<details><summary>Answer</summary>

**The pattern** (periodic spike every N seconds) is the signature of GC pauses.

**Confirmation:**
```bash
# Check GC log:
grep "Pause" /var/log/app/gc.log | tail -50
# Look for pause events with timing matching the latency spikes

# Check with jstat:
jstat -gc <pid> 5000  # Every 5 seconds
# Watch YGC count and YGCT (total Young GC time)
# Watch FGC count (Full GC!) — if FGC is incrementing every 30 seconds: Full GC pauses
```

**If confirmed as Full GC every 30 seconds:**
- Old Gen is filling and Full GC is triggered
- Likely cause: memory leak (object accumulation in Old Gen)
- Or: Live set is close to heap size — heap too small

**Diagnosis:**
1. Take heap histogram now and in 10 minutes — what's growing?
2. Check if Old Gen usage drops after Full GC → not a leak, just needs bigger heap
3. Check if Old Gen usage is trending upward over hours → memory leak

**Fixes:**
- Heap too small: increase `-Xmx` (live set should be < 60% of Xmx)
- Memory leak: find and fix the leak (see heap dump analysis)
- G1GC misconfigured: check `InitiatingHeapOccupancyPercent` — lower to 35% to start GC earlier and avoid Full GC
</details>

---

## 11. Revision Cheatsheet

| Problem | First Tool | Key Signal | Fix Direction |
|---------|-----------|-----------|---------------|
| High CPU | async-profiler CPU | Flame graph hot method | Optimize hot path, fix regex, check GC |
| Periodic latency spike | GC log + jstat | FGC every N seconds | Heap size, GC tuning, fix memory leak |
| Memory growth | jstat gcutil + jmap histo | Old Gen trending up | Find object accumulation, fix ThreadLocal/static leaks |
| Thread pool exhaustion | jstack + metrics | Many WAITING threads | Resize pool, fix I/O timeout, add circuit breaker |
| DB connection wait | HikariCP metrics | `connections.pending > 0` | Increase pool size, optimize slow queries, index |
| Slow startup | JFR recording at startup | Class loading events | AppCDS, reduce Spring beans, lazy loading |
| OOM | HeapDumpOnOutOfMemoryError | heap.hprof → MAT | Fix leak, increase heap, reduce live set |

| JVM Flag | Purpose | Production Default |
|---------|---------|-------------------|
| `-Xms == -Xmx` | Prevent heap resize latency | Yes |
| `-XX:+UseContainerSupport` | Respect cgroup memory limits | Java 10+ default |
| `-XX:MaxRAMPercentage=75` | Dynamic heap sizing in containers | Use instead of fixed Xmx |
| `-XX:+UseG1GC` | Default GC algorithm | Java 9+ default |
| `-XX:MaxGCPauseMillis=200` | G1 pause target | Default: 200ms |
| `-XX:+HeapDumpOnOutOfMemoryError` | Post-mortem OOM analysis | Always set in production |
| `-XX:MaxMetaspaceSize=256m` | Cap native memory for class metadata | Set explicitly |
| `-Xlog:gc*:file=...` | GC log to file with rotation | Always set |
| `-XX:+UseZGC` | Sub-millisecond pauses | Java 15+ for low-latency services |

| Thread Pool Formula | When |
|--------------------|------|
| `N_CPU + 1` | Pure CPU-bound work |
| `N_CPU × (1 + W/S)` | I/O-bound work with known W/S ratio |
| Virtual threads | Java 21+, I/O-bound, forget the formula |

---

> You are now ahead of ~85% of candidates who have never profiled a service in production, read a flame graph, or tuned a thread pool based on measured wait/service ratios.

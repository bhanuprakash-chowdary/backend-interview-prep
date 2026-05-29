# 02 — Thread Pools & Executors

> [!NOTE]
> Thread pool configuration is where senior engineers separate themselves from people who just call `Executors.newFixedThreadPool()`. Interviewers at product companies will probe your understanding of queue types, rejection policies, and sizing math. Expect "what happens under load" scenarios.

---

## 1. Why Thread Pools — The Cost of Thread Creation

Creating a raw `Thread` is expensive:

- **Stack allocation:** Default 1 MB per thread (configurable via `-Xss`). 500 threads = 500 MB just for stacks.
- **OS context switch:** Each thread switch requires saving/restoring CPU registers, TLB flush, cache invalidation. At thousands of threads, this dominates CPU time.
- **Kernel thread mapping:** In HotSpot JVM, Java threads map 1:1 to OS kernel threads. Creating a kernel thread involves system calls.

```java
// Cost of raw thread creation — measured overhead per thread:
// - Linux: ~50-100 microseconds to create
// - Memory: 1MB stack (default) + ~8-16KB thread metadata
// - 1000 concurrent threads = ~1 GB stack space

// Thread pools amortize this cost:
// - Threads created ONCE, reused across tasks
// - Tasks are Runnable/Callable objects — lightweight (few hundred bytes)
```

**Practical ceiling:** On a typical 4-core server with 4 GB heap, you can reasonably sustain 200–400 active threads before context-switching costs dominate. Beyond that, you need async I/O or virtual threads.

---

## 2. Executor Framework Architecture

```
               Executor
               (execute(Runnable))
                    │
                    ▼
            ExecutorService
            (submit, invokeAll, invokeAny, shutdown)
                    │
          ┌─────────┴──────────────────┐
          ▼                            ▼
   ThreadPoolExecutor          ScheduledExecutorService
   (core implementation)       (schedule, scheduleAtFixedRate)
                                        │
                               ScheduledThreadPoolExecutor
                               (implements both)
```

```java
// The primary interface — single method, fire-and-forget
Executor executor = command -> new Thread(command).start(); // Naive implementation

// Extended interface — submit tasks, get futures, shutdown
ExecutorService service = Executors.newFixedThreadPool(4);
Future<String> future = service.submit(() -> "result");
List<Future<Integer>> futures = service.invokeAll(listOfCallables); // Wait for all
String first = service.invokeAny(listOfCallables); // Wait for first to complete
```

---

## 3. ThreadPoolExecutor — Constructor Parameters Deep Dive

This is the most important class in `java.util.concurrent`. Know every parameter.

```java
ThreadPoolExecutor executor = new ThreadPoolExecutor(
    4,                                    // corePoolSize
    16,                                   // maximumPoolSize
    60L,                                  // keepAliveTime
    TimeUnit.SECONDS,                     // unit
    new ArrayBlockingQueue<>(1000),       // workQueue
    new ThreadFactory() { ... },          // threadFactory
    new ThreadPoolExecutor.CallerRunsPolicy() // rejectionHandler
);
```

| Parameter | Description | Production Guidance |
|---|---|---|
| `corePoolSize` | Threads kept alive even when idle | Size to normal load. Below this, new threads are always created. |
| `maximumPoolSize` | Max threads ever created | Burst capacity. Effective only when queue is full. |
| `keepAliveTime` | Idle time before extra threads (above core) are terminated | 60s typical. Can call `allowCoreThreadTimeOut(true)` for core threads too. |
| `workQueue` | Holds submitted tasks when all core threads are busy | **MOST CRITICAL PARAMETER** — see below |
| `threadFactory` | Creates threads — name them for debugging | Always override. |
| `rejectionHandler` | Policy when queue full AND max threads reached | Never use default silently — always log at minimum |

### Worker Thread Lifecycle — How Thread Creation ACTUALLY Works

```
New task submitted:
         │
         ▼
  active threads < corePoolSize?
         │
    YES ─┤─ NO
         │        │
         ▼        ▼
    Create new   Offer to workQueue
    core thread  (queue.offer(task))
                    │
              Queue full?
                    │
              NO ──┤── YES
                   │         │
                   ▼         ▼
               Task queued   active threads < maximumPoolSize?
               (waits)             │
                             NO ──┤── YES
                                  │         │
                                  ▼         ▼
                            Reject task  Create new
                            (RejectedExec) non-core thread
```

> [!WARNING]
> **The Critical Implication:** `maximumPoolSize` only kicks in when the queue is **full**. If you use `LinkedBlockingQueue` (unbounded — default in `Executors.newFixedThreadPool`), the queue never fills, so you will NEVER create threads beyond `corePoolSize`. Tasks pile up in the queue indefinitely → OOM.

### Why Executors Factory Methods Are Dangerous

```java
// DANGEROUS: newFixedThreadPool
ExecutorService pool = Executors.newFixedThreadPool(4);
// Internal: new ThreadPoolExecutor(4, 4, 0L, ..., new LinkedBlockingQueue<>())
// LinkedBlockingQueue = Integer.MAX_VALUE capacity = UNBOUNDED
// Under sustained load: queue grows to millions of tasks → OutOfMemoryError

// DANGEROUS: newCachedThreadPool
ExecutorService pool = Executors.newCachedThreadPool();
// Internal: new ThreadPoolExecutor(0, Integer.MAX_VALUE, 60L, ..., new SynchronousQueue<>())
// Integer.MAX_VALUE max threads = UNBOUNDED thread creation
// Under load: 10,000 threads → 10 GB stack memory → OOM or OS limit hit

// SAFE: Build it yourself
ExecutorService safe = new ThreadPoolExecutor(
    4,
    16,
    60, TimeUnit.SECONDS,
    new ArrayBlockingQueue<>(500),  // Bounded — will trigger rejection when full
    new CustomThreadFactory("order-processor"),
    new ThreadPoolExecutor.CallerRunsPolicy() // Backpressure
);
```

### Queue Types — The Heart of Thread Pool Behavior

| Queue Type | Bounded | Behavior | When to Use |
|---|---|---|---|
| `LinkedBlockingQueue()` | No (2^31-1) | Tasks wait indefinitely | AVOID in production without explicit size |
| `LinkedBlockingQueue(n)` | Yes | Blocks at `n` tasks | CPU-bound where you want bounded backlog |
| `ArrayBlockingQueue(n)` | Yes | Fixed capacity, FIFO | When you know max pending tasks |
| `SynchronousQueue` | Zero capacity | Each put must have a take | CachedThreadPool — direct handoff, no buffering |
| `PriorityBlockingQueue` | No | Tasks ordered by priority | When task urgency varies |

---

## 4. Rejection Policies

When `maximumPoolSize` threads are all busy AND the queue is full, the rejection handler fires.

```java
// 1. AbortPolicy (default) — throws RejectedExecutionException
// Caller gets an exception. Good if caller can handle it with retry logic.

// 2. CallerRunsPolicy — caller thread runs the task itself
// Provides natural backpressure: caller slows down → submits fewer tasks
// Risk: Blocks the HTTP request thread or main thread

// 3. DiscardPolicy — silently drops the task
// DANGEROUS: silent data loss. Only acceptable for best-effort fire-and-forget metrics

// 4. DiscardOldestPolicy — drops oldest queued task, retries submission
// Useful if recent tasks supersede old ones (cache refresh, market data)

// 5. Custom — RECOMMENDED for production
executor.setRejectedExecutionHandler((runnable, pool) -> {
    metrics.increment("thread_pool.rejected");
    log.error("Task rejected from pool: {} pool={} queueSize={}",
        runnable.getClass().getSimpleName(),
        pool.getCorePoolSize(),
        pool.getQueue().size());
    // Optionally: put to dead-letter queue, save to DB for retry
    throw new RejectedExecutionException("Pool saturated: " + pool);
});
```

---

## 5. Thread Pool Sizing Formulas

### CPU-Bound Tasks

```
Optimal threads = N_cpu + 1

// "+1" handles rare page faults or cache misses where thread briefly pauses
// Example: 8-core machine → 9 threads for CPU-bound work
int cpuCount = Runtime.getRuntime().availableProcessors();
int poolSize = cpuCount + 1;
```

### I/O-Bound Tasks (Little's Law application)

```
Optimal threads = N_cpu × (1 + wait_time / service_time)

// Example: HTTP outbound calls
// CPU cores: 8
// Average wait for external HTTP response: 900ms
// Average CPU processing time: 100ms

// Pool size = 8 × (1 + 900/100) = 8 × 10 = 80 threads

// Interpretation: Each core can keep 10 tasks in flight simultaneously
// (1 running + 9 waiting for I/O)
```

> [!TIP]
> These are starting points, not gospel. Profile under realistic load. A thread pool with proper metrics (queue depth, active thread count, rejection rate) tells you whether to scale up or down. The formula gives you a starting number to validate.

### Real-World HTTP Server Example

```java
// Scenario: REST API calling 3 downstream services per request
// Downstream latency P99: 200ms, CPU time per request: 20ms
// Target: 500 RPS sustained

// Required threads = 500 RPS × 220ms per request = 110 concurrent requests
// With headroom: 150 threads, queue depth 300 (0.6s buffer at 500 RPS)

ThreadPoolExecutor apiPool = new ThreadPoolExecutor(
    64,                              // core: normal load
    150,                             // max: burst capacity
    30, TimeUnit.SECONDS,
    new ArrayBlockingQueue<>(300),   // 300 pending tasks max
    namedThreadFactory("api-handler"),
    new ThreadPoolExecutor.CallerRunsPolicy()
);
```

---

## 6. ForkJoinPool — Work-Stealing

`ForkJoinPool` is optimized for recursive divide-and-conquer tasks. Its defining feature is **work-stealing**: idle threads steal tasks from the tail of other threads' deques.

```
ForkJoinPool with 4 worker threads:
┌─────────────────────────────────────────────────────┐
│  Worker-1 deque: [task1] [task2] [task3] [task4]   │ ← head (own work)
│  Worker-2 deque: [task5] [task6]                    │
│  Worker-3 deque: []   ← idle, steals from Worker-1 │
│  Worker-4 deque: [task7]                            │
└─────────────────────────────────────────────────────┘
Worker-3 steals task4 from the TAIL of Worker-1's deque
(minimizes contention — owner works head, stealer takes tail)
```

```java
// RecursiveTask — returns a value
class SumTask extends RecursiveTask<Long> {
    private final long[] array;
    private final int start, end;
    private static final int THRESHOLD = 10_000;

    @Override
    protected Long compute() {
        if (end - start <= THRESHOLD) {
            return sumSequential(array, start, end);
        }
        int mid = (start + end) / 2;
        SumTask left = new SumTask(array, start, mid);
        SumTask right = new SumTask(array, mid, end);
        left.fork();              // Submit left to ForkJoinPool
        long rightResult = right.compute(); // Execute right inline
        long leftResult = left.join();      // Wait for left
        return leftResult + rightResult;
    }
}

ForkJoinPool pool = new ForkJoinPool(Runtime.getRuntime().availableProcessors());
long total = pool.invoke(new SumTask(bigArray, 0, bigArray.length));
```

### ForkJoinPool vs ThreadPoolExecutor

| Dimension | ForkJoinPool | ThreadPoolExecutor |
|---|---|---|
| Task model | Recursive, fork/join | Independent tasks |
| Scheduling | Work-stealing (per-thread deques) | Single shared queue |
| Best for | CPU-bound recursive algorithms | I/O-bound, independent tasks |
| `commonPool` | Shared JVM-wide pool | Dedicated pool per executor |
| Blocking tasks | Problematic — starves other tasks | Fine with properly sized pool |

### Parallel Streams and commonPool — The Hidden Trap

```java
// parallel() uses ForkJoinPool.commonPool() by default
list.parallelStream()
    .map(this::callExternalService) // BLOCKING CALL — dangerous!
    .collect(Collectors.toList());

// Problem: commonPool is shared across your entire application
// A blocking task in your parallel stream starves EVERY OTHER parallel stream
// AND CompletableFuture.supplyAsync() calls that use commonPool

// Fix: Use a custom ForkJoinPool
ForkJoinPool customPool = new ForkJoinPool(8);
customPool.submit(() ->
    list.parallelStream()
        .map(this::processItem)  // CPU-bound only
        .collect(Collectors.toList())
).get();
```

---

## 7. ScheduledExecutorService

```java
ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(2);

// One-time delayed execution
scheduler.schedule(() -> sendReminder(), 5, TimeUnit.MINUTES);

// Fixed-rate: fires every N time units from initial start time
// Next execution = previous START + period
// If execution takes longer than period → executions back up (no overlap)
scheduler.scheduleAtFixedRate(
    () -> collectMetrics(),
    0,              // initial delay
    30,             // period
    TimeUnit.SECONDS
);

// Fixed-delay: fires N time units AFTER previous execution ENDS
// Next execution = previous END + delay
// Total period = execution time + delay (never backs up)
scheduler.scheduleWithFixedDelay(
    () -> runMaintenance(),
    0,
    30,
    TimeUnit.SECONDS
);
```

| Method | Next Execution Calculated From | Risk |
|---|---|---|
| `scheduleAtFixedRate` | Previous start time | Tasks can queue up if execution > period |
| `scheduleWithFixedDelay` | Previous end time | Natural backpressure, never overlaps |

### Exception Swallowing — Production Trap

```java
// THIS IS SILENT DEATH:
scheduler.scheduleAtFixedRate(() -> {
    processData(); // Throws RuntimeException
    // Exception is caught by ScheduledExecutorService
    // Task is silently CANCELLED — no more scheduled executions
    // No log, no alert, task just stops running
}, 0, 1, TimeUnit.MINUTES);

// CORRECT — always wrap in try-catch:
scheduler.scheduleAtFixedRate(() -> {
    try {
        processData();
    } catch (Exception e) {
        log.error("Scheduled task failed — will retry next cycle", e);
        // Task continues to be scheduled
    }
}, 0, 1, TimeUnit.MINUTES);
```

> [!WARNING]
> This is one of the most common production outages from scheduled tasks. The task appears healthy in monitoring (no exception logged) but silently stops executing. Always wrap scheduled task body in try-catch and alert on failure.

---

## 8. Virtual Threads (Java 21) — Project Loom

Virtual threads are lightweight threads managed by the JVM, not the OS. They are designed to make the "thread-per-request" model viable at massive scale for I/O-bound workloads.

```
Platform Thread (before Loom):
  Java Thread → OS Kernel Thread → CPU Core
  1:1 mapping, ~1MB stack, expensive context switch

Virtual Thread (Java 21+):
  Java Virtual Thread → Carrier (Platform) Thread → CPU Core
  M:N mapping, ~few KB stack, JVM manages mounting/unmounting
```

```java
// Creating virtual threads
Thread vt = Thread.ofVirtual().start(() -> handleRequest(request));

// Virtual thread executor — creates new virtual thread per task
ExecutorService vtExecutor = Executors.newVirtualThreadPerTaskExecutor();
vtExecutor.submit(() -> {
    // I/O call — virtual thread unmounts from carrier thread during wait
    String response = httpClient.get("https://api.example.com/data");
    // Virtual thread remounts to continue
    return processResponse(response);
});
```

### When Virtual Threads Help vs Don't Help

| Scenario | Virtual Threads | Why |
|---|---|---|
| High-concurrency HTTP server (many I/O-waiting threads) | Excellent | Unmount during I/O, carrier thread free for others |
| Database connection pool with blocking queries | Excellent | Waiting for DB response = unmount |
| CPU-intensive computation (image processing, crypto) | No benefit | No I/O to unmount during |
| Code using `synchronized` blocks with I/O inside | PROBLEM | synchronized pins virtual thread to carrier thread — JDK 21 issue, improved in JDK 24 |
| `ThreadLocal` intensive code | Caution | `ThreadLocal` with virtual threads creates per-virtual-thread copies — memory can multiply |

```java
// PROBLEM in Java 21 (improved in later versions):
synchronized (lock) {
    String result = httpClient.get(url); // Blocks here
    // Virtual thread is PINNED to carrier thread during this I/O wait
    // Carrier thread is blocked — defeats the purpose
}

// FIX: Use ReentrantLock instead of synchronized
ReentrantLock lock = new ReentrantLock();
lock.lock();
try {
    String result = httpClient.get(url); // Virtual thread can unmount
} finally {
    lock.unlock();
}
```

---

## 9. Production Thread Pool Configuration in Spring Boot

### Custom Thread Pool with @Async

```java
@Configuration
@EnableAsync
public class AsyncConfig {

    @Bean(name = "orderProcessingExecutor")
    public Executor orderProcessingExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(8);
        executor.setMaxPoolSize(32);
        executor.setQueueCapacity(500);
        executor.setThreadNamePrefix("order-async-");
        executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
        executor.setWaitForTasksToCompleteOnShutdown(true);
        executor.setAwaitTerminationSeconds(30);
        executor.initialize();
        return executor;
    }

    @Bean(name = "notificationExecutor")
    public Executor notificationExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(4);
        executor.setMaxPoolSize(16);
        executor.setQueueCapacity(1000);
        executor.setThreadNamePrefix("notification-");
        executor.initialize();
        return executor;
    }
}

@Service
public class OrderService {

    @Async("orderProcessingExecutor") // Specify which pool
    public CompletableFuture<OrderResult> processOrderAsync(Order order) {
        OrderResult result = processOrder(order);
        return CompletableFuture.completedFuture(result);
    }
}
```

### Thread Naming — Non-Negotiable for Debugging

```java
ThreadFactory namedFactory = new ThreadFactoryBuilder()
    .setNameFormat("payment-worker-%d")   // payment-worker-0, payment-worker-1, ...
    .setDaemon(false)
    .setUncaughtExceptionHandler((thread, ex) -> {
        log.error("Uncaught exception in thread {}", thread.getName(), ex);
        metrics.increment("thread.uncaught_exception");
    })
    .build();
```

When you're staring at a thread dump at 3 AM, `payment-worker-12` tells you exactly where to look. `pool-1-thread-12` tells you nothing.

---

## 10. Real Interview Questions

**Q1: "What's wrong with Executors.newFixedThreadPool()?"**

`newFixedThreadPool(n)` creates a `ThreadPoolExecutor` with an unbounded `LinkedBlockingQueue`. Under sustained load exceeding processing capacity, tasks accumulate in the queue without bound. The queue can grow to millions of tasks, exhausting heap memory. Additionally, there is no rejection mechanism — the system will accept work until it runs out of memory. Always use a bounded `ArrayBlockingQueue` with an explicit rejection policy that logs and alerts.

---

**Q2: "Explain the task flow in ThreadPoolExecutor: when is a new thread created vs. task queued?"**

Tasks are processed in three phases: (1) If active threads < `corePoolSize`, a new thread is created to handle the task even if other threads are idle. (2) If active threads >= `corePoolSize`, the task is offered to the work queue. (3) If the queue is full AND active threads < `maximumPoolSize`, a new non-core thread is created. (4) If queue is full AND at max threads, the rejection handler fires. This means `maximumPoolSize` is only effective with a bounded queue.

---

**Q3: "When would you use SynchronousQueue in a thread pool?"**

`SynchronousQueue` has zero capacity — a producer cannot put unless there is a consumer waiting to take. In a thread pool, this means every submitted task must be immediately picked up by an existing thread, or a new thread must be created. This is the `newCachedThreadPool` behavior: tasks are never queued, threads are created on demand and cached for reuse. Use when task latency is critical and you cannot afford queuing delay. Risk: unbounded thread creation under burst load.

---

**Q4: "What is work-stealing in ForkJoinPool and why does it improve throughput?"**

Each worker thread has its own deque. The thread processes its own tasks from the head. When idle, it steals from the tail of another thread's deque. This is efficient because: (1) No contention on a shared queue — each thread manages its own deque. (2) Stealing from the tail takes the largest remaining subtasks — good work distribution. (3) Recursive fork operations naturally create subtasks in the deque. For independent-task workloads, regular thread pools are simpler. ForkJoinPool excels for recursive divide-and-conquer.

---

**Q5: "What's the difference between scheduleAtFixedRate and scheduleWithFixedDelay?"**

`scheduleAtFixedRate`: Next execution is scheduled based on the **previous start time**. If a task takes 5s and the period is 3s, tasks start backing up — the scheduler will fire as fast as the previous task completes without delay. `scheduleWithFixedDelay`: The delay is measured from the **previous completion time**. If a task takes 5s with a 3s delay, next execution starts 8s after the previous started. Use `scheduleWithFixedDelay` when you want consistent breathing room between executions. The most critical production trap: uncaught exceptions silently cancel all future executions in both modes.

---

## Revision Cheatsheet

```
THREAD POOL FLOW (ThreadPoolExecutor)
──────────────────────────────────────
Task arrives →
  threads < corePoolSize? → Create new thread
  threads >= core?        → Offer to queue
  queue full?             → threads < max? → Create new thread
  queue full + at max?    → REJECT

FACTORY METHOD DANGERS
───────────────────────
newFixedThreadPool    → Unbounded LinkedBlockingQueue → OOM
newCachedThreadPool   → Unbounded thread count (Integer.MAX_VALUE) → OOM

SAFE CONSTRUCTION
─────────────────
new ThreadPoolExecutor(core, max, keepAlive, unit,
    new ArrayBlockingQueue<>(capacity),
    namedThreadFactory,
    new CallerRunsPolicy())

QUEUE TYPES
───────────
LinkedBlockingQueue()  → Unbounded (dangerous)
LinkedBlockingQueue(n) → Bounded FIFO
ArrayBlockingQueue(n)  → Bounded FIFO (array-backed, faster for fixed size)
SynchronousQueue       → Zero capacity, direct handoff

SIZING FORMULAS
───────────────
CPU-bound:  N_cpu + 1
IO-bound:   N_cpu × (1 + wait/service)

VIRTUAL THREADS (Java 21)
──────────────────────────
Good: I/O-bound, high-concurrency servers
Bad:  CPU-bound, synchronized blocks with I/O inside (pins carrier thread)
Key:  Replace synchronized with ReentrantLock for I/O-within-critical-section

SCHEDULED TASK RULE
────────────────────
ALWAYS wrap body in try-catch
Uncaught exception = task silently cancelled forever
```

> You are now ahead of ~85% of candidates who have "used thread pools" but cannot explain why the default factory methods are unsafe or what happens to tasks when the pool is saturated.

# 01 — Multithreading Fundamentals

> [!NOTE]
> This is the bedrock. Every lock, every executor, every async pipeline sits on top of these concepts. A gap here shows up immediately in interviews — interviewers can detect it within 3 questions.

---

## 1. Thread Lifecycle — States and Transitions

```
                          ┌─────────────────────────────────────┐
                          │           THREAD STATES              │
                          └─────────────────────────────────────┘

   Thread t = new Thread()
          │
          ▼
      ┌────────┐   t.start()    ┌─────────┐
      │  NEW   │ ─────────────► │RUNNABLE │◄──────────────────────┐
      └────────┘                └─────────┘                       │
                                    │  │                          │
              synchronized block ◄──┘  └──► scheduler picks       │
              not available             thread to run             │
                   │                         │                    │
                   ▼                         ▼                    │
            ┌──────────┐             ┌────────────┐               │
            │ BLOCKED  │             │  RUNNING   │               │
            └──────────┘             └────────────┘               │
            (waiting for                  │   │                   │
             monitor lock)    sleep()     │   │  wait()           │
                              park()      │   │  join()           │
                                 │        │   │  park()           │
                                 ▼        │   ▼                   │
                           ┌──────────┐   │ ┌─────────┐          │
                           │  TIMED_  │   │ │ WAITING │          │
                           │ WAITING  │   │ └─────────┘          │
                           └──────────┘   │     │                 │
                                 │        │     │ notify()        │
                    timeout      │        │     │ notifyAll()     │
                    expires      │        │  unparked            │
                                 └────────┴─────┘                │
                                          │                      │
                                          │ run() returns        │
                                          ▼                      │
                                    ┌──────────┐                 │
                                    │TERMINATED│                 │
                                    └──────────┘                 │
                                                                  │
        ◄──────────────────────────────────────────────────────┘
              (Thread cannot be restarted from TERMINATED)
```

### State Transition Rules — What Interviewers Probe

| Transition | Trigger | Lock Released? |
|---|---|---|
| RUNNABLE → BLOCKED | Attempt to enter `synchronized` block held by another thread | N/A (doesn't have lock yet) |
| RUNNING → WAITING | `Object.wait()` called | **YES** — releases monitor |
| RUNNING → TIMED_WAITING | `Thread.sleep(ms)` called | **NO** — does NOT release monitor |
| RUNNING → TIMED_WAITING | `Object.wait(ms)` called | **YES** — releases monitor |
| WAITING → RUNNABLE | `notify()` / `notifyAll()` called | Must re-acquire monitor first |
| RUNNING → TERMINATED | `run()` completes or uncaught exception | N/A |

> [!WARNING]
> A TERMINATED thread cannot be restarted. Calling `t.start()` again throws `IllegalThreadStateException`. This is why thread pools reuse `Runnable` tasks, not `Thread` objects.

---

## 2. Thread Creation — Four Approaches Compared

```java
// Approach 1: Extend Thread
class MyThread extends Thread {
    @Override
    public void run() {
        System.out.println("Running in: " + Thread.currentThread().getName());
    }
}
new MyThread().start();

// Approach 2: Implement Runnable (preferred over extending Thread)
Runnable task = () -> System.out.println("Runnable task");
new Thread(task).start();

// Approach 3: Callable + Future (for return values and exceptions)
Callable<Integer> callable = () -> {
    Thread.sleep(1000);
    return 42;
};
ExecutorService executor = Executors.newSingleThreadExecutor();
Future<Integer> future = executor.submit(callable);
Integer result = future.get(); // Blocks until done — this is the problem

// Approach 4: CompletableFuture (modern — non-blocking chaining)
CompletableFuture<Integer> cf = CompletableFuture.supplyAsync(() -> 42);
cf.thenApply(val -> val * 2).thenAccept(System.out::println);
```

| Approach | Return Value | Exception Propagation | Cancellable | Chainable |
|---|---|---|---|---|
| `extends Thread` | No | No (only uncaught handler) | `interrupt()` | No |
| `Runnable` | No | No | `interrupt()` | No |
| `Callable` + `Future` | Yes | Yes (wrapped in `ExecutionException`) | `future.cancel()` | No (blocking `get()`) |
| `CompletableFuture` | Yes | Yes (via `exceptionally`) | Yes | Yes (non-blocking) |

**Battle-tested interview insight:** Always prefer `Runnable`/`Callable` over extending `Thread`. Extending `Thread` violates composition over inheritance, and Java is single-inheritance — you lose the ability to extend your own class hierarchy.

---

## 3. Thread.sleep vs Object.wait vs LockSupport.park

This is one of the most reliable senior interview traps. Candidates who haven't shipped real concurrent code almost always get the lock-release behavior wrong.

| Method | Requires Monitor | Releases Lock | Can Wake Early | Where Called |
|---|---|---|---|---|
| `Thread.sleep(ms)` | No | **No** | Via `interrupt()` | Anywhere |
| `Object.wait()` | **Yes** (must own monitor) | **Yes** | `notify()`, `notifyAll()`, `interrupt()` | Inside `synchronized` block |
| `Object.wait(ms)` | **Yes** | **Yes** | Same as above + timeout | Inside `synchronized` block |
| `LockSupport.park()` | No | No (no lock to release) | `LockSupport.unpark(thread)` | Anywhere |
| `LockSupport.park(ms)` | No | No | Same + timeout | Anywhere |

```java
// sleep() — thread pauses, HOLDS its lock the entire time
synchronized (lock) {
    Thread.sleep(1000); // Other threads CANNOT enter this block during sleep
}

// wait() — thread pauses, RELEASES its lock
synchronized (lock) {
    lock.wait(); // Lock is released. Other threads CAN enter.
    // After notify() + re-acquiring lock, execution resumes here
}

// LockSupport.park() — used internally by java.util.concurrent
// No monitor required. The "permit" model.
LockSupport.park(); // Thread suspends
// From another thread:
LockSupport.unpark(targetThread); // Give permit to wake up
```

> [!WARNING]
> **The Classic Interview Trap:** `Object.wait()` can return spuriously — the JVM is permitted to wake a waiting thread even without `notify()` being called. This is a documented behavior. If you use `if (condition) { wait(); }`, a spurious wakeup will proceed even if the condition is still false. **Always use `while`.**

```java
// WRONG — vulnerable to spurious wakeups
synchronized (queue) {
    if (queue.isEmpty()) {
        queue.wait(); // Wakes spuriously, proceeds with empty queue → NPE or corrupt state
    }
    process(queue.poll());
}

// CORRECT
synchronized (queue) {
    while (queue.isEmpty()) { // Re-checks condition after every wakeup
        queue.wait();
    }
    process(queue.poll());
}
```

---

## 4. Daemon Threads

```java
Thread daemon = new Thread(() -> {
    while (true) {
        // Background housekeeping — cache eviction, heartbeat, etc.
        cleanExpiredEntries();
        Thread.sleep(60_000);
    }
});
daemon.setDaemon(true); // MUST be set BEFORE start()
daemon.start();
```

**What happens when JVM exits:** The JVM terminates when all non-daemon threads finish. Daemon threads are killed *without* running their `finally` blocks or shutdown hooks. This is not a warning — it is the intended behavior.

| Property | Daemon Thread | Non-Daemon Thread |
|---|---|---|
| Blocks JVM shutdown | No | Yes |
| `finally` block on JVM exit | Not guaranteed | Executed |
| Default for new threads | Inherits from parent | Main thread = non-daemon |
| Use cases | GC, JIT, monitoring, cleanup timers | Business logic, I/O, request handling |

> [!WARNING]
> Never perform I/O or write to a database from a daemon thread without idempotency guarantees. The JVM can kill it mid-write. Log appenders (like Logback's async appender) handle this explicitly with a shutdown hook.

---

## 5. Thread Priorities — Why You Should NOT Rely on Them

```java
Thread t = new Thread(task);
t.setPriority(Thread.MAX_PRIORITY); // 10
t.setPriority(Thread.MIN_PRIORITY); // 1
t.setPriority(Thread.NORM_PRIORITY); // 5 (default)
```

Thread priorities are **hints to the OS scheduler**, not guarantees. On Linux (where most Java servers run), the JVM maps thread priorities to `nice` values — but the OS scheduler (CFS — Completely Fair Scheduler) largely ignores them under load. On Windows they map differently.

**Production reality:** If your correctness or throughput depends on thread priority ordering, your design is broken. Use explicit synchronization instead.

---

## 6. ThreadLocal — Deep Dive

`ThreadLocal` provides per-thread variable storage. Each thread accessing the variable gets its own isolated copy.

```java
// Per-request context storage (common in web frameworks)
public class RequestContext {
    private static final ThreadLocal<String> USER_ID = new ThreadLocal<>();
    private static final ThreadLocal<String> CORRELATION_ID = 
        ThreadLocal.withInitial(() -> UUID.randomUUID().toString());

    public static void setUserId(String id) { USER_ID.set(id); }
    public static String getUserId() { return USER_ID.get(); }
    public static void clear() {
        USER_ID.remove();     // CRITICAL — see memory leak section
        CORRELATION_ID.remove();
    }
}

// In a servlet filter
public void doFilter(HttpServletRequest req, HttpServletResponse res, FilterChain chain) {
    try {
        RequestContext.setUserId(extractUserId(req));
        chain.doFilter(req, res);
    } finally {
        RequestContext.clear(); // Always in finally — thread is returned to pool
    }
}
```

### The Memory Leak: Thread Pools + ThreadLocal

This is a production issue that has burned many teams.

```
Thread Pool Architecture:
┌─────────────────────────────────────────────────────────┐
│                    Thread Pool                          │
│  Thread-1 ──► ThreadLocalMap { key=ThreadLocal ref }   │
│  Thread-2 ──► ThreadLocalMap { ... }                   │
│  Thread-3 ──► ThreadLocalMap { ... }                   │
└─────────────────────────────────────────────────────────┘
          │
          │ Threads are REUSED — they never die
          │ ThreadLocalMap lives as long as the thread lives
          │
          ▼
  If you call ThreadLocal.set() without remove():
  - Value stays in map across requests
  - Next request from same thread sees stale data
  - In web containers: ClassLoader leak (Metaspace / PermGen)
```

```java
// The leak scenario
public void processRequest(String tenantId) {
    TENANT_CONTEXT.set(tenantId);
    // ... process ...
    // FORGOT to call TENANT_CONTEXT.remove()
    // Thread goes back to pool with tenantId still set
    // Next request from this thread inherits the old tenant — security breach
}
```

**Fix: Always `remove()` in a `finally` block.** Spring's `TransactionSynchronizationManager`, `SecurityContextHolder`, and Logback's `MDC` all follow this pattern.

### InheritableThreadLocal

```java
// Child threads inherit parent's ThreadLocal values
InheritableThreadLocal<String> context = new InheritableThreadLocal<>();
context.set("parent-trace-id");

Thread child = new Thread(() -> {
    System.out.println(context.get()); // Prints "parent-trace-id"
});
child.start();
```

> [!WARNING]
> `InheritableThreadLocal` copies values at thread creation time. With thread pools, threads are created once and reused — the inheritance happens during pool initialization, not per-task. Use `TransmittableThreadLocal` (Alibaba's library) or manual context propagation for thread pool scenarios.

### MDC and ThreadLocal

Logback/Log4j's `MDC` (Mapped Diagnostic Context) is built on `ThreadLocal`. Every `MDC.put("userId", id)` stores data in the current thread's local map, which is then injected into every log line via the pattern `%X{userId}`.

```java
// In filter
MDC.put("requestId", UUID.randomUUID().toString());
MDC.put("userId", extractUserId(request));
try {
    chain.doFilter(request, response);
} finally {
    MDC.clear(); // Critical — prevent memory leak and data bleed
}
```

---

## 7. Visibility and Atomicity — Proving i++ Is Not Atomic

### The Problem

```java
public class RaceConditionDemo {
    private static int counter = 0; // NOT volatile, NOT atomic

    public static void main(String[] args) throws InterruptedException {
        Runnable increment = () -> {
            for (int i = 0; i < 100_000; i++) {
                counter++; // This is NOT atomic
            }
        };

        Thread t1 = new Thread(increment);
        Thread t2 = new Thread(increment);
        t1.start(); t2.start();
        t1.join(); t2.join();

        System.out.println(counter); // Expected: 200,000. Actual: LESS (random)
    }
}
```

### Why `i++` Is Not Atomic — Bytecode Proof

```
// counter++ compiles to three bytecode instructions:
GETSTATIC counter    // 1. Read counter from memory into CPU register
IADD 1               // 2. Add 1 to the register value
PUTSTATIC counter    // 3. Write result back to memory

// Race condition window:
Thread-1: reads counter = 5
Thread-2: reads counter = 5  ← context switch happened BETWEEN Thread-1's read and write
Thread-1: writes counter = 6
Thread-2: writes counter = 6  ← Thread-1's increment is LOST
// Result: counter = 6 instead of 7
```

### volatile — Visibility Without Atomicity

```java
private static volatile int counter = 0;
// volatile guarantees:
// 1. Every read sees the LATEST write (no CPU cache staleness)
// 2. Write ordering (happens-before relationship)
// 3. Does NOT make counter++ atomic — still 3 bytecodes
```

`volatile` is sufficient for a **single writer, multiple readers** pattern (flag variable):

```java
private volatile boolean running = true;

// Main thread
running = false; // Visible to all threads immediately (no cache)

// Worker thread
while (running) {
    doWork();
}
```

---

## 8. synchronized — Deep Dive

### Object-Level vs Class-Level Lock

```java
public class LockDemo {
    // Instance method — locks on `this` (each object has its own lock)
    public synchronized void instanceMethod() {
        // Only one thread per INSTANCE can execute this
    }

    // Static method — locks on LockDemo.class (one lock for all instances)
    public static synchronized void staticMethod() {
        // Only one thread GLOBALLY can execute this
    }

    // Explicit block — fine-grained control
    public void blockMethod() {
        // Unlocked work here (runs concurrently)
        doExpensivePrep();

        synchronized (this) {
            // Critical section — only this part is locked
            updateSharedState();
        }

        // Unlocked work here
        doPostProcessing();
    }
}
```

**Production insight:** Prefer `synchronized` blocks over methods. Locking the entire method for setup/teardown that doesn't touch shared state is wasted contention.

### Reentrant Nature

```java
public class ReentrantDemo {
    public synchronized void outer() {
        System.out.println("outer");
        inner(); // Thread already owns the lock — this works
    }

    public synchronized void inner() {
        System.out.println("inner"); // No deadlock — Java monitors are reentrant
    }
}
```

The JVM tracks a **hold count** for each monitor. Each `synchronized` entry increments it; each exit decrements it. The monitor is only released when count reaches zero.

### Wait/Notify Producer-Consumer Pattern

```java
public class BoundedBuffer<T> {
    private final Queue<T> queue = new LinkedList<>();
    private final int capacity;

    public BoundedBuffer(int capacity) {
        this.capacity = capacity;
    }

    public synchronized void put(T item) throws InterruptedException {
        while (queue.size() == capacity) { // while — not if!
            wait(); // Releases lock, waits for space
        }
        queue.offer(item);
        notifyAll(); // Wake all waiting consumers
    }

    public synchronized T take() throws InterruptedException {
        while (queue.isEmpty()) { // while — not if!
            wait(); // Releases lock, waits for item
        }
        T item = queue.poll();
        notifyAll(); // Wake all waiting producers
        return item;
    }
}
```

**Why `notifyAll()` instead of `notify()`?**  
`notify()` wakes one arbitrary thread. If you have both producers and consumers waiting, and `notify()` wakes another producer (when you needed a consumer), they go back to sleep and you have a liveness problem. `notifyAll()` is safer unless you can guarantee all waiters are interchangeable.

---

## 9. Common Concurrency Bugs

### Race Condition

```java
// Classic check-then-act race condition
public class LazyInit {
    private static Connection instance;

    public static Connection getInstance() {
        if (instance == null) {         // Thread-1 and Thread-2 both see null
            instance = createConnection(); // Both create — first is overwritten
        }
        return instance;
    }
}

// Fix 1: synchronized (correct, but contention on every call)
public static synchronized Connection getInstance() { ... }

// Fix 2: Double-checked locking with volatile (preferred pattern)
private static volatile Connection instance;
public static Connection getInstance() {
    if (instance == null) {
        synchronized (LazyInit.class) {
            if (instance == null) {
                instance = createConnection();
            }
        }
    }
    return instance;
}
```

### Deadlock — Code Example

```java
public class DeadlockDemo {
    private final Object lockA = new Object();
    private final Object lockB = new Object();

    public void method1() {
        synchronized (lockA) {
            System.out.println("Thread 1: Holding A, waiting for B");
            synchronized (lockB) { // Waits for lockB
                System.out.println("Thread 1: Holding A and B");
            }
        }
    }

    public void method2() {
        synchronized (lockB) {
            System.out.println("Thread 2: Holding B, waiting for A");
            synchronized (lockA) { // Waits for lockA — DEADLOCK
                System.out.println("Thread 2: Holding B and A");
            }
        }
    }
}
// Thread-1 holds A, waits for B
// Thread-2 holds B, waits for A
// Neither can proceed → deadlock
```

### Livelock

```java
// Two threads keep yielding to each other — both active, neither progresses
while (true) {
    if (!otherThread.isWorking()) {
        doWork();
    } else {
        yield(); // "You go first" — both keep saying this
    }
}
// Fix: Introduce randomized backoff or strict ordering
```

### Starvation

```java
// Thread with LOW priority waiting for a synchronized block
// held frequently by HIGH priority threads
// Low priority thread might never get scheduled
// Fix: Fair locks (ReentrantLock with fairness=true) or priority inheritance
```

---

## 10. Deadlock — Deep Dive

### The Four Coffman Conditions

All four must be present simultaneously for deadlock to occur. Eliminate any one and deadlock is impossible.

| Condition | Description | How to Eliminate |
|---|---|---|
| **Mutual Exclusion** | Resource can only be held by one thread | Use lock-free data structures |
| **Hold and Wait** | Thread holds a resource while waiting for another | Acquire all locks atomically (or release all on failure) |
| **No Preemption** | Locks cannot be forcibly taken | Use `tryLock()` with timeout |
| **Circular Wait** | Thread-1 waits for Thread-2's lock, Thread-2 waits for Thread-1's | Enforce global lock ordering |

### Prevention Strategy 1: Lock Ordering

```java
// Enforce consistent lock ordering by identity hash code
public void transfer(Account from, Account to, BigDecimal amount) {
    Account first = System.identityHashCode(from) < System.identityHashCode(to) ? from : to;
    Account second = first == from ? to : from;

    synchronized (first) {
        synchronized (second) {
            from.debit(amount);
            to.credit(amount);
        }
    }
}
// All threads acquire locks in the SAME ORDER → no circular wait
```

### Prevention Strategy 2: tryLock with Timeout

```java
ReentrantLock lockA = new ReentrantLock();
ReentrantLock lockB = new ReentrantLock();

public boolean doTransfer() throws InterruptedException {
    while (true) {
        boolean gotA = lockA.tryLock(100, TimeUnit.MILLISECONDS);
        if (!gotA) continue;
        try {
            boolean gotB = lockB.tryLock(100, TimeUnit.MILLISECONDS);
            if (!gotB) {
                lockA.unlock(); // Release A, retry later
                Thread.sleep(10 + ThreadLocalRandom.current().nextInt(50)); // Jitter
                continue;
            }
            try {
                performTransfer();
                return true;
            } finally {
                lockB.unlock();
            }
        } finally {
            if (lockA.isHeldByCurrentThread()) lockA.unlock();
        }
    }
}
```

### Deadlock Detection via Thread Dump

```
// jstack <pid> output when deadlocked:

"Thread-1" #12 prio=5 os_prio=0 tid=0x00007f RUNNABLE
   java.lang.Thread.State: BLOCKED (on object monitor)
   - waiting to lock <0x000000076af62208> (a java.lang.Object)
   - locked <0x000000076af62218> (a java.lang.Object)

"Thread-2" #13 prio=5 os_prio=0 tid=0x00007f RUNNABLE
   java.lang.Thread.State: BLOCKED (on object monitor)
   - waiting to lock <0x000000076af62218> (a java.lang.Object)  ← wants what Thread-1 holds
   - locked <0x000000076af62208> (a java.lang.Object)           ← holds what Thread-1 wants

Found one Java-level deadlock:
Thread-1 is waiting for Thread-2
Thread-2 is waiting for Thread-1
```

**Production procedure:** `jstack <pid> > thread_dump.txt` — then search for "deadlock" in the output. JVM detects it for you.

---

## 11. Real Company Interview Questions

**Q1: "Explain the difference between `wait()` and `sleep()`. Why does `wait()` need to be in a `synchronized` block?"**

`sleep()` is a static `Thread` method that pauses the current thread for a duration without releasing any locks. `wait()` is an instance method on `Object` that releases the monitor and suspends the thread until notified. `wait()` must be inside a `synchronized` block because: (1) it needs a monitor to release, and (2) the check-then-wait operation must be atomic — if you check a condition and then get preempted before calling `wait()`, the notifying thread might call `notify()` before you're actually waiting, causing you to miss the signal.

---

**Q2: "You have a shared counter incremented by 10 threads. You used `volatile`. Is it thread-safe?"**

No. `volatile` guarantees visibility (all threads see the latest write) but not atomicity. `counter++` is a read-modify-write sequence that compiles to three bytecodes. Two threads can both read the same value before either writes back. Correct fixes: `AtomicInteger`, `synchronized`, or `LongAdder` under high contention.

---

**Q3: "What is a ThreadLocal memory leak? Have you seen it in production?"**

In a thread pool, threads are long-lived. If a `ThreadLocal.set()` call is made per-request without a corresponding `remove()`, the value persists in the thread's `ThreadLocalMap` across request boundaries. In Java EE/Spring web containers, this can hold references to application classloaders, preventing garbage collection of entire class hierarchies when you redeploy. The symptom is `Metaspace`/`PermGen` OOM after multiple redeployments. Fix: always `remove()` in a `finally` block at request boundaries.

---

**Q4: "Two threads are deadlocked. How do you detect it in production?"**

Take a thread dump with `jstack <pid>`. The JVM deadlock detector runs automatically and prints a `Found one Java-level deadlock` section with the cycle. For automated detection, `ThreadMXBean.findDeadlockedThreads()` returns thread IDs involved in deadlocks and can be called from a monitoring thread.

```java
ThreadMXBean bean = ManagementFactory.getThreadMXBean();
long[] deadlocked = bean.findDeadlockedThreads();
if (deadlocked != null) {
    alertOpsTeam("Deadlock detected: " + Arrays.toString(deadlocked));
}
```

---

**Q5: "What are spurious wakeups? Why do we use `while` instead of `if` with `wait()`?"**

The JVM specification explicitly allows `wait()` to return even when no `notify()` was called. This is permitted to allow JVM implementations to use OS-level condition variable implementations which may have this behavior (e.g., POSIX `pthread_cond_wait`). Using `if` means a spurious wakeup bypasses the condition check. Using `while` re-evaluates the condition on every wakeup, making the code correct regardless of spurious wakeups.

---

**Q6: "Explain the difference between BLOCKED and WAITING thread states."**

`BLOCKED`: Thread is trying to enter a `synchronized` block/method held by another thread. It's actively competing for a monitor lock.
`WAITING`: Thread has voluntarily given up CPU and is waiting for an explicit signal — via `wait()`, `join()`, or `park()`. It won't compete for CPU until explicitly woken.
The distinction matters for thread dump analysis: many `BLOCKED` threads indicate lock contention. Many `WAITING` threads is normal behavior (thread pool threads waiting for work).

---

**Q7: "Design a simple thread-safe singleton using double-checked locking. What is the role of `volatile`?"**

```java
public class Singleton {
    private static volatile Singleton INSTANCE;

    private Singleton() {}

    public static Singleton getInstance() {
        if (INSTANCE == null) {                    // First check (no lock)
            synchronized (Singleton.class) {
                if (INSTANCE == null) {            // Second check (with lock)
                    INSTANCE = new Singleton();
                }
            }
        }
        return INSTANCE;
    }
}
```

`volatile` is essential here. Without it, the JVM can reorder the object construction: (1) allocate memory, (2) assign reference, (3) initialize fields. Another thread doing the first `null` check could see a non-null but partially initialized object. `volatile` establishes a happens-before guarantee — all writes before the `volatile` write are visible to all reads after the `volatile` read.

---

## Revision Cheatsheet

```
THREAD STATES
─────────────
NEW → RUNNABLE: t.start()
RUNNABLE → BLOCKED: Waiting for synchronized monitor
RUNNABLE → WAITING: wait() / join() / park()
RUNNABLE → TIMED_WAITING: sleep(ms) / wait(ms) / parkNanos()
Any → TERMINATED: run() completes

LOCK RELEASE BEHAVIOR
──────────────────────
Thread.sleep()      → Does NOT release lock
Object.wait()       → DOES release monitor lock
LockSupport.park()  → No lock involved

CRITICAL RULES
──────────────
• Always use while() not if() with wait()
• Always remove() ThreadLocal in finally block
• i++ is NOT atomic — 3 bytecodes
• volatile guarantees visibility, NOT atomicity
• Daemon threads: no finally on JVM shutdown

DEADLOCK CONDITIONS (all 4 must be present)
────────────────────────────────────────────
1. Mutual exclusion
2. Hold and wait
3. No preemption
4. Circular wait

PREVENTION
──────────
• Lock ordering (consistent acquisition order)
• tryLock() with timeout + jitter
• Reduce lock scope

DETECTION
─────────
• jstack <pid> → search "deadlock"
• ThreadMXBean.findDeadlockedThreads()
```

> You are now ahead of ~80% of candidates who can talk about threads but cannot explain lock release semantics, spurious wakeups, or ThreadLocal memory leaks from first principles.

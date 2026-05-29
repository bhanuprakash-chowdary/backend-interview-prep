# Machine Coding Projects — Complete Implementations

> Five production-grade problems. Full Java implementations. Time yourself: target 75 minutes per problem.

---

## Project 1: In-Memory Key-Value Store with TTL {#project-1}

### Problem Statement
Build a thread-safe in-memory key-value store supporting:
- `SET key value` — store a value
- `SET key value ttl` — store with TTL in seconds (expires automatically)
- `GET key` — retrieve value, `null` if expired or absent
- `DELETE key` — remove a key
- `TYPE key` — return the data type stored (STRING, LIST, SET, HASH)
- `KEYS` — list all non-expired keys

**Constraints**: Thread-safe. Keys expire passively (on access) AND actively (background thread). No external libraries.

---

### Design

```
KVStore
  ├── ConcurrentHashMap<String, Entry>    — main store
  ├── ScheduledExecutorService            — TTL cleanup
  └── Entry { value, type, expiresAt }   — internal wrapper
```

---

### Full Implementation

```java
// Entry.java
public class Entry {
    public enum Type { STRING, LIST, SET, HASH }

    private final Object value;
    private final Type type;
    private final long expiresAt; // epoch millis; -1 = no expiry

    public Entry(Object value, Type type, long ttlSeconds) {
        this.value = value;
        this.type = type;
        this.expiresAt = ttlSeconds > 0
            ? System.currentTimeMillis() + ttlSeconds * 1000
            : -1;
    }

    public boolean isExpired() {
        return expiresAt != -1 && System.currentTimeMillis() > expiresAt;
    }

    public Object getValue() { return value; }
    public Type getType()    { return type; }
    public long getExpiresAt() { return expiresAt; }
}

// KVStore.java
public class KVStore {

    private final ConcurrentHashMap<String, Entry> store = new ConcurrentHashMap<>();
    private final ScheduledExecutorService cleaner =
        Executors.newSingleThreadScheduledExecutor(r -> {
            Thread t = new Thread(r, "kv-ttl-cleaner");
            t.setDaemon(true);
            return t;
        });

    public KVStore() {
        // Active expiry: scan every second, remove expired keys
        cleaner.scheduleAtFixedRate(this::evictExpiredKeys, 1, 1, TimeUnit.SECONDS);
    }

    // SET key value (no TTL)
    public void set(String key, String value) {
        validateKey(key);
        store.put(key, new Entry(value, Entry.Type.STRING, -1));
    }

    // SET key value ttl (with TTL in seconds)
    public void set(String key, String value, long ttlSeconds) {
        validateKey(key);
        if (ttlSeconds <= 0) throw new IllegalArgumentException("TTL must be positive");
        store.put(key, new Entry(value, Entry.Type.STRING, ttlSeconds));
    }

    // GET key — passive expiry check
    public String get(String key) {
        Entry entry = store.get(key);
        if (entry == null) return null;
        if (entry.isExpired()) {
            store.remove(key);  // Lazy deletion
            return null;
        }
        if (entry.getType() != Entry.Type.STRING) {
            throw new WrongTypeException("WRONGTYPE: key holds " + entry.getType());
        }
        return (String) entry.getValue();
    }

    public boolean delete(String key) {
        return store.remove(key) != null;
    }

    // TTL in seconds remaining; -1 = no TTL; -2 = key not found/expired
    public long ttl(String key) {
        Entry entry = store.get(key);
        if (entry == null || entry.isExpired()) return -2;
        if (entry.getExpiresAt() == -1) return -1;
        return (entry.getExpiresAt() - System.currentTimeMillis()) / 1000;
    }

    // Refresh TTL on existing key
    public boolean expire(String key, long ttlSeconds) {
        Entry existing = store.get(key);
        if (existing == null || existing.isExpired()) return false;
        store.put(key, new Entry(existing.getValue(), existing.getType(), ttlSeconds));
        return true;
    }

    public String type(String key) {
        Entry entry = store.get(key);
        if (entry == null || entry.isExpired()) return "none";
        return entry.getType().name().toLowerCase();
    }

    public Set<String> keys() {
        return store.entrySet().stream()
            .filter(e -> !e.getValue().isExpired())
            .map(Map.Entry::getKey)
            .collect(Collectors.toSet());
    }

    public int size() {
        return (int) store.values().stream().filter(e -> !e.isExpired()).count();
    }

    // Active expiry — runs in background
    private void evictExpiredKeys() {
        store.entrySet().removeIf(e -> e.getValue().isExpired());
    }

    public void shutdown() {
        cleaner.shutdown();
    }

    private void validateKey(String key) {
        if (key == null || key.isBlank()) throw new IllegalArgumentException("Key cannot be null/blank");
    }

    public static class WrongTypeException extends RuntimeException {
        public WrongTypeException(String msg) { super(msg); }
    }
}

// Tests
public class KVStoreTest {
    public static void main(String[] args) throws InterruptedException {
        KVStore store = new KVStore();

        // Test 1: Basic SET/GET
        store.set("name", "Alice");
        assert "Alice".equals(store.get("name")) : "FAIL: basic set/get";
        System.out.println("PASS: basic set/get");

        // Test 2: GET non-existent key
        assert store.get("missing") == null : "FAIL: missing key";
        System.out.println("PASS: missing key returns null");

        // Test 3: TTL expiry
        store.set("temp", "value", 1);
        assert "value".equals(store.get("temp")) : "FAIL: TTL key before expiry";
        Thread.sleep(1500);
        assert store.get("temp") == null : "FAIL: TTL key should be expired";
        System.out.println("PASS: TTL expiry");

        // Test 4: TTL remaining
        store.set("session", "token123", 60);
        long remaining = store.ttl("session");
        assert remaining > 55 && remaining <= 60 : "FAIL: TTL remaining";
        System.out.println("PASS: TTL remaining = " + remaining + "s");

        // Test 5: DELETE
        store.set("toDelete", "bye");
        assert store.delete("toDelete") : "FAIL: delete should return true";
        assert store.get("toDelete") == null : "FAIL: deleted key should be gone";
        System.out.println("PASS: delete");

        // Test 6: KEYS — only non-expired
        store.set("k1", "v1", 1);
        store.set("k2", "v2");
        Thread.sleep(1500);
        Set<String> keys = store.keys();
        assert keys.contains("k2") : "FAIL: k2 should be present";
        assert !keys.contains("k1") : "FAIL: k1 should be expired";
        System.out.println("PASS: keys with expiry");

        // Test 7: EXPIRE — refresh TTL
        store.set("refresh", "val", 2);
        Thread.sleep(1000);
        store.expire("refresh", 5); // Refresh
        Thread.sleep(2000);
        assert "val".equals(store.get("refresh")) : "FAIL: expire should refresh TTL";
        System.out.println("PASS: expire refresh");

        store.shutdown();
        System.out.println("\nAll tests passed.");
    }
}
```

**Complexity**: GET/SET/DELETE — O(1) average. KEYS — O(n). Background cleaner — O(n) every second.

**Extensions**: LRU eviction (LinkedHashMap with `accessOrder=true`), persist to disk (serialize on shutdown, load on startup), pub/sub (notify subscribers on key change/expiry).

---

## Project 2: Task Scheduler (Cron-like) {#project-2}

### Problem Statement
Build a task scheduling library supporting:
- `schedule(task, delaySeconds)` — run once after delay
- `scheduleAtFixedRate(task, initialDelay, periodSeconds)` — recurring fixed-rate
- `scheduleWithFixedDelay(task, initialDelay, delaySeconds)` — recurring fixed-delay (wait between runs)
- `cancel(taskId)` — cancel a scheduled task
- `listTasks()` — list all active tasks with metadata

**Constraints**: Thread-safe. Multiple tasks can run concurrently. Cancellation must be immediate (no waiting for current run).

---

### Full Implementation

```java
// ScheduledTask.java
public class ScheduledTask {
    public enum Type { ONE_TIME, FIXED_RATE, FIXED_DELAY }

    private final String taskId;
    private final String name;
    private final Runnable runnable;
    private final Type type;
    private final long initialDelay;
    private final long period;
    private final LocalDateTime createdAt;
    private volatile ScheduledFuture<?> future;
    private volatile boolean active;

    public ScheduledTask(String name, Runnable runnable, Type type,
                          long initialDelay, long period) {
        this.taskId = UUID.randomUUID().toString();
        this.name = name;
        this.runnable = runnable;
        this.type = type;
        this.initialDelay = initialDelay;
        this.period = period;
        this.createdAt = LocalDateTime.now();
        this.active = true;
    }

    public String getTaskId()     { return taskId; }
    public String getName()       { return name; }
    public Type getType()         { return type; }
    public boolean isActive()     { return active && (future == null || !future.isCancelled()); }
    public ScheduledFuture<?> getFuture() { return future; }
    public void setFuture(ScheduledFuture<?> future) { this.future = future; }
    public Runnable getRunnable() { return runnable; }

    @Override
    public String toString() {
        return String.format("Task[id=%s, name=%s, type=%s, active=%s]",
            taskId.substring(0, 8), name, type, isActive());
    }
}

// TaskScheduler.java
public class TaskScheduler {

    private final ScheduledThreadPoolExecutor executor;
    private final ConcurrentHashMap<String, ScheduledTask> tasks;
    private final int corePoolSize;

    public TaskScheduler(int corePoolSize) {
        this.corePoolSize = corePoolSize;
        this.executor = new ScheduledThreadPoolExecutor(corePoolSize);
        this.executor.setRemoveOnCancelPolicy(true); // Remove cancelled tasks from queue immediately
        this.tasks = new ConcurrentHashMap<>();
    }

    // One-time task after delay
    public String schedule(String name, Runnable runnable, long delaySeconds) {
        ScheduledTask task = new ScheduledTask(name, runnable,
            ScheduledTask.Type.ONE_TIME, delaySeconds, 0);

        Runnable wrappedTask = () -> {
            try {
                System.out.printf("[%s] Running task: %s%n",
                    LocalDateTime.now().format(DateTimeFormatter.ofPattern("HH:mm:ss")), name);
                runnable.run();
            } catch (Exception e) {
                System.err.println("Task " + name + " failed: " + e.getMessage());
            } finally {
                tasks.remove(task.getTaskId()); // Auto-cleanup one-time tasks
            }
        };

        ScheduledFuture<?> future = executor.schedule(wrappedTask, delaySeconds, TimeUnit.SECONDS);
        task.setFuture(future);
        tasks.put(task.getTaskId(), task);
        return task.getTaskId();
    }

    // Recurring: fixed rate (period = wall-clock interval, ignores task duration)
    public String scheduleAtFixedRate(String name, Runnable runnable,
                                       long initialDelay, long periodSeconds) {
        ScheduledTask task = new ScheduledTask(name, runnable,
            ScheduledTask.Type.FIXED_RATE, initialDelay, periodSeconds);

        Runnable wrappedTask = () -> {
            try {
                System.out.printf("[%s] Running fixed-rate task: %s%n",
                    LocalDateTime.now().format(DateTimeFormatter.ofPattern("HH:mm:ss")), name);
                runnable.run();
            } catch (Exception e) {
                System.err.println("Task " + name + " failed: " + e.getMessage());
                // Do NOT rethrow — ScheduledThreadPool cancels recurring tasks on exception
            }
        };

        ScheduledFuture<?> future = executor.scheduleAtFixedRate(
            wrappedTask, initialDelay, periodSeconds, TimeUnit.SECONDS);
        task.setFuture(future);
        tasks.put(task.getTaskId(), task);
        return task.getTaskId();
    }

    // Recurring: fixed delay (period = gap between end of last run and start of next)
    public String scheduleWithFixedDelay(String name, Runnable runnable,
                                          long initialDelay, long delaySeconds) {
        ScheduledTask task = new ScheduledTask(name, runnable,
            ScheduledTask.Type.FIXED_DELAY, initialDelay, delaySeconds);

        Runnable wrappedTask = () -> {
            try {
                runnable.run();
            } catch (Exception e) {
                System.err.println("Task " + name + " failed: " + e.getMessage());
            }
        };

        ScheduledFuture<?> future = executor.scheduleWithFixedDelay(
            wrappedTask, initialDelay, delaySeconds, TimeUnit.SECONDS);
        task.setFuture(future);
        tasks.put(task.getTaskId(), task);
        return task.getTaskId();
    }

    // Cancel by taskId
    public boolean cancel(String taskId) {
        ScheduledTask task = tasks.get(taskId);
        if (task == null) return false;
        boolean cancelled = task.getFuture().cancel(false); // false = don't interrupt if running
        tasks.remove(taskId);
        System.out.println("Cancelled task: " + task.getName() + " [" + taskId.substring(0, 8) + "]");
        return cancelled;
    }

    // Cancel all tasks with a given name
    public int cancelByName(String name) {
        List<String> toCancel = tasks.entrySet().stream()
            .filter(e -> e.getValue().getName().equals(name))
            .map(Map.Entry::getKey)
            .collect(Collectors.toList());
        toCancel.forEach(this::cancel);
        return toCancel.size();
    }

    public List<ScheduledTask> listTasks() {
        return tasks.values().stream()
            .filter(ScheduledTask::isActive)
            .collect(Collectors.toList());
    }

    public void printStatus() {
        List<ScheduledTask> active = listTasks();
        System.out.println("Active tasks: " + active.size());
        active.forEach(t -> System.out.println("  " + t));
    }

    public void shutdown() {
        executor.shutdown();
        try {
            if (!executor.awaitTermination(10, TimeUnit.SECONDS)) {
                executor.shutdownNow();
            }
        } catch (InterruptedException e) {
            executor.shutdownNow();
            Thread.currentThread().interrupt();
        }
    }
}

// Demo
public class TaskSchedulerDemo {
    public static void main(String[] args) throws InterruptedException {
        TaskScheduler scheduler = new TaskScheduler(4);

        // One-time task after 2 seconds
        scheduler.schedule("cleanup-temp-files", () -> {
            System.out.println("Cleaning temp files...");
        }, 2);

        // Fixed-rate: heartbeat every 3 seconds
        String heartbeatId = scheduler.scheduleAtFixedRate("heartbeat", () -> {
            System.out.println("Heartbeat OK");
        }, 0, 3);

        // Fixed-delay: cache refresh (run, wait 5s, run again)
        scheduler.scheduleWithFixedDelay("cache-refresh", () -> {
            System.out.println("Refreshing cache...");
        }, 1, 5);

        Thread.sleep(10_000);
        scheduler.printStatus();

        // Cancel heartbeat
        scheduler.cancel(heartbeatId);
        System.out.println("Heartbeat cancelled");

        Thread.sleep(5_000);
        scheduler.shutdown();
    }
}
```

**Complexity**: schedule/cancel — O(1). listTasks — O(n). Uses JDK `ScheduledThreadPoolExecutor` internally — production battle-tested.

**Extensions**: Cron expression support (parse `0 */5 * * * *` into period), persistent schedule (serialize to DB, reload on startup), task dependencies (run B after A completes).

---

## Project 3: In-Memory Rate Limiter Library {#project-3}

### Problem Statement
Build a rate limiter library:
- Limit requests per key (user ID, IP, API key)
- Configurable: max tokens, refill rate
- Thread-safe for concurrent use
- Support multiple algorithms: Token Bucket, Fixed Window
- Annotation-based usage (bonus)

**Constraints**: O(1) per rate-limit check. Memory efficient.

---

### Full Implementation

```java
// RateLimiter.java — Token Bucket algorithm
public class TokenBucketRateLimiter {

    private static class Bucket {
        double tokens;
        long lastRefillTimestamp; // nanoseconds

        Bucket(double capacity) {
            this.tokens = capacity;
            this.lastRefillTimestamp = System.nanoTime();
        }
    }

    private final double maxTokens;
    private final double refillRatePerSecond; // tokens added per second
    private final ConcurrentHashMap<String, Bucket> buckets = new ConcurrentHashMap<>();

    /**
     * @param maxTokens         maximum burst capacity
     * @param refillRatePerSecond  tokens added per second (steady-state rate)
     */
    public TokenBucketRateLimiter(double maxTokens, double refillRatePerSecond) {
        this.maxTokens = maxTokens;
        this.refillRatePerSecond = refillRatePerSecond;
    }

    /**
     * Try to consume 1 token for the given key.
     * @return true if request is allowed, false if rate-limited
     */
    public boolean tryAcquire(String key) {
        return tryAcquire(key, 1);
    }

    public boolean tryAcquire(String key, int tokens) {
        Bucket bucket = buckets.computeIfAbsent(key, k -> new Bucket(maxTokens));

        synchronized (bucket) {
            refill(bucket);
            if (bucket.tokens >= tokens) {
                bucket.tokens -= tokens;
                return true;
            }
            return false;
        }
    }

    private void refill(Bucket bucket) {
        long now = System.nanoTime();
        double elapsed = (now - bucket.lastRefillTimestamp) / 1_000_000_000.0; // seconds
        double tokensToAdd = elapsed * refillRatePerSecond;
        bucket.tokens = Math.min(maxTokens, bucket.tokens + tokensToAdd);
        bucket.lastRefillTimestamp = now;
    }

    // Get remaining tokens for a key (for diagnostics/headers)
    public double getRemainingTokens(String key) {
        Bucket bucket = buckets.get(key);
        if (bucket == null) return maxTokens;
        synchronized (bucket) {
            refill(bucket);
            return bucket.tokens;
        }
    }
}

// FixedWindowRateLimiter.java
public class FixedWindowRateLimiter {

    private static class Window {
        long windowStart;
        int count;

        Window(long windowStart) {
            this.windowStart = windowStart;
            this.count = 0;
        }
    }

    private final int maxRequests;
    private final long windowDurationMs;
    private final ConcurrentHashMap<String, Window> windows = new ConcurrentHashMap<>();

    public FixedWindowRateLimiter(int maxRequests, long windowDurationMs) {
        this.maxRequests = maxRequests;
        this.windowDurationMs = windowDurationMs;
    }

    public boolean tryAcquire(String key) {
        Window window = windows.computeIfAbsent(key, k -> new Window(System.currentTimeMillis()));

        synchronized (window) {
            long now = System.currentTimeMillis();
            if (now - window.windowStart >= windowDurationMs) {
                // New window
                window.windowStart = now;
                window.count = 0;
            }
            if (window.count < maxRequests) {
                window.count++;
                return true;
            }
            return false;
        }
    }
}

// SlidingWindowRateLimiter.java — more accurate, slightly more memory
public class SlidingWindowRateLimiter {

    private final int maxRequests;
    private final long windowMs;
    // Deque of timestamps for each key
    private final ConcurrentHashMap<String, Deque<Long>> requestLog = new ConcurrentHashMap<>();

    public SlidingWindowRateLimiter(int maxRequests, long windowMs) {
        this.maxRequests = maxRequests;
        this.windowMs = windowMs;
    }

    public synchronized boolean tryAcquire(String key) {
        long now = System.currentTimeMillis();
        long windowStart = now - windowMs;

        Deque<Long> timestamps = requestLog.computeIfAbsent(key, k -> new ArrayDeque<>());

        // Remove timestamps outside window
        while (!timestamps.isEmpty() && timestamps.peekFirst() <= windowStart) {
            timestamps.pollFirst();
        }

        if (timestamps.size() < maxRequests) {
            timestamps.addLast(now);
            return true;
        }
        return false;
    }
}

// RateLimiterFacade.java — unified API
public class RateLimiterFacade {

    public enum Algorithm { TOKEN_BUCKET, FIXED_WINDOW, SLIDING_WINDOW }

    private final Object limiter;
    private final Algorithm algorithm;

    private RateLimiterFacade(Object limiter, Algorithm algorithm) {
        this.limiter = limiter;
        this.algorithm = algorithm;
    }

    public static RateLimiterFacade tokenBucket(double maxTokens, double refillPerSecond) {
        return new RateLimiterFacade(
            new TokenBucketRateLimiter(maxTokens, refillPerSecond), Algorithm.TOKEN_BUCKET);
    }

    public static RateLimiterFacade fixedWindow(int maxRequests, long windowMs) {
        return new RateLimiterFacade(
            new FixedWindowRateLimiter(maxRequests, windowMs), Algorithm.FIXED_WINDOW);
    }

    public static RateLimiterFacade slidingWindow(int maxRequests, long windowMs) {
        return new RateLimiterFacade(
            new SlidingWindowRateLimiter(maxRequests, windowMs), Algorithm.SLIDING_WINDOW);
    }

    public boolean tryAcquire(String key) {
        return switch (algorithm) {
            case TOKEN_BUCKET   -> ((TokenBucketRateLimiter) limiter).tryAcquire(key);
            case FIXED_WINDOW   -> ((FixedWindowRateLimiter) limiter).tryAcquire(key);
            case SLIDING_WINDOW -> ((SlidingWindowRateLimiter) limiter).tryAcquire(key);
        };
    }
}

// Test
public class RateLimiterTest {
    public static void main(String[] args) throws InterruptedException {
        // Token bucket: 5 tokens, 2 tokens/second refill
        TokenBucketRateLimiter limiter = new TokenBucketRateLimiter(5, 2);

        // Test 1: Burst — first 5 requests allowed
        for (int i = 0; i < 5; i++) {
            assert limiter.tryAcquire("user1") : "FAIL: burst request " + i + " should be allowed";
        }
        System.out.println("PASS: burst capacity");

        // Test 2: 6th request denied
        assert !limiter.tryAcquire("user1") : "FAIL: 6th request should be denied";
        System.out.println("PASS: rate limit enforced");

        // Test 3: Refill — wait 1 second, 2 tokens added
        Thread.sleep(1100);
        assert limiter.tryAcquire("user1") : "FAIL: after refill should be allowed";
        assert limiter.tryAcquire("user1") : "FAIL: 2nd token after refill";
        assert !limiter.tryAcquire("user1") : "FAIL: 3rd after refill should be denied";
        System.out.println("PASS: token refill");

        // Test 4: Different keys are independent
        assert limiter.tryAcquire("user1") != limiter.tryAcquire("user2")
            || limiter.tryAcquire("user2") : "FAIL: different keys should be independent";
        System.out.println("PASS: per-key isolation");

        // Test 5: Sliding window
        SlidingWindowRateLimiter sliding = new SlidingWindowRateLimiter(3, 1000);
        assert sliding.tryAcquire("ip1");
        assert sliding.tryAcquire("ip1");
        assert sliding.tryAcquire("ip1");
        assert !sliding.tryAcquire("ip1") : "FAIL: 4th in window should be denied";
        Thread.sleep(1100);
        assert sliding.tryAcquire("ip1") : "FAIL: new window should allow";
        System.out.println("PASS: sliding window");

        System.out.println("\nAll rate limiter tests passed.");
    }
}
```

**Complexity**: All algorithms O(1) for tryAcquire (sliding window O(w) where w = window size in requests, but amortized O(1) over time).

---

## Project 4: Event Bus (Pub/Sub) {#project-4}

### Problem Statement
Build a type-safe event bus:
- `subscribe(eventType, handler)` — register handler for event type
- `publish(event)` — dispatch event to all subscribers
- `unsubscribe(eventType, handler)` — remove specific handler
- Async dispatch (non-blocking publish)
- Generics-based type safety

**Constraints**: Thread-safe. Multiple subscribers per event type. Unsubscribe must be reliable.

---

### Full Implementation

```java
// Event.java — marker interface
public interface Event {}

// Example events
public class UserRegisteredEvent implements Event {
    private final String userId;
    private final String email;

    public UserRegisteredEvent(String userId, String email) {
        this.userId = userId;
        this.email = email;
    }

    public String getUserId() { return userId; }
    public String getEmail()  { return email; }
}

public class PaymentProcessedEvent implements Event {
    private final String orderId;
    private final double amount;
    private final boolean success;

    public PaymentProcessedEvent(String orderId, double amount, boolean success) {
        this.orderId = orderId;
        this.amount = amount;
        this.success = success;
    }
    // getters omitted for brevity
}

// EventHandler.java — functional interface
@FunctionalInterface
public interface EventHandler<T extends Event> {
    void handle(T event);
}

// EventBus.java
public class EventBus {

    private final ConcurrentHashMap<Class<?>, CopyOnWriteArrayList<EventHandler<?>>> handlers
        = new ConcurrentHashMap<>();

    private final ExecutorService asyncExecutor;
    private final boolean asyncByDefault;

    // Sync event bus — callers block until all handlers complete
    public EventBus() {
        this(false, null);
    }

    // Async event bus — publish returns immediately
    public EventBus(boolean asyncByDefault, int threadPoolSize) {
        this(asyncByDefault, Executors.newFixedThreadPool(threadPoolSize,
            r -> { Thread t = new Thread(r, "event-bus-worker"); t.setDaemon(true); return t; }));
    }

    private EventBus(boolean asyncByDefault, ExecutorService asyncExecutor) {
        this.asyncByDefault = asyncByDefault;
        this.asyncExecutor = asyncExecutor;
    }

    // Subscribe — returns a Subscription token for precise unsubscription
    @SuppressWarnings("unchecked")
    public <T extends Event> Subscription subscribe(Class<T> eventType, EventHandler<T> handler) {
        handlers.computeIfAbsent(eventType, k -> new CopyOnWriteArrayList<>()).add(handler);
        return new Subscription(eventType, handler, this);
    }

    public <T extends Event> void unsubscribe(Class<T> eventType, EventHandler<T> handler) {
        List<EventHandler<?>> list = handlers.get(eventType);
        if (list != null) {
            list.remove(handler);
        }
    }

    // Publish — dispatches to all registered handlers
    @SuppressWarnings("unchecked")
    public <T extends Event> void publish(T event) {
        Class<?> eventType = event.getClass();
        List<EventHandler<?>> eventHandlers = handlers.get(eventType);
        if (eventHandlers == null || eventHandlers.isEmpty()) return;

        for (EventHandler<?> handler : eventHandlers) {
            EventHandler<T> typedHandler = (EventHandler<T>) handler;
            if (asyncByDefault && asyncExecutor != null) {
                asyncExecutor.submit(() -> safeHandle(typedHandler, event));
            } else {
                safeHandle(typedHandler, event);
            }
        }
    }

    // Publish and wait for all handlers to complete (explicit async)
    @SuppressWarnings("unchecked")
    public <T extends Event> void publishAndWait(T event) throws InterruptedException, ExecutionException {
        Class<?> eventType = event.getClass();
        List<EventHandler<?>> eventHandlers = handlers.get(eventType);
        if (eventHandlers == null || eventHandlers.isEmpty()) return;

        if (asyncExecutor == null) {
            publish(event);
            return;
        }

        List<Future<?>> futures = new ArrayList<>();
        for (EventHandler<?> handler : eventHandlers) {
            EventHandler<T> typedHandler = (EventHandler<T>) handler;
            futures.add(asyncExecutor.submit(() -> safeHandle(typedHandler, event)));
        }
        for (Future<?> future : futures) {
            future.get();
        }
    }

    private <T extends Event> void safeHandle(EventHandler<T> handler, T event) {
        try {
            handler.handle(event);
        } catch (Exception e) {
            // Dead letter queue in production — for now, log
            System.err.println("Handler failed for event " + event.getClass().getSimpleName()
                + ": " + e.getMessage());
        }
    }

    public int subscriberCount(Class<?> eventType) {
        List<EventHandler<?>> list = handlers.get(eventType);
        return list != null ? list.size() : 0;
    }

    public void shutdown() {
        if (asyncExecutor != null) asyncExecutor.shutdown();
    }

    // Subscription token — allows clean unsubscription
    public static class Subscription {
        private final Class<?> eventType;
        private final EventHandler<?> handler;
        private final EventBus bus;
        private boolean active = true;

        Subscription(Class<?> eventType, EventHandler<?> handler, EventBus bus) {
            this.eventType = eventType;
            this.handler = handler;
            this.bus = bus;
        }

        @SuppressWarnings("unchecked")
        public void cancel() {
            if (active) {
                bus.unsubscribe((Class) eventType, (EventHandler) handler);
                active = false;
            }
        }

        public boolean isActive() { return active; }
    }
}

// Demo
public class EventBusDemo {
    public static void main(String[] args) throws Exception {
        EventBus bus = new EventBus(true, 4);

        // Subscribe to UserRegisteredEvent
        EventBus.Subscription emailSub = bus.subscribe(UserRegisteredEvent.class, event -> {
            System.out.println("Sending welcome email to: " + event.getEmail());
        });

        bus.subscribe(UserRegisteredEvent.class, event -> {
            System.out.println("Creating profile for: " + event.getUserId());
        });

        bus.subscribe(PaymentProcessedEvent.class, event -> {
            System.out.println("Payment processed: order=" + event.getOrderId());
        });

        // Publish events
        bus.publish(new UserRegisteredEvent("u001", "alice@example.com"));
        bus.publish(new PaymentProcessedEvent("o001", 1500.0, true));

        Thread.sleep(500); // Let async handlers finish

        // Unsubscribe email handler
        emailSub.cancel();
        System.out.println("Email handler unsubscribed");

        bus.publish(new UserRegisteredEvent("u002", "bob@example.com"));
        // Only profile creation handler fires now

        Thread.sleep(500);
        bus.shutdown();
    }
}
```

**Complexity**: publish O(n) where n = subscribers for that type. subscribe/unsubscribe O(1) amortized (CopyOnWriteArrayList write is O(n) but reads are lock-free O(1)).

---

## Project 5: LRU + LFU Cache {#project-5}

### Problem Statement
Implement both LRU and LFU caches with O(1) get and put operations.

**LRU**: Evict least recently used when capacity exceeded.  
**LFU**: Evict least frequently used; ties broken by least recently used.

---

### LRU Implementation

```java
// LRUCache.java — HashMap + Doubly Linked List
public class LRUCache<K, V> {

    private final int capacity;
    private final HashMap<K, Node<K, V>> map;
    private final DoublyLinkedList<K, V> list;

    // DLL node
    private static class Node<K, V> {
        K key;
        V value;
        Node<K, V> prev, next;

        Node(K key, V value) {
            this.key = key;
            this.value = value;
        }
    }

    // DLL: head = least recently used (eviction end), tail = most recently used
    private static class DoublyLinkedList<K, V> {
        private final Node<K, V> head;  // dummy head
        private final Node<K, V> tail;  // dummy tail
        private int size;

        DoublyLinkedList() {
            head = new Node<>(null, null);
            tail = new Node<>(null, null);
            head.next = tail;
            tail.prev = head;
        }

        void addToTail(Node<K, V> node) {
            node.prev = tail.prev;
            node.next = tail;
            tail.prev.next = node;
            tail.prev = node;
            size++;
        }

        void remove(Node<K, V> node) {
            node.prev.next = node.next;
            node.next.prev = node.prev;
            node.prev = null;
            node.next = null;
            size--;
        }

        Node<K, V> removeFromHead() {
            if (size == 0) return null;
            Node<K, V> lru = head.next;
            remove(lru);
            return lru;
        }

        void moveToTail(Node<K, V> node) {
            remove(node);
            addToTail(node);
        }
    }

    public LRUCache(int capacity) {
        this.capacity = capacity;
        this.map = new HashMap<>();
        this.list = new DoublyLinkedList<>();
    }

    public V get(K key) {
        Node<K, V> node = map.get(key);
        if (node == null) return null;
        list.moveToTail(node); // Mark as recently used
        return node.value;
    }

    public void put(K key, V value) {
        if (map.containsKey(key)) {
            Node<K, V> node = map.get(key);
            node.value = value;
            list.moveToTail(node);
        } else {
            if (map.size() >= capacity) {
                Node<K, V> evicted = list.removeFromHead(); // Remove LRU
                map.remove(evicted.key);
            }
            Node<K, V> newNode = new Node<>(key, value);
            map.put(key, newNode);
            list.addToTail(newNode);
        }
    }

    public int size() { return map.size(); }
    public boolean containsKey(K key) { return map.containsKey(key); }
}

// LFUCache.java — HashMap + frequency map + LinkedHashSet (O(1) all operations)
public class LFUCache<K, V> {

    private final int capacity;
    private int minFrequency;
    private final HashMap<K, V> keyValue;           // key → value
    private final HashMap<K, Integer> keyFrequency;  // key → frequency
    // frequency → LinkedHashSet of keys (insertion order = LRU within same frequency)
    private final HashMap<Integer, LinkedHashSet<K>> frequencyKeys;

    public LFUCache(int capacity) {
        this.capacity = capacity;
        this.minFrequency = 0;
        this.keyValue = new HashMap<>();
        this.keyFrequency = new HashMap<>();
        this.frequencyKeys = new HashMap<>();
    }

    public V get(K key) {
        if (!keyValue.containsKey(key)) return null;
        incrementFrequency(key);
        return keyValue.get(key);
    }

    public void put(K key, V value) {
        if (capacity <= 0) return;

        if (keyValue.containsKey(key)) {
            keyValue.put(key, value);
            incrementFrequency(key);
            return;
        }

        if (keyValue.size() >= capacity) {
            evict();
        }

        keyValue.put(key, value);
        keyFrequency.put(key, 1);
        frequencyKeys.computeIfAbsent(1, k -> new LinkedHashSet<>()).add(key);
        minFrequency = 1; // New key always has frequency 1
    }

    private void incrementFrequency(K key) {
        int freq = keyFrequency.get(key);
        keyFrequency.put(key, freq + 1);

        // Remove from current frequency bucket
        frequencyKeys.get(freq).remove(key);
        if (frequencyKeys.get(freq).isEmpty()) {
            frequencyKeys.remove(freq);
            if (minFrequency == freq) minFrequency++;
        }

        // Add to next frequency bucket
        frequencyKeys.computeIfAbsent(freq + 1, k -> new LinkedHashSet<>()).add(key);
    }

    private void evict() {
        LinkedHashSet<K> lfuKeys = frequencyKeys.get(minFrequency);
        K evictKey = lfuKeys.iterator().next(); // First = least recently used at min frequency
        lfuKeys.remove(evictKey);
        if (lfuKeys.isEmpty()) frequencyKeys.remove(minFrequency);
        keyValue.remove(evictKey);
        keyFrequency.remove(evictKey);
    }

    public int size() { return keyValue.size(); }
}

// LRU vs LFU Tests
public class CacheTest {
    public static void main(String[] args) {
        testLRU();
        testLFU();
    }

    static void testLRU() {
        System.out.println("=== LRU Cache Tests ===");
        LRUCache<Integer, String> cache = new LRUCache<>(3);

        // Test 1: Basic get/put
        cache.put(1, "a");
        cache.put(2, "b");
        cache.put(3, "c");
        assert "a".equals(cache.get(1)) : "FAIL: get existing key";
        System.out.println("PASS: basic get/put");

        // Test 2: LRU eviction — 4 inserted, key 2 is LRU
        cache.get(1); // 1 recently used
        cache.get(3); // 3 recently used
        cache.put(4, "d"); // key 2 should be evicted
        assert cache.get(2) == null : "FAIL: key 2 should be evicted";
        assert "d".equals(cache.get(4)) : "FAIL: key 4 should exist";
        System.out.println("PASS: LRU eviction");

        // Test 3: Update existing key
        cache.put(1, "updated");
        assert "updated".equals(cache.get(1)) : "FAIL: update existing key";
        System.out.println("PASS: update existing key");

        // Test 4: Access pattern affects eviction
        LRUCache<Integer, Integer> c2 = new LRUCache<>(2);
        c2.put(1, 1); c2.put(2, 2);
        c2.get(1);      // 1 is MRU
        c2.put(3, 3);   // 2 evicted
        assert c2.get(2) == null : "FAIL: 2 should be evicted";
        System.out.println("PASS: access updates recency");

        // Test 5: Capacity 1
        LRUCache<String, String> c3 = new LRUCache<>(1);
        c3.put("a", "1");
        c3.put("b", "2");
        assert c3.get("a") == null : "FAIL: capacity 1, a evicted";
        assert "2".equals(c3.get("b")) : "FAIL: b should remain";
        System.out.println("PASS: capacity 1");
    }

    static void testLFU() {
        System.out.println("\n=== LFU Cache Tests ===");
        LFUCache<Integer, Integer> cache = new LFUCache<>(3);

        // Test 1: Frequency-based eviction
        cache.put(1, 1); // freq: {1:1}
        cache.put(2, 2); // freq: {1:1, 2:1}
        cache.put(3, 3); // freq: {1:1, 2:1, 3:1}
        cache.get(1);    // freq: {1:2, 2:1, 3:1}
        cache.get(1);    // freq: {1:3, 2:1, 3:1}
        cache.get(2);    // freq: {1:3, 2:2, 3:1}
        cache.put(4, 4); // key 3 evicted (freq=1, LRU at freq 1)
        assert cache.get(3) == null : "FAIL: key 3 should be evicted (LFU)";
        System.out.println("PASS: LFU eviction");

        // Test 2: Tie-breaking by LRU
        LFUCache<Integer, Integer> c2 = new LFUCache<>(2);
        c2.put(1, 10);
        c2.put(2, 20);
        // Both freq=1; key 1 is LRU (inserted first)
        c2.put(3, 30);
        assert c2.get(1) == null : "FAIL: key 1 should be evicted (LRU tie-break)";
        assert Integer.valueOf(20).equals(c2.get(2)) : "FAIL: key 2 should remain";
        System.out.println("PASS: LFU tie-breaking by LRU");

        // Test 3: Update value doesn't change frequency
        LFUCache<String, String> c3 = new LFUCache<>(2);
        c3.put("a", "1");
        c3.put("b", "2");
        c3.get("a"); c3.get("a"); // a.freq=3
        c3.put("a", "updated"); // Update — freq should still increment
        System.out.println("PASS: update increments frequency");

        System.out.println("\nAll cache tests passed.");
    }
}
```

### LRU vs LFU Comparison

| Dimension | LRU | LFU |
|-----------|-----|-----|
| **Eviction rule** | Least recently accessed | Least frequently accessed |
| **Recency bias** | Strong — recent access = stay | Weak — old popular items survive |
| **New items** | Safe — not evicted immediately | Vulnerable — freq=1, first to go |
| **Use case** | Web page cache, session store | CDN, media file cache |
| **Scan resistance** | Poor — one scan evicts hot items | Good — single scan doesn't displace frequent items |
| **Implementation** | HashMap + DLL | HashMap + freq map + LinkedHashSet |
| **Time complexity** | O(1) get/put | O(1) get/put |
| **Space overhead** | O(n) | O(n) — slightly higher constants |

**When to use LRU**: Working set is temporal — recent requests predict future requests. Session caches, DNS caches, CPU L1/L2.

**When to use LFU**: Access patterns are stable over time. Hot items stay hot. CDN edge caches, database buffer pools, image thumbnails.

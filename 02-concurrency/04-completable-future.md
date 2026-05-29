# 04 — CompletableFuture & Async Programming

> [!NOTE]
> CompletableFuture is the highest-ROI concurrency topic for senior interviews at 25-30 LPA companies. Every modern backend does async service calls. Interviewers expect you to design non-blocking pipelines, handle errors correctly, and understand thread scheduling. Candidates who can't distinguish `thenApply` from `thenApplyAsync` are immediately categorized as mid-level.

---

## 1. Why CompletableFuture Exists — The Problem with Future

```java
// Future — the old way
ExecutorService pool = Executors.newFixedThreadPool(4);
Future<User> userFuture = pool.submit(() -> fetchUser(userId));
Future<Order> orderFuture = pool.submit(() -> fetchOrder(orderId));

// PROBLEMS:
User user = userFuture.get();   // BLOCKING. Thread is parked.
Order order = orderFuture.get(); // BLOCKING. Another thread parked.
// While waiting, threads are doing NOTHING — just consuming stack space.

// Can't chain: "when user is fetched, fetch their preferences"
// No way to compose multiple futures
// Exception handling is painful (checked ExecutionException wrapping)
// No timeout unless you poll or use get(timeout) with repeated calls
// No way to manually complete a Future (for testing, mocking)
```

### The CompletableFuture Mental Model

```
CompletableFuture is a pipeline declaration.
You describe WHAT should happen WHEN results are ready — not HOW to wait for them.

Sequential (BAD):
fetchUser() → wait → fetchOrders() → wait → enrichWithPayment() → wait → return

Pipeline (GOOD):
fetchUser() ──┐
              ├──► when user ready: fetch orders AND fetch payment SIMULTANEOUSLY
              │         ▼                    ▼
              │   when both ready: combine → enrich → return
              └────────────────────────────────────────────
No thread blocked. Each stage runs when its input is ready.
```

---

## 2. Core API — With Thread Pool Mechanics

### supplyAsync and runAsync

```java
// supplyAsync — returns a value, runs in a thread pool
CompletableFuture<User> userFuture = CompletableFuture.supplyAsync(
    () -> userService.fetchUser(userId) // Runs in ForkJoinPool.commonPool() by default!
);

// runAsync — no return value (fire-and-forget)
CompletableFuture<Void> logFuture = CompletableFuture.runAsync(
    () -> auditService.logAccess(userId)
);

// ALWAYS pass a custom executor in production
ExecutorService ioPool = Executors.newFixedThreadPool(20);
CompletableFuture<User> userFuture = CompletableFuture.supplyAsync(
    () -> userService.fetchUser(userId),
    ioPool // Your thread pool, not commonPool
);
```

> [!WARNING]
> `supplyAsync` without an executor uses `ForkJoinPool.commonPool()` — the same pool used by parallel streams and internal JVM tasks. If your async task blocks (DB call, HTTP call), you are blocking commonPool threads and potentially starving every parallel stream in the JVM. **Always pass a custom executor for I/O operations.**

### thenApply vs thenApplyAsync — The Most Common Interview Trap

```java
CompletableFuture<User> userFuture = CompletableFuture.supplyAsync(
    () -> fetchUser(userId), ioPool
);

// thenApply: transformation runs in THE SAME THREAD that completed the previous stage
// (or the calling thread if the future is already complete)
CompletableFuture<String> name1 = userFuture.thenApply(user -> user.getName());
// Runs in ioPool thread (the one that fetched the user)

// thenApplyAsync: transformation runs in A NEW THREAD (defaulting to commonPool)
CompletableFuture<String> name2 = userFuture.thenApplyAsync(user -> user.getName());
// Runs in ForkJoinPool.commonPool() — potentially different thread

// thenApplyAsync with executor: transformation runs in SPECIFIED pool
CompletableFuture<String> name3 = userFuture.thenApplyAsync(
    user -> user.getName(), computePool
);
```

| Method | Where transformation runs |
|---|---|
| `thenApply(fn)` | Thread that completed previous stage (or calling thread if already done) |
| `thenApplyAsync(fn)` | `ForkJoinPool.commonPool()` |
| `thenApplyAsync(fn, executor)` | Specified executor |
| Same pattern | `thenRun`, `thenAccept`, `thenCompose`, `thenCombine`, `handle`, `whenComplete` |

**When does `thenApply` vs `thenApplyAsync` matter?**  
If the transformation is CPU-intensive (JSON parsing, business logic), `thenApplyAsync` with a compute pool prevents blocking the I/O thread. If it's lightweight (field access, string format), `thenApply` in the same thread avoids scheduling overhead.

### thenCompose — Chaining Async Operations (flatMap)

```java
// thenApply wraps in an extra CompletableFuture (wrong for chaining async)
CompletableFuture<CompletableFuture<Order>> wrongWay =
    userFuture.thenApply(user -> fetchOrderAsync(user.getId())); // Nested!

// thenCompose flattens — equivalent to flatMap in streams
CompletableFuture<Order> rightWay =
    userFuture.thenCompose(user -> fetchOrderAsync(user.getId())); // Flat

// Full async pipeline
CompletableFuture<EnrichedOrder> pipeline =
    CompletableFuture.supplyAsync(() -> fetchUser(userId), ioPool)
        .thenCompose(user -> fetchOrder(user.getLatestOrderId()))  // async chain
        .thenCompose(order -> enrichWithPayment(order))            // async chain
        .thenApply(order -> formatForResponse(order));             // sync transform
```

### thenCombine — Zip Two Independent Futures

```java
// Run two INDEPENDENT async calls simultaneously, combine results
CompletableFuture<User> userFuture =
    CompletableFuture.supplyAsync(() -> fetchUser(userId), ioPool);
CompletableFuture<Inventory> inventoryFuture =
    CompletableFuture.supplyAsync(() -> fetchInventory(productId), ioPool);

// Combine when BOTH are done
CompletableFuture<OrderEligibility> eligibility =
    userFuture.thenCombine(inventoryFuture,
        (user, inventory) -> checkEligibility(user, inventory));
// Both calls run in PARALLEL. Total time ≈ max(userTime, inventoryTime)
```

### allOf and anyOf

```java
// allOf: wait for ALL futures to complete
CompletableFuture<Void> allDone = CompletableFuture.allOf(f1, f2, f3);
allDone.thenRun(() -> System.out.println("All done"));

// allOf returns Void — to get results you need to call .join() on each future
CompletableFuture<String> result = CompletableFuture.allOf(f1, f2, f3)
    .thenApply(v -> {
        return f1.join() + f2.join() + f3.join(); // All completed — join() won't block
    });

// anyOf: complete as soon as the FASTEST future completes
CompletableFuture<Object> fastest = CompletableFuture.anyOf(f1, f2, f3);
fastest.thenAccept(result -> System.out.println("First result: " + result));
// Returns Object — you need to cast. anyOf loses type safety.
```

---

## 3. Error Handling — The Production-Critical Section

### exceptionally — Recovery

```java
CompletableFuture<User> userFuture =
    CompletableFuture.supplyAsync(() -> fetchUser(userId), ioPool)
        .exceptionally(throwable -> {
            log.warn("User fetch failed, returning default", throwable);
            return User.defaultUser(); // Recovery value — pipeline continues
        });
// If fetchUser throws, exceptionally provides a fallback
// If fetchUser succeeds, exceptionally is skipped entirely
```

### handle — Process Both Success and Failure

```java
CompletableFuture<Response> response =
    CompletableFuture.supplyAsync(() -> callDownstreamService(), ioPool)
        .handle((result, throwable) -> {
            if (throwable != null) {
                // Error path
                metrics.increment("service.error");
                return Response.error(throwable.getMessage());
            }
            // Success path
            metrics.increment("service.success");
            return Response.ok(result);
        });
// handle is ALWAYS called — unlike exceptionally which is only called on error
// handle can recover (return value) or re-throw
```

### whenComplete — Side Effects Without Modifying Result

```java
CompletableFuture<Order> orderFuture =
    CompletableFuture.supplyAsync(() -> processOrder(order), ioPool)
        .whenComplete((result, throwable) -> {
            // Called always — for logging, metrics, cleanup
            if (throwable != null) {
                log.error("Order processing failed: orderId={}", order.getId(), throwable);
            } else {
                log.info("Order processed: orderId={}, result={}", order.getId(), result);
            }
            // Return type is void — cannot modify the pipeline result
        });
// whenComplete does NOT change the result — it passes through unchanged
```

### Exception Propagation in Chains

```java
CompletableFuture<String> cf =
    CompletableFuture.supplyAsync(() -> { throw new RuntimeException("Step 1 failed"); })
        .thenApply(s -> s.toUpperCase())      // SKIPPED — exception propagates
        .thenApply(s -> s + "!")              // SKIPPED — exception propagates
        .exceptionally(ex -> "recovered");    // Catches the original exception

// All intermediate stages are skipped when an exception is in flight
// The FIRST exceptionally/handle encountered catches it
```

> [!WARNING]
> **Silent failure trap:** A `CompletableFuture` with no error handler that throws an exception will swallow it completely. The exception exists in the future's internal state, but if no code ever calls `.get()` or `.join()`, it is NEVER observed. In production, always attach a terminal error handler or use a global uncaught exception handler for async tasks.

```java
// SILENT FAILURE — exception never observed
CompletableFuture.runAsync(() -> {
    processOrder(order); // Throws RuntimeException
    // Exception stored in CF state, never retrieved
    // No log, no alert
}, pool);

// CORRECT — always attach error handler
CompletableFuture.runAsync(() -> processOrder(order), pool)
    .exceptionally(ex -> {
        log.error("Async order processing failed: {}", order.getId(), ex);
        alertingService.send("Order processing failure", ex);
        return null;
    });
```

---

## 4. Thread Pool Control — Production Rules

```java
// The Standard Production Pattern
@Bean
public ExecutorService ioExecutor() {
    return new ThreadPoolExecutor(
        10,                             // core
        50,                             // max
        60, TimeUnit.SECONDS,
        new ArrayBlockingQueue<>(500),
        new ThreadFactoryBuilder()
            .setNameFormat("cf-io-%d")
            .build(),
        new ThreadPoolExecutor.CallerRunsPolicy()
    );
}

@Bean
public ExecutorService computeExecutor() {
    int cores = Runtime.getRuntime().availableProcessors();
    return new ThreadPoolExecutor(
        cores,
        cores + 1,
        0, TimeUnit.SECONDS,
        new LinkedBlockingQueue<>(100),
        new ThreadFactoryBuilder()
            .setNameFormat("cf-compute-%d")
            .build(),
        new ThreadPoolExecutor.AbortPolicy()
    );
}

// Usage: always explicit
CompletableFuture<UserProfile> profile =
    CompletableFuture.supplyAsync(() -> fetchUserFromDB(id), ioExecutor)
        .thenApplyAsync(user -> enrichUserData(user), computeExecutor)
        .thenApplyAsync(enriched -> persistToCache(enriched), ioExecutor);
```

---

## 5. CompletableFuture Patterns

### Fan-Out / Fan-In (Call Multiple Services, Collect Results)

```java
public CompletableFuture<EnrichedOrder> enrichOrder(Order order) {
    // Fan-out: 3 parallel calls
    CompletableFuture<User> userFuture =
        CompletableFuture.supplyAsync(() -> userService.get(order.getUserId()), ioPool);
    CompletableFuture<Payment> paymentFuture =
        CompletableFuture.supplyAsync(() -> paymentService.get(order.getPaymentId()), ioPool);
    CompletableFuture<Shipment> shipmentFuture =
        CompletableFuture.supplyAsync(() -> shipmentService.get(order.getShipmentId()), ioPool);

    // Fan-in: wait for all, then combine
    return CompletableFuture.allOf(userFuture, paymentFuture, shipmentFuture)
        .thenApply(v -> EnrichedOrder.builder()
            .order(order)
            .user(userFuture.join())       // All complete — join() is non-blocking here
            .payment(paymentFuture.join())
            .shipment(shipmentFuture.join())
            .build());
}
```

### Timeout Pattern (Java 9+)

```java
// orTimeout: completes exceptionally if not done within timeout
CompletableFuture<Response> future =
    CompletableFuture.supplyAsync(() -> callSlowService(), ioPool)
        .orTimeout(2, TimeUnit.SECONDS)
        .exceptionally(ex -> {
            if (ex instanceof TimeoutException) {
                return Response.timeout("Service timed out");
            }
            return Response.error(ex.getMessage());
        });

// completeOnTimeout: completes with a default value on timeout (Java 9+)
CompletableFuture<List<Product>> recommendations =
    CompletableFuture.supplyAsync(() -> recommendationEngine.get(userId), ioPool)
        .completeOnTimeout(Collections.emptyList(), 500, TimeUnit.MILLISECONDS);
// Returns empty list instead of timeout error — graceful degradation
```

### Retry Pattern

```java
public <T> CompletableFuture<T> withRetry(
        Supplier<CompletableFuture<T>> taskSupplier,
        int maxAttempts,
        Duration delay,
        ScheduledExecutorService scheduler) {

    CompletableFuture<T> result = new CompletableFuture<>();

    retryHelper(taskSupplier, maxAttempts, delay, scheduler, result, 1);

    return result;
}

private <T> void retryHelper(
        Supplier<CompletableFuture<T>> taskSupplier,
        int maxAttempts, Duration delay,
        ScheduledExecutorService scheduler,
        CompletableFuture<T> result,
        int attempt) {

    taskSupplier.get().whenComplete((value, ex) -> {
        if (ex == null) {
            result.complete(value);
        } else if (attempt >= maxAttempts) {
            result.completeExceptionally(ex);
        } else {
            // Schedule retry with delay
            scheduler.schedule(
                () -> retryHelper(taskSupplier, maxAttempts, delay, scheduler, result, attempt + 1),
                delay.toMillis(),
                TimeUnit.MILLISECONDS
            );
        }
    });
}
```

---

## 6. Real Production Use Case — Order Enrichment

### The Problem Setup

```
Order data needs enrichment from 3 services before returning to client:
- User Service: name, tier, preferences
- Payment Service: payment method, status, history
- Shipping Service: estimated delivery, carrier info

SEQUENTIAL APPROACH (what juniors write):
User call:     300ms
Payment call:  250ms
Shipping call: 200ms
Total:         750ms → unacceptable for a REST API
```

### Sequential (Bad) vs Parallel (Good)

```java
// SEQUENTIAL — 750ms total
@GetMapping("/order/{id}")
public OrderResponse getOrder(@PathVariable Long id) {
    Order order = orderRepo.findById(id).orElseThrow();
    User user = userService.getUser(order.getUserId());          // 300ms
    Payment payment = paymentService.getPayment(order.getId()); // 250ms
    Shipping shipping = shipService.getShipping(order.getId()); // 200ms
    return buildResponse(order, user, payment, shipping);
}

// PARALLEL — ~300ms total (longest call dominates)
@GetMapping("/order/{id}")
public CompletableFuture<OrderResponse> getOrderAsync(@PathVariable Long id) {
    Order order = orderRepo.findById(id).orElseThrow();

    CompletableFuture<User> userFuture =
        CompletableFuture.supplyAsync(
            () -> userService.getUser(order.getUserId()), ioPool);

    CompletableFuture<Payment> paymentFuture =
        CompletableFuture.supplyAsync(
            () -> paymentService.getPayment(order.getId()), ioPool);

    CompletableFuture<Shipping> shippingFuture =
        CompletableFuture.supplyAsync(
            () -> shipService.getShipping(order.getId()), ioPool);

    return CompletableFuture.allOf(userFuture, paymentFuture, shippingFuture)
        .thenApply(v -> buildResponse(
            order,
            userFuture.join(),
            paymentFuture.join(),
            shippingFuture.join()
        ))
        .orTimeout(2, TimeUnit.SECONDS)
        .exceptionally(ex -> buildPartialResponse(order, ex));
}
```

**Time complexity:** Sequential = sum of all calls. Parallel = max of all calls. For 3 equal 300ms calls: sequential = 900ms, parallel = ~300ms. At scale with 100 concurrent requests: sequential needs 900 threads doing nothing 2/3 of the time; parallel needs ~100 threads with much better utilization.

<details>
<summary>Full production-grade implementation with metrics, fallbacks, and resilience</summary>

```java
@Service
public class OrderEnrichmentService {
    private final ExecutorService ioPool;
    private final MeterRegistry metrics;
    private final UserService userService;
    private final PaymentService paymentService;
    private final ShippingService shippingService;

    public CompletableFuture<EnrichedOrder> enrich(Order order) {
        long startTime = System.currentTimeMillis();

        CompletableFuture<User> userFuture = supplyWithFallback(
            () -> userService.get(order.getUserId()),
            () -> User.anonymous(),
            "user-service"
        );

        CompletableFuture<Payment> paymentFuture = supplyWithFallback(
            () -> paymentService.get(order.getPaymentId()),
            () -> Payment.unknown(),
            "payment-service"
        );

        CompletableFuture<Shipping> shippingFuture = supplyWithFallback(
            () -> shippingService.get(order.getId()),
            () -> Shipping.pending(),
            "shipping-service"
        );

        return CompletableFuture.allOf(userFuture, paymentFuture, shippingFuture)
            .orTimeout(3, TimeUnit.SECONDS)
            .thenApply(v -> {
                EnrichedOrder result = EnrichedOrder.builder()
                    .order(order)
                    .user(userFuture.join())
                    .payment(paymentFuture.join())
                    .shipping(shippingFuture.join())
                    .enrichmentDurationMs(System.currentTimeMillis() - startTime)
                    .build();
                metrics.timer("order.enrichment").record(
                    System.currentTimeMillis() - startTime, TimeUnit.MILLISECONDS
                );
                return result;
            })
            .exceptionally(ex -> {
                log.error("Order enrichment timed out or failed: orderId={}", order.getId(), ex);
                metrics.counter("order.enrichment.timeout").increment();
                return EnrichedOrder.partial(order); // Partial response is better than error
            });
    }

    private <T> CompletableFuture<T> supplyWithFallback(
            Supplier<T> primary,
            Supplier<T> fallback,
            String serviceName) {
        return CompletableFuture.supplyAsync(primary, ioPool)
            .orTimeout(1500, TimeUnit.MILLISECONDS)
            .exceptionally(ex -> {
                log.warn("{} call failed, using fallback: {}", serviceName, ex.getMessage());
                metrics.counter("downstream.fallback", "service", serviceName).increment();
                return fallback.get();
            });
    }
}
```

</details>

---

## 7. CompletableFuture vs Reactive (Mono/Flux)

| Dimension | CompletableFuture | Reactor (Mono/Flux) |
|---|---|---|
| Execution | **Eager** — task starts immediately on `supplyAsync` | **Lazy** — nothing runs until `subscribe()` |
| Cardinality | Single value | Mono: 0-1, Flux: 0-N |
| Backpressure | None | Built-in (Reactive Streams spec) |
| Operator richness | ~30 methods | 200+ operators (window, buffer, flatMapSequential...) |
| Learning curve | Moderate | Steep |
| Thread model | Manual (you specify executors) | Schedulers (boundedElastic, parallel, single) |
| Spring integration | Works in any Spring MVC/Boot app | Spring WebFlux (non-blocking all the way) |
| Debugging | Stack traces are readable | Async stack traces are painful |
| Best for | Parallel async calls in traditional MVC apps | Full reactive system (Netty, WebFlux) |

```java
// CompletableFuture — eager
CompletableFuture<User> cf = CompletableFuture.supplyAsync(() -> fetchUser(id));
// fetchUser() STARTS HERE immediately ^^^

// Mono — lazy
Mono<User> mono = Mono.fromCallable(() -> fetchUser(id));
// Nothing runs yet. Task starts only when:
mono.subscribe(user -> process(user)); // NOW it runs
```

**When to prefer CompletableFuture:**  
- Existing Spring MVC application (not WebFlux)
- Parallelizing a few service calls
- Team not familiar with reactive programming
- Simple async pipelines without streaming data

**When to prefer Reactor:**  
- Full non-blocking stack (WebFlux + R2DBC)
- Streaming data (server-sent events, reactive DB)
- Complex async pipelines with backpressure requirements
- Microservices where end-to-end non-blocking matters

---

## 8. Common Mistakes — What Fails in Production

### Blocking Inside Async

```java
// WRONG — blocking get() inside an async chain
CompletableFuture<Order> badPipeline =
    CompletableFuture.supplyAsync(() -> fetchUser(id), ioPool)
        .thenApply(user -> {
            // cf.get() BLOCKS the ioPool thread completely
            Order order = orderFuture.get(); // Deadlock risk if orderFuture also needs ioPool
            return combine(user, order);
        });

// CORRECT — use thenCombine or thenCompose
CompletableFuture<Order> goodPipeline =
    userFuture.thenCombine(orderFuture, (user, order) -> combine(user, order));
```

### Using commonPool for I/O

```java
// WRONG — no executor specified
CompletableFuture<String> bad =
    CompletableFuture.supplyAsync(() -> restTemplate.getForObject(url, String.class));
// Uses ForkJoinPool.commonPool()
// HTTP call blocks a commonPool thread
// 10 concurrent calls → 10 blocked commonPool threads
// Parallel streams now degrade because commonPool is saturated

// CORRECT
CompletableFuture<String> good =
    CompletableFuture.supplyAsync(
        () -> restTemplate.getForObject(url, String.class),
        ioPool // Your dedicated I/O pool
    );
```

### Not Handling Exceptions — Silent Failures

```java
// WRONG — fire and forget without error handler
CompletableFuture.runAsync(() -> sendEmail(user), pool);
// If sendEmail throws, it is SILENTLY SWALLOWED

// CORRECT
CompletableFuture.runAsync(() -> sendEmail(user), pool)
    .exceptionally(ex -> {
        log.error("Email send failed for user {}", user.getId(), ex);
        deadLetterQueue.enqueue(EmailJob.retry(user));
        return null;
    });
```

### CompletableFuture Memory Leak

```java
// WRONG — holding references in a map without completing them
Map<String, CompletableFuture<Result>> pendingRequests = new ConcurrentHashMap<>();

public CompletableFuture<Result> submitRequest(String requestId, Request req) {
    CompletableFuture<Result> future = new CompletableFuture<>();
    pendingRequests.put(requestId, future);
    // If response never comes, future stays in map FOREVER → memory leak
    return future;
}

// CORRECT — always add timeout and cleanup
public CompletableFuture<Result> submitRequest(String requestId, Request req) {
    CompletableFuture<Result> future = new CompletableFuture<>();
    pendingRequests.put(requestId, future);

    future.orTimeout(30, TimeUnit.SECONDS)
        .whenComplete((result, ex) -> pendingRequests.remove(requestId)); // Cleanup

    return future;
}
```

---

## 9. Real Interview Questions

**Q1: "What's the difference between thenApply and thenCompose?"**

`thenApply` takes a `Function<T, U>` — a synchronous transformation that returns a plain value. The result is wrapped in a `CompletableFuture<U>`. `thenCompose` takes a `Function<T, CompletableFuture<U>>` — the function itself returns a future. `thenCompose` flattens this so the result is `CompletableFuture<U>`, not `CompletableFuture<CompletableFuture<U>>`. Use `thenApply` for synchronous transformations (data mapping, formatting). Use `thenCompose` when the next step is itself an async operation — for chaining async calls without nesting.

---

**Q2: "How do you run 5 service calls in parallel and collect all results?"**

```java
List<CompletableFuture<ServiceResult>> futures = serviceIds.stream()
    .map(id -> CompletableFuture.supplyAsync(
        () -> serviceClient.call(id), ioPool))
    .collect(Collectors.toList());

CompletableFuture<List<ServiceResult>> allResults =
    CompletableFuture.allOf(futures.toArray(new CompletableFuture[0]))
        .thenApply(v -> futures.stream()
            .map(CompletableFuture::join) // All done — no blocking
            .collect(Collectors.toList()));
```

Key point: `allOf` returns `CompletableFuture<Void>` — you must extract results from individual futures in the `thenApply`. The `join()` calls here are non-blocking because `allOf` guarantees all are complete.

---

**Q3: "A CompletableFuture chain is throwing an exception but you see no log. Why?"**

Silent failure. An exception in a `CompletableFuture` is stored in its internal state and only surfaced when `.get()` or `.join()` is called. If the chain is fire-and-forget (no terminal consumer, no error handler), the exception is never observed. Fix: always attach `.exceptionally()` or `.handle()` as a terminal stage for error reporting. In Spring, consider a global `@Async` exception handler via `AsyncUncaughtExceptionHandler`.

---

**Q4: "thenApply vs thenApplyAsync — give a scenario where the difference matters."**

Scenario: You're fetching from a database (I/O-bound, using ioPool) and then encrypting the result (CPU-bound).

```java
// thenApply: encryption runs in the ioPool thread — blocks it from doing more I/O
dbFuture.thenApply(data -> encrypt(data)); // Wrong for CPU work on I/O thread

// thenApplyAsync with compute pool: encryption runs in computePool, ioPool thread freed
dbFuture.thenApplyAsync(data -> encrypt(data), computePool); // Correct separation
```

The difference also matters when a future is already completed before `thenApply` is called — in that case, `thenApply` runs on the calling thread synchronously, which may surprise you.

---

**Q5: "How would you implement a timeout with a default fallback?"**

Java 9+ provides `completeOnTimeout`:

```java
CompletableFuture<ProductRecommendations> recs =
    CompletableFuture.supplyAsync(() -> mlService.getRecommendations(userId), ioPool)
        .completeOnTimeout(
            ProductRecommendations.popular(), // Fallback value
            500,                              // Timeout
            TimeUnit.MILLISECONDS
        );
```

Pre-Java 9:
```java
ScheduledFuture<?> timeout = scheduler.schedule(
    () -> future.completeExceptionally(new TimeoutException()),
    500, TimeUnit.MILLISECONDS
);
future.whenComplete((r, e) -> timeout.cancel(false)); // Cancel timer on completion
```

---

**Q6: "What is the difference between CompletableFuture.get() and join()?"**

Both block until the future completes. `get()` throws checked exceptions: `InterruptedException` and `ExecutionException` (which wraps the actual cause). `join()` throws unchecked `CompletionException`. In async pipeline code, `join()` is cleaner because you avoid unwrapping `ExecutionException` to get to the real cause. However, `join()` inside a lambda in a `thenApply` chain is a code smell — it means you're blocking an async thread, which defeats the purpose.

---

**Q7: "Explain a CompletableFuture memory leak scenario."**

Pairing systems (waiting for a response by correlation ID) store `CompletableFuture<T>` in a `Map<String, CompletableFuture<T>>`. If a response never arrives (network partition, server crash), the future is never completed. The map holds a hard reference to the future, and the future may hold references to other objects (closures, data). These accumulate indefinitely. Fix: always apply `orTimeout()` on the future and remove the map entry in a `whenComplete` callback. Circuit breakers also help by failing fast rather than waiting indefinitely.

---

## Revision Cheatsheet

```
THREAD POOL RULES
──────────────────
ALWAYS pass executor to supplyAsync/runAsync in production
Never use commonPool for I/O operations
thenApply       → same thread as previous stage
thenApplyAsync  → ForkJoinPool.commonPool() (or specified executor)

CHAINING QUICK REFERENCE
──────────────────────────
thenApply(fn)        → sync transform, wraps in CF
thenCompose(fn→CF)   → async chain, flattens CF<CF<T>> to CF<T>
thenCombine(cf, fn)  → combine two independent futures
thenRun(Runnable)    → run side effect, returns CF<Void>
thenAccept(fn)       → consume result, returns CF<Void>

ERROR HANDLING
──────────────
exceptionally(fn)    → recover on error only, returns CF<T>
handle((r,e) -> v)   → always called, can recover, returns CF<T>
whenComplete(fn)     → always called, side effect only, passes through result

PARALLEL PATTERNS
─────────────────
allOf(f1, f2, f3)  → wait for all (returns CF<Void>)
anyOf(f1, f2, f3)  → first to complete (returns CF<Object>)

TIMEOUT (Java 9+)
──────────────────
orTimeout(n, unit)              → fail with TimeoutException
completeOnTimeout(default, n, unit) → succeed with default value

SILENT FAILURE PREVENTION
──────────────────────────
Always: .exceptionally() or .handle() as terminal stage
Always: orTimeout() to prevent hung futures and memory leaks
Never:  .get() or .join() inside a thenApply lambda
Never:  supplyAsync without explicit executor for I/O tasks

CF vs REACTIVE
───────────────
CF is EAGER (starts immediately)
Mono/Flux is LAZY (starts on subscribe)
Use CF for parallel service calls in Spring MVC
Use Reactor for full reactive/WebFlux stack
```

> You are now ahead of ~92% of candidates. Most can chain CompletableFuture calls. Very few can explain thread pool mechanics, silent failure prevention, memory leak scenarios, and the eager vs lazy distinction with Reactive — all of which are asked at senior level.

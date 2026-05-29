# Mock Technical Interview — Java Backend Round

> [!NOTE]
> **For the interviewer:** Read questions naturally. Don't show the candidate "Weak answer" / "Strong answer" sections. Give hints only after 3-4 minutes of struggle. Score using the rubric at the bottom.
>
> **For the candidate (solo practice):** Cover the model answers. Answer out loud for 2-3 minutes. Then uncover and self-evaluate honestly.

**Total time:** 50 minutes | **Structure:** Warm-up (10) → Deep Dive (20) → Coding (15) → Your Questions (5)

---

## ROUND 1: WARM-UP (10 minutes)

*Pick any 3 of these 5. Move fast — 2-3 minutes each. Depth over breadth.*

---

### Question 1: JVM Memory Model and GC

**Interviewer asks:**
> "Explain the JVM memory model. What happens when you create an object, how does it age, and what triggers a GC event?"

**Weak answer (avoid this):**
> "Java has a heap and stack. GC removes unused objects. There are Eden and survivor spaces."

*Why it's weak:* No mechanism, no GC phases, no practical connection.

**Strong answer includes:**
- JVM memory areas: heap (young gen = Eden + S0/S1, old gen), stack (per-thread), metaspace
- Object allocation path: Eden → minor GC → survivor spaces → tenured (after threshold)
- GC triggers: Eden full (minor GC), old gen full (major/full GC)
- Stop-the-world vs concurrent phases
- G1 GC as modern default and why

**Model Answer:**
> "When you create an object with `new`, the JVM allocates it in Eden space in the Young Generation. Objects that survive a minor GC are copied to survivor spaces — S0 or S1 — alternating each cycle. After surviving N GCs (default 15, tunable with `-XX:MaxTenuringThreshold`), objects are promoted to Old Generation.
>
> Minor GC runs when Eden is full — it's fast (milliseconds) and uses a stop-the-world pause. When Old Gen fills up, we get a Major GC — slower, potentially hundreds of milliseconds.
>
> In production, we run G1 GC with `-XX:MaxGCPauseMillis=200` as a soft target. G1 divides heap into equal regions rather than fixed young/old zones, and prioritizes collecting regions with the most garbage first — hence 'Garbage First.'
>
> With Razorpay-scale services, we tuned GC by increasing heap size, monitoring GC logs with `-Xlog:gc*`, and watching for promotion failure (old gen filling faster than GC can clear it) — which is a common pre-OOM signal."

---

### Question 2: synchronized vs ReentrantLock

**Interviewer asks:**
> "What is the difference between `synchronized` and `ReentrantLock`? When would you choose one over the other?"

**Weak answer:**
> "Both are used for thread synchronization. ReentrantLock is more powerful and has more features."

*Why it's weak:* No specifics, no mechanism, no decision criteria.

**Strong answer includes:**
- `synchronized`: automatic lock release, simpler syntax, reentrant, no try-lock
- `ReentrantLock`: `tryLock()`, timed lock, interruptible lock, fair mode, multiple conditions
- Must unlock in `finally` for `ReentrantLock`
- When each wins

**Model Answer:**
> "`synchronized` is the simpler choice — it's a language keyword, automatically releases the lock (even on exception), and is reentrant. The JVM has heavily optimized it with biased locking and lock coarsening.
>
> `ReentrantLock` gives you more control. The key additional capabilities are: `tryLock()` for non-blocking acquisition (useful for deadlock avoidance), `tryLock(timeout, unit)` for bounded waiting, `lockInterruptibly()` to respond to thread interrupts while waiting, and fair mode (`new ReentrantLock(true)`) to prevent thread starvation.
>
> The critical gotcha with `ReentrantLock` is that you MUST call `unlock()` in a `finally` block — if an exception occurs between `lock()` and `unlock()`, the lock is never released and you have a permanent deadlock.
>
> I'd choose `synchronized` by default. Switch to `ReentrantLock` when you need `tryLock()` for deadlock avoidance, or when you need multiple condition variables (like a bounded buffer with separate not-full and not-empty conditions)."

---

### Question 3: CompletableFuture in Production

**Interviewer asks:**
> "How does `CompletableFuture` work? Give me a real production use case where you'd use it."

**Weak answer:**
> "CompletableFuture is used for async programming. You can chain operations and run things in parallel."

*Why it's weak:* No mechanism, no thread pool awareness, no concrete use case.

**Strong answer includes:**
- Execution model (ForkJoinPool by default, custom executor recommended)
- `thenApply` vs `thenCompose` distinction
- `allOf` for parallel fan-out
- Exception handling with `exceptionally` / `handle`
- Production example: parallel service calls, timeout

**Model Answer:**
> "`CompletableFuture` represents an async computation that can be composed into pipelines. When you call `supplyAsync()`, the task runs on a thread pool — by default the common `ForkJoinPool`, but in production you should always pass a custom executor so you control queue size and thread count.
>
> The key distinction in the API: `thenApply` is flat-map for synchronous transformations (returns `CF<U>`), while `thenCompose` is flat-map for async transformations — it takes a function returning `CF<U>` and unwraps it, preventing `CF<CF<U>>`.
>
> Real production use case from my Razorpay experience: When a user initiates a payment, we needed to make three independent calls — fetch user KYC data, fetch account balance, and check fraud rules. Doing these sequentially added ~600ms. With `CompletableFuture.allOf()`, we fan out all three in parallel and aggregate the results.

```java
CompletableFuture<KycStatus> kyc = supplyAsync(() -> kycService.check(userId), executor);
CompletableFuture<Balance> balance = supplyAsync(() -> accountService.get(userId), executor);
CompletableFuture<FraudScore> fraud = supplyAsync(() -> fraudService.score(payload), executor);

CompletableFuture.allOf(kyc, balance, fraud)
    .orTimeout(2, TimeUnit.SECONDS)
    .thenApply(v -> buildPaymentContext(kyc.join(), balance.join(), fraud.join()))
    .exceptionally(ex -> PaymentContext.rejected("TIMEOUT"));
```

> Total latency becomes max(kyc, balance, fraud) instead of sum. The `orTimeout` ensures we don't hang indefinitely — critical in payment flows."

---

### Question 4: N+1 Problem

**Interviewer asks:**
> "Explain the N+1 problem. Have you encountered it in production? How did you resolve it?"

**Weak answer:**
> "N+1 is when you run one query for the parent and then one for each child. You fix it with JOIN FETCH."

*Why it's weak:* No production context, no tradeoffs, no JPA specifics.

**Strong answer includes:**
- Clear articulation of the problem with numbers
- JPA/Hibernate context (why it happens with LAZY loading)
- Multiple solutions and when to use each
- Production story (even if adapted)
- SQL evidence: mention EXPLAIN or query count logging

**Model Answer:**
> "N+1 is when loading N parent records causes N additional queries — one per record — to fetch associated data. Classic example: loading 100 orders with lazy-loaded items. Hibernate runs 1 query for orders, then 100 queries for items. If items are distributed across 100 partitions, that's 100 sequential round-trips at ~5ms each = 500ms just for associations.
>
> In production, I caught this by enabling `spring.jpa.show-sql=true` during a load test and saw 101 queries for a single endpoint. The endpoint was fetching the order list.
>
> Solutions in order of preference:
> 1. **DTO projection** — write a JPQL query that returns only the columns needed: `SELECT new OrderSummaryDto(o.id, o.total, i.name) FROM Order o JOIN o.items i`. No entity loading, no lazy init.
> 2. **JOIN FETCH** — `SELECT o FROM Order o JOIN FETCH o.items`. Loads everything in one query. Downside: Cartesian product if fetching multiple collections simultaneously.
> 3. **`@EntityGraph`** — on the repository method: `@EntityGraph(attributePaths = {'items'})`. Cleaner than JOIN FETCH in JPQL.
> 4. **`@BatchSize`** — `@BatchSize(size=20)` on the collection. Reduces from N queries to N/20 — not a fix, but a mitigation.
>
> My default is DTO projections for read APIs and entity graph for write APIs that need full entity state."

---

### Question 5: Transaction Propagation

**Interviewer asks:**
> "What is the difference between `@Transactional(propagation = REQUIRED)` and `REQUIRES_NEW`? Give a real example where you'd use each."

**Weak answer:**
> "REQUIRED joins an existing transaction and REQUIRES_NEW creates a new one."

*Why it's weak:* True but incomplete — doesn't explain rollback implications or use cases.

**Strong answer includes:**
- REQUIRED joins the outer transaction — rollback of inner = rollback of outer
- REQUIRES_NEW suspends the outer — fully independent transaction
- Use case: audit logging that must persist even if the outer transaction fails
- The self-invocation gotcha

**Model Answer:**
> "`REQUIRED` is the default: if a transaction exists, join it. If not, start one. They're the same transaction — if the inner method throws and rolls back, the outer transaction also rolls back. That's usually what you want for standard service calls.
>
> `REQUIRES_NEW` suspends the outer transaction and starts a completely independent one. The inner transaction commits or rolls back independently of the outer. This is critical for two use cases:
>
> **Use case 1 — Audit logging:** When processing a payment, even if the payment fails and rolls back, you need the audit record to persist. If the audit method is REQUIRED, the rollback wipes the audit too. With REQUIRES_NEW, the audit commits even if payment rolls back.

```java
@Transactional(propagation = REQUIRES_NEW)
public void logPaymentAttempt(String txId, String status) {
    auditRepo.save(new AuditLog(txId, status)); // persists regardless of outer TX
}
```

> **Use case 2 — Partial retry:** Processing a batch of 100 items. If item 37 fails, you want the other 99 to commit. Each item processed in REQUIRES_NEW gets its own transaction.
>
> The critical pitfall: self-invocation. If your service calls `this.methodWithRequiresNew()`, Spring's AOP proxy is bypassed — the method runs in the SAME transaction as the caller. You must inject the service into itself or restructure to a separate bean."

---

## ROUND 2: DEEP DIVE (20 minutes)

*Interviewer chooses Scenario A or B. Go deep. This is where senior vs mid-level candidates separate.*

---

### Scenario A: Production Incident — Latency Spike

**Interviewer prompt:**
> "It's 2 PM on a Monday. Your monitoring shows P99 latency for the payment confirmation endpoint jumped from 100ms to 5 seconds. You're the on-call engineer. Walk me through exactly how you'd diagnose and fix this."

**What the interviewer is testing:**
- Structured incident response (not panicking, not guessing)
- Knowledge of what metrics to look at first
- Understanding of the system layers that can cause latency (DB, GC, thread pool, network, downstream services)
- Experience with real production debugging tools

**Ideal answer structure:**
1. **Gather signals** (don't act yet): Dashboards, alerts, recent deployments
2. **Isolate the layer**: Is it our service or a downstream?
3. **DB hypothesis first**: Connection pool, slow queries, locking
4. **JVM hypothesis second**: GC pauses, thread pool saturation
5. **Downstream hypothesis third**: 3rd party API, Kafka lag
6. **Mitigation** (while debugging): circuit breaker, rate limiting, rollback
7. **Fix and post-mortem**

**Model Answer:**
> "First, I don't touch anything — I gather context. I check:
> - **Recent deployments:** Was there a deployment in the last hour? Rollback is the fastest fix.
> - **Grafana/CloudWatch:** Is latency spiking on all instances or one? If one → possible memory/GC issue on that node. If all → shared resource (DB, downstream service).
> - **Error rate:** Is it latency with 200s, or latency with 500s? Different problems.
>
> **Hypothesis 1 — Database:** This is my first suspect for latency spikes.
> - Check connection pool metrics (HikariCP): Is `pendingThreads` > 0? If yes, pool exhaustion — connections are being held longer than usual.
> - Check slow query logs: Is a specific query suddenly taking 10x longer? Could be a missing index (new data pattern), lock contention, or vacuum interfering.
> - Check pg_activity or `SHOW PROCESSLIST` for blocking queries. One long transaction holding a row lock can queue hundreds of requests behind it.
>
> **Hypothesis 2 — JVM GC:** Check GC logs or Prometheus JVM metrics.
> - Is `jvm_gc_pause_seconds` spiking? A Full GC on a heap with memory leak causes stop-the-world pauses of seconds.
> - Is heap utilization near 100%? The GC is running constantly trying to free memory — this causes repeated STW events.
>
> **Hypothesis 3 — Thread pool saturation:** Check `executor.active` and `executor.queue.size`. If the thread pool is full, requests queue — this looks like latency but is actually queuing delay.
>
> **Hypothesis 4 — Downstream service:** Check response times of 3rd-party APIs (bank gateway, fraud service). If their P99 jumped from 50ms to 4s, our service is just waiting.
>
> **Mitigation while diagnosing:** Enable circuit breaker to fail fast for the downstream, add a timeout, and if the user impact is severe — rollback the recent deployment first and debug later.
>
> **For this specific endpoint (payment confirmation):** I'd check DB locking first — payment confirmation involves read-modify-write on account balances. If a slow query holds a row lock, it creates a lock queue and P99 goes to seconds. The fix is usually adding a query timeout and investigating the slow query with EXPLAIN ANALYZE."

**Red flags in answers:**
- Immediately looking at code without checking metrics
- Only checking one layer (only DB, or only code)
- No mention of distributed tracing (Jaeger/Zipkin)
- No mention of recent deployments as first check
- No mitigation plan — pure debugging, no business impact thinking

---

### Scenario B: Design Challenge — Thread-Safe Cache with TTL

**Interviewer prompt:**
> "Design and implement a thread-safe in-memory cache with TTL expiry and LRU eviction for a single JVM. Walk me through your design, then write the implementation."

**What the interviewer is testing:**
- Data structure selection reasoning
- Concurrency knowledge (which locks to use, why)
- TTL mechanism (lazy vs eager eviction)
- Edge cases: concurrent access, TTL race conditions

**Strong answer components:**

**Design discussion (5 minutes):**
> "I'll use `LinkedHashMap` in access-order mode as the backing structure — it gives O(1) get/put and automatically tracks access order for LRU. I'll wrap it in a `ReentrantReadWriteLock` — reads are concurrent, writes are exclusive.
>
> For TTL, I have two options: lazy eviction (check on access, remove if expired) or eager eviction (background thread). For a simple implementation, lazy is sufficient and avoids background thread complexity. For production, I'd add an eager cleaner.
>
> Each entry stores the value and an expiry timestamp. On `get()`, check if expired before returning — if expired, remove and return null."

**Code they expect to see:**

```java
public class LRUTTLCache<K, V> {
    private final int capacity;
    private final long ttlMillis;
    private final LinkedHashMap<K, CacheEntry<V>> cache;
    private final ReentrantReadWriteLock lock = new ReentrantReadWriteLock();

    private static class CacheEntry<V> {
        final V value;
        final long expiryTime;
        CacheEntry(V value, long ttlMillis) {
            this.value = value;
            this.expiryTime = System.currentTimeMillis() + ttlMillis;
        }
        boolean isExpired() { return System.currentTimeMillis() > expiryTime; }
    }

    public LRUTTLCache(int capacity, long ttlMillis) {
        this.capacity = capacity;
        this.ttlMillis = ttlMillis;
        this.cache = new LinkedHashMap<>(capacity, 0.75f, true) {
            @Override
            protected boolean removeEldestEntry(Map.Entry eldest) {
                return size() > capacity; // LRU eviction
            }
        };
    }

    public V get(K key) {
        lock.writeLock().lock(); // Write lock because we may remove expired entry
        try {
            CacheEntry<V> entry = cache.get(key);
            if (entry == null) return null;
            if (entry.isExpired()) {
                cache.remove(key);
                return null;
            }
            return entry.value;
        } finally {
            lock.writeLock().unlock();
        }
    }

    public void put(K key, V value) {
        lock.writeLock().lock();
        try {
            cache.put(key, new CacheEntry<>(value, ttlMillis));
        } finally {
            lock.writeLock().unlock();
        }
    }
}
```

**Edge cases to mention:**
- `get()` uses write lock because accessing in access-order LinkedHashMap MUTATES the map (moves node to end)
- TTL check and remove must be atomic — hence same lock
- For production: `ConcurrentHashMap` + external expiry wheel (Kafka's `TimingWheel`) for scale

---

## ROUND 3: CODING (15 minutes)

*One problem, 15 minutes. Think out loud. Ask clarifying questions before starting.*

---

### Problem 1: Group Anagrams

**Statement:**
> Given a list of strings, return groups of anagrams. Strings that are anagrams of each other should be in the same group.
>
> Input: `["eat", "tea", "tan", "ate", "nat", "bat"]`
> Output: `[["bat"], ["nat","tan"], ["ate","eat","tea"]]`

**Clarifying questions to ask:**
- "Can strings have uppercase? Special characters?"
- "What's the expected time complexity?"
- "Can the input list be empty?"

**Approach:**
> "Two strings are anagrams if they have the same characters with the same frequencies. A canonical key for a string is its sorted version — 'eat', 'tea', 'ate' all sort to 'aet'. I'll group by sorted key using `Collectors.groupingBy`."

**Full Java solution:**
```java
public List<List<String>> groupAnagrams(String[] strs) {
    return new ArrayList<>(
        Arrays.stream(strs)
            .collect(Collectors.groupingBy(s -> {
                char[] chars = s.toCharArray();
                Arrays.sort(chars);
                return new String(chars);
            }))
            .values()
    );
}
```

**Time complexity:** O(n * k log k) where n = number of strings, k = max string length (sorting each string)

**Space complexity:** O(n * k) — storing all strings in the map

**Alternative (frequency array key — O(n * k)):**
```java
private String getKey(String s) {
    int[] freq = new int[26];
    for (char c : s.toCharArray()) freq[c - 'a']++;
    return Arrays.toString(freq); // "#1#0#0#1#1#0..." as key
}
```

---

### Problem 2: Rate Limiter

**Statement:**
> Design and implement a thread-safe `RateLimiter` class that allows at most N requests per time window (e.g., 100 requests per second). Implement `boolean tryAcquire()` — returns true if request is allowed, false if rate-limited.

**Clarifying questions to ask:**
- "Fixed window or sliding window?"
- "Single node or distributed?"
- "What's the time window unit?"

**Approach (Sliding Window Log):**
> "I'll implement a sliding window counter using a `Deque` of timestamps. On each request, remove timestamps older than the window, then check if count < limit. This gives exact sliding window behavior."

**Full Java solution:**
```java
public class RateLimiter {
    private final int maxRequests;
    private final long windowMillis;
    private final Deque<Long> requestTimestamps = new ArrayDeque<>();
    private final ReentrantLock lock = new ReentrantLock();

    public RateLimiter(int maxRequests, long windowMillis) {
        this.maxRequests = maxRequests;
        this.windowMillis = windowMillis;
    }

    public boolean tryAcquire() {
        long now = System.currentTimeMillis();
        lock.lock();
        try {
            long windowStart = now - windowMillis;
            // Remove timestamps outside the window
            while (!requestTimestamps.isEmpty() && requestTimestamps.peekFirst() <= windowStart) {
                requestTimestamps.pollFirst();
            }
            if (requestTimestamps.size() < maxRequests) {
                requestTimestamps.addLast(now);
                return true;
            }
            return false;
        } finally {
            lock.unlock();
        }
    }
}
```

**Time complexity:** O(1) amortized — each timestamp is added and removed once

**Space complexity:** O(N) — at most N timestamps in the window

**Token Bucket alternative (bonus points):**
```java
public class TokenBucketRateLimiter {
    private final int capacity;
    private final double refillRatePerMs;
    private double tokens;
    private long lastRefillTime;

    public synchronized boolean tryAcquire() {
        refill();
        if (tokens >= 1) { tokens--; return true; }
        return false;
    }

    private void refill() {
        long now = System.currentTimeMillis();
        double newTokens = (now - lastRefillTime) * refillRatePerMs;
        tokens = Math.min(capacity, tokens + newTokens);
        lastRefillTime = now;
    }
}
```

> "For distributed rate limiting, I'd use Redis with a Lua script to atomically check and decrement a counter — this prevents the TOCTOU race you'd get with separate GET and SET commands."

---

## ROUND 4: YOUR QUESTIONS (5 minutes)

*Always have questions ready. Silence here reads as disengagement.*

### Technical Questions
1. "What does the tech stack look like — what's the primary language/framework, and are there any migrations in progress?"
2. "What's your current deployment frequency? Do you do feature flags or blue/green deployments?"
3. "What's the biggest technical debt on the team right now?"
4. "How do you handle incidents — what's the on-call rotation like, and what's a typical P1 incident?"

### Team Questions
5. "How large is the team, and how are engineers split between product feature work and infra/reliability?"
6. "How does code review work here — is it async PR review or synchronous sessions?"
7. "What does the onboarding look like for new engineers — how long until someone typically makes their first meaningful contribution?"

### Growth Questions
8. "What does the promotion process look like from SDE2 to SDE3 — is it calendar-based or achievement-based?"
9. "What would the first 90 days look like in this role?"
10. "What technical problem is the team most excited about solving in the next 6-12 months?"

---

## SCORING RUBRIC

### Round 1: Warm-Up (10 pts total)

| Criteria | Excellent (4-5) | Good (3) | Pass (2) | Fail (0-1) |
|----------|----------------|----------|----------|------------|
| Accuracy | No errors, adds nuance | Mostly correct | Minor gaps | Fundamental errors |
| Depth | Mechanism + use case + gotcha | Mechanism + use case | Mechanism only | Definition only |
| Communication | Crisp, structured, concise | Clear but verbose | Hard to follow | Confusing |

### Round 2: Deep Dive (10 pts total)

| Criteria | Excellent (4-5) | Good (3) | Pass (2) | Fail (0-1) |
|----------|----------------|----------|----------|------------|
| Structure | Systematic, layered approach | Mostly structured | Somewhat scattered | Random |
| Breadth | Covers all likely causes | Covers most | Covers obvious | Single hypothesis |
| Production experience | Specific anecdotes, real metrics | References past work | Theoretical | No evidence |

### Round 3: Coding (10 pts total)

| Criteria | Excellent (4-5) | Good (3) | Pass (2) | Fail (0-1) |
|----------|----------------|----------|----------|------------|
| Correctness | Runs, handles edge cases | Runs, minor issues | Mostly correct | Doesn't compile |
| Approach | Optimal, explained | Good, explained | Suboptimal but works | Brute force with no discussion |
| Communication | Thinks out loud throughout | Talks through approach | Silent but codes | Silent and stuck |
| Complexity | States and justifies | States it | Off by one | Not discussed |

### Overall Bar

| Score | Assessment |
|-------|-----------|
| **27-30** | Strong hire — move to next round / offer |
| **22-26** | Lean hire — one more round or scope-limited offer |
| **17-21** | Lean no hire — significant gaps in 1-2 areas |
| **< 17** | No hire — fundamental gaps across areas |

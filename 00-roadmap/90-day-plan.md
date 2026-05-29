# 90-Day Backend Interview Battle Plan

> This is a sprint, not a marathon. 90 days of focused intensity equals a career-level transformation. Every hour here is compounding against your future salary.

---

## Ground Rules

Before you start, internalize these:

1. **The plan is non-negotiable.** Skip a day and you skip it — do not double up. Double-up days create burnout and fake progress.
2. **Depth over breadth.** One concept understood deeply beats five concepts memorized shallowly. Interviewers can smell surface knowledge.
3. **Daily minimum: 1.5 hours on weekdays, 4 hours on weekends.** Even when exhausted. Even after bad days at work.
4. **The goal is not completion. The goal is transformation.** You should be able to explain every concept you've covered to a senior engineer at Razorpay without notes.
5. **Track your streak.** Missing 2 days in a row is a risk signal. Missing 3 is a plan failure. Restart the week, not the plan.

---

## Time Budget Analysis

| Day Type | Available Window | Net Study Time | Notes |
|---|---|---|---|
| Weekday (Mon-Thu) | 7:00 PM - 10:00 PM | 2.5 hours | After dinner break |
| Friday | 7:00 PM - 9:30 PM | 2 hours | Lighter — end of week |
| Saturday | 9:00 AM - 12:00 PM + 2:00 PM - 5:00 PM | 5.5 hours | Core deep dive day |
| Sunday | 9:00 AM - 12:00 PM + 2:00 PM - 4:00 PM | 5 hours | Sunday eve OFF |

**Total per week: ~22-24 hours**
**Total over 90 days: ~190-200 hours**

> [!NOTE]
> These numbers assume you actually close your phone and sit. If your evenings are consistently interrupted, protect Friday night and Saturday morning as your **sacred study blocks** above everything else.

---

## Daily Schedule Templates

### Weekday Template (Monday-Thursday)

```
7:00 PM - 7:30 PM   DSA — 1 problem, pattern-focused, no peeking at solution for 20 min
7:30 PM - 7:45 PM   Previous day's rapid revision (flash-card style, not re-reading)
7:45 PM - 9:45 PM   Core topic deep dive (see weekly schedule below)
9:45 PM - 10:00 PM  Write 3 bullet points: "What I learned. What surprised me. What I'll be asked."
```

### Friday Template (Wind-Down + Review)

```
7:00 PM - 7:20 PM   DSA — 1 easy problem for confidence
7:20 PM - 9:00 PM   Week review: re-read your own 3-bullet summaries from Mon-Thu
9:00 PM - 9:30 PM   Self-quiz: cover the notes, answer aloud as if in an interview
```

### Saturday Template (Deep Dive Day)

```
9:00 AM - 10:00 AM  DSA — 2 problems (1 medium, 1 hard if feeling strong)
10:00 AM - 12:00 PM System Design case study (full 45-min design + 45-min review)
12:00 PM - 2:00 PM  Break / lunch
2:00 PM - 5:00 PM   LLD / machine coding session (full problem end-to-end)
5:00 PM onwards     Rest. Recharge.
```

### Sunday Template (Consolidation + Mock)

```
9:00 AM - 11:00 AM  Deep dive on the week's hardest concept (the one you avoided)
11:00 AM - 12:00 PM Write a technical explanation of 2 concepts as if writing a blog post
2:00 PM - 4:00 PM   Mock interview Q&A self-drill (speak answers aloud, record yourself)
4:00 PM - 8:00 PM   REST. No study. Walk. Sleep. Recover.
8:00 PM onwards     COMPLETELY OFF. No guilt.
```

> [!WARNING]
> Sunday evening is protected. If you study Sunday evening, you accumulate a cognitive debt that manifests as a terrible Monday. The plan accounts for this. Trust it.

---

## Phase 1 — Foundation Lock-In (Days 1-30)

**Goal:** Bulletproof Java/JVM/Collections/Concurrency knowledge. No weak spots.

**Why this comes first:** Interviewers at Razorpay, PhonePe, and CRED routinely start with Java internals. Candidates who skip this phase get eliminated in Round 1 while believing their system design will save them. It won't.

---

### Week 1 — JVM, Memory Model, Garbage Collection

**Boss battle of the week:** Explain G1GC's region-based collection and why it was designed to replace CMS.

#### Monday — JVM Architecture

Study targets:
- Class loading mechanism: Bootstrap → Extension → Application classloader
- ClassLoader delegation model and why it prevents class duplication
- Method area vs Heap vs Stack vs PC Register vs Native Method Stack
- What lives where: static variables, instance variables, local variables, object references

Self-check (answer aloud without notes):
- [ ] Where does a `static final String` live in memory?
- [ ] What is the difference between the Stack and Heap?
- [ ] What happens when the Bootstrap ClassLoader cannot find a class?
- [ ] What is PermGen and why was it replaced by Metaspace in Java 8?

#### Tuesday — Heap Regions and Object Lifecycle

Study targets:
- Young generation: Eden, Survivor S0 and S1 — object promotion lifecycle
- Old generation: why long-lived objects end up here
- Minor GC vs Major GC vs Full GC — triggers and stop-the-world implications
- Object finalization — why `finalize()` is deprecated and what replaces it

Self-check:
- [ ] Describe the lifecycle of a newly created object from Eden to Old Gen
- [ ] What triggers a Minor GC vs a Full GC?
- [ ] Why does Full GC cause latency spikes in production services?
- [ ] What is a stop-the-world pause and when does it happen?

#### Wednesday — Garbage Collectors

Study targets:
- Serial GC: single-threaded, for small JVMs
- Parallel GC: throughput collector, multi-threaded minor GC
- CMS (deprecated): concurrent mark-sweep, low pause, fragmentation problem
- G1GC: region-based, predictable pause times, default since Java 9
- ZGC and Shenandoah: sub-millisecond pauses, Java 15+

Key G1GC concepts: regions, remembered sets, humongous objects, evacuation pauses

Self-check:
- [ ] Why was CMS deprecated in favor of G1GC?
- [ ] What is a G1GC "region" and how does it enable predictable pause times?
- [ ] How do you tune G1GC's max pause time target (`-XX:MaxGCPauseMillis`)?
- [ ] What are humongous allocations and why are they dangerous?

#### Thursday — Memory Leaks and Profiling

Study targets:
- Common memory leak patterns in Java: static collections, listeners not deregistered, ThreadLocal not cleaned
- WeakReference, SoftReference, PhantomReference — when to use each
- JVM flags for GC logging: `-Xlog:gc*`, `-verbose:gc`
- Tools: VisualVM, JProfiler, heap dump analysis with MAT
- `OutOfMemoryError` variants: Java heap space vs Metaspace vs GC overhead limit exceeded

Self-check:
- [ ] Explain 3 real production patterns that cause memory leaks
- [ ] When would you use a WeakHashMap over HashMap?
- [ ] What JVM flags would you set on a service getting OOMEs in production?
- [ ] How do you analyze a heap dump? What are you looking for?

#### Friday — Review + JVM Interview Questions

Drill these cold (spoken answers, no notes):
- "What happens during class loading?"
- "Explain G1GC to me like I'm debugging a latency spike"
- "We're seeing Full GC every 10 minutes. How do you diagnose this?"
- "What is the difference between -Xms and -Xmx? Why would you set them equal?"

**Week 1 pass criteria:** Can explain GC pause types, G1GC regions, memory areas, and class loading — all without notes, in under 2 minutes each.

---

### Week 2 — Collections, Streams, Generics

**Boss battle of the week:** Explain ConcurrentHashMap's segment locking evolution from Java 7 to Java 8 and what it means for throughput.

#### Monday — HashMap and TreeMap Internals

Study targets:
- HashMap internals: hash function, bucket array, chaining, treeification at threshold 8
- Why treeification threshold is 8 (statistical reasoning from Poisson distribution)
- Load factor 0.75 — the math behind it (space-time tradeoff)
- TreeMap: Red-Black tree, O(log n) operations, why it's used for range queries
- LinkedHashMap: doubly linked list + hash table, insertion-order vs access-order

Self-check:
- [ ] What happens when two keys have the same hash code in Java 8?
- [ ] Why is `String` a good HashMap key? (immutable, final hashCode)
- [ ] When does HashMap performance degrade to O(n)?
- [ ] What is the difference between `HashMap` and `LinkedHashMap` performance?

#### Tuesday — ConcurrentHashMap and Thread-Safe Collections

Study targets:
- Java 7 ConcurrentHashMap: segment locking (16 segments default)
- Java 8 ConcurrentHashMap: CAS + synchronized on bucket head node — much finer granularity
- ConcurrentHashMap does NOT allow null keys/values — why? (ambiguity with `get()`)
- `CopyOnWriteArrayList`: when to use (read-heavy, write-rare), when NOT to use
- `BlockingQueue` implementations: LinkedBlockingQueue, ArrayBlockingQueue, PriorityBlockingQueue
- `Collections.synchronizedList()` vs `CopyOnWriteArrayList` — the actual tradeoffs

Self-check:
- [ ] Why is ConcurrentHashMap faster than `Collections.synchronizedMap()` under concurrent load?
- [ ] What lock does ConcurrentHashMap acquire during `put()` in Java 8?
- [ ] When would CopyOnWriteArrayList cause an OOM and why?
- [ ] What is the difference between `poll()` and `take()` on a BlockingQueue?

#### Wednesday — Streams and Functional APIs

Study targets:
- Stream pipeline: source → intermediate (lazy) → terminal (eager)
- Parallel streams: ForkJoinPool.commonPool(), when they help vs hurt
- Why parallel streams on IO-bound tasks is dangerous
- Collectors: `groupingBy`, `partitioningBy`, `toMap`, `joining`, custom collectors
- `flatMap` vs `map`: when each is needed
- `Optional` — why it was designed the way it was, and why `Optional.get()` is an anti-pattern

```java
// Know the difference between these two — asked at CRED and Razorpay
List<String> names = employees.stream()
    .filter(e -> e.getDept().equals("Engineering"))
    .map(Employee::getName)
    .collect(Collectors.toList());         // mutable, non-thread-safe result

// vs
List<String> names = employees.stream()
    .filter(e -> e.getDept().equals("Engineering"))
    .map(Employee::getName)
    .toList();                             // Java 16+, immutable
```

Self-check:
- [ ] When does `Stream.parallel()` actually improve performance?
- [ ] What makes a stream operation "lazy"? How does it affect execution?
- [ ] Explain why `Optional.orElseGet()` is preferred over `Optional.orElse()` for expensive computations
- [ ] Write a collector that groups employees by department and counts them

#### Thursday — Generics and Type Erasure

Study targets:
- Type erasure: generics exist at compile time only, erased at bytecode level
- PECS: Producer Extends, Consumer Super — and why you need it
- Bounded wildcards: `<? extends T>` vs `<? super T>` vs `<?>`
- Why `List<String>` is not a subtype of `List<Object>` (invariance)
- Generic method vs generic class — when to use each

Self-check:
- [ ] What is type erasure and what are its consequences for reflection?
- [ ] Explain PECS with a real example
- [ ] Why can you not create `new T[]` in a generic method?
- [ ] What is a reifiable type?

#### Friday — Review Sprint

**Week 2 pass criteria:** Can write production-grade Java 17 using streams, generics, and concurrent collections. Can explain every tradeoff without hesitation.

---

### Week 3 — Concurrency: Threads, Locks, Executors

**Boss battle of the week:** Design a rate limiter using Java concurrency primitives only. No external libraries.

#### Monday — Threading Fundamentals and Visibility

Study targets:
- Thread states: NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING, TERMINATED
- `volatile` keyword: guarantees visibility, does NOT guarantee atomicity
- `synchronized`: mutual exclusion + visibility + happens-before relationship
- Java Memory Model: happens-before rules, memory barriers
- Race conditions: check-then-act, read-modify-write patterns

```java
// Classic race condition — know exactly why this breaks
public class Counter {
    private int count = 0;

    public void increment() {
        count++;  // NOT atomic: read, add 1, write = 3 operations
    }
}

// Fix 1: synchronized
public synchronized void increment() { count++; }

// Fix 2: AtomicInteger (preferred — no blocking)
private AtomicInteger count = new AtomicInteger(0);
public void increment() { count.incrementAndGet(); }
```

#### Tuesday — Locks, Semaphores, and Latches

Study targets:
- `ReentrantLock` vs `synchronized`: fairness, tryLock, lockInterruptibly, condition variables
- `ReadWriteLock`: multiple readers OR one writer — never both
- `StampedLock` (Java 8): optimistic reads — fastest when reads rarely conflict
- `Semaphore`: controlling access to a fixed number of resources
- `CountDownLatch`: one-time barrier, cannot be reset
- `CyclicBarrier`: reusable barrier for repeated phases
- `Phaser`: flexible — parties can register/deregister dynamically

Self-check:
- [ ] When would you choose ReentrantLock over synchronized?
- [ ] Explain the difference between CountDownLatch and CyclicBarrier
- [ ] Design a connection pool using Semaphore
- [ ] What is a spurious wakeup and how do you handle it?

#### Wednesday — ExecutorService and Thread Pools

Study targets:
- `Executors.newFixedThreadPool()` — when to use, when it causes OOM (unbounded queue)
- `Executors.newCachedThreadPool()` — unbounded threads, dangerous under load
- `ThreadPoolExecutor` constructor: core pool, max pool, keep-alive, queue, rejection policy
- Rejection policies: AbortPolicy, CallerRunsPolicy, DiscardPolicy, DiscardOldestPolicy
- Virtual threads (Java 21 preview): how they differ from platform threads

```java
// Production-grade ThreadPoolExecutor — know every parameter
ThreadPoolExecutor executor = new ThreadPoolExecutor(
    10,                              // corePoolSize: always alive
    50,                              // maximumPoolSize: burst capacity
    60L, TimeUnit.SECONDS,           // keepAliveTime: idle thread lifetime
    new ArrayBlockingQueue<>(1000),  // bounded queue — CRITICAL for backpressure
    new ThreadFactory() { ... },     // custom naming for debugging
    new ThreadPoolExecutor.CallerRunsPolicy()  // backpressure: slow the caller
);
```

Self-check:
- [ ] What happens when the queue is full and all threads are busy in ThreadPoolExecutor?
- [ ] Why is `Executors.newCachedThreadPool()` dangerous in a production API service?
- [ ] What is CallerRunsPolicy and when is it the right rejection policy?
- [ ] How do you properly shut down an ExecutorService?

#### Thursday — Deadlocks and Concurrent Data Structures

Study targets:
- Deadlock conditions: mutual exclusion, hold-and-wait, no preemption, circular wait
- Deadlock prevention: lock ordering, timeouts with tryLock
- Livelock vs deadlock vs starvation — the differences matter in interviews
- `AtomicInteger`, `AtomicLong`, `AtomicReference` — CAS under the hood
- `LongAdder` vs `AtomicLong` — why LongAdder wins under high contention

#### Friday — Concurrency Design Problems

Practice: Design these using Java concurrency primitives:
1. Thread-safe singleton (double-checked locking with volatile)
2. Producer-consumer with BlockingQueue
3. Rate limiter (token bucket using ScheduledExecutorService)
4. Parallel bulk processor with configurable thread pool

**Week 3 pass criteria:** Can implement any concurrency pattern from scratch. Can diagnose a deadlock from a thread dump. Can explain volatile vs synchronized in one sentence.

---

### Week 4 — CompletableFuture, Async Patterns, Performance

**Boss battle of the week:** Design an async API aggregation layer that calls 5 downstream services in parallel with timeout and fallback.

#### Monday-Tuesday — CompletableFuture Deep Dive

Study targets:
- `thenApply` vs `thenCompose` vs `thenCombine` — the functional pipeline
- `allOf` vs `anyOf` — parallel execution patterns
- Exception handling: `exceptionally`, `handle`, `whenComplete`
- Custom executor for async tasks — why you should NOT use the common ForkJoinPool for IO
- `CompletableFuture.supplyAsync()` without executor — the hidden danger

```java
// Production pattern: parallel service calls with timeout
CompletableFuture<UserProfile> userFuture = CompletableFuture
    .supplyAsync(() -> userService.getUser(userId), ioExecutor)
    .orTimeout(500, TimeUnit.MILLISECONDS)
    .exceptionally(ex -> UserProfile.defaultProfile(userId));

CompletableFuture<OrderHistory> orderFuture = CompletableFuture
    .supplyAsync(() -> orderService.getOrders(userId), ioExecutor)
    .orTimeout(500, TimeUnit.MILLISECONDS)
    .exceptionally(ex -> OrderHistory.empty());

CompletableFuture.allOf(userFuture, orderFuture).join();
// Result available — no blocking threads waiting
```

#### Wednesday-Thursday — Performance Profiling and Tuning

Study targets:
- JVM startup flags for production: heap sizing, GC tuning, thread stack size
- Identifying hot paths with async profilers (async-profiler, JFR)
- String concatenation in loops — why `StringBuilder` matters in tight loops
- Boxing/unboxing overhead in collections — when it matters
- Connection pool tuning: `spring.datasource.hikari.maximum-pool-size` and why the default is wrong

#### Friday — Phase 1 Review and Milestone Check

**Phase 1 Exit Milestone Assessment:**

Answer all of these aloud without notes (set a 2-minute timer per question):

- [ ] Explain the Java Memory Model and happens-before relationships
- [ ] Walk me through what happens during a G1GC minor collection
- [ ] I'm seeing OutOfMemoryError: Java heap space. What's your diagnosis process?
- [ ] Explain ConcurrentHashMap internals in Java 8
- [ ] What is the difference between volatile and synchronized?
- [ ] Design a connection pool using Semaphore (write the code)
- [ ] When would parallel streams make performance worse?

If you can answer all 7 with confidence: **Phase 1 PASSED. Begin Phase 2.**

If you stumble on more than 2: Take this weekend to fill gaps before moving on.

> **You are now ahead of ~60% of candidates who skip Java fundamentals and go straight to System Design.**

---

## Phase 2 — Backend Depth (Days 31-60)

**Goal:** Spring Boot mastery + database expertise + distributed systems fundamentals.

---

### Week 5 — Spring Boot Internals and Bean Lifecycle

**Boss battle of the week:** Explain exactly what happens between `SpringApplication.run()` and the first HTTP request being handled.

#### Monday — IoC Container and Dependency Injection

Study targets:
- BeanFactory vs ApplicationContext — the difference and when each is used
- Bean definition vs Bean instance — the metadata lifecycle
- `@Component`, `@Service`, `@Repository` — beyond stereotypes, what they actually configure
- Constructor injection vs field injection vs setter injection — and why constructor injection is correct
- Circular dependency — how Spring detects it and how to break it without `@Lazy` hacks

Self-check:
- [ ] What is the difference between BeanFactory and ApplicationContext?
- [ ] Why is field injection (`@Autowired` on a field) considered bad practice?
- [ ] How does Spring detect circular dependencies?
- [ ] What is the difference between `@Component` and `@Bean`?

#### Tuesday — Bean Lifecycle and Scopes

Study targets:
- Bean creation phases: instantiation → populate properties → BeanNameAware → BeanFactoryAware → ApplicationContextAware → @PostConstruct → InitializingBean → custom init
- Destruction phases: @PreDestroy → DisposableBean → custom destroy
- Bean scopes: singleton, prototype, request, session, application, websocket
- Why prototype beans in a singleton context are a trap — and how to solve it (ObjectFactory, ApplicationContext.getBean(), Lookup method)

#### Wednesday — Auto-Configuration and Conditionals

Study targets:
- How `@SpringBootApplication` = `@Configuration` + `@EnableAutoConfiguration` + `@ComponentScan`
- `spring.factories` (pre-Spring Boot 3) and `AutoConfiguration.imports` (Spring Boot 3+)
- `@ConditionalOnClass`, `@ConditionalOnProperty`, `@ConditionalOnBean` — the logic
- How to write a custom auto-configuration (asked at Atlassian and Thoughtworks)
- `spring.autoconfigure.exclude` for disabling unwanted auto-config

#### Thursday — AOP and Proxy Mechanisms

Study targets:
- AOP concepts: Aspect, Advice, Pointcut, JoinPoint, Weaving
- Spring AOP vs AspectJ: proxy-based vs compile-time/load-time weaving
- JDK dynamic proxy vs CGLIB proxy — when Spring uses each
- Why `@Transactional` on a private method silently does nothing (proxy limitation)
- Why calling a `@Transactional` method from within the same class bypasses the transaction (self-invocation problem)

```java
// Classic Spring AOP gotcha — asked at EVERY senior interview
@Service
public class OrderService {

    @Transactional  // This transaction IS applied — external call through proxy
    public void placeOrder(Order order) {
        validateOrder(order);    // THIS calls a @Transactional method
        saveOrder(order);
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void saveOrder(Order order) {
        // WARNING: This @Transactional is IGNORED because it's a self-invocation
        // The call bypasses the proxy — no new transaction is created
        orderRepository.save(order);
    }
}
```

Self-check:
- [ ] Explain why Spring uses CGLIB for classes not implementing interfaces
- [ ] What is the self-invocation problem and how do you solve it?
- [ ] When would you use AspectJ over Spring AOP?
- [ ] What are the 5 types of advice in AOP?

#### Friday — Spring Boot Actuator, Profiles, and Config

Study targets:
- Actuator endpoints: health, metrics, info, env, beans, mappings — what they expose
- Spring profiles: `@Profile`, `spring.profiles.active`, profile-specific `application-{profile}.yml`
- Externalized configuration precedence order (14 levels — know the top 5)
- `@ConfigurationProperties` vs `@Value` — when to use each

**Week 5 pass criteria:** Can explain the full bean lifecycle. Can explain the proxy mechanism and why @Transactional fails on self-invocation. Can trace auto-configuration for any starter.

---

### Week 6 — Spring Security, JWT, OAuth2

**Boss battle of the week:** Design a multi-tenant JWT authentication system with role-based access and token refresh.

#### Monday-Tuesday — Spring Security Filter Chain

Study targets:
- SecurityFilterChain: the ordered chain of filters, how request flows through
- `UsernamePasswordAuthenticationFilter` — only for form login
- `OncePerRequestFilter` — base for custom JWT filters
- SecurityContext and SecurityContextHolder — ThreadLocal storage
- Authentication object: principal, credentials, authorities
- `AuthenticationManager` → `AuthenticationProvider` → `UserDetailsService` flow

```java
// Production JWT filter pattern
@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain) throws ServletException, IOException {

        String token = extractToken(request);
        if (token != null && jwtService.isValid(token)) {
            UserDetails userDetails = loadUserFromToken(token);
            UsernamePasswordAuthenticationToken auth =
                new UsernamePasswordAuthenticationToken(userDetails, null, userDetails.getAuthorities());
            auth.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));
            SecurityContextHolder.getContext().setAuthentication(auth);
        }
        filterChain.doFilter(request, response);  // ALWAYS continue the chain
    }
}
```

#### Wednesday — JWT Internals and Security

Study targets:
- JWT structure: header.payload.signature — what is in each part
- Signing: HS256 (symmetric) vs RS256 (asymmetric) — when to use each in production
- Access token vs Refresh token strategy — why refresh tokens need rotation
- Token revocation at scale: blacklist in Redis, short expiry, or opaque tokens
- Why JWT claims should not contain sensitive data (base64 is not encryption)

#### Thursday-Friday — OAuth2 and Multi-Tenant Auth

Study targets:
- OAuth2 grant types: authorization code (with PKCE), client credentials, refresh token
- PKCE: why it replaced implicit flow for SPAs
- Multi-tenant JWT: embedding tenant ID in claims, validating tenant context per request
- `@PreAuthorize` and Spring Security SpEL expressions
- Method security vs URL security — when to use each

**Week 6 pass criteria:** Can implement JWT auth from scratch. Can explain token refresh strategy. Can design multi-tenant security.

---

### Week 7 — Hibernate, JPA, Connection Pooling

**Boss battle of the week:** Debug an N+1 query in a production system with 5 collections on an entity.

#### Monday — JPA and Hibernate Internals

Study targets:
- Persistence context: first-level cache, entity lifecycle (transient → managed → detached → removed)
- Dirty checking: how Hibernate tracks changes without explicit save
- `flush()` vs `commit()` — when Hibernate writes to the database
- Fetch strategies: EAGER vs LAZY — and why EAGER is almost always wrong
- `@OneToMany`, `@ManyToOne`, `@ManyToMany` — the SQL that gets generated for each

#### Tuesday — N+1 Problem Deep Dive

```java
// The N+1 killer — this generates 1 query for orders + N queries for items
List<Order> orders = orderRepository.findAll();
orders.forEach(order -> {
    System.out.println(order.getItems().size()); // triggers N lazy loads
});

// Fix 1: JOIN FETCH (for one collection)
@Query("SELECT o FROM Order o LEFT JOIN FETCH o.items WHERE o.status = :status")
List<Order> findByStatusWithItems(@Param("status") OrderStatus status);

// Fix 2: @EntityGraph (for multiple associations)
@EntityGraph(attributePaths = {"items", "customer", "payments"})
List<Order> findByStatus(OrderStatus status);

// Fix 3: Batch fetching — less joins, more IN queries
@OneToMany(fetch = FetchType.LAZY)
@BatchSize(size = 25)
private List<OrderItem> items;
```

Study targets:
- When JOIN FETCH causes a cartesian product (multiple bag fetching)
- Hibernate's "MultipleBagFetchException" — what it means and how to fix it
- `@BatchSize` annotation — how it works and when to use it
- Spring Data `@EntityGraph` — declarative eager loading

#### Wednesday — Transactions Deep Dive

Study targets:
- Propagation types: REQUIRED, REQUIRES_NEW, NESTED, SUPPORTS, NOT_SUPPORTED, NEVER, MANDATORY
- Isolation levels in Hibernate: how they map to database isolation
- Optimistic locking with `@Version` — how it prevents lost updates
- Pessimistic locking: `LockModeType.PESSIMISTIC_WRITE` — when you actually need it
- Transaction rollback rules: `@Transactional(rollbackFor = ...)` and the checked exception trap

#### Thursday — Connection Pooling with HikariCP

Study targets:
- HikariCP configuration: `maximum-pool-size`, `minimum-idle`, `connection-timeout`, `idle-timeout`, `max-lifetime`
- How to size the pool: Little's Law application — throughput / latency = pool size
- Connection leak detection: `leak-detection-threshold`
- What happens when all connections are in use — queue, timeout, exception
- HikariCP metrics with Micrometer — what to monitor in production

Self-check:
- [ ] If your service handles 1000 RPS with average DB response time of 50ms, what pool size do you need?
- [ ] What error do you get when the connection pool is exhausted?
- [ ] How do you detect a connection leak with HikariCP?
- [ ] What is the difference between `maximum-pool-size` and `minimum-idle`?

**Week 7 pass criteria:** Can identify and fix N+1 queries. Can explain transaction propagation with a concrete scenario. Can tune HikariCP for a given throughput target.

---

### Week 8 — Database Internals: Indexing, Isolation, Locks

**Boss battle of the week:** Explain a deadlock scenario in a payment system and how you'd prevent it.

#### Monday — Indexing Deep Dive

Study targets:
- B-Tree index structure — why range queries are fast, equality is fastest
- Composite index column ordering: `(a, b, c)` — when the query uses 1, 2, or 3 columns
- Covering index: index contains all required columns — no heap lookup needed
- Index selectivity — why low-cardinality columns (boolean, status) are often poor index choices
- `EXPLAIN ANALYZE` output: Seq Scan vs Index Scan vs Index Only Scan vs Bitmap Heap Scan

#### Tuesday — Isolation Levels and MVCC

Study targets:
- Read Uncommitted, Read Committed, Repeatable Read, Serializable
- Phenomena: dirty reads, non-repeatable reads, phantom reads — which level prevents which
- MVCC in PostgreSQL: how row versions work, how visibility is determined
- Why MySQL's Repeatable Read prevents phantom reads but PostgreSQL's does not (gap locks vs MVCC)
- Snapshot isolation vs Serializable Snapshot Isolation

#### Wednesday — Locks and Deadlocks

Study targets:
- Row-level locks: `SELECT FOR UPDATE`, `SELECT FOR SHARE`
- Table-level locks: when they happen, when they kill concurrent throughput
- Deadlock detection: PostgreSQL's deadlock detector, the `deadlock_timeout` setting
- Lock ordering: why consistent lock acquisition order prevents deadlocks
- Advisory locks in PostgreSQL: application-level locks that bypass row-level locking

```sql
-- Classic payment deadlock scenario
-- Transaction A:
BEGIN;
SELECT * FROM accounts WHERE id = 1 FOR UPDATE;   -- locks account 1
SELECT * FROM accounts WHERE id = 2 FOR UPDATE;   -- waits for lock on 2

-- Transaction B (concurrent):
BEGIN;
SELECT * FROM accounts WHERE id = 2 FOR UPDATE;   -- locks account 2
SELECT * FROM accounts WHERE id = 1 FOR UPDATE;   -- waits for lock on 1 → DEADLOCK

-- Prevention: always lock in consistent order
BEGIN;
SELECT * FROM accounts WHERE id IN (1, 2) ORDER BY id FOR UPDATE;
```

#### Thursday-Friday — Partitioning, Replication, and Query Tuning

Study targets:
- Range partitioning vs list partitioning vs hash partitioning — use cases
- Partition pruning: how the query planner uses partition constraints
- Logical replication vs physical (streaming) replication — differences
- Read replicas: routing reads, replication lag handling
- Slow query analysis: `pg_stat_statements`, `auto_explain`, query plan caching

**Phase 2 Exit Milestone Assessment:**
- [ ] Explain how G1GC + Spring Boot interact during startup (memory pressure)
- [ ] Walk through a JWT authentication request end-to-end through Spring Security
- [ ] Debug a hypothetical N+1 problem live — write the fix
- [ ] Design a schema for a multi-tenant SaaS — indexing strategy included
- [ ] Explain how MVCC prevents dirty reads in PostgreSQL

**If all 5: Phase 2 PASSED.**

> **You are now ahead of ~80% of candidates who cannot combine Spring internals with database knowledge fluidly.**

---

## Phase 3 — Interview Dominance (Days 61-90)

**Goal:** No gap in your knowledge. Smooth under pressure. Offer collection mode.

---

### Week 9 — Kafka and Redis Deep Dives

**Boss battle of the week:** Design an idempotent event consumer that processes payment events exactly once despite at-least-once delivery.

#### Monday-Tuesday — Kafka Internals

Study targets:
- Topic → Partition → Offset: the fundamental model
- Producer: batching, compression, `acks=all` vs `acks=1` — durability tradeoffs
- Consumer groups: partition assignment, rebalancing protocols (eager vs cooperative)
- `auto.offset.reset`: earliest vs latest — what to choose and why it matters at startup
- Exactly-once semantics: idempotent producer + transactional API
- Backpressure: what happens when consumers are slow, lag grows, and rebalancing triggers

```java
// Idempotent consumer pattern — production standard
@KafkaListener(topics = "payment-events", groupId = "payment-processor")
public void handlePaymentEvent(ConsumerRecord<String, PaymentEvent> record) {
    String idempotencyKey = record.key() + "-" + record.partition() + "-" + record.offset();

    if (processedEventRepository.existsByKey(idempotencyKey)) {
        log.info("Duplicate event ignored: {}", idempotencyKey);
        return;
    }

    // Process and mark as processed in same transaction
    transactionTemplate.execute(status -> {
        processPayment(record.value());
        processedEventRepository.save(new ProcessedEvent(idempotencyKey));
        return null;
    });
}
```

#### Wednesday-Thursday — Redis Deep Dive

Study targets:
- Data structures: String, List, Hash, Set, Sorted Set, Stream — use cases for each
- Eviction policies: LRU, LFU, allkeys-lru, volatile-lru — choosing for caching vs session
- Distributed lock with Redlock: the algorithm, the controversy, when to use it
- Redis Pub/Sub vs Streams: differences, delivery guarantees
- Cache-aside vs write-through vs write-behind — when each pattern is correct
- Thundering herd / cache stampede: prevention with probabilistic early expiration or mutex

#### Friday — Integration Patterns

Study targets:
- Outbox pattern: reliable event publishing with database transaction
- Transactional outbox + Kafka: how Debezium CDC works
- Cache invalidation strategies: TTL-based, event-driven, cache-busting

**Week 9 pass criteria:** Can design event-driven systems with Kafka. Can implement Redis-based distributed locks. Can explain exactly-once semantics.

---

### Week 10 — System Design Sprint

**Saturday System Designs (45 minutes each, strict timer):**

1. **Rate Limiter** — Token bucket, sliding window, distributed with Redis
2. **Ride Booking System** — Driver matching, geo-indexing, real-time tracking
3. **Chat System** — WebSocket connections, message persistence, presence
4. **Payment Processing System** — Idempotency, retry, webhook reliability
5. **URL Shortener** — Hash generation, collision handling, analytics

For each design, structure your answer:
1. Requirements clarification (2 min)
2. Capacity estimation (3 min)
3. High-level design (10 min)
4. Deep dive into 2 components (20 min)
5. Bottlenecks and scaling (5 min)
6. Trade-off discussion (5 min)

---

### Week 11 — Full Mock Interview Blitz

**Schedule 4 mock interviews this week:**

- Mock 1: Java internals + concurrency (90 min)
- Mock 2: System design — pick one from week 10 (60 min)
- Mock 3: Database + Spring + Hibernate (90 min)
- Mock 4: Full mixed round — coding + design + behavioral (120 min)

**Record yourself.** Watch it back. Identify:
- Filler words ("um", "like", "basically")
- Long pauses without narrating your thought process
- Answers that trail off without a clear conclusion
- Moments you looked unsure

---

### Week 12 — Revision Sprint and Final Polish

Daily structure:
- 30 minutes: Revision cheatsheets (one module per day)
- 60 minutes: System design practice or LLD
- 30 minutes: Behavioral answer rehearsal

**Pre-interview night protocol:**
1. Read the revision cheatsheet for the company's known focus areas
2. Review your project deep dives — know your metrics cold
3. Prepare 3 strong questions to ask the interviewer
4. Sleep by 10:30 PM

---

## Burnout Prevention Protocol

> [!WARNING]
> Burnout at Week 6-7 is the most common failure mode. The plan accounts for it. Do not override the recovery mechanisms.

### Early Warning Signs
- You're re-reading the same paragraph without absorbing it
- You're dreading opening the study material
- You feel physical tension when thinking about preparation
- You're sleeping poorly despite being tired

### Recovery Protocol

**Level 1 (feeling drained — 1-2 days):**
Replace deep study with:
- Read blog posts about production incidents at companies you're targeting
- Watch a conference talk on a topic you enjoy
- Review flashcards instead of new material (30 minutes max)

**Level 2 (genuine burnout — 3-5 days):**
- Take 2 full days off with zero study
- Restart with light revision on day 3
- Do not try to "make up" the missed days

**Level 3 (motivation collapse):**
- Read offers and salary bands for your target role — remind yourself of the prize
- Talk to a friend who earns what you're targeting
- Reframe: 2 hours today, compounded over 90 days, equals a salary you'd enjoy for decades

### "What to do when you're tired" (weekday evenings)

Do NOT skip entirely. Do a **maintenance session** instead:

- 20 minutes: Re-read your own summary bullets from the last 3 days
- 20 minutes: Solve 1 easy LeetCode problem (confidence, not challenge)
- 10 minutes: Read one page from a module you've already covered

A 50-minute maintenance session beats skipping. It keeps the streak alive. Streaks matter psychologically.

---

## Streak Tracking

Use `17-daily-tracker/` to log each day. The format is simple:

```
Day 14 — Week 2 — Thu
Topic: ConcurrentHashMap + CopyOnWriteArrayList
Time spent: 2h 15m
Key insight: ConcurrentHashMap uses CAS on the bucket head, not a segment lock. Explains why it's O(1) for concurrent gets.
DSA: Sliding window max — solved in 20 min
Confidence: 7/10
Streak: 14 days
```

**Never break the chain.**

---

## Expected Outcomes at Each 30-Day Checkpoint

### Day 30 Check
- You can confidently answer Java internals questions under 2 minutes each
- You no longer feel anxious about "what if they ask about GC"
- You have solved 30+ DSA problems with pattern recognition
- Estimated interview readiness: **5/10**

### Day 60 Check
- You can discuss Spring Boot internals, Hibernate N+1, and database isolation without hesitation
- You can design a basic system (URL shortener, notification system) in 45 minutes
- You've debugged hypothetical production issues in Java, Spring, and databases
- Estimated interview readiness: **7.5/10**

### Day 90 Check
- You are ready for any round at any target company
- You've done 4+ mock interviews and iterated on your weak points
- You can negotiate from a position of genuine confidence
- Estimated interview readiness: **9/10**
- Target: **First offer within 2 weeks of beginning interviews**

---

## Phase Progress Markers

When you complete each phase, write this in your tracker:

```
PHASE 1 COMPLETE — Day 30
I can now answer Java internals questions cold. Foundation is solid.
Starting Phase 2: Backend Depth.

PHASE 2 COMPLETE — Day 60
Spring Boot, databases, and distributed systems no longer intimidate me.
Starting Phase 3: Interview Dominance.

PHASE 3 COMPLETE — Day 90
Ready. Interviewing at [company list]. Expected offer within 3 weeks.
```

---

## Final Note

The engineers at Razorpay, PhonePe, and CRED who earn 30+ LPA are not unusually talented. They solved the problem you're solving right now — they prepared, they did the work, and they showed up ready.

90 days from today, you can be in a salary negotiation call. Not a job posting. An actual call. With a number on the table.

The only question is whether you'll put in the hours.

**Start today. The plan is ready. Are you?**

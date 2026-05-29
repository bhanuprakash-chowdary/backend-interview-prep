# Hibernate & JPA — Deep Dive

> [!WARNING]
> JPA/Hibernate is **the most commonly failed topic** in Java backend senior interviews. Every company asks about N+1. Most candidates who claim 4+ years of JPA experience cannot explain dirty checking, flush modes, or the difference between `merge()` and `persist()`. This module fixes that.

---

## 1. JPA vs Hibernate

| Aspect | JPA | Hibernate |
|--------|-----|-----------|
| What it is | Specification (JSR-338) | Implementation |
| Package | `jakarta.persistence.*` | `org.hibernate.*` |
| Entity annotation | `@Entity` (JPA) | `@Entity` (JPA — Hibernate implements it) |
| Session | `EntityManager` | `Session` (extends `EntityManager`) |
| Query language | JPQL | HQL (superset of JPQL) |
| Portability | Portable across EclipseLink, OpenJPA | Hibernate-specific APIs |

**Production reality:** You code to the JPA API (`EntityManager`, `@Entity`, `@Query`). Hibernate is the engine under the hood. Occasionally you need Hibernate-specific features (filters, batch size, native queries with Hibernate types) — then you cast to `Session`.

```java
// Getting Hibernate Session from EntityManager when needed
Session session = entityManager.unwrap(Session.class);
session.setFetchMode("items", FetchMode.JOIN); // Hibernate-specific
```

---

## 2. EntityManager and PersistenceContext

### Entity States

```
new Order()                                          entityManager.remove(order)
     │                                                        │
     ▼                                                        ▼
[TRANSIENT]                                            [REMOVED]
     │                                                        │
     │ entityManager.persist(order)                          │ flush()
     │                                                        ▼
     ▼                                                    DELETE sent to DB
[PERSISTENT] ◄──── entityManager.merge(detached) ────[DETACHED]
     │                                                        ▲
     │ tx commit / flush                                      │
     ▼                                                        │
SQL sent to DB                                         tx end / entityManager.detach()
                                                       EntityManager.close()
```

| State | In PersistenceContext? | Has DB identity? | Tracked by Hibernate? |
|-------|----------------------|-----------------|----------------------|
| Transient | No | No | No |
| Persistent | Yes | Yes (after persist+flush) | Yes — dirty checked |
| Detached | No | Yes | No |
| Removed | Yes (until flush) | Yes | Yes — deletion tracked |

### merge() vs persist() vs save()

```java
// persist() — transitions Transient → Persistent
// Throws EntityExistsException if entity with same ID already in PC
// Works only for NEW entities
Order newOrder = new Order(); // transient — no ID
entityManager.persist(newOrder); // now persistent — ID assigned

// merge() — transitions Detached → Persistent (or Transient → Persistent)
// Returns the MANAGED instance (the argument is NOT managed after merge)
// Safe to call on both new and existing entities
Order detachedOrder = getOrderFromCache(); // detached — has ID, not tracked
Order managedOrder = entityManager.merge(detachedOrder); // returns managed copy
// Use managedOrder from here — detachedOrder is still detached

// The merge() trap:
entityManager.merge(detachedOrder); // returned value ignored!
detachedOrder.setStatus(NEW_STATUS); // change on detached — NOT tracked — LOST
// Correct:
Order managed = entityManager.merge(detachedOrder);
managed.setStatus(NEW_STATUS); // tracked — will be flushed

// Hibernate's save() — legacy, avoid in new code
// Returns the generated ID (unlike persist which returns void)
// Immediately issues INSERT if outside transaction
Long id = session.save(entity); // use persist() in JPA contexts instead
```

---

## 3. Hibernate Session Internals

### Dirty Checking — How It Works

When an entity enters the Persistent state, Hibernate takes a **snapshot** of its field values. At flush time, it compares the current state to the snapshot:

```
Entity enters Persistent state
         │
         ▼
Hibernate takes snapshot: { id=1, name="iPhone", price=999, status=ACTIVE }
         │
         │  ... application modifies entity ...
         ▼
order.setPrice(1099); // you change price in memory
         │
         │ flush() called (or tx commit)
         ▼
Hibernate compares: current { price=1099 } vs snapshot { price=999 }
         │
         ▼
Difference detected → generates UPDATE order SET price=1099 WHERE id=1
```

```java
// This automatically generates an UPDATE — no explicit save() needed
@Transactional
public void updateOrderPrice(Long orderId, BigDecimal newPrice) {
    Order order = orderRepository.findById(orderId).orElseThrow(); // persistent
    order.setPrice(newPrice); // just set it — dirty checking handles the rest
    // NO save() call needed — flush at tx commit detects the change
}
```

> [!WARNING]
> Dirty checking compares ALL fields via snapshot. For entities with large fields (blobs, long strings), this snapshot comparison is expensive. Use `@DynamicUpdate` (Hibernate-specific) to generate UPDATE statements with only changed columns.

### Flush Modes

| Mode | When SQL is Sent |
|------|-----------------|
| `AUTO` (default) | Before query execution (to ensure query sees latest state) + at tx commit |
| `COMMIT` | Only at transaction commit |
| `ALWAYS` | Before every query (even if entity unchanged) — very expensive |
| `MANUAL` | Only when you call `flush()` explicitly |

```java
// Understanding AUTO flush — SQL sent before JPQL query
@Transactional
public void demonstrateAutoFlush() {
    Order order = entityManager.find(Order.class, 1L); // loaded — persistent
    order.setStatus(OrderStatus.CANCELLED); // dirty — no SQL yet

    // AUTO flush: before this JPQL query, Hibernate flushes the UPDATE for order
    // so the query below sees the updated status
    List<Order> cancelledOrders = entityManager
        .createQuery("SELECT o FROM Order o WHERE o.status = :status", Order.class)
        .setParameter("status", OrderStatus.CANCELLED)
        .getResultList(); // UPDATE sent here (auto flush), then SELECT runs
}
```

---

## 4. Associations and Fetch Strategies

### FetchType Defaults

| Association | Default FetchType | Recommended |
|-------------|------------------|-------------|
| `@OneToMany` | LAZY | LAZY |
| `@ManyToMany` | LAZY | LAZY |
| `@ManyToOne` | EAGER | **Change to LAZY** |
| `@OneToOne` | EAGER | **Change to LAZY** |

```java
// ALWAYS declare LAZY explicitly on @ManyToOne
@Entity
public class OrderItem {
    @ManyToOne(fetch = FetchType.LAZY) // ALWAYS explicit
    @JoinColumn(name = "order_id")
    private Order order;
}

@Entity
public class Order {
    @OneToMany(mappedBy = "order", fetch = FetchType.LAZY, cascade = CascadeType.ALL)
    private List<OrderItem> items = new ArrayList<>();
}
```

### LazyInitializationException — The Most Common Hibernate Bug

```java
// BROKEN — entity detaches after transaction ends
public Order getOrderWithItems(Long orderId) {
    Order order = orderRepository.findById(orderId).orElseThrow();
    return order; // returned — entity is now detached
}

// In controller or somewhere outside transaction:
Order order = orderService.getOrderWithItems(1L);
order.getItems().size(); // ← LazyInitializationException!
// items is a lazy proxy — accessing it requires an open session — but transaction ended
```

**Solutions:**

```java
// SOLUTION 1: Fetch join in query (best for most cases)
@Query("SELECT o FROM Order o JOIN FETCH o.items WHERE o.id = :id")
Optional<Order> findByIdWithItems(@Param("id") Long id);

// SOLUTION 2: @EntityGraph
@EntityGraph(attributePaths = {"items", "items.product"})
Optional<Order> findById(Long id); // Spring Data overloads findById with EntityGraph

// SOLUTION 3: DTO projection — don't return entity at all
@Query("SELECT new com.example.dto.OrderDto(o.id, o.status, i.productId, i.quantity) " +
       "FROM Order o JOIN o.items i WHERE o.id = :id")
List<OrderDto> findOrderDtoById(@Param("id") Long id);

// BAD SOLUTION: Open Session In View (OSIV)
# application.properties
# spring.jpa.open-in-view=true  ← ENABLED BY DEFAULT IN SPRING BOOT!
# Opens session for entire HTTP request duration
# Allows lazy loading in view/controller layer
# TERRIBLE for production: holds DB connection for entire request lifecycle
```

> [!WARNING]
> Spring Boot enables Open Session In View (OSIV) by default. It seems convenient but is a production antipattern: it holds the database connection open for the entire HTTP request lifecycle, including time spent in controllers and view rendering. Disable it and fix lazy loading properly. Set `spring.jpa.open-in-view=false` in production.

---

## 5. N+1 Problem — THE Most Asked JPA Question

### What It Is

```java
// Entity structure
@Entity class Order {
    @OneToMany(mappedBy = "order", fetch = FetchType.LAZY)
    List<OrderItem> items;
}

// THE N+1 BUG
List<Order> orders = orderRepository.findAll(); // 1 query: SELECT * FROM orders
for (Order order : orders) {
    System.out.println(order.getItems().size()); // 1 query PER ORDER
    // 100 orders → 100 additional queries = 101 total queries
}
```

This is the N+1 problem: 1 query to get parent records + N queries to get children for each parent.

### How to Detect

```yaml
# Enable Hibernate SQL logging
logging:
  level:
    org.hibernate.SQL: DEBUG
    org.hibernate.type.descriptor.sql.BasicBinder: TRACE

# Or use p6spy for more readable output
# Or use Hibernate Statistics:
spring:
  jpa:
    properties:
      hibernate:
        generate_statistics: true
        session.events.log.LOG_QUERIES_SLOWER_THAN_MS: 100
```

### Solutions

```java
// SOLUTION 1: JOIN FETCH in JPQL
@Query("SELECT DISTINCT o FROM Order o JOIN FETCH o.items WHERE o.merchantId = :merchantId")
List<Order> findByMerchantWithItems(@Param("merchantId") String merchantId);
// DISTINCT required — JOIN FETCH can produce duplicate Order rows

// SOLUTION 2: @EntityGraph — declarative, good for Spring Data repositories
public interface OrderRepository extends JpaRepository<Order, Long> {

    @EntityGraph(attributePaths = {"items"})
    List<Order> findByMerchantId(String merchantId);

    @EntityGraph(attributePaths = {"items", "items.product", "customer"})
    Optional<Order> findWithFullDetailsById(Long id);
}

// SOLUTION 3: Named Entity Graph — defined on entity
@Entity
@NamedEntityGraph(
    name = "Order.withItems",
    attributeNodes = {
        @NamedAttributeNode(value = "items", subgraph = "items.product"),
    },
    subgraphs = {
        @NamedSubgraph(name = "items.product",
            attributeNodes = {@NamedAttributeNode("product")})
    }
)
public class Order { ... }

// Used in repository:
@EntityGraph(value = "Order.withItems")
Optional<Order> findById(Long id);

// SOLUTION 4: Hibernate batch fetching (for collections, not joins)
// Better when you can't eagerly load (too much data)
@OneToMany(mappedBy = "order", fetch = FetchType.LAZY)
@BatchSize(size = 30) // loads items for up to 30 orders in a single IN query
private List<OrderItem> items;
// Instead of N queries: SELECT * FROM order_items WHERE order_id IN (1,2,...,30)

// SOLUTION 5: DTO projection (best for read-only queries)
@Query("""
    SELECT new com.example.dto.OrderSummaryDto(
        o.id, o.status, COUNT(i.id), SUM(i.price)
    )
    FROM Order o LEFT JOIN o.items i
    WHERE o.merchantId = :merchantId
    GROUP BY o.id, o.status
    """)
List<OrderSummaryDto> findOrderSummariesByMerchant(@Param("merchantId") String merchantId);
```

**Before and After comparison:**
```
BEFORE (N+1):
Query 1:  SELECT * FROM orders WHERE merchant_id = 'M1'  → 50 rows
Query 2:  SELECT * FROM order_items WHERE order_id = 1
Query 3:  SELECT * FROM order_items WHERE order_id = 2
...
Query 51: SELECT * FROM order_items WHERE order_id = 50
Total: 51 queries

AFTER (JOIN FETCH):
Query 1:  SELECT DISTINCT o.*, i.* FROM orders o
          JOIN order_items i ON i.order_id = o.id
          WHERE o.merchant_id = 'M1'
Total: 1 query
```

---

## 6. @EntityGraph — In Depth

```java
// Dynamic EntityGraph — constructed at runtime
public List<Order> findOrdersWithConditionalFetch(boolean includeItems) {
    EntityGraph<Order> graph = entityManager.createEntityGraph(Order.class);
    graph.addAttributeNodes("customer"); // always include customer

    if (includeItems) {
        Subgraph<OrderItem> itemsGraph = graph.addSubgraph("items");
        itemsGraph.addAttributeNodes("product"); // include product within items
    }

    return entityManager.createQuery("SELECT o FROM Order o", Order.class)
        .setHint(SpecHints.HINT_SPEC_FETCH_GRAPH, graph)
        .getResultList();
}
```

**EntityGraph hints:**

| Hint | Behavior |
|------|---------|
| `javax.persistence.fetchgraph` | Only specified attributes are EAGER; all others LAZY |
| `javax.persistence.loadgraph` | Specified attributes EAGER; others use their default fetch type |

---

## 7. Second-Level Cache (L2 Cache)

```
First-Level Cache (L1):      EntityManager / Session scope — automatic, per-transaction
Second-Level Cache (L2):     EntityManagerFactory scope — shared across sessions, opt-in
Query Cache:                 Caches query results (entity IDs) — use with L2

L1: "Within this transaction, I already loaded Order #1 — don't query DB again"
L2: "Order #1 was loaded recently by ANY session — serve from memory"
```

```java
// Configure L2 cache with EhCache
@Entity
@Cache(usage = CacheConcurrencyStrategy.READ_WRITE)  // Hibernate cache annotation
public class Product {
    // Products change infrequently — good L2 cache candidate
}

@Entity
@Cache(usage = CacheConcurrencyStrategy.READ_ONLY)
public class Country { // reference data — never changes
}
```

```yaml
spring:
  jpa:
    properties:
      hibernate:
        cache:
          use_second_level_cache: true
          use_query_cache: true
          region.factory_class: org.hibernate.cache.jcache.JCacheRegionFactory
          javax.cache.provider: org.ehcache.jsr107.EhcacheCachingProvider
```

### When L2 Cache Hurts

| Scenario | Problem |
|----------|---------|
| Multiple application instances | Instance A updates entity. Instance B serves stale L2 cache. |
| Frequent updates | Cache eviction overhead outweighs benefit |
| High-write entities (orders, payments) | Not worth caching — invalidated too often |

> [!WARNING]
> L2 cache in a clustered environment requires a distributed cache (Redis, Hazelcast, Infinispan) or cache invalidation protocol. Without it, each JVM has its own L2 cache — they diverge immediately. Most payment/financial systems disable L2 cache entirely for entities that must be strongly consistent.

---

## 8. Query Optimization

### JPQL vs Criteria API vs Native SQL

| Approach | Type Safety | Readable | Dynamic Queries | Performance |
|----------|------------|---------|----------------|-------------|
| JPQL (`@Query`) | No (string) | High | Difficult | Same as Criteria |
| Criteria API | Yes (compile-time) | Low | Excellent | Same as JPQL |
| Native SQL | No | Medium | Medium | Full SQL features |
| Spring Data methods | Yes | High | Moderate | Generated JPQL |

```java
// JPQL — for static queries
@Query("""
    SELECT o FROM Order o
    JOIN FETCH o.customer
    WHERE o.status = :status
      AND o.createdAt BETWEEN :from AND :to
    ORDER BY o.createdAt DESC
    """)
Page<Order> findByStatusAndDateRange(
    @Param("status") OrderStatus status,
    @Param("from") Instant from,
    @Param("to") Instant to,
    Pageable pageable
);

// Criteria API — for dynamic queries
public List<Order> findOrdersDynamic(OrderSearchRequest req) {
    CriteriaBuilder cb = entityManager.getCriteriaBuilder();
    CriteriaQuery<Order> query = cb.createQuery(Order.class);
    Root<Order> order = query.from(Order.class);

    List<Predicate> predicates = new ArrayList<>();

    if (req.getMerchantId() != null) {
        predicates.add(cb.equal(order.get("merchantId"), req.getMerchantId()));
    }
    if (req.getStatus() != null) {
        predicates.add(cb.equal(order.get("status"), req.getStatus()));
    }
    if (req.getFromDate() != null) {
        predicates.add(cb.greaterThanOrEqualTo(order.get("createdAt"), req.getFromDate()));
    }

    query.where(cb.and(predicates.toArray(new Predicate[0])));
    return entityManager.createQuery(query).getResultList();
}
```

### DTO Projections for Performance

```java
// Entity projection — loads ALL columns, creates full entity + L1 cache overhead
List<Order> orders = orderRepo.findByMerchantId(merchantId); // heavyweight

// Interface projection — Spring Data generates SELECT only needed columns
public interface OrderSummary {
    Long getId();
    String getStatus();
    BigDecimal getTotalAmount();
    // Hibernate only fetches these 3 columns
}
List<OrderSummary> summaries = orderRepo.findOrderSummariesByMerchantId(merchantId);

// Class-based DTO projection — most explicit and testable
public record OrderDto(Long id, String status, BigDecimal totalAmount) {}

@Query("SELECT new com.example.dto.OrderDto(o.id, o.status, o.totalAmount) " +
       "FROM Order o WHERE o.merchantId = :merchantId")
List<OrderDto> findOrderDtosByMerchantId(@Param("merchantId") String merchantId);
```

**Performance comparison:** DTO projection can be 40-70% faster than entity projection for large result sets because:
- Fewer columns transferred from DB
- No dirty checking overhead (DTOs are not managed)
- No L1 cache population

---

## 9. Optimistic vs Pessimistic Locking

### Optimistic Locking with @Version

```java
@Entity
public class Wallet {
    @Id
    private Long id;

    private BigDecimal balance;

    @Version  // Hibernate manages this automatically
    private Long version;
}

// Scenario: two threads read the same wallet and try to debit
// Thread 1: reads wallet (version=5, balance=1000)
// Thread 2: reads wallet (version=5, balance=1000)
// Thread 1: debits 100 → UPDATE wallet SET balance=900, version=6 WHERE id=1 AND version=5 → SUCCESS (1 row updated)
// Thread 2: tries to debit 200 → UPDATE wallet SET balance=800, version=6 WHERE id=1 AND version=5 → FAILS (0 rows updated)
//           → Hibernate throws OptimisticLockException → Spring converts to ObjectOptimisticLockingFailureException
```

### Handling OptimisticLockingFailure in Payment Flow

```java
@Service
public class WalletService {

    @Retryable(
        retryFor = ObjectOptimisticLockingFailureException.class,
        maxAttempts = 3,
        backoff = @Backoff(delay = 50, multiplier = 2)
    )
    @Transactional
    public void debitWallet(Long walletId, BigDecimal amount) {
        Wallet wallet = walletRepository.findById(walletId)
            .orElseThrow(() -> new WalletNotFoundException(walletId));

        if (wallet.getBalance().compareTo(amount) < 0) {
            throw new InsufficientFundsException(walletId, amount);
        }

        wallet.setBalance(wallet.getBalance().subtract(amount));
        // version is auto-incremented on UPDATE
        // if concurrent modification detected → ObjectOptimisticLockingFailureException
        // @Retryable catches it, reloads fresh version, retries
    }

    @Recover
    public void recoverFromOptimisticLock(ObjectOptimisticLockingFailureException e,
                                           Long walletId, BigDecimal amount) {
        log.error("Wallet {} debit failed after retries for amount {}", walletId, amount);
        throw new WalletConcurrentUpdateException(walletId);
    }
}
```

### Pessimistic Locking

```java
// PESSIMISTIC_WRITE — SELECT FOR UPDATE — exclusive lock
// Other transactions cannot read OR write until this transaction releases the lock
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("SELECT w FROM Wallet w WHERE w.id = :id")
Optional<Wallet> findByIdForUpdate(@Param("id") Long id);

// Usage — guaranteed serial execution, no retry needed
@Transactional
public void debitWalletPessimistic(Long walletId, BigDecimal amount) {
    Wallet wallet = walletRepository.findByIdForUpdate(walletId)
        .orElseThrow(); // holds exclusive lock until this transaction completes
    wallet.setBalance(wallet.getBalance().subtract(amount));
    // lock released on commit/rollback
}

// PESSIMISTIC_READ — SELECT FOR SHARE — shared read lock
// Multiple transactions can hold read lock simultaneously
// Prevents other transactions from acquiring WRITE lock (no dirty reads)
```

| Lock Type | SQL | Allows Concurrent Reads | Allows Concurrent Writes |
|-----------|-----|------------------------|------------------------|
| None | Plain SELECT | Yes | Yes |
| `PESSIMISTIC_READ` | SELECT FOR SHARE | Yes | No |
| `PESSIMISTIC_WRITE` | SELECT FOR UPDATE | No | No |
| `OPTIMISTIC` | No DB lock — @Version check on UPDATE | Yes | Yes (detected on write) |

**Battle-tested interview insight:** At Razorpay/PhonePe scale, pessimistic locking on payment tables causes severe throughput degradation — every debit serializes. Optimistic locking with retry is the production standard. Pessimistic locking is used only for very short, high-contention critical sections where retry cost is unacceptable.

---

## 10. Bulk Operations

```java
// JPQL bulk update — bypasses dirty checking and L1 cache
// Much faster for batch operations
@Modifying
@Query("UPDATE Order o SET o.status = :newStatus WHERE o.createdAt < :cutoffDate AND o.status = :oldStatus")
int bulkExpireOrders(
    @Param("newStatus") OrderStatus newStatus,
    @Param("oldStatus") OrderStatus oldStatus,
    @Param("cutoffDate") Instant cutoffDate
);

// CRITICAL: @Modifying clears the L1 cache by default
// If you loaded entities before running bulk update, they're now stale
// Use @Modifying(clearAutomatically = true) — default is true in Spring Data

// JPQL bulk delete
@Modifying
@Query("DELETE FROM OrderItem oi WHERE oi.order.id = :orderId")
void deleteItemsByOrderId(@Param("orderId") Long orderId);

// Native SQL for complex bulk operations or DB-specific features
@Modifying
@Query(value = """
    INSERT INTO order_archive (id, merchant_id, status, amount, created_at)
    SELECT id, merchant_id, status, amount, created_at
    FROM orders
    WHERE created_at < :cutoffDate AND status = 'COMPLETED'
    """, nativeQuery = true)
int archiveCompletedOrders(@Param("cutoffDate") Instant cutoffDate);
```

> [!WARNING]
> JPQL/HQL bulk operations bypass Hibernate's lifecycle callbacks (`@PreUpdate`, `@PreDelete`) and do NOT update the L1 cache. If you run a bulk update and then access the same entities from the L1 cache, you see stale data. Always use `@Modifying(clearAutomatically = true)` (the default) or manually evict entities from the L1 cache with `entityManager.clear()`.

---

## 11. HikariCP Integration (Brief — Full in Next File)

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 10
      minimum-idle: 5
      connection-timeout: 30000
      idle-timeout: 600000
      max-lifetime: 1800000
      leak-detection-threshold: 60000  # warn about connections held > 60s
```

HikariCP is the default connection pool since Spring Boot 2. For `@Transactional` methods, HikariCP provides a connection at transaction start and returns it to the pool on commit/rollback.

---

## 12. Common Hibernate Anti-Patterns

| Anti-Pattern | Problem | Fix |
|-------------|---------|-----|
| Open Session In View | DB connection held for entire HTTP request | Disable OSIV, use fetch joins or DTOs |
| Load entity to update one field | Full entity loaded + dirty check all fields | `@Modifying` JPQL update or `@DynamicUpdate` |
| Bidirectional association not maintained | Only one side updated → inconsistent state | Always update both sides |
| `cascade = CascadeType.ALL` carelessly | Deleting parent deletes all children unintentionally | Be explicit about which cascades you need |
| Ignoring batch insert | 10000 individual INSERTs instead of batch | `spring.jpa.properties.hibernate.jdbc.batch_size=50` |
| N+1 in production | Hundreds of queries per request | Always check query count in tests |
| L2 cache in clustered env | Stale data across instances | Use distributed cache or disable |
| `@Transactional` on `findAll()` loading thousands of entities | Memory pressure, full table scans | Use pagination, projections |

```java
// Anti-pattern: Load full entity to change one field
@Transactional
public void markOrderShipped(Long orderId) {
    Order order = orderRepository.findById(orderId).orElseThrow(); // loads ALL fields
    order.setStatus(OrderStatus.SHIPPED); // dirty checking sends UPDATE for ALL fields
    // UPDATE orders SET status=?, customer_id=?, amount=?, ..., ALL_COLUMNS WHERE id=?
}

// Better: targeted JPQL update
@Modifying
@Query("UPDATE Order o SET o.status = :status WHERE o.id = :id")
void updateStatus(@Param("id") Long id, @Param("status") OrderStatus status);

// Or with @DynamicUpdate (Hibernate-specific)
@Entity
@DynamicUpdate  // generates UPDATE with only changed columns
public class Order { ... }
// UPDATE orders SET status=? WHERE id=?  ← only the changed column
```

---

## 13. Real Interview Questions

<details>
<summary><strong>Q1: Explain dirty checking in Hibernate. How does it work internally?</strong></summary>

When an entity enters the Persistent state (either via `find()`, `persist()`, or a JPQL query result), Hibernate takes a **snapshot** of the entity's current field values and stores it alongside the entity in the first-level cache (Session).

At flush time, Hibernate iterates over all persistent entities and uses a `TypedValue[]` array comparison to diff the current state against the snapshot. If any field differs, Hibernate schedules an UPDATE SQL statement.

This happens automatically at:
- Transaction commit (always flushes)
- Before JPQL query execution (FlushMode.AUTO — to ensure queries see latest state)
- Explicit `entityManager.flush()` call

Implications:
- You never need to call `save()` on persistent entities — changes are detected automatically
- Loading entities with many fields and large blobs is expensive for dirty checking
- `@DynamicUpdate` generates UPDATE statements containing only changed columns (requires Hibernate type system to track changes per column)
- `FlushMode.MANUAL` disables automatic flushing — dangerous if you forget to flush

</details>

<details>
<summary><strong>Q2: What is the N+1 problem? How do you detect it and fix it?</strong></summary>

The N+1 problem occurs when loading a collection of parent entities and then accessing a lazy-loaded child collection on each. This generates 1 query for the parents and N queries for children (one per parent).

**Detection:**
1. Enable `logging.level.org.hibernate.SQL=DEBUG` — count the number of SELECT statements
2. Use Hibernate statistics: `hibernate.generate_statistics=true`
3. Use p6spy or datasource-proxy to log all queries with calling stack trace
4. In tests: use `assertSelectCount(n)` from Hibernate statistics

**Fixes in priority order:**
1. **JOIN FETCH** in JPQL — `SELECT o FROM Order o JOIN FETCH o.items WHERE o.merchantId = :id` — single query with JOIN
2. **@EntityGraph** — `@EntityGraph(attributePaths = {"items"})` on Spring Data method — generates JOIN FETCH automatically
3. **`@BatchSize`** — on the collection annotation — loads children in batches of N using `IN` clause instead of individual queries
4. **DTO projection** — don't load entities at all, use aggregation query directly

N+1 should be caught in code review or testing. A service that fires 200+ queries per request will not survive production load.

</details>

<details>
<summary><strong>Q3: What is the difference between merge() and persist() in JPA?</strong></summary>

`persist()`:
- Transitions a **Transient** entity to Persistent
- The entity must NOT already have an identifier (or the ID must not exist in DB)
- Throws `EntityExistsException` if an entity with the same ID is already in the persistence context
- The passed entity object IS the managed entity going forward

`merge()`:
- Works on **Detached** entities (entities with IDs that were previously managed)
- Also works on Transient entities (acts like persist in that case)
- Spring Data's `save()` method calls `merge()` if the entity has an ID, `persist()` if it doesn't
- Returns a **NEW** managed instance — the argument remains detached
- The common bug: calling `merge()` and ignoring the return value, then modifying the original detached object

Critical implication: always use the return value of `merge()`:
```java
Order managed = entityManager.merge(detachedOrder); // use 'managed', not 'detachedOrder'
```

Spring Data's `save()` abstracts this: it calls `merge()` for existing entities and `persist()` for new ones (detected by `@Version` being null or ID being null). The `CrudRepository.save()` always returns the managed entity.

</details>

<details>
<summary><strong>Q4: What is LazyInitializationException and how do you fix it properly?</strong></summary>

`LazyInitializationException` occurs when you access a lazy-loaded association after the Hibernate Session (or EntityManager transaction) has been closed. The entity is in the Detached state — accessing `items` on an order triggers Hibernate to try loading them, but there's no open session.

**Root cause:** loading entities in a transaction and then accessing lazy collections outside the transaction (in the controller, in a DTO converter, in a test).

**Wrong fix:** Enable Open Session In View (`spring.jpa.open-in-view=true`). This keeps the session open for the entire HTTP request, masking the real problem. It holds a database connection for the entire request duration, which is catastrophic for throughput.

**Correct fixes:**
1. Fetch all needed data within the transaction using JOIN FETCH or @EntityGraph
2. Convert entity to DTO inside the service/repository layer (inside the transaction)
3. Use DTO projections in the query itself — avoid loading entities for read-only operations

**Detection:** Set `spring.jpa.open-in-view=false` in development. All `LazyInitializationException`s will surface in tests/development rather than hiding in production.

</details>

<details>
<summary><strong>Q5: When would you use pessimistic vs optimistic locking?</strong></summary>

**Optimistic locking (`@Version`)** — preferred for most scenarios:
- No database lock is acquired during the transaction
- At UPDATE time, the WHERE clause includes the version number
- If another transaction has already updated (version changed), 0 rows are updated → exception
- Retry with fresh data
- Works well when: conflicts are infrequent, high read-to-write ratio, distributed/microservice systems
- Cost: retry overhead when conflicts occur

**Pessimistic locking (`SELECT FOR UPDATE`)** — for high-contention scenarios:
- Acquires an exclusive lock immediately on read
- All other transactions trying to read-for-update on same row must wait
- Guarantees serial execution for a specific row
- Works well when: conflicts are frequent and expected, retry cost is high, very short transactions
- Cost: reduced throughput, potential deadlocks, lock timeout issues

**Production decision framework:**
- Wallet balance deduction: optimistic + retry (low conflict rate, retry cheap)
- Inventory reservation for flash sale (many users, single item): pessimistic (guaranteed conflict)
- User profile update: optimistic (rare concurrent updates)
- Seat reservation in booking system: pessimistic for short window, then release

At Razorpay/PhonePe scale: optimistic locking is the default. Pessimistic locking is used sparingly for specific rows that guarantee high contention.

</details>

<details>
<summary><strong>Q6: What happens when you use CascadeType.ALL? What are the risks?</strong></summary>

`CascadeType.ALL` propagates all lifecycle operations from parent to child:
- `PERSIST` — persisting parent persists children
- `MERGE` — merging parent merges children
- `REMOVE` — deleting parent deletes all children
- `REFRESH` — refreshing parent refreshes children
- `DETACH` — detaching parent detaches children

**Risks of careless use:**

1. **Accidental deletion:** `orderRepository.delete(order)` cascades to ALL order items. If the parent entity is deleted by mistake, all children are gone.

2. **Shared references with MERGE:** If two entities share a reference to the same child entity, merging both parents with CascadeType.MERGE can cause conflicts or unexpected updates.

3. **Orphan removal + ALL:** Combined with `orphanRemoval = true`, removing an entity from the collection triggers DELETE. This is often intended but dangerous if collections are modified carelessly.

**Best practice:** Be explicit about which cascades you actually need:
```java
@OneToMany(mappedBy = "order", cascade = {CascadeType.PERSIST, CascadeType.MERGE})
// NOT CascadeType.ALL — don't cascade REMOVE unless you truly want it
```

Use `cascade = CascadeType.ALL, orphanRemoval = true` only for true parent-child relationships where children have no meaning without the parent (e.g., OrderItems for an Order).

</details>

<details>
<summary><strong>Q7: Explain the first-level cache and second-level cache. When does each help?</strong></summary>

**First-level cache (L1):** Built into every Hibernate Session/EntityManager. Automatic — you cannot disable it. Scope: single transaction/session.

When it helps: loading the same entity twice in one transaction returns the cached instance, not a DB query. Dirty checking uses it to track changes. Acts as an identity map — ensures each entity ID maps to exactly one Java object in a session.

When it's a problem: bulk loading thousands of entities (e.g., batch job) fills the L1 cache → `OutOfMemoryError`. Fix with periodic `entityManager.clear()` in batch jobs.

**Second-level cache (L2):** Shared across sessions, optional, must be explicitly enabled. Scope: EntityManagerFactory (JVM-wide, or distributed with Redis/Hazelcast).

When it helps: reference data that's read frequently and changes rarely (product catalog, country codes, configuration). Eliminates DB round trips for these hot reads.

When it hurts:
- Clustered deployments without distributed cache: each node has its own L2 cache — data diverges
- High-write entities: constant eviction overhead, benefit is zero
- Financial data: can't serve stale balance data from cache

Decision: L2 cache only for reference/lookup data. Payment and order entities: no L2 cache.

</details>

<details>
<summary><strong>Q8: How do @Modifying JPQL updates interact with the first-level cache?</strong></summary>

JPQL bulk updates bypass the Hibernate dirty checking mechanism entirely. They go directly to the database. The L1 cache is NOT updated.

If you load entities into the L1 cache before running a bulk update, those entities are now stale — the in-memory version doesn't match the database version.

```java
@Transactional
public void processExpiredOrders() {
    List<Order> orders = orderRepo.findByStatus(ACTIVE); // loaded into L1 cache
    orderRepo.bulkExpireOrders(EXPIRED, ACTIVE, cutoff); // DB updated, L1 still has ACTIVE

    for (Order order : orders) {
        order.getStatus(); // returns ACTIVE — stale! DB says EXPIRED
    }
}
```

The fix: `@Modifying(clearAutomatically = true)` (this is the default in Spring Data) — clears the entire L1 cache after the bulk operation. This forces subsequent entity loads to go to the database.

Alternative: use `entityManager.refresh(entity)` to reload specific entities.

In batch jobs that mix bulk updates with entity loads, always ensure the cache state is consistent. The safest pattern for pure bulk updates: run them in a separate transaction, then reload entities in a fresh transaction.

</details>

---

## 14. Revision Cheatsheet

```
ENTITY STATES
  Transient → Persistent: persist() or merge()
  Persistent → Detached: tx end / entityManager.close() / detach()
  Persistent → Removed: remove()
  Detached → Persistent: merge() — returns NEW managed instance

persist() vs merge()
  persist() → new entity only, no ID, entity itself becomes managed
  merge() → new or existing, returns NEW managed copy — use the return value!

FETCH TYPES (defaults matter)
  @OneToMany default: LAZY ✓
  @ManyToMany default: LAZY ✓
  @ManyToOne default: EAGER — ALWAYS override to LAZY
  @OneToOne default: EAGER — ALWAYS override to LAZY

N+1 PROBLEM
  Cause: lazy collection accessed in loop after parent query
  Detection: log org.hibernate.SQL=DEBUG, count queries
  Fix #1: JOIN FETCH in JPQL
  Fix #2: @EntityGraph on Spring Data method
  Fix #3: @BatchSize on collection
  Fix #4: DTO projection (no entity loading)

DIRTY CHECKING
  Snapshot taken when entity enters Persistent state
  Compared at flush time → auto-generates UPDATE
  No explicit save() needed for persistent entities
  @DynamicUpdate → only changed columns in UPDATE

FLUSH MODES
  AUTO (default): flush before queries + at commit
  COMMIT: only at commit
  MANUAL: only on explicit flush()

LOCKING
  @Version → optimistic → retry on ObjectOptimisticLockingFailureException
  @Lock(PESSIMISTIC_WRITE) → SELECT FOR UPDATE → serial execution
  Optimistic: default for most cases (low contention)
  Pessimistic: high-contention, short transactions

@MODIFYING
  Bypasses dirty checking and L1 cache
  clearAutomatically=true (default) → clears L1 after execution
  Does NOT fire @PreUpdate / @PreDelete callbacks
  Use for bulk operations, not individual entity updates

ANTI-PATTERNS TO NAME
  Open Session In View (OSIV): holds connection for entire request — DISABLE
  Load entity to update one field: use JPQL UPDATE instead
  CascadeType.ALL carelessly: can cascade deletes unintentionally
  No pagination on findAll(): OOM on large tables
```

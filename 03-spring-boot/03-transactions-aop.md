# Transactions & AOP — Deep Dive

> [!WARNING]
> Transaction propagation and the AOP proxy model are asked at **every** senior Java backend interview. Getting these wrong in production causes silent data corruption. Getting them wrong in an interview immediately signals mid-level thinking. This module closes that gap.

---

## 1. Transaction Fundamentals — The Foundation

ACID at a glance (covered deeply in the DB module — referenced here for context):

| Property | Meaning | Transaction Mechanism |
|----------|---------|----------------------|
| **A**tomicity | All or nothing | Rollback on failure |
| **C**onsistency | Data rules preserved | Constraints, triggers |
| **I**solation | Transactions don't interfere | Locks, MVCC |
| **D**urability | Committed data survives crashes | Write-ahead log (WAL) |

---

## 2. @Transactional Internals

### How the Proxy Works

```
External caller                CGLIB Proxy                   Real OrderService
      │                             │                               │
      │──createOrder(req)──────────►│                               │
      │                             │ 1. Get transaction from pool  │
      │                             │    (or join existing)         │
      │                             │ 2. Bind Connection to Thread  │
      │                             │    (TransactionSynchronizationManager)
      │                             │──────────────────────────────►│
      │                             │                               │ 3. Execute business logic
      │                             │                               │    (uses ThreadLocal connection)
      │                             │◄──────────────────────────────│
      │                             │ 4a. Success → commit          │
      │                             │ 4b. RuntimeException → rollback│
      │◄────────────────────────────│ 5. Release connection to pool │
```

### Transaction Manager Hierarchy

```
PlatformTransactionManager (interface)
    ├── DataSourceTransactionManager     — plain JDBC / MyBatis
    ├── JpaTransactionManager            — JPA/Hibernate (most common in Spring Boot)
    ├── JtaTransactionManager            — XA / distributed transactions
    └── KafkaTransactionManager          — Kafka transactions
```

**`JpaTransactionManager` vs `DataSourceTransactionManager`:**

| Aspect | `DataSourceTransactionManager` | `JpaTransactionManager` |
|--------|-------------------------------|------------------------|
| Works with | Raw JDBC, Spring JdbcTemplate | JPA/Hibernate EntityManager |
| Flushes Hibernate | No | Yes (on commit) |
| First-level cache (session) | N/A | Lives within transaction scope |
| Use when | No JPA in project | JPA/Hibernate is used |

> [!NOTE]
> When JPA is on the classpath, Spring Boot auto-configures `JpaTransactionManager`. If you mix JPA and plain JDBC (e.g., bulk JDBC inserts), the `JpaTransactionManager` can also handle JDBC connections from the same datasource — they participate in the same transaction.

### How the Connection is Bound to the Thread

`TransactionSynchronizationManager` uses multiple `ThreadLocal` maps:

```java
// Spring's internal mechanism (simplified)
public abstract class TransactionSynchronizationManager {
    private static final ThreadLocal<Map<Object, Object>> resources =
        new NamedThreadLocal<>("Transactional resources");
    // resources map: DataSource → ConnectionHolder (wraps the actual Connection)

    // When @Transactional method is entered:
    // 1. Get connection from pool
    // 2. resources.get().put(dataSource, new ConnectionHolder(connection))

    // When @Repository/@JdbcTemplate executes:
    // 1. Look up connection from resources ThreadLocal
    // 2. Use SAME connection (participates in transaction)

    // When @Transactional method exits:
    // 1. Commit or rollback
    // 2. resources.get().remove(dataSource)
    // 3. Return connection to pool
}
```

This ThreadLocal binding is why `@Transactional` does NOT propagate across threads. `@Async` methods run on different threads — they do not inherit the transaction.

---

## 3. Propagation Levels — The Critical Interview Topic

### Complete Reference Table

| Propagation | Active Transaction Exists | No Active Transaction |
|-------------|--------------------------|----------------------|
| `REQUIRED` (default) | **Joins existing** transaction | Creates new transaction |
| `REQUIRES_NEW` | **Suspends existing**, creates new | Creates new transaction |
| `NESTED` | Creates **savepoint** within existing | Creates new transaction |
| `SUPPORTS` | Joins existing | Runs without transaction |
| `NOT_SUPPORTED` | Suspends existing, runs without tx | Runs without transaction |
| `MANDATORY` | Joins existing | **Throws** `IllegalTransactionStateException` |
| `NEVER` | **Throws** `IllegalTransactionStateException` | Runs without transaction |

### Deep Dive: REQUIRED vs REQUIRES_NEW vs NESTED

```
REQUIRED (default — used 90% of the time):
─────────────────────────────────────────
Service.methodA() ─── TX1 (starts) ──────────────────── commit/rollback TX1
       └─ Service.methodB() [REQUIRED] ─ joins TX1 ─┘
                                         ↑
                           If B throws → TX1 rolls back entirely
                           B does NOT have its own transaction

REQUIRES_NEW (use when method B must commit independently):
──────────────────────────────────────────────────────────
Service.methodA() ─── TX1 (starts) ──────────────────────────────────── commit TX1
       └─ Service.methodB() [REQUIRES_NEW] ─ TX1 suspended ─ TX2 (starts) ─ commit TX2
                                                               ↑
                              TX2 commits or rolls back independently
                              TX1 resumes after TX2 completes
                              B throwing does NOT automatically rollback A

NESTED (savepoint — requires JDBC savepoint support):
─────────────────────────────────────────────────────
Service.methodA() ─── TX1 ─────────────────────────────────────────── commit TX1
       └─ Service.methodB() [NESTED] ─ SAVEPOINT sp1 ─────────────┐
                                        ↑                          │
                    If B throws → rollback to sp1                  │
                    TX1 continues from sp1 (A can still commit)    │
                    If A throws → TX1 entirely rolls back ─────────┘
```

### Real Production Scenario: Payment + Audit Log

```java
@Service
public class PaymentService {

    @Transactional  // REQUIRED — main payment transaction
    public PaymentResult processPayment(PaymentRequest req) {
        // Debit account
        accountService.debit(req.accountId(), req.amount());

        // Credit merchant
        merchantService.credit(req.merchantId(), req.amount());

        // Audit log must NOT roll back even if payment fails
        // WHY: Compliance requires audit of all attempts, including failures
        try {
            auditService.logPaymentAttempt(req, "PROCESSING");
        } catch (Exception e) {
            log.warn("Audit log failed but payment continues", e);
        }

        return PaymentResult.success();
    }
}

@Service
public class AuditService {

    // REQUIRES_NEW — separate transaction, commits independently
    // Even if parent transaction rolls back, this audit record is preserved
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void logPaymentAttempt(PaymentRequest req, String status) {
        AuditLog log = new AuditLog(req.transactionId(), status, Instant.now());
        auditRepository.save(log);
        // This commits independently — compliance record guaranteed
    }
}
```

> [!WARNING]
> `REQUIRES_NEW` suspends the outer transaction. If the outer transaction holds DB locks, those locks are held while the inner transaction runs. This can cause deadlocks under concurrent load. Design carefully.

```java
// NESTED use case: partial failure with recovery
@Transactional
public void processOrderItems(Order order, List<OrderItem> items) {
    for (OrderItem item : items) {
        try {
            processItemWithNestedTransaction(item);
        } catch (ItemProcessingException e) {
            // Nested tx rolled back to savepoint — item skipped
            // Main transaction continues
            order.addFailedItem(item.getId());
        }
    }
    orderRepository.save(order); // saves with list of failed items
}

@Transactional(propagation = Propagation.NESTED)
public void processItemWithNestedTransaction(OrderItem item) {
    // If this throws, rolls back to savepoint
    // Does NOT affect the outer transaction
    inventoryService.reserve(item);
    pricingService.applyDiscount(item);
}
```

---

## 4. Isolation Levels

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read | Performance |
|----------------|------------|--------------------|--------------|-----------| 
| `READ_UNCOMMITTED` | Possible | Possible | Possible | Fastest |
| `READ_COMMITTED` | Prevented | Possible | Possible | Fast (default in PostgreSQL, Oracle) |
| `REPEATABLE_READ` | Prevented | Prevented | Possible | Medium (default in MySQL) |
| `SERIALIZABLE` | Prevented | Prevented | Prevented | Slowest |
| `DEFAULT` | Uses DB default | — | — | — |

> [!NOTE]
> `spring.jpa.properties.hibernate.connection.isolation=2` sets READ_COMMITTED. However, Hibernate has caching that can affect perceived isolation. Setting isolation at the `@Transactional` level is the correct approach for method-level control.

```java
@Transactional(isolation = Isolation.REPEATABLE_READ)
public BigDecimal getAccountBalance(String accountId) {
    // Within this transaction, repeated reads of balance return same value
    // Prevents race conditions in balance-dependent logic
    BigDecimal balance1 = accountRepo.getBalance(accountId);
    // ... some logic ...
    BigDecimal balance2 = accountRepo.getBalance(accountId); // same as balance1 in REPEATABLE_READ
    return balance2;
}
```

---

## 5. @Transactional Common Mistakes

### Mistake Catalog

```java
// MISTAKE 1: Self-invocation — @Transactional silently ignored
@Service
public class OrderService {
    @Transactional
    public void createOrder(OrderRequest req) {
        // ... create order ...
        this.notifyInventory(req); // ← goes through 'this', NOT proxy — no transaction
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void notifyInventory(OrderRequest req) {
        // This REQUIRES_NEW is silently ignored
        // notifyInventory runs in createOrder's transaction
    }
}

// MISTAKE 2: @Transactional on private method — silently ignored
@Service
public class OrderService {
    @Transactional  // ← ignored. CGLIB can't override private methods
    private void createOrderRecord(Order order) { ... }
}

// MISTAKE 3: Catching exceptions without re-throwing
@Transactional
public void processPayment(PaymentRequest req) {
    try {
        gateway.charge(req);
    } catch (PaymentException e) {
        log.error("Payment failed", e);
        // ← NOT re-throwing! Transaction will COMMIT even though payment failed
        // The charge failed but the Order status is set to PAID
    }
}

// CORRECT — let runtime exceptions propagate
@Transactional
public void processPayment(PaymentRequest req) {
    try {
        gateway.charge(req);
    } catch (PaymentException e) {
        log.error("Payment failed", e);
        throw new PaymentProcessingException("Charge failed", e); // triggers rollback
    }
}

// MISTAKE 4: @Transactional on checked exceptions — they DON'T rollback by default!
@Transactional  // ← only rolls back on RuntimeException by default
public void processPayment(PaymentRequest req) throws PaymentException {
    gateway.charge(req); // throws PaymentException (checked) → NO rollback!
}

// CORRECT
@Transactional(rollbackFor = PaymentException.class) // explicitly include checked exceptions
public void processPayment(PaymentRequest req) throws PaymentException {
    gateway.charge(req);
}

// MISTAKE 5: @Transactional on non-Spring beans
public class UtilityClass {
    @Transactional // ← this class is not managed by Spring — annotation does nothing
    public void doSomething() { ... }
}
```

### Rollback Rules

```java
@Transactional(
    rollbackFor = {PaymentException.class, InventoryException.class},     // checked exceptions that should rollback
    noRollbackFor = {InformationalException.class}                         // runtime exceptions that should NOT rollback
)
public void complexOperation() throws PaymentException { ... }
```

---

## 6. AOP Deep Dive

### Core Concepts

| Concept | Definition | Example |
|---------|-----------|---------|
| **Aspect** | Class containing cross-cutting logic | `LoggingAspect`, `SecurityAspect` |
| **Advice** | The actual code to execute | `@Before`, `@After`, `@Around` method body |
| **Pointcut** | Expression defining WHERE advice applies | `execution(* com.example.service.*.*(..))` |
| **JoinPoint** | A specific point during execution | Method call, field access |
| **Weaving** | Process of applying aspects to targets | Spring: runtime weaving via proxy |

### Advice Types

```java
@Aspect
@Component
public class ServiceMonitoringAspect {

    // Runs before method execution — cannot prevent execution
    @Before("execution(* com.example.service.*Service.*(..))")
    public void logMethodEntry(JoinPoint joinPoint) {
        log.info("Entering: {}.{}",
            joinPoint.getTarget().getClass().getSimpleName(),
            joinPoint.getSignature().getName());
    }

    // Runs after method returns — has access to return value
    @AfterReturning(
        pointcut = "execution(* com.example.service.*Service.*(..))",
        returning = "result"
    )
    public void logMethodExit(JoinPoint joinPoint, Object result) {
        log.info("Exiting: {} returned: {}", joinPoint.getSignature().getName(), result);
    }

    // Runs after exception is thrown
    @AfterThrowing(
        pointcut = "execution(* com.example.service.*Service.*(..))",
        throwing = "ex"
    )
    public void logException(JoinPoint joinPoint, Exception ex) {
        log.error("Exception in {}: {}", joinPoint.getSignature().getName(), ex.getMessage());
    }

    // Runs after method (regardless of outcome)
    @After("execution(* com.example.service.*Service.*(..))")
    public void logMethodCompletion(JoinPoint joinPoint) {
        log.debug("Completed: {}", joinPoint.getSignature().getName());
    }

    // @Around — most powerful, wraps entire execution
    @Around("execution(* com.example.service.*Service.*(..))")
    public Object measureExecutionTime(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.currentTimeMillis();
        try {
            Object result = pjp.proceed(); // MUST call proceed() to execute target method
            long elapsed = System.currentTimeMillis() - start;
            log.info("Method {} completed in {}ms", pjp.getSignature().getName(), elapsed);
            return result;
        } catch (Exception e) {
            long elapsed = System.currentTimeMillis() - start;
            log.error("Method {} failed after {}ms", pjp.getSignature().getName(), elapsed);
            throw e; // MUST re-throw to not swallow exceptions
        }
    }
}
```

### Pointcut Expressions

```java
// execution(modifier? returnType declaringType? methodName(params) throws?)
execution(public * com.example.service.OrderService.*(..))  // all public methods in OrderService
execution(* com.example.service.*.*(..))                    // all methods in all service classes
execution(* *..service.*Service.*(..))                      // all *Service classes in any 'service' package
execution(* com.example..*.*(..))                           // all methods in com.example and subpackages

// @annotation — applies to methods with specific annotation
@Around("@annotation(com.example.annotation.Timed)")
// Used in service as: @Timed on any method

// within — all methods in matching type
@Before("within(com.example.service.*)")

// bean — applies to specific Spring bean
@Before("bean(orderService)")

// args — applies based on argument types
@Before("execution(* *(..)) && args(userId,..)")

// Combining with && || !
@Around("execution(* com.example.service.*.*(..)) && !execution(* *.get*(..))")
```

### Production AOP Examples

```java
// 1. Performance Monitoring with Custom Annotation
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Monitored {
    String operationName() default "";
}

@Aspect
@Component
public class PerformanceMonitorAspect {
    private final MeterRegistry meterRegistry;

    @Around("@annotation(monitored)")
    public Object monitor(ProceedingJoinPoint pjp, Monitored monitored) throws Throwable {
        String opName = monitored.operationName().isEmpty()
            ? pjp.getSignature().getName()
            : monitored.operationName();

        Timer.Sample sample = Timer.start(meterRegistry);
        try {
            Object result = pjp.proceed();
            sample.stop(meterRegistry.timer("service.operation",
                "operation", opName, "status", "success"));
            return result;
        } catch (Exception e) {
            sample.stop(meterRegistry.timer("service.operation",
                "operation", opName, "status", "failure"));
            throw e;
        }
    }
}

// 2. Audit Logging Aspect
@Aspect
@Component
public class AuditAspect {

    @Around("@annotation(auditable)")
    public Object audit(ProceedingJoinPoint pjp, Auditable auditable) throws Throwable {
        String userId = SecurityContextHolder.getContext()
            .getAuthentication().getName();
        String operation = auditable.action();
        String entityType = auditable.entityType();

        Object result = pjp.proceed(); // execute first

        // Log after successful execution
        auditRepository.save(AuditEntry.builder()
            .userId(userId)
            .operation(operation)
            .entityType(entityType)
            .timestamp(Instant.now())
            .build());

        return result;
    }
}
```

---

## 7. AOP Use Cases in Production

| Use Case | Mechanism | Notes |
|----------|----------|-------|
| Logging | `@Around` with `@annotation` | Log before/after without polluting business code |
| Performance monitoring | `@Around` + Micrometer | Capture timing, push to metrics |
| Rate limiting | `@Around` + Redis/Bucket4j | Check quota before method execution |
| Caching | `@Cacheable`, `@CacheEvict` | Spring's cache abstraction is AOP |
| Retry | `@Retryable` (Spring Retry) | Retries on exception, exponential backoff |
| Transaction | `@Transactional` | Spring's transaction management is AOP |
| Security | `@PreAuthorize` | Method security via AOP |
| Tenant context | `@Around` on service layer | Inject tenant from request context |

---

## 8. @Transactional with Async

```java
// MISCONCEPTION: @Async + @Transactional share a transaction
// REALITY: They cannot — @Async runs on a different thread
// ThreadLocal transaction context does NOT cross thread boundaries

@Service
public class OrderService {
    @Transactional
    public void createOrder(OrderRequest req) {
        Order order = orderRepository.save(new Order(req));

        // @Async — runs on a DIFFERENT thread
        // The transaction from createOrder is NOT available to sendConfirmation
        notificationService.sendConfirmation(order.getId()); // @Async method

        // order.getId() might not exist yet when sendConfirmation runs!
        // The async thread might run BEFORE this transaction commits
    }
}
```

**The correct pattern:**

```java
// Solution 1: @TransactionalEventListener — guaranteed after commit
@Service
public class OrderService {
    @Transactional
    public void createOrder(OrderRequest req) {
        Order order = orderRepository.save(new Order(req));
        eventPublisher.publishEvent(new OrderCreatedEvent(order.getId()));
        // event fires AFTER commit — order definitely exists in DB
    }
}

@Component
public class OrderNotificationHandler {
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    @Async  // runs asynchronously after the transaction commits
    public void handleOrderCreated(OrderCreatedEvent event) {
        // Safe — order is committed, ID is valid
        notificationService.send(event.orderId());
    }
}

// Solution 2: Outbox Pattern (reliable, production-grade)
@Transactional
public void createOrder(OrderRequest req) {
    Order order = orderRepository.save(new Order(req));
    // Write notification job to outbox table IN SAME TRANSACTION
    outboxRepository.save(new OutboxEvent("ORDER_CREATED", order.getId()));
    // Separate poller reads outbox and sends notifications reliably
}
```

---

## 9. Distributed Transactions

### XA (2-Phase Commit) — Why It's Rarely Used

```
Phase 1 — Prepare:
  Coordinator → Participant A (DB1): "Can you commit?"
  Coordinator → Participant B (DB2): "Can you commit?"
  Coordinator ← Participant A: "Ready"
  Coordinator ← Participant B: "Ready"

Phase 2 — Commit:
  Coordinator → Participant A: "Commit"
  Coordinator → Participant B: "Commit"
```

**Problems with 2PC:**
- If coordinator crashes after Phase 1 but before Phase 2: all participants **block indefinitely** waiting for a decision — this is the "blocking" problem of 2PC
- All participants hold locks during Phase 1 + 2 — high contention
- Works only within the same transaction manager ecosystem
- Not supported by many cloud databases (DynamoDB, Cassandra)

### Outbox Pattern — Production Standard

```java
// In the same local transaction: save entity + save outbox event
@Transactional
public Order createOrder(OrderRequest req) {
    Order order = orderRepository.save(new Order(req));

    // Write event to outbox in same transaction — atomic with entity creation
    OutboxEvent event = OutboxEvent.builder()
        .aggregateType("Order")
        .aggregateId(order.getId())
        .eventType("OrderCreated")
        .payload(objectMapper.writeValueAsString(order))
        .status(OutboxStatus.PENDING)
        .createdAt(Instant.now())
        .build();
    outboxRepository.save(event);

    return order;
}

// Separate scheduled poller — reads outbox and publishes to Kafka
@Scheduled(fixedDelay = 1000)
@Transactional
public void publishPendingEvents() {
    List<OutboxEvent> events = outboxRepository.findByStatusOrderByCreatedAtAsc(
        OutboxStatus.PENDING, PageRequest.of(0, 100));

    for (OutboxEvent event : events) {
        try {
            kafkaTemplate.send(event.getEventType(), event.getAggregateId(), event.getPayload())
                .get(5, TimeUnit.SECONDS); // wait for Kafka ack
            event.setStatus(OutboxStatus.PUBLISHED);
        } catch (Exception e) {
            event.setStatus(OutboxStatus.FAILED);
            event.setRetryCount(event.getRetryCount() + 1);
        }
        outboxRepository.save(event);
    }
}
```

**Why Outbox guarantees at-least-once delivery:**
- Event written to DB atomically with entity — either both committed or both rolled back
- Poller retries on failure — at-least-once delivery to Kafka
- Idempotent consumers handle duplicate events

---

## 10. Real Code Examples

### Complete Logging Aspect

```java
@Aspect
@Component
@Slf4j
public class ServiceLoggingAspect {
    private static final String SERVICE_POINTCUT =
        "execution(public * com.example.service..*Service.*(..))";

    @Around(SERVICE_POINTCUT)
    public Object logServiceCall(ProceedingJoinPoint pjp) throws Throwable {
        String className = pjp.getTarget().getClass().getSimpleName();
        String methodName = pjp.getSignature().getName();
        Object[] args = pjp.getArgs();

        // Sanitize args — don't log passwords or card numbers
        String sanitizedArgs = sanitizeArgs(args);
        log.debug("[{}] {}({}) - START", className, methodName, sanitizedArgs);

        long start = System.nanoTime();
        try {
            Object result = pjp.proceed();
            long elapsed = (System.nanoTime() - start) / 1_000_000;
            log.debug("[{}] {}() - SUCCESS ({}ms)", className, methodName, elapsed);
            return result;
        } catch (Exception e) {
            long elapsed = (System.nanoTime() - start) / 1_000_000;
            log.error("[{}] {}() - FAILED ({}ms): {}", className, methodName, elapsed, e.getMessage());
            throw e;
        }
    }
}
```

### Transaction with Propagation — Complete Payment Flow

```java
@Service
@RequiredArgsConstructor
public class PaymentOrchestrator {
    private final AccountService accountService;
    private final FraudService fraudService;
    private final AuditService auditService;
    private final NotificationService notificationService;

    @Transactional(rollbackFor = Exception.class)
    public PaymentResult processPayment(PaymentRequest req) {
        // fraud check — REQUIRES_NEW so fraud log commits even if payment rolls back
        FraudCheckResult fraudCheck = fraudService.checkAndLog(req); // REQUIRES_NEW
        if (fraudCheck.isFraudulent()) {
            throw new FraudDetectedException(fraudCheck.getReason());
        }

        try {
            // core payment operations in main transaction
            accountService.debit(req.sourceAccountId(), req.amount());
            accountService.credit(req.destinationAccountId(), req.amount());
        } catch (InsufficientFundsException e) {
            // audit records the failure — REQUIRES_NEW commits independently
            auditService.recordFailure(req, "INSUFFICIENT_FUNDS"); // REQUIRES_NEW
            throw e; // re-throw to rollback main transaction (debit/credit)
        }

        // audit success — REQUIRES_NEW ensures it commits
        auditService.recordSuccess(req); // REQUIRES_NEW

        // publish event AFTER commit via @TransactionalEventListener
        eventPublisher.publishEvent(new PaymentSuccessEvent(req.transactionId()));

        return PaymentResult.success(req.transactionId());
    }
}

@Service
public class FraudService {
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public FraudCheckResult checkAndLog(PaymentRequest req) {
        FraudCheckResult result = fraudEngine.evaluate(req);
        fraudLogRepository.save(new FraudLog(req, result)); // always committed
        return result;
    }
}

@Service
public class AuditService {
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void recordSuccess(PaymentRequest req) {
        auditRepository.save(new AuditRecord(req, "SUCCESS", Instant.now()));
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void recordFailure(PaymentRequest req, String reason) {
        auditRepository.save(new AuditRecord(req, "FAILURE", reason, Instant.now()));
    }
}
```

---

## 11. Real Interview Questions

<details>
<summary><strong>Q1: You have a @Transactional method that calls another @Transactional method in the same class. What happens? How do you fix it?</strong></summary>

The inner method's `@Transactional` annotation is silently ignored. Spring's AOP proxy intercepts only external calls — a call to `this.method()` within the same class bypasses the proxy entirely. Both methods run in the same transaction, regardless of the propagation setting on the inner method.

To fix it:
1. **Extract to a separate bean** — cleanest approach. Move the inner method to a different `@Service` class. External invocation goes through the proxy.
2. **Self-injection** with `@Lazy` — inject the bean into itself, call the method through the injected reference (the proxy)
3. **`AopContext.currentProxy()`** — retrieve the proxy reference at runtime, requires `@EnableAspectJAutoProxy(exposeProxy = true)`

Option 1 is always preferred as it also improves cohesion and separation of concerns.

</details>

<details>
<summary><strong>Q2: Explain the difference between REQUIRES_NEW and NESTED propagation.</strong></summary>

`REQUIRES_NEW` **suspends** the outer transaction entirely and creates a brand new, independent transaction. The inner transaction commits or rolls back independently. If the inner transaction commits and the outer later rolls back, the inner's changes are **preserved**. This is used for audit logs that must survive parent transaction failures.

`NESTED` creates a **savepoint** within the existing transaction. The inner "transaction" is not truly independent — it's a savepoint rollback point. If the nested section throws, execution rolls back to the savepoint, but the outer transaction continues. However, if the outer transaction rolls back, the nested section's changes are also lost (since they're part of the same physical transaction). This is used for partial-failure recovery — process items one by one, skip failed ones.

The key distinction: `REQUIRES_NEW` = two independent transactions sharing no fate. `NESTED` = one transaction with a checkpoint.

`NESTED` requires JDBC savepoint support (works with PostgreSQL, MySQL InnoDB, not with all databases). JPA/Hibernate with `JpaTransactionManager` may have limitations with `NESTED` — test with your specific stack.

</details>

<details>
<summary><strong>Q3: Why don't checked exceptions trigger rollback by default in @Transactional?</strong></summary>

This is a design decision inherited from EJB conventions. The reasoning was: checked exceptions represent expected business errors (insufficient funds, item not found) that the application can handle. The transaction should commit even when these occur. Unchecked exceptions (RuntimeExceptions) represent programming errors or unexpected failures where rollback is appropriate.

In practice, this causes bugs when checked exceptions represent actual failures that should rollback. The fix is explicit:
```java
@Transactional(rollbackFor = {PaymentException.class, InventoryException.class})
```

Or to rollback all exceptions:
```java
@Transactional(rollbackFor = Exception.class)
```

Modern Java patterns (using RuntimeExceptions for all exceptions) avoid this issue, but teams using checked exceptions for business errors must remember this default behavior.

</details>

<details>
<summary><strong>Q4: How does @Around advice work? What happens if you forget to call pjp.proceed()?</strong></summary>

`@Around` wraps the target method entirely. The `ProceedingJoinPoint.proceed()` call is what actually invokes the real method. Before `proceed()`, you can modify arguments with `pjp.proceed(newArgs)`. After `proceed()`, you get the return value.

If you forget to call `proceed()`, the target method is **never executed**. No exception is thrown — the advice just returns whatever value you return from the `@Around` method. This is occasionally intentional (caching, circuit breaker that returns fallback without calling the real method) but usually a bug.

You must also re-throw exceptions from inside `@Around` — if you catch an exception and don't re-throw it, the caller sees a successful return, which can corrupt state. The safe pattern is:

```java
try {
    return pjp.proceed();
} catch (Exception e) {
    // handle or transform
    throw e; // always re-throw unless you have a specific reason not to
}
```

</details>

<details>
<summary><strong>Q5: In what order do multiple @Around aspects execute?</strong></summary>

By default, the order is undefined. Multiple aspects that match the same pointcut can execute in any order.

Control order with `@Order`:
```java
@Aspect
@Order(1)  // Lower number = higher priority = outermost wrapper
public class SecurityAspect { ... }

@Aspect
@Order(2)
public class LoggingAspect { ... }

@Aspect
@Order(3)  // Innermost wrapper
public class TransactionAspect { ... }
```

Execution for a method with all three:
```
SecurityAspect.before → LoggingAspect.before → TransactionAspect.before
  → target method
TransactionAspect.after → LoggingAspect.after → SecurityAspect.after
```

`@Transactional` uses `Ordered.LOWEST_PRECEDENCE - 1` by default, meaning it runs as the **innermost** aspect. This ensures transaction is active when logging, security, etc. run.

</details>

<details>
<summary><strong>Q6: What is the Outbox pattern and when do you use it instead of @TransactionalEventListener?</strong></summary>

`@TransactionalEventListener` with `AFTER_COMMIT` runs after the transaction commits but **within the same JVM process**. If the process crashes between commit and the listener running, the event is lost. For most internal notifications (send email, update cache), this is acceptable.

The Outbox pattern provides **guaranteed delivery** for inter-service communication:
1. Write the event to an `outbox` table **in the same transaction** as the entity change
2. A separate poller reads pending outbox events and publishes to Kafka/message broker
3. On successful publish, mark the event as processed
4. On failure, retry — at-least-once delivery guaranteed
5. Process crash: on restart, poller continues from unpublished events

Use Outbox when:
- Publishing to Kafka or external message brokers (cross-system boundary)
- Event loss is not acceptable (financial transactions, order state changes)
- Distributed system where services must be notified reliably

Use `@TransactionalEventListener` when:
- Intra-service side effects (update cache, send notification that can be retried elsewhere)
- JVM crash risk is acceptable for the use case
- Simpler implementation is preferred

</details>

<details>
<summary><strong>Q7: How does @Transactional interact with @Async?</strong></summary>

They cannot share a transaction. `@Async` executes the method in a separate thread from a thread pool. `@Transactional` binds the transaction to the current thread via `ThreadLocal`. The async thread has a different `ThreadLocal`, so it cannot access the calling thread's transaction.

Implications:
- An `@Async` method annotated with `@Transactional` gets its **own** new transaction, not the caller's
- If you call an `@Async` method from within a `@Transactional` method, the async method might start before the calling transaction commits — entities saved in the calling transaction might not be visible yet (depending on isolation level)

The correct pattern for async work that depends on committed state: use `@TransactionalEventListener(AFTER_COMMIT)` + `@Async`. The listener runs only after commit, on a separate thread, with a fresh transaction.

</details>

<details>
<summary><strong>Q8: What's the difference between JDK dynamic proxy and CGLIB proxy? When does Spring Boot use each?</strong></summary>

JDK dynamic proxy uses `java.lang.reflect.Proxy` and creates a proxy that implements the same interfaces as the target. It can only proxy interface methods. If you try to cast to the concrete class, you get a `ClassCastException`.

CGLIB creates a subclass of the target class via bytecode manipulation. It overrides all non-final methods. It works on concrete classes without interfaces. Cannot proxy final classes or final methods.

Spring Boot 2+ default: CGLIB everywhere (`spring.aop.proxy-target-class=true`). This changed from earlier versions to prevent subtle bugs where injecting by concrete class type failed with JDK proxy.

Practical implications:
- Your `@Service` classes cannot be `final` in Spring Boot (CGLIB needs to subclass them)
- Your `@Transactional` methods cannot be `final`
- If you use constructor injection in a CGLIB-proxied class, you may see warnings because CGLIB creates the subclass without calling your constructor — it uses an objenesis-based instantiation

</details>

---

## 12. Revision Cheatsheet

```
TRANSACTION MANAGER TYPES
  DataSourceTransactionManager → plain JDBC
  JpaTransactionManager → JPA/Hibernate (Spring Boot default when JPA present)
  Both use ThreadLocal to bind connection to thread

PROPAGATION — memorize the key three
  REQUIRED (default): join existing OR create new
  REQUIRES_NEW: ALWAYS new, suspends outer — use for audit logs
  NESTED: savepoint in existing — use for partial failure recovery
  MANDATORY: must have existing → throws if none
  NEVER: must have no existing → throws if one exists
  SUPPORTS: runs with or without transaction (no guarantees)

ROLLBACK RULES
  Default: rollback on RuntimeException / Error
  Checked exceptions → NO rollback by default
  Fix: @Transactional(rollbackFor = MyCheckedException.class)
  @Transactional(rollbackFor = Exception.class) — rollback all

@TRANSACTIONAL SILENT FAILURES (know all 4)
  1. Self-invocation — bypasses proxy
  2. Private methods — can't be proxied
  3. Non-Spring-managed beans — no proxy created
  4. Checked exceptions — no rollback by default

AOP ADVICE ORDER (when method is entered)
  @Before → @Around (before proceed) → target → @Around (after proceed)
  → @AfterReturning OR @AfterThrowing → @After

POINTCUT SHORTCUTS
  execution(* com.example.service.*.*(..)) — all methods in service package
  @annotation(com.example.Monitored) — methods with custom annotation
  bean(orderService) — specific named bean

@ASYNC + @TRANSACTIONAL
  Cannot share transaction — different threads = different ThreadLocals
  Pattern: @TransactionalEventListener(AFTER_COMMIT) + @Async

OUTBOX vs @TransactionalEventListener
  @TransactionalEventListener: intra-JVM, acceptable loss on crash
  Outbox: inter-system, guaranteed delivery, required for Kafka publishing

AOP PROXY TYPES
  JDK proxy: requires interface, Spring Boot 4 used by default
  CGLIB: subclass, Spring Boot 2+ default (proxy-target-class=true)
  Self-invocation bypasses BOTH proxy types — design accordingly
```

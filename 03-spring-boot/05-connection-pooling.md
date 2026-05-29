# Connection Pooling — HikariCP Deep Dive

> [!NOTE]
> Connection pool misconfiguration is a silent killer in production. It surfaces only under load: connection timeouts, pool exhaustion, leaked connections degrading performance over time. At 25-30 LPA, you must be able to size and debug a production connection pool.

---

## 1. Why Connection Pools Exist

### The Cost Without Pooling

Every database connection involves:
1. **TCP handshake** — 3-way handshake to the DB server (~1-2ms on same network)
2. **TLS negotiation** — if using SSL (~5-10ms)
3. **Database authentication** — verify credentials, load user context (~5-20ms)
4. **Session initialization** — allocate server-side memory for session (~1-5ms)

**Total: 20-50ms per connection creation.** For a service handling 1000 req/sec, creating a connection per request adds 20-50 seconds of latency overhead per second. Impossible.

**Connection pooling solution:**
```
Application starts → pool creates N connections upfront (warm pool)
Request arrives    → grab connection from pool (microseconds)
Request completes  → return connection to pool (not closed — reused)
```

### Database Connection Limits

PostgreSQL default: `max_connections = 100`. This is the total connections the DB server accepts across ALL clients. With 5 application instances each requesting 20 connections, you hit the limit and new connection attempts are rejected.

This is why pool sizing is not "give each service as many connections as it wants."

---

## 2. HikariCP Deep Dive

HikariCP is the default connection pool in Spring Boot since version 2.0. It's consistently the fastest JDBC connection pool by a significant margin.

### Configuration Parameters — The Complete Reference

```yaml
spring:
  datasource:
    url: jdbc:postgresql://db:5432/payments
    username: app_user
    password: ${DB_PASSWORD}
    driver-class-name: org.postgresql.Driver
    hikari:
      pool-name: payments-pool                    # name shown in JMX/logs
      maximum-pool-size: 10                       # see sizing section
      minimum-idle: 5                             # minimum idle connections to maintain
      connection-timeout: 30000                   # ms to wait for connection from pool
      idle-timeout: 600000                        # ms idle connection is kept (10 min)
      max-lifetime: 1800000                       # ms max connection lifetime (30 min)
      keepalive-time: 300000                      # ms between keepalive pings (5 min)
      leak-detection-threshold: 60000             # ms before "apparent leak" warning
      connection-test-query: SELECT 1             # only needed for JDBC4-non-compliant drivers
      validation-timeout: 5000                    # ms to validate connection before use
      initialization-fail-timeout: 1             # fail fast if pool can't be initialized
```

### Parameter Explanations

**`maximumPoolSize` — the most critical parameter:**

This is the hard limit on total connections in the pool (idle + in-use). Setting it too high wastes DB server resources and causes DB-side contention. Setting it too low causes `ConnectionTimeoutException` under load.

```
Default: 10
Wrong thinking: "I have 500 threads, give me 500 connections"
Right thinking: "My threads mostly wait for I/O, not holding connections continuously"
```

**`minimumIdle`:**

Pool maintains at least this many idle connections ready. If set equal to `maximumPoolSize`, the pool is a fixed-size pool (HikariCP recommendation for most production scenarios — eliminates pool shrink/grow overhead).

```yaml
# Fixed-size pool (HikariCP recommended for production)
maximum-pool-size: 10
minimum-idle: 10  # same as max — no grow/shrink
```

**`connectionTimeout`:**

How long a thread waits for a connection from the pool before throwing `ConnectionTimeoutException`. Default 30 seconds is too long for most APIs — users will see a 30-second hang before a 500 error. Set to 3-5 seconds for interactive APIs.

```yaml
connection-timeout: 5000  # 5 seconds — fail fast
```

**`maxLifetime`:**

Maximum lifetime of a connection in the pool, regardless of use. Must be set **shorter than the database's `wait_timeout`** (MySQL) or `tcp_keepalives_idle` timeout. If DB closes a connection after 30 minutes of inactivity and your `maxLifetime` is 60 minutes, you get "stale connection" errors.

```yaml
# MySQL wait_timeout default: 28800 seconds (8 hours)
# PostgreSQL: no timeout by default but set one
max-lifetime: 1800000  # 30 minutes — well under DB timeout

# Verify against your DB:
# MySQL: SHOW VARIABLES LIKE 'wait_timeout';
# PostgreSQL: SHOW tcp_keepalives_idle;
```

**`leakDetectionThreshold`:**

If a connection is not returned to the pool within this duration, HikariCP logs a warning with the stack trace of where it was acquired. Not an error — just a warning. Used to detect connection leaks in development/staging.

```yaml
leak-detection-threshold: 60000  # warn if connection held > 60 seconds
# Set to 0 to disable (production performance)
# Useful in dev/staging to catch transaction-not-released bugs
```

### HikariCP vs Other Connection Pools

| Pool | Relative Performance | Status | Notes |
|------|---------------------|--------|-------|
| HikariCP | Fastest (baseline 1x) | Active, Spring Boot default | Zero-overhead getConnection() path |
| Tomcat JDBC | ~1.3-1.8x slower | Active | Used to be Spring Boot default |
| DBCP2 | ~2x slower | Active | Apache Commons |
| C3P0 | ~5x+ slower | Largely abandoned | Many known bugs |
| Vibur | ~1.2x slower | Active, niche | |

HikariCP's performance advantage comes from lock-free `ConcurrentBag` implementation for the connection pool, minimized object allocation in the hot path, and direct bytecode generation.

---

## 3. Pool Sizing in Practice

### The Formula

```
Pool Size = Tn × (Cm - 1) + 1

Where:
  Tn = maximum number of threads that will use the pool simultaneously
  Cm = number of concurrent connections per thread required

For most web services (one connection per request, no nested calls):
  Cm = 1
  Pool Size = Tn × (1 - 1) + 1 = 1

That formula is for different scenarios. For web services, the formula is:
```

**Practical sizing formula for Spring Boot APIs:**

```
Effective Pool Size = (Max Concurrent Requests) × (Fraction of time holding DB connection)

Example:
  - 200 concurrent users
  - Each request holds DB connection for avg 20ms out of 200ms total request time
  - Fraction = 20/200 = 10%
  - Effective Pool Size = 200 × 0.10 = 20 connections

But DB has max_connections = 100, shared across 5 instances:
  Per instance: 100 / 5 = 20 connections

So maximumPoolSize = 20 is correct
```

**The counter-intuitive insight:** More connections is NOT always better.

```
Test: PostgreSQL with 9.6GB RAM
  10 connections: 14,400 TPS
  25 connections: 22,300 TPS  ← peak
  50 connections: 20,900 TPS  ← worse than 25
  100 connections: 18,200 TPS ← even worse
  200 connections: 12,800 TPS ← worse than 10

Beyond a certain point, DB CPU cache thrashing and context-switching overhead 
outweighs the benefit of more connections.
```

### Real-World Sizing Guidelines

```
Rule of thumb starting points:
  Small service (< 100 req/sec):     maximumPoolSize = 5-10
  Medium service (100-500 req/sec):  maximumPoolSize = 10-20
  High-throughput (500+ req/sec):    maximumPoolSize = 20-30, benchmark carefully

PostgreSQL:
  max_connections = cores × 4 is a safe default
  Connection pooler (PgBouncer) between app and DB for massive scale

MySQL:
  max_connections = 151 default — increase for production
  Each connection uses ~8MB RAM — factor into DB instance sizing
```

---

## 4. Production Issues

### Pool Exhaustion Scenario

```
Symptoms:
  - "HikariPool-1 - Connection is not available, request timed out after 30000ms"
  - Service becomes unresponsive under load
  - DB queries are fast, but service is slow

Diagnosis:
  1. Check pool metrics: hikaricp_active_connections vs hikaricp_max_connections
  2. Check if active = max under load (pool exhausted)
  3. Check thread dump: how many threads are waiting for connections?
  4. Check if any long-running transactions are holding connections

Root causes:
  1. maximumPoolSize too small for the load
  2. Long-running transactions holding connections (report generation, batch job)
  3. Connection leak — connections acquired and never returned
  4. External dependency slowness: DB queries taking 5s instead of 50ms
     → connection held for 5s → pool exhausts under moderate load
```

### Connection Leak Detection

```java
// HikariCP will log this when leakDetectionThreshold is breached:
// "WARN HikariPool-1 - Connection leak detection triggered for 
//  com.zaxxer.hikari.pool.ProxyConnection@abc123 on thread main, stack trace follows"

// Common causes:
// 1. ResultSet not closed
Connection conn = dataSource.getConnection(); // acquired
Statement stmt = conn.createStatement();
ResultSet rs = stmt.executeQuery("SELECT ...");
// Exception here → connection never returned to pool
conn.close(); // never reached

// Fix: always use try-with-resources
try (Connection conn = dataSource.getConnection();
     Statement stmt = conn.createStatement();
     ResultSet rs = stmt.executeQuery("SELECT ...")) {
    // connection automatically returned even on exception
}

// 2. Missing @Transactional on async method (transaction not managed = connection held until GC)
// 3. Explicit EntityManager management without closing

// Enabling leak detection in application.yml:
# spring.datasource.hikari.leak-detection-threshold=30000  # 30 seconds
```

### Monitoring Pool Health

```java
// Expose HikariCP metrics via Micrometer (auto-configured in Spring Boot Actuator)
// Metrics available at /actuator/metrics:

// hikaricp.connections           — total connections
// hikaricp.connections.active    — in-use connections
// hikaricp.connections.idle      — idle connections
// hikaricp.connections.pending   — threads waiting for connection
// hikaricp.connections.acquire   — time to acquire connection histogram
// hikaricp.connections.usage     — connection usage time histogram
// hikaricp.connections.creation  — connection creation time histogram

// Alert thresholds:
// hikaricp.connections.pending > 0 for sustained period → pool undersized
// hikaricp.connections.acquire p99 > connectionTimeout/2 → warning
// hikaricp.connections.active consistently at max → exhaustion imminent
```

```yaml
# Exposing pool metrics
management:
  endpoints:
    web:
      exposure:
        include: health,metrics,prometheus
  metrics:
    tags:
      application: ${spring.application.name}

# In application.yml for HikariCP to register with Micrometer:
spring:
  datasource:
    hikari:
      metrics-tracker-factory: com.zaxxer.hikari.metrics.micrometer.MicrometerMetricsTrackerFactory
```

---

## 5. Multi-Datasource Configuration

```java
// When you need to connect to multiple databases
@Configuration
public class MultipleDataSourceConfig {

    @Primary
    @Bean("primaryDataSource")
    @ConfigurationProperties("spring.datasource.primary.hikari")
    public DataSource primaryDataSource() {
        return DataSourceBuilder.create().type(HikariDataSource.class).build();
    }

    @Bean("auditDataSource")
    @ConfigurationProperties("spring.datasource.audit.hikari")
    public DataSource auditDataSource() {
        return DataSourceBuilder.create().type(HikariDataSource.class).build();
    }

    @Primary
    @Bean("primaryTransactionManager")
    public PlatformTransactionManager primaryTransactionManager(
            @Qualifier("primaryDataSource") DataSource dataSource) {
        return new DataSourceTransactionManager(dataSource);
    }

    @Bean("auditTransactionManager")
    public PlatformTransactionManager auditTransactionManager(
            @Qualifier("auditDataSource") DataSource dataSource) {
        return new DataSourceTransactionManager(dataSource);
    }
}

// Usage — specify which transaction manager to use
@Transactional("auditTransactionManager")
public void writeAuditLog(AuditEntry entry) {
    auditRepository.save(entry);
}
```

```yaml
spring:
  datasource:
    primary:
      url: jdbc:postgresql://primary-db:5432/payments
      username: app_user
      hikari:
        maximum-pool-size: 10
        pool-name: primary-pool
    audit:
      url: jdbc:postgresql://audit-db:5432/audit
      username: audit_user
      hikari:
        maximum-pool-size: 5
        pool-name: audit-pool
```

---

## 6. Read Replica Routing

Route read operations to a replica and write operations to the primary. Reduces primary load significantly — reads are often 80%+ of traffic.

```java
// Step 1: Define routing key
public enum DataSourceType {
    PRIMARY, REPLICA
}

public class DataSourceContextHolder {
    private static final ThreadLocal<DataSourceType> contextHolder =
        new ThreadLocal<>();

    public static void setDataSourceType(DataSourceType type) {
        contextHolder.set(type);
    }

    public static DataSourceType getDataSourceType() {
        return contextHolder.getOrDefault(DataSourceType.PRIMARY);
    }

    public static void clear() {
        contextHolder.remove();
    }
}

// Step 2: Implement AbstractRoutingDataSource
@Component
public class RoutingDataSource extends AbstractRoutingDataSource {

    @Override
    protected Object determineCurrentLookupKey() {
        return DataSourceContextHolder.getDataSourceType();
    }
}

// Step 3: Configure both data sources
@Configuration
public class DataSourceConfig {

    @Bean
    @ConfigurationProperties("spring.datasource.primary.hikari")
    public DataSource primaryDataSource() {
        return DataSourceBuilder.create().type(HikariDataSource.class).build();
    }

    @Bean
    @ConfigurationProperties("spring.datasource.replica.hikari")
    public DataSource replicaDataSource() {
        return DataSourceBuilder.create().type(HikariDataSource.class).build();
    }

    @Primary
    @Bean
    public DataSource routingDataSource(
            @Qualifier("primaryDataSource") DataSource primary,
            @Qualifier("replicaDataSource") DataSource replica) {

        RoutingDataSource routingDataSource = new RoutingDataSource();
        Map<Object, Object> dataSources = new HashMap<>();
        dataSources.put(DataSourceType.PRIMARY, primary);
        dataSources.put(DataSourceType.REPLICA, replica);
        routingDataSource.setTargetDataSources(dataSources);
        routingDataSource.setDefaultTargetDataSource(primary);
        return routingDataSource;
    }
}

// Step 4: AOP aspect to route reads/writes
@Aspect
@Component
@Order(1) // must run before @Transactional aspect
public class ReadReplicaRoutingAspect {

    // Route read-only transactions to replica
    @Around("@annotation(transactional)")
    public Object routeToReplica(ProceedingJoinPoint pjp,
                                  org.springframework.transaction.annotation.Transactional transactional)
            throws Throwable {

        boolean isReadOnly = transactional.readOnly();

        if (isReadOnly) {
            DataSourceContextHolder.setDataSourceType(DataSourceType.REPLICA);
        } else {
            DataSourceContextHolder.setDataSourceType(DataSourceType.PRIMARY);
        }

        try {
            return pjp.proceed();
        } finally {
            DataSourceContextHolder.clear(); // ALWAYS clear ThreadLocal
        }
    }
}

// Step 5: Mark read-only service methods
@Transactional(readOnly = true)  // routes to REPLICA automatically
public Page<Order> findOrders(Pageable pageable) {
    return orderRepository.findAll(pageable);
}

@Transactional  // routes to PRIMARY (readOnly=false by default)
public Order createOrder(OrderRequest req) {
    return orderRepository.save(new Order(req));
}
```

> [!WARNING]
> Replica lag is real. If you write to primary and immediately read from replica, the read may return stale data. The `AbstractRoutingDataSource` approach routes reads to replica regardless of lag. For operations where you need read-your-own-writes consistency (e.g., immediately after creating an order, show the order details), route that read to primary. Use `@Transactional(readOnly = false)` or explicit routing for such cases.

---

## 7. Real Interview Questions

<details>
<summary><strong>Q1: How would you size a HikariCP pool for a Spring Boot service that handles 500 concurrent users?</strong></summary>

This requires understanding what "concurrent users" actually means for database connection usage:

1. **Measure actual connection hold time:** Profile the service. How long does the average request hold a DB connection? If requests are 200ms total but DB queries take 20ms, the connection is held for only 10% of the request duration.

2. **Calculate effective concurrency:**
   `DB connections needed = concurrent users × (DB time / total request time)`
   `500 × (20ms / 200ms) = 50 connections`

3. **Factor in DB limits:** If PostgreSQL has `max_connections = 200` and you have 4 instances:
   `Per instance = 200 / 4 = 50 connections` — this aligns

4. **Start with `maximumPoolSize = 20-25`** for a typical service and load test. Watch `hikaricp.connections.pending` metric. If threads queue waiting for connections, increase. If pool utilization stays below 50%, decrease.

5. **Never set pool size = thread pool size.** A service with a 200-thread Tomcat pool does not need 200 DB connections — most requests don't hold connections simultaneously.

The right answer involves measurement, not a formula alone.

</details>

<details>
<summary><strong>Q2: How do you detect and diagnose a connection leak in production?</strong></summary>

**Detection:**
1. `hikaricp.connections.active` metric trends upward over time and never decreases to match traffic — connections are being acquired but not returned
2. `hikaricp.connections.pending` increases — pool is full and threads are waiting
3. Eventually `ConnectionTimeoutException` appears in logs
4. Heap dumps may show connections accumulating

**Diagnosis:**
1. Enable `leakDetectionThreshold: 30000` in staging — HikariCP logs stack trace of where the leaked connection was acquired
2. Review stack trace — find the code that acquired the connection but didn't return it
3. Common patterns: unclosed `ResultSet`/`Statement`/`Connection` outside of try-with-resources; `@Transactional` method that throws an unhandled exception after connection acquisition but before Spring's proxy can return it (shouldn't happen but check); long-running threads that hold connections without doing work

**Common causes I've seen:**
- Direct JDBC code without try-with-resources
- `@Async` method acquiring a connection outside transaction management
- Test setup that creates connections without cleanup
- Manual `EntityManager` management without `close()`

**Fix:** Always use `try-with-resources` for JDBC resources. Let Spring `@Transactional` manage connection lifecycle. Enable `leakDetectionThreshold` in non-production environments permanently.

</details>

<details>
<summary><strong>Q3: What happens if maximumPoolSize is set lower than the number of concurrent requests?</strong></summary>

Threads that need a database connection but find all pool connections in use will wait up to `connectionTimeout` milliseconds. If a connection doesn't become available within that time, `ConnectionTimeoutException` is thrown, the request fails with a 500 error.

If `connectionTimeout` is 30 seconds (the default), under extreme pool exhaustion, your API might hang for 30 seconds before returning 500 to users. This is why `connectionTimeout` should be set to 3-5 seconds for interactive APIs — fail fast is better than a 30-second hang.

Cascading effect: if 200 threads are each waiting 5 seconds for a connection, your thread pool may exhaust (Tomcat's default is 200 threads). Now even requests that don't need DB connections start timing out because no threads are available to serve them. A DB connection pool problem cascades into complete service unavailability.

Prevention: monitor `hikaricp.connections.pending` and alert before it reaches sustained > 0.

</details>

<details>
<summary><strong>Q4: Why must maxLifetime be less than the database's connection timeout?</strong></summary>

Database servers can close inactive connections after a configurable timeout:
- MySQL: `wait_timeout` (default 8 hours)
- PostgreSQL: no default, but configurable via `tcp_keepalives_idle`, firewalls can close connections

If `maxLifetime` is longer than the DB's timeout, the DB closes the connection on its side. The next time HikariCP tries to use that connection (it thinks it's valid), the query fails with a "connection reset" or "broken pipe" error.

HikariCP retires connections at `maxLifetime` and creates fresh ones. By setting `maxLifetime` shorter than the DB timeout, you ensure HikariCP proactively replaces connections before the DB silently closes them.

Additionally, `keepaliveTime` sends a keepalive query (or uses TCP keepalive) to idle connections before they go past the DB's timeout. Both settings work together:
- `maxLifetime` = hard limit on connection age
- `keepaliveTime` = prevents DB from timing out connections that haven't been used in a while

</details>

<details>
<summary><strong>Q5: How does AbstractRoutingDataSource handle replica lag?</strong></summary>

`AbstractRoutingDataSource` routes requests to a datasource based on a routing key (usually from a `ThreadLocal`). It has no awareness of replica lag — it simply sends the query to whichever datasource was selected.

Replica lag means the replica is behind the primary by some amount (milliseconds to seconds depending on network and write load). If you write to primary and immediately route a read to the replica, you may not see your write.

**Solutions:**

1. **Read-your-own-writes consistency:** For operations that require seeing the write just made (e.g., create order → redirect to order detail page), route the post-write read to primary. Annotate with `@Transactional(readOnly = false)` or use explicit `DataSourceContextHolder.setDataSourceType(PRIMARY)`.

2. **Session tracking:** Track whether the current user's session has had any recent writes. If yes, route reads to primary until replica catches up. Complex to implement correctly.

3. **Tolerate eventual consistency:** For analytics reads, dashboards, reports — replica lag of seconds is fine. Route these to replica and document the eventual consistency guarantee.

4. **Monitor replica lag:** Alert when replica lag exceeds acceptable threshold (e.g., 5 seconds for most apps, 500ms for financial data). If lag is high, route all reads to primary temporarily.

In production, the routing decision is often: writes → primary, reads that need consistency → primary, analytical/dashboard reads → replica.

</details>

<details>
<summary><strong>Q6: Your service is getting ConnectionTimeoutException under load. Walk me through diagnosis and resolution.</strong></summary>

**Immediate triage:**

1. Check current pool state: `GET /actuator/metrics/hikaricp.connections.active` — is it at max?
2. Check pending threads: `GET /actuator/metrics/hikaricp.connections.pending` — how many waiting?
3. Check if DB is slow: `hikaricp.connections.usage` histogram — are connections being held for longer than usual?

**Possible root causes and fixes:**

**Root cause 1: Pool too small for the load**
Fix: Increase `maximumPoolSize`. But first verify DB can handle more connections. Consider PgBouncer if PostgreSQL max_connections is the bottleneck.

**Root cause 2: Slow DB queries holding connections longer**
A normally fast query suddenly takes 5s due to missing index or lock contention. Connections held 100x longer → pool exhausts at 1/100th normal traffic.
Fix: Identify slow queries via DB slow query log. Fix the query/index.

**Root cause 3: Lock contention in DB**
Transactions holding row-level locks causing other transactions to wait → connections held waiting for locks.
Fix: Identify blocking queries in DB (`pg_stat_activity`, `SHOW PROCESSLIST`). Reduce transaction scope, optimize locking strategy.

**Root cause 4: Connection leak**
Some code path acquiring connections without returning.
Enable `leakDetectionThreshold`, find the stack trace, fix the leak.

**Root cause 5: Misconfigured connectionTimeout**
30 second timeout (default) causes threads to hold Tomcat thread pool slots while waiting → cascading failure.
Fix: Set `connectionTimeout: 5000` — fail fast, free up Tomcat threads quickly.

</details>

---

## 8. Revision Cheatsheet

```
WHY POOLS EXIST
  Connection creation = 20-50ms (TCP + TLS + DB auth + session init)
  Pool creates connections upfront, reuses them
  Each connection uses ~8MB RAM on DB server — limits total connections

HIKARACP KEY PARAMETERS
  maximum-pool-size: hard cap on total connections
  minimum-idle: maintained idle connections (= max for fixed-size pool)
  connection-timeout: max wait for connection (default 30s → set 3-5s for APIs)
  max-lifetime: max connection age → must be < DB wait_timeout
  keepalive-time: ping idle connections to prevent DB-side timeout
  leak-detection-threshold: warn if connection held > N ms (dev/staging only)

POOL SIZING
  Don't size based on thread count
  Size based on: concurrent users × (DB time / total request time)
  Start with 10-20, load test, watch hikaricp.connections.pending
  More connections ≠ faster (DB cache thrashing beyond optimal point)
  Factor in DB max_connections / number of instances

POOL EXHAUSTION SYMPTOMS + CAUSES
  Symptom: ConnectionTimeoutException under load
  Cause 1: pool too small → increase maximumPoolSize
  Cause 2: slow queries holding connections → fix queries
  Cause 3: lock contention → reduce transaction scope
  Cause 4: connection leak → enable leakDetectionThreshold
  Cause 5: connectionTimeout too long → fail fast, free Tomcat threads

CONNECTION LEAK DETECTION
  leakDetectionThreshold: 30000 (enable in dev/staging)
  Logs stack trace of where leaked connection was acquired
  Common cause: direct JDBC without try-with-resources
  Fix: always try-with-resources, let Spring @Transactional manage lifecycle

READ REPLICA ROUTING
  AbstractRoutingDataSource → routes based on ThreadLocal key
  @Transactional(readOnly=true) → route to REPLICA
  @Transactional → route to PRIMARY (default)
  Critical: replica lag! post-write reads need PRIMARY
  Always clear ThreadLocal in finally block

MULTI-DATASOURCE
  Multiple HikariCP pools → separate @Bean definitions
  Separate @PlatformTransactionManager per datasource
  @Transactional("specificTxManager") to select which datasource

HIKARACP VS ALTERNATIVES
  HikariCP: fastest — Spring Boot default
  Tomcat JDBC: 1.5x slower — was Spring Boot default pre-2.0
  C3P0: 5x+ slower — legacy only
  DBCP2: 2x slower — acceptable alternative

MONITOR THESE METRICS
  hikaricp.connections.active / max (utilization)
  hikaricp.connections.pending (alert > 0 sustained)
  hikaricp.connections.acquire (p99 latency for getting connection)
  hikaricp.connections.usage (time connection held — find slow queries)
```

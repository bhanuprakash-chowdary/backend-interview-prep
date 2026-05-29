# Spring Boot / JPA / Security — Rapid Revision Cheatsheet

> [!TIP]
> **Spring is the deepest topic in backend interviews.** The questions that separate 20 LPA candidates from 28 LPA candidates are: transaction edge cases, proxy mechanisms, and Spring Security internals. Know these cold.

---

## 1. Spring Bean Lifecycle

```
Container Startup
       │
       ▼
┌──────────────────┐
│ BeanDefinition   │  ← XML / @Component / @Bean / @Configuration
│ Registration     │
└──────────┬───────┘
           │
           ▼
┌──────────────────┐
│ BeanFactory      │  ← Resolves dependencies, checks for circular deps
│ PostProcessor    │  ← BeanFactoryPostProcessor.postProcessBeanFactory()
└──────────┬───────┘
           │
           ▼
┌──────────────────┐
│ Instantiation    │  ← Constructor called
└──────────┬───────┘
           │
           ▼
┌──────────────────┐
│ Dependency       │  ← @Autowired fields/setters injected
│ Injection        │
└──────────┬───────┘
           │
           ▼
┌──────────────────┐
│ Aware Interfaces │  ← setBeanName(), setApplicationContext(), etc.
└──────────┬───────┘
           │
           ▼
┌──────────────────┐
│ BeanPostProcessor│  ← postProcessBeforeInitialization()
│ (before init)    │  ← This is where @Transactional proxy is created
└──────────┬───────┘
           │
           ▼
┌──────────────────┐
│ Initialization   │  ← @PostConstruct → afterPropertiesSet() → init-method
└──────────┬───────┘
           │
           ▼
┌──────────────────┐
│ BeanPostProcessor│  ← postProcessAfterInitialization()
│ (after init)     │  ← AOP proxy wrapping happens here
└──────────┬───────┘
           │
           ▼
   ┌───────────────┐
   │  BEAN READY   │  ← Used by application
   └───────┬───────┘
           │  Context shutdown
           ▼
┌──────────────────┐
│ Destruction      │  ← @PreDestroy → destroy() → destroy-method
└──────────────────┘
```

**Key Extension Points:**

| Interface/Annotation | When Called | Use For |
|---------------------|-------------|---------|
| `BeanFactoryPostProcessor` | Before bean creation | Modify bean definitions |
| `BeanPostProcessor` | Before/after init for every bean | AOP proxy creation |
| `@PostConstruct` | After injection, before use | Data initialization, validation |
| `InitializingBean.afterPropertiesSet()` | After `@PostConstruct` | Same, framework style |
| `@PreDestroy` | Before context shutdown | Close connections, flush buffers |
| `ApplicationListener<ContextRefreshedEvent>` | After full context ready | Warmup tasks |
| `SmartLifecycle` | Ordered startup/shutdown | Service orchestration |

---

## 2. Transaction Propagation Quick Reference

| Propagation | Has Existing Transaction | No Existing Transaction | Use Case |
|-------------|------------------------|------------------------|----------|
| **REQUIRED** (default) | Joins existing | Creates new | Standard service methods |
| **REQUIRES_NEW** | Suspends existing, creates new | Creates new | Audit logging, independent ops |
| **NESTED** | Creates savepoint within existing | Creates new | Partial rollback scenarios |
| **SUPPORTS** | Joins existing | Runs non-transactionally | Read-only optional TX |
| **NOT_SUPPORTED** | Suspends existing | Runs non-transactionally | Long-running non-TX ops |
| **MANDATORY** | Joins existing | Throws exception | Must be called within TX |
| **NEVER** | Throws exception | Runs non-transactionally | Must NOT be in TX |

**Rollback Rules:**
```java
@Transactional(rollbackFor = Exception.class)        // rollback on ALL exceptions
@Transactional(noRollbackFor = BusinessException.class) // don't rollback on this
// DEFAULT: rollbacks on RuntimeException and Error ONLY — checked exceptions do NOT rollback
```

---

## 3. Transaction Common Mistakes

- **Self-invocation proxy bypass:** `this.someMethod()` bypasses the AOP proxy — `@Transactional` on the called method has NO effect. Fix: inject `ApplicationContext` and call `context.getBean(this.getClass()).someMethod()` or restructure into separate beans.
- **Private method `@Transactional`:** Spring AOP cannot proxy private methods — annotation is silently ignored. Must be `public` (or at minimum package-private with AspectJ weaving).
- **Checked exceptions don't rollback by default:** `@Transactional` only rolls back on `RuntimeException` and `Error`. Add `rollbackFor = Exception.class` or throw an unchecked exception.
- **Wrong proxy type:** Interface-based proxy requires the field to be declared as the interface type. `@Autowired ConcreteServiceImpl svc` on a `@Transactional`-enhanced class can break proxy injection.
- **Transaction scope too wide:** Opening a transaction before a long external API call holds a DB connection — pool exhaustion. Separate IO from DB operations.
- **Lazy loading outside transaction:** Accessing `@OneToMany(fetch=LAZY)` collection after the transaction closes → `LazyInitializationException`. Fix: eager fetch, DTO projection, or `@Transactional` on the calling layer.
- **Nested REQUIRED in same class:** Same self-invocation issue — calling another `@Transactional REQUIRED` method on `this` uses the same transaction, not a new one, even though the outer method already has one.
- **`@Transactional` on `@Configuration` class:** Unexpected behavior — prefer transactional annotations on service beans, not config classes.

---

## 4. Spring Security Filter Chain Order

```
Incoming Request
       │
       ▼
 1. SecurityContextPersistenceFilter    ← Loads SecurityContext from session
 2. WebAsyncManagerIntegrationFilter    ← Propagates security to async threads
 3. HeaderWriterFilter                  ← Adds X-Frame-Options, HSTS, etc.
 4. CorsFilter                          ← CORS preflight handling
 5. CsrfFilter                          ← CSRF token validation (POST/PUT/DELETE)
 6. LogoutFilter                        ← Processes /logout endpoint
 7. UsernamePasswordAuthenticationFilter ← Form login authentication
 8. BasicAuthenticationFilter           ← HTTP Basic auth header
 9. RequestCacheAwareFilter             ← Restores saved request after auth
10. SecurityContextHolderAwareRequestFilter ← Servlet API security methods
11. AnonymousAuthenticationFilter       ← Sets anonymous auth if none exists
12. SessionManagementFilter             ← Session fixation protection
13. ExceptionTranslationFilter          ← Converts security exceptions to HTTP responses
14. FilterSecurityInterceptor           ← Access control decision (final gatekeeper)
       │
       ▼
   Your Controller
```

> [!NOTE]
> **JWT Filter placement:** A custom `JwtAuthenticationFilter` typically extends `OncePerRequestFilter` and is added before `UsernamePasswordAuthenticationFilter` using `addFilterBefore()`. It parses the token, creates an `Authentication` object, and sets it on `SecurityContextHolder`.

---

## 5. JWT Claims Reference

| Claim | Full Name | Example Value | Purpose |
|-------|-----------|---------------|---------|
| `iss` | Issuer | `"auth.myapp.com"` | Who issued the token |
| `sub` | Subject | `"user-uuid-123"` | Who the token is about |
| `aud` | Audience | `"api.myapp.com"` | Who the token is for |
| `exp` | Expiration Time | `1699900000` (epoch) | Token validity end |
| `nbf` | Not Before | `1699800000` (epoch) | Token validity start |
| `iat` | Issued At | `1699800000` (epoch) | Token creation time |
| `jti` | JWT ID | `"uuid-v4-string"` | Unique token ID (for blacklisting) |
| `roles` | Custom: Roles | `["ROLE_USER","ROLE_ADMIN"]` | Authorization roles |
| `scope` | Custom: Scope | `"read:payments write:orders"` | OAuth2 scopes |

**Header fields:** `alg` (HS256, RS256, ES256), `typ` ("JWT"), `kid` (Key ID for RS256 rotation)

> [!WARNING]
> **Never store sensitive data in JWT claims.** JWT payload is Base64-encoded, NOT encrypted — anyone with the token can decode and read claims. Use opaque tokens + server-side session for sensitive data.

---

## 6. JPA Entity States

```
  new MyEntity()
        │
        ▼
  ┌──────────┐     em.persist()    ┌──────────────┐
  │ TRANSIENT│ ──────────────────► │   MANAGED    │
  └──────────┘                     │  (Persistent)│
                                   └──────┬───────┘
        ▲                                 │           │
        │                      em.detach()│           │ TX commit /
        │                      em.clear() │           │ em.flush()
        │                                 ▼           ▼
        │                          ┌──────────┐   ┌────────┐
        │    em.merge() ◄─────────│ DETACHED │   │  DB    │
        │                          └──────────┘   └────────┘
        │
        │ em.remove() on MANAGED
        ▼
  ┌──────────┐     TX commit      Deleted from DB
  │ REMOVED  │ ──────────────►
  └──────────┘
```

| State | In Persistence Context? | Tracked for changes? | Has DB row? |
|-------|------------------------|---------------------|-------------|
| **Transient** | No | No | No |
| **Managed** | Yes | Yes (dirty checking) | Possibly (after flush) |
| **Detached** | No | No | Yes |
| **Removed** | Yes | N/A (scheduled delete) | Yes (until flush) |

---

## 7. Fetch Strategies

| Aspect | LAZY | EAGER |
|--------|------|-------|
| **Loading time** | On first access of collection | With parent entity |
| **Default for** | `@OneToMany`, `@ManyToMany` | `@ManyToOne`, `@OneToOne` |
| **Risk** | `LazyInitializationException` outside TX | N+1 if accessed for all parents |
| **Use when** | Collection rarely needed | Relationship always needed |
| **Override method** | `JOIN FETCH` in JPQL / `EntityGraph` | Use `FetchType.LAZY` to opt out |
| **Performance** | Better for write-heavy, selective read | Better for always-needed small refs |

---

## 8. N+1 Solutions

| Solution | How It Works | Downside |
|----------|-------------|----------|
| **JOIN FETCH (JPQL)** | `SELECT o FROM Order o JOIN FETCH o.items` | Cartesian product risk with multiple collections |
| **`@EntityGraph`** | `@EntityGraph(attributePaths = {"items", "customer"})` | Defined on repository method; same Cartesian risk |
| **Batch Size** | `@BatchSize(size = 20)` on collection | Still N/20 queries; not a complete fix |
| **DTO Projection** | JPQL/native query selects only needed columns into DTO | Cannot modify entities; needs separate write flow |
| **Hypersistence `FetchMode.SUBSELECT`** | Loads all collections via subselect | Large subselect; works only for 2-level |
| **Spring Data Specification** | Programmatic join fetch in criteria | Complex for multi-level |

> [!TIP]
> **Best practice for REST APIs:** Use DTO projections by default. Only use entity fetch for operations that require mutation. This eliminates N+1 structurally.

---

## 9. HikariCP Key Configuration

| Config | Default | Recommended (production) | Why |
|--------|---------|--------------------------|-----|
| `maximumPoolSize` | 10 | CPU cores × 2 (or load test) | Too high → thread contention; too low → queue buildup |
| `minimumIdle` | = maximumPoolSize | = maximumPoolSize | Prevents connection teardown/creation overhead |
| `connectionTimeout` | 30000 (30s) | 3000–5000 (3-5s) | Fail fast; don't queue indefinitely |
| `idleTimeout` | 600000 (10min) | 600000 | Time before idle connections removed |
| `maxLifetime` | 1800000 (30min) | 1800000 | Must be less than DB `wait_timeout` |
| `keepaliveTime` | 0 (disabled) | 60000 (1min) | Prevent stale connections being dropped by AWS RDS/proxy |
| `validationTimeout` | 5000 | 3000 | Timeout for connection test query |
| `leakDetectionThreshold` | 0 (disabled) | 10000 (dev only) | Log if connection held > 10s |
| `connectionTestQuery` | Auto (JDBC4) | `SELECT 1` | Explicit for older drivers |

> [!WARNING]
> **Pool sizing anti-pattern:** Setting `maximumPoolSize=100` on a service with 200ms avg query time at 50 rps requires only 10 connections. Oversized pools increase lock contention in the DB. **Formula:** `pool_size = (core_count * 2) + effective_spindle_count`

---

## 10. Top 20 Spring Interview One-Liners

| # | Question | Answer |
|---|----------|--------|
| 1 | What is Spring's IoC container? | A container that manages object creation, wiring, and lifecycle — you declare what you need, Spring provides it (Inversion of Control). |
| 2 | Difference between `@Component`, `@Service`, `@Repository`? | All are `@Component` aliases — semantically different; `@Repository` adds PersistenceExceptionTranslation; `@Service` has no extra behavior. |
| 3 | What is a Spring proxy? | Spring wraps beans in JDK dynamic proxy (interface-based) or CGLIB proxy (class-based) to add cross-cutting concerns like transactions and caching. |
| 4 | When does CGLIB proxy vs JDK proxy get used? | JDK proxy when bean implements an interface; CGLIB when it doesn't. Since Spring Boot 2.0, CGLIB is default even with interfaces (`proxyTargetClass=true`). |
| 5 | What is `@Lazy`? | Defers bean creation until first use — reduces startup time; breaks circular dep detection; use sparingly. |
| 6 | What is circular dependency? | Bean A needs B, B needs A — Spring can handle setter/field injection cycles but NOT constructor injection cycles (throws `BeanCurrentlyInCreationException`). |
| 7 | What does `@Transactional` actually do? | Creates an AOP proxy that begins a transaction before the method call and commits/rolls back after — uses `PlatformTransactionManager`. |
| 8 | What is Spring's `@Cacheable`? | AOP-based method caching — first call executes method and stores result by key; subsequent calls with same key return cached value. |
| 9 | What is the difference between `@SpringBootTest` and `@WebMvcTest`? | `@SpringBootTest` loads the full application context; `@WebMvcTest` loads only the web layer (controllers, filters) — faster for unit testing controllers. |
| 10 | What is a `CommandLineRunner` vs `ApplicationRunner`? | Both run after context startup; `ApplicationRunner` receives `ApplicationArguments` (parsed); `CommandLineRunner` receives raw `String[]`. |
| 11 | How does Spring Data repository work under the hood? | Spring generates a proxy implementation of the repository interface at startup — query methods are parsed from method names into JPQL. |
| 12 | What is `@EntityGraph`? | Annotation on a repository method that overrides the default fetch plan for that query — prevents N+1 without JOIN FETCH in JPQL. |
| 13 | What is the difference between `save()` and `saveAndFlush()`? | `save()` schedules the SQL (may batch); `saveAndFlush()` immediately executes SQL to the DB — use when you need ID or need ordering within a TX. |
| 14 | What is `@Async` and its pitfall? | Runs method in a separate thread pool; pitfall: same self-invocation proxy bypass as `@Transactional` — calling `this.asyncMethod()` runs synchronously. |
| 15 | What is Spring's `@ConditionalOnProperty`? | Conditionally creates a bean based on a property value — used for feature flags and environment-specific beans. |
| 16 | What is `@Profile`? | Creates beans only when a specific Spring profile is active — used for environment-specific config (dev, staging, prod). |
| 17 | What is the difference between `@RequestParam` and `@PathVariable`? | `@PathVariable` extracts from URI template (`/user/{id}`); `@RequestParam` extracts from query string (`?id=123`). |
| 18 | What is `WebClient` vs `RestTemplate`? | `WebClient` is reactive/non-blocking (Spring WebFlux); `RestTemplate` is synchronous/blocking — `RestTemplate` deprecated in Spring 5.x, use `WebClient` or `RestClient`. |
| 19 | What is Spring Actuator? | Exposes production-ready endpoints: health, metrics, env, beans, loggers — integrate with Prometheus via `/actuator/prometheus`. |
| 20 | What is `@ConfigurationProperties`? | Binds a group of properties with a common prefix to a strongly-typed POJO — cleaner than multiple `@Value` annotations. |

---

## 11. AOP Terminology Quick Reference

| Term | Definition | Example |
|------|-----------|---------|
| **Aspect** | A class encapsulating cross-cutting logic | `TransactionAspect`, `LoggingAspect` |
| **Advice** | The actual code to execute | The method body in the aspect |
| **JoinPoint** | A point in execution where advice CAN apply | Any method call in Spring AOP |
| **Pointcut** | Expression selecting which JoinPoints to intercept | `@annotation(Transactional)`, `execution(* com.app.service.*.*(..))` |
| **Target** | The original bean being proxied | `OrderService` (unwrapped) |
| **Proxy** | The wrapper object with advice injected | CGLIB-generated subclass |
| **Weaving** | Process of applying aspects to targets | Compile-time (AspectJ) or runtime (Spring AOP proxy) |
| **`@Before`** | Runs BEFORE the join point | Logging, auth check |
| **`@After`** | Runs AFTER join point (regardless of outcome) | Cleanup |
| **`@AfterReturning`** | Runs after successful return | Audit success |
| **`@AfterThrowing`** | Runs after exception thrown | Error logging |
| **`@Around`** | Wraps entire execution; must call `proceed()` | Timing, transactions, caching |

```java
@Around("@annotation(Timed)")
public Object measureTime(ProceedingJoinPoint pjp) throws Throwable {
    long start = System.currentTimeMillis();
    try {
        return pjp.proceed();  // Call original method
    } finally {
        long elapsed = System.currentTimeMillis() - start;
        log.info("{} took {}ms", pjp.getSignature().getName(), elapsed);
    }
}
```

> [!NOTE]
> **Spring AOP vs AspectJ:** Spring AOP only works on Spring-managed beans, only at method execution, and only via proxies. AspectJ can intercept constructors, field access, and non-Spring objects — but requires compile-time or load-time weaving.

---

*Last updated: Pre-interview revision. Cross-reference with `01-java-cheatsheet.md` for threading primitives.*

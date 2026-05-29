# Spring Boot Internals — Deep Dive

> [!WARNING]
> This is the topic where senior candidates get separated from mid-level ones. If you can only explain Spring in terms of annotations, you will fail at Razorpay and CRED. You need to explain the runtime model.

---

## 1. ApplicationContext vs BeanFactory

### The Hierarchy

```
BeanFactory (interface)
    └── HierarchicalBeanFactory
            └── ListableBeanFactory
                    └── ApplicationContext (interface)
                            ├── ConfigurableApplicationContext
                            │       └── AbstractApplicationContext
                            │               ├── AnnotationConfigApplicationContext
                            │               └── GenericWebApplicationContext
                            └── WebApplicationContext
```

### Comparison Table

| Feature | BeanFactory | ApplicationContext |
|---------|-------------|-------------------|
| Bean instantiation | Lazy (on first `getBean()`) | Eager by default for singletons |
| Internationalization (i18n) | No | Yes (`MessageSource`) |
| Event propagation | No | Yes (`ApplicationEventPublisher`) |
| AOP integration | Manual | Automatic (`BeanPostProcessor`) |
| `@Autowired` support | No (without plugin) | Yes (built-in) |
| Resource loading | No | Yes (`ResourceLoader`) |
| Environment abstraction | No | Yes (`Environment`) |
| Use in production | Almost never | Always |

> [!NOTE]
> `BeanFactory` is the low-level contract. `ApplicationContext` is what Spring Boot starts — it is a `BeanFactory` **plus** enterprise services. You will never use raw `BeanFactory` in production code.

**When you encounter each:**
- `BeanFactory` — typically in very early boot phases, or in legacy test setups
- `AnnotationConfigApplicationContext` — standalone Spring apps, unit tests
- `AnnotationConfigServletWebServerApplicationContext` — what Spring Boot's `SpringApplication.run()` actually creates for web apps

---

## 2. Bean Lifecycle — Full Phase Breakdown

### ASCII Lifecycle Diagram

```
new ClassName()
        │
        ▼
[1] Instantiation
        │  (via constructor — constructor injection happens here)
        ▼
[2] Populate Properties
        │  (@Autowired fields, setter injection)
        ▼
[3] BeanNameAware.setBeanName(String name)
        │
        ▼
[4] BeanFactoryAware.setBeanFactory(BeanFactory bf)
        │
        ▼
[5] ApplicationContextAware.setApplicationContext(ApplicationContext ctx)
        │
        ▼
[6] BeanPostProcessor.postProcessBeforeInitialization()
        │  (runs for EVERY bean — key: this is where @Autowired processing, AOP proxying setup can happen)
        ▼
[7] @PostConstruct method
        │
        ▼
[8] InitializingBean.afterPropertiesSet()
        │
        ▼
[9] @Bean(initMethod = "...") custom init method
        │
        ▼
[10] BeanPostProcessor.postProcessAfterInitialization()
        │  ← THIS IS WHERE AOP PROXY IS CREATED AND RETURNED
        ▼
[BEAN READY — stored in ApplicationContext singleton registry]
        │
        │  ... application runs ...
        │
        ▼
[11] @PreDestroy method
        │
        ▼
[12] DisposableBean.destroy()
        │
        ▼
[13] @Bean(destroyMethod = "...") custom destroy method
```

### Production-Relevant Phases

**Phase 6 & 10 — BeanPostProcessor** is where the magic lives:
- `AutowiredAnnotationBeanPostProcessor` processes `@Autowired`
- `CommonAnnotationBeanPostProcessor` processes `@PostConstruct`, `@PreDestroy`, `@Resource`
- `AnnotationAwareAspectJAutoProxyCreator` (in phase 10) wraps the bean in a CGLIB/JDK proxy if any AOP advisor matches

> [!WARNING]
> If your `BeanPostProcessor` itself has dependencies that require other `BeanPostProcessor`s to be initialized first, you get ordering problems and Spring will warn you. This is a real production issue with custom security or metrics infrastructure.

**Phase 7 — @PostConstruct** is for validation, caching warm-up, health checks after all dependencies are injected. The bean is fully initialized here but not yet proxied by AOP (phase 10 hasn't run). This means if you call `this.someMethod()` inside `@PostConstruct`, you bypass the proxy — critical for transactional methods.

---

## 3. @SpringBootApplication Internals

`@SpringBootApplication` is a meta-annotation composed of three annotations:

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@SpringBootConfiguration      // → @Configuration
@EnableAutoConfiguration      // → the magic
@ComponentScan                // → scans current package and subpackages
public @interface SpringBootApplication {}
```

### @EnableAutoConfiguration — How It Works

**Spring Boot 2.x (spring.factories)**

Spring loads `META-INF/spring.factories` from every jar on the classpath:
```
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
  org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration,\
  org.springframework.boot.autoconfigure.data.jpa.JpaRepositoriesAutoConfiguration,\
  ...
```

**Spring Boot 3.x (AutoConfiguration.imports)**

Replaced with `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` — one class per line, faster to parse.

### Condition Evaluation

Each auto-configuration class is decorated with conditions:

```java
@ConditionalOnClass(DataSource.class)        // only if DataSource is on classpath
@ConditionalOnMissingBean(DataSource.class)  // only if you haven't defined your own
@ConditionalOnProperty(name = "spring.datasource.url") // only if property present
@AutoConfigureAfter(JndiDataSourceAutoConfiguration.class) // ordering
public class DataSourceAutoConfiguration {
    // provides default DataSource bean
}
```

**Condition evaluation order:** Class conditions → Bean conditions → Property conditions → Resource conditions → Web conditions

> [!TIP]
> Run with `--debug` flag or set `logging.level.org.springframework.boot.autoconfigure=DEBUG` to see the auto-configuration report. This shows exactly which conditions passed and which were negative-matched. Invaluable for debugging why a bean was or wasn't created.

### Excluding Auto-Configuration

```java
@SpringBootApplication(exclude = {DataSourceAutoConfiguration.class})
// or
@SpringBootApplication(excludeName = {"org.springframework.boot.autoconfigure.mongo.MongoAutoConfiguration"})
// or in properties:
// spring.autoconfigure.exclude=org.springframework.boot.autoconfigure.mongo.MongoAutoConfiguration
```

---

## 4. Dependency Injection — Deep Dive

### Constructor vs Field vs Setter Injection

| Criterion | Constructor | Field (`@Autowired`) | Setter |
|-----------|-------------|---------------------|--------|
| Immutability | Yes — field can be `final` | No | No |
| Mandatory dependencies | Enforced at compile time | Silent null at runtime if missing | Optional |
| Testability | Instantiate with `new` in tests | Must use Spring context or reflection | Can call setter in tests |
| Circular dep detection | Fails fast at startup | Fails at runtime | Resolvable by Spring |
| Spring recommendation | **Preferred** | Discouraged | For optional deps only |
| Readability | Explicit contract | Hidden magic | Mixed |

**Why constructor injection wins in production:**

```java
// BAD — field injection
@Service
public class PaymentService {
    @Autowired
    private PaymentGateway gateway;  // null if Spring context not loaded
    // can't make final — mutable, not thread-safe
    // hidden dependency — you don't know what this class needs
}

// GOOD — constructor injection
@Service
public class PaymentService {
    private final PaymentGateway gateway;  // immutable, explicitly declared

    public PaymentService(PaymentGateway gateway) {  // no @Autowired needed (Spring 4.3+)
        this.gateway = gateway;
    }
}
```

### Circular Dependencies

Spring detects circular dependencies at container startup:
- **With constructor injection:** fails fast with `BeanCurrentlyInCreationException` — this is correct behavior, it means your design has a circular coupling
- **With field/setter injection:** Spring resolves by creating one bean first, then injecting the other after both are partially initialized (relies on the 3-level cache in `DefaultSingletonBeanRegistry`)

**The 3-level cache (singletonObjects, earlySingletonObjects, singletonFactories):**

```
singletonFactories   — bean factory lambda (pre-initialization)
earlySingletonObjects — partially constructed bean (for circular ref resolution)
singletonObjects      — fully initialized bean
```

**Breaking circular dependency with @Lazy:**

```java
@Service
public class ServiceA {
    private final ServiceB serviceB;

    public ServiceA(@Lazy ServiceB serviceB) {  // ServiceB injected as proxy, real init deferred
        this.serviceB = serviceB;
    }
}
```

`@Lazy` creates a proxy wrapper. The real `ServiceB` is not initialized until the first method call, breaking the circular creation dependency.

### Prototype Bean in Singleton — The Injection Trap

```java
// BROKEN — prototypeBean is injected once at singleton creation
// every call gets the SAME prototype instance
@Service
public class ReportService {
    @Autowired
    private ReportBuilder builder; // prototype scope — but only injected once!
}
```

**Correct solutions:**

```java
// Solution 1: @Lookup — Spring overrides this method to call getBean() each time
@Service
public abstract class ReportService {
    @Lookup
    protected abstract ReportBuilder createReportBuilder(); // Spring generates implementation

    public void generateReport() {
        ReportBuilder builder = createReportBuilder(); // fresh instance each time
    }
}

// Solution 2: ObjectProvider — lazy, type-safe lookup
@Service
public class ReportService {
    private final ObjectProvider<ReportBuilder> builderProvider;

    public ReportService(ObjectProvider<ReportBuilder> builderProvider) {
        this.builderProvider = builderProvider;
    }

    public void generateReport() {
        ReportBuilder builder = builderProvider.getObject(); // fresh instance
    }
}

// Solution 3: ApplicationContext.getBean() — works but couples to Spring API
@Service
public class ReportService implements ApplicationContextAware {
    private ApplicationContext ctx;

    public void generateReport() {
        ReportBuilder builder = ctx.getBean(ReportBuilder.class); // fresh instance
    }
}
```

---

## 5. Bean Scopes

| Scope | Lifecycle | Thread Safety | Use Case |
|-------|-----------|--------------|----------|
| `singleton` | One per ApplicationContext | Not thread-safe by default | Stateless services |
| `prototype` | New instance per `getBean()` | N/A | Stateful components, builders |
| `request` | One per HTTP request | Thread-safe (one thread per request) | Request-scoped data (user context) |
| `session` | One per HTTP session | Thread-safe per user | User preferences, shopping carts |
| `application` | One per ServletContext | Not thread-safe | App-wide shared state (rare) |
| `websocket` | One per WebSocket session | Thread-safe per connection | WebSocket session state |

### Thread Safety of Singleton Beans

Singleton beans are **not** thread-safe by default. They are safe only if they are **stateless**:

```java
// SAFE — stateless, all state in local variables or injected stateless deps
@Service
public class OrderService {
    private final OrderRepository repo; // also stateless

    public Order createOrder(OrderRequest req) {
        // all state is local to this invocation
        Order order = new Order(req);
        return repo.save(order);
    }
}

// DANGEROUS — mutable state on singleton
@Service
public class StatsBroken {
    private int requestCount = 0; // shared across threads — race condition!

    public void handleRequest() {
        requestCount++; // not atomic
    }
}

// FIX — use AtomicInteger or inject a request-scoped bean
@Service
public class StatsFixed {
    private final AtomicInteger requestCount = new AtomicInteger(0);

    public void handleRequest() {
        requestCount.incrementAndGet(); // atomic
    }
}
```

---

## 6. Spring Proxy Mechanism (AOP Proxy)

### JDK Dynamic Proxy vs CGLIB

| Aspect | JDK Dynamic Proxy | CGLIB Proxy |
|--------|-------------------|-------------|
| Mechanism | `java.lang.reflect.Proxy` | Bytecode generation (subclass) |
| Requirement | Target must implement interface | Works on any class |
| Performance | Slightly faster proxy creation | Slightly faster invocation (Spring 4+) |
| Limitations | Can only proxy interface methods | Cannot proxy `final` classes or methods |
| Spring Boot default | Used when interface present | Used when no interface |

```java
// JDK proxy used — OrderService implements OrderServiceInterface
@Service
public class OrderServiceImpl implements OrderServiceInterface {
    @Transactional
    public void placeOrder() { ... }
}
// Spring injects a JDK proxy for OrderServiceInterface

// CGLIB proxy used — no interface
@Service
public class OrderService {
    @Transactional
    public void placeOrder() { ... }
}
// Spring injects a CGLIB subclass of OrderService
```

> [!NOTE]
> Spring Boot 2+ uses CGLIB by default even when interfaces exist (`spring.aop.proxy-target-class=true` is the default). This changed from Spring 3 behavior.

### The Self-Invocation Problem

This is **the most commonly asked AOP question** at senior interviews:

```java
@Service
public class OrderService {

    @Transactional
    public void createOrderWithItems(OrderRequest req) {
        Order order = createOrder(req);      // ← PROBLEM: calls this.createOrder()
        createOrderItems(order, req.items()); // ← bypasses proxy entirely
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void createOrderItems(Order order, List<Item> items) {
        // This REQUIRES_NEW is SILENTLY IGNORED
        // The method runs in the SAME transaction as createOrderWithItems
    }
}
```

**Why it happens:** The proxy wraps the bean. External callers go through the proxy. But `this.createOrderItems()` is a direct Java method call that bypasses the proxy entirely. Spring never intercepts it. No transaction management occurs.

**Solutions:**

```java
// Solution 1: Self-injection (inject self as a bean)
@Service
public class OrderService {
    @Autowired
    @Lazy
    private OrderService self; // injects the proxy

    @Transactional
    public void createOrderWithItems(OrderRequest req) {
        Order order = createOrder(req);
        self.createOrderItems(order, req.items()); // goes through proxy
    }
}

// Solution 2: AopContext.currentProxy() — must enable exposeProxy=true
// In config: @EnableAspectJAutoProxy(exposeProxy = true)
@Service
public class OrderService {
    @Transactional
    public void createOrderWithItems(OrderRequest req) {
        Order order = createOrder(req);
        ((OrderService) AopContext.currentProxy()).createOrderItems(order, req.items());
    }
}

// Solution 3: Extract to separate bean (cleanest)
@Service
public class OrderService {
    private final OrderItemService orderItemService;
    // ...
    @Transactional
    public void createOrderWithItems(OrderRequest req) {
        Order order = createOrder(req);
        orderItemService.createOrderItems(order, req.items()); // separate bean = proxy works
    }
}
```

---

## 7. @Configuration vs @Component

### The CGLIB Proxy for @Configuration

```java
// @Configuration — full mode (CGLIB proxied)
@Configuration
public class AppConfig {
    @Bean
    public ServiceA serviceA() {
        return new ServiceA(serviceB()); // calls serviceB() method
    }

    @Bean
    public ServiceB serviceB() {
        return new ServiceB();
    }

    @Bean
    public ServiceC serviceC() {
        return new ServiceC(serviceB()); // also calls serviceB() method
    }
}
```

In **full mode** (`@Configuration`), `serviceB()` is intercepted by CGLIB. Even though it's called twice (from `serviceA()` and `serviceC()`), Spring intercepts each call and returns the **same singleton bean** from the context. `serviceB()` is only executed once.

```java
// @Component — lite mode (NOT proxied)
@Component
public class AppConfig {
    @Bean
    public ServiceA serviceA() {
        return new ServiceA(serviceB()); // calls serviceB() as plain Java method
    }

    @Bean
    public ServiceB serviceB() {
        return new ServiceB(); // new instance each time!
    }
}
```

In **lite mode** (`@Component`, or `@Configuration(proxyBeanMethods = false)`), `serviceB()` is a regular Java method call. If called twice, you get **two different instances**. This is faster (no CGLIB overhead) but requires you never to call `@Bean` methods directly from within the config class.

| Feature | Full Mode (`@Configuration`) | Lite Mode (`@Component`) |
|---------|------------------------------|--------------------------|
| CGLIB proxy | Yes | No |
| Inter-bean method calls | Returns singleton from context | New instance each call |
| Startup performance | Slightly slower | Faster |
| Risk of duplicate bean creation | None | High if you call `@Bean` methods |

---

## 8. ApplicationEventPublisher — Domain Events Pattern

```java
// Define a domain event
public record OrderPlacedEvent(String orderId, BigDecimal amount) {}

// Publish from service
@Service
public class OrderService {
    private final ApplicationEventPublisher eventPublisher;

    @Transactional
    public Order placeOrder(OrderRequest req) {
        Order order = orderRepository.save(new Order(req));
        eventPublisher.publishEvent(new OrderPlacedEvent(order.getId(), order.getAmount()));
        // By default, listener runs synchronously in SAME transaction
        return order;
    }
}

// Listen — runs synchronously in same transaction by default
@Component
public class OrderNotificationListener {
    @EventListener
    public void handleOrderPlaced(OrderPlacedEvent event) {
        // runs in same tx — if this throws, order is rolled back
        notificationService.sendConfirmation(event.orderId());
    }
}

// @TransactionalEventListener — runs AFTER commit
@Component
public class OrderAuditListener {
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void auditOrderPlaced(OrderPlacedEvent event) {
        // guaranteed to run only if the transaction committed
        // if transaction rolls back, this is NOT called
        auditRepository.log(event.orderId());
    }
}
```

> [!WARNING]
> `@TransactionalEventListener` with `AFTER_COMMIT` runs in a **new transaction** (Spring opens one for it). If you need the listener to participate in the original transaction, use plain `@EventListener`. If you need guaranteed execution after commit, use the Outbox pattern instead — `@TransactionalEventListener` has reliability limitations (process crash between commit and listener execution).

---

## 9. Spring Actuator

### Core Endpoints

| Endpoint | Purpose | Enabled by Default |
|----------|---------|-------------------|
| `/actuator/health` | Liveness + readiness probes | Yes |
| `/actuator/metrics` | Micrometer metrics | Yes (with Micrometer on classpath) |
| `/actuator/info` | App version, build info | Yes |
| `/actuator/env` | Environment properties | No (sensitive) |
| `/actuator/beans` | All registered beans | No |
| `/actuator/httptrace` | Last 100 HTTP traces | No |
| `/actuator/threaddump` | JVM thread dump | No |
| `/actuator/heapdump` | JVM heap dump | No |

### Custom Health Indicator

```java
@Component
public class PaymentGatewayHealthIndicator implements HealthIndicator {
    private final PaymentGatewayClient client;

    @Override
    public Health health() {
        try {
            GatewayStatus status = client.ping();
            if (status.isHealthy()) {
                return Health.up()
                    .withDetail("gateway", "Razorpay")
                    .withDetail("latency_ms", status.latencyMs())
                    .build();
            }
            return Health.down()
                .withDetail("reason", status.errorMessage())
                .build();
        } catch (Exception e) {
            return Health.down(e).build();
        }
    }
}
```

### Securing Actuator Endpoints

```java
@Configuration
public class ActuatorSecurityConfig {
    @Bean
    @Order(1)
    public SecurityFilterChain actuatorSecurity(HttpSecurity http) throws Exception {
        http
            .securityMatcher(EndpointRequest.toAnyEndpoint())
            .authorizeHttpRequests(auth -> auth
                .requestMatchers(EndpointRequest.to(HealthEndpoint.class, InfoEndpoint.class)).permitAll()
                .requestMatchers(EndpointRequest.toAnyEndpoint()).hasRole("ACTUATOR_ADMIN")
            )
            .httpBasic(Customizer.withDefaults());
        return http.build();
    }
}
```

```yaml
# application.yml — expose only necessary endpoints
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  endpoint:
    health:
      show-details: when-authorized  # don't expose internals to public
      probes:
        enabled: true  # /health/liveness and /health/readiness for Kubernetes
```

---

## 10. Environment and @Value

### PropertySource Hierarchy (highest to lowest priority)

```
1. Command-line arguments (--server.port=8081)
2. SPRING_APPLICATION_JSON environment variable
3. OS environment variables
4. JVM system properties (-Dserver.port=8081)
5. application-{profile}.yml (profile-specific)
6. application.yml / application.properties
7. @PropertySource annotations
8. Default properties
```

### @ConfigurationProperties vs @Value

| Aspect | `@Value` | `@ConfigurationProperties` |
|--------|----------|---------------------------|
| Binding | Single property | Whole prefix namespace |
| Type safety | Limited (SpEL) | Full (nested objects, lists, maps) |
| Validation | No | Yes (`@Validated` + JSR-303) |
| Refactoring safety | Poor (string keys) | Good (Java field names) |
| Relaxed binding | No | Yes (kebab-case, SCREAMING_SNAKE) |
| IDE support | Minimal | Full (with annotation processor) |

```java
// @ConfigurationProperties — the correct approach
@Configuration
@ConfigurationProperties(prefix = "payment")
@Validated
public class PaymentConfig {
    @NotNull
    private String gatewayUrl;

    @Min(1000) @Max(30000)
    private int timeoutMs = 5000;

    private RetryConfig retry = new RetryConfig();

    // getters/setters or record

    public static class RetryConfig {
        private int maxAttempts = 3;
        private long backoffMs = 1000;
        // getters/setters
    }
}
```

```yaml
payment:
  gateway-url: https://api.razorpay.com  # kebab-case maps to gatewayUrl
  timeout-ms: 10000
  retry:
    max-attempts: 5
    backoff-ms: 2000
```

---

## 11. Real Interview Questions

<details>
<summary><strong>Q1: Explain the difference between BeanFactory and ApplicationContext. When would you use BeanFactory?</strong></summary>

`BeanFactory` is the core IoC container providing basic bean creation and wiring. `ApplicationContext` extends `BeanFactory` and adds enterprise features: i18n, event publishing, resource loading, AOP integration, and environment abstraction.

You would **never** use raw `BeanFactory` in production. It exists as an abstraction layer. You might encounter it in `BeanPostProcessor` implementations where the `setBeanFactory()` callback provides a reference, but you'd cast to `ApplicationContext` if needed.

`BeanFactory` uses lazy instantiation of singletons; `ApplicationContext` pre-instantiates all non-lazy singletons at startup, which catches configuration errors immediately rather than at first use.

</details>

<details>
<summary><strong>Q2: What happens when you annotate a private method with @Transactional?</strong></summary>

Nothing. The annotation is silently ignored. Spring creates an AOP proxy that intercepts method calls. CGLIB works by creating a subclass — private methods cannot be overridden in a subclass, so the proxy cannot intercept them. JDK proxies can only proxy interface methods, which are inherently public.

There is no compilation or startup error. The method runs without transaction management. This is a known source of production bugs where a developer assumes a transaction is active and it isn't.

Fix: make the method at least package-private or protected if using CGLIB, but the recommended fix is to make all `@Transactional` methods public.

</details>

<details>
<summary><strong>Q3: How does Spring Boot auto-configuration actually work? Walk me through the exact mechanism.</strong></summary>

1. `@SpringBootApplication` includes `@EnableAutoConfiguration`
2. Spring Boot imports `AutoConfigurationImportSelector`
3. At context refresh, this selector reads all configuration class names from `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` (Spring Boot 3) or `spring.factories` (Spring Boot 2)
4. For each listed auto-configuration class, Spring evaluates the `@Conditional*` annotations
5. Classes whose conditions pass are loaded as `@Configuration` classes
6. The conditions run in order: `@ConditionalOnClass` first (cheapest check — classpath scan), then `@ConditionalOnMissingBean` (requires the bean definition registry to be queried), then `@ConditionalOnProperty`
7. Only the configurations that pass all conditions contribute beans to the context

The exclusion mechanism (`exclude` or `spring.autoconfigure.exclude`) removes those configuration classes before condition evaluation.

</details>

<details>
<summary><strong>Q4: Why does calling a @Transactional method from within the same class not work? What are your options?</strong></summary>

Spring's transaction management works through AOP proxies. When an external caller calls `orderService.createOrder()`, they call the proxy, which starts a transaction, delegates to the real bean, then commits. But when `createOrderWithItems()` calls `this.createOrder()` inside the same class, it's a direct Java call to `this` — not through the proxy. Spring's AOP interceptor never runs.

Three solutions:
1. **Self-injection with `@Lazy`** — inject the bean into itself, which gives you the proxy reference. Works but is code smell.
2. **`AopContext.currentProxy()`** — retrieve the proxy at runtime. Requires `@EnableAspectJAutoProxy(exposeProxy = true)`. Fragile.
3. **Extract to a separate bean** — the cleanest solution. Pull the transactional method into a different `@Service` class. External call goes through proxy automatically.

In production, always prefer option 3 as it improves cohesion and testability.

</details>

<details>
<summary><strong>Q5: What is the difference between @Configuration and @Component on a class that defines @Bean methods?</strong></summary>

`@Configuration` classes are proxied by CGLIB (full mode). When one `@Bean` method calls another `@Bean` method within the same `@Configuration` class, the call is intercepted by CGLIB, which returns the existing singleton bean from the context instead of creating a new instance. This ensures singleton semantics for beans wired through Java config.

`@Component` (or `@Configuration(proxyBeanMethods = false)`) runs in lite mode — no CGLIB proxy. Inter-bean method calls are plain Java calls that create new instances each time. If `serviceA()` and `serviceC()` both call `serviceB()`, you get two separate `ServiceB` instances. This can cause subtle wiring bugs.

**Lite mode is intentionally useful** for performance when you know your `@Bean` methods are never called from other `@Bean` methods in the same class.

</details>

<details>
<summary><strong>Q6: What is a BeanPostProcessor and how does it differ from BeanFactoryPostProcessor?</strong></summary>

`BeanPostProcessor` operates on **bean instances** after they are created. It has two hooks: `postProcessBeforeInitialization()` (before `@PostConstruct`) and `postProcessAfterInitialization()` (after `@PostConstruct`). This is where AOP proxies are created — `AnnotationAwareAspectJAutoProxyCreator` is a `BeanPostProcessor` that replaces your bean with a proxy in phase 10.

`BeanFactoryPostProcessor` operates on **bean definitions** (the metadata), not instances. It runs before any beans are instantiated. `PropertySourcesPlaceholderConfigurer` is a `BeanFactoryPostProcessor` — it resolves `${...}` placeholders in bean definitions before any bean is created.

Key rule: `BeanFactoryPostProcessor` → modifies configuration metadata. `BeanPostProcessor` → modifies bean instances.

</details>

<details>
<summary><strong>Q7: How does Spring resolve a prototype bean inside a singleton bean?</strong></summary>

By default, it doesn't. Field injection with `@Autowired` resolves the prototype bean once during singleton creation and injects the same instance forever. The prototype scope effectively becomes singleton-scoped.

Correct solutions in priority order:
1. **`ObjectProvider<T>`** — injected at construction time, calls `getObject()` at use time to get a fresh instance
2. **`@Lookup`** — Spring overrides the abstract/concrete method via CGLIB to call `applicationContext.getBean()` each time
3. **`ApplicationContext.getBean()`** — works but violates IoC principles by making your class Spring-aware

</details>

<details>
<summary><strong>Q8: What happens during Spring Boot startup from main() to first request served?</strong></summary>

1. `SpringApplication.run()` is called
2. `SpringApplication` determines the application type (SERVLET, REACTIVE, NONE)
3. `SpringApplicationRunListeners` are loaded and `starting()` is called
4. `Environment` is prepared — properties files loaded, profiles activated
5. Application context is created — `AnnotationConfigServletWebServerApplicationContext` for MVC apps
6. `@SpringBootApplication` class is registered as a configuration source
7. Context is refreshed:
   a. `BeanFactoryPostProcessor`s run (property placeholder resolution)
   b. All singleton beans are instantiated, properties populated, lifecycle callbacks run
   c. `BeanPostProcessor`s process each bean — AOP proxies created
8. `ApplicationRunner` and `CommandLineRunner` beans are called
9. Embedded Tomcat/Jetty/Undertow starts, binds to port
10. `ApplicationReadyEvent` is published
11. Application is serving requests

Total time is dominated by steps 7b-7c (bean instantiation) and 9 (server startup).

</details>

---

## 12. Revision Cheatsheet

```
APPLICATIONCONTEXT vs BEANFACTORY
  - ApplicationContext = BeanFactory + i18n + events + AOP + environment
  - ApplicationContext: eager singleton instantiation at startup
  - BeanFactory: lazy — only on getBean()

BEAN LIFECYCLE ORDER (memorize this)
  Constructor → @Autowired → *Aware callbacks → BPP.before → @PostConstruct
  → afterPropertiesSet → init-method → BPP.after [READY]
  → @PreDestroy → destroy() → destroy-method

AUTO-CONFIGURATION
  - Reads META-INF/spring/...AutoConfiguration.imports (Boot 3)
  - @ConditionalOnClass → @ConditionalOnMissingBean → @ConditionalOnProperty
  - Debug: --debug flag shows +/- condition evaluation

DI TYPES — always use constructor injection
  - Field: @Autowired — not final, not testable, hidden deps
  - Setter: optional deps only
  - Constructor: immutable, explicit, test-friendly

PROXY MECHANISM
  - Interface present → JDK dynamic proxy (default in Spring 4, but Boot 2+ uses CGLIB)
  - No interface → CGLIB subclass proxy
  - Cannot proxy: final classes, final methods, private methods
  - Self-invocation bypasses proxy — known bug source

BEAN SCOPES
  - singleton: one per context, stateless only
  - prototype: new per getBean(), inject via ObjectProvider
  - request/session: web context only, thread-safe per HTTP context
  - Prototype in singleton = only injected once (BAD)

@CONFIGURATION vs @COMPONENT
  - @Configuration: CGLIB proxied, inter-@Bean calls return singleton
  - @Component (lite mode): no proxy, inter-@Bean calls = new instance

@TransactionalEventListener
  - Runs AFTER transaction commits (AFTER_COMMIT phase)
  - Not called if transaction rolls back
  - Not reliable under process crash — use Outbox pattern for guaranteed delivery
```

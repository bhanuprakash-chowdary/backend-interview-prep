# Idempotency and Retry Patterns

> Network failures are not exceptional — they are routine.
> Every payment engineer must assume every request will be retried.
> The only question is whether your system handles retries correctly.

---

## 1. Idempotency — Definition

An operation is **idempotent** if executing it multiple times produces the same result as executing it once.

**Mathematical definition:** `f(f(x)) = f(x)`

**Engineering definition:** Calling `POST /payments` with the same input 3 times results in exactly one payment being charged, not three.

```
Without idempotency:               With idempotency:
POST /charge → charge $100         POST /charge (key=abc) → charge $100
POST /charge → charge $100 AGAIN   POST /charge (key=abc) → return cached result
POST /charge → charge $100 AGAIN   POST /charge (key=abc) → return cached result
Result: $300 charged               Result: $100 charged
```

**HTTP method idempotency by spec:**

| Method | Idempotent | Safe | Notes |
|---|---|---|---|
| GET | Yes | Yes | Read-only |
| PUT | Yes | No | Replace entire resource — same result every time |
| DELETE | Yes | No | Delete once, subsequent calls: 404 or no-op |
| POST | **No** | No | Creates new resource — every call = new entity |
| PATCH | No | No | Partial update — semantics depend on operation |

POST is not idempotent by spec — that's exactly why payment APIs require explicit idempotency keys.

---

## 2. Why Idempotency Matters — The Failure Taxonomy

Every one of these failure modes causes a retry. Without idempotency, each retry is a duplicate charge:

```
CLIENT                    NETWORK                   SERVER

POST /payment ──────────────────────────────────► Process
                                                   DB write ✓
              ◄────── Connection reset ───────────
(Client: "Did it succeed? I don't know.")
POST /payment ──────────────────────────────────► Process AGAIN
(Server: No idempotency check — processes again) DB write ✓ (DUPLICATE)

Result: Customer charged twice.
```

**Failure modes that cause retries:**
- Network timeout (server processed, ack lost)
- TCP connection reset
- Load balancer timeout
- Client-side retry on 503 Service Unavailable
- Message queue redelivery (Kafka at-least-once)
- Scheduled job retry on failure
- Mobile app retry on poor connectivity

---

## 3. Idempotency Key Pattern

### Design

```
Client generates UUID idempotency key → includes in request header/body
Server checks: has this key been processed?
  YES → return cached response (do not re-execute)
  NO  → process, store (key → response), return response
```

### API Contract

```
POST /api/v1/payments
Headers:
  Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000
  Content-Type: application/json

Body:
{
  "amount": 10000,
  "currency": "INR",
  "customerId": "cust_123",
  "paymentMethodId": "pm_456"
}

Response (first call):
HTTP 201 Created
{
  "transactionId": "txn_789",
  "status": "SUCCESS",
  "idempotencyKey": "550e8400-e29b-41d4-a716-446655440000"
}

Response (duplicate call, same Idempotency-Key):
HTTP 200 OK  (or 201 — same as original)
{
  "transactionId": "txn_789",  // SAME transaction
  "status": "SUCCESS",
  "idempotencyKey": "550e8400-e29b-41d4-a716-446655440000"
}
```

### Database Schema

```sql
CREATE TABLE idempotency_keys (
    idempotency_key  VARCHAR(255)  PRIMARY KEY,
    endpoint         VARCHAR(255)  NOT NULL,    -- /api/v1/payments
    request_hash     VARCHAR(64),               -- SHA-256 of request body
    response_status  INT           NOT NULL,
    response_body    JSONB         NOT NULL,
    created_at       TIMESTAMP     NOT NULL DEFAULT NOW(),
    expires_at       TIMESTAMP     NOT NULL     -- TTL: 24 hours
);

CREATE INDEX idx_idempotency_expires ON idempotency_keys (expires_at);
-- Cron: DELETE FROM idempotency_keys WHERE expires_at < NOW()

-- Optional: If same key is sent with different request body → error
-- request_hash allows detecting this misuse
```

---

## 4. Full Idempotency Middleware Implementation — Spring Boot

### Redis-First with DB Fallback

```java
// Idempotency record model
@Data
@Builder
public class IdempotencyRecord {
    private String key;
    private String endpoint;
    private int responseStatus;
    private String responseBody;
    private Instant createdAt;
    private Instant expiresAt;
}
```

```java
// Idempotency filter — intercepts ALL state-changing requests
@Component
@Order(Ordered.HIGHEST_PRECEDENCE + 10)
@Slf4j
public class IdempotencyFilter extends OncePerRequestFilter {

    private static final String IDEMPOTENCY_KEY_HEADER = "Idempotency-Key";
    private static final Duration REDIS_TTL = Duration.ofHours(24);

    private final RedisTemplate<String, String> redisTemplate;
    private final IdempotencyKeyRepository repository;
    private final ObjectMapper objectMapper;

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain)
            throws ServletException, IOException {

        // Only apply to state-changing methods
        if (!isIdempotencyRequired(request.getMethod())) {
            filterChain.doFilter(request, response);
            return;
        }

        String idempotencyKey = request.getHeader(IDEMPOTENCY_KEY_HEADER);
        if (idempotencyKey == null || idempotencyKey.isBlank()) {
            // Missing key — decide: reject or allow (depends on contract)
            response.setStatus(HttpServletResponse.SC_BAD_REQUEST);
            response.getWriter().write("{\"error\": \"Idempotency-Key header required\"}");
            return;
        }

        String redisKey = "idempotency:" + idempotencyKey;

        // Fast path: check Redis
        String cachedResponse = redisTemplate.opsForValue().get(redisKey);
        if (cachedResponse != null) {
            log.info("Idempotency hit (Redis) for key: {}", idempotencyKey);
            IdempotencyRecord record = objectMapper.readValue(cachedResponse, IdempotencyRecord.class);
            response.setStatus(record.getResponseStatus());
            response.setContentType("application/json");
            response.getWriter().write(record.getResponseBody());
            return;
        }

        // Slow path: check DB (covers Redis eviction / restart scenario)
        Optional<IdempotencyRecord> dbRecord = repository.findByKey(idempotencyKey);
        if (dbRecord.isPresent()) {
            IdempotencyRecord record = dbRecord.get();
            log.info("Idempotency hit (DB) for key: {}", idempotencyKey);
            // Repopulate Redis
            redisTemplate.opsForValue().set(redisKey,
                objectMapper.writeValueAsString(record), REDIS_TTL);
            response.setStatus(record.getResponseStatus());
            response.setContentType("application/json");
            response.getWriter().write(record.getResponseBody());
            return;
        }

        // Not seen before — process request
        ContentCachingResponseWrapper responseWrapper =
            new ContentCachingResponseWrapper(response);

        filterChain.doFilter(request, responseWrapper);

        // Store result after processing
        int status = responseWrapper.getStatus();
        String body = new String(responseWrapper.getContentAsByteArray(),
                                 StandardCharsets.UTF_8);

        if (status >= 200 && status < 300) {
            // Only cache successful responses
            // (error responses may have different causes on retry)
            IdempotencyRecord record = IdempotencyRecord.builder()
                .key(idempotencyKey)
                .endpoint(request.getRequestURI())
                .responseStatus(status)
                .responseBody(body)
                .createdAt(Instant.now())
                .expiresAt(Instant.now().plus(REDIS_TTL))
                .build();

            // Store in DB first (durable), then Redis (fast)
            try {
                repository.save(record);
                redisTemplate.opsForValue().set(
                    redisKey, objectMapper.writeValueAsString(record), REDIS_TTL
                );
            } catch (DataIntegrityViolationException e) {
                // Concurrent request with same key — unique constraint fired
                // This means another thread/pod just processed the same key
                // The DB now has the first thread's response
                log.warn("Concurrent idempotency key insertion for: {}", idempotencyKey);
                // Re-fetch and return the winner's response
                dbRecord = repository.findByKey(idempotencyKey);
                if (dbRecord.isPresent()) {
                    response.setStatus(dbRecord.get().getResponseStatus());
                    response.setContentType("application/json");
                    response.getWriter().write(dbRecord.get().getResponseBody());
                    return;
                }
            }
        }

        responseWrapper.copyBodyToResponse();
    }

    private boolean isIdempotencyRequired(String method) {
        return "POST".equals(method) || "PATCH".equals(method);
    }
}
```

---

## 5. Delivery Guarantees — The Definitive Comparison

| Guarantee | Definition | Use Case | How to Achieve |
|---|---|---|---|
| **At-most-once** | Message delivered 0 or 1 times. Duplication impossible, loss possible | Metrics, logs, analytics (loss is acceptable) | Fire-and-forget: Kafka `acks=0`, no retry |
| **At-least-once** | Message delivered 1 or more times. Loss impossible, duplication possible | Most business events | Retry on failure + idempotent consumers |
| **Exactly-once** | Message delivered exactly 1 time. No loss, no duplication | Financial transactions, payment events | Kafka transactions + idempotent producers + transactional consumers |

### Exactly-Once in Kafka

```java
// Kafka producer with exactly-once semantics
Properties props = new Properties();
props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "kafka:9092");
props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);     // Dedup within session
props.put(ProducerConfig.TRANSACTIONAL_ID_CONFIG, "payment-producer-1"); // Unique per producer
props.put(ProducerConfig.ACKS_CONFIG, "all");                  // Required for idempotence
props.put(ProducerConfig.RETRIES_CONFIG, Integer.MAX_VALUE);
props.put(ProducerConfig.MAX_IN_FLIGHT_REQUESTS_PER_CONNECTION, 5); // Max with idempotence

KafkaProducer<String, String> producer = new KafkaProducer<>(props);
producer.initTransactions();

try {
    producer.beginTransaction();
    producer.send(new ProducerRecord<>("payments", transactionId, payload));
    producer.send(new ProducerRecord<>("audit-log", transactionId, auditPayload));
    producer.commitTransaction();  // Both messages committed atomically
} catch (ProducerFencedException e) {
    // Another producer with same transactional.id is active — this one is fenced
    producer.close();
} catch (KafkaException e) {
    producer.abortTransaction();
    throw e;
}
```

> [!NOTE]
> Kafka exactly-once has overhead: transaction coordinator, two-phase commit across partitions, write amplification. Use only when truly required. For most event-driven systems, at-least-once + idempotent consumers is the right tradeoff.

---

## 6. Retry Patterns

### 6.1 Pattern Taxonomy

| Pattern | Formula | Problem It Solves | Remaining Issue |
|---|---|---|---|
| Simple retry | Immediate retry | Transient blip | None if truly transient; thundering herd if widespread |
| Fixed delay | Retry after constant N ms | Slight breathing room | All clients retry at same time → herd |
| Exponential backoff | `delay = base * 2^attempt` | Geometric backing off | All clients still in sync if they started together |
| Backoff + Jitter | `delay = random(0, base * 2^attempt)` | Randomizes retry times | The correct solution |
| Backoff + Cap + Jitter | `delay = random(0, min(cap, base * 2^attempt))` | Prevents infinite growth | Canonical production pattern |

### 6.2 Exponential Backoff with Jitter — Production Implementation

```java
@Component
public class RetryWithBackoff {

    private static final long BASE_DELAY_MS = 100;
    private static final long CAP_MS = 30_000;   // Max 30 seconds
    private static final int MAX_ATTEMPTS = 5;
    private final Random random = new Random();

    /**
     * Full jitter: delay = random(0, min(cap, base * 2^attempt))
     * Best for reducing thundering herd — no two clients retry at same time.
     */
    public long calculateDelay(int attempt) {
        long exponential = (long) (BASE_DELAY_MS * Math.pow(2, attempt));
        long cappedExponential = Math.min(CAP_MS, exponential);
        return (long) (random.nextDouble() * cappedExponential);
    }

    public <T> T executeWithRetry(Supplier<T> operation, String operationName)
            throws Exception {

        Exception lastException = null;
        for (int attempt = 0; attempt < MAX_ATTEMPTS; attempt++) {
            try {
                return operation.get();
            } catch (RetryableException e) {
                lastException = e;
                if (attempt < MAX_ATTEMPTS - 1) {
                    long delay = calculateDelay(attempt);
                    log.warn("Attempt {}/{} failed for {}. Retrying in {}ms",
                             attempt + 1, MAX_ATTEMPTS, operationName, delay);
                    Thread.sleep(delay);
                }
            } catch (NonRetryableException e) {
                // Do not retry — e.g., 400 Bad Request, business validation failure
                throw e;
            }
        }
        throw new MaxRetriesExceededException(
            "Exhausted " + MAX_ATTEMPTS + " retries for: " + operationName, lastException
        );
    }
}
```

### 6.3 Resilience4j Retry Configuration

```java
@Configuration
public class RetryConfig {

    @Bean
    public RetryRegistry retryRegistry() {
        io.github.resilience4j.retry.RetryConfig config =
            io.github.resilience4j.retry.RetryConfig.custom()
                .maxAttempts(5)
                .waitDuration(Duration.ofMillis(100))
                // Exponential backoff: 100ms → 200ms → 400ms → 800ms → 1600ms
                .intervalFunction(IntervalFunction.ofExponentialRandomBackoff(
                    Duration.ofMillis(100),   // initial interval
                    2.0,                       // multiplier
                    0.5                        // jitter factor (±50%)
                ))
                // Retry on these exceptions
                .retryExceptions(SocketTimeoutException.class,
                                 ConnectException.class,
                                 HttpServerErrorException.class)
                // Do NOT retry on these
                .ignoreExceptions(HttpClientErrorException.class,
                                  BusinessValidationException.class)
                // Retry predicate based on response (not just exception)
                .retryOnResult(response ->
                    response instanceof PaymentResponse pr &&
                    pr.getStatus() == PaymentStatus.GATEWAY_TIMEOUT
                )
                .build();

        return RetryRegistry.of(config);
    }
}
```

### 6.4 Spring `@Retryable`

```java
@Service
public class NotificationService {

    @Retryable(
        retryFor = { SocketTimeoutException.class, ConnectException.class },
        noRetryFor = { MessageValidationException.class },
        maxAttempts = 4,
        backoff = @Backoff(
            delay = 1000,        // 1 second initial
            multiplier = 2.0,
            maxDelay = 10_000,   // cap at 10 seconds
            random = true        // add jitter
        )
    )
    public void sendEmail(EmailRequest request) {
        emailClient.send(request);
    }

    @Recover
    public void recoverEmail(SocketTimeoutException e, EmailRequest request) {
        // Executed when all retries exhausted
        log.error("All retries exhausted for email to: {}", request.getTo(), e);
        // Publish to DLQ for manual inspection
        deadLetterQueueService.send(request, "Email delivery failed after 4 attempts");
    }
}
```

---

## 7. Thundering Herd Problem

**Scenario:** Your payment gateway has 10 minutes of downtime. 10,000 requests are queued with a 5-second retry interval. When the gateway recovers, all 10,000 clients retry **simultaneously** — overwhelming the just-recovered gateway, potentially causing another failure.

```
Without jitter (fixed delay):
T=300s: Gateway recovers
T=305s: 10,000 requests hit simultaneously → gateway overloaded → fails again
T=310s: 10,000 requests hit simultaneously → fails again
(infinite cycle)

With exponential backoff + full jitter:
T=300s: Gateway recovers
T=300-330s: Requests spread randomly across 30-second window
→ Smooth ramp-up → gateway handles load → recovery succeeds
```

**Full jitter formula (AWS recommendation):**

```java
// sleep = random_between(0, min(cap, base * 2^attempt))
public static long fullJitterDelay(int attempt, long base, long cap) {
    long exponential = (long) (base * Math.pow(2, attempt));
    long upperBound = Math.min(cap, exponential);
    return ThreadLocalRandom.current().nextLong(0, upperBound + 1);
}

// Attempt 0: random(0, 100ms)
// Attempt 1: random(0, 200ms)
// Attempt 2: random(0, 400ms)
// Attempt 3: random(0, 800ms)
// Attempt 4: random(0, 1600ms)
// Attempt 5+: random(0, 30000ms)  // capped
```

---

## 8. Dead Letter Queue (DLQ)

### What It Is

A queue for messages that have failed processing after all retries are exhausted. DLQ messages require human inspection or automated reconciliation — they represent data that could not be handled automatically.

### Why DLQ Is Non-Negotiable for Payments

- Without DLQ: Failed payment events are silently dropped → revenue loss, customer service escalations
- With DLQ: Failed events are preserved → operations team can inspect, fix root cause, replay

### Kafka DLQ Pattern

```java
@Configuration
public class KafkaDlqConfig {

    // Main topic consumer with error handling
    @Bean
    public DefaultErrorHandler errorHandler(KafkaTemplate<String, String> template) {
        // Retry 3 times with exponential backoff before sending to DLQ
        ExponentialBackOffWithMaxRetries backOff = new ExponentialBackOffWithMaxRetries(3);
        backOff.setInitialInterval(1000L);
        backOff.setMultiplier(2.0);
        backOff.setMaxInterval(10_000L);

        // After retries exhausted → send to DLQ
        DeadLetterPublishingRecoverer recoverer = new DeadLetterPublishingRecoverer(
            template,
            (record, ex) -> {
                // DLQ topic convention: original-topic.DLT (Dead Letter Topic)
                log.error("Sending to DLQ. Topic: {}, Key: {}, Error: {}",
                         record.topic(), record.key(), ex.getMessage());
                return new TopicPartition(record.topic() + ".DLT", record.partition());
            }
        );

        return new DefaultErrorHandler(recoverer, backOff);
    }
}
```

```java
// DLQ consumer for manual/automated reprocessing
@KafkaListener(topics = "payments.DLT", groupId = "dlq-processor")
public void processDlq(ConsumerRecord<String, String> record,
                       @Header(KafkaHeaders.EXCEPTION_MESSAGE) String errorMessage,
                       @Header(KafkaHeaders.ORIGINAL_TOPIC) String originalTopic) {
    log.error("DLQ message received. Original topic: {}, Error: {}, Key: {}",
              originalTopic, errorMessage, record.key());

    // Alert operations team
    alertService.sendDlqAlert(record, errorMessage);

    // Optionally: attempt automatic reprocessing after enrichment/fix
    // Or: store in DB for manual review dashboard
    dlqRepository.save(DlqRecord.from(record, errorMessage));
}
```

**DLQ monitoring alert:**

```yaml
# Prometheus alert rule
- alert: DLQGrowingFast
  expr: rate(kafka_consumer_group_lag{topic=~".*\.DLT"}[5m]) > 10
  for: 2m
  labels:
    severity: critical
  annotations:
    summary: "DLQ accumulating messages rapidly"
    description: "DLQ {{ $labels.topic }} is growing — immediate investigation required"
```

---

## 9. Outbox Pattern

### The Problem — Dual Write Inconsistency

```java
// WRONG — Not atomic
@Transactional
public void processOrder(Order order) {
    orderRepository.save(order);           // DB write ✓
    kafkaTemplate.send("orders", order);   // Kafka publish — what if this fails?
    // If Kafka send fails: order in DB but no event published
    // If DB save fails after Kafka send: event published but no order in DB
    // There is no atomic two-phase operation across DB and Kafka
}
```

### The Solution — Outbox Table

```
┌─────────────────────────────────────────────────────────────┐
│                    Application Database                      │
│  ┌──────────────┐     ┌──────────────────────────────────┐  │
│  │  orders      │     │  outbox_events                   │  │
│  │  ─────────── │     │  ─────────────────────────────── │  │
│  │  id          │     │  id (UUID)                       │  │
│  │  status      │     │  aggregate_type (Order)          │  │
│  │  ...         │     │  aggregate_id (order_id)         │  │
│  └──────────────┘     │  event_type (OrderCreated)       │  │
│          │            │  payload (JSON)                   │  │
│   SAME   │            │  created_at                      │  │
│   TX     │            │  published_at (NULL = unpublished)│  │
│          └──────────► │                                  │  │
│   (Both in one        └──────────────────────────────────┘  │
│    transaction)                        │                     │
└────────────────────────────────────────┼─────────────────────┘
                                         │ Debezium CDC
                                         ▼
                                    Kafka Topic
```

### Implementation

```sql
CREATE TABLE outbox_events (
    id              UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
    aggregate_type  VARCHAR(100) NOT NULL,   -- 'Order', 'Payment', 'User'
    aggregate_id    VARCHAR(255) NOT NULL,   -- the entity's ID
    event_type      VARCHAR(100) NOT NULL,   -- 'OrderCreated', 'PaymentProcessed'
    payload         JSONB        NOT NULL,   -- serialized event body
    created_at      TIMESTAMP    NOT NULL DEFAULT NOW(),
    published_at    TIMESTAMP,               -- NULL = pending publication
    retry_count     INT          NOT NULL DEFAULT 0
);

CREATE INDEX idx_outbox_unpublished ON outbox_events (created_at)
    WHERE published_at IS NULL;
```

```java
@Service
@Transactional
public class OrderService {

    public Order createOrder(CreateOrderRequest request) {
        // Step 1: Save order
        Order order = orderRepository.save(Order.from(request));

        // Step 2: Write to outbox — SAME transaction
        OutboxEvent event = OutboxEvent.builder()
            .aggregateType("Order")
            .aggregateId(order.getId().toString())
            .eventType("OrderCreated")
            .payload(objectMapper.writeValueAsString(new OrderCreatedEvent(order)))
            .build();
        outboxRepository.save(event);

        // Both committed atomically — either both succeed or both fail
        return order;
    }
}
```

```java
// Polling publisher (without Debezium — simpler but less efficient)
@Scheduled(fixedDelay = 1000)  // Poll every second
@Transactional
public void publishOutboxEvents() {
    List<OutboxEvent> unpublished = outboxRepository
        .findUnpublished(Pageable.ofSize(100));

    for (OutboxEvent event : unpublished) {
        try {
            kafkaTemplate.send(
                topicFor(event.getEventType()),
                event.getAggregateId(),
                event.getPayload()
            ).get(5, TimeUnit.SECONDS);  // Synchronous for reliability

            event.setPublishedAt(Instant.now());
            outboxRepository.save(event);
        } catch (Exception e) {
            event.setRetryCount(event.getRetryCount() + 1);
            log.error("Failed to publish outbox event: {}", event.getId(), e);
        }
    }
}
```

### Debezium CDC (Production Approach)

Debezium reads PostgreSQL WAL (Write-Ahead Log) — the actual transaction log. Every INSERT to `outbox_events` appears as a CDC event, which Debezium publishes to Kafka.

```yaml
# Debezium PostgreSQL connector config
{
  "name": "outbox-connector",
  "config": {
    "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
    "database.hostname": "postgres",
    "database.port": "5432",
    "database.user": "debezium",
    "database.dbname": "app_db",
    "table.include.list": "public.outbox_events",
    "plugin.name": "pgoutput",
    "transforms": "outbox",
    "transforms.outbox.type": "io.debezium.transforms.outbox.EventRouter",
    "transforms.outbox.table.field.event.key": "aggregate_id",
    "transforms.outbox.table.field.event.type": "event_type",
    "transforms.outbox.route.by.field": "aggregate_type"
  }
}
```

**Why CDC is better than polling:**
- No polling overhead — event-driven
- Sub-second latency (WAL is tailed, not queried)
- No missed events — WAL captures every committed write
- Works even if the application server crashes between write and publish

---

## 10. Interview Questions

**Q1: A mobile client retries a payment request 3 times because of a network timeout. Your server processed the first request successfully but the ack was lost. How do you prevent charging the customer 3 times?**

*Answer:* Idempotency key pattern. The mobile client generates a UUID before the first attempt and includes it as `Idempotency-Key` in all 3 requests. The server, upon processing the first request, stores `(idempotencyKey → response)` in Redis (fast lookup) and the database (durability). When the 2nd and 3rd requests arrive with the same key, the server returns the cached response without re-executing the payment logic. The UNIQUE constraint on the idempotency key table ensures that even if two requests arrive simultaneously, only one will successfully insert — the other will get a constraint violation and read the winner's result.

---

**Q2: What's the difference between idempotency and exactly-once delivery? Can you have one without the other?**

*Answer:* These are complementary but different. Idempotency is a property of the receiver — it can handle duplicate messages without incorrect state change. Exactly-once is a delivery guarantee from the sender — the message infrastructure ensures the message is processed exactly once. In practice, exactly-once at the infrastructure level is very expensive (Kafka transactions, 2PC), while idempotent consumers are much cheaper. Most production systems use at-least-once delivery (Kafka default) combined with idempotent consumers — this achieves effectively-once semantics. You can have idempotency without exactly-once delivery (this is the pragmatic approach). You cannot have exactly-once semantics without either infrastructure-level exactly-once delivery or application-level idempotency.

---

**Q3: Your outbox publisher is down for 2 hours. Orders are being created and committed to the DB, but no events are being published to Kafka. What happens when the publisher recovers?**

*Answer:* All events written to `outbox_events` during the 2-hour window have `published_at = NULL`. When the publisher recovers, it will read all unpublished events in chronological order (ordered by `created_at`) and publish them to Kafka. With Debezium, this happens automatically — Debezium resumes from its last committed offset in the WAL and replays all missed changes. With polling, the `findUnpublished` query fetches them in batches. Downstream consumers must be idempotent because the outbox guarantees at-least-once publishing — if the publisher crashes between publishing and marking as published, it will publish again on restart.

---

**Q4: Explain the thundering herd problem and how exponential backoff with full jitter solves it.**

*Answer:* Thundering herd: when a shared resource becomes unavailable and all retrying clients synchronize their retry timing (e.g., all retry exactly 5 seconds after failure), they all hit the resource simultaneously on recovery, potentially overwhelming it. Exponential backoff increases the wait interval geometrically (100ms → 200ms → 400ms), reducing retry pressure over time. Jitter introduces randomness in the delay — each client picks a random value within the exponential range. This desynchronizes retry timing, spreading load over the backoff window. Full jitter (`random(0, min(cap, base * 2^n))`) is the AWS-recommended approach. Equal jitter (split between fixed and random) provides a minimum wait guarantee to prevent immediate retries.

---

**Q5: You're designing a payment processing Kafka consumer. What delivery guarantee do you choose and how do you implement it?**

*Answer:* At-least-once delivery with idempotent consumers. Exactly-once Kafka transactions add complexity and reduce throughput. Instead: configure `enable.auto.commit=false`, process the message, write to the database with `INSERT ... ON CONFLICT DO NOTHING` on the transaction ID (idempotency), then manually commit the offset. If the consumer crashes after DB write but before offset commit, the message is redelivered — but the `ON CONFLICT DO NOTHING` ensures no duplicate processing. For critical steps: use the outbox pattern — read Kafka event → update DB state + write to outbox → commit offset. This achieves effectively-once semantics with standard Kafka.

---

**Q6: How does the Outbox pattern guarantee at-least-once event delivery? Why not exactly-once?**

*Answer:* The outbox guarantees at-least-once because: (1) the event is written to the outbox table in the same transaction as the business operation — it cannot be skipped, (2) the publisher reads unpublished events and marks them published only after successful Kafka send, (3) if the publisher crashes between Kafka send and marking published, it re-reads the event and re-publishes. This means Kafka may receive the same event twice (at-least-once). Achieving exactly-once would require atomic acknowledgment of both the Kafka send and the outbox update — which would require distributed transactions. The pragmatic and correct approach is at-least-once outbox + idempotent Kafka consumers.

---

## 11. Revision Cheatsheet

```
IDEMPOTENCY KEY PATTERN
├── Client generates UUID per unique business operation
├── Server: check Redis → DB → if miss, process → store (key, response)
├── Duplicate: return cached response (no re-execution)
├── DB: UNIQUE constraint on idempotency_keys.key
└── TTL: 24 hours (Stripe standard)

DELIVERY GUARANTEES
├── At-most-once: acks=0, no retry → loss OK, no duplication
├── At-least-once: retry on failure + idempotent consumers
└── Exactly-once: Kafka transactions (expensive) OR at-least-once + idempotency

RETRY PATTERNS (ranked by correctness)
├── Simple: only for transient blips
├── Fixed delay: better, still thundering herd risk
├── Exponential backoff: geometric increase, still synchronized
└── Backoff + Full Jitter: delay = random(0, min(cap, base * 2^n)) ← USE THIS

THUNDERING HERD
├── Cause: synchronized retries hit recovering system simultaneously
├── Fix: full jitter desynchronizes all clients
└── AWS formula: sleep = random_between(0, min(cap, base * 2^attempt))

DEAD LETTER QUEUE
├── After N retries exhausted → send to DLQ
├── Kafka: DefaultErrorHandler + DeadLetterPublishingRecoverer
├── DLQ topic naming: original-topic.DLT
└── Alert on DLQ growth → operations team investigates

OUTBOX PATTERN
├── Problem: publish event + commit DB are not atomic (two systems)
├── Solution: write event to outbox_events TABLE in same DB transaction
├── Publisher reads outbox → publishes to Kafka → marks published
├── CDC (Debezium) = best publisher: reads WAL, event-driven, sub-second
└── Guarantee: at-least-once publish → consumers must be idempotent
```

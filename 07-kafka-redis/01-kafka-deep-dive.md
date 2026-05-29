# Kafka Deep Dive — Senior Backend Engineering

> [!NOTE]
> This is not a tutorial. This is production-depth internals for senior engineers targeting 25-30 LPA product companies. Every section assumes you have shipped Kafka in production.

---

## Table of Contents

1. [Why Kafka Exists](#1-why-kafka-exists)
2. [Architecture Overview](#2-architecture-overview)
3. [Topic and Partition Internals](#3-topic-and-partition-internals)
4. [Producer Deep Dive](#4-producer-deep-dive)
5. [Consumer Deep Dive](#5-consumer-deep-dive)
6. [Consumer Lag](#6-consumer-lag)
7. [Delivery Guarantees](#7-delivery-guarantees)
8. [Log Compaction](#8-log-compaction)
9. [Kafka Streams](#9-kafka-streams-overview)
10. [Spring Boot Integration](#10-spring-boot-kafka-integration)
11. [Production Patterns](#11-production-kafka-patterns)
12. [Common Problems + Diagnosis](#12-common-problems--diagnosis)
13. [Interview Q&A](#13-interview-qa)
14. [Revision Cheatsheet](#14-revision-cheatsheet)

---

## 1. Why Kafka Exists

### The Problem with Traditional Message Queues

Traditional brokers like RabbitMQ and ActiveMQ model messages as **tasks to be consumed and deleted**. Once a consumer ACKs a message, it's gone. This creates fundamental limitations:

| Problem | RabbitMQ (Traditional MQ) | Kafka |
|---|---|---|
| Multiple consumers reading same message | Fan-out requires exchange routing, queue copies | All consumer groups read independently from the log |
| Message replay / reprocessing | Impossible (deleted on ACK) | Seek to any offset at any time |
| Audit trail | No native history | Entire log retained (configurable retention) |
| Throughput | ~50K-100K msg/sec (typical) | Millions msg/sec per cluster |
| Consumer backpressure | If queue fills up, producer slows or messages drop | Consumer pulls at its own pace, log persists regardless |
| Time-decoupled consumers | No — consumers must be active when message arrives | Yes — consume 3 days of backlog whenever you want |

### The Log Abstraction — The Core Insight

Kafka's core mental model is the **append-only log**. Every message is a record appended to a log. Consumers read from the log using an offset (position). The broker doesn't track "delivered" state per consumer — consumers track their own offsets.

```
Log:  [msg0][msg1][msg2][msg3][msg4][msg5]...
                              ^
                              Consumer A at offset 4

Consumer A and Consumer B both read the SAME physical log.
They are completely independent. Neither blocks the other.
```

### Why LinkedIn Built Kafka (2011)

LinkedIn's activity feed pipeline was ingesting billions of events per day (page views, clicks, job searches). The bottleneck was not computation — it was data movement. Each internal service (recommendations, analytics, monitoring) needed its own copy of the same events. The result was:

- N×M integration complexity (N producers × M consumers)
- Each consumer needed dedicated pipelines maintained by producers
- Replay was impossible; ETL pipelines were fragile

Kafka collapsed N×M into N+M by creating a central, durable, replayable log. Producers write once; any number of consumers read independently.

---

## 2. Architecture Overview

### Component Diagram

```
                    ┌─────────────────────────────────────────┐
                    │              ZooKeeper / KRaft           │
                    │   (cluster metadata, leader election)    │
                    └────────────────┬────────────────────────┘
                                     │
          ┌──────────────────────────┼──────────────────────────┐
          │                          │                           │
   ┌──────▼──────┐           ┌───────▼─────┐           ┌───────▼─────┐
   │  Broker 1   │           │  Broker 2   │           │  Broker 3   │
   │  (Leader    │           │  (Follower  │           │  (Follower  │
   │  P0, P2)    │           │   P0, P1)   │           │   P1, P2)   │
   └──────▲──────┘           └─────────────┘           └─────────────┘
          │
          │  Produce / Consume
          │
┌─────────┴──────────┐                    ┌────────────────────────┐
│                    │                    │   Consumer Group A      │
│     Producers      │                    │  ┌──────┐  ┌──────┐   │
│  ┌──────────────┐  │                    │  │  C1  │  │  C2  │   │
│  │  Payment Svc │  │                    │  │ (P0) │  │ (P1) │   │
│  │  Order Svc   │  │                    │  └──────┘  └──────┘   │
│  └──────────────┘  │                    └────────────────────────┘
└────────────────────┘                    ┌────────────────────────┐
                                          │   Consumer Group B      │
                                          │  ┌──────────────────┐  │
                                          │  │  Analytics (P0+P1)│  │
                                          │  └──────────────────┘  │
                                          └────────────────────────┘
```

### Component Glossary

| Component | Role | Key Detail |
|---|---|---|
| **Broker** | Server that stores and serves messages | Stateless except log files; state in ZK/KRaft |
| **Topic** | Logical channel for messages | Divided into partitions for parallelism |
| **Partition** | Ordered, immutable sequence of records | Unit of parallelism AND ordering |
| **Offset** | Position of a message within a partition | 64-bit integer, monotonically increasing |
| **Producer** | Client that writes messages | Chooses partition via key hash or custom partitioner |
| **Consumer Group** | Logical subscriber | Each partition assigned to exactly one consumer in the group |
| **Leader Replica** | Partition replica that handles reads/writes | One per partition |
| **Follower Replica** | Passive copy of leader | Replicates from leader, ready for failover |
| **ISR** | In-Sync Replicas | Replicas within `replica.lag.time.max.ms` of leader |
| **ZooKeeper** | External coordination service | Being replaced by KRaft (Kafka Raft Metadata) in Kafka 3.x+ |
| **KRaft** | Built-in Raft-based metadata store | Removes ZK dependency; Kafka controller becomes the metadata leader |

### Log Segment Files on Disk

Each partition is a directory containing **segments** — bounded log files:

```
/kafka-logs/orders-topic-0/
├── 00000000000000000000.log        ← messages (binary)
├── 00000000000000000000.index      ← offset → physical position map
├── 00000000000000000000.timeindex  ← timestamp → offset map
├── 00000000000000001000.log        ← segment starting at offset 1000
├── 00000000000000001000.index
└── 00000000000000001000.timeindex
```

- `.log` — actual message data, sequential writes (OS page cache friendly)
- `.index` — sparse index: maps offset → byte position in `.log` (O(log n) seek)
- `.timeindex` — maps timestamp → offset (enables `--offset-by-time` seek)
- Segment roll: controlled by `log.segment.bytes` (default 1GB) or `log.roll.ms`

> [!TIP]
> Sequential disk writes are why Kafka is fast despite being disk-based. A consumer reading sequentially uses the OS page cache — effectively zero-copy reads via `sendfile()` syscall.

---

## 3. Topic and Partition Internals

### Partitions: Parallelism AND Ordering

```
Topic: "payment-events" (3 partitions, replication factor 3)

Partition 0:  [offset 0][offset 1][offset 2][offset 3]...  → Broker 1 (leader)
Partition 1:  [offset 0][offset 1][offset 2]...            → Broker 2 (leader)
Partition 2:  [offset 0][offset 1]...                      → Broker 3 (leader)

ORDERING GUARANTEE:
  ✅ Messages within Partition 0 are strictly ordered
  ❌ NO ordering guarantee across Partition 0, 1, 2
```

**Critical interview insight:** If your use case requires ordering for a logical entity (e.g., all events for `user_id=123` must be in order), you **must** route all messages for that entity to the same partition via a consistent key.

### Partition Leader + ISR

```
Partition 0:
  Leader:   Broker 1  ← handles all reads and writes
  Replica:  Broker 2  ← ISR (in-sync)
  Replica:  Broker 3  ← ISR (in-sync)

When Broker 1 dies:
  Controller detects via ZK/KRaft session timeout
  Elects new leader from ISR (Broker 2 or 3)
  All producers/consumers redirect to new leader
  (old leader's uncommitted messages may be lost if acks < all)
```

**ISR mechanics:**
- A replica is "in-sync" if it has fetched from the leader within `replica.lag.time.max.ms` (default 30s)
- If a follower falls behind (slow I/O, GC pause, network), it is removed from ISR
- `min.insync.replicas` (topic config, typically 2): minimum ISR size for writes to succeed with `acks=all`
- If ISR shrinks below `min.insync.replicas` and `acks=all`, producer gets `NotEnoughReplicasException`

> [!WARNING]
> Setting `min.insync.replicas=1` with `acks=all` defeats the purpose. In production, use `replication.factor=3`, `min.insync.replicas=2`, `acks=all` for durability.

---

## 4. Producer Deep Dive

### Producer Lifecycle

```
Application calls producer.send(record)
        │
        ▼
1. SERIALIZATION  — key + value serialized (Avro, Protobuf, JSON)
        │
        ▼
2. PARTITIONING   — select partition (key hash, custom, or round-robin)
        │
        ▼
3. RECORD ACCUMULATOR (batch buffer per partition)
        │     batches accumulate until batch.size OR linger.ms elapsed
        ▼
4. SENDER THREAD  — I/O thread drains batches to brokers
        │
        ▼
5. BROKER ACK     — acks=0/1/all controls when send() future resolves
```

### Key Producer Configurations

#### `acks` — Durability vs Throughput

| acks | Behavior | Durability | Throughput | Use Case |
|---|---|---|---|---|
| `0` | Fire and forget. No response waited. | None — message may be lost if broker dies | Highest | Metrics, logs where loss is acceptable |
| `1` | Leader writes to local log, responds. | Leader durability only — lost if leader fails before replication | High | Non-critical events |
| `all` (-1) | Leader waits for all ISR replicas to acknowledge | Strongest — no loss if `min.insync.replicas` met | Lower (waits for replication) | Payments, orders, any critical data |

#### Throughput Tuning

```properties
# Batch more messages before sending — increases throughput, adds latency
batch.size=65536            # 64KB (default 16KB) — bigger batch = fewer requests

# Wait up to 5ms for batch to fill — zero means send immediately
linger.ms=5                 # 0 = low latency, 5-20 = high throughput

# Max unacknowledged requests in flight per connection
max.in.flight.requests.per.connection=5  # default 5; set to 1 for strict ordering without idempotence
```

#### Compression

| Type | CPU Cost | Compression Ratio | Best For |
|---|---|---|---|
| `none` | Zero | 1x | Already compressed payloads |
| `gzip` | High | 3-4x | High ratio needed, CPU is plentiful |
| `snappy` | Low | 2-3x | Good balance, Google-designed |
| `lz4` | Very low | 2-3x | Lowest latency compression |
| `zstd` | Medium | 3-5x | Best ratio/CPU balance (Kafka 2.1+) |

> [!TIP]
> At Razorpay-scale (millions of txns/day), `lz4` is typically preferred — saves significant network I/O while adding minimal CPU overhead.

#### Idempotent Producer + Exactly-Once

```properties
# Enable idempotent producer: assigns PID + sequence number to each message
# Broker deduplicates retries within a session
enable.idempotence=true

# Required when idempotence=true:
acks=all
retries=Integer.MAX_VALUE
max.in.flight.requests.per.connection=5  # Up to 5 is safe with idempotence
```

When `enable.idempotence=true`:
- Producer gets a **Producer ID (PID)** from the broker on first connect
- Each message has a **sequence number** (per partition, per PID)
- Broker rejects duplicates with the same PID+partition+sequence
- Protects against: network retries creating duplicate messages

### Custom Partitioner

```java
public class UserIdPartitioner implements Partitioner {

    @Override
    public int partition(String topic, Object key, byte[] keyBytes,
                         Object value, byte[] valueBytes, Cluster cluster) {
        int numPartitions = cluster.partitionCountForTopic(topic);
        if (keyBytes == null) {
            // fallback to round-robin for keyless messages
            return ThreadLocalRandom.current().nextInt(numPartitions);
        }
        // Consistent hashing — same userId always goes to same partition
        return Math.abs(Utils.murmur2(keyBytes)) % numPartitions;
    }

    @Override
    public void configure(Map<String, ?> configs) {}

    @Override
    public void close() {}
}
```

```java
props.put(ProducerConfig.PARTITIONER_CLASS_CONFIG, UserIdPartitioner.class.getName());
```

### Sticky Partitioner (Kafka 2.4+)

Before 2.4, keyless messages used round-robin: each message went to a different partition, creating tiny batches and increasing overhead. The **Sticky Partitioner** batches multiple keyless messages to the same partition until `linger.ms` or `batch.size` is reached, then switches. Result: fewer, larger batches → better throughput with no key required.

---

## 5. Consumer Deep Dive

### Consumer Group Mechanics

```
Topic: "orders" — 4 partitions (P0, P1, P2, P3)

Consumer Group "order-processor" with 2 consumers:
  Consumer 1 → P0, P1   (gets 2 partitions)
  Consumer 2 → P2, P3   (gets 2 partitions)

Consumer Group "order-processor" with 4 consumers:
  Consumer 1 → P0
  Consumer 2 → P1
  Consumer 3 → P2
  Consumer 4 → P3       (perfect parallelism)

Consumer Group "order-processor" with 5 consumers:
  Consumer 1 → P0
  Consumer 2 → P1
  Consumer 3 → P2
  Consumer 4 → P3
  Consumer 5 → IDLE     ← extra consumer does nothing!
```

> [!WARNING]
> Adding more consumers than partitions wastes resources. To increase parallelism beyond current consumer count, you must increase partition count. Partition count can only be increased, never decreased — plan carefully at topic creation.

### Critical Consumer Configurations

```properties
# Max records returned per poll() call
max.poll.records=500            # Tune based on processing time per record

# Max time between poll() calls before consumer is considered dead
# If your processing takes longer than this, broker triggers rebalance
max.poll.interval.ms=300000     # 5 minutes default; reduce for fast consumers

# Session timeout — heartbeat thread must check in within this window
session.timeout.ms=45000        # Separate from poll interval; heartbeat is automatic

# How often to send heartbeats (must be < session.timeout.ms / 3)
heartbeat.interval.ms=3000
```

### Offset Commit Strategies

```java
// DANGEROUS: auto-commit every 5 seconds
// Message polled → committed automatically before processed
// If app crashes after commit but before processing = LOST MESSAGE
props.put("enable.auto.commit", "true");
props.put("auto.commit.interval.ms", "5000");
```

```java
// AT-LEAST-ONCE: process THEN commit
// Safe: if crash after process but before commit → reprocessed on restart
// Requires idempotent consumers
props.put("enable.auto.commit", "false");

while (true) {
    ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(100));
    for (ConsumerRecord<String, String> record : records) {
        process(record);  // process first
    }
    consumer.commitSync();  // then commit — blocking, slower, safer
    // OR: consumer.commitAsync((offsets, ex) -> handleError(ex));  // non-blocking
}
```

```java
// AT-MOST-ONCE: commit THEN process
// Fast but may lose messages on crash
consumer.commitSync();  // commit offset first
process(record);        // if this crashes, message is lost
```

```java
// PER-RECORD COMMIT with manual offset control
Map<TopicPartition, OffsetAndMetadata> offsets = new HashMap<>();
for (ConsumerRecord<String, String> record : records) {
    process(record);
    offsets.put(
        new TopicPartition(record.topic(), record.partition()),
        new OffsetAndMetadata(record.offset() + 1)  // commit next offset to fetch
    );
}
consumer.commitSync(offsets);
```

### Consumer Rebalancing

**Eager Rebalancing (default, pre-Kafka 2.4):**
1. All consumers stop consuming (stop-the-world)
2. All partitions revoked from all consumers
3. Group coordinator reassigns all partitions
4. All consumers resume

This causes a **rebalance pause** — all processing halts. For high-throughput consumers, this can mean seconds of downtime.

**Cooperative/Incremental Rebalancing (Kafka 2.4+, CooperativeStickyAssignor):**
1. Only partitions that need to move are revoked
2. Consumers keep unaffected partitions throughout
3. No stop-the-world pause

```properties
partition.assignment.strategy=org.apache.kafka.clients.consumer.CooperativeStickyAssignor
```

### Partition Assignment Strategies

| Strategy | Behavior | Best For |
|---|---|---|
| `RangeAssignor` | Assigns contiguous partition ranges per consumer per topic | Multi-topic consumers needing correlated partitions |
| `RoundRobinAssignor` | Distributes partitions evenly across consumers | Even load when partitions are uniform |
| `StickyAssignor` | Minimizes partition movement on rebalance (eager) | Reducing rebalance cost |
| `CooperativeStickyAssignor` | Sticky + incremental rebalance | **Production recommended** — no stop-the-world |

---

## 6. Consumer Lag

### Definition

```
Consumer Lag = Log End Offset (LEO) − Consumer Committed Offset

Example:
  Partition 0: LEO = 10000, Consumer committed at 9500
  Lag = 500 messages

A lag of 0 means consumer is caught up to the latest message.
A growing lag means consumer is slower than producer — ALERT condition.
```

### Monitoring

```bash
# Check lag for a consumer group
kafka-consumer-groups.sh --bootstrap-server broker:9092 \
  --group order-processor --describe

# Output:
# GROUP           TOPIC    PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG
# order-processor orders   0          9500            10000           500
# order-processor orders   1          10000           10000           0
```

**Prometheus + JMX approach:**
- Metric: `kafka.consumer:type=consumer-fetch-manager-metrics,records-lag-max`
- Alert: lag > N for > 5 minutes indicates consumer health issue

### Root Causes of Lag Growth

| Cause | Symptom | Fix |
|---|---|---|
| Slow message processing | Lag grows linearly | Optimize processing, increase consumers |
| Uneven partition distribution | Some consumers idle, some overloaded | Check partition key distribution (hot partition) |
| GC pauses exceeding `max.poll.interval.ms` | Rebalances + lag spikes together | Tune JVM GC, reduce `max.poll.records` |
| External dependency slow (DB, API) | Processing time spikes | Add circuit breaker, async processing |
| Rebalancing thrash | Lag spikes during rebalances | Switch to CooperativeStickyAssignor |

---

## 7. Delivery Guarantees

### The Three Guarantees

| Guarantee | Configuration | Risk | Production Use |
|---|---|---|---|
| **At-most-once** | `acks=0` OR commit before process | Message loss | Logging, metrics (loss acceptable) |
| **At-least-once** | `acks=all` + retries + process before commit | Duplicate processing | Most production systems (with idempotent consumers) |
| **Exactly-once** | Idempotent producer + transactional API + `read_committed` | Complex setup | Financial transactions, exactly-counted events |

### Exactly-Once Semantics (EOS)

EOS in Kafka requires **three components working together:**

```java
// 1. Idempotent + Transactional Producer
props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);
props.put(ProducerConfig.TRANSACTIONAL_ID_CONFIG, "payment-producer-1");
// transactional.id must be unique per producer instance but stable across restarts

KafkaProducer<String, String> producer = new KafkaProducer<>(props);
producer.initTransactions();

try {
    producer.beginTransaction();
    producer.send(new ProducerRecord<>("payments", key, value));
    producer.send(new ProducerRecord<>("audit-log", key, auditValue));
    producer.commitTransaction();  // both sends are atomic
} catch (ProducerFencedException e) {
    // Another instance with same transactional.id took over — this one is fenced
    producer.close();
} catch (KafkaException e) {
    producer.abortTransaction();
}
```

```java
// 2. Consumer with read_committed isolation
props.put(ConsumerConfig.ISOLATION_LEVEL_CONFIG, "read_committed");
// Consumer will NOT see messages from aborted transactions
// Consumer will NOT see messages that are part of an open (uncommitted) transaction
```

```
EOS = idempotent producer (no duplicates from retries)
    + transactions (atomic multi-partition writes)
    + read_committed consumers (only read committed data)
```

> [!WARNING]
> EOS adds ~20-40% throughput overhead due to transaction coordination. Use only where business logic truly requires it.

---

## 8. Log Compaction

### How It Works

```
BEFORE compaction (topic: user-profile, key=userId):
  offset 0: userId=1, name="Alice"
  offset 1: userId=2, name="Bob"
  offset 2: userId=1, name="Alice Smith"   ← updated
  offset 3: userId=3, name="Charlie"
  offset 4: userId=2, name="Bobby"          ← updated
  offset 5: userId=1, name="Alice Johnson"  ← updated again

AFTER compaction:
  offset 3: userId=3, name="Charlie"        ← only one, kept
  offset 4: userId=2, name="Bobby"          ← latest for userId=2
  offset 5: userId=1, name="Alice Johnson"  ← latest for userId=1

Offsets 0,1,2 are removed. The log now contains only the latest value per key.
```

### Configuration

```properties
# Topic-level cleanup policy
cleanup.policy=compact

# For both compaction AND time-based retention:
cleanup.policy=compact,delete

# Compact when dirty ratio > 50% (default)
min.cleanable.dirty.ratio=0.5

# Minimum time a message must remain before compaction
min.compaction.lag.ms=0

# Maximum time a message can remain uncompacted
max.compaction.lag.ms=Long.MAX_VALUE
```

### Tombstone Records

To **delete** a key from a compacted topic, produce a message with the key and `null` value:

```java
producer.send(new ProducerRecord<>("user-profile", "userId=1", null));
// This tombstone marks userId=1 for deletion
// After compaction, both the tombstone and all previous versions are removed
```

Tombstones are retained for `delete.retention.ms` (default 24h) to allow consumers to observe the deletion.

### Use Cases

| Use Case | Why Compaction? |
|---|---|
| Database CDC (Change Data Capture) | Downstream systems need current row state, not full history |
| User profile / session state topics | Rebuild state by replaying compacted topic |
| Kafka as source of truth for service config | Config changes in log; service reads latest value on startup |
| Event sourcing aggregate snapshots | Compact snapshot topic; keep full event log separately |

---

## 9. Kafka Streams Overview

### KStream vs KTable

```
KStream: unbounded sequence of events (append only)
  → Each record is an independent event
  → Example: click events, payment attempts

KTable: changelog stream — represents current state (latest value per key)
  → Each record is an upsert
  → Example: user balance, inventory count
```

### Common Operations

```java
StreamsBuilder builder = new StreamsBuilder();

// KStream: filter + map
KStream<String, Order> orders = builder.stream("orders-topic");
KStream<String, Order> highValue = orders
    .filter((key, order) -> order.getAmount() > 10000)
    .mapValues(order -> enrichOrder(order));

// KTable: aggregation
KTable<String, Long> orderCountByUser = orders
    .groupByKey()
    .count(Materialized.as("order-counts"));

// Join: stream-table join (enrich events with current state)
KTable<String, UserProfile> profiles = builder.table("user-profiles");
KStream<String, EnrichedOrder> enriched = orders.join(
    profiles,
    (order, profile) -> new EnrichedOrder(order, profile)
);

enriched.to("enriched-orders");
```

### Windowing

| Window Type | Description | Use Case |
|---|---|---|
| Tumbling | Fixed size, no overlap (every 1 min) | Per-minute throughput counts |
| Hopping | Fixed size, overlapping (1 min window, 30s hop) | Rolling averages |
| Session | Dynamic size based on activity gaps | User session analytics |
| Sliding | Events within time range of each other | Fraud detection (N events in T seconds) |

### Kafka Streams vs Separate Consumer + DB

| Dimension | Kafka Streams | Consumer + DB |
|---|---|---|
| State management | Built-in state stores (RocksDB) backed by Kafka | You manage DB, schema, state |
| Joins | Built-in stream-table and stream-stream joins | Manual query logic |
| Scalability | Automatic partition-based scaling | Manual horizontal scaling |
| Operational complexity | Single JVM process, no separate infra | Requires DB maintenance |
| Use when | Stateful stream processing in same JVM | Complex business logic, existing DB integration |

---

## 10. Spring Boot Kafka Integration

### Producer Configuration

```java
@Configuration
public class KafkaProducerConfig {

    @Bean
    public ProducerFactory<String, Object> producerFactory() {
        Map<String, Object> props = new HashMap<>();
        props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
        props.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
        props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, JsonSerializer.class);
        props.put(ProducerConfig.ACKS_CONFIG, "all");
        props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);
        props.put(ProducerConfig.RETRIES_CONFIG, Integer.MAX_VALUE);
        props.put(ProducerConfig.LINGER_MS_CONFIG, 5);
        props.put(ProducerConfig.BATCH_SIZE_CONFIG, 65536);
        props.put(ProducerConfig.COMPRESSION_TYPE_CONFIG, "lz4");
        return new DefaultKafkaProducerFactory<>(props);
    }

    @Bean
    public KafkaTemplate<String, Object> kafkaTemplate() {
        return new KafkaTemplate<>(producerFactory());
    }
}
```

### Consumer with Manual Acknowledgment + Error Handling

```java
@Configuration
@EnableKafka
public class KafkaConsumerConfig {

    @Bean
    public ConsumerFactory<String, Object> consumerFactory() {
        Map<String, Object> props = new HashMap<>();
        props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
        props.put(ConsumerConfig.GROUP_ID_CONFIG, "order-processor");
        props.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class);
        props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, JsonDeserializer.class);
        props.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, false);
        props.put(ConsumerConfig.MAX_POLL_RECORDS_CONFIG, 100);
        props.put(ConsumerConfig.MAX_POLL_INTERVAL_MS_CONFIG, 300000);
        props.put(JsonDeserializer.TRUSTED_PACKAGES, "com.example.model");
        return new DefaultKafkaConsumerFactory<>(props);
    }

    @Bean
    public ConcurrentKafkaListenerContainerFactory<String, Object> kafkaListenerContainerFactory() {
        ConcurrentKafkaListenerContainerFactory<String, Object> factory =
            new ConcurrentKafkaListenerContainerFactory<>();
        factory.setConsumerFactory(consumerFactory());
        factory.getContainerProperties().setAckMode(ContainerProperties.AckMode.MANUAL_IMMEDIATE);

        // Retry up to 3 times with backoff, then send to DLT
        DefaultErrorHandler errorHandler = new DefaultErrorHandler(
            new DeadLetterPublishingRecoverer(kafkaTemplate()),
            new FixedBackOff(1000L, 3)  // 1s interval, 3 attempts
        );
        // Do NOT retry on deserialization errors — they will always fail
        errorHandler.addNotRetryableExceptions(DeserializationException.class);
        factory.setCommonErrorHandler(errorHandler);

        return factory;
    }
}
```

```java
@Component
public class OrderConsumer {

    @KafkaListener(
        topics = "orders",
        groupId = "order-processor",
        concurrency = "3"   // 3 consumer threads — must be <= partition count
    )
    public void consume(
            ConsumerRecord<String, OrderEvent> record,
            Acknowledgment ack) {

        try {
            log.info("Processing order {} from partition {} offset {}",
                record.value().getOrderId(), record.partition(), record.offset());

            orderService.process(record.value());

            ack.acknowledge();  // manual commit after successful processing

        } catch (Exception e) {
            // DefaultErrorHandler will retry then route to DLT
            log.error("Failed to process order {}: {}", record.value().getOrderId(), e.getMessage());
            throw e;  // rethrow so error handler kicks in
        }
    }

    // Dead Letter Topic handler — messages that exhausted retries
    @KafkaListener(topics = "orders.DLT", groupId = "order-dlt-processor")
    public void handleDlt(ConsumerRecord<String, OrderEvent> record) {
        log.error("DLT message: topic={}, offset={}, value={}",
            record.topic(), record.offset(), record.value());
        // Alert ops team, store in dead letter DB table, trigger manual review
        dltHandlerService.handle(record);
    }
}
```

### Transactional Producer

```java
@Bean
public ProducerFactory<String, Object> transactionalProducerFactory() {
    Map<String, Object> props = new HashMap<>();
    // ... standard configs ...
    props.put(ProducerConfig.TRANSACTIONAL_ID_CONFIG, "payment-tx-producer");
    DefaultKafkaProducerFactory<String, Object> factory = new DefaultKafkaProducerFactory<>(props);
    factory.setTransactionIdPrefix("payment-tx-");
    return factory;
}

// Usage in service
@Transactional  // Spring manages the Kafka transaction
public void processPayment(PaymentEvent payment) {
    kafkaTemplate.send("payment-processed", payment.getId(), payment);
    kafkaTemplate.send("audit-events", payment.getId(), new AuditEvent(payment));
    // Both sends committed atomically or both aborted
}
```

---

## 11. Production Kafka Patterns

### Dead Letter Queue (DLQ) Pattern

```
Normal flow:
  Producer → [orders] → Consumer → process()
                                      │ success → commit offset
                                      │ failure (retries exhausted)
                                      ↓
                              [orders.DLT] → DLT Consumer → alert + manual review
```

**DLT topic naming convention:** `{original-topic}.DLT`

**DLT message should contain:**
- Original message payload
- Exception class + message
- Stack trace (or reference to log correlation ID)
- Attempt count
- Original topic/partition/offset (for reprocessing)

### Message Ordering Guarantee Pattern

When you need strict ordering for an entity (user, order):

```
1. Key all messages for the entity with the same key
   producer.send(new ProducerRecord<>("payments", userId, paymentEvent))

2. On consumer side — process records within a partition sequentially
   (default Spring @KafkaListener behavior for a single thread)

3. If using concurrency=N, understand that concurrent consumers
   get DIFFERENT partitions — ordering within each partition is preserved,
   but you cannot have two threads on the same partition.

4. DO NOT parallelize processing within a single partition
   without careful deduplication logic.
```

### Large Message Handling (> 1MB)

Kafka default max message size is 1MB (`message.max.bytes`). Increasing it has cluster-wide implications (memory, replication latency). Preferred patterns:

| Pattern | Approach | Tradeoff |
|---|---|---|
| **Claim check** | Store payload in S3/GCS, send reference URL in Kafka | Extra storage hop; best for large payloads |
| **Message chunking** | Split large message into ordered chunks with sequence numbers | Consumer must reassemble; complex |
| **Increase limit** | Set `message.max.bytes=10485760` | Increases broker memory pressure; use carefully |

### Poison Pill Handling

A poison pill is a message that always causes consumer processing to fail (bad schema, null required field, data the consumer cannot handle).

```
Poison pill without handling:
  Consumer retries indefinitely → consumer stuck → lag grows → partition blocked

Poison pill with DefaultErrorHandler + DLT:
  3 retries → send to DLT → consumer moves to next message → lag resumes normal
```

> [!WARNING]
> The most dangerous production scenario: a poison pill before `enable.auto.commit=false` was set. The consumer keeps crashing and restarting, polling and re-encountering the same message indefinitely. Always configure a max retry + DLT.

---

## 12. Common Problems + Diagnosis

### Rebalancing Thrash

**Symptoms:** Consumer log shows repeated `REBALANCING` state; lag spikes every few minutes.

**Root causes:**
1. `max.poll.interval.ms` too low for actual processing time → consumer appears dead
2. `max.poll.records` too high → processing one batch takes longer than interval
3. Consumer crashes during processing → triggers rebalance

**Diagnosis:**
```bash
# Watch consumer group state
kafka-consumer-groups.sh --bootstrap-server broker:9092 \
  --group order-processor --describe

# Look for STATE: PreparingRebalance or Rebalancing repeatedly
```

**Fix:** Reduce `max.poll.records`, increase `max.poll.interval.ms`, switch to `CooperativeStickyAssignor`.

### Consumer Lag Growth

```
Diagnosis tree:
1. Is lag growing for ALL partitions? → Consumer throughput < producer throughput
   Fix: Add more consumers (up to partition count), optimize processing

2. Is lag growing for SOME partitions? → Uneven load or consumer instance issue
   Fix: Check partition key distribution; restart specific consumer

3. Is lag spiking then recovering? → GC pauses or intermittent slow dependency
   Fix: Tune JVM heap/GC, add circuit breaker on external calls

4. Is lag growing after a deployment? → Processing regression
   Fix: Compare processing time before/after; rollback if necessary
```

### Duplicate Messages After Rebalance

**Why it happens:** Consumer A processed messages at offsets 100-200 but crashed before committing. Rebalance assigns partition to Consumer B. Consumer B starts from last committed offset (100) and reprocesses 100-200.

**Solution — Idempotent Consumer:**
```java
// Check if already processed before doing work
public void process(OrderEvent event) {
    String dedupeKey = "processed:" + event.getOrderId();
    Boolean alreadyProcessed = redisTemplate.opsForValue()
        .setIfAbsent(dedupeKey, "1", Duration.ofHours(24));

    if (Boolean.FALSE.equals(alreadyProcessed)) {
        log.info("Skipping duplicate: {}", event.getOrderId());
        return;
    }
    // proceed with actual processing
    orderService.process(event);
}
```

### Under-Replicated Partitions

**Metric:** `kafka.server:type=ReplicaManager,name=UnderReplicatedPartitions` > 0

**Causes:**
- Follower broker is slow (I/O, GC, network) and fell out of ISR
- Broker failure
- Network partition between brokers

**Impact with `acks=all`:** `min.insync.replicas` check may fail → `NotEnoughReplicasException` for producers.

---

## 13. Interview Q&A

<details>
<summary><strong>Q: How does Kafka guarantee message ordering?</strong></summary>

**Short answer:** Kafka guarantees ordering **within a partition only**.

**Full answer:**
- Each partition is an append-only log. Messages are assigned monotonically increasing offsets.
- A consumer reading a partition always reads in offset order.
- Across partitions, there is no ordering guarantee — messages in P0 and P1 may have been produced in any order.

**To guarantee ordering for a logical entity** (e.g., all events for `orderId=123`):
1. Set a message key (e.g., `orderId`)
2. The default partitioner uses `murmur2(key) % numPartitions` — same key always maps to same partition
3. All events for `orderId=123` land in the same partition and are consumed in order

**Caveat:** `max.in.flight.requests.per.connection > 1` without `enable.idempotence=true` can cause reordering if a retry for batch N-1 overtakes batch N. With idempotence enabled, the broker reorders correctly using sequence numbers.

</details>

<details>
<summary><strong>Q: What happens to messages when a Kafka broker goes down?</strong></summary>

**Scenario:** Broker 2 goes down. It was the leader for Partition 1.

1. **Controller detects failure** (via ZK session expiry or KRaft heartbeat timeout, ~10-30s)
2. **Controller elects new leader** from ISR for Partition 1 (one of the remaining in-sync replicas)
3. **Metadata update** propagated to all brokers and clients
4. **Producers and consumers** get `NotLeaderOrFollowerException` on next request, refresh metadata, redirect to new leader

**Message loss risk:**
- With `acks=all`: No loss. All ISR replicas had the message before leader ACKed the producer.
- With `acks=1`: Potential loss. Messages ACKed by old leader but not yet replicated to follower are lost.
- With `acks=0`: Loss guaranteed for in-flight messages.

**Time impact:** ~10-30s of downtime for that partition during leader election. Producers will get errors during this window; retries will succeed after election completes.

</details>

<details>
<summary><strong>Q: Explain exactly-once semantics in Kafka</strong></summary>

EOS requires all three layers:

**Layer 1 — Idempotent Producer:**
Producer gets a PID; each message has a sequence number. Broker deduplicates retries for the same PID+partition+sequence. Prevents duplicates from network retries.

**Layer 2 — Transactional Producer:**
`transactional.id` identifies a producer across restarts. Enables atomic writes to multiple partitions. A transaction either fully commits (all messages visible) or aborts (none visible).

**Layer 3 — Read Committed Consumer:**
`isolation.level=read_committed` ensures consumer only reads messages from committed transactions. In-flight or aborted transaction messages are invisible.

**Where EOS works:** Kafka-to-Kafka pipelines (read from topic A, write to topic B atomically). Does NOT provide EOS for Kafka-to-database writes (that requires your own deduplication logic using idempotent database operations).

**Cost:** ~20-40% throughput reduction. Use only where duplicate processing has business impact (payment double-charge, inventory double-decrement).

</details>

<details>
<summary><strong>Q: How would you handle a poison pill message?</strong></summary>

A poison pill is a message that always fails processing — bad schema, null required fields, incompatible data.

**Without handling:** Consumer retries forever → stuck → lag grows → entire partition blocked.

**Production approach:**

1. **Configure max retries + DLT** (Spring `DefaultErrorHandler`):
```java
new DefaultErrorHandler(
    new DeadLetterPublishingRecoverer(kafkaTemplate()),
    new FixedBackOff(1000L, 3)  // retry 3x with 1s backoff
)
```

2. **Non-retryable exceptions** for deserialization failures (retrying a malformed message is pointless):
```java
errorHandler.addNotRetryableExceptions(DeserializationException.class);
```

3. **DLT consumer** for alerting, storing failed messages, enabling manual replay after fix.

4. **Schema validation** at producer time using Confluent Schema Registry (Avro/Protobuf) — catch poison pills before they enter the topic.

5. **Monitor DLT message rate** — a spike in DLT messages indicates a producer bug or schema change.

</details>

<details>
<summary><strong>Q: How do you scale Kafka consumers?</strong></summary>

**Vertical scaling (more threads per instance):**
```java
@KafkaListener(topics = "orders", concurrency = "4")  // 4 threads in this JVM
```
Each thread handles its assigned partition(s). Works up to the partition count.

**Horizontal scaling (more instances):**
Deploy more instances of the consumer application. Kafka distributes partitions across all active consumers in the group (up to partition count).

**The hard limit:** You cannot have more active consumers in a group than partitions. If you need more parallelism, increase the partition count (irreversible, plan upfront).

**Partition count guidelines:**
- Start with 3x expected max consumer parallelism
- Razorpay-scale: high-throughput topics often have 30-100 partitions
- Too many partitions: more open file handles on brokers, slower leader election

**Scaling down:** Removing consumers just means remaining consumers take over the orphaned partitions — Kafka handles this automatically via rebalancing.

</details>

<details>
<summary><strong>Q: What is the difference between at-least-once and exactly-once?</strong></summary>

| | At-least-once | Exactly-once |
|---|---|---|
| **How achieved** | `acks=all` + retries + process-then-commit | Idempotent producer + transactions + `read_committed` |
| **Failure behavior** | May process a message multiple times | Each message processed exactly once end-to-end |
| **Performance** | Better throughput | ~20-40% overhead |
| **Scope** | Any consumer architecture | Kafka-to-Kafka pipelines natively; Kafka-to-DB requires idempotent DB ops |
| **Common in practice** | Yes — most production systems | Rare — only when duplicates have hard business impact |

At-least-once is far more common in practice. Most systems achieve effective exactly-once by making their consumers idempotent (deduplicate using a Redis key or DB unique constraint) rather than using Kafka's transaction API.

</details>

<details>
<summary><strong>Q: How does consumer group rebalancing work?</strong></summary>

**Trigger conditions:** Consumer joins/leaves, consumer fails heartbeat, topic partition count changes, subscription changes.

**Eager rebalancing (default):**
1. Group coordinator (a broker) receives join request or detects failure
2. Sends `RevokeParts` to all consumers — all stop and surrender partitions
3. All consumers send `JoinGroup` to coordinator
4. Coordinator selects a leader (first consumer to join)
5. Leader runs the assignment strategy (RoundRobin, Sticky, etc.)
6. Leader sends assignment to coordinator
7. Coordinator distributes assignments via `SyncGroup` response
8. All consumers resume on new partitions

**Cooperative rebalancing (CooperativeStickyAssignor):**
- Two-phase: first identify what needs to move, then move only those partitions
- Consumers keep unaffected partitions throughout
- No stop-the-world — only partitions in transit are briefly unavailable

**Static group membership (`group.instance.id`):**
- Consumer has a stable ID across restarts
- Rejoining consumer with same ID gets its old partitions back without triggering a full rebalance
- Useful for stateful consumers with local state (Kafka Streams)

</details>

<details>
<summary><strong>Q: What is log compaction and when would you use it?</strong></summary>

**What it is:** A background process that scans the log and retains only the **latest value per key**, removing older versions. Result is a condensed log containing current state for every key that ever had a message.

**Mechanism:**
- Log cleaner thread runs when `min.cleanable.dirty.ratio` is exceeded
- Scans "dirty" (uncompacted) portion of log
- Builds a key→offset map, keeping only the latest offset per key
- Writes clean segment with older duplicates removed

**Tombstone (deletion):** Produce `null` value for a key → cleaner removes all versions of that key after `delete.retention.ms`.

**Use it when:**
1. **Database CDC** — downstream services need current row state, not full change history
2. **Event sourcing state snapshots** — compact snapshot topic, keep separate event log
3. **Service config/feature flags** — services read latest config on startup from compacted topic
4. **Session/profile state** — rebuild user state from compacted topic (cheaper than replaying all events)

**Don't use it when:**
- You need complete history (use `cleanup.policy=delete` with long retention)
- Messages are not keyed (compaction has no effect)
- Time-series data where every event matters regardless of key

</details>

---

## 14. Revision Cheatsheet

### Critical Producer Configs

| Config | Safe Production Value | Why |
|---|---|---|
| `acks` | `all` | Full ISR durability |
| `enable.idempotence` | `true` | No duplicates from retries |
| `retries` | `Integer.MAX_VALUE` | Let idempotence handle ordering |
| `max.in.flight.requests.per.connection` | `5` (safe with idempotence) | Throughput without reordering |
| `linger.ms` | `5-20ms` | Larger batches for throughput |
| `batch.size` | `65536` (64KB) | More messages per request |
| `compression.type` | `lz4` | Fast compression, saves bandwidth |

### Critical Consumer Configs

| Config | Safe Production Value | Why |
|---|---|---|
| `enable.auto.commit` | `false` | Manual control prevents loss |
| `max.poll.records` | `100-500` | Balance throughput vs interval |
| `max.poll.interval.ms` | `> max processing time per batch` | Avoid false rebalances |
| `isolation.level` | `read_committed` (if EOS) | Don't read aborted txn messages |
| `partition.assignment.strategy` | `CooperativeStickyAssignor` | No stop-the-world rebalance |

### Delivery Guarantees Quick Reference

| Guarantee | Producer | Consumer | Risk |
|---|---|---|---|
| At-most-once | `acks=0` | commit → process | Message loss |
| At-least-once | `acks=all` + retries | process → commit | Duplicate processing |
| Exactly-once | idempotent + transactional | `read_committed` | Complex; 20-40% overhead |

### Common Kafka Patterns

| Pattern | Implementation |
|---|---|
| **Ordered processing per entity** | Key messages by entity ID; same key → same partition |
| **Deduplication** | Redis `SETNX` / DB unique key before processing |
| **DLQ** | `DefaultErrorHandler` + `DeadLetterPublishingRecoverer` |
| **Consumer scaling** | 1 consumer per partition max; add partitions to scale further |
| **Large messages** | Claim check pattern (S3 reference in Kafka message) |
| **Schema evolution** | Confluent Schema Registry with Avro/Protobuf backward compatibility |

### Partition Count Rules

| Situation | Recommendation |
|---|---|
| Starting out | 3x expected max consumer count |
| High-throughput production | 12-48 partitions per topic |
| Ordering required | Keep low (more partitions = harder to maintain per-key ordering) |
| After creation | Can only increase, never decrease |

---

*Battle-tested interview insight:* The #1 Kafka interview mistake is saying "Kafka guarantees ordering." The correct answer is "Kafka guarantees ordering **within a partition**." Every senior interviewer will follow up with "so how do you guarantee ordering for a specific user/order?" — and the answer is: consistent key-based partitioning.

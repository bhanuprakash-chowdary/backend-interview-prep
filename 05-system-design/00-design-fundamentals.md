# Design Fundamentals: The Universal Framework

> [!NOTE]
> This is not a design tutorial. This is the operating system that runs in your head during every interview. Master this before touching any specific design.

---

## The 45-Minute Interview Structure

Every system design interview has the same structure. Deviating from it signals inexperience.

```
┌──────────────────────────────────────────────────────────────────────┐
│                    45-MINUTE EXECUTION PLAN                          │
├────────────┬─────────────────────────────────────────────────────────┤
│  0–5 min   │ REQUIREMENTS                                            │
│            │ Ask: what must it do? what scale? what SLAs?            │
│            │ Never start designing until this is done.               │
├────────────┼─────────────────────────────────────────────────────────┤
│  5–10 min  │ CAPACITY ESTIMATION                                     │
│            │ Back-of-envelope: RPS, storage/year, bandwidth          │
│            │ Show the math. Justify technology choices.              │
├────────────┼─────────────────────────────────────────────────────────┤
│ 10–20 min  │ HIGH-LEVEL DESIGN                                       │
│            │ Draw the boxes: clients, LB, services, DB, cache        │
│            │ API contracts: endpoints, request/response shapes        │
├────────────┼─────────────────────────────────────────────────────────┤
│ 20–35 min  │ DEEP DIVE                                               │
│            │ Pick the 2 hardest components. Propose and justify.     │
│            │ Interviewer may redirect — follow their lead.           │
├────────────┼─────────────────────────────────────────────────────────┤
│ 35–45 min  │ TRADEOFFS + IMPROVEMENTS                               │
│            │ What's the bottleneck? How does it fail?                │
│            │ What would you change at 10x scale?                     │
└────────────┴─────────────────────────────────────────────────────────┘
```

> [!WARNING]
> If you spend 20 minutes on requirements and never draw anything, you have failed. If you spend 20 minutes drawing and never justify a choice, you have also failed. The structure is not negotiable.

---

## Step 1: Requirements Clarification

### Functional Requirements — What the system DOES

These define features. Ask for each:
- "Should users be able to do X?"
- "Is Y in scope for this design?"

Example (URL shortener):
- Shorten a URL and return a short code
- Redirect short code to original URL
- Custom aliases (user-specified short codes)
- URL expiry (TTL)
- Click analytics

### Non-Functional Requirements — How the system PERFORMS

These define constraints. Always ask:

| Dimension | Question to ask |
|-----------|----------------|
| Scale | "How many users? How many requests per day?" |
| Latency | "What's the P99 latency requirement for reads? Writes?" |
| Availability | "Is 99.9% acceptable or do you need 99.99%?" |
| Consistency | "Is eventual consistency okay or do you need strong consistency?" |
| Durability | "What's the tolerance for data loss?" |
| Read/Write ratio | "Is this read-heavy, write-heavy, or balanced?" |

> [!TIP]
> The interviewer is testing whether you know these questions exist. An engineer who jumps to solutions before asking about consistency requirements has never dealt with distributed systems in production.

### What to Confirm Before Designing

```
Checklist — ask these explicitly:
□ User scale: 10K DAU vs 10M DAU changes everything
□ Request rate: requests/second (derive from daily active users)
□ Data retention: 1 year vs forever vs 30 days
□ Global or single-region?
□ Mobile clients? (impacts payload size, connection behavior)
□ Consistency requirements: payments vs social feeds are different
□ Any existing infrastructure constraints?
```

---

## Step 2: Capacity Estimation

### Numbers Every Engineer Must Know

| Resource | Speed / Capacity |
|----------|-----------------|
| L1 cache reference | 0.5 ns |
| L2 cache reference | 7 ns |
| RAM reference | 100 ns |
| SSD sequential read | 500 MB/s |
| Network (datacenter) | 1–10 Gbps |
| HDD sequential read | 100–150 MB/s |
| Network round trip (same DC) | ~0.5 ms |
| Network round trip (cross-region) | 50–150 ms |
| Redis GET/SET | ~0.1–0.3 ms |
| DB query (indexed, warm) | 1–5 ms |
| DB query (cold, full scan) | seconds |

### Traffic Estimation

```
Daily active users (DAU) × actions per user per day = daily requests

1M requests/day  ÷ 86,400 sec/day = ~12 req/sec
10M requests/day = ~116 req/sec
100M requests/day = ~1,157 req/sec (~1.2K RPS)
1B requests/day  = ~11,574 req/sec (~12K RPS)

Peak = 2–3× average (always design for peak, not average)
```

### Storage Estimation

```
Formula:
Storage = (writes/day) × (bytes per record) × (retention days)

Example — URL shortener:
  1M writes/day × 600 bytes/record × 365 days × 5 years
= 1M × 600 × 1,825
= ~1 TB (easily fits on a single SSD; no sharding needed initially)

Replication factor 3× = 3 TB actual disk
```

### Bandwidth Estimation

```
Formula:
Incoming = (writes/sec) × (request size)
Outgoing = (reads/sec) × (response size)

Example — notification system:
  100M notifications/day = ~1,157/sec
  Average payload: 2 KB
  Outgoing bandwidth: 1,157 × 2 KB = ~2.3 MB/sec = ~18 Mbps (trivial)

Example — video streaming (for contrast):
  1M concurrent streams at 5 Mbps = 5 Tbps (this is CDN territory)
```

> [!NOTE]
> Estimation is not about precision. It is about being within the right order of magnitude. An answer of "500 GB" when the real answer is "1 TB" is fine. "100 MB" when the real answer is "1 TB" reveals you don't understand the math.

### Quick Estimation Reference Table

| Scenario | Estimate |
|----------|---------|
| 1M requests/day | ~12 RPS |
| 10M requests/day | ~116 RPS |
| 100M requests/day | ~1.2K RPS |
| 1B requests/day | ~12K RPS |
| 1 KB/message × 1M msg/day | ~1 GB/day |
| 1 photo (200 KB) × 1M uploads/day | ~200 GB/day |
| 1 minute video (50 MB) × 1M/day | ~50 TB/day |
| MySQL table row | ~100–500 bytes |
| Redis key-value pair | ~50–200 bytes overhead |

---

## Step 3: Core Components Toolkit

### Load Balancers

| Algorithm | How it works | Best for |
|-----------|-------------|---------|
| Round Robin | Rotate through servers sequentially | Homogeneous servers, simple setup |
| Least Connections | Route to server with fewest active connections | Long-lived connections (WebSocket, DB) |
| IP Hash / Consistent Hashing | Hash client IP to same server | Session affinity (sticky sessions) |
| Weighted Round Robin | Servers have different weights by capacity | Heterogeneous server fleet |
| Resource-Based | Route based on CPU/memory metrics | Cloud auto-scaled environments |

> [!TIP]
> For stateless HTTP APIs: Round Robin or Least Connections. For WebSocket/long-lived: Consistent Hashing or IP Hash. For databases with read replicas: Least Connections.

### CDN

- Serves static assets (JS, CSS, images, videos) from edge nodes close to users
- Cache-Control headers drive TTL behavior
- Cache invalidation: versioned URLs (`/static/app.v3.js`) or explicit purge APIs
- CDN for dynamic content: edge caching with Vary headers (advanced)

### Message Queues

| Queue | Guarantees | Retention | Consumer Model | Best for |
|-------|-----------|-----------|----------------|---------|
| Kafka | At-least-once, ordered per partition | Configurable (days/forever) | Pull (consumer groups) | High-throughput, replay, event sourcing |
| RabbitMQ | At-least-once or exactly-once (with transactions) | Until consumed | Push + Pull | Task queues, complex routing |
| AWS SQS | At-least-once | Up to 14 days | Pull | Simple async decoupling, AWS-native |
| Redis Streams | At-least-once | Configurable | Consumer groups | Low-latency, simple event streaming |

**When to use async messaging:**
- Downstream service can tolerate delay
- Producer and consumer need independent scalability
- Backpressure needed (consumer slower than producer)
- Audit log / event replay needed

### Cache Layers

```
Request
  │
  ▼
L1: Application-local cache (Caffeine/Guava)
    Pros: zero network latency
    Cons: not shared across instances, stale across deployments
  │ cache miss
  ▼
L2: Distributed cache (Redis/Memcached)
    Pros: shared state, fast (sub-ms), supports complex data structures
    Cons: network hop, single point if not clustered
  │ cache miss
  ▼
L3: CDN / reverse proxy cache (Nginx, Cloudflare)
    Pros: global edge presence, absorbs traffic before it hits origin
    Cons: only for HTTP-cacheable content, harder to invalidate
  │ cache miss
  ▼
Database (source of truth)
```

### Database Selection Framework

| Use Case | Technology | Why |
|----------|-----------|-----|
| Relational data with ACID transactions | PostgreSQL / MySQL | Foreign keys, joins, transactions |
| High write throughput, flexible schema | Cassandra / DynamoDB | LSM-tree writes, wide-column partitioning |
| Simple key-value, low latency | Redis / DynamoDB | O(1) lookup, in-memory |
| Full-text search, faceted filtering | Elasticsearch | Inverted index, relevance scoring |
| Time-series data (metrics, IoT) | InfluxDB / TimescaleDB | Compression, downsampling, range queries |
| Graph data (social networks) | Neo4j / Amazon Neptune | Graph traversal without expensive JOINs |
| Document store | MongoDB | Nested documents, schema flexibility |

---

## Step 4: Scalability Patterns

### Horizontal vs Vertical Scaling

| Dimension | Vertical (Scale Up) | Horizontal (Scale Out) |
|-----------|--------------------|-----------------------|
| Mechanism | Bigger server | More servers |
| Cost | Exponential beyond a point | Roughly linear |
| Complexity | Simple (no code changes) | Requires stateless design |
| Limit | Hardware ceiling (~96 cores, 12 TB RAM) | Near unlimited |
| Failure mode | Single point of failure | Graceful partial degradation |
| Database | Read replicas can help | Sharding required for writes |

**Rule of thumb:** Vertical scale first (simpler), horizontal scale when hitting limits.

### Stateless Services — The Prerequisite for Horizontal Scale

A stateless service stores no local state between requests. Session data, user context, and intermediate computations live in Redis or a database — not in server memory.

```
Stateful (cannot scale out easily):
  Request 1 → Server A (stores session in memory)
  Request 2 → Server B (no session → 401)

Stateless (scales out freely):
  Request 1 → Server A (reads session from Redis)
  Request 2 → Server B (reads session from Redis → works)
```

### Database Read Replicas

```
                    ┌─────────────────┐
                    │  Primary DB      │
                    │  (reads+writes) │
                    └────────┬────────┘
                             │ async replication
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
         Replica 1      Replica 2      Replica 3
         (reads)        (reads)        (reads)
```

- Write to primary, read from replicas
- Replication lag: typically < 100ms but can spike
- Risk: read-your-own-write inconsistency — mitigate by reading from primary for 1 second after a write (or route to primary by user session)

### Caching Strategies

| Strategy | Flow | Pros | Cons |
|----------|------|------|------|
| Cache-Aside (Lazy Loading) | App checks cache → miss → read DB → write cache | Simple, only caches what's needed | Cache miss penalty, stale data risk |
| Read-Through | Cache sits in front of DB, populates on miss | App logic simpler | Cold start penalty, cache library needed |
| Write-Through | Write to cache and DB simultaneously | No staleness | Write latency doubles, wasted cache (write-heavy data may never be read) |
| Write-Behind (Write-Back) | Write to cache, async flush to DB | Low write latency | Data loss risk if cache fails before flush |
| Refresh-Ahead | Cache proactively refreshes near-expiry | Low latency for hot data | Wastes resources if prediction is wrong |

### Sharding Strategies

| Strategy | How | Pros | Cons |
|----------|-----|------|------|
| Range-based | Shard by ID range (0–1M on shard 1, etc.) | Range queries easy | Hotspots if data is skewed |
| Hash-based | Hash(key) % N shards | Even distribution | Range queries cross all shards |
| Directory-based | Lookup table maps key → shard | Flexible, shard migration easy | Lookup table is a bottleneck |
| Geographic | Shard by region | Data residency, low latency | Hotspots if regions unequal |
| Consistent Hashing | Ring-based, add/remove nodes without full reshuffle | Minimal rebalancing | Slightly uneven distribution without virtual nodes |

> [!WARNING]
> Sharding adds massive operational complexity. Exhaust all other options first: vertical scaling, read replicas, caching, query optimization. Shard as a last resort.

---

## Step 5: Reliability Patterns

### Circuit Breaker

```
States:
  CLOSED → normal operation, requests pass through
  OPEN   → failures exceeded threshold, requests fail fast (no call to downstream)
  HALF-OPEN → after timeout, allow one probe request
              ├── success → CLOSED
              └── failure → OPEN again

Configuration:
  failure threshold: 50% in 10-second window
  wait duration in OPEN: 30 seconds
  probe count in HALF-OPEN: 3 requests
```

Prevents cascading failures. When payment-service is down, order-service should not queue up 10,000 pending HTTP connections.

### Retry with Exponential Backoff + Jitter

```java
// Pattern — do NOT retry without jitter
long delay = Math.min(
    baseDelay * Math.pow(2, attempt),
    maxDelay
);
// Add jitter to prevent thundering herd
delay = delay + random.nextLong(jitterRange);
```

| Retry attempt | Base delay | With jitter |
|---------------|-----------|------------|
| 1 | 100ms | 87ms |
| 2 | 200ms | 213ms |
| 3 | 400ms | 378ms |
| 4 | 800ms | 831ms |
| 5 | 1,600ms | 1,542ms |

> [!WARNING]
> Retrying without jitter causes "thundering herd" — all clients back off for the same duration and hammer the recovering service simultaneously. Jitter staggers retries.

### Bulkhead Isolation

Separate thread pools (or connection pools) per downstream service. If payment-service is slow, it consumes its thread pool, not the shared pool used by inventory-service.

```
Without bulkhead:
  Shared thread pool (200 threads)
  payment-service slow → consumes 200 threads → inventory-service starved

With bulkhead:
  payment-service pool: 50 threads
  inventory-service pool: 50 threads
  notification-service pool: 50 threads
  → payment-service degrades in isolation
```

### Health Checks

| Type | What it checks | Used by |
|------|---------------|---------|
| Liveness probe | Is the process alive? (not deadlocked) | Kubernetes — kill and restart if failed |
| Readiness probe | Is it ready to serve traffic? (DB connected, cache warm) | Load balancer — remove from rotation if failed |
| Startup probe | Did it finish startup? | Kubernetes — delay liveness checks for slow-starting apps |

### Graceful Degradation

When a component fails, serve a degraded but functional response rather than returning an error:

- Recommendation service down → return most popular items instead of personalized
- Inventory check down → show item, let user add to cart, check at checkout
- Real-time price update service down → show last known price with staleness indicator

---

## Step 6: Common Tradeoffs Table

This is what the interviewer is testing. Know these cold.

| Tradeoff | Option A | Option B | Pick A when | Pick B when |
|----------|---------|---------|------------|------------|
| Consistency vs Availability | Strong consistency | High availability (eventual) | Payments, inventory, user auth | Social feeds, analytics, recommendations |
| Latency vs Throughput | Low latency (small batches) | High throughput (large batches) | Real-time systems, user-facing APIs | Data pipelines, analytics, bulk imports |
| Normalization vs Denormalization | 3NF relational schema | Denormalized / materialized | Write-heavy, data integrity critical | Read-heavy, JOIN performance bottleneck |
| Push vs Pull | Server pushes to client | Client polls server | Real-time, low-latency updates | Async, batch, client controls timing |
| Sync vs Async | Synchronous processing | Asynchronous (queue-based) | Simple flow, need immediate response | Decoupling needed, failure tolerance, scale |
| SQL vs NoSQL | Relational DB | Document/Wide-column | ACID, complex queries, joins | Horizontal scale, flexible schema, high write |
| Monolith vs Microservices | Single deployable unit | Independent services | Early stage, small team, simple domain | High scale, independent scaling needs, large team |
| Single-region vs Multi-region | One region | Active-active multi-region | Cost constraints, low global traffic | < 100ms globally, disaster recovery |

---

## Step 7: Interview Execution Tips

### Think Out Loud — Always

The interviewer is grading your process, not your final answer. Say:
- "I'm considering X vs Y here. X gives us lower latency but Y gives us stronger consistency. Given the payment use case, I'll go with Y."
- "I don't know the exact Cassandra row size limits off the top of my head, but I know wide rows can get large, so I'd add a secondary partition key on month/year."

### Start Simple, Layer Complexity

Start with the minimal working system. Then add:
- Caching (to reduce load)
- Queue (to add resilience)
- Sharding (to scale writes)
- Multi-region (to add availability)

### Proactively Raise Bottlenecks

After drawing the high-level design: "The database is the obvious bottleneck here. Let me add a cache layer and talk about when we'd need read replicas."

This signals production experience. You've seen bottlenecks before.

### State What You're Not Solving

"I'm going to set aside multi-region failover for now — that requires consensus on data replication strategy, which is a separate discussion. I'll note it as a future concern."

### Ask "What If 10x?" to Show Scalability Thinking

After presenting your design: "Does the interviewer want me to scale this to 10x? I see a few places that would break..."

This shows you're thinking ahead.

---

## Revision Cheatsheet

```
THE FRAMEWORK (30-second version)
1. Requirements: Functional + Non-functional (scale, latency, consistency)
2. Estimate: RPS, storage, bandwidth — show the math
3. High-level: LB → Services → Cache → DB
4. Deep dive: the 2 hardest components
5. Tradeoffs: what breaks at 10x? what's the consistency model?

NUMBERS TO KNOW
  1M req/day = 12 RPS
  100M req/day = 1.2K RPS
  1B req/day = 12K RPS
  Peak = 3× average
  SSD: 500 MB/s read
  Redis: sub-millisecond
  Network round trip: 0.5ms (same DC)

CACHING STRATEGIES
  Cache-aside: app checks cache first (most common)
  Write-through: write cache + DB together (no staleness)
  Write-behind: write cache, async flush (risk: loss)

SHARDING
  Hash: even distribution, cross-shard range queries
  Range: range queries easy, hotspot risk
  Consistent hash: minimal rebalancing on node add/remove

RELIABILITY PATTERNS
  Circuit breaker: fail fast when downstream is unhealthy
  Retry + jitter: don't thundering-herd a recovering service
  Bulkhead: isolate failure blast radius
  Graceful degradation: degraded > unavailable
```

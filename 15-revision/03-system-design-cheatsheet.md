# System Design — Rapid Revision Cheatsheet

> [!TIP]
> **System design interviews reward structured communication, not just technical knowledge.** The candidate who clearly defines requirements, estimates capacity, and walks through trade-offs beats the one who jumps to tech stacks. Use this framework every time.

---

## 1. The 45-Minute Interview Structure

| Time | Activity | Goal | Red Flag If You... |
|------|----------|------|--------------------|
| **0-5 min** | Requirements gathering | Clarify functional + non-functional requirements | Jump to designing immediately |
| **5-10 min** | Capacity estimation | Scale numbers, storage, bandwidth | Skip this entirely |
| **10-15 min** | High-level design | Components, data flow, API contracts | Design components without data flow |
| **15-30 min** | Deep dive (2-3 areas) | Go deep on interviewer's chosen area | Stay shallow everywhere |
| **30-40 min** | Scale & fault tolerance | Handle the hard parts | Ignore failure scenarios |
| **40-45 min** | Trade-offs & alternatives | Justify choices | Defend only one approach rigidly |

**Questions to ask in the first 5 minutes:**
- "How many users are we designing for? DAU/MAU?"
- "What's the read:write ratio?"
- "What consistency level is required? Strong or eventual?"
- "Any geographic distribution requirements?"
- "What are the top 2-3 functional requirements — what can we deprioritize?"

---

## 2. Capacity Estimation Cheat Card

### Core Numbers to Memorize

| Metric | Value | Notes |
|--------|-------|-------|
| **Seconds in a day** | 86,400 (~100K) | Always round to 100K |
| **1M req/day** | ~12 req/sec | 1M ÷ 86,400 |
| **10M req/day** | ~120 req/sec | The most common interview scale |
| **100M req/day** | ~1,200 req/sec | Mid-size product company |
| **1B req/day** | ~12,000 req/sec | Google/Meta scale |
| **1M DAU × 10 req/session** | 10M req/day → 120 RPS | Standard assumption |
| **1Gbps** | 125 MB/s | Network bandwidth conversion |
| **SSD read** | ~500 MB/s | Sequential; random ~100K IOPS |
| **RAM** | ~10 GB/s | In-memory operations |
| **RTT same DC** | <1ms | Cross-DC: 10-100ms |

### Storage Estimation

| Object | Approximate Size | 1M records | 1B records |
|--------|-----------------|------------|------------|
| User profile | 1 KB | 1 GB | 1 TB |
| Tweet/post text | 280 bytes | 280 MB | 280 GB |
| Photo (compressed) | 200 KB | 200 GB | 200 TB |
| Video (1 min, 720p) | 50 MB | 50 TB | 50 PB |
| URL mapping record | 500 bytes | 500 MB | 500 GB |
| Payment transaction | 2 KB | 2 GB | 2 TB |

### Quick Formula Template
```
Traffic:
  DAU: X million
  Requests per user per day: Y
  Total: X * Y million req/day → (X*Y * 10^6) / 86,400 ≈ RPS

Storage:
  Daily new records: Z million
  Record size: S KB
  Daily storage: Z * S GB
  5-year storage: Z * S * 365 * 5 GB (with replication: ×3)

Bandwidth:
  Peak RPS × Payload size = Ingress bandwidth
```

---

## 3. Database Selection Guide

| Scenario | Choose | Why |
|----------|--------|-----|
| Transactional data, ACID required | PostgreSQL / MySQL | Full SQL, joins, strong consistency |
| High write throughput, simple schema | Cassandra / DynamoDB | LSM tree, horizontal scale, no joins |
| Flexible schema, document model | MongoDB | JSON-native, embedded docs, horizontal |
| Real-time leaderboard / sorted sets | Redis | In-memory sorted sets, O(log n) rank ops |
| Graph relationships (social, fraud) | Neo4j / Amazon Neptune | Traversal > 3 hops is catastrophic in SQL |
| Time-series data (metrics, IoT) | InfluxDB / TimescaleDB | Column compression, time-range queries |
| Full-text search | Elasticsearch | Inverted index, relevance scoring |
| Analytics / OLAP | Redshift / BigQuery / ClickHouse | Columnar, vectorized, no OLTP |
| Session / cache | Redis | Sub-millisecond, TTL support, data structures |
| Multi-region active-active | DynamoDB / Cosmos DB | Multi-master replication built-in |
| Payments / financial | PostgreSQL | ACID, advisory locks, row-level locking |

> [!NOTE]
> **Polyglot persistence is the right answer at scale.** Most production systems use PostgreSQL (source of truth) + Redis (cache/sessions) + Elasticsearch (search) together.

---

## 4. Caching Strategies

| Strategy | When to Use | Consistency | Complexity | Stale Risk |
|----------|------------|-------------|------------|------------|
| **Cache-aside (Lazy)** | Read-heavy, tolerate stale | Eventual | Low | Yes — on miss, reads DB |
| **Write-through** | Read + write, fresh data required | Strong | Medium | No — always updated |
| **Write-behind (async)** | Very write-heavy, DB is bottleneck | Eventual | High | Yes — async write lag |
| **Read-through** | Abstracted cache layer | Eventual | Medium | No — cache fills automatically |
| **Refresh-ahead** | Predictable access patterns | Eventual | High | Minimal — pre-warmed |

**Cache eviction policies:**
- **LRU (Least Recently Used):** Most common; good for temporal locality
- **LFU (Least Frequently Used):** Better for hot data that's accessed repeatedly
- **TTL-based:** Explicit expiry; use for session data, auth tokens
- **FIFO:** Simple, no frequency tracking; rarely optimal

**Cache invalidation strategies:**
- **Event-driven invalidation:** DB change fires event → invalidate cache key (most consistent)
- **TTL expiry:** Simple but always has stale window
- **Write-through:** Updates cache synchronously with DB write
- **Version-tagged keys:** `user:123:v5` — bump version on write, old key auto-expires

---

## 5. Messaging: Kafka vs SQS vs Redis Streams

| Feature | Apache Kafka | AWS SQS | Redis Streams |
|---------|-------------|---------|---------------|
| **Model** | Pub-sub + log | Queue | Append-only log |
| **Retention** | Days/weeks (configurable) | Up to 14 days | Memory-bounded |
| **Ordering** | Per-partition | Per FIFO queue only | Per stream |
| **Consumer groups** | Yes (stateful offsets) | Yes (but invisible) | Yes (XREADGROUP) |
| **Replay** | Yes (seek to offset) | No | Yes (by ID) |
| **Throughput** | Very high (millions/sec) | High | High (in-memory) |
| **Latency** | ~5-10ms | ~1ms (best effort) | <1ms |
| **Delivery** | At-least-once / exactly-once | At-least-once | At-least-once |
| **Dead letter** | Manual (DLQ topic) | Built-in DLQ | Manual |
| **Schema** | Schema Registry (Avro/Protobuf) | Raw bytes/JSON | Raw |
| **Use case** | Event streaming, audit log, analytics | Decoupled microservices, SQS+Lambda | Lightweight event bus, activity feeds |
| **Infra overhead** | High (Zookeeper/KRaft, brokers) | Zero (managed) | Minimal (Redis cluster) |

---

## 6. Common Patterns Quick Reference

| Pattern | When to Use | Core Mechanism | Key Trade-off |
|---------|------------|----------------|---------------|
| **Circuit Breaker** | Calling unreliable external service | State machine: CLOSED → OPEN → HALF-OPEN | Adds latency; false positives possible |
| **Rate Limiter** | Protect API from overload | Token bucket / sliding window counter | Must be distributed (Redis) in multi-instance |
| **Saga** | Distributed transaction across services | Sequence of local TXs with compensating TXs | Complex rollback logic; no true ACID |
| **Outbox Pattern** | Reliable event publishing with DB writes | Write event to outbox table in same TX; poll/CDC publishes | Small latency; requires CDC or polling |
| **CQRS** | High read-write asymmetry | Separate read model (optimized) from write model | Eventual consistency; complex to maintain sync |
| **Event Sourcing** | Audit trail, temporal queries, replay | Store events not state; derive state from events | Complex queries; large storage; steep learning curve |
| **Bulkhead** | Isolate failures across features | Separate thread pools / connection pools per service | Resource waste; higher memory |
| **Idempotency** | Safe retries in payment/order systems | Idempotency key → dedupe store; return cached response | Key storage overhead; expiry policy needed |
| **Scatter-Gather** | Parallel calls to N services, merge result | Fan-out async calls, aggregate with timeout | Partial results; slowest service = total latency |
| **Sidecar** | Cross-cutting infra (logging, mTLS) in service mesh | Co-located proxy container handles infra concerns | Operational complexity; Kubernetes-dependent |

---

## 7. Load Balancing Algorithms

| Algorithm | How It Works | Use Case | Sticky Sessions? |
|-----------|-------------|----------|-----------------|
| **Round Robin** | Distribute in sequence | Homogeneous servers, stateless | No |
| **Weighted Round Robin** | Round robin with capacity weights | Heterogeneous servers | No |
| **Least Connections** | Route to server with fewest active connections | Long-lived connections, variable request time | No |
| **Least Response Time** | Route to fastest responding server | Latency-sensitive APIs | No |
| **IP Hash** | Hash client IP → server | Session affinity (legacy) | Yes |
| **Consistent Hashing** | Minimize remapping on server add/remove | Distributed caches, sharded services | Partial |
| **Random** | Random server selection | Simple, low overhead, stateless | No |
| **Resource-Based** | Route based on server CPU/memory | Adaptive, complex workloads | No |

---

## 8. 10 Things That ALWAYS Impress in System Design

1. **Quantify everything.** "We need ~120 RPS based on 10M req/day" beats "we'll need some servers."
2. **Mention failure modes first.** "Let's design for 99.99% uptime — what breaks if our DB primary dies?"
3. **Justify database choice with specifics.** "PostgreSQL because payments require ACID and we need row-level locking for balance updates."
4. **Draw the data flow, not just components.** Show how a request travels from client to DB and back, with every hop labeled.
5. **Bring up idempotency for write operations.** Interviewers love when you proactively say "we need idempotency keys here."
6. **Discuss hot partitions.** "If we shard by user_id, celebrity users create hot spots — we'd use consistent hashing with virtual nodes."
7. **Propose observability.** "I'd add distributed tracing (Jaeger/Zipkin), metrics (Prometheus), and alerts on P99 latency spikes."
8. **State what you're NOT solving.** "For now, I'll skip auth/CDN/billing to focus on the core data flow — is that ok?"
9. **Mention the CAP trade-off for your choice.** "Cassandra is AP — we accept eventual consistency for this use case."
10. **Push back intelligently on scale.** "At 100 RPS, a single Postgres with read replicas handles this easily — we don't need Cassandra yet."

---

## 9. 10 Common System Design Mistakes

1. **Jumping to microservices immediately.** A monolith is the right answer for day-1 at 10K users. Design for current scale, mention migration path.
2. **Forgetting CAP theorem trade-offs.** Saying "I'll use Cassandra" without explaining which of consistency/availability you're sacrificing.
3. **Ignoring the write path.** Candidates design reads well but forget write amplification, WAL, replication lag.
4. **Not defining API contracts.** Components mean nothing without interface definitions — show at least 2-3 key endpoints.
5. **"Just cache everything."** What's the invalidation strategy? What's the TTL? What happens on a cold start?
6. **Single point of failure everywhere.** Load balancer, database, cache — all need HA design.
7. **Ignoring eventual consistency implications.** If you choose eventual consistency, explain what the user experience is during the inconsistency window.
8. **Over-engineering for day-1.** Kafka + CQRS + Event Sourcing for a startup with 100 users. Shows poor judgment.
9. **Not handling retries/timeouts.** Every external call needs: timeout, retry with backoff, circuit breaker. Mention it.
10. **No monitoring/alerting.** A production system without observability is an unfinished design. Always mention it, even briefly.

---

## 10. Systems Reference — CAP & Consistency

| System | CAP Category | Consistency Model | Use When |
|--------|-------------|-------------------|----------|
| **PostgreSQL** | CA (single node) / CP (distributed) | Strong (ACID) | Financial data, transactional systems |
| **MySQL** | CA / CP with replication | Strong (with sync replication) | General-purpose relational |
| **Cassandra** | AP | Eventual (tunable CL) | High-write, time-series, cross-region |
| **DynamoDB** | AP (default) / CP (strong reads) | Eventual / Strong (opt-in) | Serverless, AWS-native, key-value |
| **MongoDB** | CP (default) | Eventual (default) / Strong (sessions) | Document model, flexible schema |
| **Redis (single)** | CA | Strong (single node) | Cache, sessions, real-time structures |
| **Redis Cluster** | AP | Eventual (async replication) | Distributed cache at scale |
| **ZooKeeper** | CP | Strong (Zab consensus) | Distributed coordination, leader election |
| **etcd** | CP | Strong (Raft consensus) | Kubernetes config, distributed locks |
| **Elasticsearch** | AP | Eventual (near real-time) | Search, log analytics |
| **HBase** | CP | Strong | Large-scale sparse tables, Hadoop ecosystem |
| **CockroachDB** | CP | Serializable (Paxos-based) | Globally distributed SQL |
| **Spanner** | CP | External consistency (TrueTime) | Global strong consistency at Google scale |

> [!NOTE]
> **CAP is a simplification.** In practice, use **PACELC** (Partition, Availability, Consistency, Else, Latency, Consistency) — because even without partitions, there's a latency vs consistency trade-off that matters for system design.

---

*Last updated: Pre-interview revision. Reference `04-database-cheatsheet.md` for deeper DB internals.*

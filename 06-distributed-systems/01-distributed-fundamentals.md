# Distributed Systems Fundamentals

> Every production incident in a distributed system traces back to a violated assumption.
> This chapter is about knowing which assumptions are always false.

---

## 1. The 8 Fallacies of Distributed Computing

Peter Deutsch (Sun Microsystems, 1994) codified the lies every distributed system developer eventually discovers the hard way. Memorize these — they are the foundation of every distributed design decision.

| # | Fallacy | Reality | Design Implication |
|---|---|---|---|
| 1 | The network is reliable | Packets drop, connections reset, routers crash | Use retries, timeouts, circuit breakers |
| 2 | Latency is zero | Every network hop adds latency (10–100ms cross-region) | Design for async; cache aggressively |
| 3 | Bandwidth is infinite | Cloud egress costs money; large payloads cause congestion | Compress payloads; paginate; avoid chatty APIs |
| 4 | The network is secure | Traffic is interceptable; services can be spoofed | mTLS, service mesh, zero-trust networking |
| 5 | Topology doesn't change | Pods restart, IPs change, nodes are replaced | Use service discovery, not hardcoded IPs |
| 6 | There is one administrator | Multiple teams own different services | Design for independent deployability |
| 7 | Transport cost is zero | Network calls have real CPU, latency, and financial cost | Batch calls; avoid N+1 remote patterns |
| 8 | The network is homogeneous | Services run on different OS, JVM versions, serialization formats | Use versioned APIs; defensive deserialization |

> [!WARNING]
> In interviews, when asked "what are the challenges of microservices?" — do NOT list generic bullet points. Anchor your answer to specific fallacies you've been burned by in production. "We assumed the inventory service would respond within 200ms — violating fallacy #2 caused cascading timeouts."

---

## 2. The Two Generals Problem — Why Certainty Is Impossible

**The Problem:** Two armies need to coordinate an attack. They can only communicate via messengers that may be captured. Army A sends "attack at dawn" — Army B receives it and sends an acknowledgment. But Army A doesn't know if the ack arrived. Army B doesn't know if their ack was received.

**No matter how many messages are exchanged, neither side can ever be 100% certain the other received confirmation.**

### Why This Matters for Engineering

This is the formal proof that **reliable delivery over an unreliable network is provably impossible**. Every distributed protocol is a tradeoff against this fundamental limit.

```
Producer → [network] → Consumer
  │                       │
  └── Did it arrive? ─────┘
         ↑
    You can never be 100% sure
    without sacrificing availability
```

**Practical Implications:**
- HTTP POST: Did the server receive it before connection reset? Unknown.
- Kafka produce: Did the broker commit before the ack was lost? Possible.
- Database commit: Was the commit written before the crash? Depends on `fsync`.

This is why **idempotency** exists — since we can't guarantee delivery, we design systems to tolerate duplicate delivery safely.

---

## 3. Byzantine Fault Tolerance (Brief)

Two Generals assumes honest-but-unreliable messengers. **Byzantine faults** assume malicious or arbitrarily incorrect nodes — a node can send conflicting information to different nodes simultaneously.

**When it matters:** Blockchain consensus (Bitcoin PoW, Ethereum PoS), aerospace control systems, multi-tenant systems where nodes aren't fully trusted.

**When it doesn't matter:** Most corporate distributed systems assume crash-stop failures (a failed node stops responding, it doesn't lie). Raft and Paxos do **not** handle Byzantine faults — they assume nodes are honest.

> [!NOTE]
> For Java backend interviews at product companies, you will not be asked to implement BFT. But mentioning it when discussing Raft's limitations shows depth.

---

## 4. Consensus Algorithms

Consensus = getting multiple nodes to agree on a single value, even when some nodes fail.

### 4.1 Paxos — Concept

Paxos (Lamport, 1989) was the first proven consensus algorithm. It proceeds in two phases:
- **Phase 1 (Prepare/Promise):** A proposer asks acceptors to promise not to accept older proposals.
- **Phase 2 (Accept/Accepted):** If a majority promises, the proposer sends the value; acceptors accept if they haven't promised to a newer proposal.

**Why Paxos is not widely implemented directly:** It's notoriously difficult to implement correctly. "Multi-Paxos" (for log replication) requires significant engineering. Most systems use Raft instead.

### 4.2 Raft — The Production Algorithm

Raft was designed to be **understandable** — same guarantees as Paxos, but with clearly separated concerns. Used in: etcd, Consul, CockroachDB, TiKV, and Kafka KRaft.

#### Leader Election

```
All nodes start as FOLLOWERS.
If a follower receives no heartbeat within election timeout (150–300ms):
  → Becomes CANDIDATE
  → Increments term number
  → Votes for itself
  → Sends RequestVote RPC to all peers

A candidate wins if it receives votes from a MAJORITY (N/2 + 1).
The winner becomes LEADER and starts sending heartbeats.

If two candidates tie → election timeout triggers new round with randomized delays.
```

#### Log Replication

```
CLIENT  →  LEADER  →  FOLLOWERS (replicate)
              │
              └── When majority acknowledges → COMMIT
                  → Send committed index to followers
                  → Apply to state machine
```

**Committed = durable**: Once a leader commits an entry, it will be present on any future leader (guaranteed by election constraint: a candidate can only win if its log is at least as up-to-date as the majority).

#### Key Raft Properties

| Property | Mechanism |
|---|---|
| Leader completeness | Only candidates with up-to-date logs can win elections |
| Log matching | If two logs agree at index i, they agree on all entries before i |
| State machine safety | If a server applies a log entry at index i, no other server applies a different entry at i |

#### How Kafka Uses Raft (KRaft Mode)

Before KRaft (Apache Kafka 2.8+), Kafka used ZooKeeper for metadata management (leader election, topic/partition metadata). ZooKeeper was a separate system, a separate failure domain, and a scaling bottleneck.

**KRaft (Kafka Raft):** A subset of Kafka brokers act as **controllers** that maintain metadata via Raft consensus. The active controller is the Raft leader. Eliminates ZooKeeper dependency entirely.

```
┌─────────────────────────────────────────┐
│  KRaft Controller Quorum (3 controllers) │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  │
│  │ LEADER  │  │FOLLOWER │  │FOLLOWER │  │
│  │(active  │  │         │  │         │  │
│  │controller)│  │         │  │         │  │
│  └────┬────┘  └─────────┘  └─────────┘  │
└───────┼─────────────────────────────────┘
        │ Metadata log replication
┌───────▼──────────────────────────────────┐
│           Kafka Brokers (data plane)      │
└──────────────────────────────────────────┘
```

**Improvements with KRaft:**
- Faster cluster startup (metadata in Kafka log, not ZooKeeper)
- Supports 1M+ partitions (vs ~200K with ZooKeeper)
- Single deployment unit — no ZooKeeper cluster to manage

---

## 5. Time in Distributed Systems

**Core problem:** There is no globally synchronized clock. NTP synchronization has drift. A "happens before" relationship cannot be determined by wall clock alone.

### 5.1 Wall Clock vs Logical Clock

| Type | Source | Problem |
|---|---|---|
| Wall clock | System clock (NTP synced) | Can jump backward (NTP correction), drift between machines |
| Logical clock | Monotonically increasing counter | No drift, but no real-time meaning |

### 5.2 Lamport Timestamps

Lamport (1978): A simple algorithm to impose a partial order on events across distributed processes.

**Rules:**
1. Each process maintains a counter `C`, initialized to 0.
2. Before each event, increment: `C = C + 1`.
3. When sending a message, attach `C` as the timestamp.
4. When receiving a message with timestamp `T`: `C = max(C, T) + 1`.

```
Process A:  1 ──────────── 2 ──── 4 ─────────── 5
                            │      ↑
                         send    receive
                            │      │
Process B:  1 ──── 2 ────── 3 ──── 3 ──── 4 ─────
```

**Limitation:** Lamport timestamps give partial order — if `LC(a) < LC(b)`, then `a` might have happened before `b`, but we can't be certain. `LC(a) > LC(b)` tells us nothing.

### 5.3 Vector Clocks

Vector clocks solve Lamport's limitation by tracking causality precisely.

Each process maintains a **vector** of counters, one per process.

```
Processes: A, B, C
Vector format: [A, B, C]

A sends message: A's vector = [1, 0, 0]  → attached to message
B receives, updates: B's vector = [1, 1, 0] (max of each, then increment own)
B sends to C: [1, 2, 0]
C receives, updates: C's vector = [1, 2, 1]
```

**Comparison:** Vector `V1` happened-before `V2` if every element of `V1 ≤ V2` and at least one is strictly less. If neither is less than the other — **concurrent events** (no causal relationship).

**Used in:** Amazon Dynamo, Riak, CRDTs for conflict detection.

### 5.4 Why Distributed Systems Can't Trust Time

- **Google's TrueTime API (Spanner):** Returns a time interval `[earliest, latest]` — acknowledges uncertainty. Spanner uses this to implement external consistency by waiting out the uncertainty window before committing.
- **Problem with `System.currentTimeMillis()`:** Clock drift between two JVMs can be 100ms+. If you use wall clock to order events across services, you will get it wrong.
- **Production rule:** For ordering events across services, use logical timestamps or a centralized sequence generator (Snowflake IDs, database sequences), not wall clocks.

> [!WARNING]
> Never use `System.currentTimeMillis()` to determine which of two distributed events happened first. This is a common bug in event-sourced systems and audit logs.

---

## 6. Consistency Models

### 6.1 Strong Consistency (Linearizability)

Every read returns the most recent write. The system behaves as if there is one copy of the data.

**How achieved:** All reads and writes go through a single Raft/Paxos leader. The leader ensures ordering.

**Cost:** Latency (must round-trip to leader), availability (leader failure = outage until new leader elected).

**Used in:** etcd, ZooKeeper, CockroachDB (default), Google Spanner.

### 6.2 Eventual Consistency via Gossip

Nodes eventually converge to the same state after no more updates occur. Updates propagate lazily via gossip protocol.

**How gossip works:** Each node periodically picks a random peer and exchanges state. Convergence time is `O(log N)` rounds for N nodes.

**Used in:** Cassandra, DynamoDB, Redis Cluster metadata, service mesh membership (Consul, Serf).

**For engineers:** Eventual consistency is suitable when staleness is tolerable (social media feed, product catalog) but catastrophic for financial state.

### 6.3 Causal Consistency

If operation A causally precedes operation B, then every process that sees B also sees A. Concurrent operations may be seen in different orders by different processes.

**Stronger than eventual consistency, weaker than strong consistency.**

**Implementation:** Vector clocks or version vectors to track causal dependencies.

| Model | Freshness Guarantee | Availability | Latency |
|---|---|---|---|
| Linearizable (Strong) | Latest value always | Lower (leader dependency) | Higher |
| Sequential | All processes see same order | Medium | Medium |
| Causal | Causes seen before effects | Higher | Lower |
| Eventual | Converges eventually | Highest | Lowest |

---

## 7. Service Discovery

### The Problem

Microservices can't hardcode IP addresses — pods restart, IPs change, auto-scaling adds/removes instances.

### 7.1 DNS-Based Discovery

- Each service name resolves to a DNS record with the service's current IPs.
- **Kubernetes:** Service DNS (`my-service.namespace.svc.cluster.local`) resolved by kube-dns/CoreDNS.
- **Limitation:** DNS TTL means stale records during updates. Load balancing at DNS level is coarse-grained.

### 7.2 Client-Side Discovery (Eureka Pattern)

```
┌──────────────┐    register/heartbeat    ┌──────────────┐
│  Service B   │ ───────────────────────► │  Eureka      │
│  (provider)  │                          │  Server      │
└──────────────┘                          └──────┬───────┘
                                                 │ fetch registry
┌──────────────┐    lookup + direct call         │
│  Service A   │ ◄───────────────────────────────┘
│  (consumer)  │ ───────────────────────► Service B directly
└──────────────┘
```

Client fetches the registry, caches it, and load balances itself (Ribbon/Spring Cloud LoadBalancer).

**Pros:** No extra hop, client controls load balancing.
**Cons:** Each client needs discovery logic; registry becomes critical.

### 7.3 Server-Side Discovery (Consul/Nginx)

Client calls a load balancer or proxy (Nginx, AWS ALB, Envoy). The proxy queries the registry and routes to the appropriate instance.

**Pros:** Language-agnostic; simpler clients.
**Cons:** Extra network hop; proxy is a single point of failure (mitigated by HA proxy deployment).

### Health Checks

Service registry requires health checks to remove dead instances:
- **Active (HTTP probe):** Registry polls `/actuator/health` periodically.
- **Passive (heartbeat):** Service sends heartbeats to registry; missing heartbeat = deregister.
- **Spring Boot Actuator + Consul:** Register on startup, send heartbeats, deregister on graceful shutdown.

```yaml
# application.yml — Consul registration with health check
spring:
  cloud:
    consul:
      host: consul-server
      port: 8500
      discovery:
        health-check-path: /actuator/health
        health-check-interval: 10s
        instance-id: ${spring.application.name}:${random.value}
```

---

## 8. Load Balancing Algorithms

| Algorithm | How It Works | Best For | Pitfall |
|---|---|---|---|
| Round Robin | Requests rotate across instances | Stateless, homogeneous servers | Ignores server load |
| Weighted Round Robin | Instances get proportional share based on weight | Heterogeneous server capacity | Static weights don't reflect dynamic load |
| Least Connections | Route to instance with fewest active connections | Long-lived connections (WebSocket, gRPC) | Doesn't account for request cost |
| Random | Random selection | Simple stateless services | No guarantees |
| IP Hash | Hash client IP → instance | Session affinity | Hot spots if few clients; breaks on proxy |
| Consistent Hashing | Hash key → virtual node on ring → physical node | Cache affinity, distributed systems | Rebalancing on node add/remove |

### 8.1 Consistent Hashing — When It's Critical

**Problem it solves:** When you add/remove a node in a hash-based system, `key % N` reassigns almost all keys. For a cache, this means a cache miss storm.

**Solution:** Place both nodes and keys on a hash ring (0 to 2³²−1). Each key maps to the first node clockwise on the ring. Adding a node only moves the keys between the new node and its predecessor.

```
        0
    ┌───┼───┐
 N3 │   │   │ N1
    │   ●   │
    └───┼───┘
        N2

Keys map to next node clockwise.
Add N4 between N1 and N2: only keys in that arc move.
```

**Virtual nodes:** Each physical node maps to multiple points on the ring for uniform distribution. Used in: Cassandra (vnodes), DynamoDB, Redis Cluster (hash slots), Memcached.

**Cache affinity:** Same key always goes to same node → high cache hit rate. Critical for session stores and per-user data.

---

## 9. Circuit Breaker Pattern — Deep Dive

### Why It Exists

Without circuit breakers, when Service B becomes slow/unresponsive, Service A's threads pile up waiting for timeouts. Thread pool exhaustion causes Service A to fail too. This is **cascading failure**.

### State Machine

```
              failure threshold exceeded
CLOSED ──────────────────────────────────► OPEN
  ▲                                          │
  │                                          │ reset timeout elapsed
  │                                          ▼
  │                                       HALF_OPEN
  │           single request succeeds         │
  └───────────────────────────────────────────┘
              single request fails → back to OPEN
```

| State | Behavior |
|---|---|
| CLOSED | Requests flow through normally; failures counted |
| OPEN | All requests fail immediately (fail-fast); no calls to downstream |
| HALF_OPEN | One test request allowed; success → CLOSED, failure → OPEN |

### Resilience4j Circuit Breaker Configuration

```java
@Configuration
public class ResilienceConfig {

    @Bean
    public CircuitBreakerRegistry circuitBreakerRegistry() {
        CircuitBreakerConfig config = CircuitBreakerConfig.custom()
            // Switch to OPEN after 50% failure rate over last 10 calls
            .failureRateThreshold(50)
            // Minimum calls before failure rate is calculated
            .minimumNumberOfCalls(10)
            // Stay OPEN for 30 seconds before testing
            .waitDurationInOpenState(Duration.ofSeconds(30))
            // Allow 3 calls in HALF_OPEN before deciding
            .permittedNumberOfCallsInHalfOpenState(3)
            // Count slow calls (>2s) as failures
            .slowCallDurationThreshold(Duration.ofSeconds(2))
            .slowCallRateThreshold(80)
            // Use count-based sliding window
            .slidingWindowType(SlidingWindowType.COUNT_BASED)
            .slidingWindowSize(10)
            .build();

        return CircuitBreakerRegistry.of(config);
    }
}
```

```java
@Service
public class PaymentService {

    private final CircuitBreaker circuitBreaker;
    private final PaymentGatewayClient gatewayClient;
    private final RedisTemplate<String, Object> redisTemplate;

    public PaymentService(CircuitBreakerRegistry registry,
                          PaymentGatewayClient gatewayClient,
                          RedisTemplate<String, Object> redisTemplate) {
        this.circuitBreaker = registry.circuitBreaker("payment-gateway");
        this.gatewayClient = gatewayClient;
        this.redisTemplate = redisTemplate;
    }

    public PaymentResponse processPayment(PaymentRequest request) {
        return circuitBreaker.executeSupplier(
            () -> gatewayClient.charge(request),
            throwable -> fallback(request, throwable)  // fallback on open circuit
        );
    }

    private PaymentResponse fallback(PaymentRequest request, Throwable t) {
        log.warn("Circuit open for payment gateway, using fallback for txn: {}",
                 request.getTransactionId(), t);
        // Return pending status — will be reconciled later
        return PaymentResponse.builder()
            .transactionId(request.getTransactionId())
            .status(PaymentStatus.PENDING)
            .message("Payment gateway temporarily unavailable. Will reconcile.")
            .build();
    }
}
```

### Bulkhead Pattern

**Concept (from naval engineering):** Compartmentalize failure. If one section floods, it doesn't sink the ship.

**Software equivalent:** Isolate thread pools or semaphores per downstream dependency. Payment gateway calls cannot starve inventory service calls.

```java
// Resilience4j Bulkhead — limits concurrent calls to payment gateway
BulkheadConfig bulkheadConfig = BulkheadConfig.custom()
    .maxConcurrentCalls(20)          // Max 20 concurrent calls to payment gateway
    .maxWaitDuration(Duration.ofMillis(100))  // Queue for 100ms before rejecting
    .build();

// Thread pool bulkhead (stronger isolation — separate thread pool)
ThreadPoolBulkheadConfig tpConfig = ThreadPoolBulkheadConfig.custom()
    .coreThreadPoolSize(5)
    .maxThreadPoolSize(10)
    .queueCapacity(25)
    .build();
```

**Circuit Breaker + Bulkhead together:** Bulkhead prevents overloading downstream; circuit breaker stops calling when downstream is failing. Defense in depth.

---

## 10. Graceful Degradation

### What It Means

The system continues operating at reduced capacity rather than failing completely when dependencies become unavailable.

### 10.1 Feature Flags for Degradation

```java
// LaunchDarkly / Flipt / in-house feature flag
@Service
public class ProductService {

    public ProductResponse getProduct(String productId) {
        ProductResponse product = productRepository.findById(productId);

        // Degrade: skip personalized recommendations if ML service is down
        if (featureFlags.isEnabled("personalized-recommendations")) {
            try {
                product.setRecommendations(mlService.getRecommendations(productId));
            } catch (Exception e) {
                log.warn("ML service unavailable, serving generic recommendations");
                product.setRecommendations(getStaticRecommendations(productId));
            }
        } else {
            product.setRecommendations(getStaticRecommendations(productId));
        }
        return product;
    }
}
```

### 10.2 Stale Cache on Downstream Failure

```java
@Service
public class InventoryService {

    private static final String CACHE_KEY_PREFIX = "inventory:";
    private static final Duration CACHE_TTL = Duration.ofMinutes(5);
    private static final Duration STALE_TTL = Duration.ofHours(1); // stale but usable

    public InventoryResponse getInventory(String productId) {
        String cacheKey = CACHE_KEY_PREFIX + productId;

        // Try cache first
        InventoryResponse cached = redisTemplate.opsForValue().get(cacheKey);
        if (cached != null) return cached;

        try {
            InventoryResponse fresh = inventoryClient.fetch(productId);
            // Cache with normal TTL
            redisTemplate.opsForValue().set(cacheKey, fresh, CACHE_TTL);
            return fresh;
        } catch (Exception e) {
            log.error("Inventory service unavailable, attempting stale cache");
            // Try stale key (set with longer TTL as backup)
            InventoryResponse stale = redisTemplate.opsForValue()
                .get(CACHE_KEY_PREFIX + "stale:" + productId);
            if (stale != null) {
                log.warn("Returning stale inventory for product: {}", productId);
                return stale.withStaleFlag(true);
            }
            // Last resort: assume in stock (acceptable degradation for catalog display)
            return InventoryResponse.unknown(productId);
        }
    }
}
```

---

## 11. Interview Questions

**Q1: How does Raft guarantee that a committed log entry is never lost?**

*Answer:* Raft's election constraint ensures only a candidate with the most up-to-date log (highest term, then highest index) can win an election. If an entry is committed, it was present on a majority of nodes. Any future leader must have received votes from a majority, and at least one voter must have had the committed entry. Combined with the "log matching" property, the entry must be present on the new leader.

---

**Q2: A Kafka broker crashes right after replicating a message to 2 out of 3 replicas but before the producer got an ack. Is the message lost?**

*Answer:* Depends on configuration. With `acks=all` and `min.insync.replicas=2`, the message was on 2 replicas. The new leader will be elected from the ISR (which includes the 2 replicas that received the message). The producer will retry (no ack received), and since the producer is idempotent (`enable.idempotence=true`), the retry won't create a duplicate. Message is safe.

---

**Q3: Why can't we use wall clock timestamps to order events across two services?**

*Answer:* Clock drift between machines can be 10–100ms. Two events that appear simultaneous or ordered by wall clock may actually be concurrent or in reverse order. NTP corrections can cause clocks to jump backward. For correct ordering, use Lamport timestamps, vector clocks, or a centralized sequence generator. In Kafka, use partition offsets within a partition (total order) and accept that cross-partition ordering requires application-level logic.

---

**Q4: Your circuit breaker is open. A high-priority payment request comes in. How do you handle it?**

*Answer:* Multiple strategies: (1) Bypass circuit breaker for high-priority requests using a separate CircuitBreaker instance with a higher failure threshold. (2) The fallback returns a PENDING status — the payment is queued and will be processed when the gateway recovers (async reconciliation). (3) Route to a backup payment gateway. In production, priority payments should have a dedicated circuit breaker with different thresholds and a fallback to a secondary payment processor, not just a failure response.

---

**Q5: Explain the difference between service mesh and client-side load balancing.**

*Answer:* Client-side load balancing (Spring Cloud LoadBalancer, Ribbon) embeds load balancing logic in the application. The app fetches the registry, caches instances, and selects one per call. A service mesh (Istio, Linkerd) offloads this to a sidecar proxy (Envoy) that runs alongside each pod. The app calls `localhost`; the sidecar handles discovery, load balancing, retries, circuit breaking, mTLS, and observability. Service mesh is language-agnostic and centrally configurable; client-side is simpler but duplicates logic across services.

---

**Q6: How does consistent hashing prevent cache stampede when a node is added?**

*Answer:* With modulo hashing (`key % N`), adding one node changes `N`, causing almost all keys to remap to different nodes — every key misses cache simultaneously. With consistent hashing, each key maps to the nearest node on a hash ring. Adding a node only captures the keys between it and its predecessor — approximately `1/N` of total keys. This gradual migration prevents mass cache misses.

---

## 12. Revision Cheatsheet

```
FALLACIES (8)
├── Network: unreliable, not zero latency, not infinite bandwidth, not secure
├── Topology: changes
├── Administration: multiple admins
├── Transport: not free
└── Homogeneity: false

CONSENSUS
├── Paxos: first, hard to implement
├── Raft: understandable, used in etcd/Consul/KRaft
│   ├── Election: majority vote, highest term wins
│   ├── Log replication: majority ack → commit
│   └── KRaft: Kafka without ZooKeeper
└── Byzantine fault: Raft does NOT handle (assumes crash-stop)

TIME
├── Wall clock: don't trust for ordering
├── Lamport: partial order (C = max(local, received) + 1)
├── Vector clocks: causal order, concurrent detection
└── TrueTime (Spanner): uncertainty interval

CONSISTENCY
├── Strong (Linearizable): latest value, leader required
├── Causal: causes before effects
└── Eventual: converges eventually (gossip)

SERVICE DISCOVERY
├── DNS: K8s default, TTL staleness
├── Client-side: Eureka, app caches registry
└── Server-side: Consul+Nginx, language-agnostic

LOAD BALANCING
├── Round robin: stateless, homogeneous
├── Least connections: long-lived connections
├── Consistent hashing: cache affinity, ~1/N migration

CIRCUIT BREAKER
├── CLOSED → OPEN (failure threshold) → HALF_OPEN (timeout) → CLOSED/OPEN
├── Bulkhead: isolate thread pools per dependency
└── Fallback: stale cache, PENDING status, secondary system
```

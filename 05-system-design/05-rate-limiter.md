# Rate Limiter — System Design

> The rate limiter question is deceptively layered. Interviewers start with "design a rate limiter" but what they're really testing is: algorithm tradeoffs, distributed systems thinking, atomic operations, and production hardening. Candidates who only know Token Bucket fail. You'll know all five algorithms cold.

---

## 1. Why Rate Limiting Exists

Rate limiting is not just abuse prevention — it's a fundamental contract between a service and its consumers.

| Business Reason | Technical Mechanism | Failure Without It |
|---|---|---|
| Prevent DDoS (application layer) | Drop requests beyond threshold | Service OOM, cascading failures |
| Ensure fairness across tenants | Per-user/tenant quotas | One bad actor degrades everyone |
| Comply with SLA commitments | Enforce advertised QPS limits | SLA violations, refunds, trust erosion |
| Protect downstream dependencies | Rate limit calls to DB, 3rd-party APIs | DB connection pool exhaustion |
| Cost control (API monetization) | Enforce tier-based limits | Runaway billing, free-tier abuse |

> [!NOTE]
> Application-layer rate limiting is distinct from network-layer (CDN/WAF). A WAF blocks at IP/connection level. Application rate limiting understands user identity, endpoint semantics, and business tiers.

---

## 2. Where to Implement — Architecture Decision

```
                    ┌─────────────────────────────────────────────────────┐
Internet ──────────►│  CDN / WAF  (IP-level, volumetric DDoS)             │
                    └──────────────────────┬──────────────────────────────┘
                                           │
                    ┌──────────────────────▼──────────────────────────────┐
                    │  API Gateway  (coarse-grained, cross-cutting)        │
                    │  [Nginx, AWS API GW, Kong, Envoy]                   │
                    └──────────────────────┬──────────────────────────────┘
                                           │
                    ┌──────────────────────▼──────────────────────────────┐
                    │  Application Filter / Middleware  (fine-grained)     │
                    │  [Spring Interceptor, Servlet Filter]               │
                    └──────────────────────┬──────────────────────────────┘
                                           │
                    ┌──────────────────────▼──────────────────────────────┐
                    │  Service Layer  (business-rule rate limiting)        │
                    │  [Per-endpoint, per-resource limits]                │
                    └─────────────────────────────────────────────────────┘
```

| Layer | Pros | Cons | When to Use |
|---|---|---|---|
| API Gateway (Nginx/Kong) | Zero code change, centralized, language-agnostic | Coarse-grained, limited context (no user tier) | General API protection, public endpoints |
| AWS API Gateway | Managed, integrates with IAM/Cognito, per-method limits | AWS lock-in, limited algorithm choice | AWS-native stacks |
| Application Filter (Spring) | Full context: user ID, tier, endpoint | Must be deployed per service, code overhead | Business-logic-aware limits, multi-tenant |
| Service Mesh (Envoy/Istio) | Sidecar approach, zero business code | Operational complexity | Kubernetes microservices |

> [!TIP]
> **Battle-tested interview insight:** The right answer is defense in depth — Gateway for volumetric, Application layer for business rules. Saying "just use the API Gateway" shows shallow thinking.

---

## 3. Rate Limiting Algorithms — The Core

### 3.1 Token Bucket

**Mental model:** A bucket holds tokens. Tokens are added at a fixed rate R/sec, up to capacity C. Each request consumes one token. No token = rejected.

```
Tokens added: R per second
Max capacity: C tokens

State per user: { tokensAvailable: float, lastRefillTime: long }

On each request:
  elapsed = now - lastRefillTime
  tokensAvailable = min(C, tokensAvailable + elapsed * R)
  lastRefillTime = now
  if tokensAvailable >= 1:
    tokensAvailable -= 1
    allow request
  else:
    reject 429
```

```java
public class TokenBucket {
    private final double capacity;
    private final double refillRatePerMs;
    private double tokensAvailable;
    private long lastRefillTime;

    public TokenBucket(double capacity, double refillRatePerSecond) {
        this.capacity = capacity;
        this.refillRatePerMs = refillRatePerSecond / 1000.0;
        this.tokensAvailable = capacity;
        this.lastRefillTime = System.currentTimeMillis();
    }

    public synchronized boolean tryConsume() {
        long now = System.currentTimeMillis();
        double elapsed = now - lastRefillTime;
        tokensAvailable = Math.min(capacity, tokensAvailable + elapsed * refillRatePerMs);
        lastRefillTime = now;

        if (tokensAvailable >= 1.0) {
            tokensAvailable -= 1.0;
            return true;
        }
        return false;
    }
}
```

**Key properties:**
- Handles burst traffic up to C tokens (burst size = bucket capacity)
- Smooth refill rate R tokens/sec
- Memory: O(1) per user — just two values

---

### 3.2 Leaky Bucket

**Mental model:** Requests enter a queue. A fixed-rate processor ("leak") drains the queue at rate R. Queue full = drop.

```
Queue (capacity C):  [req1, req2, req3, ...]
                              ↓ leak rate R requests/sec
                         downstream
```

```java
public class LeakyBucket {
    private final Queue<Runnable> queue;
    private final int capacity;
    private final ScheduledExecutorService scheduler;

    public LeakyBucket(int capacity, int leakRatePerSecond) {
        this.capacity = capacity;
        this.queue = new LinkedBlockingQueue<>(capacity);
        this.scheduler = Executors.newSingleThreadScheduledExecutor();
        long intervalMs = 1000L / leakRatePerSecond;
        scheduler.scheduleAtFixedRate(() -> {
            Runnable task = queue.poll();
            if (task != null) task.run();
        }, 0, intervalMs, TimeUnit.MILLISECONDS);
    }

    public boolean submit(Runnable request) {
        return queue.offer(request); // false = queue full, drop
    }
}
```

**Key properties:**
- Output rate is strictly constant — no bursts to downstream
- Burst absorbed into queue, not forwarded
- Queue full = drop (from the front or back depending on policy)
- **Use case:** protecting downstream that can't handle spikes (payment processors, legacy DBs)

> [!WARNING]
> Leaky bucket does NOT prevent bursts from the client's perspective — burst requests all wait in queue, increasing latency significantly.

---

### 3.3 Fixed Window Counter

**Mental model:** Divide time into fixed windows (e.g., 00:00–01:00, 01:00–02:00). Count requests per window. Reset at boundary.

```
Window: [00:00 - 01:00]  Counter: 87
Window: [01:00 - 02:00]  Counter: 0  ← just reset

Redis:  SET "ratelimit:user123:1640000060" 87 EX 60
        INCR "ratelimit:user123:1640000060"
```

**The critical boundary flaw:**

```
Limit: 100 req/min

Timeline:
  :55 → 100 requests  (allowed, fills current window)
  :00 → window resets
  :05 → 100 requests  (allowed, new window)

Result: 200 requests in 10 seconds — 2x the intended rate
```

```
Window 1 [00:00-01:00]           Window 2 [01:00-02:00]
|──────────────────────|          |──────────────────────|
           ↑                              ↑
     100 req at :55              100 req at :05
     ← 10 seconds of 200 req/min →
```

**Key properties:**
- Memory: O(1) per user per window
- Trivial Redis implementation with INCR + TTL
- **Flaw:** boundary attack allows 2× burst

---

### 3.4 Sliding Window Log

**Mental model:** For each request, maintain a log of all request timestamps. On each request: purge entries older than window, count remaining.

```java
// Redis: Sorted Set per user
// Score = timestamp, Member = request ID

public boolean isAllowed(String userId, int windowSeconds, int limit) {
    long now = System.currentTimeMillis();
    long windowStart = now - (windowSeconds * 1000L);
    String key = "ratelimit:log:" + userId;

    // Atomic via Lua script
    jedis.zremrangeByScore(key, 0, windowStart);       // remove old
    long count = jedis.zcard(key);                      // count remaining
    if (count < limit) {
        jedis.zadd(key, now, UUID.randomUUID().toString()); // add current
        jedis.expire(key, windowSeconds + 1);
        return true;
    }
    return false;
}
```

**Key properties:**
- Accurate to the request — no boundary problem
- Memory: O(requests in window) per user — expensive for high-traffic users
- A user with 1000 req/min has 1000 entries in sorted set
- **Use case:** low-traffic APIs, admin endpoints, billing systems

---

### 3.5 Sliding Window Counter (Hybrid)

**Mental model:** Approximate sliding window using two fixed windows + linear interpolation.

```
                   current window
         ←── prev window ──→←──────────────────→
|─────────────────────────|────────────────────|
                          ↑                    ↑
                    window start              now
                                   ↑
                             overlap point

Estimate = prev_count × (overlap%) + current_count
```

**Example:**
```
Window = 1 minute, Limit = 100
Current time = :45 (45s into current window)
Prev window count = 80 requests
Current window count = 20 requests

Overlap = (60 - 45) / 60 = 25% of prev window overlaps

Estimated requests in sliding window = 80 × 0.25 + 20 = 40
→ Allow (40 < 100)
```

```java
public boolean isAllowed(String userId, long windowMs, int limit) {
    long now = System.currentTimeMillis();
    long currentWindowKey = now / windowMs;
    long prevWindowKey = currentWindowKey - 1;
    double overlap = 1.0 - ((double)(now % windowMs) / windowMs);

    String currKey = "rl:" + userId + ":" + currentWindowKey;
    String prevKey = "rl:" + userId + ":" + prevWindowKey;

    long prevCount = Optional.ofNullable(jedis.get(prevKey))
                             .map(Long::parseLong).orElse(0L);
    long currCount = Optional.ofNullable(jedis.get(currKey))
                             .map(Long::parseLong).orElse(0L);

    double estimate = prevCount * overlap + currCount;
    if (estimate < limit) {
        jedis.incr(currKey);
        jedis.expire(currKey, (int)(windowMs / 500)); // 2x window TTL
        return true;
    }
    return false;
}
```

**Key properties:**
- Memory: O(1) — just two counters
- Approximate: error margin ~0.003% under Poisson arrival
- Production sweet spot: accurate enough, memory efficient

---

### Algorithm Comparison Table

| Algorithm | Burst Handling | Memory | Accuracy | Complexity | Best For |
|---|---|---|---|---|---|
| Token Bucket | Yes (up to capacity C) | O(1) per user | Exact | Low | Most APIs — flexible, burst-friendly |
| Leaky Bucket | No (smooths bursts) | O(queue size) | Exact output rate | Medium | Protecting strict-rate downstream |
| Fixed Window | Partial (boundary leak) | O(1) per user | ~Approximate (2× at boundary) | Very Low | Simple, internal tools |
| Sliding Window Log | No (exact accounting) | O(requests/window) | Exact | Medium | Low-traffic, billing-critical |
| Sliding Window Counter | Partial | O(1) per user | ~99.7% accurate | Low-Medium | Production APIs — best tradeoff |

> [!NOTE]
> **Battle-tested interview insight:** Token Bucket is the most commonly used in practice (used by AWS, Stripe, GitHub APIs). Sliding Window Counter is the optimal tradeoff for distributed systems. Interviewers reward knowing WHY you choose one over another.

---

## 4. Redis Implementation

### 4.1 Atomic Lua Script (Critical for Correctness)

The check-then-increment pattern has a race condition without atomicity. Lua scripts in Redis execute atomically.

```lua
-- rate_limit.lua
-- KEYS[1] = rate limit key
-- ARGV[1] = limit, ARGV[2] = window TTL seconds
local key = KEYS[1]
local limit = tonumber(ARGV[1])
local ttl = tonumber(ARGV[2])

local current = redis.call('INCR', key)
if current == 1 then
    redis.call('EXPIRE', key, ttl)
end
if current > limit then
    return 0  -- rejected
end
return 1  -- allowed
```

### 4.2 Sliding Window with Sorted Sets

```java
// Full Redis sorted-set implementation
public class SlidingWindowRateLimiter {

    private final JedisPool jedisPool;
    private final int limit;
    private final long windowMs;

    private static final String LUA_SCRIPT = """
        local key = KEYS[1]
        local now = tonumber(ARGV[1])
        local window_start = tonumber(ARGV[2])
        local limit = tonumber(ARGV[3])
        local ttl = tonumber(ARGV[4])
        local req_id = ARGV[5]
        
        redis.call('ZREMRANGEBYSCORE', key, 0, window_start)
        local count = redis.call('ZCARD', key)
        if count < limit then
            redis.call('ZADD', key, now, req_id)
            redis.call('EXPIRE', key, ttl)
            return {1, count + 1}
        end
        return {0, count}
        """;

    public RateLimitResult checkLimit(String userId) {
        long now = System.currentTimeMillis();
        long windowStart = now - windowMs;
        String key = "rl:sw:" + userId;

        try (Jedis jedis = jedisPool.getResource()) {
            List<Object> result = (List<Object>) jedis.eval(
                LUA_SCRIPT,
                List.of(key),
                List.of(
                    String.valueOf(now),
                    String.valueOf(windowStart),
                    String.valueOf(limit),
                    String.valueOf(windowMs / 1000 + 1),
                    UUID.randomUUID().toString()
                )
            );
            boolean allowed = ((Long) result.get(0)) == 1L;
            long currentCount = (Long) result.get(1);
            long resetAt = now + windowMs;
            return new RateLimitResult(allowed, limit, limit - currentCount, resetAt);
        }
    }
}
```

### 4.3 Spring Boot Rate Limit Filter

```java
@Component
@Order(1)
public class RateLimitFilter extends OncePerRequestFilter {

    private final SlidingWindowRateLimiter rateLimiter;

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain) throws ServletException, IOException {

        String identifier = resolveIdentifier(request);
        RateLimitResult result = rateLimiter.checkLimit(identifier);

        // Always set headers
        response.setHeader("X-RateLimit-Limit", String.valueOf(result.limit()));
        response.setHeader("X-RateLimit-Remaining", String.valueOf(Math.max(0, result.remaining())));
        response.setHeader("X-RateLimit-Reset", String.valueOf(result.resetAt() / 1000));

        if (!result.allowed()) {
            long retryAfter = (result.resetAt() - System.currentTimeMillis()) / 1000;
            response.setHeader("Retry-After", String.valueOf(retryAfter));
            response.setStatus(HttpStatus.TOO_MANY_REQUESTS.value());
            response.setContentType("application/json");
            response.getWriter().write("""
                {"error": "rate_limit_exceeded", "retry_after": %d}
                """.formatted(retryAfter));
            return;
        }
        chain.doFilter(request, response);
    }

    private String resolveIdentifier(HttpServletRequest request) {
        // Authenticated: use user ID
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        if (auth != null && auth.isAuthenticated()) {
            return "user:" + auth.getName();
        }
        // API key from header
        String apiKey = request.getHeader("X-API-Key");
        if (apiKey != null) return "apikey:" + apiKey;
        // Fallback to IP
        return "ip:" + getClientIp(request);
    }

    private String getClientIp(HttpServletRequest request) {
        String xff = request.getHeader("X-Forwarded-For");
        return xff != null ? xff.split(",")[0].trim() : request.getRemoteAddr();
    }
}
```

---

## 5. Distributed Rate Limiting

Single-server rate limiting is trivial. The real interview question is: **how do you rate-limit across 10 servers?**

```
                 ┌─────────────────────────────────────┐
                 │         Load Balancer               │
                 └──────┬──────────┬──────────┬────────┘
                        │          │          │
                 ┌──────▼──┐  ┌────▼────┐  ┌─▼───────┐
                 │ App      │  │ App     │  │ App     │
                 │ Server 1 │  │ Server 2│  │ Server 3│
                 └──────┬───┘  └────┬────┘  └─┬───────┘
                        └───────────┴──────────┘
                                    │
                         ┌──────────▼──────────┐
                         │   Redis Cluster      │
                         │  (shared state)      │
                         └─────────────────────┘
```

### Strategies

| Strategy | Consistency | Latency | Complexity | Use Case |
|---|---|---|---|---|
| Centralized Redis | Strong | +1 network hop | Low | Most production systems |
| Redis Cluster (sharded) | Strong (per key) | Low | Medium | High-scale, many users |
| Local + periodic sync | Eventual | Zero (local) | High | Ultra-low-latency, tolerate slight overcount |
| Approximate (gossip) | Eventual | Low | Very High | Academic/extreme scale |

### Local + Global Hybrid

```java
// Local bucket: fast, no network
// Global Redis: authoritative, periodic sync
public class HybridRateLimiter {
    private final TokenBucket localBucket;        // fast path
    private final RedisRateLimiter globalLimiter; // authoritative
    private final int localCapacity = 10;         // allow 10 locally before global check

    public boolean isAllowed(String userId) {
        // Fast path: local bucket
        if (!localBucket.tryConsume()) return false; // definitely over limit locally

        // Every N requests, sync with global Redis
        if (localBucket.consumedSinceLastSync() >= localCapacity) {
            return globalLimiter.syncAndCheck(userId, localCapacity);
        }
        return true;
    }
}
```

> [!WARNING]
> The local+global approach can over-count by `(serverCount × localCapacity)` in the worst case. For 10 servers with localCapacity=10, you might allow 100 extra requests. Acceptable for most use cases.

---

## 6. Rate Limit Dimensions

```
User Request
     │
     ├── By IP Address      → "ip:1.2.3.4"       (unauthenticated users)
     ├── By User ID         → "user:u123"         (authenticated)
     ├── By API Key         → "apikey:sk_live_x"  (developer APIs)
     ├── By Tenant          → "tenant:acme-corp"  (B2B SaaS)
     ├── By Endpoint        → "user:u123:/api/search" (endpoint-specific)
     └── By Tier            → free:100/day, pro:10000/day, enterprise:unlimited
```

### Tiered Limits (Multi-tenant SaaS)

```java
public int getLimitForUser(String userId) {
    UserTier tier = userService.getTier(userId);
    return switch (tier) {
        case FREE       -> 100;
        case PRO        -> 1_000;
        case BUSINESS   -> 10_000;
        case ENTERPRISE -> Integer.MAX_VALUE; // effectively unlimited
    };
}
```

---

## 7. Response Headers — Standard Contract

Every rate-limited API MUST return these headers on every response (not just 429s):

```http
HTTP/1.1 200 OK
X-RateLimit-Limit: 100          # Max requests in window
X-RateLimit-Remaining: 42       # Remaining in current window
X-RateLimit-Reset: 1640000060   # Unix timestamp when window resets

# On 429 only:
HTTP/1.1 429 Too Many Requests
Retry-After: 30                 # Seconds until client may retry
Content-Type: application/json

{"error": "rate_limit_exceeded", "message": "Too many requests. Retry after 30 seconds."}
```

---

## 8. Client-Side Handling

```java
// Proper client with exponential backoff
public <T> T callWithBackoff(Supplier<T> apiCall) throws InterruptedException {
    int maxRetries = 5;
    long backoffMs = 1000;

    for (int attempt = 0; attempt <= maxRetries; attempt++) {
        try {
            return apiCall.get();
        } catch (RateLimitException e) {
            if (attempt == maxRetries) throw e;

            // Respect Retry-After header if present
            long waitMs = e.getRetryAfterSeconds() > 0
                ? e.getRetryAfterSeconds() * 1000L
                : backoffMs * (1L << attempt);  // exponential: 1s, 2s, 4s, 8s...

            // Add jitter to prevent thundering herd
            waitMs += ThreadLocalRandom.current().nextLong(0, waitMs / 4);
            Thread.sleep(waitMs);
        }
    }
    throw new RuntimeException("Max retries exceeded");
}
```

---

## 9. Production Considerations

### Metrics to Monitor

```yaml
# Alert thresholds (Prometheus example)
- alert: HighRateLimitRejectionRate
  expr: rate(rate_limit_rejected_total[5m]) / rate(http_requests_total[5m]) > 0.05
  annotations:
    summary: "More than 5% of requests are being rate-limited"
    # Distinguish: legitimate spike vs abuse vs misconfigured limit

- alert: RateLimitRedisLatencyHigh
  expr: histogram_quantile(0.99, rate(redis_command_duration_seconds_bucket[5m])) > 0.01
  annotations:
    summary: "Rate limit Redis P99 latency > 10ms — rate limiter becoming bottleneck"
```

### Whitelist Implementation

```java
private static final Set<String> WHITELISTED_IPS = Set.of(
    "10.0.0.0/8",   // internal services
    "127.0.0.1"     // health checks
);

private boolean isWhitelisted(HttpServletRequest request) {
    String ip = getClientIp(request);
    String path = request.getRequestURI();
    return WHITELISTED_IPS.contains(ip)
        || path.startsWith("/actuator/health")
        || path.startsWith("/internal/");
}
```

### Dynamic Limits Based on System Load

```java
// When system is under stress, tighten limits automatically
@Scheduled(fixedDelay = 10_000)
public void adjustLimitsBasedOnLoad() {
    double cpuUsage = getCpuUsage();
    double p99Latency = getP99Latency();

    if (cpuUsage > 0.85 || p99Latency > 500) {
        // Emergency: halve limits
        dynamicMultiplier.set(0.5);
    } else if (cpuUsage > 0.70) {
        dynamicMultiplier.set(0.75);
    } else {
        dynamicMultiplier.set(1.0); // nominal
    }
}
```

---

## 10. Interview Q&A

**Q1: Token Bucket vs Sliding Window — which do you implement and why?**

Token Bucket for most production APIs. It's intuitive (bucket fills, requests drain it), handles legitimate bursts (a user who was idle for 30 seconds should be able to send a burst), memory-efficient (O(1)), and battle-tested (AWS, Stripe use it). Sliding Window Counter when you need tighter control and can tolerate the slight approximation. Never use Fixed Window in production — the boundary attack is a known exploit.

**Q2: How do you handle rate limiting across 10 microservices?**

Two levels: (1) API Gateway handles coarse-grained limits at the entry point — one check before request fans out. (2) Each service optionally enforces its own limits for downstream protection. Critical: the API Gateway check must be atomic in Redis; if you're checking per-service, you need consistent hashing so the same user always hits the same Redis shard. Don't naively check Redis from all 10 services for one user request — you'll either under-count (race) or create 10× Redis load.

**Q3: What happens when Redis goes down — do all requests pass or all fail?**

Architecture decision: fail-open (allow all) or fail-closed (deny all). Most production systems fail-open for availability — a brief window of no rate limiting is better than a full outage. Mitigation: fallback to local in-memory rate limiter with conservative limits. Implement Redis health check and circuit breaker. Alert immediately — Redis being down means rate limiting is silently disabled.

**Q4: User complains they're being rate limited even though they haven't sent many requests. How do you debug?**

Check the rate limit key construction: are you accidentally sharing a key? (e.g., reverse proxy masking all users to same IP). Check if the user is behind NAT. Verify the window reset logic — is the TTL being set correctly on first increment? Check if there's a race condition in your INCR+EXPIRE (non-atomic → EXPIRE never gets called). Look at Redis sorted set for their key to see actual request timestamps.

**Q5: Design a rate limiter for a multi-tenant SaaS where tenants have different plans.**

Key hierarchy: `rl:{tenantId}:{userId}:{endpoint}`. Limits fetched from database (cached in Redis with 5min TTL). Tiered: Free=100/day, Pro=1000/day, Enterprise=custom. Use a RateLimitConfigService that hydrates limits from tenant metadata. The rate limit check itself is the same algorithm; only the limit value differs. For Enterprise customers with SLA guarantees, consider a reserved capacity pool — their requests never compete with free-tier traffic.

---

## 11. Revision Cheatsheet

```
ALGORITHM SELECTION:
  Default choice:         Token Bucket (burst-friendly, O(1))
  Strict output rate:     Leaky Bucket (protects downstream)
  Production at scale:    Sliding Window Counter (best tradeoff)
  Billing-critical:       Sliding Window Log (exact, expensive)
  AVOID in prod:          Fixed Window (boundary attack)

REDIS KEYS:
  Token Bucket:   "rl:tb:{userId}" → {tokens, lastRefill}
  Fixed Window:   "rl:fw:{userId}:{windowTimestamp}" → count  (INCR + EXPIRE)
  Sliding Log:    "rl:sl:{userId}" → sorted set (score=timestamp)
  Sliding Count:  "rl:sc:{userId}:{windowKey}" → count  (two windows)

ATOMICITY: Always use Lua scripts for check-and-increment in Redis

RESPONSE HEADERS (memorize):
  X-RateLimit-Limit     → configured limit
  X-RateLimit-Remaining → remaining in window
  X-RateLimit-Reset     → Unix timestamp of reset
  Retry-After           → seconds to wait (429 only)

HTTP STATUS: 429 Too Many Requests

DISTRIBUTED:
  Centralized Redis:      correct, adds ~1ms latency
  Local + global hybrid:  fast, allows slight overcount (n_servers × local_burst)
  Fail-open on Redis down: availability > security in most cases

WHITELIST:
  Internal IPs, health checks, admin paths

METRICS ALERT:
  >5% requests rate-limited → investigate (abuse or misconfigured limit)
  Redis P99 > 10ms → rate limiter becoming bottleneck
```

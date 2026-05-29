# URL Shortener: System Design

> [!NOTE]
> The URL shortener is the "Hello World" of system design. Every interviewer knows this design. You will not impress them with correct boxes — you will impress them with depth on hashing strategy, redirect semantics, and analytics decoupling. Get those three right.

---

## Requirements Gathering

Before drawing anything, clarify this:

**Functional Requirements**
- Shorten a long URL and return a unique short code
- Redirect `short.ly/abc1234` to the original URL
- Support custom aliases (`short.ly/my-brand`)
- URL expiry (TTL-based, user-specified)
- Basic click analytics (count, geo, device)

**Non-Functional Requirements**
- Scale: 100M redirects/day (read-heavy), 1M new URLs/day (writes)
- Read:Write ratio = 100:1
- Redirect P99 latency: < 50ms
- Availability: 99.99% for redirect service
- URL storage durability: permanent (no loss)
- Consistency: eventual is acceptable (analytics can lag; redirect must be fast)

**What to ask in interview:**
- "Is custom domain support needed? (`mycompany.com/xyz`)"
- "Do we need user accounts and private URLs?"
- "Is analytics real-time or batch?"
- "Multi-region or single-region?"

---

## Capacity Estimation

```
WRITES
  1M new URLs/day
  = 1,000,000 / 86,400
  = ~12 writes/sec (trivial)

READS
  100M redirects/day
  = 100,000,000 / 86,400
  = ~1,157 reads/sec (~1.2K RPS)
  Peak (3x): ~3.5K RPS

STORAGE (5-year retention)
  Short code:   7 bytes
  Long URL:     ~500 bytes average
  Metadata:     ~100 bytes (created_at, user_id, expiry, click_count)
  Total/record: ~607 bytes ≈ 600 bytes

  1M writes/day × 600 bytes × 365 days × 5 years
  = 1M × 600 × 1,825
  = ~1.1 TB (single SSD, no sharding needed for 5 years)

BANDWIDTH
  Reads: 1,157 RPS × 600 bytes = ~695 KB/sec ≈ 5.6 Mbps (trivial)

CACHE
  80/20 rule: 20% of URLs drive 80% of traffic
  Daily reads 100M → 20% = 20M hot URLs per day
  At 600 bytes each = ~12 GB working set
  Redis with 16 GB memory can absorb 80% of all redirects
```

---

## High-Level Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                        URL SHORTENER                             │
└──────────────────────────────────────────────────────────────────┘

                         WRITE PATH
  ┌──────┐    ┌───────┐    ┌─────────────────┐    ┌──────────┐
  │Client│───▶│  API  │───▶│  URL Service    │───▶│PostgreSQL│
  └──────┘    │Gateway│    │  (shorten API)  │    │  (main)  │
              └───────┘    └────────┬────────┘    └──────────┘
                                    │
                                    │ publish event
                                    ▼
                           ┌────────────────┐
                           │  Kafka Topic:  │
                           │  url.created   │
                           └────────────────┘

                         READ PATH (redirect)
  ┌──────┐    ┌───────┐    ┌─────────────────┐
  │Client│───▶│  API  │───▶│ Redirect Service│
  └──────┘    │Gateway│    │                 │
              └───────┘    └────┬────────────┘
                                │
                    ┌───────────┴───────────┐
                    ▼                       ▼
             ┌────────────┐         ┌──────────────┐
             │ Redis Cache│ ──hit──▶│ 302 Response │
             │ (hot URLs) │         └──────────────┘
             └─────┬──────┘
                   │ miss
                   ▼
             ┌──────────┐         ┌──────────────────┐
             │PostgreSQL│────────▶│  Analytics Kafka  │
             │ (lookup) │         │  (async tracking) │
             └──────────┘         └──────────────────┘
```

---

## The Core Algorithm: Short URL Generation

This is the most-asked deep dive. Know all options and their tradeoffs.

### Option 1: MD5 Hash (Naive)

```
MD5("https://www.example.com/very/long/url") 
= "a9993e364706816aba3e25717850c26c"
Take first 7 chars → "a9993e3"
```

| Aspect | Detail |
|--------|--------|
| Simplicity | High |
| Collision probability | 62^7 = 3.5 trillion combinations; with 1M URLs, birthday problem gives ~0.00003% collision rate — acceptable |
| Problem | Two different URLs can produce same 7-char prefix |
| Collision handling | Append counter, rehash, or check DB and retry |

### Option 2: Base62 Encoding of Sequential Counter

```
Counter: 1 → Base62 → "0000001"
Counter: 2 → Base62 → "0000002"
...
Counter: 3,521,614,606,208 → "zzzzzz" (6 chars, 62^6 = 56.8B)
```

**Base62 alphabet:** `[0-9a-zA-Z]` = 62 characters
**7 chars:** 62^7 = 3.5 trillion unique codes

| Aspect | Detail |
|--------|--------|
| Uniqueness | Guaranteed — no collisions |
| Simplicity | Very simple |
| Problem | Sequential IDs reveal scale ("0000042" tells competitors you've created 42 URLs) |
| Problem | Single counter is a bottleneck for distributed systems |

### Option 3: Snowflake-Like ID + Base62 (Recommended)

```
Snowflake ID structure (64-bit):
┌──────────────┬────────────┬──────────────────┬────────────────┐
│  41-bit      │  10-bit    │   5-bit          │  12-bit        │
│  timestamp   │  datacenter│   worker node    │  sequence      │
│  (ms since   │  ID        │   ID             │  (per ms)      │
│  epoch)      │            │                  │                │
└──────────────┴────────────┴──────────────────┴────────────────┘

Result: globally unique 64-bit integer
→ Base62 encode → 7-character short code
→ No collisions, no central coordinator, sortable by time
```

> [!TIP]
> In your interview, say: "I'd use a Snowflake-style distributed ID for URL generation — it gives us globally unique IDs without a central counter, and Base62 encoding keeps it 7 characters. This is what Twitter and Discord use for their IDs."

### Base62 Encoding Implementation

```java
private static final String CHARS = 
    "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ";

public String toBase62(long id) {
    StringBuilder sb = new StringBuilder();
    while (id > 0) {
        sb.append(CHARS.charAt((int)(id % 62)));
        id /= 62;
    }
    // Pad to 7 chars for consistent length
    while (sb.length() < 7) sb.append('0');
    return sb.reverse().toString();
}
```

### Collision Handling Strategy

```
For hash-based approaches:
  1. Generate short code from URL hash
  2. Check DB: SELECT * WHERE short_code = ?
  3. If collision: append salt (e.g., URL + timestamp) and rehash
  4. Retry max 3 times → if still colliding, fall back to sequential counter

For custom aliases:
  1. User requests /my-brand
  2. Check DB: reserved? → 409 Conflict
  3. Available? → INSERT with short_code = 'my-brand'
```

---

## Database Design

### Schema

```sql
CREATE TABLE urls (
    id              BIGINT PRIMARY KEY,           -- Snowflake ID
    short_code      VARCHAR(10) UNIQUE NOT NULL,  -- 7-char code or custom alias
    long_url        TEXT NOT NULL,
    user_id         BIGINT,                        -- NULL for anonymous
    created_at      TIMESTAMP NOT NULL DEFAULT NOW(),
    expires_at      TIMESTAMP,                     -- NULL = no expiry
    click_count     BIGINT DEFAULT 0,
    is_active       BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_short_code ON urls(short_code);  -- primary lookup index
CREATE INDEX idx_user_id    ON urls(user_id);     -- for "my URLs" list
CREATE INDEX idx_expires_at ON urls(expires_at)   -- for expiry cleanup job
    WHERE expires_at IS NOT NULL;
```

### SQL vs NoSQL Decision

| Consideration | SQL (PostgreSQL) | NoSQL (DynamoDB) |
|---------------|-----------------|-----------------|
| Lookup by short_code | O(log n) indexed | O(1) hash lookup |
| Custom alias uniqueness | UNIQUE constraint | Conditional write |
| Analytics joins | Native SQL | Cross-table complexity |
| Schema flexibility | Requires migration | Schemaless |
| Operational familiarity | High | Requires AWS expertise |
| **Verdict** | **Use for < 10B URLs** | **Use for > 10B URLs or global scale** |

> [!NOTE]
> For this scale (1TB, 5 years), PostgreSQL is entirely sufficient. The lookup is a primary key index scan — microseconds. Don't over-engineer to NoSQL unless you have a compelling reason.

---

## Redirection Mechanics — The 301 vs 302 Decision

This is a trap question. The answer matters for analytics.

| HTTP Code | Name | Browser behavior | Analytics impact |
|-----------|------|-----------------|-----------------|
| **301** | Moved Permanently | Browser caches redirect permanently; never sends request again | **Zero** — no future traffic recorded; click tracking impossible after first visit |
| **302** | Found (Temporary) | Browser always checks with server before redirecting | **Full** — every visit tracked, analytics accurate |
| **307** | Temporary Redirect | Same as 302 but preserves HTTP method (POST stays POST) | Full |

**Battle-tested interview insight:** Always use 302 if you need click analytics. The 301 optimization (browser caches the redirect, reducing server load) destroys your ability to track clicks. If analytics are a requirement — and they usually are for URL shorteners — 302 is non-negotiable.

```java
@GetMapping("/{code}")
public ResponseEntity<Void> redirect(@PathVariable String code) {
    String longUrl = urlService.resolve(code);  // checks cache first
    
    return ResponseEntity
        .status(HttpStatus.FOUND)  // 302
        .location(URI.create(longUrl))
        .build();
}
```

---

## Caching Strategy

```
Cache Key:   short_code → long_url
TTL:         24 hours (most URLs are hot for 1 day after creation)
Eviction:    LRU (hot URLs stay, cold URLs evicted)
Size:        16 GB Redis = ~26M entries at 600 bytes each
             (covers 26% of 5-year URL inventory — more than enough)

Read flow:
  1. Check Redis: GET short_code
  2. Cache hit (80% of traffic): return long_url, publish click event to Kafka
  3. Cache miss (20% of traffic): query PostgreSQL, SET in Redis, return

Cache-aside vs Read-through:
  → Use cache-aside: app code controls caching logic, no special library needed
```

### Cache Warming for Custom Aliases

When a user creates a custom alias (`/product-launch`), pre-populate Redis immediately. Don't wait for the first organic miss.

```java
public String createShortUrl(CreateUrlRequest req) {
    Url url = generateAndSaveUrl(req);
    // Pre-warm cache — the URL is being shared now; first click should be fast
    redisTemplate.opsForValue().set(url.getShortCode(), url.getLongUrl(), 24, HOURS);
    return url.getShortCode();
}
```

---

## Analytics — Why Asynchronous Is Non-Negotiable

**Synchronous analytics (wrong approach):**
```
Redirect → Record click to DB → Return 302
         ↑ adds 5–20ms to every redirect
         ↑ DB becomes a bottleneck at 1.2K RPS
         ↑ DB failure breaks redirects
```

**Asynchronous via Kafka (correct approach):**
```
Redirect → Return 302 immediately         (< 1ms)
         → Publish event to Kafka         (non-blocking)

Analytics Consumer (separate service):
  Reads from Kafka → aggregates → writes to analytics DB
  Lag: acceptable (near real-time, not milliseconds)
```

### Analytics Schema

```sql
CREATE TABLE click_events (
    id              BIGSERIAL PRIMARY KEY,
    short_code      VARCHAR(10) NOT NULL,
    clicked_at      TIMESTAMP NOT NULL,
    ip_address      INET,
    country         VARCHAR(2),
    device_type     VARCHAR(20),  -- 'mobile', 'desktop', 'tablet'
    referrer        TEXT
);

-- For aggregation queries: use TimescaleDB or pre-aggregate via Flink
```

---

## Custom Aliases and Expiry

### Custom Alias Namespace

```
Namespace reservation:
  System-generated codes: Base62 starting from 0 (numeric-heavy)
  Custom aliases: can use full alphanumeric + hyphens
  Reserved words: 'api', 'admin', 'login', 'static' — blocklist

Conflict resolution:
  Custom alias INSERT with ON CONFLICT DO NOTHING
  Return 409 Conflict if alias taken
```

### Expiry Handling

```
Two-layer expiry:
  Layer 1: Redis TTL — automatically removes from cache when expired
           SET short_code long_url EX <seconds>
           
  Layer 2: DB cleanup job — runs nightly
           DELETE FROM urls
           WHERE expires_at < NOW() AND is_active = FALSE;

  On redirect:
    1. Check Redis (GET) — TTL means expired URLs don't exist in cache
    2. Check DB: if expires_at < NOW() → return 410 Gone
    3. Otherwise → redirect
```

---

## Deep Dives

<details>
<summary>What if we need 10 billion URLs?</summary>

At 10B URLs, the single PostgreSQL instance becomes a bottleneck:

**Storage:** 10B × 600 bytes = 6 TB — still fits on one large SSD, but now write throughput matters.

**Sharding strategy:**
- Hash `short_code` to determine shard
- 10 shards × 600 GB each
- Consistent hashing to minimize resharding cost on scale-out

**Why consistent hashing:**
- Standard hash(code) % N means every shard mapping changes when N changes
- Consistent hashing: adding a shard moves only ~1/N keys

**Alternative: Move to DynamoDB**
- short_code as partition key → O(1) lookup, infinite horizontal scale
- No need to manage sharding yourself
- Tradeoff: vendor lock-in, more expensive than self-managed PostgreSQL

</details>

<details>
<summary>How to handle abuse/spam URLs?</summary>

**URL validation pipeline (synchronous):**
1. Regex validation: must be valid HTTP/HTTPS URL
2. Domain blocklist check: known phishing/malware domains (Google Safe Browsing API)
3. Rate limiting per user/IP: max 100 short URLs per hour per user

**Post-creation scanning (asynchronous):**
1. Kafka consumer reads `url.created` events
2. Calls Google Safe Browsing API / VirusTotal
3. If flagged: `UPDATE urls SET is_active = FALSE WHERE short_code = ?`
4. Next redirect attempt returns 410 Gone

**User reporting:**
- `POST /report/{code}` endpoint
- Triggers immediate review queue

</details>

<details>
<summary>Multi-region deployment</summary>

**Read replicas in each region:**
```
Write → US-East Primary
         │ async replication
         ├──→ EU-West Replica (< 100ms lag)
         └──→ AP-South Replica (< 200ms lag)

Read → Route to nearest region
     → Redirect hit: served from local replica
     → Acceptable staleness: new URL takes < 1 second to be globally redirectable
```

**Global Redis:**
- Redis Cluster with cross-region read replicas
- Hot URL cache in every region
- New URL: written to local cache + async propagated to other regions

**DNS routing:**
- Route 53 Latency-Based Routing → nearest region
- Failover routing if region health check fails

</details>

---

## Interview Q&A

**Q: Why not use a UUID as the short code?**

A: UUIDs are 36 characters (`550e8400-e29b-41d4-a716-446655440000`) — that's longer than most URLs we're trying to shorten, and ugly in social media posts. The whole point is brevity. Base62 gives us 7 characters with 3.5 trillion unique combinations.

---

**Q: How do you handle the birthday paradox — won't collisions increase as we have more URLs?**

A: With 62^7 = 3.5 trillion possible codes and 1B total URLs (worst case), the collision probability is approximately (1B)^2 / (2 × 3.5T) ≈ 14% for any given pair. We handle this with: (1) Snowflake IDs which are guaranteed unique before Base62 encoding, eliminating collisions entirely. If using hash-based approach, detect on INSERT with UNIQUE constraint and retry with salt.

---

**Q: What happens if Redis goes down?**

A: The redirect service falls back to PostgreSQL for all reads. At 1.2K RPS, PostgreSQL can handle this — it just has higher latency (5ms vs 0.3ms). We use circuit breaker to fail fast if PostgreSQL is also degraded, returning 503. Redis going down should never result in data loss — it's a cache, not a source of truth.

---

**Q: How would you implement rate limiting on URL creation?**

A: Per-IP rate limit using Redis: INCR `ratelimit:{ip}:{window}` with 1-hour TTL. Allow max 10 creates per hour for anonymous users, 1000 per hour for authenticated users. Return 429 with Retry-After header if exceeded.

---

**Q: 301 vs 302 — when would you use 301?**

A: If analytics are not a requirement (pure URL shortening service with no click tracking), 301 significantly reduces server load — after the first visit, browsers never hit our service again. For a service like Bitly that monetizes analytics, 302 is mandatory. For an internal URL shortener where analytics don't matter, 301 is a valid optimization.

---

**Q: How do you ensure the short code is globally unique in a distributed system?**

A: Snowflake ID generation at the application layer. Each application server has a unique `worker_id` assigned at startup (from a central registry or Zookeeper). The 64-bit ID combines timestamp + worker_id + sequence, guaranteeing global uniqueness without a central counter. No synchronization between workers needed.

---

## Revision Cheatsheet

```
URL SHORTENER — KEY DECISIONS

Algorithm:     Snowflake ID → Base62 encode → 7-char code
               (no collisions, no central coordinator)

DB:            PostgreSQL (1TB/5yr — no sharding needed)
               Index on short_code (primary lookup)

Cache:         Redis, cache-aside, LRU, 16GB
               80% cache hit rate expected

Redirect:      302 (not 301) — required for analytics

Analytics:     Kafka async — zero impact on redirect P99

Expiry:        Redis TTL (automatic) + nightly DB cleanup job

Custom alias:  UNIQUE constraint + 409 on conflict

SCALE NUMBERS
  Writes: 12 RPS (trivial)
  Reads: 1.2K RPS (Redis absorbs 80%)
  Storage: 1TB over 5 years

TRADEOFFS
  MD5 hash: simple, has collision risk
  Sequential counter: no collisions, reveals scale
  Snowflake ID: no collisions, distributed, slightly complex
  → Snowflake wins for production
  
  301: reduces server load, breaks analytics
  302: full analytics, higher server load
  → 302 wins if analytics required (almost always)
```

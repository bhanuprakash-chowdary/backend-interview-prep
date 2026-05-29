# Redis Deep Dive — Senior Backend Engineering

> [!NOTE]
> This is not a tutorial. This is production-depth internals for senior engineers targeting 25-30 LPA product companies. Every section assumes you have used Redis in production caching, session management, or distributed coordination.

---

## Table of Contents

1. [Why Redis](#1-why-redis)
2. [Data Structures — The Core Interview Topic](#2-redis-data-structures)
3. [Redis as a Cache — Patterns](#3-redis-as-a-cache)
4. [Cache Eviction Policies](#4-cache-eviction-policies)
5. [Redis Persistence](#5-redis-persistence)
6. [Pub/Sub vs Streams](#6-pubsub-vs-streams)
7. [Redis Cluster](#7-redis-cluster)
8. [Redis Sentinel](#8-redis-sentinel)
9. [Redis Performance Internals](#9-redis-performance)
10. [Common Production Problems](#10-common-redis-production-problems)
11. [Spring Boot Integration](#11-redis-in-spring-boot)
12. [Interview Q&A](#12-interview-qa)
13. [Revision Cheatsheet](#13-revision-cheatsheet)

---

## 1. Why Redis

### The Architecture That Makes Redis Fast

Redis is fast for reasons most engineers cannot articulate. The correct answer is not "because it's in-memory." Databases like Memcached are also in-memory. Redis is fast because of its **design choices**:

```
┌─────────────────────────────────────────────────────────────┐
│                       Redis Process                          │
│                                                             │
│  Network I/O Thread(s)    Command Processing Thread         │
│  (Redis 6.0+ multi-thread)  (ALWAYS single-threaded)        │
│                                                             │
│  Client requests ──────→ Command queue ──────→ Execute      │
│                           (serialized)         atomically   │
│                                                             │
│  No locks. No mutexes. No context switches on commands.     │
│  Event loop (libevent/ae) — I/O multiplexing via epoll/kqueue│
└─────────────────────────────────────────────────────────────┘
```

**Why single-threaded is fast:**
- **No lock contention:** Multiple threads on shared data require mutexes → contention → overhead. Redis has no shared mutable state between threads during command execution.
- **No context switching:** OS context switches cost ~1-10μs. A Redis command executes in nanoseconds.
- **CPU cache friendliness:** Single-threaded tight loop keeps hot code and data in L1/L2 cache.
- **Predictable latency:** No thread scheduling jitter; P99 latency is tight.

**Redis 6.0 multi-threaded I/O:**
Network I/O (reading request bytes, writing response bytes) is now multi-threaded. Command execution remains single-threaded. This handles the "fat pipe" problem where network I/O was the bottleneck at very high connection counts.

**Result:** Redis can handle 100K-1M+ ops/sec with sub-millisecond P99 latency on a single node.

---

## 2. Redis Data Structures

> [!TIP]
> Data structures are the #1 Redis interview topic at companies like Razorpay, Swiggy, and CRED. Know commands, complexity, AND a real production use case for each.

### String

The most primitive type. Binary-safe (can store any bytes including serialized objects).

```
Key → Value (up to 512MB)
```

| Command | Complexity | Description |
|---|---|---|
| `SET key value [EX secs] [NX]` | O(1) | Set with optional expiry and NX (only-if-not-exists) |
| `GET key` | O(1) | Retrieve value |
| `INCR key` | O(1) | Atomic increment — safe without locks |
| `INCRBY key delta` | O(1) | Increment by delta |
| `DECR / DECRBY` | O(1) | Decrement |
| `SETNX key value` | O(1) | Set only if not exists (deprecated; use `SET ... NX`) |
| `SETEX key secs value` | O(1) | Set with expiry (deprecated; use `SET ... EX`) |
| `GETSET key value` | O(1) | Atomic get-and-set (deprecated; use `GETDEL` or Lua) |
| `MSET / MGET` | O(N) | Multi-key set/get in one round trip |

**Production use cases:**
- **Rate limiting counter:** `INCR user:1234:req_count` + `EXPIRE user:1234:req_count 60`
- **Distributed counter:** API call counts, page views (INCR is atomic — no lost updates)
- **Simple cache:** Serialized JSON object with TTL: `SET user:1234 "{...}" EX 3600`
- **Distributed lock:** `SET lock:payment:123 "owner" NX EX 30` (Redisson is better, but this is the primitive)
- **Feature flags:** `SET feature:dark_mode "enabled"` — instant, no DB query needed

```java
// Atomic rate limiting with strings
redisTemplate.opsForValue().increment("rate:user:" + userId);
redisTemplate.expire("rate:user:" + userId, Duration.ofSeconds(60));
// WARNING: Two commands above are NOT atomic — use Lua script for production rate limiting
```

### List

Doubly-linked list. O(1) push/pop from both ends. O(N) access by index.

| Command | Complexity | Description |
|---|---|---|
| `LPUSH key v1 [v2...]` | O(1) per element | Push to head |
| `RPUSH key v1 [v2...]` | O(1) per element | Push to tail |
| `LPOP key [count]` | O(N count) | Pop from head |
| `RPOP key [count]` | O(N count) | Pop from tail |
| `LRANGE key start stop` | O(N) | Slice of list |
| `LLEN key` | O(1) | List length |
| `BLPOP / BRPOP key timeout` | O(1) | Blocking pop — wait for element |
| `LPOS key element` | O(N) | Find element position |

**Production use cases:**
- **Simple job queue:** `RPUSH queue:email job_payload` + `BLPOP queue:email 0` (blocking consumer)
- **Recent activity feed:** `LPUSH feed:user:123 event_id` + `LTRIM feed:user:123 0 99` (keep last 100)
- **Activity log / audit trail:** `RPUSH audit:order:456 "status_changed"` — ordered by insertion time
- **Notification inbox:** `LPUSH notifications:user:789 notification_json` with trim

> [!WARNING]
> Lists are NOT suitable for large-scale job queues in production. Use dedicated queue solutions (Kafka, SQS, or Redis Streams) for reliability — Lists have no consumer group support, no message acknowledgment, no replay.

### Hash

Map of field → value. Stored compactly for small hashes using ziplist encoding.

| Command | Complexity | Description |
|---|---|---|
| `HSET key field value [field value ...]` | O(1) per pair | Set one or more fields |
| `HGET key field` | O(1) | Get one field |
| `HGETALL key` | O(N fields) | Get all fields and values |
| `HMGET key f1 f2...` | O(N) | Get multiple specific fields |
| `HINCRBY key field delta` | O(1) | Atomic field increment |
| `HKEYS / HVALS` | O(N) | All keys or all values |
| `HDEL key field [field...]` | O(1) per field | Delete fields |
| `HEXISTS key field` | O(1) | Check field existence |

**Production use cases:**
- **User profile/session:** `HSET session:abc123 userId 456 role admin expires 1700000000`
  - More memory-efficient than storing full JSON string — can update individual fields
- **Shopping cart:** `HSET cart:user:123 productId:456 3 productId:789 1` (productId → quantity)
- **Config store:** `HSET app:config feature_x_enabled true max_upload_mb 50`
- **Counters per entity:** `HINCRBY stats:post:456 views 1` — multiple counters in one key

```java
// Store session data — update specific fields without loading full object
HashOperations<String, String, String> ops = redisTemplate.opsForHash();
ops.put("session:" + sessionId, "lastActivity", Instant.now().toString());
ops.put("session:" + sessionId, "requestCount",
    String.valueOf(Long.parseLong(ops.get("session:" + sessionId, "requestCount")) + 1));
```

### Set

Unordered collection of unique strings. Hash table implementation → O(1) add/remove/contains.

| Command | Complexity | Description |
|---|---|---|
| `SADD key v1 [v2...]` | O(1) per element | Add members |
| `SREM key v1 [v2...]` | O(1) per element | Remove members |
| `SISMEMBER key value` | O(1) | Membership test |
| `SMEMBERS key` | O(N) | All members (avoid on large sets) |
| `SCARD key` | O(1) | Set size |
| `SUNION key1 key2...` | O(total elements) | Union of multiple sets |
| `SINTER key1 key2...` | O(N × M) | Intersection |
| `SDIFF key1 key2...` | O(total) | Set difference |
| `SMISMEMBER key v1 v2...` | O(N) | Bulk membership check |

**Production use cases:**
- **Unique visitors today:** `SADD uv:2024-01-15 userId` — SCARD for count (but HyperLogLog is better at scale)
- **User tags/interests:** `SADD user:123:tags "python" "kafka" "distributed-systems"`
- **Mutual friends:** `SINTER friends:user:A friends:user:B`
- **Online users set:** `SADD online_users userId` + `SREM` on logout
- **Blacklist / whitelist:** `SISMEMBER blacklisted_ips clientIp` — O(1) lookup
- **Following/followers:** `SADD user:123:following userId456`

### Sorted Set (ZSet) — Most Versatile Structure

Elements have an associated **score** (floating-point). Stored as a skip list + hash table. O(log N) for most operations.

| Command | Complexity | Description |
|---|---|---|
| `ZADD key score member [score member...]` | O(log N) | Add/update members with scores |
| `ZRANGE key start stop [WITHSCORES]` | O(log N + M) | Range by index (ascending) |
| `ZREVRANGE key start stop` | O(log N + M) | Range by index (descending) |
| `ZRANGEBYSCORE key min max` | O(log N + M) | Range by score |
| `ZRANK key member` | O(log N) | Rank of member (0-based, ascending) |
| `ZREVRANK key member` | O(log N) | Rank descending (0 = highest score) |
| `ZSCORE key member` | O(1) | Get member score |
| `ZINCRBY key delta member` | O(log N) | Increment score |
| `ZCARD key` | O(1) | Set size |
| `ZREM key member [member...]` | O(log N) per element | Remove members |
| `ZRANGEBYLEX key min max` | O(log N + M) | Lexicographic range (same-score elements) |

**Production use cases:**

**Leaderboard:**
```
ZADD leaderboard 15000 "user:123"
ZADD leaderboard 42000 "user:456"
ZREVRANGE leaderboard 0 9 WITHSCORES  → top 10 users
ZREVRANK leaderboard "user:123"        → user's rank
ZINCRBY leaderboard 500 "user:123"     → add 500 points atomically
```

**Sliding window rate limiter (production-grade):**
```
ZADD rate:user:123 <timestamp_ms> <timestamp_ms>  # score = timestamp = member
ZREMRANGEBYSCORE rate:user:123 0 <window_start>    # remove old entries
ZCARD rate:user:123                                 # count in window
EXPIRE rate:user:123 60                             # cleanup
```

**Delayed job queue:**
```
ZADD delayed_jobs <execute_at_unix_ts> "job_payload"
ZRANGEBYSCORE delayed_jobs 0 <now_unix_ts>  # jobs ready to execute
ZREM delayed_jobs "job_payload"             # claim the job
```

**Search autocomplete (common trick):**
All members with same score (0). Use `ZRANGEBYLEX` for prefix matching.

### Bitmap

Not a separate data type — String operations on individual bits. Each Redis String can hold 2^32 bits (512MB → 4 billion bits).

| Command | Complexity | Description |
|---|---|---|
| `SETBIT key offset value` | O(1) | Set bit at position |
| `GETBIT key offset` | O(1) | Get bit at position |
| `BITCOUNT key [start end]` | O(N) | Count set bits |
| `BITOP AND/OR/XOR/NOT dest key [key...]` | O(N) | Bitwise operations |
| `BITPOS key bit [start end]` | O(N) | First bit position |

**Production use cases:**
- **Daily Active Users (DAU):** `SETBIT dau:2024-01-15 userId 1` → `BITCOUNT dau:2024-01-15`
  - 100M users = 100M bits = 12.5MB. Extremely space-efficient.
- **Feature flags per user:** `SETBIT feature:dark_mode userId 1` — check `GETBIT`
- **User activity heatmap:** One bit per user per day — `BITOP AND active_both dau:day1 dau:day2`
- **Permission matrix:** Each bit = one permission; user's permission string as a bitmap

```java
// Track if user visited today
redisTemplate.opsForValue().setBit("dau:" + today, userId, true);

// Count daily active users
redisTemplate.execute((RedisCallback<Long>) connection ->
    connection.bitCount("dau:".concat(today).getBytes()));
```

### HyperLogLog

Probabilistic data structure for approximate cardinality estimation. Uses ~12KB regardless of cardinality. Error rate: **0.81%**.

| Command | Complexity | Description |
|---|---|---|
| `PFADD key element [element...]` | O(1) | Add elements |
| `PFCOUNT key [key...]` | O(1) single key | Approximate unique count |
| `PFMERGE dest key [key...]` | O(N) | Merge multiple HLLs |

**When to use:** When exact count is not required and cardinality is large (millions+).

**Production use cases:**
- **Unique visitor count:** `PFADD uv:page:/home userId` — no memory growth as users increase
- **Unique error types per hour:** `PFADD errors:2024-01-15:14 "NullPointerException"` 
- **A/B test reach:** `PFCOUNT experiment:variant_a` — approximate users exposed
- **Real-time analytics dashboard:** Unique IPs, unique search queries

**vs Set:** Set gives exact count but memory grows linearly (O(N)). HyperLogLog is O(1) memory regardless.

### Geo

Geospatial index stored as a Sorted Set internally. Coordinates encoded as 52-bit geohash → score. Sub-meter precision.

| Command | Complexity | Description |
|---|---|---|
| `GEOADD key longitude latitude member` | O(log N) | Add location |
| `GEODIST key m1 m2 [unit]` | O(log N) | Distance between two members |
| `GEOSEARCH key FROMMEMBER m BYRADIUS r km ASC COUNT 10` | O(N+log M) | Nearest members |
| `GEOPOS key member` | O(N) | Get coordinates |
| `GEOHASH key member` | O(N) | Get geohash string |

**Production use cases:**
- **Nearby drivers (Ola/Uber style):** `GEOADD drivers driverId lng lat` — update on every location ping; `GEOSEARCH drivers FROMMEMBER riderLocation BYRADIUS 5 km ASC COUNT 10`
- **Nearby restaurants (Swiggy/Zomato):** Same pattern — restaurants are static members
- **Delivery zone check:** `GEODIST` to check if address is within delivery radius

```java
// Update driver location (every 5 seconds from mobile)
geoOperations.add("active_drivers", new Point(longitude, latitude), driverId);
geoOperations.expire("active_drivers:driver:" + driverId, Duration.ofMinutes(5));  // auto-expire stale

// Find nearby drivers
Circle circle = new Circle(new Point(riderLng, riderLat), new Distance(5, Metrics.KILOMETERS));
GeoResults<RedisGeoCommands.GeoLocation<String>> results =
    geoOperations.radius("active_drivers", circle);
```

### Streams

Append-only log with consumer groups. Think "Kafka lite" inside Redis.

| Command | Description |
|---|---|
| `XADD stream * field value [field value...]` | Append message (auto-generate ID) |
| `XREAD COUNT N STREAMS stream id` | Read N messages from ID |
| `XGROUP CREATE stream group id` | Create consumer group |
| `XREADGROUP GROUP g CONSUMER c COUNT N STREAMS stream >` | Read undelivered messages |
| `XACK stream group id` | Acknowledge processed message |
| `XPENDING stream group` | View unacknowledged messages |

**Production use cases:**
- **Audit log within a service:** Append events, consumer group for async processing
- **Simple event pipeline:** When Kafka is overkill but you need persistence + consumer groups
- **Microservice internal message bus:** Service-to-service async communication without Kafka infrastructure

---

## 3. Redis as a Cache

### Cache Pattern Comparison

| Pattern | Read Path | Write Path | Consistency | Complexity |
|---|---|---|---|---|
| **Cache-aside (lazy loading)** | App reads cache → miss → reads DB → writes cache | App writes DB only (cache invalidated or left to expire) | Eventual (TTL-based) | Low — app controls all |
| **Write-through** | App reads cache | App writes cache AND DB synchronously | Strong (cache = DB) | Medium — dual write on every update |
| **Write-behind (write-back)** | App reads cache | App writes cache only → async flush to DB | Lag between cache and DB | High — async flush complexity |
| **Read-through** | Cache handles DB read automatically on miss | App writes cache (or DB+cache) | Eventual | Medium — cache must know DB |

### Cache-Aside (Most Common in Java Backend)

```java
public User getUser(String userId) {
    // 1. Check cache
    String cached = redisTemplate.opsForValue().get("user:" + userId);
    if (cached != null) {
        return objectMapper.readValue(cached, User.class);
    }

    // 2. Cache miss — read from DB
    User user = userRepository.findById(userId)
        .orElseThrow(() -> new UserNotFoundException(userId));

    // 3. Populate cache with TTL
    redisTemplate.opsForValue().set(
        "user:" + userId,
        objectMapper.writeValueAsString(user),
        Duration.ofHours(1)
    );

    return user;
}

public void updateUser(String userId, UserUpdateRequest req) {
    // Update DB
    userRepository.save(req.toEntity());

    // Invalidate cache — next read will repopulate from DB
    redisTemplate.delete("user:" + userId);
    // Alternative: update cache directly (write-through behavior)
}
```

> [!WARNING]
> Cache-aside has a **race condition**: two threads can simultaneously miss the cache, both read from DB, and both write to cache. With TTL, this is harmless. For critical consistency, use a mutex pattern (lock during rebuild) or write-through.

### Write-Through

```java
public void updateUserProfile(String userId, UserProfile profile) {
    // Atomic from application perspective — both must succeed
    try {
        // Write to cache first
        redisTemplate.opsForHash().putAll("user:profile:" + userId,
            profileToMap(profile));

        // Write to DB
        userProfileRepository.save(profile);
    } catch (Exception e) {
        // Compensating action: invalidate stale cache on DB failure
        redisTemplate.delete("user:profile:" + userId);
        throw e;
    }
}
```

---

## 4. Cache Eviction Policies

When Redis reaches `maxmemory`, it applies the eviction policy:

| Policy | Eviction Pool | Algorithm | Best Use Case |
|---|---|---|---|
| `noeviction` | None | Reject writes | Session store where loss is unacceptable |
| `allkeys-lru` | All keys | LRU approximation | General cache where all keys are candidates |
| `volatile-lru` | Keys with TTL | LRU approximation | Mix of permanent config and cached data |
| `allkeys-lfu` | All keys | LFU approximation | Skewed access (some keys much hotter than others) |
| `volatile-lfu` | Keys with TTL | LFU approximation | Same as above, with TTL discrimination |
| `allkeys-random` | All keys | Random | Uniform access distribution |
| `volatile-random` | Keys with TTL | Random | Rarely useful |
| `volatile-ttl` | Keys with TTL | Shortest TTL first | Expire soonest-to-expire entries first |

```properties
# redis.conf
maxmemory 4gb
maxmemory-policy allkeys-lfu
```

> [!TIP]
> **LRU vs LFU:** LRU evicts keys not accessed recently. LFU evicts keys accessed least frequently overall. In a Swiggy/Zomato scenario where restaurant menus are cached — popular restaurants accessed constantly, unpopular ones accessed rarely — LFU is superior. LRU would keep a restaurant's menu as long as it was accessed recently, even once.

**Redis LRU is approximate:** Redis samples N random keys (configurable with `maxmemory-samples`) and evicts the oldest-accessed among them. True LRU would require maintaining a global ordered structure — too expensive. The approximation is good enough (usually 5-10 samples).

---

## 5. Redis Persistence

### RDB (Redis Database) — Point-in-Time Snapshots

```
Normal operation:
  Redis (parent process)  ←→  Clients
         │
         │ BGSAVE triggered (interval or manual)
         ↓
  fork() → child process copies page table
         │
         │ Child writes .rdb snapshot to disk (binary format)
         │ Parent continues serving requests
         │ Copy-on-write: parent modifies data → kernel copies page
         ↓
  Child finishes → renames tmp file to dump.rdb
```

```properties
# redis.conf — save snapshot after N seconds if M keys changed
save 3600 1      # every hour if at least 1 key changed
save 300 100     # every 5 min if at least 100 keys changed
save 60 10000    # every minute if at least 10000 keys changed

dbfilename dump.rdb
dir /var/lib/redis
```

**Pros:** Fast restart (binary format loads fast), compact file, minimal performance overhead  
**Cons:** Data loss between snapshots (up to `save` interval worth of writes)

### AOF (Append-Only File) — Write Log

Every write command is appended to `appendonly.aof`. On restart, Redis replays the file.

```properties
appendonly yes
appendfilename appendonly.aof

# Durability vs performance tradeoff
appendfsync always    # fsync after every write — highest durability, ~2-3x slower
appendfsync everysec  # fsync every second — at most 1 second data loss (RECOMMENDED)
appendfsync no        # OS decides when to fsync — fastest, OS-level durability only
```

| appendfsync | Data Loss Risk | Performance Impact |
|---|---|---|
| `always` | None (every write durable) | Significant — fsync is expensive (~1ms per call) |
| `everysec` | Up to 1 second | Minimal — background fsync |
| `no` | Up to OS flush cycle (30s typical) | None — OS buffers |

**AOF Rewrite:** Over time, AOF grows unbounded. Redis rewrites it by forking a process that generates a minimal set of commands to reproduce current state:

```
Original AOF: SET x 1, SET x 2, SET x 3, SET x 4, DEL y
Rewritten:    SET x 4     ← just current state, history eliminated
```

```properties
auto-aof-rewrite-percentage 100   # rewrite when AOF doubles in size
auto-aof-rewrite-min-size 64mb    # minimum size before rewrite kicks in
```

### RDB + AOF Hybrid (Redis 4.0+)

```properties
aof-use-rdb-preamble yes
```

AOF file starts with an RDB snapshot (fast load), then logs writes since snapshot. Best of both: fast restart from RDB, minimal data loss from AOF.

### When to Disable Persistence

```properties
save ""          # disable RDB
appendonly no    # disable AOF
```

Use when Redis is a pure ephemeral cache and losing all data on restart is acceptable (data lives in primary DB, Redis is just a read layer). Significantly better performance and no disk I/O.

---

## 6. Pub/Sub vs Streams

### Pub/Sub

```
Publisher → PUBLISH channel message → Broker → Subscribers (all current subscribers)
```

- **No persistence:** If no subscriber is listening when message is published → message is lost
- **No consumer groups:** Every subscriber receives every message independently
- **No history:** Cannot backfill — late-joining subscribers see nothing from before they subscribed
- **No acknowledgment:** No way to know if subscriber processed the message

```java
// Publisher
redisTemplate.convertAndSend("notifications:user:123", "Your order shipped");

// Subscriber (must be connected at publish time to receive)
@Component
public class NotificationListener implements MessageListener {
    @Override
    public void onMessage(Message message, byte[] pattern) {
        String notification = new String(message.getBody());
        processNotification(notification);
    }
}
```

### Redis Streams

```
XADD stream * field value
XREADGROUP GROUP mygroup consumer1 COUNT 10 STREAMS stream >
XACK stream mygroup messageId
```

- **Persistent:** Messages stored until explicitly deleted or trimmed
- **Consumer groups:** Multiple groups can independently consume the same stream
- **Backfill:** New consumers can start from any message ID or beginning of stream
- **Acknowledgment:** `XACK` confirms processing; `XPENDING` shows unacked messages
- **Exactly-once delivery:** With `XACK` and `XPENDING` polling for redelivery

### Decision Table

| Use Case | Use Pub/Sub | Use Streams |
|---|---|---|
| Real-time chat / notifications (ok to miss) | Yes | No (overkill) |
| Event pipeline (must not lose events) | No | Yes |
| Simple broadcast (live scores, price updates) | Yes | No |
| Job queue with retries | No | Yes |
| Audit log | No | Yes |
| Fanout to real-time connected clients | Yes | No |

### Redis Streams vs Kafka

| Dimension | Redis Streams | Kafka |
|---|---|---|
| Throughput | ~100K msg/sec | Millions/sec per cluster |
| Persistence | In Redis memory (RDB/AOF for durability) | Durable disk log |
| Retention | Limited by memory/trim | Configurable (days/weeks) |
| Consumer groups | Yes | Yes |
| Replay | Yes | Yes |
| Partition/scale-out | No (single key) | Yes (multi-partition) |
| Infrastructure | Zero extra infra if Redis already present | Separate cluster |
| Use when | Low-to-medium volume, Redis already in stack | High volume, complex routing, long retention |

---

## 7. Redis Cluster

### Hash Slot Architecture

```
Redis Cluster divides keyspace into 16,384 slots.

Key → CRC16(key) % 16384 → slot → node

Example (3-node cluster):
  Node A: slots 0-5460
  Node B: slots 5461-10922
  Node C: slots 10923-16383

Key "user:123":
  CRC16("user:123") % 16384 = 8521 → Node B
```

### Hash Tags — Critical for Multi-Key Operations

```
{user_id}.session   → slot = CRC16("user_id") % 16384
{user_id}.cart      → slot = CRC16("user_id") % 16384
{user_id}.profile   → slot = CRC16("user_id") % 16384

ALL THREE land on the SAME node → MGET, MULTI/EXEC work correctly
```

> [!WARNING]
> Without hash tags, `MGET user:123:session user:123:cart` may hit different nodes and fail. Always use `{userId}:session`, `{userId}:cart` pattern when you need multi-key operations.

### Client Routing: MOVED vs ASK

```
Client sends GET {user:123}:session to Node A
Node A responds: MOVED 8521 node-b:6379
Client updates slot map, sends to Node B
(Permanent redirect — slot belongs to Node B)

During resharding:
Node A responds: ASK 8521 node-b:6379
Client sends ASKING to Node B first, then repeats command
(Temporary — slot is mid-migration, not permanently moved)
```

### Cluster Topology

```
Minimum production cluster: 3 primaries + 3 replicas

Primary A ←→ Replica A'
Primary B ←→ Replica B'
Primary C ←→ Replica C'

If Primary A fails:
  Cluster detects failure (CLUSTER_NODE_TIMEOUT, default 15s)
  Replica A' promoted to primary
  New replica assigned to cover A's slots

Cluster is unavailable if it loses a primary AND its only replica simultaneously.
```

### Resharding

Adding a new node requires migrating slots:

```bash
redis-cli --cluster reshard <host>:<port>
# Interactively specify: how many slots, target node, source nodes
# Slots are migrated key by key with MIGRATE command
# Cluster remains online during resharding (uses ASK redirects)
```

---

## 8. Redis Sentinel

### Architecture

```
                    ┌──────────────┐
                    │  Sentinel 1  │
                    └──────┬───────┘
                           │ monitor
         ┌─────────────────┼─────────────────┐
         ▼                 ▼                 ▼
  ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
  │  Sentinel 2 │   │  Sentinel 3 │   │   Primary   │
  └─────────────┘   └─────────────┘   │  Redis Node │
                                       └──────┬──────┘
                                              │ replicate
                                     ┌────────┴────────┐
                                     ▼                 ▼
                              ┌────────────┐  ┌────────────┐
                              │ Replica 1  │  │ Replica 2  │
                              └────────────┘  └────────────┘
```

### Failover Process

1. **Sentinel detects primary unresponsive** (SDOWN — subjective down, only one sentinel thinks it's down)
2. **Quorum agreement** — if `quorum` (e.g., 2 of 3) sentinels agree → ODOWN (objective down)
3. **Leader election** — sentinels elect a sentinel leader via Raft
4. **Promotion** — leader sentinel promotes best replica (most up-to-date, lowest priority number)
5. **Reconfiguration** — other replicas told to replicate from new primary
6. **Client notification** — sentinels publish +switch-master event; clients reconnect

```properties
# sentinel.conf
sentinel monitor mymaster 127.0.0.1 6379 2  # quorum = 2
sentinel down-after-milliseconds mymaster 30000
sentinel failover-timeout mymaster 180000
sentinel parallel-syncs mymaster 1  # replicas to sync at once during failover
```

### Split-Brain Prevention

Without quorum, a network partition could cause two primaries (both sentinels on each side think the other's primary is down). The quorum requirement (majority of sentinels must agree) prevents a partition minority from promoting a replica.

> [!WARNING]
> **Sentinel vs Cluster:** Sentinel is HA for a single Redis instance (one primary, N replicas). Redis Cluster is sharding + HA across multiple primaries. For most applications needing HA without sharding, Sentinel is simpler. Use Cluster when a single primary cannot hold all data in memory.

---

## 9. Redis Performance

### Pipelining

Without pipelining: every command = one round trip (RTT ~0.5ms on localhost, ~1-5ms on network).

```
Normal:
  Client → SET a 1 → Server (1 RTT)
  Client → SET b 2 → Server (1 RTT)
  Client → SET c 3 → Server (1 RTT)
  Total: 3 RTTs

Pipelined:
  Client → [SET a 1, SET b 2, SET c 3] → Server (1 RTT)
  Total: 1 RTT (3x faster)
```

```java
// Spring Data Redis pipelining
List<Object> results = redisTemplate.executePipelined((RedisCallback<Object>) connection -> {
    for (String userId : userIds) {
        connection.stringCommands().get(("user:" + userId).getBytes());
    }
    return null;
});
// All GETs sent in one round trip
```

### Lua Scripting — Atomic Multi-Command Operations

Redis executes Lua scripts atomically (single-threaded, no interleaving). This is the correct way to implement atomic multi-step logic.

```java
// Atomic rate limiter — Lua script
private static final String RATE_LIMIT_SCRIPT =
    "local key = KEYS[1]\n" +
    "local limit = tonumber(ARGV[1])\n" +
    "local window = tonumber(ARGV[2])\n" +
    "local current = redis.call('INCR', key)\n" +
    "if current == 1 then\n" +
    "  redis.call('EXPIRE', key, window)\n" +
    "end\n" +
    "if current > limit then\n" +
    "  return 0\n" +
    "end\n" +
    "return 1";

public boolean isAllowed(String userId, int limit, int windowSeconds) {
    DefaultRedisScript<Long> script = new DefaultRedisScript<>();
    script.setScriptText(RATE_LIMIT_SCRIPT);
    script.setResultType(Long.class);

    Long result = redisTemplate.execute(
        script,
        Collections.singletonList("rate:" + userId),
        String.valueOf(limit),
        String.valueOf(windowSeconds)
    );
    return Long.valueOf(1L).equals(result);
}
```

### MULTI/EXEC Transactions

```java
// MULTI/EXEC: queue commands, execute atomically
// NOTE: Not like DB transactions — no rollback on error; no isolation from other clients during QUEUE phase
redisTemplate.execute(new SessionCallback<List<Object>>() {
    @Override
    public List<Object> execute(RedisOperations operations) {
        operations.multi();
        operations.opsForValue().increment("counter:daily");
        operations.opsForValue().increment("counter:total");
        return operations.exec();  // both increments execute atomically
    }
});
```

> [!NOTE]
> MULTI/EXEC does NOT provide isolation during the queuing phase. Another client can modify keys between your MULTI and EXEC. Use `WATCH` for optimistic locking (CAS), or Lua scripts for true atomicity.

---

## 10. Common Redis Production Problems

### Hot Key

**Problem:** A single key receiving millions of requests/sec. Since Redis is single-threaded for command processing, one hot key monopolizes the thread.

```
Scenario: Black Friday at Flipkart
  "product:iphone15:inventory" → 500,000 requests/sec
  Single Redis thread processes them sequentially → other operations starved
```

**Detection:**
```bash
redis-cli --hotkeys           # requires maxmemory-policy != noeviction
redis-cli monitor | head -100  # real-time command stream (use sparingly — impacts performance)
```

**Solutions:**

| Solution | Mechanism | Tradeoff |
|---|---|---|
| **Local JVM cache** | Cache hot key in application memory (Caffeine) | Stale data risk; per-instance memory |
| **Key sharding** | `product:iphone15:inventory:shard:{0..9}` — distribute across 10 keys | Must aggregate reads; write fan-out |
| **Read replicas** | Route reads to Redis replicas | Replication lag; Cluster required |
| **CDN/Edge caching** | For static-ish data, cache at edge | Infrastructure complexity |

```java
// Local L1 cache + Redis L2 cache pattern
@Service
public class ProductService {
    private final LoadingCache<String, Product> localCache = Caffeine.newBuilder()
        .maximumSize(1000)
        .expireAfterWrite(Duration.ofSeconds(30))  // short TTL for freshness
        .build(this::loadFromRedis);

    public Product getProduct(String productId) {
        return localCache.get(productId);  // L1 hit in microseconds
    }

    private Product loadFromRedis(String productId) {
        // L2 — Redis
        String cached = redisTemplate.opsForValue().get("product:" + productId);
        if (cached != null) return deserialize(cached);
        // L3 — DB
        return productRepository.findById(productId).orElseThrow();
    }
}
```

### Big Key

**Problem:** A key with a very large value (List with 1M elements, String with 50MB, Hash with 100K fields). Operations on big keys block the event loop for milliseconds.

**Detection:**
```bash
redis-cli --bigkeys                  # scans for largest keys per type
redis-cli MEMORY USAGE key          # bytes used by a specific key
redis-cli DEBUG SLEEP 0             # worst-case latency test
```

**Dangerous operations on big keys:**
- `SMEMBERS` on a large Set → O(N) and returns all members at once
- `HGETALL` on a large Hash
- `LRANGE list 0 -1` — returns entire list
- `DEL bigkey` — blocks while freeing memory
- Eviction of big key from LRU — also blocks

**Fix:**
```
Split Set into smaller sets:  user:followers:bucket:0 ... user:followers:bucket:9
Use SCAN instead of SMEMBERS: SSCAN myset 0 COUNT 100  (cursor-based, non-blocking)
Use UNLINK instead of DEL:    UNLINK bigkey  (async background delete — non-blocking)
```

### Cache Stampede (Thundering Herd)

**Problem:** A popular cached key expires. All concurrent requests simultaneously miss the cache, all hit the DB simultaneously, all try to write to cache simultaneously.

```
At T=0: cache key "trending:products" expires
  Thread 1: cache miss → DB query (slow, 200ms)
  Thread 2: cache miss → DB query (slow, 200ms)
  Thread 3: cache miss → DB query (slow, 200ms)
  ... 1000 threads → 1000 simultaneous DB queries → DB overwhelmed
```

**Solution 1: Mutex Lock on Cache Miss**
```java
public List<Product> getTrendingProducts() {
    String cached = redisTemplate.opsForValue().get("trending:products");
    if (cached != null) return deserialize(cached);

    // Acquire distributed lock — only one thread rebuilds cache
    String lockKey = "lock:trending:products";
    Boolean acquired = redisTemplate.opsForValue()
        .setIfAbsent(lockKey, "locked", Duration.ofSeconds(10));

    if (Boolean.TRUE.equals(acquired)) {
        try {
            // Double-check after acquiring lock
            cached = redisTemplate.opsForValue().get("trending:products");
            if (cached != null) return deserialize(cached);

            List<Product> products = productRepository.findTrending();
            redisTemplate.opsForValue().set("trending:products",
                serialize(products), Duration.ofMinutes(5));
            return products;
        } finally {
            redisTemplate.delete(lockKey);
        }
    } else {
        // Another thread is rebuilding — wait and retry
        Thread.sleep(50);
        return getTrendingProducts();  // retry — will likely hit cache
    }
}
```

**Solution 2: Probabilistic Early Expiration (PER)**

Rebuild cache slightly before it expires, probabilistically:

```
When fetching, check: should_early_expire = random() < exp(-delta * beta * log(time_remaining))
If true: rebuild now, before expiry, while value is still valid
Result: spread the rebuild across time, no thundering herd
```

**Solution 3: Never Expire — Refresh Asynchronously**

```java
// Background job refreshes cache every 4 minutes
// TTL set to 5 minutes — cache never actually expires from user perspective
@Scheduled(fixedRate = 240_000)  // 4 minutes
public void refreshTrendingProducts() {
    List<Product> products = productRepository.findTrending();
    redisTemplate.opsForValue().set("trending:products",
        serialize(products), Duration.ofMinutes(5));
}
```

### KEYS Command in Production — Never Use It

```
KEYS pattern  → O(N) across ALL keys in database
             → blocks single event loop thread for entire scan
             → on a 10M key database: seconds of blocking
             → all other clients stall during scan
```

```java
// WRONG — blocks Redis
Set<String> keys = redisTemplate.keys("user:*");

// CORRECT — cursor-based, non-blocking, returns incrementally
ScanOptions options = ScanOptions.scanOptions().match("user:*").count(100).build();
Cursor<byte[]> cursor = redisTemplate.getConnectionFactory()
    .getConnection().scan(options);
while (cursor.hasNext()) {
    String key = new String(cursor.next());
    // process key
}
cursor.close();
```

---

## 11. Redis in Spring Boot

### Configuration

```java
@Configuration
public class RedisConfig {

    @Bean
    public RedisConnectionFactory redisConnectionFactory() {
        // Single node
        RedisStandaloneConfiguration config = new RedisStandaloneConfiguration("localhost", 6379);
        LettuceConnectionFactory factory = new LettuceConnectionFactory(config);

        // Cluster
        // RedisClusterConfiguration clusterConfig = new RedisClusterConfiguration(nodes);
        // return new LettuceConnectionFactory(clusterConfig);

        // Sentinel
        // RedisSentinelConfiguration sentinelConfig = new RedisSentinelConfiguration("mymaster", sentinelNodes);
        // return new LettuceConnectionFactory(sentinelConfig);

        return factory;
    }

    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory factory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(factory);
        template.setKeySerializer(new StringRedisSerializer());
        template.setHashKeySerializer(new StringRedisSerializer());
        template.setValueSerializer(new GenericJackson2JsonRedisSerializer());
        template.setHashValueSerializer(new GenericJackson2JsonRedisSerializer());
        return template;
    }

    @Bean
    public RedisCacheManager cacheManager(RedisConnectionFactory factory) {
        RedisCacheConfiguration defaultConfig = RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl(Duration.ofHours(1))
            .serializeKeysWith(RedisSerializationContext.SerializationPair
                .fromSerializer(new StringRedisSerializer()))
            .serializeValuesWith(RedisSerializationContext.SerializationPair
                .fromSerializer(new GenericJackson2JsonRedisSerializer()))
            .disableCachingNullValues();

        return RedisCacheManager.builder(factory)
            .cacheDefaults(defaultConfig)
            .withCacheConfiguration("users",
                RedisCacheConfiguration.defaultCacheConfig().entryTtl(Duration.ofMinutes(30)))
            .withCacheConfiguration("products",
                RedisCacheConfiguration.defaultCacheConfig().entryTtl(Duration.ofHours(6)))
            .build();
    }
}
```

### Spring Cache Annotations

```java
@Service
public class UserService {

    // Cache the result; key = "user::{userId}"
    @Cacheable(value = "users", key = "#userId")
    public User getUser(String userId) {
        return userRepository.findById(userId).orElseThrow();
    }

    // Update cache on write (write-through)
    @CachePut(value = "users", key = "#user.id")
    public User updateUser(User user) {
        return userRepository.save(user);
    }

    // Evict on delete
    @CacheEvict(value = "users", key = "#userId")
    public void deleteUser(String userId) {
        userRepository.deleteById(userId);
    }

    // Evict ALL entries in the cache
    @CacheEvict(value = "users", allEntries = true)
    public void clearAllUsers() {}
}
```

### Distributed Lock with Redisson

```java
@Configuration
public class RedissonConfig {
    @Bean
    public RedissonClient redissonClient() {
        Config config = new Config();
        config.useSingleServer().setAddress("redis://localhost:6379");
        return Redisson.create(config);
    }
}

@Service
public class PaymentService {

    @Autowired
    private RedissonClient redissonClient;

    public void processPayment(String paymentId, PaymentRequest request) {
        RLock lock = redissonClient.getLock("payment:lock:" + paymentId);

        try {
            // Try to acquire lock, wait up to 5s, auto-release after 30s
            boolean acquired = lock.tryLock(5, 30, TimeUnit.SECONDS);
            if (!acquired) {
                throw new PaymentAlreadyProcessingException(paymentId);
            }

            // Critical section — only one thread processes this payment at a time
            if (paymentRepository.existsByIdempotencyKey(paymentId)) {
                return;  // Already processed
            }
            paymentGateway.charge(request);
            paymentRepository.save(new Payment(paymentId, request));

        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new RuntimeException("Interrupted while acquiring lock", e);
        } finally {
            if (lock.isHeldByCurrentThread()) {
                lock.unlock();
            }
        }
    }
}
```

### Sliding Window Rate Limiter (Production-Grade Lua)

```java
@Service
public class RateLimiterService {

    private static final String SLIDING_WINDOW_SCRIPT =
        "local key = KEYS[1]\n" +
        "local now = tonumber(ARGV[1])\n" +
        "local window = tonumber(ARGV[2])\n" +
        "local limit = tonumber(ARGV[3])\n" +
        "local clearBefore = now - window\n" +
        "\n" +
        "-- Remove entries outside the window\n" +
        "redis.call('ZREMRANGEBYSCORE', key, 0, clearBefore)\n" +
        "\n" +
        "-- Count requests in window\n" +
        "local count = redis.call('ZCARD', key)\n" +
        "\n" +
        "if count < limit then\n" +
        "  -- Add current request\n" +
        "  redis.call('ZADD', key, now, now)\n" +
        "  redis.call('EXPIRE', key, window / 1000)\n" +
        "  return 1  -- allowed\n" +
        "end\n" +
        "\n" +
        "return 0  -- rate limited";

    @Autowired
    private RedisTemplate<String, String> redisTemplate;

    public boolean isAllowed(String userId, int limitPerMinute) {
        DefaultRedisScript<Long> script = new DefaultRedisScript<>();
        script.setScriptText(SLIDING_WINDOW_SCRIPT);
        script.setResultType(Long.class);

        long nowMs = System.currentTimeMillis();
        long windowMs = 60_000L;  // 1 minute window

        Long result = redisTemplate.execute(
            script,
            Collections.singletonList("ratelimit:user:" + userId),
            String.valueOf(nowMs),
            String.valueOf(windowMs),
            String.valueOf(limitPerMinute)
        );

        return Long.valueOf(1L).equals(result);
    }
}
```

---

## 12. Interview Q&A

<details>
<summary><strong>Q: How would you implement a rate limiter using Redis?</strong></summary>

**Three approaches, in order of sophistication:**

**1. Fixed window counter (simplest):**
```
INCR rate:user:123:2024010114    → increment counter for this hour
EXPIRE rate:user:123:2024010114 3600  → expires after 1 hour
```
Problem: burst at window boundary — 200 requests at 11:59 + 200 at 12:00 = 400 requests in 2 minutes.

**2. Sliding window log (most accurate):**
Use Sorted Set with timestamp as both score and member. Remove entries outside window. Count remaining. Add current if under limit.
This is what the Lua script in the code section implements.

**3. Token bucket (Leaky bucket):**
```
GETSET rate:user:123:tokens → current tokens
Calculate tokens added since last_refill timestamp
Apply min(max_tokens, current + added)
If >= 1 token: consume 1, allow. Else: reject.
```
More complex but allows configurable burst capacity.

**Production recommendation:** Sliding window log with Lua script for correctness. Token bucket if you need burst allowance.

**Interview follow-up:** "What if Redis goes down?" — Fail open (allow requests) vs fail closed (reject requests). Most APIs fail open for availability; payment APIs fail closed for safety.

</details>

<details>
<summary><strong>Q: What is the difference between Redis pub/sub and Streams?</strong></summary>

| Dimension | Pub/Sub | Streams |
|---|---|---|
| **Persistence** | None — fire and forget | Yes — messages stored until trimmed |
| **Late consumers** | Miss all messages published before joining | Can start from any past message ID |
| **Consumer groups** | No — all subscribers get all messages | Yes — group coordinates, each message to one consumer |
| **Acknowledgment** | No | Yes — XACK tracks delivery |
| **Replay** | Impossible | Yes — seek to any offset |

**When to choose:**
- Pub/Sub: real-time notifications where missing a message is OK (live sports score updates, collaborative editing cursor positions)
- Streams: anything where message durability, replay, or at-least-once delivery matters

**vs Kafka:** Redis Streams have the same conceptual model as Kafka but without partitions. All data for a stream key lives on one node — cannot scale beyond one node's throughput. Use Kafka for high-throughput pipelines.

</details>

<details>
<summary><strong>Q: Explain the cache stampede problem and how to solve it</strong></summary>

**Problem:** A popular cache key expires. All concurrent requests simultaneously miss the cache. All hit the database simultaneously. DB gets overwhelmed. This can take down production.

**Most common at:** Midnight resets (daily stats caches all expire at 00:00), post-deployment (empty cache after deploy), traffic spikes on cold cache.

**Solutions (choose based on context):**

1. **Mutex/distributed lock:** First thread to miss acquires a lock and rebuilds cache. Others wait or serve stale. Simple, works well for low-to-medium concurrency.

2. **Probabilistic early expiration:** Rebuild cache before actual expiry using a probabilistic trigger. No locking needed. Spread rebuild cost across time.

3. **Background refresh:** Cache entry has a "soft TTL" (trigger refresh) and "hard TTL" (actual expiry). Background thread refreshes on soft TTL. Users always see a valid (slightly stale) value.

4. **Never expire + scheduled refresh:** Proactively refresh before expiry. Guarantees no miss. Requires knowing which keys are popular.

5. **Stale-while-revalidate:** Return stale value immediately; trigger async background refresh. Good for non-critical data where slight staleness is acceptable.

</details>

<details>
<summary><strong>Q: How does Redis Cluster handle key distribution?</strong></summary>

Redis Cluster uses **consistent hashing via hash slots** (not standard consistent hashing).

1. Keyspace divided into 16,384 slots
2. `slot = CRC16(key) % 16384`
3. Each cluster node owns a contiguous range of slots
4. Client library maintains slot → node mapping (refreshed via `CLUSTER SLOTS` or `CLUSTER SHARDS`)

**Key routing:**
- Client computes slot locally (O(1))
- Sends request to the node it believes owns the slot
- If wrong: receives `MOVED slot ip:port` → updates map, retries on correct node
- During resharding: receives `ASK` → temporary redirect while slot migrates

**Hash tags:** `{user_id}:session` — cluster key is `user_id`, not full key. Forces all `{user_id}:*` keys to same slot → enables multi-key operations (MGET, transactions) for keys belonging to the same entity.

**Why 16,384 slots (not 2^32)?**
- Small enough to fit slot→node mapping in a gossip message (2KB bitmap)
- Large enough that redistribution when adding nodes is granular enough to be smooth

</details>

<details>
<summary><strong>Q: What happens when a Redis primary fails in Sentinel mode?</strong></summary>

1. Sentinel pings primary; no response within `down-after-milliseconds` → marks SDOWN (subjectively down)
2. Sentinel gossips with other sentinels — if quorum agrees → marks ODOWN (objectively down)
3. Sentinels elect a Sentinel leader (via Raft-like protocol)
4. Leader sentinel selects best replica to promote:
   - Highest `slave-priority` configured
   - Most up-to-date replication offset (closest to primary's last state)
   - Lowest `runid` as tiebreaker
5. Leader sends `SLAVEOF NO ONE` to chosen replica → becomes new primary
6. Other replicas sent `SLAVEOF new_primary_ip port`
7. Sentinels publish `+switch-master` notification
8. Clients subscribed to sentinels receive notification and reconnect to new primary

**Client behavior:** Well-configured clients (Jedis + Sentinel, Lettuce, Redisson) handle automatic failover. Clients must be configured with Sentinel addresses, not direct Redis address:

```java
// Lettuce with Sentinel
RedisSentinelConfiguration sentinelConfig = new RedisSentinelConfiguration("mymaster",
    Set.of("sentinel1:26379", "sentinel2:26379", "sentinel3:26379"));
```

**Expected downtime:** 30-60 seconds (Sentinel detection + election + promotion + client reconnect).

</details>

<details>
<summary><strong>Q: How would you implement a leaderboard with Redis?</strong></summary>

Sorted Set is the canonical answer. The interviewer wants to see you know all the edge cases.

```java
// Add/update user score
public void addScore(String userId, long points) {
    redisTemplate.opsForZSet().incrementScore("leaderboard:global", userId, points);
}

// Get top 10
public List<LeaderboardEntry> getTopTen() {
    Set<ZSetOperations.TypedTuple<String>> topTen = redisTemplate.opsForZSet()
        .reverseRangeWithScores("leaderboard:global", 0, 9);
    // map to LeaderboardEntry with rank (index + 1) and score
}

// Get user rank (0-based, invert for 1-based rank)
public long getUserRank(String userId) {
    Long rank = redisTemplate.opsForZSet().reverseRank("leaderboard:global", userId);
    return rank != null ? rank + 1 : -1;
}

// Get surrounding users (user's context — show ±2 neighbors)
public List<LeaderboardEntry> getSurroundings(String userId) {
    Long rank = redisTemplate.opsForZSet().reverseRank("leaderboard:global", userId);
    if (rank == null) return Collections.emptyList();
    long start = Math.max(0, rank - 2);
    long end = rank + 2;
    return redisTemplate.opsForZSet()
        .reverseRangeWithScores("leaderboard:global", start, end)
        .stream().map(this::toEntry).collect(toList());
}
```

**Scaling considerations:**
- Single sorted set works up to ~100M members before memory becomes a concern
- For weekly/monthly leaderboards: separate keys `leaderboard:2024:week:3`; delete old ones
- For game with millions of users: shard by score range or geographic region

</details>

<details>
<summary><strong>Q: What's the difference between RDB and AOF persistence?</strong></summary>

| | RDB | AOF |
|---|---|---|
| **Format** | Binary snapshot of all data at a point in time | Log of every write command |
| **Size** | Compact — just current data | Grows over time (rewrite compacts it) |
| **Startup time** | Fast — single binary load | Slow — replay all commands (AOF rewrite helps) |
| **Data loss** | Up to last snapshot interval (minutes) | Up to last fsync (configurable: 0 to ~1 sec) |
| **Performance** | Minimal — fork + background write | Slight — every write appended to file |
| **Use when** | Ephemeral cache needing fast restarts, acceptable data loss | Low data loss tolerance, audit trail important |

**Hybrid (Redis 4.0+):** AOF file starts with RDB snapshot + appended commands since snapshot. Fast startup + minimal data loss. Recommended for most production deployments where persistence matters.

**Disable both** when Redis is a pure cache — crashes just cause a cold cache, not data loss. Eliminates all persistence overhead.

</details>

<details>
<summary><strong>Q: Why is the KEYS command dangerous in production?</strong></summary>

Redis is **single-threaded** for command processing. `KEYS *` or `KEYS user:*` must scan every single key in the database — O(N) where N is total number of keys.

**On a database with 10 million keys:** KEYS can take 500ms-2 seconds. During this entire time, the event loop is blocked processing KEYS. Every other client — reads, writes, everything — is queued and waiting.

**Real production incident pattern:**
- Developer runs KEYS in staging (100K keys, 50ms — seems fine)
- Same command runs in production (10M keys, 3 seconds)
- All users experience 3-second latency spike
- Health checks fail during KEYS → load balancer removes instance → cascading failure

**Correct alternative: SCAN**

```bash
# Cursor-based iteration — never blocks more than O(COUNT) per call
SCAN 0 MATCH user:* COUNT 100
# Returns: [next_cursor, [matching_keys...]]
# Repeat with returned cursor until cursor = 0 (full scan complete)
```

SCAN is not perfectly consistent (may miss or return duplicate keys during resharding), but it's the production-safe approach. Each SCAN call is O(COUNT), not O(N_total).

</details>

---

## 13. Revision Cheatsheet

### Data Structures — Commands + Complexity + Use Case

| Structure | Key Commands | Complexity | Production Use Case |
|---|---|---|---|
| **String** | SET/GET/INCR/SETNX | O(1) | Counters, rate limit, simple cache, distributed lock primitive |
| **List** | LPUSH/RPOP/BLPOP/LRANGE | O(1) push/pop, O(N) range | Recent feed, simple queue, activity log |
| **Hash** | HSET/HGET/HGETALL/HINCRBY | O(1) per field | Session data, user profile, shopping cart |
| **Set** | SADD/SISMEMBER/SINTER/SUNION | O(1) add/member, O(N) ops | Tags, unique visitors, blacklists, mutual friends |
| **Sorted Set** | ZADD/ZRANGE/ZRANK/ZINCRBY | O(log N) | Leaderboard, delayed queue, sliding window rate limit |
| **Bitmap** | SETBIT/GETBIT/BITCOUNT | O(1) bit ops, O(N) count | DAU tracking, feature flags, permission matrix |
| **HyperLogLog** | PFADD/PFCOUNT/PFMERGE | O(1) | Approximate unique count at scale (0.81% error) |
| **Geo** | GEOADD/GEOSEARCH/GEODIST | O(log N) | Nearby search, location-based features |
| **Streams** | XADD/XREADGROUP/XACK | O(1) append | Persistent pub/sub, audit log, simple event pipeline |

### Cache Patterns

| Pattern | Consistency | Write Cost | Use When |
|---|---|---|---|
| Cache-aside | Eventual (TTL) | DB only | Read-heavy, occasional writes |
| Write-through | Strong | DB + Cache | Write-heavy, consistency important |
| Write-behind | Lagged | Cache only (async DB) | Write-heavy, eventual DB consistency OK |

### Eviction Policies

| Policy | When to Use |
|---|---|
| `allkeys-lru` | General cache; all keys are candidates |
| `allkeys-lfu` | Skewed access; very popular keys should survive |
| `volatile-lru` | Mixed permanent config + cached data |
| `noeviction` | Session/state store; loss is unacceptable |

### Persistence Reference

| Mode | Data Loss | Startup Speed | Use Case |
|---|---|---|---|
| RDB only | Up to snapshot interval | Fast | Cache with acceptable loss |
| AOF (everysec) | Up to 1 second | Slow (full replay) | Low data loss requirement |
| RDB + AOF hybrid | Up to 1 second | Fast (RDB preamble) | **Production default** |
| None | All data on crash | N/A | Pure ephemeral cache |

### Critical Production Rules

| Rule | Reason |
|---|---|
| NEVER use `KEYS` in production | Blocks event loop for full scan |
| Use `SCAN` for key enumeration | Cursor-based, non-blocking |
| Use `UNLINK` instead of `DEL` for big keys | Async background delete |
| Use Lua scripts for atomic multi-step operations | Single-threaded atomicity |
| Hash tags `{entity_id}:*` for Cluster | Same slot for multi-key ops |
| Set TTLs on all cache keys | Prevent unbounded memory growth |
| Monitor hotkeys and bigkeys | Proactive detection before incidents |

### Redis Cluster vs Sentinel

| | Sentinel | Cluster |
|---|---|---|
| **Purpose** | HA for one logical primary | Sharding + HA |
| **Scaling** | Vertical only | Horizontal (16,384 slots) |
| **Multi-key ops** | All keys on one node — no issue | Need hash tags for same-slot ops |
| **Minimum nodes** | 3 sentinels + primary + replica | 3 primaries + 3 replicas |
| **Use when** | Data fits in one node's memory | Data exceeds one node's memory |

---

*Battle-tested interview insight:* The single most common Redis mistake in interviews is answering "how do you implement rate limiting with Redis?" using `INCR` + `EXPIRE` as two separate commands. This is a race condition — INCR succeeds but EXPIRE fails → key never expires → permanent rate limit. The correct answer always involves Lua scripting for atomicity, or the `SET key value EX secs` atomic form for simpler cases.

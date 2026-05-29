# Partitioning & Replication

> [!WARNING]
> Partitioning and replication questions are asked together at senior interviews because they represent the same underlying problem: how do you scale a database beyond what a single server can handle? You need to articulate the tradeoffs clearly — partition pruning, shard key hotspots, replication lag, and failover — not just list the features.

---

## 1. Why Partitioning — Single Table Performance Limits

A single database table has physical limits. As it grows to hundreds of millions of rows:

| Problem | Root Cause | Symptom |
|---|---|---|
| Slow full-table scans | VACUUM has to scan all pages for dead tuples | Background maintenance slows down |
| Index bloat | B-Tree index on 500M rows is tall and bloated | Index scans slower, higher I/O |
| Lock contention | Auto-vacuum holds light locks during long scans | Write spikes during maintenance windows |
| Slow range deletes | `DELETE WHERE created_at < '2020-01-01'` scans and marks rows | Retention jobs take hours |
| Backup/restore time | Logical backup of 2TB table takes hours | RTO/RPO violated |
| DDL operations | `ALTER TABLE` may require full table rewrite | Zero-downtime migrations impossible |

Partitioning solves these by dividing one logical table into multiple physical tables (partitions). The database routes queries to relevant partitions automatically — called **partition pruning**.

```sql
-- Without partitioning: DELETE 2 years of data from 10-year table
DELETE FROM events WHERE created_at < '2022-01-01';
-- Touches 80% of table, creates massive bloat, takes hours

-- With monthly partitioning:
DROP TABLE events_2021_12; -- instant, no bloat
-- Or in PostgreSQL:
DETACH PARTITION events_2021_12;
DROP TABLE events_2021_12;
```

---

## 2. Table Partitioning Types

### Range Partitioning (Most Common for Time-Series)

Rows distributed by a continuous range of values. Most common pattern: time-based partitioning for logs, events, orders, metrics.

```sql
-- PostgreSQL declarative range partitioning
CREATE TABLE events (
  id          BIGSERIAL,
  user_id     BIGINT NOT NULL,
  event_type  VARCHAR(50) NOT NULL,
  created_at  TIMESTAMPTZ NOT NULL,
  payload     JSONB
) PARTITION BY RANGE (created_at);

-- Create monthly partitions
CREATE TABLE events_2024_01 PARTITION OF events
  FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');

CREATE TABLE events_2024_02 PARTITION OF events
  FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');

CREATE TABLE events_2024_03 PARTITION OF events
  FOR VALUES FROM ('2024-03-01') TO ('2024-04-01');

-- Default partition catches rows that don't match any range
CREATE TABLE events_default PARTITION OF events DEFAULT;
```

### List Partitioning (Region, Status, Category)

Rows distributed by explicit list of values. Good for categorical data with limited cardinality.

```sql
CREATE TABLE orders (
  id         BIGSERIAL,
  user_id    BIGINT NOT NULL,
  region     VARCHAR(20) NOT NULL,
  status     VARCHAR(20) NOT NULL,
  total      DECIMAL(12,2)
) PARTITION BY LIST (region);

CREATE TABLE orders_us    PARTITION OF orders FOR VALUES IN ('US', 'CA', 'MX');
CREATE TABLE orders_eu    PARTITION OF orders FOR VALUES IN ('GB', 'DE', 'FR', 'IT');
CREATE TABLE orders_apac  PARTITION OF orders FOR VALUES IN ('IN', 'SG', 'AU', 'JP');
CREATE TABLE orders_other PARTITION OF orders DEFAULT;
```

### Hash Partitioning (Even Distribution by Key)

Rows distributed by hash of a key modulo N. Used when there is no natural range or list grouping — purely for distributing load evenly.

```sql
CREATE TABLE user_events (
  id      BIGSERIAL,
  user_id BIGINT NOT NULL,
  event   VARCHAR(100)
) PARTITION BY HASH (user_id);

CREATE TABLE user_events_p0 PARTITION OF user_events
  FOR VALUES WITH (MODULUS 4, REMAINDER 0);
CREATE TABLE user_events_p1 PARTITION OF user_events
  FOR VALUES WITH (MODULUS 4, REMAINDER 1);
CREATE TABLE user_events_p2 PARTITION OF user_events
  FOR VALUES WITH (MODULUS 4, REMAINDER 2);
CREATE TABLE user_events_p3 PARTITION OF user_events
  FOR VALUES WITH (MODULUS 4, REMAINDER 3);
```

### Composite (Sub-Partitioning)

Partition by range, then sub-partition each range partition by hash or list.

```sql
-- Partition by date range, then sub-partition by region
CREATE TABLE events_2024_01 PARTITION OF events
  FOR VALUES FROM ('2024-01-01') TO ('2024-02-01')
  PARTITION BY LIST (region);

CREATE TABLE events_2024_01_us PARTITION OF events_2024_01
  FOR VALUES IN ('US');
```

> [!NOTE]
> Composite partitioning creates many small physical tables. Query planning time increases with partition count. Keep the total number of partitions under a few hundred for practical performance.

---

## 3. PostgreSQL Declarative Partitioning — Internals

### Partition Pruning

The planner eliminates irrelevant partitions based on the query's WHERE clause against the partition key. This is the primary performance benefit of partitioning.

```sql
-- Query only touches events from January 2024
EXPLAIN SELECT * FROM events WHERE created_at >= '2024-01-15' AND created_at < '2024-01-20';

-- Output:
-- Append
--   ->  Seq Scan on events_2024_01
--         Filter: ((created_at >= '2024-01-15') AND (created_at < '2024-01-20'))
-- (Only events_2024_01 scanned; all other partitions pruned)
```

Pruning only works when the query's WHERE clause directly references the partition key. If the partition key is wrapped in a function:

```sql
-- BAD: EXTRACT defeats pruning (function on partition key)
SELECT * FROM events WHERE EXTRACT(MONTH FROM created_at) = 1;
-- Scans ALL partitions

-- GOOD: range condition enables pruning
SELECT * FROM events WHERE created_at >= '2024-01-01' AND created_at < '2024-02-01';
-- Scans only events_2024_01
```

### Global vs Local Indexes

**Local index:** Index defined on a partition — applies only to that partition's data. Default behavior when you create an index on the parent table.

```sql
-- Creates an index on EACH partition automatically
CREATE INDEX idx_events_user_id ON events(user_id);
-- Becomes: idx_events_2024_01_user_id, idx_events_2024_02_user_id, etc.
```

**Practical implication:** An index scan on `events WHERE user_id = 5` must check all partition indexes (Append node in EXPLAIN). If created_at is not in the WHERE clause, all partitions are scanned.

**Design principle:** For partitioned tables, queries should almost always include the partition key in the WHERE clause. Queries that don't benefit from pruning may be slower than on an unpartitioned table (due to planning overhead for many partitions).

```sql
-- Unique constraints on partitioned tables MUST include the partition key
-- PostgreSQL requirement: global unique index not natively supported
CREATE UNIQUE INDEX ON events(id, created_at); -- includes partition key
-- Cannot enforce uniqueness of id alone across all partitions without this
```

### Partition Maintenance

```sql
-- Create next month's partition (automate with pg_cron or application job)
CREATE TABLE events_2024_12 PARTITION OF events
  FOR VALUES FROM ('2024-12-01') TO ('2025-01-01');

-- Remove old partition (instant, no bloat)
ALTER TABLE events DETACH PARTITION events_2021_01;
DROP TABLE events_2021_01;

-- Archive: detach and keep for cold storage queries
ALTER TABLE events DETACH PARTITION events_2021_01;
-- events_2021_01 is now a standalone table, queryable independently

-- Automate with pg_partman extension (manages partition creation/dropping)
```

---

## 4. MySQL Partitioning

MySQL supports `RANGE`, `LIST`, `HASH`, and `KEY` partitioning with similar semantics but key differences:

```sql
-- MySQL range partitioning (uses integer timestamps)
CREATE TABLE orders (
  id         BIGINT AUTO_INCREMENT,
  created_at DATETIME NOT NULL,
  total      DECIMAL(12,2),
  PRIMARY KEY (id, created_at)  -- MySQL: PK must include partition key
) PARTITION BY RANGE (UNIX_TIMESTAMP(created_at)) (
  PARTITION p2024_q1 VALUES LESS THAN (UNIX_TIMESTAMP('2024-04-01')),
  PARTITION p2024_q2 VALUES LESS THAN (UNIX_TIMESTAMP('2024-07-01')),
  PARTITION p2024_q3 VALUES LESS THAN (UNIX_TIMESTAMP('2024-10-01')),
  PARTITION p2024_q4 VALUES LESS THAN (UNIX_TIMESTAMP('2025-01-01'))
);
```

**Key MySQL constraint:** The partition key MUST be part of every unique index (including the primary key). This is a schema design constraint that PostgreSQL does not have.

---

## 5. Sharding vs Partitioning

### The Core Distinction

| Dimension | Partitioning | Sharding |
|---|---|---|
| Location | All partitions on same server instance | Each shard on a different server |
| Transparency | Fully transparent — same connection string | Requires routing logic (app or middleware) |
| Cross-partition queries | Supported natively (Append node) | Requires scatter-gather, very expensive |
| Failure isolation | No — one server failure kills all partitions | Yes — shard failure affects only its data |
| Scaling | Vertical (add CPU/RAM to one server) | Horizontal (add more servers) |
| Operational complexity | Low | High |

### Application-Level Sharding

```java
// Application computes shard from user_id
int shardId = userId % NUM_SHARDS;
DataSource ds = shardDataSources[shardId];
// All queries for this user go to this DataSource

// Schema is identical on each shard — only the data differs
// SELECT * FROM orders WHERE user_id = 12345;
// → routes to shard (12345 % 8) = 5
// → executes on shard-5 database server
```

### Consistent Hashing for Shard Assignment

Simple modulo sharding (`user_id % N`) is brittle: when you add a new shard, almost every row maps to a different shard — massive data migration required.

**Consistent hashing** places shard nodes on a ring. Each key maps to the nearest node clockwise. Adding a node only re-routes keys between the new node and its predecessor.

```
Ring (0 to 2^32):
  Node A: 0    to 1,073,741,824
  Node B: 1,073,741,825 to 2,147,483,648
  Node C: 2,147,483,649 to 3,221,225,472
  Node D: 3,221,225,473 to 4,294,967,295

Adding Node E between B and C:
  Only keys from B's upper range need to move to E
  A, B (partial), D unchanged
```

Libraries: Ketama algorithm (used by Memcached), JumpHash, Rendezvous hashing.

### Hotspot Problem with Shard Keys

A hotspot occurs when one shard receives disproportionate traffic because the shard key distribution is skewed.

```
Bad shard key: user_id % 8 for a system where 10 users account for 60% of traffic
→ Whichever shards those 10 users land on are overwhelmed

Bad shard key: date (partition by day) for a news/social media app
→ Today's shard gets all writes; yesterday's shards get no writes

Solution strategies:
1. Composite key: hash(user_id || suffix) where suffix cycles 0-9
   → Each user's data spread across up to 10 shards
   → Queries for a user need to scatter to up to 10 shards (tradeoff)

2. Virtual nodes: each physical shard handles multiple virtual shard IDs
   → Rebalancing moves virtual nodes, not physical data

3. Random salt for hot write partitions
```

### Cross-Shard Queries — The Nightmare

```sql
-- Single shard: instant
SELECT * FROM orders WHERE user_id = 12345;

-- Cross-shard aggregate: scatter-gather — query all shards, merge results
SELECT COUNT(*), SUM(total) FROM orders WHERE created_at > '2024-01-01';
-- Must run on ALL 8 shards, collect results, aggregate in application layer
-- Latency: max(shard latency) not average
-- Not supported by standard SQL drivers — requires application or proxy layer
```

**Design implication:** Shard key must be chosen so that the vast majority of business queries are single-shard. Cross-shard queries should be exceptional (background jobs, analytics) never in hot paths.

---

## 6. Database Replication

### Primary-Replica Architecture

```
            Writes
              │
        ┌─────▼──────┐
        │   Primary  │ ─────WAL──────► Replica 1
        │  (Leader)  │ ─────WAL──────► Replica 2
        └────────────┘ ─────WAL──────► Replica 3
                                          │
                              Reads ──────┘
```

**Primary** handles all writes. **Replicas** receive a stream of changes and apply them to maintain an up-to-date copy. Reads can be routed to replicas to distribute read load.

### Synchronous vs Asynchronous Replication

| Mode | Durability | Latency | Availability |
|---|---|---|---|
| Asynchronous | Potential data loss on primary failure (lag window) | Low latency writes | Replica failure doesn't block primary |
| Synchronous | Zero data loss — commit acks only after replica confirms write | Added latency = RTT to replica | Primary blocks if synchronous replica goes down |
| Quorum (semi-sync) | Data loss if majority fail simultaneously | Middle ground | Majority must be up |

```sql
-- PostgreSQL: configure synchronous replication
-- postgresql.conf on primary:
synchronous_standby_names = 'ANY 1 (replica1, replica2, replica3)'
-- Commit returns only after at least 1 named replica confirms WAL receipt
-- 'FIRST 1': oldest named replica must confirm (not just any)
```

### Replication Lag — Causes and Impact

**Replication lag** is the delay between a write committing on the primary and becoming visible on replicas.

Causes:
- Network latency between primary and replica
- Replica CPU/IO saturated (can't apply WAL fast enough)
- Large transactions (WAL not applied until entire transaction completes)
- DDL operations causing conflicts

```sql
-- Monitor replication lag on primary
SELECT
  client_addr,
  state,
  sent_lsn,
  write_lsn,
  flush_lsn,
  replay_lsn,
  (sent_lsn - replay_lsn) AS replication_lag_bytes,
  write_lag,
  flush_lag,
  replay_lag
FROM pg_stat_replication;

-- On replica: check own lag
SELECT now() - pg_last_xact_replay_timestamp() AS replication_lag;
```

### Read-Your-Writes Consistency Problem

```
Timeline:
1. User updates their profile photo → writes to PRIMARY → immediate success
2. App routes next read to REPLICA
3. REPLICA has 500ms replication lag — profile photo update not yet applied
4. User sees their old photo → confusion

This is the read-your-writes consistency problem.
```

**Solutions:**

**Option 1: Read from primary after your own writes**
```java
// After a write operation:
// Route the immediate subsequent read for this user to primary
// Route other reads (other users' data) to replicas
```

**Option 2: Track write timestamp, read from replica only if caught up**
```python
# After write to primary, store LSN:
write_lsn = conn.execute("SELECT pg_current_wal_lsn()").scalar()

# Before reading from replica, check lag:
replica_lsn = replica_conn.execute("SELECT pg_last_wal_replay_lsn()").scalar()
if replica_lsn >= write_lsn:
    # Replica has caught up — safe to read
else:
    # Fall back to primary
```

**Option 3: Sticky sessions — route a user's requests to the same replica for a window**

**Option 4: Accept eventual consistency and handle in UI (spinner, optimistic UI)**

---

## 7. Replication in PostgreSQL — WAL Shipping

### Streaming Replication

PostgreSQL replication is based on the **Write-Ahead Log (WAL)** — a sequential append-only log of every change. The primary sends WAL records to standbys which replay them.

```
Primary:
  Transaction commits → write to WAL → apply to heap
  WAL sender process → stream WAL records to replica's WAL receiver process

Replica:
  WAL receiver → write to local WAL
  Startup process → replay WAL (apply changes to local heap)
  Replica stays in "hot standby" — readable but not writable
```

```bash
# postgresql.conf on primary:
wal_level = replica              # minimum for streaming replication
max_wal_senders = 5              # max concurrent replica connections
wal_keep_size = 1GB              # keep WAL for replicas that fall behind

# pg_hba.conf on primary:
host replication replicator 10.0.1.0/24 md5

# Recovery configuration on replica (postgresql.conf):
primary_conninfo = 'host=10.0.1.10 port=5432 user=replicator'
hot_standby = on
```

### Logical Replication

Unlike physical (streaming) replication which replicates WAL bytes, logical replication replicates row-level changes (INSERT/UPDATE/DELETE) in a protocol that allows:
- Replicating to different PostgreSQL versions
- Replicating specific tables (not entire database)
- Replicating to non-PostgreSQL targets (Kafka, data warehouses)

```sql
-- On primary: create publication
CREATE PUBLICATION orders_pub FOR TABLE orders, order_items;

-- On replica: create subscription
CREATE SUBSCRIPTION orders_sub
  CONNECTION 'host=primary dbname=myapp user=replicator'
  PUBLICATION orders_pub;
```

### Failover and Promotion

```bash
# Promote replica to primary (when primary fails)
# PostgreSQL 12+:
pg_ctl promote -D /var/lib/postgresql/data

# Or create trigger file:
touch /var/lib/postgresql/data/failover.signal

# After promotion, former primary (if recovered) must be configured as replica
# to avoid split-brain

# Tools: Patroni (most common), repmgr, pg_auto_failover
```

**Patroni architecture (production standard):**
- Uses etcd/Consul/Zookeeper for consensus on who is primary
- Automatic failover with configurable health checks
- Prevents split-brain by requiring consensus before promotion

---

## 8. Multi-Primary Replication

In multi-primary (active-active) setups, multiple nodes accept writes simultaneously. Changes are replicated to other nodes.

### Conflict Resolution

```
Node A: UPDATE products SET price = 100 WHERE id = 1
Node B: UPDATE products SET price = 150 WHERE id = 1
Both commit concurrently — which value wins?

Strategies:
1. Last Write Wins (LWW): latest timestamp wins → can lose legitimate writes
2. Application-level resolution: conflict detected, human/logic decides
3. Avoid conflicts: route writes for the same entity to the same node
4. CRDT structures: data types designed for conflict-free merging
```

### When Multi-Primary is Needed vs Avoided

| Scenario | Recommendation |
|---|---|
| Active-active across geographies for DR | Consider — but architect to avoid conflicts (route by geography) |
| High write throughput exceeding single primary capacity | Shard first; multi-primary adds enormous complexity |
| Read scaling | Primary + multiple replicas is simpler and correct |
| Active-active within same datacenter | Avoid — primary + replica is almost always sufficient |

> [!WARNING]
> Multi-primary replication is operationally complex and conflict-prone. Most 25–30 LPA product companies use a single primary + multiple read replicas model. Multi-primary is reserved for specific geo-redundancy use cases. Know when NOT to use it.

---

## 9. Production Considerations

### Connection Routing

```yaml
# PgBouncer: connection pooling + read/write routing
# Application layer routing:

datasource:
  write:
    url: jdbc:postgresql://primary:5432/myapp
  read:
    url: jdbc:postgresql://replica-1:5432/myapp,replica-2:5432/myapp
    # Most JDBC drivers support multiple hosts for load balancing
```

```java
// Spring data source routing
@ReadOnlyTransaction → routes to replica DataSource
@Transactional → routes to primary DataSource
```

### Lag Monitoring in Production

```sql
-- Alert thresholds (typical):
-- Warning: replication lag > 30 seconds
-- Critical: replication lag > 5 minutes
-- Emergency: replica fell off WAL stream (needs full resync)

-- Check if replica has fallen behind WAL retention window:
SELECT slot_name, active, restart_lsn,
       pg_current_wal_lsn() - restart_lsn AS lag_bytes
FROM pg_replication_slots;
-- If lag_bytes > wal_keep_size: replica is in danger of being unable to reconnect
```

### Failover Strategies

| Strategy | RTO | Complexity | Data Loss Risk |
|---|---|---|---|
| Manual failover | Minutes to hours | Low | Low (with sync replica) |
| Patroni automatic | 30–60 seconds | Medium | Low (configurable) |
| AWS RDS Multi-AZ | 60–120 seconds | Very Low (managed) | Near zero |
| Multi-region failover | Minutes | High | Depends on sync mode |

**RTO** = Recovery Time Objective (how long the system is down)
**RPO** = Recovery Point Objective (how much data can be lost)

```sql
-- Production: always monitor these
SELECT * FROM pg_stat_replication;   -- replication health
SELECT * FROM pg_stat_wal_receiver;  -- replica's view of replication
SELECT pg_is_in_recovery();          -- is this instance a replica? (true/false)
```

---

## 10. Interview Questions

<details>
<summary><strong>Q1: What is partition pruning and what can prevent it?</strong></summary>

**Answer:** Partition pruning is the query planner's ability to eliminate irrelevant partitions from a query's execution plan by examining the WHERE clause against the partition key definition. If the query filters on `created_at` and the table is range-partitioned by `created_at`, only partitions whose ranges overlap the filter need to be scanned.

**Things that prevent pruning:**

1. **Function applied to partition key:**
   ```sql
   WHERE EXTRACT(YEAR FROM created_at) = 2024  -- no pruning
   WHERE created_at >= '2024-01-01' AND created_at < '2025-01-01'  -- pruning works
   ```

2. **Partition key not in WHERE clause:**
   ```sql
   -- Table partitioned by user_id
   WHERE status = 'pending'  -- full scan of all partitions
   ```

3. **Non-immutable functions in partition definition** — can prevent pruning at planning time (dynamic pruning still possible at runtime)

4. **enable_partition_pruning = off** — diagnostic setting, should never be off in production

Pruning at **planning time** (plan doesn't include excluded partitions at all) is more efficient than **runtime pruning** (partitions excluded during execution). Planning-time pruning requires the filter value to be a constant or parameter at planning time.

</details>

<details>
<summary><strong>Q2: Your orders table is partitioned by month. A query filters only by user_id (not by date). How does the planner handle this and what is your recommendation?</strong></summary>

**Answer:** Without `created_at` in the WHERE clause, no partition pruning occurs. The planner generates an **Append** node that scans every partition's `user_id` index. For a table with 48 monthly partitions, this means 48 index scans — likely worse than a single index scan on an unpartitioned table, plus higher planning overhead.

**Diagnosis:**
```sql
EXPLAIN SELECT * FROM orders WHERE user_id = 12345;
-- Shows: Append → 48x Index Scan on orders_YYYY_MM
```

**Recommendations:**

1. **If this query pattern is frequent:** This is a sign the partition key was chosen incorrectly. Consider partitioning by user_id range or hash instead of date — but this may conflict with other query patterns (date range aggregations).

2. **Composite partitioning:** Partition by date range, then sub-partition by user_id hash — supports both query patterns but creates many small partitions.

3. **Explicit date range:** If the application knows the time range, include it: `WHERE user_id = 12345 AND created_at >= NOW() - INTERVAL '1 year'`.

4. **Separate summary/materialized view:** For user-centric queries across all time, maintain a separate `user_order_summary` table.

The core lesson: partitioning solves the problems of the query patterns you design for. It creates new problems for patterns that don't align with the partition key.

</details>

<details>
<summary><strong>Q3: Explain the read-your-writes consistency problem in a primary-replica setup. How do you solve it?</strong></summary>

**Answer:** After a user writes to the primary, a subsequent read routed to a replica may not reflect that write if the replica has not yet applied it (replication lag). The user experiences seeing stale data — their own changes appear to be lost.

**Common scenario:** User submits a form → write to primary → HTTP redirect → GET request → routed to replica → user sees old data.

**Solutions ranked by implementation cost:**

1. **Route user's reads to primary for a brief window after writes:** Tag the session/request with "just wrote" and route reads to primary for N seconds. Simple but increases primary load.

2. **Sticky primary for write-heavy flows:** After any write in a request, continue reading from primary for the remainder of that request. Standard in connection-pooling proxies (ProxySQL, pgpool-II).

3. **LSN-based consistency:** After write, capture `pg_current_wal_lsn()`. Pass LSN to the read request. Before reading from replica, check `pg_last_wal_replay_lsn()` >= captured LSN. If not, fall back to primary.

4. **Session consistency tokens:** Implemented by CockroachDB, YugabyteDB. The database tracks per-session write timestamps and ensures reads from any replica are consistent with that session's writes.

5. **Accept eventual consistency:** For UI updates, use optimistic UI — immediately show the updated value in the frontend without waiting for the database round-trip. This is acceptable for non-critical updates (profile photo, display name).

The right solution depends on SLA requirements and the criticality of the data.

</details>

<details>
<summary><strong>Q4: When would you choose sharding over partitioning?</strong></summary>

**Answer:** Sharding is necessary when a single database server's resources (CPU, RAM, disk I/O, storage) are insufficient to handle the workload — regardless of how well the schema is optimized.

**Indicators that you need sharding:**
- Write throughput exceeds what a single primary can sustain (typically >50-100K writes/sec for well-tuned PostgreSQL)
- Dataset size exceeds what can be kept on a single server (multiple TB with working set exceeding RAM)
- Single-region deployment is insufficient and active-active across regions is needed

**What partitioning can do that sharding cannot replace:**
- Transparent cross-partition queries (no scatter-gather complexity)
- Native SQL transactions across all partitions
- Much simpler operational model

**Practical advice for most senior interviews:** "I would exhaust all single-server optimizations before sharding: read replicas for read scaling, partitioning for maintenance and query pruning, connection pooling (PgBouncer), hardware upgrades, and schema optimization. Sharding is introduced only when single-server limits are genuinely hit because it introduces enormous operational and query complexity."

Companies that genuinely need sharding: Uber, Shopify, GitHub, Discord (moved to Cassandra for message storage). Most product companies at 10M-100M users operate fine with one well-tuned primary + read replicas + partitioned tables.

</details>

<details>
<summary><strong>Q5: What is the difference between synchronous and asynchronous replication? What is the risk of each?</strong></summary>

**Answer:**

**Asynchronous replication (default in PostgreSQL):**
- Primary commits and returns success to the application immediately
- WAL records are streamed to replicas in the background
- Risk: If primary fails between commit and replica applying the WAL, committed data is lost (the lag window)
- Typical lag: milliseconds to seconds under normal load

**Synchronous replication:**
- Primary commits but does NOT return success until at least one replica confirms it has received and written (not necessarily applied) the WAL record
- Risk: If the synchronous replica goes offline or becomes unreachable, the primary blocks ALL writes waiting for confirmation — the system becomes unavailable for writes
- Risk: Added write latency = network RTT to replica (typically 1–2ms within a datacenter, 10–80ms cross-region)

**Quorum-based semi-synchronous (recommended for production):**
```sql
synchronous_standby_names = 'ANY 1 (replica1, replica2, replica3)'
```
Write commits after any 1 of 3 replicas confirms. If one replica fails, commits continue against the other two. Balances durability and availability.

**Production recommendation:** Use asynchronous replication for most use cases with monitoring and alerting on replication lag. Use synchronous replication (quorum) only for financial data or when zero data loss is a hard requirement, and ensure replicas are in the same datacenter to minimize latency impact.

</details>

<details>
<summary><strong>Q6: You have a monthly partitioned table with 3 years of data (36 partitions). A query scans multiple partitions. How do you optimize it?</strong></summary>

**Answer:** When a query legitimately spans multiple partitions (e.g., a 6-month report), the Append node executes a scan per partition. Optimization approaches:

**1. Ensure local indexes exist and are used:**
```sql
-- Index on parent table creates indexes on all partitions
CREATE INDEX idx_orders_user_amount ON orders(user_id, total);
-- Query planner uses the appropriate partition index
```

**2. Parallel partition scans (PostgreSQL):**
```sql
-- Enable parallel query
SET max_parallel_workers_per_gather = 4;
-- PostgreSQL can scan multiple partitions in parallel
-- Requires: max_parallel_workers configured, table/index stats updated
```

**3. Aggregate at write time (summary tables / materialized views):**
```sql
-- For frequent aggregation queries across large ranges:
CREATE MATERIALIZED VIEW monthly_revenue AS
SELECT date_trunc('month', created_at) AS month, SUM(total) AS revenue
FROM orders GROUP BY 1;

REFRESH MATERIALIZED VIEW CONCURRENTLY monthly_revenue;
-- Query hits materialized view instead of 36 partitions
```

**4. Partition selection in application layer:**
```java
// If the application knows it needs Q1-Q2 data, explicitly specify the range
// in the SQL query rather than relying on full partition scans
String query = "SELECT * FROM orders WHERE created_at >= ? AND created_at < ?";
// Set '2024-01-01' and '2024-07-01' → pruning to 6 partitions only
```

**5. Check for stale statistics:**
```sql
ANALYZE orders; -- refresh statistics after partition changes
```

</details>

---

## 11. Revision Cheatsheet

```
PARTITIONING TYPES
├── Range: continuous range (date, ID) — prunes based on range overlap
├── List: explicit set of values (region, status) — prunes on value match
├── Hash: user_id % N — even distribution, no range pruning possible
└── Composite: partition by range, sub-partition by hash or list

PARTITION PRUNING KILLERS
├── Function on partition key: EXTRACT(YEAR FROM col)
├── Partition key not in WHERE clause
├── Implicit type cast on partition key
└── Dynamic values require runtime pruning (slower than planning-time)

SHARDING vs PARTITIONING
├── Partitioning: same server, transparent, native SQL, vertical scaling
├── Sharding: different servers, routing required, horizontal scaling
├── Cross-shard queries: scatter-gather, expensive, avoid in hot paths
└── Shard key choice: must make 99%+ of queries single-shard

CONSISTENT HASHING
├── Nodes on a ring; key maps to nearest clockwise node
├── Adding node: only adjacent key range migrates
└── vs modulo: modulo requires full reshuffle on node add

REPLICATION
├── Asynchronous: low latency, potential data loss on primary failure
├── Synchronous: zero data loss, added write latency, blocks on replica loss
├── Quorum: ANY 1 of N — balance of durability and availability
└── Lag monitoring: pg_stat_replication.replay_lag

READ-YOUR-WRITES SOLUTIONS (ranked by cost)
├── Optimistic UI: show update immediately, no server round-trip
├── Route post-write reads to primary (session-based)
├── LSN tracking: read from replica only when it's caught up to write LSN
└── Sticky session routing (PgBouncer/ProxySQL)

FAILOVER TOOLS
├── Patroni: etcd/Consul consensus, 30-60s automatic failover
├── AWS RDS Multi-AZ: 60-120s managed failover
└── pg_auto_failover: lightweight, no external consensus store

KEY MONITORING QUERIES
├── pg_stat_replication: per-replica lag, state, LSN positions
├── pg_stat_wal_receiver: replica's view of its replication stream
├── pg_replication_slots: slots and their lag (blocker for WAL cleanup)
└── pg_is_in_recovery(): true = replica, false = primary
```

**Battle-tested interview insight:** When asked about scaling a database, frame your answer in order: (1) query optimization and indexing, (2) connection pooling, (3) read replicas, (4) partitioning for maintenance and pruning, (5) vertical scaling, (6) sharding as last resort. Interviewers who work in product companies know that 95% of scale problems are solved before sharding.

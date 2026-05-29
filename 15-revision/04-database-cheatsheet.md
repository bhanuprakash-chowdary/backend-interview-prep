# Database Internals — Rapid Revision Cheatsheet

> [!TIP]
> **DB questions in interviews have a pattern:** they start with isolation levels, move to indexing, then ask you to debug a slow query. Know this sequence and you'll own the conversation.

---

## 1. Isolation Levels vs Anomalies

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read | Write Skew | Practical Example |
|----------------|:----------:|:-------------------:|:------------:|:----------:|-------------------|
| **READ UNCOMMITTED** | Possible | Possible | Possible | Possible | Rare; can read mid-write data |
| **READ COMMITTED** | Prevented | Possible | Possible | Possible | PostgreSQL default; safe for most reads |
| **REPEATABLE READ** | Prevented | Prevented | Possible (MySQL: Prevented) | Possible | MySQL InnoDB default; snapshot isolation |
| **SERIALIZABLE** | Prevented | Prevented | Prevented | Prevented | Strongest; significant performance cost |

**Anomaly Definitions:**

| Anomaly | What Happens |
|---------|-------------|
| **Dirty Read** | T2 reads T1's uncommitted data; T1 rolls back → T2 read was invalid |
| **Non-Repeatable Read** | T2 reads a row twice; T1 updates it between reads → different values |
| **Phantom Read** | T2 runs same range query twice; T1 inserts new row → different result set |
| **Write Skew** | Two transactions each read a condition, both pass, both write — invariant violated | 
| **Lost Update** | T1 and T2 both read X, both update X → one update is lost |

**Write Skew Example (the hardest one):**
```sql
-- Two doctors checking if they can go on leave (must keep 1 doctor on call)
-- TX1: SELECT COUNT(*) FROM doctors WHERE on_call = true  → 2 (ok to leave)
-- TX2: SELECT COUNT(*) FROM doctors WHERE on_call = true  → 2 (ok to leave)
-- TX1: UPDATE doctors SET on_call = false WHERE id = 1
-- TX2: UPDATE doctors SET on_call = false WHERE id = 2
-- Result: 0 doctors on call — invariant violated
-- Fix: SERIALIZABLE or SELECT FOR UPDATE
```

> [!NOTE]
> **PostgreSQL uses MVCC (Multi-Version Concurrency Control)** — readers never block writers, writers never block readers. Read Committed sees the latest committed snapshot per statement; Repeatable Read sees a snapshot taken at TX start.

---

## 2. PostgreSQL vs MySQL Key Differences

| Feature | PostgreSQL | MySQL (InnoDB) |
|---------|-----------|----------------|
| **Default isolation** | Read Committed | Repeatable Read |
| **MVCC** | Yes (heap-based with visibility map) | Yes (undo log-based) |
| **ACID** | Full | Full (InnoDB only; MyISAM no) |
| **Window functions** | Full support | Full (MySQL 8.0+) |
| **CTEs** | Yes + writable CTEs | Yes (MySQL 8.0+) |
| **JSON support** | Native `jsonb` (indexed, binary) | `JSON` (text, less performant) |
| **Partial indexes** | Yes | No |
| **Covering indexes** | Yes | Yes (InnoDB clustered covers PK) |
| **Full-text search** | Yes (tsvector/tsquery) | Yes (FULLTEXT index) |
| **Foreign key** | Yes (enforced) | Yes (InnoDB) / No (MyISAM) |
| **Inheritance** | Yes (table inheritance) | No |
| **Custom types** | Yes (enums, domains, composites) | Limited |
| **Array type** | Yes (1D, 2D, indexed) | No |
| **Sequences** | `SEQUENCE` object | `AUTO_INCREMENT` |
| **Replication** | Logical + streaming (WAL-based) | Binlog-based (row/statement/mixed) |
| **Vacuum** | Required (MVCC dead tuples) | Automatic (undo log purge) |
| **Tablespaces** | Yes | Yes |
| **Clustering** | Multi-master via Patroni/Citus | MySQL Group Replication |
| **Typical cloud** | RDS for PostgreSQL, Aurora PG | RDS for MySQL, Aurora MySQL |

---

## 3. Index Types Quick Reference

| Type | When to Use | Limitation | DB Support |
|------|------------|------------|------------|
| **B-Tree (default)** | Equality, range, ORDER BY, LIKE 'prefix%' | Not useful for `LIKE '%suffix'` | All |
| **Hash** | Equality only (`=`); slightly faster than B-tree | No range queries; not crash-safe in older PG | PostgreSQL |
| **GIN (Generalized Inverted)** | Full-text search, JSONB, array containment | Slow writes (expensive to maintain) | PostgreSQL |
| **GiST** | Geometric, range types, nearest-neighbor | Complex; slower point lookup | PostgreSQL |
| **BRIN (Block Range)** | Naturally ordered data (timestamps, sequential IDs) | High false positives; heap-correlation dependent | PostgreSQL |
| **Covering index** | Query uses only indexed columns; avoids heap access | Extra storage; slower writes | All |
| **Partial index** | Frequent queries on subset of rows (e.g., `WHERE active=true`) | Only used when query matches predicate | PostgreSQL |
| **Composite index** | Multi-column queries; leftmost prefix rule | Order matters; not useful if leading column missing | All |
| **Functional index** | Index on expression (`LOWER(email)`) | Not used if query expression doesn't match exactly | PostgreSQL, MySQL 8.0+ |
| **Clustered index** | Physical data order matches index; range scans fast | One per table; InnoDB uses PK automatically | MySQL (PK = clustered) |
| **Spatial index (R-Tree)** | Geospatial queries (PostGIS, MySQL spatial) | Specialized; requires extension | PostgreSQL (PostGIS), MySQL |

**Index selection quick rules:**
- Always index foreign keys (avoids full table scan on JOIN)
- Index columns in WHERE, JOIN, ORDER BY, GROUP BY
- Composite index: put equality condition columns first, then range, then sort
- Don't index low-cardinality columns (e.g., boolean flags — query planner skips index if selectivity < ~5%)

---

## 4. EXPLAIN Output Terms

| Term | Meaning | Good Sign? |
|------|---------|------------|
| **Seq Scan** | Full table scan — reading every row | Only on small tables |
| **Index Scan** | Using index to find rows, then fetching from heap | Good for selective queries |
| **Index Only Scan** | Using index only — no heap access (covering index) | Excellent — no random I/O |
| **Bitmap Index Scan** | Build bitmap of matching rows, then heap scan | Good for medium selectivity |
| **Bitmap Heap Scan** | Fetch heap pages using bitmap (used after bitmap index scan) | Normal pattern |
| **Nested Loop** | For each row in outer, find matching row in inner via index | Good for small outer sets |
| **Hash Join** | Build hash table of smaller relation, probe with larger | Good for large joins |
| **Merge Join** | Both inputs sorted; merge in order | Good when inputs already sorted |
| **cost=X..Y** | Startup cost .. total cost in arbitrary units | Lower is better; compare options |
| **rows=N** | Estimated row count | If wildly off → run ANALYZE |
| **actual rows=N** | Real row count (EXPLAIN ANALYZE only) | Should match estimated rows |
| **loops=N** | How many times node executed | High loops in nested loop = N+1 |
| **Filter** | Row filter AFTER index/scan (removes rows post-access) | Bad if removes many rows |
| **Recheck Cond** | GIN/GiST bitmap recheck | Normal for these index types |
| **Buffers: hit=N** | Pages found in shared_buffers (cache) | High hit = good buffer usage |
| **Buffers: read=N** | Pages read from disk | High read = consider more cache |
| **Planning Time** | Time to generate query plan | Usually negligible |
| **Execution Time** | Actual wall time | The one you optimize |

```sql
-- Always use EXPLAIN (ANALYZE, BUFFERS) in production debugging:
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT * FROM orders WHERE user_id = 123 AND status = 'pending';
```

---

## 5. Lock Types

| Lock | Mode | Compatibility | Use Case |
|------|------|---------------|----------|
| **ACCESS SHARE** | Read only | All except ACCESS EXCLUSIVE | `SELECT` |
| **ROW SHARE** | Intent to row-lock | Most modes | `SELECT FOR UPDATE`, `SELECT FOR SHARE` |
| **ROW EXCLUSIVE** | Row-level write | Conflicts with SHARE modes | `INSERT`, `UPDATE`, `DELETE` |
| **SHARE UPDATE EXCLUSIVE** | Table maintenance | Conflicts with itself | `VACUUM`, `ANALYZE`, `CREATE INDEX CONCURRENTLY` |
| **SHARE** | Read lock on whole table | Conflicts with writes | `CREATE INDEX` (non-concurrent) |
| **SHARE ROW EXCLUSIVE** | Read + prevent table changes | Most write modes | Explicit use; rare |
| **EXCLUSIVE** | Write lock, allow reads | Most modes | Manual exclusive access |
| **ACCESS EXCLUSIVE** | Full table lock | ALL other locks | `DROP TABLE`, `TRUNCATE`, `ALTER TABLE`, `VACUUM FULL` |

**Row-level locks in DML:**

| Lock | SQL | Blocks |
|------|-----|--------|
| **FOR UPDATE** | `SELECT ... FOR UPDATE` | Other `FOR UPDATE`, all writes |
| **FOR NO KEY UPDATE** | `SELECT ... FOR NO KEY UPDATE` | `FOR UPDATE`, foreign key updates |
| **FOR SHARE** | `SELECT ... FOR SHARE` | Writes but not reads |
| **FOR KEY SHARE** | `SELECT ... FOR KEY SHARE` | `FOR UPDATE` only |

> [!WARNING]
> **`ALTER TABLE` takes ACCESS EXCLUSIVE lock** — it blocks ALL reads and writes. Always use `CREATE INDEX CONCURRENTLY` for production and `ALTER TABLE ... ADD COLUMN DEFAULT NULL` (default null adds without rewrite in PG 11+).

---

## 6. Partition Types

| Type | Use Case | Key Property | Example |
|------|----------|-------------|---------|
| **Range Partitioning** | Time-series, date-based data | Each partition holds rows in a value range | Orders by month: Jan, Feb, Mar... |
| **List Partitioning** | Categorical data | Each partition holds specific enumerated values | Orders by region: US, EU, APAC |
| **Hash Partitioning** | Even distribution, no natural order | Rows distributed by hash of partition key | Users partitioned by `hash(user_id) % 8` |
| **Composite Partitioning** | Combine two strategies | Range then hash, or range then list | Orders by year (range) then region (list) |
| **Horizontal (sharding)** | Distribute across multiple DB instances | Partition + different physical nodes | User 1-1M on DB1, 1M-2M on DB2 |
| **Vertical Partitioning** | Move columns to separate table | Separate frequently-accessed from blob columns | User profile + user_large_data |

**Partition pruning:** Query planner eliminates irrelevant partitions from scan — only works when the WHERE clause includes the partition key.

---

## 7. Replication Modes

| Mode | Durability | Latency Impact | Data Loss Risk | Use Case |
|------|-----------|----------------|----------------|----------|
| **Async replication** | Low (primary only) | None | Up to seconds of data | High-write throughput; analytics replicas |
| **Sync replication** | High (at least 1 replica) | Added round-trip (~1ms) | Zero | Financial data, critical writes |
| **Semi-sync replication** | Medium (1 replica ack, async rest) | ~1ms | Minimal | Compromise; MySQL default |
| **Synchronous_commit=off (PG)** | None (fsync skipped) | Minimal | Up to 600ms buffer | Extreme write throughput; expendable data |
| **Logical replication** | Depends | Async | Depends | Cross-version migration, partial table replication |
| **Streaming replication (WAL)** | Depends | Async typically | Depends | PostgreSQL HA; full physical copy |

**PostgreSQL HA stack:**
- **Patroni** (leader election via etcd/ZooKeeper) + **HAProxy** (VIP routing) + **pgBouncer** (connection pooling)
- Failover time: ~30 seconds with Patroni default settings

---

## 8. Top 15 SQL/DB Interview One-Liners

| # | Question | Answer |
|---|----------|--------|
| 1 | What is MVCC? | Multi-Version Concurrency Control — every write creates a new version; readers see a consistent snapshot without locking writers. |
| 2 | What is a covering index? | An index that contains all columns needed by a query — the query is satisfied from the index alone without touching the heap/table. |
| 3 | What is index cardinality? | The number of unique values in an indexed column — high cardinality (user_id) makes indexes useful; low cardinality (boolean) makes them skipped by the planner. |
| 4 | What is the difference between `DELETE` and `TRUNCATE`? | `DELETE` removes rows one by one, fires triggers, can be rolled back, slow; `TRUNCATE` drops all pages atomically, no triggers, faster, but takes ACCESS EXCLUSIVE lock. |
| 5 | What is a deadlock? | Two transactions each holding a lock the other needs — DB detects cycle and rolls back one transaction; fix by acquiring locks in consistent order. |
| 6 | What is connection pooling? | Maintaining a pool of pre-established DB connections — avoids the overhead of opening a TCP connection + auth handshake per query (~5-10ms each). |
| 7 | What is WAL (Write-Ahead Log)? | All changes are written to a sequential log BEFORE being applied to data pages — enables crash recovery, point-in-time restore, and streaming replication. |
| 8 | What is a hot spot / hot partition? | A shard or partition receiving disproportionate traffic — causes resource exhaustion on one node while others are underutilized; fix with better partition key. |
| 9 | What is vacuum in PostgreSQL? | Background process that removes dead tuples (old MVCC versions) and updates statistics — prevents table bloat and transaction ID wraparound. |
| 10 | What is the N+1 query problem? | Loading N parent records with a lazy association triggers N additional queries for each child — total N+1 queries instead of 1 join. |
| 11 | What is a window function? | A function that operates across a set of rows related to the current row (defined by PARTITION BY + ORDER BY) without collapsing rows like GROUP BY. |
| 12 | What is `EXPLAIN ANALYZE` vs `EXPLAIN`? | `EXPLAIN` shows the query plan; `EXPLAIN ANALYZE` actually runs the query and shows real execution times and row counts — use for debugging performance. |
| 13 | What is a foreign key? | A constraint that ensures referential integrity — the value must exist in the referenced table's primary key; violation throws a constraint error. |
| 14 | When would you NOT use an index? | Low-cardinality column, very small tables (planner prefers seq scan), write-heavy tables where index maintenance cost exceeds read benefit, or columns in expressions without functional index. |
| 15 | What is optimistic vs pessimistic locking? | Pessimistic: lock the row before reading (`SELECT FOR UPDATE`); Optimistic: read freely, check version/timestamp before writing, retry on conflict — optimistic wins for low-contention scenarios. |

---

## 9. Common DB Performance Gotchas

- **`SELECT *` in production:** Fetches all columns including large blobs, prevents covering index usage, increases network payload. Always select specific columns.
- **Missing index on foreign key:** PostgreSQL does not auto-create FK indexes — every join/delete cascade does a full table scan without it.
- **`LIKE '%prefix'` or `LIKE '%text%'`:** Leading wildcard prevents B-tree index usage — requires full scan or GIN full-text index.
- **Type mismatch in WHERE clause:** `WHERE user_id = '123'` when user_id is integer causes implicit cast → index not used. Always match types.
- **Function on indexed column:** `WHERE LOWER(email) = 'x'` does not use an index on `email` — create a functional index: `CREATE INDEX ON users (LOWER(email))`.
- **N+1 in ORM:** Hibernate/JPA's default lazy loading triggers 1 query per association access. Use JOIN FETCH or `@EntityGraph`.
- **Long-running transactions:** Hold locks, cause bloat (PostgreSQL), delay replication apply. Set `statement_timeout` and `lock_timeout` in production.
- **`OFFSET` pagination at scale:** `OFFSET 100000 LIMIT 20` scans and discards 100K rows. Use keyset/cursor pagination: `WHERE id > last_seen_id LIMIT 20`.
- **Unbounded queries:** No `LIMIT` in production queries — returns entire table on bad input. Always add a max limit.
- **Unnecessary `DISTINCT`:** Often signals a bad join producing duplicates — fix the join instead of masking with `DISTINCT`.
- **Statistics out of date:** After bulk inserts/deletes, run `ANALYZE` — stale stats cause wildly wrong query plans.
- **Connection pool exhaustion:** No connection timeout + slow queries = threads pile up waiting → cascading failure. Set `connectionTimeout` and `statement_timeout`.
- **Auto-commit per statement:** In JDBC, `autoCommit=true` wraps each statement in its own transaction — for bulk inserts, explicitly batch in one transaction for 10-100x speedup.
- **`OR` conditions preventing index use:** `WHERE a = 1 OR b = 2` often can't use a single index efficiently — consider `UNION ALL` of two indexed queries.

---

*Last updated: Pre-interview revision. Reference `03-system-design-cheatsheet.md` for database selection in system design.*

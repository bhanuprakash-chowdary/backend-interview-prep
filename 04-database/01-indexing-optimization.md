# Indexing & Query Optimization

> [!WARNING]
> Indexing is the single most tested database topic at senior backend interviews. "Add an index" is not an answer. Interviewers want to hear: which type, which columns, which order, and what the EXPLAIN plan looks like before and after.

---

## 1. Why Indexes Exist — The Cost of Ignorance

Without an index, every query that filters, sorts, or joins requires a **full sequential scan** — the database reads every row in the table. For a table with 50 million rows, that means 50 million comparisons per query.

| Access Pattern | Complexity | 10M rows at 1M rows/sec |
|---|---|---|
| Sequential scan (no index) | O(n) | ~10 seconds |
| B-Tree index lookup (point query) | O(log n) | ~23 microseconds |
| B-Tree index scan (range query) | O(log n + k) | microseconds + sequential leaf read |

The logarithm matters. A B-Tree index on a 10-million-row table has a height of roughly `log_100(10,000,000) ≈ 3.5`, meaning at most 4 page reads to locate any single row. A sequential scan reads all pages.

> [!NOTE]
> This is why an unindexed foreign key in a high-traffic system is a catastrophe waiting to happen. Every JOIN on that column triggers a full sequential scan of the child table.

---

## 2. B-Tree Index Internals 🌳

### B+ Tree Structure

PostgreSQL and MySQL default indexes use **B+ Trees** (a variant of B-Trees). The distinction matters:

- **B-Tree:** data stored in both internal nodes and leaf nodes
- **B+ Tree:** data stored ONLY in leaf nodes; internal nodes contain only routing keys; leaf nodes are linked as a doubly-linked list

```
                    [Root: 50 | 100]
                   /        |        \
          [20|35]        [65|80]      [110|130]
         /  |   \        /  |  \       /   |   \
    [leaf] [leaf] [leaf] ...        [leaf] [leaf] [leaf]
      ↔      ↔      ↔      ↔          ↔      ↔      ↔
      (leaf nodes linked left-to-right for range scans)
```

**Why leaf linkage matters for range scans:** Once you locate the start of a range (e.g., `WHERE age BETWEEN 25 AND 35`), you traverse the leaf linked list sequentially — no need to go back up to internal nodes. This makes range scans on B+ Tree indexes extremely efficient.

### Step-by-Step Index Lookup

Given index on `users(email)`, query: `SELECT * FROM users WHERE email = 'alice@example.com'`

1. Read root page from disk (or buffer cache)
2. Compare search key against routing keys in root → choose child pointer
3. Read intermediate node page
4. Compare against routing keys → choose child pointer
5. Read leaf node page
6. Find exact key → retrieve heap tuple pointer (page number + offset)
7. Follow pointer to heap (actual table storage) to read the full row

For a covering index (explained below), step 7 is skipped entirely.

### Index Selectivity

**Selectivity** = `distinct values / total rows`. Higher selectivity = better index candidate.

| Column | Distinct Values | Total Rows | Selectivity | Index Value |
|---|---|---|---|---|
| `user_id` (PK) | 1,000,000 | 1,000,000 | 1.0 | Excellent |
| `country_code` | 50 | 1,000,000 | 0.00005 | Poor |
| `email` | 999,800 | 1,000,000 | 0.9998 | Excellent |
| `status` (active/inactive) | 2 | 1,000,000 | 0.000002 | Useless alone |
| `created_at` | 500,000 | 1,000,000 | 0.5 | Good for ranges |

> [!TIP]
> A low-selectivity index (e.g., on a boolean column) is often worse than a sequential scan. The planner may still read most of the table, but now also reads the index pages. Use partial indexes for low-selectivity columns (see Section 3).

### Index Height and Performance Impact

For a B-Tree with branching factor `b` (number of keys per page, typically 100–400 for a B+ Tree):

- 1 level: up to `b` entries
- 2 levels: up to `b²` entries (~16,000)
- 3 levels: up to `b³` entries (~1.6M)
- 4 levels: up to `b⁴` entries (~160M)

Most production tables stay at height 3–4. This is why indexes remain effective at 100M+ rows — you're still doing 3–4 page reads. The critical concern is not height but **index bloat** (dead pages from UPDATEs and DELETEs), discussed in Section 8.

---

## 3. Types of Indexes

### B-Tree (Default)

Used for: equality (`=`), range (`<`, `>`, `BETWEEN`), `ORDER BY`, `IS NULL`, `IS NOT NULL`, `LIKE 'prefix%'`.

```sql
CREATE INDEX idx_orders_created ON orders(created_at);
CREATE INDEX idx_users_email ON users(email);
```

### Hash Index

Used for: equality only. Faster than B-Tree for pure point lookups, but:
- No range queries
- No ordering
- In PostgreSQL pre-10: not WAL-logged (unsafe for crash recovery) — now fixed

```sql
CREATE INDEX idx_sessions_token ON sessions USING HASH (session_token);
```

Use when you have pure equality lookups on a high-cardinality column and never need ranges or sorts.

### GiST (Generalized Search Tree)

Used for: geometric types, full-text search, custom data types. Enables indexing of containment, overlap, and proximity operators.

```sql
-- PostGIS geographic queries
CREATE INDEX idx_locations_geom ON locations USING GIST (geom);

-- Range type containment
CREATE INDEX idx_events_period ON events USING GIST (period);
```

### GIN (Generalized Inverted Index)

Used for: array containment, JSONB document search, full-text search. Stores a mapping from element values to row locations — optimal for "which rows contain this value?"

```sql
-- JSONB field search
CREATE INDEX idx_products_attrs ON products USING GIN (attributes);

-- Full-text search
CREATE INDEX idx_articles_tsv ON articles USING GIN (to_tsvector('english', body));
```

> [!NOTE]
> GIN indexes are larger and slower to update than GiST but faster for lookups. For read-heavy JSONB queries, GIN is the standard choice.

### BRIN (Block Range Index)

Used for: naturally ordered data (timestamps, auto-increment IDs) on very large tables. Stores min/max values per block range rather than per row — tiny size, fast for append-only data.

```sql
CREATE INDEX idx_events_ts ON events USING BRIN (created_at);
```

BRIN is appropriate when rows are inserted in approximately chronological order. Completely unsuitable for unordered data.

### Composite Index — Column Order is Everything

```sql
CREATE INDEX idx_orders_user_status_date ON orders(user_id, status, created_at);
```

**Leftmost prefix rule:** The above index can serve:
- `WHERE user_id = 5`
- `WHERE user_id = 5 AND status = 'pending'`
- `WHERE user_id = 5 AND status = 'pending' AND created_at > '2024-01-01'`
- `WHERE user_id = 5 AND created_at > '2024-01-01'` (uses user_id only, skips status)

It CANNOT efficiently serve:
- `WHERE status = 'pending'` (first column not constrained)
- `WHERE created_at > '2024-01-01'` (first column not constrained)
- `WHERE status = 'pending' AND created_at > '2024-01-01'` (first column not constrained)

**Column ordering heuristic:** Equality conditions first, then range conditions last. High-selectivity columns before low-selectivity columns.

### Covering Index (Index-Only Scan)

A covering index contains all columns needed by the query — no heap access required.

```sql
-- Query: SELECT status, created_at FROM orders WHERE user_id = 5
-- Without covering: index lookup → N heap fetches (one per row)
-- With covering: index contains all needed data → zero heap fetches

CREATE INDEX idx_orders_user_covering ON orders(user_id) INCLUDE (status, created_at);
-- PostgreSQL syntax: INCLUDE adds columns to leaf nodes without affecting tree structure
```

This is one of the highest-impact optimizations for read-heavy workloads.

### Partial Index

Index only a subset of rows matching a WHERE condition.

```sql
-- Only index active users (99% of queries target active users)
CREATE INDEX idx_users_email_active ON users(email) WHERE active = true;

-- Index only unprocessed orders
CREATE INDEX idx_orders_pending ON orders(created_at) WHERE status = 'pending';
```

Benefits: smaller index size, faster writes (fewer rows to index), better selectivity.

### Expression Index

Index the result of an expression rather than a raw column value.

```sql
-- Case-insensitive email lookup
CREATE INDEX idx_users_email_lower ON users(lower(email));

-- Query MUST match expression exactly to use this index:
SELECT * FROM users WHERE lower(email) = lower('Alice@Example.com');
```

### Full-Text Index

```sql
-- Create tsvector index for full-text search
CREATE INDEX idx_articles_fts ON articles USING GIN (
  to_tsvector('english', title || ' ' || body)
);

-- Query
SELECT * FROM articles
WHERE to_tsvector('english', title || ' ' || body) @@ plainto_tsquery('database performance');
```

---

## 4. Index Usage Rules — When the Planner Ignores Your Index

### LIKE Pattern Matching

```sql
-- Uses index (prefix match)
SELECT * FROM users WHERE email LIKE 'alice%';

-- Does NOT use index (leading wildcard — no prefix to seek to)
SELECT * FROM users WHERE email LIKE '%example.com';

-- Does NOT use index
SELECT * FROM users WHERE email LIKE '%alice%';
```

For suffix/contains matching, use a GIN index with `pg_trgm` extension.

### Function on Indexed Column Defeats the Index

```sql
-- BAD: function applied to column — index on created_at is NOT used
SELECT * FROM orders WHERE YEAR(created_at) = 2024;
SELECT * FROM orders WHERE DATE(created_at) = '2024-01-15';
SELECT * FROM orders WHERE EXTRACT(YEAR FROM created_at) = 2024;

-- GOOD: rewrite as range condition — index IS used
SELECT * FROM orders WHERE created_at >= '2024-01-01' AND created_at < '2025-01-01';
SELECT * FROM orders WHERE created_at >= '2024-01-15' AND created_at < '2024-01-16';
```

This is one of the most common mistakes in production code. ORM-generated queries are frequent offenders.

### NULL Handling

PostgreSQL B-Tree indexes DO index NULL values (unlike some databases). `IS NULL` and `IS NOT NULL` can use a B-Tree index.

```sql
-- PostgreSQL: this CAN use an index on nullable_col
SELECT * FROM orders WHERE nullable_col IS NULL;
```

However, `COUNT(*)` vs `COUNT(column)` have different NULL semantics — understand what you're counting.

### Implicit Type Casting Defeats Index

```sql
-- Column type is INTEGER, but comparing to VARCHAR
SELECT * FROM users WHERE user_id = '12345'; -- may not use index if types don't match

-- GOOD: match types explicitly
SELECT * FROM users WHERE user_id = 12345;
```

---

## 5. EXPLAIN and EXPLAIN ANALYZE — Reading the Execution Plan

`EXPLAIN` shows the planner's intended plan with estimated costs. `EXPLAIN ANALYZE` actually executes the query and shows real metrics.

```sql
EXPLAIN ANALYZE
SELECT o.id, o.total, u.email
FROM orders o
JOIN users u ON o.user_id = u.id
WHERE o.status = 'pending'
  AND o.created_at > '2024-01-01'
ORDER BY o.created_at DESC
LIMIT 100;
```

### Sample Output (annotated)

```
Limit  (cost=1823.45..1823.70 rows=100 width=48)
       (actual time=45.123..45.201 rows=100 loops=1)
  ->  Sort  (cost=1823.45..1826.95 rows=1400 width=48)
            (actual time=45.120..45.151 rows=100 loops=1)
        Sort Key: o.created_at DESC
        Sort Method: top-N heapsort  Memory: 36kB
        ->  Hash Join  (cost=420.00..1750.00 rows=1400 width=48)
                       (actual time=8.234..43.891 rows=1423 loops=1)
              Hash Cond: (o.user_id = u.id)
              ->  Index Scan using idx_orders_status_date on orders o
                          (cost=0.56..1200.00 rows=1400 width=32)
                          (actual time=0.021..35.123 rows=1423 loops=1)
                    Index Cond: ((status = 'pending') AND (created_at > '2024-01-01'))
              ->  Hash  (cost=210.00..210.00 rows=8000 width=24)
                        (actual time=7.891..7.891 rows=8000 loops=1)
                    Buckets: 8192  Batches: 1  Memory Usage: 512kB
                    ->  Seq Scan on users u
                              (cost=0.00..210.00 rows=8000 width=24)
                              (actual time=0.012..4.234 rows=8000 loops=1)
Planning Time: 1.234 ms
Execution Time: 45.456 ms
```

### Decoding Each Node

| Field | What It Means |
|---|---|
| `cost=X..Y` | Estimated: X = startup cost (before first row), Y = total cost (in planner units, not ms) |
| `actual time=X..Y` | Real milliseconds: X = time to first row, Y = total time |
| `rows=N` | Estimated vs actual row count — large divergence = stale statistics |
| `loops=N` | How many times this node executed (multiply actual time by loops for total) |
| `Seq Scan` | Full table scan — no usable index |
| `Index Scan` | Lookup via index then heap fetch for each row |
| `Index Only Scan` | Covering index — no heap fetch needed |
| `Bitmap Index Scan` | Batch index lookups → Bitmap Heap Scan for multi-block access |
| `Hash Join` | Build hash table from smaller relation, probe with larger |
| `Nested Loop` | For each outer row, scan inner — good for small outer sets |
| `Merge Join` | Both inputs sorted on join key — efficient for large sorted sets |

### Statistics Staleness

When `rows=1400` (estimated) vs `rows=142000` (actual), the planner chose a bad plan because it thought only 1400 rows would qualify. Fix: `ANALYZE orders;` to refresh statistics. Auto-analyze handles this normally, but after bulk loads, run it manually.

```sql
-- Check when table was last analyzed
SELECT relname, last_analyze, last_autoanalyze, n_live_tup, n_dead_tup
FROM pg_stat_user_tables
WHERE relname = 'orders';
```

---

## 6. Query Optimization Techniques

### Index Design for Common Patterns

```sql
-- Pattern: filter by user, sort by date, paginate
-- Query: SELECT * FROM orders WHERE user_id = ? ORDER BY created_at DESC LIMIT 20
-- Optimal index:
CREATE INDEX idx_orders_user_date ON orders(user_id, created_at DESC);

-- Pattern: dashboard — recent orders by status across all users
-- Query: SELECT * FROM orders WHERE status = 'pending' AND created_at > NOW() - INTERVAL '24 hours'
-- Optimal index:
CREATE INDEX idx_orders_status_recent ON orders(status, created_at)
  WHERE status IN ('pending', 'processing'); -- partial
```

### SELECT * is a Tax

```sql
-- BAD: reads all columns, may force heap fetch even with index
SELECT * FROM orders WHERE user_id = 5;

-- GOOD: only fetch needed columns, enables covering index usage
SELECT id, status, total FROM orders WHERE user_id = 5;
```

### LIMIT with ORDER BY

```sql
-- Without index on order column: sort ALL matching rows, then take 20
SELECT * FROM orders WHERE user_id = 5 ORDER BY created_at DESC LIMIT 20;

-- With index on (user_id, created_at DESC):
-- Navigate to user_id=5 in index, read leaf nodes in reverse order, stop after 20
-- Cost: O(log n + 20) instead of O(matching rows)
```

### IN vs EXISTS

```sql
-- IN: evaluates subquery once, creates a list, then performs equality checks
-- Slow when subquery returns large result set
SELECT * FROM orders WHERE user_id IN (SELECT id FROM users WHERE country = 'IN');

-- EXISTS: short-circuits on first match — better for existence checks
-- Often faster when outer table is small and inner table has an index
SELECT * FROM orders o
WHERE EXISTS (SELECT 1 FROM users u WHERE u.id = o.user_id AND u.country = 'IN');

-- Modern planners often optimize both the same way — always check EXPLAIN
```

### JOIN Optimization

```sql
-- Hash Join: planner builds hash on smaller table
-- Ensure smaller table is the one being hashed (planner usually figures this out)

-- Nested Loop: appropriate when outer result set is small and inner has good index
-- Force if needed (usually not required):
SET enable_hashjoin = off; -- diagnostic only, never in production

-- Key: ensure join columns are indexed on the "inner" side of nested loops
CREATE INDEX idx_order_items_order_id ON order_items(order_id); -- critical for joins
```

### Subquery vs JOIN

```sql
-- Correlated subquery: executes once per outer row — O(n*m)
SELECT o.id FROM orders o
WHERE (SELECT SUM(amount) FROM payments p WHERE p.order_id = o.id) > 1000;

-- JOIN equivalent: executes once
SELECT o.id FROM orders o
JOIN (SELECT order_id, SUM(amount) as total FROM payments GROUP BY order_id) p
  ON p.order_id = o.id
WHERE p.total > 1000;
```

---

## 7. Statistics and VACUUM

### pg_stats and ANALYZE

PostgreSQL's planner uses statistics stored in `pg_statistic` (queryable via `pg_stats`) to estimate row counts and choose join strategies.

```sql
-- View column statistics
SELECT tablename, attname, n_distinct, correlation, most_common_vals, histogram_bounds
FROM pg_stats
WHERE tablename = 'orders' AND attname = 'status';

-- n_distinct: estimated distinct values (-1 = unique)
-- correlation: 1.0 = perfectly ordered physically, 0 = random — affects index vs seq scan choice
-- most_common_vals: used for IN-list cardinality estimates
```

### Auto-Vacuum and Bloat

PostgreSQL uses MVCC — updated and deleted rows are not immediately removed. They become **dead tuples** that waste space and slow scans. VACUUM reclaims them.

```sql
-- Check dead tuples and bloat
SELECT relname, n_live_tup, n_dead_tup,
       round(n_dead_tup::numeric / nullif(n_live_tup + n_dead_tup, 0) * 100, 2) AS dead_pct,
       last_vacuum, last_autovacuum
FROM pg_stat_user_tables
WHERE n_dead_tup > 10000
ORDER BY n_dead_tup DESC;
```

### VACUUM vs VACUUM FULL

| Operation | What It Does | Table Lock | Space Returned to OS |
|---|---|---|---|
| `VACUUM` | Marks dead tuples as reusable | No table lock | No (reused internally) |
| `VACUUM ANALYZE` | VACUUM + refresh statistics | No table lock | No |
| `VACUUM FULL` | Rewrites entire table, compacts | Full table lock | Yes |
| `CLUSTER` | Rewrites table in index order | Full table lock | Yes |

> [!WARNING]
> `VACUUM FULL` takes an exclusive lock — your table is unavailable during execution. For large tables in production, use `pg_repack` extension instead, which rebuilds the table online.

---

## 8. Index Maintenance

### Index Bloat

B-Tree indexes suffer bloat from UPDATEs (old entries become dead) and DELETEs. Unlike heap bloat, index bloat is not reclaimed by regular VACUUM — only REINDEX or page-level cleanup during splits.

```sql
-- Estimate index bloat (uses pgstattuple extension)
CREATE EXTENSION pgstattuple;
SELECT * FROM pgstattuple('idx_orders_user_id');
-- free_percent > 30% suggests bloat worth addressing
```

### REINDEX vs DROP + CREATE

```sql
-- Blocking reindex (takes AccessExclusiveLock — table inaccessible)
REINDEX INDEX idx_orders_user_id;

-- Non-blocking (PostgreSQL 12+): builds new index without locking reads/writes
REINDEX INDEX CONCURRENTLY idx_orders_user_id;

-- Alternative: DROP + CREATE CONCURRENTLY
DROP INDEX idx_orders_user_id; -- takes brief lock only to remove catalog entry
CREATE INDEX CONCURRENTLY idx_orders_user_id ON orders(user_id);
```

### CREATE INDEX CONCURRENTLY

Standard `CREATE INDEX` locks the table against writes. `CONCURRENTLY` makes two passes — slower and uses more resources, but does not block production traffic.

```sql
CREATE INDEX CONCURRENTLY idx_orders_user_status ON orders(user_id, status);
-- Takes longer but safe for production
-- Cannot be run inside a transaction block
-- If it fails, leaves an INVALID index — must DROP and retry
```

```sql
-- Check for invalid indexes after failed concurrent builds
SELECT indexname, indisvalid
FROM pg_indexes
JOIN pg_class ON pg_class.relname = pg_indexes.indexname
JOIN pg_index ON pg_index.indexrelid = pg_class.oid
WHERE pg_indexes.tablename = 'orders' AND NOT pg_index.indisvalid;
```

---

## 9. Production War Story: 3-Second Query to 10ms

**Context:** An e-commerce platform's order history page was timing out. `GET /users/{id}/orders` was taking 3–4 seconds for users with large order histories.

**Step 1: Identify the slow query**

```sql
-- pg_stat_statements captures query performance history
SELECT query, calls, total_exec_time, mean_exec_time, rows
FROM pg_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 10;
```

Found: `SELECT * FROM orders WHERE user_id = $1 ORDER BY created_at DESC LIMIT 20` — mean 3,200ms, called 50,000 times.

**Step 2: EXPLAIN ANALYZE**

```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT * FROM orders WHERE user_id = 123 ORDER BY created_at DESC LIMIT 20;
```

Output showed: `Seq Scan on orders (cost=0.00..892341.00 rows=847 width=312) (actual time=3012.341..3198.234 rows=847 loops=1)` — full scan of 18M rows to find 847 rows belonging to user 123, then sort.

**Step 3: Root cause**

No index on `user_id`. The table had an index on `(created_at)` but not on the filter column.

**Step 4: Fix**

```sql
-- Index the filter + sort combination
CREATE INDEX CONCURRENTLY idx_orders_user_date ON orders(user_id, created_at DESC);
```

**Step 5: Verify**

```sql
EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 123 ORDER BY created_at DESC LIMIT 20;
-- Result: Index Scan Backward using idx_orders_user_date
-- actual time=0.023..0.187 rows=20 loops=1
-- Execution Time: 0.8 ms
```

3,200ms → 0.8ms. The index served both the filter and the sort — no sort step needed.

**Step 6: Address SELECT * (follow-up)**

The API only needed `id, status, total, created_at`. A covering index eliminated heap fetches:

```sql
CREATE INDEX CONCURRENTLY idx_orders_user_date_covering
  ON orders(user_id, created_at DESC)
  INCLUDE (id, status, total);
-- Index-only scan: 0.3ms
```

---

## 10. MySQL vs PostgreSQL Indexing Differences 🔍

| Dimension | MySQL (InnoDB) | PostgreSQL |
|---|---|---|
| Primary key index | Clustered — table data stored in PK index order | Unclustered — table is heap; PK is a secondary index |
| Secondary indexes | Leaf nodes contain PK value (not heap pointer) | Leaf nodes contain heap tuple pointer (ctid) |
| Index-only scan | Supported via covering index | Supported; needs visibility map check |
| NULL in index | NULL values indexed (B-Tree) | NULL values indexed (B-Tree) |
| Descending indexes | MySQL 8.0+ supports | PostgreSQL fully supports |
| Functional indexes | MySQL 8.0+ (generated columns) | Native expression indexes |
| Partial indexes | Not natively supported | Natively supported (WHERE clause) |
| Index types | B-Tree, Hash, Full-Text, Spatial | B-Tree, Hash, GiST, GIN, BRIN, SP-GiST |

### Clustered Index Implications (MySQL)

Because InnoDB stores data in PK order, selecting by PK is always a clustered index scan — extremely fast as rows are physically adjacent. Secondary indexes do two hops: secondary index → PK value → clustered index lookup.

```sql
-- MySQL: Secondary index lookup requires two B-Tree traversals
-- Index on email → finds user_id = 12345 → looks up user_id in clustered index

-- Implication: avoid secondary index lookups for large ranges in MySQL;
-- the double-hop cost accumulates
```

### PostgreSQL Heap + MVCC Visibility

PostgreSQL's heap storage means even an index-only scan must check the **visibility map** to confirm tuple visibility without accessing the heap. After VACUUM runs and marks pages as all-visible, index-only scans are truly heap-free.

```sql
-- Check visibility map coverage (higher = better index-only scan efficiency)
SELECT relname, heap_blks_read, heap_blks_hit, idx_blks_read,
       round(heap_blks_hit::numeric / nullif(heap_blks_read + heap_blks_hit, 0) * 100, 2) AS cache_hit_pct
FROM pg_statio_user_tables
WHERE relname = 'orders';
```

---

## 11. Interview Questions

<details>
<summary><strong>Q1: You have a composite index on (user_id, status, created_at). A colleague writes WHERE status = 'pending' AND created_at > '2024-01-01'. Will this use the index? Why not, and how would you fix it?</strong></summary>

**Answer:** No. The leftmost prefix rule requires the index to be accessed starting from the leftmost column. Since `user_id` is not in the WHERE clause, the database cannot seek to any meaningful starting position in the index — the entire index is sorted first by user_id, so skipping it means the index provides no ordering benefit.

**Fix options:**
1. Create a separate index: `CREATE INDEX ON orders(status, created_at)` — if these queries are common
2. Add `user_id` to the query if it's actually known (e.g., from session context)
3. Reorder the composite index: `(status, created_at, user_id)` — if most queries filter by status
4. Use a partial index: `CREATE INDEX ON orders(created_at) WHERE status = 'pending'` — if status is always 'pending' in this query pattern

</details>

<details>
<summary><strong>Q2: EXPLAIN ANALYZE shows estimated rows=100 but actual rows=85,000. What happened and what do you do?</strong></summary>

**Answer:** The planner's statistics are stale — the `pg_statistic` data does not reflect the current data distribution. This commonly happens after large bulk inserts, bulk deletes, or when a column's histogram needs more buckets for skewed data.

The planner chose a bad plan (e.g., nested loop instead of hash join) because it thought it was dealing with 100 rows.

**Immediate fix:** `ANALYZE tablename;` to refresh statistics.

**Root cause investigation:**
- Check `pg_stat_user_tables.last_autoanalyze` — if it hasn't run recently, autovacuum may be misconfigured
- Check `autovacuum_analyze_scale_factor` — default 0.2 means analyze triggers after 20% of rows change; for large tables, this threshold may be too high
- Consider lowering scale factor for high-churn tables:
  ```sql
  ALTER TABLE orders SET (autovacuum_analyze_scale_factor = 0.01);
  ```
- For extremely skewed distributions, increase `default_statistics_target`:
  ```sql
  ALTER TABLE orders ALTER COLUMN status SET STATISTICS 500; -- more histogram buckets
  ```

</details>

<details>
<summary><strong>Q3: A developer added an index on email but queries with WHERE LOWER(email) = LOWER($1) don't use it. Why, and how do you fix it without changing the application code?</strong></summary>

**Answer:** The index is on the raw `email` column. Applying `LOWER()` to the column at query time means the index key (stored as-is) doesn't match the expression being evaluated. The planner cannot use a value index for an expression it was not built on.

**Fix: Create an expression index**
```sql
CREATE INDEX idx_users_email_lower ON users(lower(email));
```

The query `WHERE lower(email) = lower($1)` will now use this index — PostgreSQL matches the expression in the WHERE clause to the expression in the index definition.

**Alternative:** Store emails in lowercase at write time and add a constraint — simpler at scale, avoids expression index overhead on writes.

</details>

<details>
<summary><strong>Q4: What is a covering index and when is it a high-impact optimization?</strong></summary>

**Answer:** A covering index contains all columns required by a query — the filter columns, the sort columns, and the projected columns. This enables an **index-only scan**: the query is answered entirely from the index without fetching the actual heap rows.

Impact is highest when:
- The table has wide rows (many columns, large text fields) — heap fetch cost is significant
- Query accesses a small subset of columns (SELECT id, status, total vs SELECT *)
- The table has high read volume relative to write volume (index maintenance overhead is justified)

```sql
-- Query: SELECT id, status, total FROM orders WHERE user_id = 5 ORDER BY created_at DESC
CREATE INDEX idx_orders_covering ON orders(user_id, created_at DESC) INCLUDE (id, status, total);
```

`INCLUDE` (PostgreSQL 11+) adds columns to leaf nodes only — they don't affect tree structure or sort order, which avoids bloating the index on columns not used for filtering/sorting.

</details>

<details>
<summary><strong>Q5: Explain the difference between Seq Scan, Index Scan, and Bitmap Index Scan. When does the planner choose each?</strong></summary>

**Answer:**

- **Seq Scan:** Reads the entire table sequentially. Preferred when fetching a large percentage of rows (typically >10–20%), when the table fits in shared_buffers, or when no usable index exists. Sequential I/O is faster than random I/O — for small tables, even a full scan is cheaper than index overhead.

- **Index Scan:** Follows the B-Tree to find matching rows, then fetches each row from the heap immediately. This is random I/O for each row. Efficient for high-selectivity queries returning few rows (point lookups, small ranges). Performance degrades as row count grows due to random I/O amplification.

- **Bitmap Index Scan:** A middle ground. The index is scanned to build a bitmap of matching heap block numbers. The bitmap is then used to fetch heap pages in physical order — converting random I/O to near-sequential I/O. Used when a query returns moderate numbers of rows spread across many heap pages. Also used to combine multiple indexes with bitmap AND/OR.

```
Index Scan:     low row count, high selectivity
Bitmap Scan:    moderate row count, scattered heap
Seq Scan:       high row count, low selectivity, or small table
```

</details>

<details>
<summary><strong>Q6: How would you safely add an index to a table that has 200M rows in production with zero downtime?</strong></summary>

**Answer:**

```sql
CREATE INDEX CONCURRENTLY idx_orders_user_id ON orders(user_id);
```

`CONCURRENTLY` makes the build non-blocking:
1. First pass: scans the table, builds the index
2. Waits for all transactions that started before the scan to complete
3. Second pass: catches up on changes made during first pass
4. Index is marked valid and active

**Caveats to mention:**
- Takes 2–3x longer than a regular `CREATE INDEX`
- Cannot be run inside a transaction block (`BEGIN`/`COMMIT`)
- If it fails (e.g., unique violation), it leaves an `INVALID` index — must `DROP INDEX CONCURRENTLY` and retry
- Monitoring: check `pg_stat_progress_create_index` (PostgreSQL 12+) for progress

</details>

<details>
<summary><strong>Q7: Your ORDER BY query is fast with LIMIT 20 but extremely slow when paginating to page 500 (OFFSET 9980). What is this problem and how do you solve it?</strong></summary>

**Answer:** This is the **deep pagination problem**. `OFFSET 9980 LIMIT 20` still requires the database to read and discard 9,980 rows before returning the 20 you want. The index is used, but 9,980 index leaf node reads + 9,980 heap fetches happen before returning results.

**Solution: Keyset pagination (cursor-based)**

```sql
-- Instead of: OFFSET 9980
-- Store the last seen values from previous page:
SELECT id, created_at, total FROM orders
WHERE user_id = 5
  AND (created_at, id) < ('2024-03-15 10:23:45', 99234)  -- cursor from last row of previous page
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

With an index on `(user_id, created_at DESC, id DESC)`, this seeks directly to the cursor position — O(log n) regardless of page number.

Tradeoff: cannot jump to arbitrary pages — only next/previous. This is acceptable for infinite scroll UIs and most API use cases.

</details>

<details>
<summary><strong>Q8: How does PostgreSQL's planner decide between a sequential scan and an index scan? What parameters control this?</strong></summary>

**Answer:** The planner uses a cost-based model. It estimates:
- **Seq scan cost:** `seq_page_cost * pages + cpu_tuple_cost * rows`
- **Index scan cost:** `random_page_cost * index_pages + cpu_index_tuple_cost * index_rows + random_page_cost * heap_pages_fetched`

The key parameter is `random_page_cost` (default: 4.0) vs `seq_page_cost` (default: 1.0). This 4x ratio reflects that random disk I/O is 4x more expensive than sequential — a reasonable assumption for spinning disks.

For SSDs, random I/O is much closer to sequential I/O. Setting `random_page_cost = 1.1` (or even 1.0) for SSD-backed storage dramatically changes index vs seq scan preferences — the planner will prefer indexes more aggressively.

```sql
-- For SSD storage (set per tablespace or globally)
ALTER SYSTEM SET random_page_cost = 1.1;
SELECT pg_reload_conf();

-- Or per session for testing
SET random_page_cost = 1.1;
```

This is a production tuning parameter that many teams miss after migrating from HDD to SSD infrastructure.

</details>

---

## 12. Revision Cheatsheet

```
B+ TREE STRUCTURE
├── Internal nodes: routing keys only
├── Leaf nodes: keys + heap pointers + linked list for range scans
├── Height: log_b(n) ≈ 3-4 for 100M rows
└── Lookup: O(log n), Range: O(log n + k)

INDEX TYPES (PostgreSQL)
├── B-Tree: default, equality + range + ORDER BY
├── Hash: equality only, faster point lookups
├── GIN: array containment, JSONB, full-text (inverted)
├── GiST: geometry, overlaps, custom types
└── BRIN: min/max per block range, huge tables, append-only

COMPOSITE INDEX RULES
├── Leftmost prefix: (a,b,c) serves queries on a, a+b, a+b+c
├── Equality columns first, range columns last
├── High selectivity columns first
└── Skip column = index useless from that point

INDEX KILLERS
├── Function on column: YEAR(col), LOWER(col) — use expression index
├── Leading wildcard: LIKE '%suffix' — use pg_trgm
├── Type mismatch: col = '123' when col is INTEGER
└── Low selectivity: boolean column without partial index

EXPLAIN KEY NODES
├── Seq Scan: no index or large fraction of table
├── Index Scan: high selectivity, few rows, random I/O
├── Bitmap Scan: moderate rows, converts random→sequential
└── Index Only Scan: covering index, no heap access

PRODUCTION CHECKLIST
├── Analyze after bulk loads: ANALYZE tablename;
├── Create indexes online: CREATE INDEX CONCURRENTLY
├── Check for bloat: pgstattuple extension
├── Monitor: pg_stat_user_indexes, pg_stat_statements
├── SSD tuning: SET random_page_cost = 1.1
└── Deep pagination: keyset (cursor) not OFFSET
```

**Battle-tested interview insight:** When asked about indexing, always structure your answer as: (1) understand the query pattern, (2) design the index with column order justification, (3) verify with EXPLAIN ANALYZE, (4) consider write overhead tradeoff. Candidates who jump straight to "create index on X" without this reasoning do not pass senior rounds.

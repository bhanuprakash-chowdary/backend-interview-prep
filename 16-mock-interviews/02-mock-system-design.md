# Mock System Design Interview

> [!NOTE]
> **For the interviewer:** Ask the problem statement. Let the candidate drive. Use follow-up prompts to push into deep-dive areas. Score using the rubric at the bottom.
>
> **For the candidate (solo practice):** Read the prompt. Close the rest of this file. Design on paper for 40 minutes. Then compare with the model answer.

**Total time:** 45 minutes per problem | **Use 1 problem per session**

---

## PROBLEM 1: Payment Processing System

> [!TIP]
> **This is your home territory.** Razorpay experience means you can go deeper than any other candidate on idempotency, reconciliation, and failure handling. Use it to dominate.

---

### Interviewer Prompt

> "Design a payment processing system like Razorpay that handles 1 million transactions per day. Focus on reliability and correctness — a payment must never be charged twice, and a payment must never be lost."

---

### Phase 1: Requirements Gathering (0-5 minutes)

**Questions you MUST ask:**

| Your Question | Expected Answer (for practice) |
|--------------|-------------------------------|
| "What operations are in scope?" | Initiate payment, process payment, check status, refunds |
| "What payment methods?" | Cards (domestic + international), UPI, netbanking |
| "Strong consistency or eventual?" | Payments: strong. Reporting: eventual is fine |
| "What's the SLA for payment confirmation?" | <3 seconds for user response; settlement within T+1 |
| "What's the failure budget / availability target?" | 99.99% (52 minutes downtime/year) |
| "Any geographic requirements?" | India-primary; global card support via gateway |
| "What's out of scope?" | Merchant onboarding, dispute management, compliance (for this session) |

**Non-functional requirements to state explicitly:**
- 1M transactions/day → ~12 TPS average, ~120 TPS peak (10x spike assumption)
- Each transaction: atomic, idempotent, auditable
- Zero double-charges — correctness > availability
- Full audit trail for 7 years (regulatory)

---

### Phase 2: Capacity Estimation (5-8 minutes)

**Show your work:**

```
Traffic:
  1M transactions/day ÷ 86,400 sec = ~12 TPS average
  Peak (10x): ~120 TPS
  Read:Write ratio (status checks + reporting): ~5:1 → ~600 read RPS peak

Storage:
  Transaction record: ~2 KB
  Daily: 1M × 2 KB = 2 GB/day
  5-year retention: 2 GB × 365 × 5 = ~3.6 TB
  With 3× replication: ~11 TB

Bandwidth:
  Peak write: 120 TPS × 2 KB = 240 KB/s (trivial)
  API payload (request/response): ~1 KB avg
  Peak ingress: 120 RPS × 1 KB = 120 KB/s

Database connections:
  120 peak TPS × avg 200ms per TX = 24 concurrent connections minimum
  With safety buffer: 50 connection pool size adequate
```

---

### Phase 3: High-Level Design (8-18 minutes)

**ASCII Architecture Diagram:**

```
                         ┌─────────────────────────────────────────────┐
                         │              CLIENT / MERCHANT APP           │
                         └──────────────────────┬──────────────────────┘
                                                 │ HTTPS
                         ┌──────────────────────▼──────────────────────┐
                         │           API GATEWAY (Kong / AWS ALB)       │
                         │    Rate limiting │ Auth │ SSL termination     │
                         └──────────────────────┬──────────────────────┘
                                                 │
                  ┌──────────────────────────────┼──────────────────────┐
                  │                              │                       │
     ┌────────────▼──────────┐    ┌─────────────▼───────────┐  ┌───────▼───────────┐
     │   Payment Service     │    │    Order Service         │  │  Refund Service   │
     │  (Core: initiate,     │    │  (Create, track orders)  │  │  (Reverse charges)│
     │   process, capture)   │    │                          │  │                   │
     └────────────┬──────────┘    └─────────────────────────┘  └───────────────────┘
                  │
     ┌────────────▼──────────────────────────────────────────────────────┐
     │                     PAYMENT PROCESSING LAYER                       │
     │                                                                     │
     │  ┌─────────────────┐    ┌─────────────────┐    ┌───────────────┐  │
     │  │ Idempotency     │    │  Payment State   │    │  Ledger       │  │
     │  │ Store (Redis)   │    │  Machine         │    │  Service      │  │
     │  └─────────────────┘    └─────────────────┘    └───────────────┘  │
     └────────────────────────────────┬──────────────────────────────────┘
                                      │
     ┌────────────────────────────────▼──────────────────────────────────┐
     │                         DATA LAYER                                 │
     │                                                                     │
     │  ┌───────────────────┐    ┌─────────────────┐    ┌─────────────┐  │
     │  │ PostgreSQL        │    │ Redis (Cache +   │    │ Kafka       │  │
     │  │ Primary DB        │    │ Idempotency)     │    │ (Audit log, │  │
     │  │ (Transactions,    │    │                  │    │ Settlements)│  │
     │  │ Accounts)         │    └─────────────────┘    └─────────────┘  │
     │  └───────────────────┘                                             │
     └───────────────────────────────────────────────────────────────────┘
                                      │
     ┌────────────────────────────────▼──────────────────────────────────┐
     │                    EXTERNAL PAYMENT GATEWAYS                       │
     │         Visa/MC Network │ UPI (NPCI) │ Netbanking                  │
     └────────────────────────────────────────────────────────────────────┘
```

**Key API Contracts:**

```
POST /v1/payments
{
  "merchant_id": "mer_123",
  "amount": 50000,           // in paise (₹500.00)
  "currency": "INR",
  "idempotency_key": "order_abc_attempt_1",
  "method": "card",
  "card_token": "tok_xyz"
}

Response:
{
  "payment_id": "pay_abc123",
  "status": "created",        // created → processing → authorized → captured / failed
  "razorpay_order_id": "ord_xyz"
}

GET /v1/payments/{payment_id}   // Polling for status
```

---

### Phase 4: Deep Dive 1 — Idempotency (18-25 minutes)

**Interviewer prompt:** *"How do you ensure a payment is never processed twice?"*

**The answer they're looking for:**

> "Idempotency is the most critical correctness guarantee. Every payment request carries a client-generated idempotency key. Our flow:
>
> 1. Client sends `idempotency_key` with every payment request
> 2. Payment Service checks Redis: `GET idempotency:{key}`
>    - If exists → return cached response (same HTTP status + body as original)
>    - If not exists → acquire distributed lock: `SET idempotency:{key} PROCESSING NX EX 30`
> 3. Process payment
> 4. On success or failure: store result in Redis with TTL (24-48 hours): `SET idempotency:{key} {response_json} EX 172800`
> 5. Return result
>
> The Redis `SET NX` (set if not exists) is atomic — it prevents two concurrent requests with the same key from both proceeding. The 30-second lock TTL handles crashes during processing.
>
> The key generation contract: clients must generate stable, unique keys per logical payment attempt. Common pattern: `{merchant_id}:{order_id}:{attempt_number}`.

**Common mistakes to avoid mentioning:**
- Using database as idempotency store (too slow; 5ms vs 0.1ms for Redis)
- Not handling the race condition where two requests arrive simultaneously (why SET NX matters)
- Setting TTL too short (client retries after 24 hours → key expired → processes again)
- Not returning same HTTP response code + body (some clients inspect status code)

---

### Phase 4: Deep Dive 2 — Failure Handling (25-33 minutes)

**Interviewer prompt:** *"What happens if the network call to the bank gateway times out? How do you know if the money was deducted or not?"*

**The answer they're looking for:**

> "This is the core problem in payments — the '2-generals problem.' We have three scenarios:
>
> 1. Request never reached bank → Payment failed, not charged
> 2. Bank processed it but response lost → Payment succeeded, we don't know
> 3. Bank is processing, will respond later → Pending state
>
> Our approach: **Async status reconciliation**
>
> On timeout, we do NOT mark the payment as failed. We mark it as `PENDING` and:
> 1. Queue a reconciliation job on Kafka: `payment.pending.reconciliation` topic
> 2. A reconciliation worker polls the gateway with the `gateway_txn_ref` we got before the timeout
> 3. If gateway confirms success → transition to `CAPTURED`, trigger settlement
> 4. If gateway confirms failure → transition to `FAILED`, release hold
> 5. If gateway still pending after N retries (say 3 minutes) → mark `TIMED_OUT`, trigger manual review
>
> **State machine for payments:**
> ```
> CREATED → PROCESSING → AUTHORIZED → CAPTURED
>                      ↘ FAILED
>                      ↘ PENDING_RECONCILIATION → (CAPTURED or FAILED)
> ```
>
> The idempotency key also protects here — even if we retry the gateway call during reconciliation, the bank's idempotency (gateway_txn_ref as their idempotency key) prevents double charge.

---

### Phase 4: Deep Dive 3 — Reconciliation (33-40 minutes)

**Interviewer prompt:** *"How do you reconcile your records with the bank's at end of day?"*

**The answer:**

> "Banks send a settlement file (MIS file) at end of day — typically a CSV with every transaction they processed. Our reconciliation job:
>
> 1. Download settlement file from SFTP/S3 at ~11 PM
> 2. Parse and load into staging table
> 3. JOIN our `payments` table with bank's file on `gateway_txn_ref`
> 4. Categorize mismatches:
>    - **In bank, not in us:** Captured without our knowledge → credit account, alert
>    - **In us as captured, not in bank:** We think it succeeded, bank doesn't → investigate, possibly reverse
>    - **Amount mismatch:** Currency conversion error or partial capture → alert
>    - **Matched:** No action
>
> 5. Generate reconciliation report, send to finance team
> 6. Trigger auto-resolution for known patterns (e.g., webhook delivery failures) and manual queue for anomalies
>
> This is the Outbox pattern applied to settlements: every state change in our system writes to a payments event log, so we always have a full audit trail to compare against."

---

### Phase 5: Trade-offs Discussion (40-45 minutes)

**Mention these proactively:**

| Decision | Chosen | Alternative | Why |
|----------|--------|-------------|-----|
| DB: PostgreSQL | Strong ACID, row locks for balance updates | Cassandra | Payments need strong consistency; eventual consistency is dangerous |
| Idempotency: Redis | <1ms lookup, TTL support | DB unique constraint | DB too slow for high-frequency check on every request |
| State machine | Explicit states with transitions | Event sourcing | Event sourcing better for audit but higher query complexity for current state |
| Settlement: Kafka | Durable, replayable, decoupled | Direct DB writes | Kafka allows settlement to be replayed if downstream fails |

---

### 25 LPA Answer vs 30 LPA Answer

| Dimension | 25 LPA Answer | 30 LPA Answer |
|-----------|--------------|---------------|
| Idempotency | "Use idempotency keys, store in DB" | Redis SET NX for atomic lock, TTL for expiry, same response contract |
| Failure handling | "Mark as failed, let user retry" | PENDING state, async reconciliation, gateway polling with backoff |
| Consistency | "Use transactions" | Specific isolation level (Serializable for balance updates), optimistic locking |
| Scalability | "Add more servers" | Partition by merchant_id, read replicas for reporting, connection pooling numbers |
| Reconciliation | "Compare our records with bank records" | Specific: staging table, join on gateway_txn_ref, 4 mismatch categories, auto-resolution |
| Observability | Not mentioned | "Alert on payment success rate < 98%, reconciliation mismatch > 0.01%" |

---

## PROBLEM 2: Real-Time Gaming Leaderboard

---

### Interviewer Prompt

> "Design a real-time gaming leaderboard that shows the top 100 players globally and a player's rank, updating instantly for 10 million concurrent users."

---

### Phase 1: Requirements Gathering

**Questions to ask:**

| Question | Answer |
|----------|--------|
| "What updates the score?" | Game events: kill, level-up, quest completion |
| "How frequent are score updates?" | ~5 updates/sec per active player (variable) |
| "What views are needed?" | Global top 100, player's rank + score, player's nearby ranks (±5) |
| "How real-time is 'real-time'?" | Within 1-2 seconds |
| "Time window?" | All-time? Weekly? Daily? | All three (but design for all-time first) |
| "Mobile or web?" | Both — mobile dominant |

---

### Phase 2: Capacity Estimation

```
Concurrent users: 10M
Score updates per active user: 5/sec (assume 20% active at peak)
Peak score updates: 10M × 0.2 × 5 = 10M writes/sec   ← This is extreme

Let's revisit: concurrent ≠ active. 10M concurrent means:
  - 20% actively playing: 2M players
  - 5 updates/sec: 10M updates/sec total
  - That's 10,000 RPS per shard if sharded into 1,000 partitions

Leaderboard reads:
  - 10M users × 1 read/5sec (polling) = 2M reads/sec
  - With SSE/WebSocket push: only top 100 needs re-sent on change
  - Push on score change: 10M updates/sec → 10M push notifications/sec (impractical)
  - Solution: batch updates, push every 1 second with current snapshot
```

---

### Phase 3: High-Level Design

```
                     ┌──────────────────────────────────┐
                     │     Game Server (Score Events)    │
                     └──────────────┬───────────────────┘
                                    │ score_update events
                                    ▼
                     ┌──────────────────────────────────┐
                     │         Kafka                     │
                     │   Topic: player.score.events       │
                     │   Partitions: 100 (by player_id)  │
                     └──────────────┬───────────────────┘
                                    │
                     ┌──────────────▼───────────────────┐
                     │      Score Update Service          │
                     │   (Kafka consumer, 100 replicas)   │
                     │   Updates Redis ZADD               │
                     └──────────────┬───────────────────┘
                                    │
           ┌────────────────────────▼────────────────────────┐
           │               Redis Cluster                       │
           │   ZADD leaderboard:global <score> <player_id>    │
           │   ZADD leaderboard:weekly:<week> <score> <pid>   │
           └────────────────────────┬────────────────────────┘
                                    │
              ┌─────────────────────┼────────────────────────┐
              │                     │                         │
 ┌────────────▼──────┐  ┌──────────▼─────────┐  ┌──────────▼──────────┐
 │ Leaderboard API   │  │ Push Service (SSE)  │  │ PostgreSQL (archive) │
 │ GET /top100       │  │ Pushes top100 every │  │ Historical scores,  │
 │ GET /rank/{pid}   │  │ 1 second to clients │  │ Player profiles      │
 └───────────────────┘  └────────────────────┘  └─────────────────────┘
```

---

### Phase 4: Redis Sorted Set Deep Dive

**Interviewer prompt:** *"How exactly does Redis store and query this leaderboard?"*

**Answer:**

> "Redis Sorted Set (ZSET) is the perfect data structure here. Each member has a score, and Redis maintains members in sorted order by score. The key operations:

```
ZADD leaderboard:global 9500 "player:123"    // O(log N) — update score
ZADD leaderboard:global XX 9500 "player:123" // XX flag: only update if exists

ZREVRANK leaderboard:global "player:123"     // O(log N) — get player's rank (0-indexed)
ZSCORE leaderboard:global "player:123"       // O(1) — get player's score

ZREVRANGE leaderboard:global 0 99 WITHSCORES // O(log N + 100) — top 100

// Player's nearby ranks (rank ±5):
rank = ZREVRANK leaderboard:global "player:123"
ZREVRANGE leaderboard:global (rank-5) (rank+5) WITHSCORES
```

> "Internally, Redis uses a skip list for the sorted order — O(log N) for all operations — and a hash table for O(1) member-to-score lookup. For 10M players, each entry is ~50 bytes, so the global leaderboard fits in ~500 MB RAM — well within Redis capacity."

**Sharding consideration:**
> "At 10M writes/sec, a single Redis node can't handle it. We shard by game_id (top-level leaderboards) or by score range. For global leaderboard at extreme scale, we use a hierarchical approach: shard scores into buckets (top-1M, 1M-5M, 5M+), maintain per-shard top-100, merge for global top-100."

---

### Phase 4: Real-Time Update Propagation

**Interviewer prompt:** *"How do 10M users see the leaderboard update in 1 second?"*

**Answer:**

> "10M users cannot all receive individual push notifications — that's infeasible. We use a tiered approach:
>
> **Tier 1: Top 100 viewers** — users actively watching the leaderboard get SSE (Server-Sent Events) connection. A Leaderboard Push Service polls Redis every 500ms for top-100 changes, diffs against previous state, and pushes only changes (delta updates) to SSE subscribers.
>
> **Tier 2: Player's own rank** — SSE push when the player's rank changes by ±N positions (configurable threshold). Don't push every micro-change.
>
> **Tier 3: Background users** — HTTP polling every 30 seconds. Cached response (CDN or Redis) — most users see the same top-100 snapshot.
>
> WebSocket vs SSE: SSE is simpler for server-to-client push (no bidirectional needed), works over HTTP/2, auto-reconnects. Use WebSocket only if bidirectional communication needed (chat, multi-player actions)."

---

### Strong vs Weak Answer Comparison

| Area | Weak Answer | Strong Answer |
|------|------------|---------------|
| Data structure | "Use a database table, sort by score" | Redis ZADD + ZREVRANGE; explain skip list internals |
| Scale for 10M writes | "Scale horizontally" | Kafka buffer, 100 consumer partitions, Redis pipeline batching |
| Real-time delivery | "WebSocket to everyone" | Tiered: SSE for active viewers, polling for rest; delta updates |
| Rank query | "SELECT rank FROM ... ORDER BY score" | ZREVRANK O(log N), no full scan |
| Multiple time windows | Not addressed | Separate ZADD keys per window; TTL on daily/weekly sets |
| Persistence | "Store in Redis" | Redis for real-time; Postgres for history, audit, profiles |

---

## SCORING RUBRIC — System Design

| Dimension | Weight | What to Evaluate | Excellent | Good | Pass | Fail |
|-----------|--------|-----------------|-----------|------|------|------|
| **Requirements Clarity** | 10% | Did they ask right questions? | 5+ focused questions, explicit non-functional reqs | 3-4 questions | 2 basic questions | Jumped straight to design |
| **Capacity Estimation** | 10% | Quantified numbers? | All numbers with working shown | Key numbers stated | Rough estimates | Skipped entirely |
| **Design Soundness** | 30% | Does the architecture work? | All components justified, data flow clear, no SPOFs | Minor gaps, mostly sound | Fundamentally works with issues | Missing critical components |
| **Deep Dive Quality** | 30% | Goes beyond surface? | Mechanism-level answers with trade-offs | Good explanations, some gaps | Surface level | Cannot go deeper when asked |
| **Trade-offs Discussion** | 20% | Justifies choices? | Proactively mentions alternatives + why chosen | Responds to prompts well | Minimal trade-off awareness | Defends one choice without considering alternatives |

### Score Interpretation

| Total | Assessment |
|-------|-----------|
| **90-100%** | Strong hire — demonstrates senior+ thinking |
| **75-89%** | Hire — solid design, addressable gaps |
| **60-74%** | Borderline — deep dive with 1-2 more rounds |
| **< 60%** | No hire — structural gaps in design thinking |

---

### Interviewer Follow-Up Prompts (use these to push depth)

**For Problem 1 (Payments):**
- "What if the idempotency key Redis entry expires before the client retries?"
- "How would you handle partial captures?"
- "What if your DB primary fails mid-transaction?"
- "How do you handle currency conversion?"

**For Problem 2 (Leaderboard):**
- "What if a player's score needs to be corrected after a cheat detection?"
- "How do you handle time zones for 'daily' leaderboards?"
- "What happens to the leaderboard during a Redis failover?"
- "How would you add friends leaderboard (top 100 among friends only)?"

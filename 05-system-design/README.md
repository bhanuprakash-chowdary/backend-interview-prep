# System Design: The Interview Differentiator

> [!WARNING]
> System design is where 25–30 LPA offers are won or lost. Coding rounds filter; design rounds **select**. A developer who codes well but designs poorly gets capped at 15–18 LPA. A developer who demonstrates production-grade design thinking unlocks senior+ compensation.

---

## Why System Design Separates 15 LPA from 30 LPA Engineers

At 15 LPA, interviewers test whether you **can code**. At 30 LPA, they test whether you can be trusted to make architectural decisions that affect millions of users and millions of rupees in infrastructure cost.

The difference is not knowledge — it is **structured thinking under pressure**:

| What 15 LPA engineers say | What 30 LPA engineers say |
|---|---|
| "I'd use a database to store it" | "Given 1M writes/day, I'd use Cassandra with partition key on user_id for write scalability" |
| "Add Redis for caching" | "Cache-aside with 5-minute TTL, 20% hot-key cache, LRU eviction — Redis can absorb 80% of reads" |
| "Make it scalable" | "Horizontal scale stateless services behind an ALB; shard the DB by user_id with consistent hashing" |
| "Handle failures with retry" | "Exponential backoff with jitter, circuit breaker at 50% failure rate over 10s window, fallback to degraded mode" |
| "Kafka for async" | "Kafka partitioned by order_id for ordering guarantees; consumer group per service; DLQ for poison pills" |

Interviewers at Razorpay, Swiggy, PhonePe, Flipkart, and FAANG affiliates are not checking if you know buzzwords. They are checking if you have **internalized the tradeoffs** that come from building real systems.

---

## The Repository Map

```
05-system-design/
├── README.md                    ← You are here
├── 00-design-fundamentals.md    ← The universal framework (read this FIRST)
├── 01-url-shortener.md          ← Classic warmup design
├── 02-payment-system.md         ← Your strongest card (Razorpay experience)
├── 03-notification-system.md    ← Kafka + multi-channel + scale
├── 04-ride-booking.md           ← Geospatial + real-time + matching
├── 05-rate-limiter.md           ← Fundamental component, always asked
└── 06-chat-system-websocket.md  ← Directly leverages your WebSocket experience
```

---

## The Universal Design Framework

Before studying any specific design, internalize this structure. Every answer you give must follow it:

```
┌─────────────────────────────────────────────────────────┐
│             45-MINUTE INTERVIEW STRUCTURE                │
├──────────┬──────────────────────────────────────────────┤
│  0–5 min │ Requirements clarification                   │
│  5–10    │ Capacity estimation (show math)              │
│ 10–20    │ High-level design (boxes + arrows)           │
│ 20–35    │ Deep dive into 2–3 components                │
│ 35–45    │ Tradeoffs, bottlenecks, improvements         │
└──────────┴──────────────────────────────────────────────┘
```

**Never start drawing boxes without 5 minutes of requirements.** Interviewers deliberately leave requirements ambiguous to see if you ask.

---

## Topics Covered

| # | Design | Core Concepts Tested | Difficulty |
|---|--------|---------------------|------------|
| 00 | Design Fundamentals | Framework, estimation, tradeoffs | Foundation |
| 01 | URL Shortener | Hashing, caching, redirection, Base62 | Medium |
| 02 | Payment System | ACID, idempotency, state machines, webhooks | Hard |
| 03 | Notification System | Kafka, fan-out, scheduling, multi-channel | Medium-Hard |
| 04 | Ride Booking | Geospatial indexing, matching, real-time tracking | Hard |
| 05 | Rate Limiter | Algorithms, Redis, distributed counters | Medium |
| 06 | Chat / WebSocket | WebSocket protocol, Cassandra, presence, fan-out | Hard |

---

## What Companies Actually Test at 25–30 LPA

Companies at this tier run 3–5 system design rounds. Each round probes different skills:

**Round 1: Component Design** — Design a single service (rate limiter, URL shortener, cache)
- Tests: algorithm choice, data structure selection, API design

**Round 2: Full System Design** — Design an end-to-end product feature
- Tests: component integration, failure modes, consistency guarantees

**Round 3: Deep Dive** — They pick one component from your design and drill 30 minutes
- Tests: whether you actually understand what you drew

**Round 4: Scalability** — "Your design handles 10K RPS. Now handle 10M RPS"
- Tests: bottleneck identification, horizontal scaling, sharding strategies

**Round 5: Production Incident** — "Your payment service is processing orders twice. Debug"
- Tests: operational thinking, observability, idempotency knowledge

---

## Confidence Milestones

Complete these in order:

- [ ] Read `00-design-fundamentals.md` fully — internalize the framework
- [ ] Practice URL shortener whiteboard (30 min, no notes)
- [ ] Practice payment system with focus on idempotency
- [ ] Practice notification system with Kafka diagram
- [ ] Practice ride booking with geospatial section
- [ ] Practice rate limiter — code the Redis Lua script from memory
- [ ] Practice chat system — draw WebSocket flow from memory
- [ ] Mock interview: pick any topic, present to a wall for 45 minutes
- [ ] Mock interview: explain tradeoffs for 3 systems without notes

> [!TIP]
> The goal is not memorization. It is the ability to **derive** correct architecture from first principles in real time. Study the tradeoffs, not the diagrams.

---

## Critical Mindset Shifts

**1. Think in constraints, not solutions**
Bad: "I'll use Kafka"
Good: "We have 100M events/day with 10 downstream consumers needing independent processing. Kafka's consumer groups solve this without coupling producers to consumers."

**2. Numbers anchor your credibility**
Interviewers trust engineers who estimate. "About 1TB/year storage" shows you did the math. "It'll be a lot" shows you didn't.

**3. Mention what you're NOT solving**
"I'm not solving multi-region failover today — that would require Dynamo-style eventual consistency which changes the data model. Flagging it as a future concern."
This shows maturity, not weakness.

**4. Own your tradeoffs**
Every architectural decision has a cost. Name it. "Using Redis for sessions adds operational complexity — we now have a third stateful service to manage. The tradeoff is worth it because stateless app servers can scale independently."

---

*Start with `00-design-fundamentals.md`. Every design in this module builds on that framework.*

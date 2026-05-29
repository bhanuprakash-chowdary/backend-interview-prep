# Backend Engineering Interview Vault

> **The difference between 15 LPA and 30 LPA is not talent. It's preparation depth.**

A production-grade, zero-fluff interview preparation system for senior Java backend engineers targeting 25-30 LPA at product-based companies in India.

---

## Who Is This For

This repository is for you if:

- You have **3-6 years of Java backend experience** and are tired of reading the same shallow tutorials
- You want to **interview at Razorpay, PhonePe, CRED, Swiggy, Groww, Zepto, Meesho, Flipkart, Atlassian**
- You understand Spring Boot and databases but struggle to articulate the **why** under pressure
- You have a full-time job and need a **structured, time-boxed system** — not a reading list
- You want to go **deep on backend internals**, not just memorize SOLID principles

This is **not** for beginners. There are no "what is an API" explanations here.

---

## Stack Covered

| Layer | Technologies |
|---|---|
| **Language** | Java 8, 11, 17 — internals, streams, concurrency |
| **Framework** | Spring Boot, Spring Security, Spring AOP, Spring Data JPA |
| **Database** | PostgreSQL, MySQL — indexing, locks, isolation, partitioning |
| **ORM** | Hibernate, JPA — N+1, batch fetch, connection pooling |
| **Messaging** | Apache Kafka — producers, consumers, partitions, offsets, idempotency |
| **Cache** | Redis — data structures, eviction, distributed locks, pub/sub |
| **Cloud** | AWS EC2, S3, ECS, RDS, ElastiCache, SQS, API Gateway |
| **Infrastructure** | Docker, Docker Compose, container networking |
| **Architecture** | Microservices, event-driven, CQRS, Saga, Circuit Breaker |
| **Security** | JWT, OAuth2, PKCE, Spring Security filter chains |
| **Payments** | Razorpay integration patterns, idempotency, webhook reliability |

---

## Target Companies 🎯

These companies regularly hire senior backend engineers at 25-30+ LPA. Each has distinct interview styles covered in this repo.

| Company | Primary Focus | Difficulty | Round Count |
|---|---|---|---|
| **Razorpay** | Payments, distributed systems, consistency | Very High | 5-6 |
| **PhonePe** | Scale, Kafka, database internals | Very High | 5-6 |
| **CRED** | Engineering culture, system design, Java depth | High | 4-5 |
| **Swiggy** | Real-time systems, geo-distributed, Kafka | High | 4-5 |
| **Zepto** | High throughput, inventory systems, freshness | High | 4-5 |
| **Meesho** | E-commerce scale, cost-efficient architecture | High | 4-5 |
| **Groww** | Financial systems, compliance, low latency | High | 5-6 |
| **Flipkart** | Platform scale, search, recommendations | Very High | 5-7 |
| **Atlassian** | Product quality, LLD, system design | High | 4-5 |
| **Thoughtworks** | Problem solving, clean code, architecture | Medium-High | 4-5 |
| **Postman** | API-first thinking, distributed systems | High | 4-5 |
| **BrowserStack** | Infra, distributed testing, reliability | High | 4-5 |
| **Dunzo / Blinkit** | Real-time ops, logistics, geo-systems | Medium-High | 4-5 |

> [!TIP]
> The modules in this repo are ordered by interview frequency across these companies. Cover them in sequence.

---

## Repository Map — 17 Modules

| # | Module | Core Topics | Hours | Priority |
|---|---|---|---|---|
| `00` | [Roadmap & Planning](./00-roadmap/) | 90-day plan, milestones, weekly targets | 1 | P0 — Read first |
| `01` | [Java Core & Internals](./01-java-core/) | JVM, GC, ClassLoader, Collections, Streams, Generics | 20 | P0 |
| `02` | [Java Concurrency](./02-concurrency/) | Threads, Locks, Executors, CompletableFuture, concurrent collections | 18 | P0 |
| `03` | [Spring Boot Mastery](./03-spring-boot/) | IoC, Bean lifecycle, AOP, auto-configuration, actuator | 16 | P0 |
| `04` | [Database Internals](./04-database/) | Indexing, isolation levels, locks, deadlocks, partitioning, explain plan | 20 | P0 |
| `05` | [System Design](./05-system-design/) | HLD patterns, 8 full case studies, capacity estimation | 25 | P0 |
| `06` | [Distributed Systems](./06-distributed-systems/) | CAP, consistency, Saga, CQRS, idempotency, circuit breaker | 16 | P0 |
| `07` | [Kafka + Redis](./07-kafka-redis/) | Kafka internals, Redis data structures, distributed locks | 14 | P1 |
| `08` | [AWS + Docker](./08-aws-docker/) | EC2, S3, ECS, RDS, container networking, IAM | 10 | P1 |
| `09` | [DSA for Backend](./09-dsa/) | Patterns: sliding window, trees, graphs, DP — backend-relevant | 20 | P1 |
| `10` | [Low-Level Design](./10-low-level-design/) | SOLID, design patterns, class diagrams, OOP mastery | 12 | P1 |
| `11` | [Machine Coding](./11-machine-coding/) | 10 complete machine coding problems with solutions | 14 | P1 |
| `12` | [Project Deep Dives](./12-project-deep-dives/) | How to present YOUR projects — story, metrics, decisions | 8 | P1 |
| `13` | [Behavioral Rounds](./13-behavioral-rounds/) | STAR framework, conflict, leadership, failure stories | 6 | P2 |
| `14` | [Offer Negotiation](./14-negotiation/) | How to negotiate 25-30 LPA, competing offers, timing | 3 | P2 |
| `15` | [Revision Cheatsheets](./15-revision/) | One-pagers for every module — pre-interview the night before | 6 | P0 |
| `16` | [Mock Interviews](./16-mock-interviews/) | 12 full mock interview transcripts with feedback | 8 | P1 |
| `17` | [Daily Tracker](./17-daily-tracker/) | Progress logs, streaks, interview schedule | — | P0 |

**Total estimated deep study time: ~200 hours over 90 days.**

---

## The 90-Day Battle Plan 🗓

### Phase 1 — Foundation Lock-In (Days 1-30)

**Mission:** Make your Java/Spring/Database knowledge bulletproof under pressure.

| Week | Focus | Key Outcome |
|---|---|---|
| Week 1 | JVM, GC, ClassLoader, memory model | Explain GC tuning and memory leaks confidently |
| Week 2 | Collections, Streams, Generics, Optional | Write production-grade Java 17 code fluently |
| Week 3 | Concurrency — Threads, Locks, Executors | Explain race conditions, deadlocks, visibility |
| Week 4 | CompletableFuture, reactive patterns, perf | Design async pipelines, explain backpressure |

**Exit Milestone:** Answer any Java internals question in under 2 minutes without hesitation.

---

### Phase 2 — Backend Depth (Days 31-60)

**Mission:** Spring Boot mastery + database expertise + distributed systems fluency.

| Week | Focus | Key Outcome |
|---|---|---|
| Week 5 | Spring Boot internals, Bean lifecycle, AOP | Explain auto-configuration and proxy creation |
| Week 6 | Spring Security, JWT, OAuth2, filter chain | Design secure multi-tenant auth systems |
| Week 7 | Hibernate, JPA, N+1, connection pooling | Diagnose and fix ORM performance issues |
| Week 8 | DB indexing, isolation, locks, partitioning | Write optimal queries and explain them |

**Exit Milestone:** Design any system in 45 minutes. Answer N+1, deadlock, and concurrency questions cold.

---

### Phase 3 — Interview Dominance (Days 61-90)

**Mission:** Full mock interview mode. Identify gaps. Close them. Collect offers.

| Week | Focus | Key Outcome |
|---|---|---|
| Week 9 | Kafka deep dive + Redis deep dive | Design event-driven systems with guarantees |
| Week 10 | System Design — rate limiter, ride booking, chat | Structured design communication in 45 min |
| Week 11 | Full mock interviews (tech + SD + behavioral) | Smooth, confident, no stumbles |
| Week 12 | Revision sprint + negotiation prep | Ready to accept the right offer |

**Exit Milestone:** Confidently handle any round at any target company. Negotiate from a position of strength.

---

## What Makes This Different

Most interview prep resources teach you **what** to answer. This teaches you **why the system works that way** — which is what senior engineers are actually evaluated on.

| Generic Prep | This Repository |
|---|---|
| "HashMap uses buckets" | How HashMap's `treeify` threshold and load factor affect GC pressure in high-throughput services |
| "Use indexes for performance" | When a covering index causes a table scan instead of index scan and how to debug with EXPLAIN ANALYZE |
| "Use Kafka for async processing" | At-least-once vs exactly-once guarantees, how consumer group rebalancing kills throughput, idempotent consumers |
| "JWT is stateless" | Why refresh token rotation matters, how to handle token revocation at scale, OAuth2 PKCE flow |
| "Use Redis for caching" | Cache-aside vs write-through vs write-behind, Redlock algorithm tradeoffs, thundering herd prevention |
| "Saga pattern for distributed transactions" | Orchestration vs choreography — when each fails, how to implement compensating transactions |

> [!NOTE]
> Every topic is covered from the perspective of **"What would break in production, and why?"** — because that's what senior interviews ask.

---

## Quick Start — Day 1 Protocol

**Step 1:** Read [the 90-day plan](./00-roadmap/90-day-plan.md) completely. Understand the structure.

**Step 2:** Read [week-by-week milestones](./00-roadmap/week-by-week-milestones.md). Find your current level.

**Step 3:** Set up your daily tracker in [`17-daily-tracker/`](./17-daily-tracker/). Commit to the streak.

**Step 4:** Start Module 01 — Java Core. Do NOT skip ahead.

**Step 5:** Solve your first DSA problem from the [DSA module](./09-dsa/) — just 1 problem, pattern-focused.

> [!WARNING]
> Do not jump to System Design on Day 1. The mistake most senior candidates make is skipping fundamentals and going straight to HLD. Interviewers at top companies probe deep on Java/Spring internals **before** system design. Fix the foundation first.

---

## Progress Tracker

Use this as your master checklist. Check off as you complete each module.

### Foundation (Phase 1)

- [ ] `00` Roadmap read and 90-day schedule set
- [ ] `01` Java Core — JVM, GC, ClassLoader complete
- [ ] `01` Java Core — Collections, Streams, Generics complete
- [ ] `02` Concurrency — Threads, Locks, Executors complete
- [ ] `02` Concurrency — CompletableFuture, reactive patterns complete

### Backend Depth (Phase 2)

- [ ] `03` Spring Boot — IoC container, Bean lifecycle, AOP complete
- [ ] `03` Spring Boot — Auto-configuration, actuator, profiles complete
- [ ] `03` Spring Security — JWT, OAuth2, filter chain complete
- [ ] `04` Database — Indexing, query planning, EXPLAIN ANALYZE complete
- [ ] `04` Database — Isolation levels, locks, deadlocks, MVCC complete
- [ ] `04` Database — Partitioning, replication, sharding concepts complete
- [ ] `06` Distributed Systems — CAP, consistency models complete
- [ ] `06` Distributed Systems — Saga, CQRS, idempotency complete

### Interview Mode (Phase 3)

- [ ] `07` Kafka — internals, partitions, replication, consumer groups complete
- [ ] `07` Redis — data structures, eviction, distributed locks complete
- [ ] `05` System Design — 4+ case studies completed
- [ ] `10` Low-Level Design — 5+ design problems done
- [ ] `11` Machine Coding — 5+ full solutions written
- [ ] `12` Project Deep Dives — all YOUR projects documented
- [ ] `09` DSA — 60+ problems solved, patterns recognized
- [ ] `13` Behavioral — STAR stories prepared for top 10 questions
- [ ] `16` Mock Interviews — minimum 4 full mocks completed
- [ ] `15` Revision cheatsheets reviewed

### Final Polish

- [ ] `14` Negotiation strategy prepared
- [ ] All revision cheatsheets reviewed the night before interviews
- [ ] First offer received
- [ ] Target offer in hand

---

## Interview Readiness Gauge

> Rate yourself honestly. Move to interviews only when you hit 8+/10 in all rows.

| Area | Current (self-rate 1-10) | Target | Module |
|---|---|---|---|
| Java internals (JVM, GC, memory) | — | 8 | `01` |
| Java concurrency (locks, executors) | — | 8 | `02` |
| Spring Boot internals | — | 8 | `03` |
| Spring Security / Auth | — | 7 | `03` |
| Database query design & tuning | — | 8 | `04` |
| Hibernate/JPA mastery | — | 8 | `04` |
| System Design (HLD) | — | 8 | `05` |
| Distributed systems concepts | — | 7 | `06` |
| Kafka internals | — | 7 | `07` |
| Redis internals | — | 7 | `07` |
| DSA problem solving | — | 7.5 | `09` |
| Low-level design | — | 7 | `10` |
| Machine coding | — | 7 | `11` |
| Project articulation | — | 9 | `12` |
| Behavioral rounds | — | 8 | `13` |

---

## The Mindset

This is a **90-day sprint**. Not a marathon. Not a side project. A deliberate, timed, high-intensity campaign.

The engineers earning 30 LPA at Razorpay or PhonePe are not smarter than you. They prepared deeper. They know not just what an isolation level is, but **why REPEATABLE READ still allows phantom reads in MySQL's MVCC implementation**, and how that affected a real production bug they debugged at 2am.

That level of depth is what this repository builds.

**2 hours a day. 90 days. Career transformation.**

---

## Repository Structure

```
backend-interview-prep/
├── README.md                         ← You are here
├── 00-roadmap/
│   ├── 90-day-plan.md                ← The master battle plan
│   └── week-by-week-milestones.md    ← Weekly targets and checkpoints
├── 01-java-core/
├── 02-concurrency/
├── 03-spring-boot/
├── 04-database/
├── 05-system-design/
├── 06-distributed-systems/
├── 07-kafka-redis/
├── 08-aws-docker/
├── 09-dsa/
├── 10-low-level-design/
├── 11-machine-coding/
├── 12-project-deep-dives/
├── 13-behavioral-rounds/
├── 14-negotiation/
├── 15-revision/
├── 16-mock-interviews/
└── 17-daily-tracker/
```

---

*Built for engineers who are serious about the next level. No fluff. No tutorials. Production depth only.*

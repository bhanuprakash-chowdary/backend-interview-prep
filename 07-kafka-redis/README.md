# Chapter 7: Kafka and Redis

> In senior backend interviews at product companies, Kafka and Redis are not "nice to have" knowledge.
> They are the benchmark. If you list them on your resume at 4.5 years, you will be interrogated on internals.

---

## Why These Two Technologies Define Senior Backend Engineers

Every high-scale product company uses both. Here's why interviewers care so deeply:

**Kafka** reveals whether you understand:
- Event-driven architecture at scale
- Distributed consensus and replication
- The difference between a message queue and an event log
- How to build systems that survive consumer failures without data loss

**Redis** reveals whether you understand:
- Caching strategies and their tradeoffs
- Why a single-threaded process can outperform multi-threaded ones
- Distributed primitives (locks, rate limiting, pub/sub)
- Memory management and eviction policies

Both are infrastructure that directly determines whether a payment system is correct, a recommendation engine is fast, or a fraud detection pipeline is real-time.

---

## Resume Differentiator Reality Check

| What candidates write | What interviewers test |
|---|---|
| "Used Kafka for event streaming" | ISR, acks, rebalancing, exactly-once, lag monitoring |
| "Used Redis for caching" | Eviction policies, persistence, hot keys, cluster, Lua scripts |
| "Implemented distributed lock with Redis" | Redlock critique, fencing tokens, watchdog pattern |
| "Built Kafka consumers" | Manual offset commit, DLQ, retry topics, poison pill handling |

If you wrote it on your resume and you're targeting 25-30 LPA, expect depth questions. This chapter makes you the person who answers those questions with production-level precision.

---

## Chapter Structure

```
07-kafka-redis/
├── README.md                  ← You are here
├── 01-kafka-deep-dive.md     ← Architecture, replication, producer/consumer internals,
│                                KRaft, Streams, production patterns, Spring Boot
└── 02-redis-deep-dive.md     ← Data structures, caching patterns, eviction,
                                 persistence, cluster, Sentinel, Lua scripts, Spring Boot
```

---

## The Depth Test — Are You Ready?

Before considering this chapter complete, you must be able to answer these without notes:

### Kafka
- [ ] What is an ISR and why does `min.insync.replicas` matter for durability?
- [ ] Why does `enable.idempotence=true` require `acks=all` and `max.in.flight=5`?
- [ ] What causes consumer rebalancing and why is cooperative rebalancing better?
- [ ] You have a consumer lag of 1 million messages. Walk me through your diagnosis.
- [ ] What is log compaction and when would you enable it?
- [ ] How does a Kafka consumer achieve exactly-once processing?

### Redis
- [ ] Redis is single-threaded. How does it handle 100K operations/second?
- [ ] What is the difference between LRU and LFU eviction? When does LFU win?
- [ ] What is the hot key problem and how do you solve it?
- [ ] Why is pipelining different from transactions in Redis?
- [ ] How does Redis Cluster route requests? What are hash tags?
- [ ] Implement a rate limiter with Redis. Handle the race condition.

---

> [!TIP]
> After reading each file, return to these questions and answer them aloud. Articulating distributed systems concepts clearly is harder than understanding them. Your interview answers need to be both correct and intelligible.

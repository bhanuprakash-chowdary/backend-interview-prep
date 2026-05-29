# Chapter 6: Distributed Systems

> The gap between a 15 LPA and 30 LPA engineer is largely defined by distributed systems intuition.
> Anyone can write a CRUD API. Very few can reason about what happens when the network fails mid-transaction.

---

## Why This Chapter Is Non-Negotiable

At 25–30 LPA product companies (Razorpay, PhonePe, Zepto, Swiggy, CRED, Groww, Meesho), every senior backend interview includes at least one distributed systems depth question. These companies operate at scale where:

- A single JVM lock is meaningless across 50 pods
- Network partitions happen daily in production
- A double charge due to a retry bug is a regulatory incident
- "The DB went down for 2 seconds" is not acceptable downtime

Distributed systems knowledge signals **senior engineering maturity**. It tells the interviewer you've graduated from writing code to designing systems that survive reality.

---

## Table Stakes Knowledge

| Concept | Why It's Asked | Where It Shows Up |
|---|---|---|
| Fallacies of distributed computing | Tests whether you've been burned by assumptions | System design, architecture reviews |
| Consensus (Raft/Paxos) | Core to how your DB, Kafka, etcd work | Kafka KRaft, database internals |
| Distributed locking | Payment systems, exactly-once execution | Payment flows, cron job design |
| Idempotency + Retry | Every payment engineer must own this | Payment APIs, Kafka consumers |
| Saga pattern | Replace 2PC in microservices | Order/payment flow design |
| Circuit breaker | Failure isolation, cascading prevention | Service-to-service calls |
| Time in distributed systems | Ordering, causality reasoning | Event sourcing, debugging |

---

## Chapter Structure

```
06-distributed-systems/
├── README.md                        ← You are here
├── 01-distributed-fundamentals.md  ← Fallacies, Consensus, Time, CAP, Load Balancing, Circuit Breaker
├── 02-distributed-locking.md       ← Redlock, Redisson, DB locks, Fencing tokens
├── 03-idempotency-retry.md         ← Idempotency keys, Retry patterns, Outbox pattern
└── 04-saga-pattern.md              ← Choreography vs Orchestration, Compensating txns
```

---

## Confidence Milestone

You are ready to leave this chapter when you can answer **without hesitation**:

- [ ] "How does Raft achieve consensus? What happens when the leader crashes?"
- [ ] "Walk me through your idempotency implementation in your payment service."
- [ ] "Why is Redlock controversial? What's the fencing token solution?"
- [ ] "Design a payment flow using the Saga pattern. What compensating transactions do you need?"
- [ ] "Your downstream service is down. How does your circuit breaker behave? What's your fallback?"
- [ ] "Two pods try to process the same payment event simultaneously. How do you prevent double charge?"
- [ ] "What's the difference between at-least-once and exactly-once? How do you achieve exactly-once in Kafka?"

---

## Prerequisite Check

Before diving in, confirm you can explain:
- CAP theorem (from Chapter 4 — Database)
- ACID vs BASE
- What a message queue is and why you'd use one

If any of those are shaky, review Chapter 4 first.

---

> [!TIP]
> Approach each topic with this question: *"How does this affect my payment service specifically?"*
> Grounding abstract theory in your production context makes answers 10x more compelling.

# 02 — Java Concurrency Mastery

> [!NOTE]
> This module is the single highest-signal domain for separating 15 LPA mid-level candidates from 30 LPA senior engineers. Interviewers at Flipkart, PhonePe, Zepto, Razorpay, and CRED use concurrency questions as calibration gates — get these wrong and the conversation shifts from "senior" to "mid-level."

---

## Why This Separates the Pay Grades

Most Java developers can write a `synchronized` block or spin up an `ExecutorService`. That is table stakes. What senior-level interviewers probe is fundamentally different:

- Can you reason about memory visibility without looking it up?
- Do you know *why* `Executors.newFixedThreadPool()` is a production hazard?
- Can you design an async pipeline with `CompletableFuture` that is resilient, observable, and non-blocking end-to-end?
- Have you actually debugged a deadlock from a thread dump?
- Do you understand what happens inside `ConcurrentHashMap` when two threads call `computeIfAbsent()` with the same key simultaneously?

At 25–30 LPA, the interviewer is evaluating whether you will write concurrent code in production that your team can maintain, debug, and scale — not just code that "works on my machine."

---

## What 95% of Candidates Get Wrong

| Common Mistake | What It Signals to the Interviewer |
|---|---|
| Use `if` instead of `while` in `wait()` calls | Never shipped a real concurrent system |
| "I'd just use `Collections.synchronizedList()`" | Doesn't understand compound operations |
| Can't explain why `volatile` is not enough for `i++` | Fundamental visibility/atomicity confusion |
| Designs a thread pool without discussing queue type | Has only used `Executors` factory methods |
| Can't explain `thenApply` vs `thenApplyAsync` | Has copy-pasted CompletableFuture, never understood it |
| "Virtual threads replace thread pools for everything" | Heard Project Loom hype, missed the synchronized caveat |

---

## Module Map

| # | File | Core Topics | Estimated Study Time | Interview Frequency |
|---|---|---|---|---|
| 01 | [Multithreading Fundamentals](01-multithreading-fundamentals.md) | Thread lifecycle, synchronized, wait/notify, deadlock, ThreadLocal | 4–5 hours | Very High |
| 02 | [Thread Pools & Executors](02-thread-pools-executors.md) | ThreadPoolExecutor internals, ForkJoinPool, Virtual Threads, Spring @Async | 3–4 hours | High |
| 03 | [Synchronization & Locks](03-synchronization-locks.md) | ReentrantLock, ReadWriteLock, StampedLock, Atomic classes, CAS | 3–4 hours | High |
| 04 | [CompletableFuture & Async](04-completable-future.md) | Async pipelines, error handling, fan-out patterns, vs Reactive | 4–5 hours | Very High |
| 05 | [Concurrent Collections](05-concurrent-collections.md) | ConcurrentHashMap internals, BlockingQueue, CopyOnWrite, Disruptor | 2–3 hours | Medium-High |

**Total investment: 16–21 focused hours.** Do not rush. One topic per day, with recall practice.

---

## Recommended Study Sequence

```
Day 1: 01-multithreading-fundamentals.md  (foundation — everything else builds on this)
Day 2: 03-synchronization-locks.md        (locks are the mechanism behind everything)
Day 3: 02-thread-pools-executors.md       (production deployment of concurrency)
Day 4: 04-completable-future.md           (modern async — highest interview ROI)
Day 5: 05-concurrent-collections.md       (data structures that make it all work)
Day 6: Revision cheatsheets + mock Q&A
```

---

## Confidence Milestone

> [!TIP]
> After completing this module, you should be able to walk into any senior Java backend interview at a product company and hold a 40-minute technical deep dive on concurrency without notes. That is the standard. Not "can explain the concepts" — can hold a *conversation* that surprises the interviewer with depth.

You are targeting companies where the interviewers have shipped distributed systems at scale. They will probe. The goal of this module is to make you the candidate who makes *them* think.

---

## Quick Reference: What Each Company Tests

| Company Type | Primary Focus Areas |
|---|---|
| Fintech (Razorpay, PhonePe, CRED) | Thread safety in transaction processing, CompletableFuture pipelines, deadlock prevention |
| E-Commerce (Flipkart, Meesho, Zepto) | Thread pool sizing, BlockingQueue patterns, concurrent inventory updates |
| SaaS/B2B (Salesforce, Adobe, SAP) | Lock hierarchies, ReadWriteLock, distributed locking overview |
| Infra/Platform (Atlassian, Nutanix) | Low-level JVM locking, Virtual Threads, CAS mechanics |

---

*Start with [01-multithreading-fundamentals.md](01-multithreading-fundamentals.md) — every subsequent file assumes that foundation.*

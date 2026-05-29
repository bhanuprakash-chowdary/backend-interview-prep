# Java Core — Module 01

> [!NOTE]
> This module is the **entry gate** for every senior Java interview at 25-30 LPA companies. You will not pass system design or concurrency rounds if your JVM fundamentals are weak. The interviewers at Razorpay, PhonePe, CRED, and Swiggy know the difference between someone who has used Java and someone who understands it.

---

## Why Java Internals Matter at 25-30 LPA

At junior levels, "Does your code work?" is enough. At senior levels, the interview shifts to:

- **Why** did you make this design choice?
- **What are the tradeoffs** of this approach under load?
- **How does the JVM behave** when your service processes 10k requests/second?
- **What happens to memory** when your Kafka consumer falls behind?

These are not academic questions. A misunderstood GC algorithm costs your company 3 AM pages. A misused `volatile` causes data corruption at scale. A HashMap with a bad `hashCode()` becomes O(n) under load. Interviewers at product companies have *experienced these failures* in production — they ask about them directly.

---

## Topics in This Module

| # | Topic | File | Study Time | Interview Weight |
|---|-------|------|-----------|-----------------|
| 1 | JVM Architecture & ClassLoaders | [01-jvm-internals.md](01-jvm-internals.md) | 4-5 hrs | High |
| 2 | Java Memory Model (JMM) | [02-memory-model.md](02-memory-model.md) | 3-4 hrs | Very High |
| 3 | Garbage Collection | [03-garbage-collection.md](03-garbage-collection.md) | 4-5 hrs | Very High |
| 4 | Collections Internals | [04-collections-internals.md](04-collections-internals.md) | 3-4 hrs | High |
| 5 | Streams & Lambdas | [05-streams-lambdas.md](05-streams-lambdas.md) | 2-3 hrs | Medium |
| 6 | Performance Tuning | [06-performance-tuning.md](06-performance-tuning.md) | 3-4 hrs | High |

**Total estimated time: 19-25 hours of focused study.**

---

## Confidence Milestone

> After completing this module, you will be able to answer the JVM/GC/Collections cluster that eliminates 70% of candidates in the first technical round at companies like Razorpay and PhonePe. These questions are not hard — they are filters for candidates who write Java daily but have never opened the JVM specification.

---

## Topic Overview Table

| Topic | Core Concept | Production Failure It Prevents | Typical Interview Question |
|-------|-------------|-------------------------------|--------------------------|
| JVM Internals | ClassLoader hierarchy, memory areas, JIT | ClassLoader leaks, Metaspace OOM | "Explain what happens when JVM starts" |
| Java Memory Model | Happens-before, visibility guarantees | Data races, stale reads in multi-threaded code | "Why is double-checked locking broken without volatile?" |
| Garbage Collection | G1GC regions, pause targets, generational hypothesis | Stop-the-world pauses causing API latency spikes | "How would you tune GC for a low-latency service?" |
| Collections Internals | HashMap treeification, ConcurrentHashMap CAS | O(n) HashMap under hash collision attack, CME | "How does ConcurrentHashMap achieve thread safety in Java 8?" |
| Streams & Lambdas | Lazy evaluation, parallel ForkJoinPool, Spliterator | Thread safety bugs in parallel streams | "When would you NOT use parallel streams?" |
| Performance Tuning | JFR, flame graphs, JMH, thread pool sizing | Under-tuned thread pools, unmeasured "optimizations" | "How do you profile a Java service in production?" |

---

## How to Use This Module

1. Read each file in order — topics build on each other (JVM → Memory Model → GC → Collections).
2. Every file ends with a **Revision Cheatsheet** — review it before your interview.
3. Answer the "Real company-style questions" out loud, without reading the answer. If you stumble, re-read that section.
4. After each file, write one paragraph summarizing the topic in your own words — this surfaces gaps.

---

## Prerequisites

You are assumed to know:
- Java syntax, OOP, basic generics
- `synchronized`, `volatile`, `ThreadLocal` at a usage level
- What a HashMap is and how to use it

You will learn here:
- How the JVM actually executes your code
- Why `synchronized` is expensive and when it is not
- What G1GC does between your requests
- Why your HashMap became O(n) in production

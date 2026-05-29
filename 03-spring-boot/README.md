# Spring Boot — Module 03

> [!WARNING]
> At 25–30 LPA, interviewers at Razorpay, PhonePe, CRED, and Groww do NOT ask "how do you add a dependency." They ask why your `@Transactional` method silently did nothing, how CGLIB proxies work, and why your singleton bean is not thread-safe. This module is designed for that level.

---

## Why Spring Internals Are Non-Negotiable at Senior Level

Most candidates who fail senior Java interviews fail on Spring — not because they don't use it, but because they've been using it without understanding the runtime model underneath. Interviewers at product companies specifically probe:

- **Proxy mechanics** — because misunderstanding AOP proxies causes production bugs
- **Transaction propagation** — because wrong propagation causes data corruption
- **Bean lifecycle** — because wrong assumptions cause initialization ordering bugs
- **Security architecture** — because JWT misuse causes security breaches in production

The bar at 25–30 LPA is: you must debug these systems under pressure, explain your decisions to senior engineers, and own the consequences in production.

---

## Topics in This Module

| File | Topic | Interview Weight |
|------|-------|-----------------|
| [`01-spring-internals.md`](01-spring-internals.md) | ApplicationContext, Bean lifecycle, Auto-configuration, DI, Scopes, Proxy, AOP | ⭐⭐⭐⭐⭐ |
| [`02-spring-security-jwt.md`](02-spring-security-jwt.md) | FilterChain, JWT deep dive, OAuth2, RBAC, Multi-tenancy, Vulnerabilities | ⭐⭐⭐⭐⭐ |
| [`03-transactions-aop.md`](03-transactions-aop.md) | Propagation levels, Isolation, AOP internals, Async + Transaction, Saga/Outbox | ⭐⭐⭐⭐⭐ |
| [`04-hibernate-jpa.md`](04-hibernate-jpa.md) | EntityManager, Dirty checking, N+1 problem, Locking, L2 cache, Anti-patterns | ⭐⭐⭐⭐⭐ |
| [`05-connection-pooling.md`](05-connection-pooling.md) | HikariCP internals, Pool sizing, Leak detection, Read replica routing | ⭐⭐⭐⭐ |

---

## Confidence Milestones

Before moving to the next module, you must be able to:

- [ ] Draw the full Spring bean lifecycle from memory, including all BeanPostProcessor hooks
- [ ] Explain without hesitation why `@Transactional` on a private method silently does nothing
- [ ] Explain the self-invocation problem and three ways to solve it
- [ ] Walk through a JWT request end-to-end through the Spring Security filter chain
- [ ] Explain the N+1 problem, demonstrate detection, and show the fix with code
- [ ] Explain REQUIRES_NEW vs NESTED propagation with a real payment audit scenario
- [ ] Size a HikariCP pool for a service handling 500 concurrent requests
- [ ] Explain optimistic locking with `@Version` and how to handle `ObjectOptimisticLockingFailureException` in a payment flow

---

## High-Signal Interview Patterns at Target Companies

**Razorpay / PhonePe / CRED** — Heavy on transaction correctness, security layer internals, JWT rotation, race conditions in payment flows.

**Swiggy / Zepto** — Multi-tenancy, high-throughput service design, connection pool exhaustion under load, Kafka + transaction outbox.

**Groww / Meesho** — JPA performance (N+1 is almost always asked), HikariCP configuration, Spring Boot startup optimization.

---

## How to Use This Module

1. Read each file top to bottom once for understanding
2. Close the file, open a blank doc, attempt to reproduce the key diagrams and tables from memory
3. For every code example: read it, close it, write it from scratch
4. Practice answering every interview question out loud — the difference between knowing it and articulating it under pressure is significant
5. Use the revision cheatsheet at the end of each file for same-day review before interviews

---

> [!TIP]
> The single highest-ROI investment in this module is mastering the proxy model. Once you truly understand that `@Transactional`, `@Cacheable`, `@Async`, and `@Retryable` all work through the same CGLIB/JDK proxy mechanism — and what the implications of self-invocation are — a huge class of interview questions becomes trivial.

# Machine Coding Rounds

> **What separates candidates at 25-30 LPA**: Not just algorithmic thinking — it's writing clean, working, extensible code under time pressure. Machine coding tests all three simultaneously.

---

## What Interviewers Actually Test

| Dimension | What They Look For |
|-----------|-------------------|
| **Time management** | Working core features > perfect edge-case handling. Ship something that runs. |
| **Code quality** | Naming, separation of concerns, no 200-line methods |
| **OOP thinking** | Classes with single responsibility, interfaces for extensibility |
| **Error handling** | Null checks, illegal state handling — not crashes on obvious inputs |
| **Testability** | Code they can call and verify without reading implementation |

---

## How to Approach a Machine Coding Round

```
┌─────────────────────────────────────────────────────────┐
│  Phase 1 — Requirements (15 minutes)                    │
│  • Read problem twice. Ask clarifying questions.        │
│  • Write down: entities, core operations, constraints   │
│  • Explicitly state assumptions aloud                   │
├─────────────────────────────────────────────────────────┤
│  Phase 2 — Design (10 minutes)                          │
│  • Sketch class diagram on paper/whiteboard             │
│  • Identify interfaces, enums, key methods              │
│  • DO NOT start coding yet                              │
├─────────────────────────────────────────────────────────┤
│  Phase 3 — Implement (55 minutes)                       │
│  • Core entities and data structures first              │
│  • Main service class with primary use case             │
│  • Secondary features only if time permits              │
│  • Compile and run before cleanup                       │
├─────────────────────────────────────────────────────────┤
│  Phase 4 — Cleanup (10 minutes)                         │
│  • Remove debug prints, fix obvious issues              │
│  • Add 2-3 test cases / demo main()                     │
│  • Mention what you'd add with more time                │
└─────────────────────────────────────────────────────────┘
```

---

## Time Management: 90-Minute Round

| Time | Activity |
|------|----------|
| 0-15 min | Read problem, ask questions, write assumptions, design on paper |
| 15-75 min | Code: entities → core service → secondary features |
| 75-85 min | Write demo/test, run it, fix compilation errors |
| 85-90 min | Code review with interviewer — explain design decisions |

**Hard rule**: At the 70-minute mark, stop adding features. Get what you have to compile and run.

---

## Common Mistakes That Kill Candidates

### 1. Over-Engineering
Starting with 12 interfaces, abstract factories, and Spring annotations — then not finishing the core feature. Interviewers want working code over architectural astronautics.

### 2. Not Finishing
A 60% complete solution that doesn't run is worse than an 80% complete solution that does. Prioritize compilable + runnable over complete + broken.

### 3. Silent Coding
Type while narrating your thought process. Interviewers score engagement. "I'm making Booking a separate class from Payment because..." signals seniority.

### 4. No Error Handling
Bare `get()` without null checks, no validation on public methods. Shows lack of production instinct.

### 5. God Classes
One 300-line class that does everything. Split into service, model, and utility layers.

---

## Projects in This Module

| # | Project | Key Concepts |
|---|---------|-------------|
| 01 | [In-Memory KV Store with TTL](01-projects.md#project-1) | ConcurrentHashMap, ScheduledExecutor, TTL expiry |
| 02 | [Task Scheduler](01-projects.md#project-2) | ScheduledThreadPool, Runnable, recurring tasks |
| 03 | [Rate Limiter Library](01-projects.md#project-3) | Token bucket, thread safety, sliding window |
| 04 | [Event Bus (Pub/Sub)](01-projects.md#project-4) | Observer pattern, async dispatch, generics |
| 05 | [LRU + LFU Cache](01-projects.md#project-5) | HashMap + DLL (LRU), frequency maps (LFU), O(1) |

---

## Evaluation Rubric (What Top Companies Use)

```
[ ] Classes have clear, single responsibilities
[ ] Public API is intuitive — method names read like English
[ ] No null pointer exceptions on obvious inputs
[ ] Concurrency handled (synchronized / concurrent collections)
[ ] Core use case is demonstrably working
[ ] At least one extension point identified
[ ] Code compiles without errors
```

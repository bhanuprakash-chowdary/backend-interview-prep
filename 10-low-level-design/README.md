# 10 — Low Level Design (LLD)

> Object modeling, design patterns, and implementation speed under interview conditions.

---

## Why LLD Is Increasingly Critical at Senior Levels

Low Level Design is no longer just a "junior" exercise. At 4+ years experience, interviewers expect:

1. **Domain modeling precision** — Entity relationships that reflect real-world constraints
2. **Design pattern fluency** — Not recited from memory, but *applied* to extend the design
3. **Implementation readiness** — Can you go from class diagram to working Java in 30 minutes?
4. **Extensibility thinking** — "How would you add X feature?" is always asked

> [!NOTE]
> At 25–30 LPA product companies (Flipkart, Razorpay, CRED, Swiggy, PhonePe), the LLD round is a 60–90 minute session where you are expected to produce working code — not just a diagram. Practice writing classes, not boxes in draw.io.

---

## LLD vs HLD: Know the Distinction

| Aspect | LLD (Low Level Design) | HLD (High Level Design / System Design) |
|---|---|---|
| Focus | Class structure, object relationships, design patterns | Architecture, scalability, distributed components |
| Deliverable | Class diagrams + working code | System diagrams, capacity estimates |
| Time in interview | 60–90 minutes | 45–60 minutes |
| Round type | Machine coding / LLD round | System design round |
| Evaluated on | OOP correctness, SOLID principles, extensibility | Scale, trade-offs, component choices |

---

## The "Design-to-Implementation Speed" Goal

> [!TIP]
> The goal in LLD interviews is **design clarity → code in 30 minutes**. The candidate who draws a clean class diagram and writes 80% working code wins over the candidate who has perfect code but took 60 minutes on design alone.

**The LLD interview loop:**
1. **Clarify requirements** (5 min) — Ask about constraints, actors, operations
2. **Identify core entities** (5 min) — Nouns → classes, verbs → methods
3. **Define relationships** (5 min) — HAS-A, IS-A, uses
4. **Apply design patterns** (5 min) — Identify which patterns fit naturally
5. **Write code** (35–40 min) — Working implementation of core flows
6. **Discuss extensibility** (5 min) — How to add new features

---

## SOLID Principles — LLD Interview Anchor

| Principle | One-liner | Violation example | Fix |
|---|---|---|---|
| **S**ingle Responsibility | A class should have one reason to change | ParkingLot class handles pricing + slot management + display | Extract FeeCalculator, ParkingDisplay |
| **O**pen/Closed | Open for extension, closed for modification | Switch-case on VehicleType | Strategy pattern with VehicleHandler interface |
| **L**iskov Substitution | Subtypes must be substitutable for their base | Square extends Rectangle but breaks setWidth | Favor composition over inheritance |
| **I**nterface Segregation | Don't force clients to implement unused methods | Fat interface with 15 methods | Split into ParkingStrategy, FeeStrategy, etc. |
| **D**ependency Inversion | Depend on abstractions, not concretions | ParkingLot directly creates NearestSpotFinder | Inject ParkingStrategy interface |

---

## Topics in This Module

| File | Problem | Core Design Pattern | Difficulty |
|---|---|---|---|
| [`01-parking-lot.md`](01-parking-lot.md) | Parking Lot System | Strategy, Singleton, Factory | Classic |
| [`02-splitwise.md`](02-splitwise.md) | Expense Splitting App | Strategy, Observer | Classic + Algorithm |
| [`03-bookmyshow.md`](03-bookmyshow.md) | Movie Ticket Booking | Concurrent booking, locking | Hard / Production-relevant |
| [`04-elevator.md`](04-elevator.md) | Elevator Control System | State Machine, Strategy | Classic + State |

---

## Common Design Patterns in LLD Interviews

| Pattern | When to use | Example in this module |
|---|---|---|
| **Strategy** | Swappable algorithms / behaviors | Parking slot allocation, split calculation |
| **Singleton** | One instance globally | ParkingLot, BookingService |
| **Factory / Factory Method** | Create objects without specifying exact class | VehicleFactory, TicketFactory |
| **Observer** | Notify dependents of state changes | Slot availability notification |
| **State** | Object behavior changes based on state | Elevator state machine |
| **Command** | Encapsulate requests as objects | Elevator button presses |
| **Decorator** | Add behavior without changing class | Pricing: base + peak hour + EV charging |
| **Builder** | Step-by-step construction of complex objects | Ticket, Booking construction |

---

## LLD Interview Evaluation Criteria

| Criteria | What interviewer checks | Weight |
|---|---|---|
| Requirements clarity | Did you ask the right clarifying questions? | 15% |
| Entity modeling | Are entities correct and well-separated? | 20% |
| OOP correctness | Encapsulation, polymorphism, inheritance used right | 20% |
| Design patterns | Applied correctly, not forced | 15% |
| Code quality | Clean, compilable, edge cases handled | 20% |
| Extensibility | Can you extend without breaking existing code? | 10% |

---

> **Battle-tested interview insight:** Interviewers at FAANG/product companies do NOT care if you use every design pattern known to mankind. They care that you use the *right* pattern for the *right* reason and can justify it. Saying "I'm using Strategy here because the slot allocation algorithm should be swappable without changing ParkingLot" is worth more than using 8 patterns silently.

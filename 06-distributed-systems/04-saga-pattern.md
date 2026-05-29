# Saga Pattern

> Two-phase commit couples services at the protocol level. Sagas accept that failures happen and design for compensation.
> This is the difference between distributed transactions that theoretically work and distributed systems that actually survive production.

---

## 1. Why Saga — The Problem with Distributed Transactions

In a monolith, `@Transactional` works: all operations are on one database, ACID guarantees rollback on failure.

In microservices:

```
Order Service (DB: PostgreSQL)
Inventory Service (DB: MySQL)
Payment Service (DB: PostgreSQL)
Notification Service (DB: MongoDB)
```

There is no single transaction coordinator that spans all four databases. **2PC (Two-Phase Commit)** was the traditional answer.

### Why 2PC Fails at Scale

**Two-Phase Commit:**
- Phase 1 (Prepare): Coordinator asks all participants to lock resources and prepare to commit
- Phase 2 (Commit): If all respond YES → coordinator sends COMMIT; if any NO → ABORT

**Problems:**
| Issue | Impact |
|---|---|
| Blocking protocol | All participants hold locks during Phase 2. If coordinator crashes after Phase 1, all participants are blocked indefinitely. |
| Coordinator SPOF | Coordinator crash during Phase 2 = system-wide freeze. Requires coordinator recovery log. |
| Availability sacrifice | CAP theorem: 2PC sacrifices availability for consistency. Under partition, system blocks. |
| Heterogeneous DBs | Most modern databases/message brokers don't support XA transactions or do so poorly. |
| Performance | Lock hold time = network round-trips. Catastrophic at scale. |

**Saga's answer:** Don't try to maintain ACID across services. Instead, use a sequence of local transactions with compensating actions for rollback.

---

## 2. Choreography vs Orchestration

### 2.1 Choreography — Event-Driven, Decentralized

Each service listens for events and reacts. No central coordinator.

```
┌──────────────┐                              ┌──────────────────┐
│ Order Service│──► OrderCreated ────────────►│Inventory Service │
│              │                              │  Reserves stock  │
│              │◄── InventoryReserved ────────│                  │
│              │                              └──────────────────┘
│              │
│              │──► InventoryReserved ────────►┌──────────────────┐
│              │                              │Payment Service   │
│              │◄── PaymentProcessed ─────────│  Charges card    │
│              │                              └──────────────────┘
│              │
│              │──► PaymentProcessed ─────────►┌──────────────────┐
│              │                              │Notification Svc  │
│   Confirms   │◄── NotificationSent ─────────│  Sends email     │
│   Order      │                              └──────────────────┘
└──────────────┘
```

**Failure path (choreography):**

```
PaymentFailed event published →
  Inventory Service listens → publishes StockReleased
  Order Service listens → marks order CANCELLED
  Notification Service listens → sends "Order Cancelled" email
```

### 2.2 Orchestration — Command-Driven, Centralized

A saga orchestrator explicitly commands each step and handles failures.

```
┌───────────────────────────────────────────────────────┐
│                  Order Saga Orchestrator               │
│                                                       │
│  1. Command: ReserveInventory ──────────────────────► │──► Inventory
│     ◄── InventoryReserved ──────────────────────────── │
│                                                       │
│  2. Command: ProcessPayment ───────────────────────► │──► Payment
│     ◄── PaymentFailed ───────────────────────────────── │
│                                                       │
│  3. COMPENSATION: ReleaseInventory ─────────────────► │──► Inventory
│     ◄── InventoryReleased ──────────────────────────── │
│                                                       │
│  4. Update order status: CANCELLED                    │
└───────────────────────────────────────────────────────┘
```

### 2.3 Comparison Table

| Dimension | Choreography | Orchestration |
|---|---|---|
| **Coupling** | Loose — services only know about events | Tighter — orchestrator knows all steps |
| **Complexity** | Hard to track overall saga state | Easy to track — orchestrator holds state |
| **Debugging** | Difficult — trace spans across N services | Easier — orchestrator log shows full flow |
| **Single point of failure** | No SPOF — each service runs independently | Orchestrator is critical path (must be HA) |
| **Event proliferation** | High — many events, many listeners | Lower — commands go to specific services |
| **Testability** | Hard — need to set up many services | Easier — test orchestrator in isolation |
| **Business logic location** | Distributed across services | Centralized in orchestrator |
| **Best for** | Simple linear flows, truly independent services | Complex flows with conditional branching, clear audit needs |

> [!TIP]
> At senior interviews, don't give a binary answer. Say: "For simple linear flows like email delivery pipelines, choreography. For complex payment flows with multiple conditionals, compensation logic, and audit requirements, orchestration with Temporal or AWS Step Functions is far more maintainable."

---

## 3. Compensating Transactions

A compensating transaction is a **new action** that semantically undoes the effect of a previous step. It is NOT a database rollback.

**Key properties of compensating transactions:**
1. **Idempotent:** Running compensation twice must be safe (at-least-once delivery means it may run multiple times)
2. **Not a rollback:** The original transaction already committed. Compensation creates new state.
3. **May not fully restore state:** Customer's card was charged and refunded — the original charge still appears in bank history.

### Compensation Examples

| Forward Action | Compensating Transaction |
|---|---|
| Create order | Cancel order (status → CANCELLED) |
| Reserve inventory | Release inventory reservation |
| Process payment | Initiate refund |
| Send confirmation email | Send cancellation email |
| Debit account | Credit account |

---

## 4. Payment Saga Example — Full Flow

### Happy Path

```
Customer places order
        │
        ▼
┌─────────────────────┐
│ 1. CREATE ORDER     │ → Order status: PENDING
│    Order Service    │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ 2. RESERVE          │ → Inventory status: RESERVED (not decremented yet)
│    INVENTORY        │   Reservation expires in 15 min
│    Inventory Svc    │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ 3. PROCESS PAYMENT  │ → Payment status: CAPTURED
│    Payment Svc      │   Idempotency key = orderId
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ 4. CONFIRM ORDER    │ → Order status: CONFIRMED
│    Order Service    │   Inventory: RESERVED → DECREMENTED
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ 5. NOTIFY CUSTOMER  │ → Email/SMS: "Order Confirmed"
│    Notification Svc │
└─────────────────────┘
```

### Failure Scenarios with Compensations

```
ASCII: Failure at Payment Step (Step 3)

CREATE ORDER ──✓──► RESERVE INVENTORY ──✓──► PROCESS PAYMENT ──✗
                                                     │
                             ◄───────────────────────┘
                             COMPENSATE:
                             ① RELEASE INVENTORY RESERVATION
                             ② MARK ORDER CANCELLED
                             ③ SEND "Order Failed" NOTIFICATION
```

```
Failure at Confirm Step (Step 4 — after payment captured):

CREATE ORDER ──✓──► RESERVE ──✓──► PAYMENT ──✓──► CONFIRM ORDER ──✗
                                                           │
                        ◄──────────────────────────────────┘
                        COMPENSATE:
                        ① INITIATE REFUND (Payment was already captured)
                        ② RELEASE INVENTORY RESERVATION
                        ③ MARK ORDER CANCELLED
                        ④ SEND "Order Failed, Refund Initiated" NOTIFICATION
```

> [!WARNING]
> The hardest compensation scenario: payment was charged, refund fails. Now you have:
> - Customer charged
> - Order cancelled
> - Refund not issued
>
> This is why payment services require a separate reconciliation process and retry logic for refunds. The saga cannot guarantee atomicity — it can only guarantee that compensation will be attempted.

### Orchestrated Implementation

```java
// Saga state machine
@Entity
@Table(name = "order_sagas")
public class OrderSaga {

    @Id
    private String sagaId;
    private String orderId;

    @Enumerated(EnumType.STRING)
    private SagaStatus status;  // STARTED, INVENTORY_RESERVED, PAYMENT_PROCESSED,
                                 // CONFIRMED, COMPENSATING, COMPENSATED, FAILED

    @Enumerated(EnumType.STRING)
    private SagaStep currentStep;

    private String failureReason;
    private int compensationStep;  // which compensation step we're on
    private Instant createdAt;
    private Instant updatedAt;
}
```

```java
@Service
@Slf4j
public class OrderSagaOrchestrator {

    private final OrderService orderService;
    private final InventoryClient inventoryClient;
    private final PaymentClient paymentClient;
    private final NotificationClient notificationClient;
    private final OrderSagaRepository sagaRepository;

    @Transactional
    public void startSaga(CreateOrderRequest request) {
        // Step 1: Create order
        Order order = orderService.createPendingOrder(request);

        OrderSaga saga = OrderSaga.builder()
            .sagaId(UUID.randomUUID().toString())
            .orderId(order.getId().toString())
            .status(SagaStatus.STARTED)
            .currentStep(SagaStep.CREATE_ORDER)
            .createdAt(Instant.now())
            .build();
        sagaRepository.save(saga);

        // Execute saga steps
        executeSaga(saga, order);
    }

    private void executeSaga(OrderSaga saga, Order order) {
        try {
            // Step 2: Reserve inventory
            saga.setCurrentStep(SagaStep.RESERVE_INVENTORY);
            sagaRepository.save(saga);

            InventoryReservation reservation = inventoryClient.reserve(
                InventoryReserveRequest.of(order)
            );

            saga.setStatus(SagaStatus.INVENTORY_RESERVED);
            sagaRepository.save(saga);

            // Step 3: Process payment
            saga.setCurrentStep(SagaStep.PROCESS_PAYMENT);
            sagaRepository.save(saga);

            PaymentResult payment = paymentClient.charge(
                PaymentRequest.of(order, saga.getSagaId())  // sagaId as idempotency key
            );

            if (!payment.isSuccess()) {
                throw new PaymentFailedException(payment.getErrorCode());
            }

            saga.setStatus(SagaStatus.PAYMENT_PROCESSED);
            sagaRepository.save(saga);

            // Step 4: Confirm order
            orderService.confirmOrder(order.getId(), reservation, payment);

            saga.setStatus(SagaStatus.CONFIRMED);
            sagaRepository.save(saga);

            // Step 5: Notify
            notificationClient.sendOrderConfirmation(order);
            saga.setStatus(SagaStatus.COMPLETED);
            sagaRepository.save(saga);

        } catch (PaymentFailedException e) {
            log.error("Payment failed for saga: {}, order: {}", saga.getSagaId(), saga.getOrderId());
            compensate(saga, SagaCompensationStep.RELEASE_INVENTORY);

        } catch (InventoryNotAvailableException e) {
            log.error("Inventory unavailable for saga: {}", saga.getSagaId());
            compensate(saga, SagaCompensationStep.CANCEL_ORDER);

        } catch (Exception e) {
            log.error("Unexpected failure in saga: {}", saga.getSagaId(), e);
            compensate(saga, determineCompensationStart(saga));
        }
    }

    private void compensate(OrderSaga saga, SagaCompensationStep startFrom) {
        saga.setStatus(SagaStatus.COMPENSATING);
        saga.setFailureReason(startFrom.name());
        sagaRepository.save(saga);

        // Compensate in reverse order
        switch (startFrom) {
            case REFUND_PAYMENT:
                safeCompensate(() -> paymentClient.refund(saga.getOrderId()),
                               "REFUND_PAYMENT", saga);
                // fall through to next compensation steps
            case RELEASE_INVENTORY:
                safeCompensate(() -> inventoryClient.releaseReservation(saga.getOrderId()),
                               "RELEASE_INVENTORY", saga);
                // fall through
            case CANCEL_ORDER:
                safeCompensate(() -> orderService.cancelOrder(saga.getOrderId()),
                               "CANCEL_ORDER", saga);
                safeCompensate(() -> notificationClient.sendOrderCancelled(saga.getOrderId()),
                               "SEND_CANCELLATION", saga);
                break;
        }

        saga.setStatus(SagaStatus.COMPENSATED);
        sagaRepository.save(saga);
    }

    private void safeCompensate(Runnable compensation, String step, OrderSaga saga) {
        try {
            compensation.run();
            log.info("Compensation step '{}' succeeded for saga: {}", step, saga.getSagaId());
        } catch (Exception e) {
            // Compensation CANNOT fail silently — alert and record
            log.error("Compensation step '{}' FAILED for saga: {}. Manual intervention required.",
                      step, saga.getSagaId(), e);
            alertService.sendCompensationFailureAlert(saga.getSagaId(), step, e);
            // Continue other compensation steps despite failure
        }
    }
}
```

---

## 5. Orchestration with Temporal / AWS Step Functions

### Temporal (Production Choice for Complex Sagas)

Temporal is a workflow engine that persists saga state in its own durable log. It handles retries, timeouts, and compensation automatically.

```java
// Temporal Workflow Definition
@WorkflowInterface
public interface OrderSagaWorkflow {
    @WorkflowMethod
    OrderResult processOrder(CreateOrderRequest request);
}

@WorkflowImpl
public class OrderSagaWorkflowImpl implements OrderSagaWorkflow {

    private final InventoryActivities inventory =
        Workflow.newActivityStub(InventoryActivities.class,
            ActivityOptions.newBuilder()
                .setStartToCloseTimeout(Duration.ofSeconds(30))
                .setRetryOptions(RetryOptions.newBuilder()
                    .setMaximumAttempts(3)
                    .build())
                .build());

    private final PaymentActivities payment =
        Workflow.newActivityStub(PaymentActivities.class,
            ActivityOptions.newBuilder()
                .setStartToCloseTimeout(Duration.ofSeconds(30))
                .build());

    @Override
    public OrderResult processOrder(CreateOrderRequest request) {
        String reservationId = null;
        String paymentId = null;

        try {
            // Each activity is retried automatically by Temporal
            reservationId = inventory.reserve(request.getProductId(), request.getQuantity());
            paymentId = payment.charge(request.getCustomerId(), request.getAmount());
            inventory.confirm(reservationId);
            return OrderResult.success(reservationId, paymentId);

        } catch (PaymentException e) {
            // Compensation
            if (reservationId != null) {
                inventory.release(reservationId);  // Also retried automatically
            }
            return OrderResult.failed("PAYMENT_FAILED");
        }
    }
}
```

**Why Temporal over rolling your own orchestrator:**
- Workflow state is automatically durable — crash and restart transparently
- Activity retries with backoff are built-in
- Workflow history is queryable for debugging
- Timeouts at every level (activity, workflow, schedule-to-start)
- Signals and queries for external interaction

### AWS Step Functions

AWS-native alternative. Saga steps are defined as state machine JSON. State is stored by AWS — your application handles only the activity logic.

```json
{
  "StartAt": "ReserveInventory",
  "States": {
    "ReserveInventory": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123:function:reserve-inventory",
      "Catch": [{
        "ErrorEquals": ["InventoryException"],
        "Next": "CancelOrder"
      }],
      "Next": "ProcessPayment"
    },
    "ProcessPayment": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123:function:process-payment",
      "Catch": [{
        "ErrorEquals": ["PaymentException"],
        "Next": "ReleaseInventory"
      }],
      "Next": "ConfirmOrder"
    },
    "ReleaseInventory": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123:function:release-inventory",
      "Next": "CancelOrder"
    },
    "CancelOrder": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123:function:cancel-order",
      "End": true
    },
    "ConfirmOrder": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123:function:confirm-order",
      "End": true
    }
  }
}
```

---

## 6. Saga Failure Scenarios and Handling

### Scenario Matrix

| Failure Point | Forward Steps Completed | Required Compensations | Special Handling |
|---|---|---|---|
| Inventory unavailable | Order created | Cancel order | Notify: "Item out of stock" |
| Payment declined | Order created, inventory reserved | Release reservation, cancel order | Notify: "Payment failed" |
| Payment captured, confirm fails | Order created, inventory reserved, payment captured | Refund payment, release reservation, cancel order | Refund SLA must be tracked |
| Compensation fails (refund fails) | All forward steps | Partial compensation | Ops alert, manual intervention, retry queue |
| Orchestrator crashes mid-saga | Varies | Resume from last saved step | Durable saga state (DB or Temporal) |
| Network timeout on compensation | Varies | Retry compensation | Compensations must be idempotent |

### Handling Partial Compensation Failures

```java
// Compensation must never silently fail
// Uncompensated sagas → financial discrepancy → regulatory issue

@Scheduled(fixedDelay = 60_000)  // Every minute
public void reconcileStuckSagas() {
    List<OrderSaga> stuck = sagaRepository.findByStatusAndUpdatedAtBefore(
        SagaStatus.COMPENSATING,
        Instant.now().minus(Duration.ofMinutes(10))
    );

    for (OrderSaga saga : stuck) {
        log.error("Saga {} has been in COMPENSATING state for >10 minutes. Manual review required.",
                  saga.getSagaId());
        alertService.sendPagerDutyAlert(
            "Saga Stuck in Compensation",
            "SagaId: " + saga.getSagaId() + ", OrderId: " + saga.getOrderId()
        );
    }
}
```

### Saga State Visibility

```sql
-- Operations dashboard query: saga status summary
SELECT
    status,
    COUNT(*) as count,
    AVG(EXTRACT(EPOCH FROM (updated_at - created_at))) as avg_duration_seconds
FROM order_sagas
WHERE created_at > NOW() - INTERVAL '1 hour'
GROUP BY status
ORDER BY count DESC;

-- Find sagas requiring manual intervention
SELECT saga_id, order_id, status, failure_reason, updated_at
FROM order_sagas
WHERE status IN ('COMPENSATING', 'FAILED')
  AND updated_at < NOW() - INTERVAL '15 minutes'
ORDER BY updated_at ASC;
```

---

## 7. Interview Questions

**Q1: Why can't you use @Transactional across microservices? Why does Saga exist?**

*Answer:* `@Transactional` requires a single transaction coordinator and a single database connection context. Across microservices, each service has its own database with its own transaction manager — they cannot be enrolled in the same ACID transaction. 2PC (Two-Phase Commit) was the traditional XA-based solution, but it requires all participants to hold locks during the protocol, making it a blocking protocol that sacrifices availability and doesn't scale. Saga replaces ACID atomicity with eventual consistency — each service commits its local transaction immediately, and failure is handled via compensating transactions (a new forward action that semantically undoes the previous step). Saga accepts that the system cannot be in an immediately consistent state but guarantees it will converge to a consistent state.

---

**Q2: What is the key difference between a compensating transaction and a rollback?**

*Answer:* A database rollback undoes uncommitted changes — no external party observed them. A compensating transaction creates a new action to semantically reverse an already-committed transaction. The original action happened: the payment was charged, the inventory was reserved, the email was sent. Compensation does the opposite: refunds the payment, releases the reservation, sends a cancellation email. The bank still has a record of the original charge and the refund. This is why compensation is harder than rollback: compensations must be idempotent (may be executed multiple times due to at-least-once delivery), may not be perfectly reversible (email cannot be "unsent"), and may fail independently (refund service may be down).

---

**Q3: Choreography vs Orchestration — when would you choose each in a payment system?**

*Answer:* For the core payment flow (create order → reserve inventory → charge payment → confirm → notify), I'd choose orchestration. Here's why: the payment flow has strict ordering, complex failure compensation logic, and strict audit requirements. An orchestrator centralizes the saga state machine, making it easy to query current saga status, understand where failures occurred, and guarantee compensation ordering. Choreography would scatter the flow logic across 5+ services, making it nearly impossible to debug a partial failure from logs alone. I'd use Temporal as the orchestrator — it provides durable workflow state so the orchestrator can crash and resume without losing saga progress. Choreography makes sense for simpler, truly decoupled events like "payment confirmed → trigger fraud check, analytics update, loyalty points" where services react independently and there's no complex compensation chain.

---

**Q4: A payment is successfully charged but the "Confirm Order" step fails. What do you do?**

*Answer:* This is the most critical failure scenario. The customer has been charged but has no confirmed order. Required actions: (1) Initiate a refund immediately — the compensation transaction for "Process Payment" is "Initiate Refund". (2) Release the inventory reservation. (3) Cancel the order with status PAYMENT_REFUND_PENDING. (4) Send customer notification: "Your order could not be confirmed. A refund of X has been initiated and will appear in 3-5 business days." (5) Create a refund tracking record with SLA monitoring — if the refund hasn't been confirmed within 24 hours, alert the operations team. If the refund itself fails, this escalates to a P1 incident requiring manual intervention by the payments team. Never silently fail at this step.

---

**Q5: How do you handle an orchestrator crash in the middle of a saga execution?**

*Answer:* The saga orchestrator must persist its state to a durable store (database, Temporal workflow history) before executing each step and after recording each step's result. On restart, the orchestrator reads the last persisted state and resumes from the last incomplete step. This requires steps to be idempotent — if the orchestrator sent "ReserveInventory" but crashed before recording the response, it will send the command again. The Inventory Service must handle duplicate reservation requests idempotently (using the orderId as idempotency key). With Temporal, this is automatic — Temporal's durable execution model replays the workflow history to reconstruct in-memory state and continues from the last event. Without Temporal, implement a saga recovery job: find sagas in non-terminal states older than a threshold and attempt to advance or compensate them.

---

## 8. Revision Cheatsheet

```
WHY SAGA
├── 2PC: blocking, SPOF coordinator, sacrifices availability
└── Saga: local transactions + compensating actions = eventual consistency

CHOREOGRAPHY
├── Services react to events (decentralized)
├── Pros: loose coupling, no SPOF, truly independent services
├── Cons: hard to trace, business logic scattered, no central state
└── Best for: simple linear flows, independent services

ORCHESTRATION
├── Saga orchestrator commands each step (centralized)
├── Pros: clear state, easy debugging, audit trail, complex branching
├── Cons: orchestrator is critical path, tighter coupling to orchestrator
└── Best for: complex payment flows, compensation chains, audit requirements

COMPENSATING TRANSACTIONS
├── Not rollback — it's a NEW forward action
├── Must be idempotent (at-least-once delivery)
├── Compensation ordering: reverse of forward steps
└── Compensation failure → ops alert → manual intervention queue

PAYMENT SAGA STEPS
├── Create Order → Reserve Inventory → Process Payment → Confirm → Notify
├── Failure at payment → Release Inventory + Cancel Order
└── Failure at confirm (after payment) → REFUND + Release + Cancel

TEMPORAL
├── Durable execution: crash → resume from last event
├── Automatic activity retries with configurable backoff
├── Workflow history queryable for debugging
└── Signals/Queries for external interaction

KEY FAILURE MODES
├── Payment captured, confirm fails → refund is mandatory, track with SLA
├── Compensation fails → P1 alert, manual intervention, retry queue
└── Orchestrator crash → resume from persisted state, all activities must be idempotent
```

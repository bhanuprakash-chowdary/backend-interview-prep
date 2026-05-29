# Payment System Design

> [!NOTE]
> This is your strongest design. You have lived it at Razorpay. The interviewer cannot bluff you here — use that confidence. The key differentiator is not knowing the architecture; it is knowing WHY each decision was made and what the production failure modes are.

---

## Requirements Gathering

### Functional Requirements
- Initiate a payment (order creation)
- Process payment via PSP (Razorpay/Stripe)
- Query payment status
- Handle PSP webhooks (success/failure notifications)
- Issue refunds (full and partial)
- Audit trail of all payment events

### Non-Functional Requirements
- **Availability:** 99.99% (52 minutes downtime/year max)
- **Exactly-once processing:** A customer must never be charged twice
- **Idempotency:** Duplicate API calls must return the same result
- **Latency:** Payment initiation < 500ms P99; status check < 100ms P99
- **Durability:** Zero payment data loss
- **Compliance:** PCI DSS, audit trail for 7 years
- **Consistency:** Strong — no eventual consistency on money movement

> [!WARNING]
> Payments are the ONE domain where you cannot accept eventual consistency. A payment system that shows "success" to a user and "pending" to the merchant is a business and legal crisis. Strong consistency is non-negotiable here.

---

## Why Payment Systems Are Fundamentally Different

```
Normal system failure:     User doesn't see their tweet → annoying
Payment system failure:    User charged, order not created → legal liability
                          User charged twice → fraud + chargeback
                          Order created, no charge → revenue loss
```

**The four laws of payment systems:**

| Law | Principle | Implementation |
|-----|-----------|---------------|
| 1. Idempotency | Same request, same result, always | Idempotency keys + UNIQUE constraints |
| 2. ACID | Money movement must be atomic | Database transactions, not eventual consistency |
| 3. Audit trail | Every state change recorded immutably | payment_events append-only table |
| 4. Partial failure handling | Network dies mid-payment | Reconciliation jobs, state machines |

---

## Capacity Estimation

```
Scale assumption: mid-size fintech
  Peak payments: 1,000 transactions/sec (festival sale)
  Average: 200 TPS
  Daily: ~17M transactions

Storage per transaction:
  payment record: ~500 bytes
  payment events (avg 5 events/payment): ~250 bytes × 5 = 1,250 bytes
  Total: ~1,750 bytes

Storage per year:
  17M transactions/day × 365 × 1,750 bytes
  = ~10.8 TB/year

Write amplification:
  1 payment → 1 payment row + ~5 event rows = 6 DB writes
  At 1,000 TPS = 6,000 DB writes/sec
  → Requires write-optimized PostgreSQL setup or sharding at this scale
```

---

## High-Level Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                         PAYMENT SYSTEM                               │
└──────────────────────────────────────────────────────────────────────┘

                            PAYMENT INITIATION
  ┌──────────┐    ┌────────┐    ┌──────────────────┐    ┌──────────┐
  │  Client  │───▶│  API   │───▶│  Payment Service │───▶│ PostgreSQL│
  │(mobile/  │    │Gateway │    │  (idempotency    │    │(payments +│
  │  web)    │    │(auth + │    │   check here)    │    │ events)   │
  └──────────┘    │ rate   │    └────────┬─────────┘    └──────────┘
                  │ limit) │             │
                  └────────┘             │ HTTP (sync)
                                         ▼
                              ┌──────────────────────┐
                              │   PSP (Razorpay)     │
                              │   - Create order     │
                              │   - Return payment   │
                              │     link/session     │
                              └──────────────────────┘

                            WEBHOOK PROCESSING
  ┌──────────────────────────────────────────────────────────────┐
  │  PSP Webhook Handler                                          │
  │                                                               │
  │  ┌────────┐  verify   ┌─────────────┐  publish  ┌─────────┐ │
  │  │Razorpay│──HMAC────▶│Webhook Rcvr │──────────▶│  Kafka  │ │
  │  │Webhook │  sig      │(store raw   │           │(payment │ │
  │  └────────┘           │ payload)    │           │.events) │ │
  │                       └─────────────┘           └────┬────┘ │
  └──────────────────────────────────────────────────────┼──────┘
                                                          │
                                     ┌────────────────────┤
                                     ▼                    ▼
                             ┌──────────────┐    ┌─────────────────┐
                             │Payment State │    │ Notification    │
                             │Updater       │    │ Service         │
                             │(INITIATED →  │    │ (email/SMS/push)│
                             │ SUCCESS)     │    └─────────────────┘
                             └──────────────┘

                            RECONCILIATION
  ┌───────────────────────────────────────────────────────────┐
  │  Nightly Reconciliation Job                                │
  │                                                            │
  │  PSP Settlement Report → Compare with payments table      │
  │  Discrepancies → Alert + manual review queue              │
  └───────────────────────────────────────────────────────────┘
```

---

## Idempotency — The Most Critical Concept

> [!WARNING]
> If you explain only one concept in a payment system design interview, make it idempotency. An interviewer who has built payment systems will judge everything else based on whether you get this right.

### The Problem

```
Scenario: Client sends payment initiation request
          Network timeout occurs after server processes but before response
          Client retries the request

Without idempotency:
  Request 1 → Process → Charge customer ₹500 → Response lost in network
  Request 2 → Process → Charge customer ₹500 → Response received: "Success"
  Result: Customer charged ₹1,000. This is a fraud liability.
```

### The Solution: Idempotency Keys

```
Client generates UUID before sending:
  idempotency_key = UUID.randomUUID() = "f47ac10b-58cc-4372-a567-0e02b2c3d479"

Client includes in every request:
  POST /payments
  Idempotency-Key: f47ac10b-58cc-4372-a567-0e02b2c3d479

Server behavior:
  1. Check: SELECT * FROM payment_requests WHERE idempotency_key = ?
  2. If found AND completed: return cached response (do not process again)
  3. If found AND processing: return 409 (request in flight)
  4. If not found: process payment, store result with idempotency_key
```

### Database Schema for Idempotency

```sql
CREATE TABLE payment_requests (
    idempotency_key     VARCHAR(64) PRIMARY KEY,
    request_body        JSONB NOT NULL,           -- store raw request
    response_body       JSONB,                    -- store response after completion
    status              VARCHAR(20) NOT NULL,     -- 'PROCESSING', 'COMPLETED'
    created_at          TIMESTAMP NOT NULL DEFAULT NOW(),
    completed_at        TIMESTAMP,
    -- Expire idempotency records after 24 hours (configurable)
    expires_at          TIMESTAMP NOT NULL DEFAULT NOW() + INTERVAL '24 hours'
);

CREATE INDEX idx_payment_requests_expires ON payment_requests(expires_at);
```

### Java/Spring Implementation

```java
@Service
public class PaymentService {

    @Transactional
    public PaymentResponse initiatePayment(
            String idempotencyKey, 
            PaymentRequest request) {
        
        // Step 1: Check for existing idempotent request
        Optional<PaymentRequest> existing = 
            paymentRequestRepo.findByIdempotencyKey(idempotencyKey);
        
        if (existing.isPresent()) {
            PaymentRequest req = existing.get();
            if ("COMPLETED".equals(req.getStatus())) {
                // Return cached response — do NOT process again
                log.info("Idempotent request: returning cached response for key {}", 
                    idempotencyKey);
                return objectMapper.readValue(req.getResponseBody(), PaymentResponse.class);
            }
            if ("PROCESSING".equals(req.getStatus())) {
                throw new ConflictException("Payment is already being processed");
            }
        }
        
        // Step 2: Record intent (INSERT — fails on duplicate key = race condition safety)
        PaymentRequest paymentReq = new PaymentRequest();
        paymentReq.setIdempotencyKey(idempotencyKey);
        paymentReq.setRequestBody(objectMapper.writeValueAsString(request));
        paymentReq.setStatus("PROCESSING");
        paymentRequestRepo.save(paymentReq);  // throws on duplicate key
        
        // Step 3: Create payment record
        Payment payment = createPaymentRecord(request);
        
        // Step 4: Call PSP
        RazorpayOrderResponse pspResponse = razorpayClient.createOrder(
            request.getAmount(), request.getCurrency(), payment.getId().toString()
        );
        
        // Step 5: Update payment with PSP reference
        payment.setPspOrderId(pspResponse.getOrderId());
        payment.setStatus(PaymentStatus.INITIATED);
        paymentRepo.save(payment);
        
        // Step 6: Mark idempotency record complete
        PaymentResponse response = buildResponse(payment, pspResponse);
        paymentReq.setStatus("COMPLETED");
        paymentReq.setResponseBody(objectMapper.writeValueAsString(response));
        paymentReq.setCompletedAt(Instant.now());
        paymentRequestRepo.save(paymentReq);
        
        return response;
    }
}
```

---

## Payment State Machine

```
States and valid transitions:

  ┌───────────┐
  │ INITIATED │ ← Payment created, Razorpay order ID assigned
  └─────┬─────┘
        │ User lands on Razorpay checkout
        ▼
  ┌────────────┐
  │ PROCESSING │ ← User entered card details, PSP processing
  └─────┬──────┘
        │
   ┌────┴────┐
   ▼         ▼
┌──────┐  ┌────────┐
│FAILED│  │SUCCESS │
└──────┘  └────┬───┘
               │ refund requested
               ▼
        ┌────────────────┐
        │REFUND_INITIATED│
        └────────┬───────┘
                 │
          ┌──────┴──────┐
          ▼             ▼
    ┌──────────┐  ┌──────────────┐
    │ REFUNDED │  │REFUND_FAILED │
    └──────────┘  └──────────────┘

Invalid transitions (must be rejected):
  SUCCESS → PROCESSING (cannot go backward)
  REFUNDED → SUCCESS (cannot un-refund)
  FAILED → SUCCESS (cannot succeed after failure — new payment required)
```

### State Transition with Optimistic Locking

```java
@Entity
public class Payment {
    @Id private Long id;
    
    @Enumerated(EnumType.STRING)
    private PaymentStatus status;
    
    @Version  // Optimistic locking — prevents concurrent state changes
    private Long version;
    
    // ... other fields
}

@Transactional
public void transitionToSuccess(Long paymentId, String pspTransactionId) {
    Payment payment = paymentRepo.findById(paymentId)
        .orElseThrow(() -> new PaymentNotFoundException(paymentId));
    
    // Validate transition
    if (payment.getStatus() != PaymentStatus.PROCESSING) {
        throw new InvalidStateTransitionException(
            payment.getStatus(), PaymentStatus.SUCCESS);
    }
    
    payment.setStatus(PaymentStatus.SUCCESS);
    payment.setPspTransactionId(pspTransactionId);
    payment.setCompletedAt(Instant.now());
    
    // @Version ensures no concurrent modification — throws OptimisticLockException
    // if another thread changed this record simultaneously
    paymentRepo.save(payment);
    
    // Publish immutable event
    eventPublisher.publish(new PaymentSucceededEvent(paymentId, pspTransactionId));
}
```

---

## Database Design

```sql
-- Core payments table
CREATE TABLE payments (
    id                  BIGINT PRIMARY KEY,           -- Snowflake ID
    idempotency_key     VARCHAR(64) UNIQUE NOT NULL,
    user_id             BIGINT NOT NULL,
    order_id            BIGINT NOT NULL,
    amount              DECIMAL(12, 2) NOT NULL,      -- never use FLOAT for money
    currency            CHAR(3) NOT NULL DEFAULT 'INR',
    status              VARCHAR(30) NOT NULL,
    psp_order_id        VARCHAR(100),                  -- Razorpay order_id
    psp_transaction_id  VARCHAR(100),                  -- Razorpay payment_id (on success)
    failure_reason      TEXT,
    created_at          TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMP NOT NULL DEFAULT NOW(),
    completed_at        TIMESTAMP,
    version             BIGINT NOT NULL DEFAULT 0      -- optimistic lock
);

-- Immutable audit log — append-only, never update
CREATE TABLE payment_events (
    id              BIGSERIAL PRIMARY KEY,
    payment_id      BIGINT NOT NULL REFERENCES payments(id),
    event_type      VARCHAR(50) NOT NULL,   -- 'PAYMENT_INITIATED', 'PSP_SUCCESS', etc.
    previous_status VARCHAR(30),
    new_status      VARCHAR(30),
    payload         JSONB,                  -- raw PSP response or internal data
    created_at      TIMESTAMP NOT NULL DEFAULT NOW(),
    created_by      VARCHAR(100)            -- user or service name
);

-- Refunds as first-class entities
CREATE TABLE refunds (
    id                  BIGINT PRIMARY KEY,
    payment_id          BIGINT NOT NULL REFERENCES payments(id),
    amount              DECIMAL(12, 2) NOT NULL,
    reason              TEXT,
    status              VARCHAR(30) NOT NULL,
    psp_refund_id       VARCHAR(100),
    created_at          TIMESTAMP NOT NULL DEFAULT NOW(),
    completed_at        TIMESTAMP
);

-- CRITICAL: never store raw card numbers, CVV, or full PANs
-- Store only masked card (last 4 digits) after PSP tokenization
CREATE TABLE payment_methods (
    id          BIGINT PRIMARY KEY,
    user_id     BIGINT NOT NULL,
    type        VARCHAR(20),           -- 'card', 'upi', 'netbanking'
    token       VARCHAR(200),          -- PSP-issued token (not raw card data)
    masked_card VARCHAR(20),           -- '****1234'
    card_brand  VARCHAR(20),           -- 'visa', 'mastercard'
    is_default  BOOLEAN DEFAULT FALSE
);
```

> [!WARNING]
> Never use `FLOAT` or `DOUBLE` for monetary amounts. Use `DECIMAL(12, 2)` in SQL or `BigDecimal` in Java. Floating-point arithmetic introduces rounding errors. `0.1 + 0.2 = 0.30000000000000004` in IEEE 754. In payments, that rounding error is money.

---

## Webhook Handling

### The Webhook Flow

```
PSP (Razorpay)                     Your System
     │
     │ POST /webhooks/razorpay
     │ Headers:
     │   X-Razorpay-Signature: <HMAC-SHA256>
     │ Body: {event, payment_id, status, ...}
     │
     ▼
┌──────────────────────┐
│  Webhook Receiver     │
│  1. Verify signature  │──── fail → 401 Unauthorized
│  2. Store raw payload │──── to webhook_events table
│  3. Return 200 OK     │──── MUST respond quickly (< 5s)
└──────────┬───────────┘
           │ publish
           ▼
    ┌─────────────┐
    │ Kafka Topic │
    │payment.     │
    │webhooks     │
    └──────┬──────┘
           │ async consume
           ▼
┌────────────────────────┐
│ Webhook Processor      │
│ 1. Deduplicate         │ ← check webhook_events for processed flag
│ 2. Validate state      │ ← must be valid transition
│ 3. Update payment      │ ← with optimistic lock
│ 4. Publish domain event│ ← PaymentSucceededEvent
└────────────────────────┘
```

### HMAC Signature Verification

```java
@PostMapping("/webhooks/razorpay")
public ResponseEntity<Void> receiveWebhook(
        @RequestHeader("X-Razorpay-Signature") String signature,
        @RequestBody String payload) {
    
    // Step 1: Verify HMAC signature BEFORE processing anything
    String expectedSignature = hmacSha256(payload, razorpayWebhookSecret);
    if (!MessageDigest.isEqual(
            expectedSignature.getBytes(), 
            signature.getBytes())) {
        log.warn("Invalid webhook signature");
        return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
    }
    
    // Step 2: Store raw payload immediately (for replay/debugging)
    WebhookEvent event = new WebhookEvent();
    event.setPayload(payload);
    event.setProcessed(false);
    event.setReceivedAt(Instant.now());
    webhookEventRepo.save(event);
    
    // Step 3: Return 200 FAST — PSP will retry if response is slow or non-2xx
    kafkaTemplate.send("payment.webhooks", payload);
    
    return ResponseEntity.ok().build();
}

private String hmacSha256(String data, String secret) {
    try {
        Mac mac = Mac.getInstance("HmacSHA256");
        mac.init(new SecretKeySpec(secret.getBytes(), "HmacSHA256"));
        return Hex.encodeHexString(mac.doFinal(data.getBytes()));
    } catch (Exception e) {
        throw new RuntimeException("HMAC computation failed", e);
    }
}
```

### Exactly-Once Webhook Processing

```java
@KafkaListener(topics = "payment.webhooks")
@Transactional
public void processWebhook(String rawPayload) {
    WebhookEvent event = parsePayload(rawPayload);
    
    // Idempotency: check if already processed
    boolean alreadyProcessed = webhookEventRepo
        .existsByPspEventIdAndProcessed(event.getPspEventId(), true);
    
    if (alreadyProcessed) {
        log.info("Duplicate webhook ignored: {}", event.getPspEventId());
        return;
    }
    
    // Process the state transition
    paymentService.processWebhookEvent(event);
    
    // Mark as processed
    webhookEventRepo.markProcessed(event.getPspEventId());
}
```

---

## Handling Network Failures

### The Partial Failure Problem

```
Timeline of disaster:
  T=0ms:   Payment INITIATED, saved to DB
  T=100ms: PSP call succeeds, Razorpay charges the user
  T=150ms: Network dies between Razorpay and your server
  T=200ms: Your server receives no response
  T=201ms: Your code throws ConnectTimeoutException
  T=202ms: Payment status in your DB: still INITIATED

Now you have:
  - User was charged (Razorpay confirmed debit)
  - Your system thinks payment is pending
  - If user retries: you might charge again
```

### Resolution: Background Reconciliation

```java
@Scheduled(fixedDelay = 60_000)  // Run every 60 seconds
@Transactional
public void reconcileStuckPayments() {
    // Find payments stuck in PROCESSING for more than 5 minutes
    List<Payment> stuckPayments = paymentRepo.findByStatusAndCreatedAtBefore(
        PaymentStatus.PROCESSING,
        Instant.now().minus(5, ChronoUnit.MINUTES)
    );
    
    for (Payment payment : stuckPayments) {
        try {
            // Query Razorpay for actual status
            RazorpayPayment pspStatus = razorpayClient.fetchOrderPayments(
                payment.getPspOrderId()
            );
            
            if (pspStatus.isCapture()) {
                // PSP charged the user; we missed the webhook
                paymentService.transitionToSuccess(
                    payment.getId(), pspStatus.getPaymentId()
                );
                log.warn("Reconciled missed success: paymentId={}", payment.getId());
            } else if (pspStatus.isFailed()) {
                paymentService.transitionToFailed(payment.getId(), "PSP reported failure");
            }
            // If still pending at PSP: leave in PROCESSING, check again next cycle
            
        } catch (Exception e) {
            log.error("Reconciliation failed for payment {}: {}", payment.getId(), e.getMessage());
        }
    }
}
```

---

## Refund Design

```
Refund is modeled as a reverse payment — not an update to the original payment.

┌─────────────────────────────────────────────────────────┐
│ Refund flow                                              │
│                                                          │
│  POST /payments/{id}/refunds                            │
│  Body: { amount: 500, reason: "customer_request" }      │
│                                                          │
│  1. Validate: original payment is SUCCESS               │
│  2. Validate: refund amount ≤ remaining refundable amt  │
│  3. Create refund record (INITIATED)                    │
│  4. Call Razorpay refund API                           │
│  5. Store psp_refund_id                                 │
│  6. Webhook updates refund status → REFUNDED            │
└─────────────────────────────────────────────────────────┘

Partial refunds:
  Track total_refunded_amount on payment record
  Allow multiple refunds until total = original amount

Refund idempotency:
  Same idempotency_key per refund request
  (client generates UUID for each refund attempt)
```

---

## Security

### PCI DSS Compliance

> [!WARNING]
> You must never store raw card numbers, CVV codes, or full magnetic stripe data on your servers. This is a PCI DSS violation and a criminal liability. The PSP (Razorpay/Stripe) handles card data. Your system receives only tokens.

| Data | What you store | What you never store |
|------|---------------|---------------------|
| Card number | Last 4 digits only (`****1234`) | Full PAN |
| CVV | Nothing | CVV/CVC |
| Expiry | Nothing (in some compliance levels) | Month/Year |
| Card holder name | Yes (optional) | — |
| PSP token | Yes — use this for recurring charges | — |

### Sensitive Data Handling

```java
// CORRECT: use BigDecimal for amounts
BigDecimal amount = new BigDecimal("499.00");

// CORRECT: mask card data before logging
String maskedCard = "****" + cardNumber.substring(cardNumber.length() - 4);
log.info("Payment initiated for card ending in {}", maskedCard);

// CORRECT: never log raw request bodies that contain payment data
// Use structured logging with explicit field selection

// CORRECT: encrypt sensitive fields at rest
@Column(name = "bank_account_number")
@Convert(converter = EncryptedStringConverter.class)
private String bankAccountNumber;
```

---

## Reconciliation

### Nightly Reconciliation Architecture

```
Daily at 2 AM:
  1. Download PSP settlement file (CSV/API)
  2. Parse: {psp_transaction_id, amount, status, settlement_date}
  3. Join with payments table
  4. Categorize discrepancies:

  ┌────────────────────────────────────────────────────────────┐
  │  DISCREPANCY TYPES                                          │
  │                                                             │
  │  Type A: Your DB = SUCCESS, PSP = no record                │
  │          → Ghost payment, investigate immediately           │
  │                                                             │
  │  Type B: PSP = SUCCESS, Your DB = PROCESSING               │
  │          → Missed webhook, auto-reconcile to SUCCESS        │
  │                                                             │
  │  Type C: Amount mismatch                                    │
  │          → Raise alert, manual review required             │
  │                                                             │
  │  Type D: Your DB = REFUNDED, PSP = not refunded            │
  │          → Refund API call may have failed, retry          │
  └────────────────────────────────────────────────────────────┘
```

---

## How to Frame This in Your Interview

> [!TIP]
> You have built this. Use first-person. Interviewers can tell the difference between "I've read about this" and "I've debugged this at 2 AM."

**Opening (when asked to design a payment system):**

"I've actually built the payment integration at my current company using Razorpay. Let me walk you through what we built and the specific problems we ran into.

The two most important things I learned in production are: first, idempotency is not optional — we had an incident early on where a network timeout caused a duplicate charge, and that was a painful lesson. Second, you need an immutable event log for every state change — not just the current status, but the full history. That saved us multiple times during reconciliation."

**Key points to emphasize:**
- Idempotency key pattern (UUID from client, UNIQUE constraint server-side)
- State machine with optimistic locking (show you understand concurrent access)
- Webhook signature verification (shows security awareness)
- Reconciliation (shows production operations thinking)
- BigDecimal for amounts, never float (shows financial engineering maturity)

---

## Interview Q&A

**Q: How do you prevent a user from being charged twice?**

A: Three layers. First, client-side: generate a UUID idempotency key before the first request and reuse it on every retry. Second, server-side: INSERT the idempotency key with UNIQUE constraint before calling the PSP — if the INSERT fails (duplicate key), return the cached response. Third, database-level: the payment record has the PSP transaction ID stored; if we somehow create two payment records, the reconciliation job detects the duplicate charge and triggers a refund.

---

**Q: What happens if the PSP call succeeds but your DB write fails?**

A: This is the partial failure scenario. The PSP has charged the customer; we have no record of it. This is why reconciliation is critical. Our background job polls Razorpay every 5 minutes for payments stuck in PROCESSING state and reconciles the actual status. The user might see a delayed confirmation, but they are never incorrectly charged or silently failed.

---

**Q: How do you handle Razorpay's webhook retries?**

A: Razorpay retries webhooks up to 5 times if they don't receive a 200 response. We handle this by: (1) storing every webhook event with its PSP event ID in `webhook_events` table before processing, (2) checking for existence before processing — if already processed, return 200 immediately without reprocessing. This gives us exactly-once processing semantics with at-least-once delivery.

---

**Q: How would you scale the payment service to 10,000 TPS?**

A: At 10K TPS, the database becomes the bottleneck. I'd address this in order: (1) Connection pooling via HikariCP (don't default-configure this — tune max pool size to match DB connections), (2) Read replicas for status queries and reporting — writes stay on primary, (3) Separate the write path (payment initiation) from the read path (status, analytics), (4) If 10K TPS write is truly needed, shard payments by user_id or payment_id — but this is extreme, and most payment platforms don't reach this on a single service.

---

**Q: What does your payments table look like for supporting multiple currencies?**

A: The `amount` field stores the value in the smallest denomination (paise for INR, cents for USD — no decimals, just integers). A separate `currency` field stores the ISO 4217 code. This avoids decimal handling entirely. Razorpay uses this approach: ₹100 is stored as `10000` (paise). The display layer handles conversion. This is more correct than `DECIMAL(12,2)` because different currencies have different decimal places (JPY has 0 decimal places; KWD has 3).

---

**Q: How do you implement partial refunds?**

A: Refunds are stored as separate records in the `refunds` table referencing the original payment. The payment record has a `refunded_amount` running total. Each refund request validates: `new_refund_amount + refunded_amount ≤ original_amount`. The PSP refund API is called with the partial amount. Multiple partial refunds are allowed until the total equals the original. Full idempotency applies to each individual refund request.

---

**Q: How do you handle a scenario where the refund API call to Razorpay fails?**

A: Retry with exponential backoff (3 attempts over ~30 seconds). If all retries fail, the refund record stays in `REFUND_FAILED` state. A background job retries failed refunds every hour for up to 24 hours. After 24 hours of failure, it escalates to an operations alert. The customer sees "refund in progress" during this window, not an error message.

---

**Q: What would you do differently if you had to handle international payments with compliance across multiple countries?**

A: (1) Currency: store amounts in the smallest denomination of each currency to avoid decimal issues. (2) PCI DSS level: at scale, Level 1 PCI DSS certification — quarterly external audits, network segmentation. (3) GDPR: right to erasure for EU customers, but payment data has regulatory retention requirements — anonymize PII fields while retaining financial data. (4) Licensing: payments in different countries require local money transmitter licenses or banking partners. (5) FX rates: store the rate at transaction time, not just currencies, for reconciliation accuracy.

---

## Revision Cheatsheet

```
PAYMENT SYSTEM — KEY DECISIONS

Idempotency:  UUID from client → UNIQUE constraint in DB
              Check before processing → return cached on duplicate
              
State machine: INITIATED → PROCESSING → SUCCESS/FAILED
               Optimistic locking (@Version) prevents concurrent transitions
               
Audit trail:  payment_events table — append only, never update
              Every state change = 1 event row
              
Webhooks:     HMAC verify first → store raw → return 200 fast
              Process asynchronously via Kafka
              Deduplicate by psp_event_id
              
Reconciliation: Background job, poll PSP for stuck payments
                Nightly batch reconciliation with settlement file
                
Money types:  DECIMAL(12,2) in SQL, BigDecimal in Java
              Never FLOAT — rounding errors are fraud

PCI DSS:      Never store raw card data
              PSP tokenizes; you store token + last 4 digits

CRITICAL TRADEOFFS
  Sync vs Async:     Payment initiation must be sync (user waiting)
                     Webhook processing must be async (fast return to PSP)
  
  Consistency:       Strong — payments need ACID, not eventual
  
  At-least-once vs   Exactly-once for payment processing
  Exactly-once:      Idempotency keys solve this

YOUR PRODUCTION EXPERIENCE BULLETS
  - Idempotency incident: network timeout caused duplicate charge
  - Fixed with UUID idempotency keys + UNIQUE constraint
  - Webhook handling: signature verification + async Kafka processing
  - Reconciliation job: catches missed webhooks nightly
  - State machine: optimistic locking prevents concurrent status changes
```

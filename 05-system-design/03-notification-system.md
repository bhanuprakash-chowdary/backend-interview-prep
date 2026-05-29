# Notification System Design

> [!NOTE]
> Notification systems are asked in almost every senior backend interview because they test breadth: async architecture, Kafka, multi-channel delivery, rate limiting, scheduling, and reliability — all in one design. The key is to show you can reason about each channel's constraints independently.

---

## Requirements Gathering

### Functional Requirements
- Send notifications via multiple channels: email, SMS, push (mobile), in-app
- Template-based notifications with dynamic variable substitution
- Scheduled delivery (send at specific time, or delay by N minutes)
- Time-zone aware scheduling (deliver at 9 AM in user's local time)
- Priority levels (critical OTP vs. marketing newsletter)
- Multi-language support (i18n)
- User notification preferences (opt-in/out per channel)

### Non-Functional Requirements
- Scale: 100M notifications/day across all channels
- Latency: OTP SMS must be delivered < 5 seconds end-to-end
- Latency: Marketing emails acceptable within 30 minutes of scheduled time
- Availability: 99.9% for critical channels (SMS OTP), 99% for marketing
- At-least-once delivery (with deduplication on consumer side)
- Zero duplicate sends to users (dedup within 24-hour window)

**Clarifying questions to ask:**
- "What's the split by channel? (Email vs SMS vs Push)"
- "Are OTPs considered critical tier or same as everything else?"
- "Does 'scheduled' mean exact-second precision or approximate?"
- "Is there a global suppression list (unsubscribes)?"

---

## Capacity Estimation

```
100M notifications/day breakdown (assume):
  Email:    50M/day  = ~580/sec
  Push:     30M/day  = ~347/sec
  SMS:      15M/day  = ~174/sec
  In-app:   5M/day   = ~58/sec
  Total:               ~1,159/sec average, ~3.5K/sec peak

Kafka throughput needed:
  Each notification event: ~2 KB payload
  3,500/sec × 2 KB = ~7 MB/sec → trivial for Kafka (handles GB/sec)

Storage:
  Notification log (audit): 100M × 500 bytes × 90 days retention
  = 4.5 TB (manageable on distributed storage)
  
Provider API costs are the real limit — not our infrastructure:
  Twilio SMS: ~$0.0079/message × 15M = ~$118K/month
  (This is why rate limiting per user matters — you pay per send)
```

---

## High-Level Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                      NOTIFICATION SYSTEM                             │
└──────────────────────────────────────────────────────────────────────┘

INGESTION LAYER
  ┌──────────────┐    ┌─────────────────────────────────────────────┐
  │  Any Service │    │         Notification API Service            │
  │  (Order,     │───▶│  POST /notifications/send                   │
  │   Payment,   │    │  {userId, templateId, channel, vars, time}  │
  │   Auth...)   │    └──────────────────┬──────────────────────────┘
  └──────────────┘                       │
                                         │ Validate + enrich
                                         │ (user prefs, suppress list)
                                         ▼
                              ┌──────────────────────┐
                              │  User Preferences    │
                              │  Service             │
                              │  (opted out? → drop) │
                              └──────────┬───────────┘
                                         │
                                         ▼
                              ┌──────────────────────────────────┐
                              │         Kafka                     │
                              │                                   │
                              │  notifications.email   (50M/day) │
                              │  notifications.sms     (15M/day) │
                              │  notifications.push    (30M/day) │
                              │  notifications.inapp   (5M/day)  │
                              │  notifications.scheduled         │
                              └──────────────────────────────────┘

PROCESSING LAYER
        │              │               │               │
        ▼              ▼               ▼               ▼
  ┌──────────┐  ┌────────────┐  ┌──────────┐  ┌────────────┐
  │  Email   │  │    SMS     │  │  Push    │  │  In-App    │
  │ Consumer │  │  Consumer  │  │ Consumer │  │  Consumer  │
  └────┬─────┘  └─────┬──────┘  └────┬─────┘  └─────┬──────┘
       │               │              │               │
       ▼               ▼              ▼               ▼
  ┌────────┐     ┌─────────┐   ┌──────────┐   ┌───────────┐
  │  SES / │     │ Twilio/ │   │ FCM /    │   │ WebSocket │
  │SendGrid│     │  Exotel │   │  APNs    │   │   / SSE   │
  └────────┘     └─────────┘   └──────────┘   └───────────┘

STORAGE LAYER
  ┌──────────────────────────────────────────────────────────┐
  │  PostgreSQL: notification_log, templates, user_prefs     │
  │  Redis: deduplication keys, rate limit counters          │
  │  S3: email attachment storage                            │
  └──────────────────────────────────────────────────────────┘
```

---

## Why Kafka: The Architectural Justification

> [!NOTE]
> Do NOT just say "use Kafka for async." Explain WHY Kafka specifically, not just "a message queue."

| Requirement | How Kafka Satisfies It |
|------------|----------------------|
| Independent scaling per channel | Separate Kafka topics; email consumer scales independently of SMS consumer |
| Backpressure | Email consumer can pause without affecting SMS consumer (consumer groups per channel) |
| Replay for debugging | Failed delivery → retain event in Kafka → replay from offset to resend |
| Multiple consumers | Notification log writer AND channel processor can both consume the same event |
| Priority queues | Separate topics for HIGH/LOW priority; consumer priority configured |
| Ordered delivery per user | Partition by `user_id` → all notifications for a user on same partition |

**Kafka vs RabbitMQ for this use case:**

| Factor | Kafka | RabbitMQ |
|--------|-------|---------|
| Throughput | Millions/sec | ~50K/sec |
| Message retention | Days/weeks (configurable) | Until consumed |
| Replay capability | Yes — seek to any offset | No — consumed = gone |
| Consumer independence | Yes — each consumer group has own offset | No — routing is complex |
| Multi-consumer | Yes — fan-out by consumer groups | Exchange-based, more config |
| Operational complexity | Higher | Lower |
| **Verdict** | **100M/day → Kafka** | Use for simpler routing needs |

---

## Channel-Specific Design

### Email — SES / SendGrid

```
Consumer processes email notification event:
  1. Fetch template from cache (Redis) by template_id
  2. Substitute variables: "Hello {{first_name}}" → "Hello Rahul"
  3. Check suppression list (unsubscribes, bounces)
  4. Call SES/SendGrid API
  5. Store delivery status in notification_log

SendGrid considerations:
  - Rate limit: 600 emails/sec on standard plan
  - Bounce handling: webhook from SendGrid → mark address as bounced → suppress future
  - Unsubscribe link: one-click unsubscribe required (2024 Gmail requirements)
  - Dedicated IP vs shared IP: dedicated for transactional, shared for marketing
```

### SMS — Twilio / Exotel

```
Critical constraints:
  - OTP delivery: must be < 5 seconds (user is waiting, staring at phone)
  - DND (Do Not Disturb) hours: TRAI regulations in India prohibit promotional
    SMS between 9 PM and 9 AM → check time before sending
  - SMS encoding: ASCII = 160 chars/message, Unicode = 70 chars
    Messages over limit split into multi-part → multiple billing events
  - Transactional vs Promotional sender ID: different registration paths in India

Priority for OTP:
  Separate high-priority Kafka topic: notifications.sms.otp
  Consumer dedicated to OTP only: smaller, faster, fewer features
  Direct Twilio API call: skip batch optimizations
  SLA: < 3 seconds from event publish to Twilio API call
```

### Push Notifications — FCM / APNs

```
Android: FCM (Firebase Cloud Messaging)
iOS: APNs (Apple Push Notification Service)

Challenges:
  Token management:
    - FCM device tokens expire and rotate
    - App must refresh token and call your registration API
    - Store token per user per device (user can have multiple devices)
    - Handle token refresh: FCM returns new token in response → update DB
    
  Notification payload:
    - FCM: data payload (background) vs notification payload (system tray)
    - APNs: max 4 KB payload
    - Rich notifications: image URL in payload (client downloads)

  Background delivery:
    - If app in background: system tray notification
    - If phone off: FCM queues for 4 weeks (configurable TTL)
    - Collapsible notifications: use collapse_key to replace older notification
      (e.g., "5 new messages" replaces "4 new messages")
```

### In-App Notifications — WebSocket / SSE

```
Two delivery mechanisms:

WebSocket (bidirectional):
  Best for: chat, real-time dashboards, gaming
  Spring: @EnableWebSocketMessageBroker with STOMP
  
SSE (Server-Sent Events, unidirectional):
  Best for: notification feeds, live updates
  Spring: SseEmitter
  Pros: simpler, works over HTTP/1.1, auto-reconnect in browser

Architecture for in-app:
  User connected → store {userId: sessionId} in Redis
  New notification → Kafka consumer checks Redis for active session
  If online: push directly via WebSocket/SSE
  If offline: store in notification_inbox table → deliver on next login
```

---

## Template Engine

### Template Storage and Rendering

```sql
CREATE TABLE notification_templates (
    id          BIGINT PRIMARY KEY,
    template_id VARCHAR(100) UNIQUE NOT NULL,  -- 'payment_success_email'
    channel     VARCHAR(20) NOT NULL,           -- 'EMAIL', 'SMS', 'PUSH'
    language    VARCHAR(10) NOT NULL DEFAULT 'en',
    subject     VARCHAR(255),                   -- for emails
    body        TEXT NOT NULL,                  -- template with {{variables}}
    version     INT NOT NULL DEFAULT 1,
    is_active   BOOLEAN DEFAULT TRUE,
    created_at  TIMESTAMP DEFAULT NOW()
);

-- Multi-language: same template_id, different language rows
INSERT INTO notification_templates VALUES
  (1, 'payment_success', 'EMAIL', 'en', 
   'Payment Successful', 
   'Hi {{first_name}}, your payment of ₹{{amount}} was successful. Order: {{order_id}}'),
  (2, 'payment_success', 'EMAIL', 'hi',
   'भुगतान सफल',
   'नमस्ते {{first_name}}, आपका ₹{{amount}} का भुगतान सफल रहा।');
```

### Variable Substitution

```java
public String renderTemplate(String template, Map<String, String> vars) {
    // Simple Mustache-style rendering
    // For complex logic: use Freemarker or Pebble template engine
    for (Map.Entry<String, String> entry : vars.entrySet()) {
        template = template.replace("{{" + entry.getKey() + "}}", 
            HtmlUtils.htmlEscape(entry.getValue()));  // prevent XSS in email HTML
    }
    return template;
}
```

> [!WARNING]
> Always escape template variables before inserting into HTML email bodies. An unescaped `{{first_name}}` set to `<script>alert('xss')</script>` by a malicious user becomes an email XSS attack.

---

## Delivery Guarantees and Deduplication

### At-Least-Once with Deduplication

```
Kafka gives at-least-once delivery by default:
  - Consumer commits offset AFTER successful processing
  - If consumer crashes after sending but before commit: event redelivered
  - Result: notification potentially sent twice

Deduplication strategy:
  Before calling provider API:
    key = "{notification_id}:{channel}"
    IF Redis.SET(key, "sent", NX, EX 86400)  // SET if Not eXists, 24-hour TTL
      → proceed with send
    ELSE
      → already sent, skip (log for debugging)
    
  notification_id must be deterministic (not random UUID per attempt)
  Use idempotency_key from the original request
```

---

## Rate Limiting Per User

```
Problem: Marketing campaigns can send 10 notifications/hour to a user → spam
Solution: Per-user notification budget per channel per time window

Rate limit rules (example):
  Email:    max 5/day, max 30/week, max 100/month
  SMS:      max 10/day (DLT registered in India limits this anyway)
  Push:     max 20/day
  In-app:   no hard limit (ephemeral, user can dismiss)

Redis implementation:
  Key: ratelimit:notif:{userId}:{channel}:{YYYY-MM-DD}
  INCR → if result > limit → drop notification, log to suppressed_notifications
  TTL: 86400 seconds (auto-expire daily counter)

Global suppression list:
  users who unsubscribed from all emails → check before processing
  users on DND for SMS → check local time before SMS
```

---

## Scheduling — Time-Zone Aware Delivery

```
Use case: "Send promotional email at 10 AM user's local time"

Challenge: Users are in different time zones
           If we send "at 10 AM UTC" → 3:30 PM in India, 2 AM in California

Implementation:
  1. Store scheduled_at in UTC in DB: 
     user.timezone = "Asia/Kolkata" (UTC+5:30)
     Desired delivery: 10:00 AM IST
     Stored as: 04:30 UTC

  2. Scheduler runs every minute:
     SELECT * FROM scheduled_notifications
     WHERE scheduled_at <= NOW()
     AND status = 'PENDING'
     LIMIT 10000;
     
     Publish to Kafka → channel workers pick up

  3. Distribute scheduler across instances:
     Use distributed lock (Redis SETNX) to prevent duplicate scheduling
     Only one instance runs the scheduler at a time

Delayed notifications (send in N minutes):
  scheduled_at = NOW() + INTERVAL '30 minutes'
  Same scheduler picks it up

Recurring notifications:
  Cron expression stored: "0 9 * * 1" (every Monday at 9 AM)
  Separate recurring_notifications table
  Scheduler generates next-instance on each fire
```

---

## Priority Queues

```
Kafka topics by priority:

HIGH (OTP, security alerts, password reset):
  Topic: notifications.sms.critical
  Partitions: 50 (more parallelism)
  Consumer: dedicated high-priority consumer group
  Processing SLA: < 2 seconds end-to-end

MEDIUM (order confirmations, delivery updates):
  Topic: notifications.transactional
  Partitions: 20
  Consumer SLA: < 30 seconds

LOW (marketing, promotions, newsletters):
  Topic: notifications.marketing
  Partitions: 10
  Consumer SLA: < 30 minutes (batch-friendly)

Consumer priority handling:
  If consumers share a worker pool, use weighted consumption:
    Process 10 HIGH events before 3 MEDIUM events before 1 LOW event
    
  Better: separate consumer groups running on separate pods
    HPA scales marketing consumers down during low traffic
    Critical consumer pod count always maintained at minimum 5
```

---

## Failure Handling and DLQ

### Retry Strategy

```
Provider API call failures:
  Retry 1: immediately
  Retry 2: 30 seconds later
  Retry 3: 5 minutes later
  Retry 4: 30 minutes later (LOW priority only)
  Retry 5: give up → move to DLQ

Dead Letter Queue:
  Kafka topic: notifications.dlq
  Contains: original event + error metadata + attempt count
  
  DLQ processor:
    Alert on-call if DLQ depth > 1000 (critical tier)
    Alert on-call if DLQ depth > 100K (marketing tier)
    Manual replay tool: select events, fix config, replay from DLQ

Provider failover:
  Primary: SendGrid, Secondary: SES
  If SendGrid returns 500 three times: failover to SES for next 5 minutes
  (Circuit breaker per provider)
```

### Notification Status Tracking

```sql
CREATE TABLE notification_log (
    id              BIGSERIAL PRIMARY KEY,
    notification_id VARCHAR(64) NOT NULL,   -- idempotency key
    user_id         BIGINT NOT NULL,
    channel         VARCHAR(20) NOT NULL,
    template_id     VARCHAR(100),
    status          VARCHAR(30) NOT NULL,   -- PENDING, SENT, DELIVERED, FAILED, SUPPRESSED
    provider        VARCHAR(50),            -- 'sendgrid', 'twilio', etc.
    provider_msg_id VARCHAR(200),           -- provider's message ID for tracking
    error_message   TEXT,
    attempt_count   INT DEFAULT 0,
    created_at      TIMESTAMP DEFAULT NOW(),
    sent_at         TIMESTAMP,
    delivered_at    TIMESTAMP              -- from delivery webhook
);
```

---

## Interview Q&A

**Q: Why not use a single Kafka topic for all notifications?**

A: Three reasons. First, slow email consumers would block SMS consumers if they share a topic — a spike in marketing emails delays OTP SMS delivery. Second, independent scaling: email needs 10 consumers, SMS needs 3; separate topics enable this. Third, priority handling: a Kafka consumer reads from topics as a stream and cannot prioritize within a topic. Separate topics let us assign more consumer capacity to high-priority channels.

---

**Q: How do you handle phone number format changes when a user switches countries?**

A: Store phone numbers in E.164 format (`+919876543210`) — international standard. Detect country from the `+` prefix to route to the correct Twilio number pool or country-specific provider. When user updates their number, validate E.164 format, check if it's reachable (Twilio Lookup API), update DB, invalidate old number from active campaigns.

---

**Q: What happens if FCM token is expired when we try to send a push notification?**

A: FCM returns a specific error: `registration-token-not-registered` or `invalid-argument`. On this error: (1) Mark the device token as invalid in our `device_tokens` table, (2) Log the failure to `notification_log`, (3) Optionally send fallback via email if user has email registered. The user will get a new FCM token on their next app launch and register it via our token refresh API.

---

**Q: How do you ensure a user who unsubscribed from marketing emails never gets one?**

A: Suppression list stored in PostgreSQL, cached in Redis for fast lookup. Before any email is sent: check Redis `SGET suppressions:email:{userId}` — if present, drop the notification and log as SUPPRESSED. The Kafka consumer checks this before calling SendGrid. Even if a marketing campaign is already in Kafka, the consumer-side check prevents delivery to unsubscribed users.

---

**Q: How would you implement "smart delivery" — send at the time when the user is most likely to open the email?**

A: This is an ML feature layered on top of the base system. (1) Track email open timestamps per user in a `user_engagement_events` table. (2) Train a simple model: for each user, what hour/day-of-week has highest open rate? (3) At scheduling time: API accepts desired delivery window + user preferences flag. (4) The scheduling service queries the recommendation service for optimal delivery time per user. (5) Creates one scheduled_notification per user with their personalized `scheduled_at`. This is how Mailchimp's Send Time Optimization works.

---

**Q: How do you prevent your notification system from being used for spam by internal teams?**

A: Rate limiting at the API level per calling service. Each service (marketing, product, engineering) has an API key with a daily notification budget. Exceeded budget → 429. Budget configured per service, reviewed monthly. Any campaign sending > 10M notifications requires explicit approval workflow via a campaign management service. This also prevents accidental infinite-loop bugs from spamming all users.

---

## Revision Cheatsheet

```
NOTIFICATION SYSTEM — KEY DECISIONS

Architecture:  API → validate → Kafka → channel-specific consumers → providers
               Separate topics per channel (email/sms/push/inapp)
               Separate topics per priority (critical/transactional/marketing)

Kafka choice:  100M/day → at-least-once delivery, replay for debugging,
               independent consumer scaling, fan-out to multiple consumers

Deduplication: Redis SETNX before provider call, 24-hour window
               Prevents at-least-once from becoming double-send

Rate limit:    Per-user, per-channel, daily/weekly/monthly counters in Redis
               Check before publishing to Kafka (cheaper than processing + discarding)

Scheduling:    Store in UTC, compute from user's stored timezone
               Scheduler polls DB every minute, distributes via Kafka
               Redis distributed lock prevents duplicate scheduling

Priority:      Separate Kafka topics, separate consumer groups per tier
               OTP: dedicated pods, SLA < 5 seconds
               Marketing: batch-friendly, 30-minute SLA acceptable

Failure:       Retry 3–4 times with backoff → DLQ → alert
               Circuit breaker per provider (SendGrid down → failover to SES)

CHANNEL SPECIFICS
  Email: bounce handling, unsubscribe, HTML template rendering
  SMS: DND hours, E.164 format, OTP via dedicated high-pri topic
  Push: FCM token rotation, collapse key for stale notifications
  In-app: WebSocket/SSE, offline inbox for disconnected users

SCALE NUMBERS
  100M notifications/day = 1,159 avg RPS, 3.5K peak RPS
  Kafka: handles easily (trivial vs Kafka capacity)
  Provider API limits: the real constraint — use pooling + failover
```

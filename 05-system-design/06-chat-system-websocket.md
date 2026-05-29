# Chat System with WebSockets — System Design

> This is the question you should dominate given your WebSocket production experience. Most candidates describe WebSocket at a textbook level. You'll go deeper: STOMP protocol, cross-server routing, fan-out tradeoffs, presence at scale, and Cassandra schema design. This is the question to demonstrate senior-level architecture thinking.

---

## 1. Requirements Definition

### Functional Requirements
- 1:1 messaging between users
- Group chat (up to 100 members per group)
- Online/offline presence indicators
- Message history with pagination
- Media support: images (pre-signed upload via S3)
- Read receipts: delivered + read status
- Message ordering guarantee within a conversation

### Non-Functional Requirements
- Real-time delivery: < 100ms end-to-end latency (online users)
- Scale: 50M daily active users (DAU)
- Messages stored indefinitely (retention policy configurable)
- 99.99% availability — messages must never be lost
- Consistency: eventual (presence), strong (message ordering within conversation)

### Capacity Estimation
```
50M DAU
Average: 40 messages/user/day
Total messages/day: 50M × 40 = 2B messages/day
Messages/second: 2B / 86400 ≈ 23,000 msg/sec (average), ~100K msg/sec (peak)

Storage per message: ~200 bytes (text) → 200 × 2B = 400 GB/day
Media: avg 10% messages have image → 200M images × 500KB avg = 100 TB/day (S3)

Concurrent connections: ~10M (20% of DAU online simultaneously)
WebSocket servers needed: 10M / 50K connections per server = 200 WS servers
```

---

## 2. Transport Protocol Decision

| Protocol | Direction | Latency | Server Overhead | Connection | Use Case |
|---|---|---|---|---|---|
| HTTP Polling | Client-pull | High (poll interval) | Very High | New per request | Legacy, simple needs |
| Long Polling | Client-pull | Medium (held until event) | High | Held open, then new | Fallback for firewalls |
| Server-Sent Events (SSE) | Server→Client only | Low | Medium | Persistent, one-way | Notifications, feeds |
| WebSocket | Full-duplex | Very Low | Low (persistent) | Persistent, two-way | Chat, live collaboration |
| gRPC streaming | Full-duplex | Very Low | Low | HTTP/2 multiplexed | Internal services |

**Decision: WebSocket** for client-server chat communication.

Reasoning:
- Full-duplex — both sides initiate messages
- Single persistent connection (no HTTP overhead per message)
- Native browser support (no library needed)
- Binary or text frames — efficient
- Fallback to Long Polling via Socket.io/SockJS for restrictive proxies

> [!NOTE]
> SSE is viable for notification-only systems (Slack uses it for some features). For true bidirectional chat, WebSocket is the correct choice.

---

## 3. High-Level Architecture

```
                        ┌─────────────────────────────────────────┐
                        │           API Gateway / LB              │
                        │   (routes WS upgrades + HTTP requests)  │
                        └──────────┬──────────────────────────────┘
                                   │
              ┌────────────────────┼─────────────────────┐
              │                    │                     │
     ┌────────▼───────┐   ┌────────▼───────┐   ┌────────▼───────┐
     │  Chat Server 1  │   │  Chat Server 2  │   │  Chat Server N  │
     │  [WS sessions]  │   │  [WS sessions]  │   │  [WS sessions]  │
     │  userA, userC   │   │  userB, userD   │   │  userE, userF   │
     └────────┬────────┘   └────────┬────────┘   └────────┬────────┘
              │                     │                      │
              └─────────────────────┼──────────────────────┘
                                    │
              ┌─────────────────────▼──────────────────────┐
              │              Apache Kafka                    │
              │         (topic: chat.messages)              │
              │  [message queue for async cross-server delivery] │
              └─────────────────────┬──────────────────────┘
                                    │
         ┌──────────────────────────┼──────────────────────────┐
         │                          │                          │
┌────────▼────────┐      ┌──────────▼──────────┐   ┌──────────▼──────────┐
│  Message Store  │      │  Presence Service   │   │  Notification Svc   │
│  (Cassandra)    │      │  Redis TTL-based    │   │  (FCM / APNs)       │
│  Persistent     │      │  user:{id}:online   │   │  Offline push       │
└─────────────────┘      └─────────────────────┘   └─────────────────────┘
         │
┌────────▼────────┐
│   Media Store   │
│   (S3 + CDN)    │
│  Pre-signed URL │
└─────────────────┘
```

---

## 4. WebSocket in Spring Boot — Production Implementation

### 4.1 STOMP over WebSocket (Recommended for Broker Pattern)

STOMP (Simple Text Oriented Messaging Protocol) adds publish-subscribe semantics on top of raw WebSocket.

```java
@Configuration
@EnableWebSocketMessageBroker
public class WebSocketConfig implements WebSocketMessageBrokerConfigurer {

    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws/chat")
                .setAllowedOriginPatterns("*")
                .withSockJS();  // fallback for restrictive proxies
    }

    @Override
    public void configureMessageBroker(MessageBrokerRegistry config) {
        // Application destination prefix (client → server)
        config.setApplicationDestinationPrefixes("/app");

        // OPTION A: In-memory broker (single node only)
        // config.enableSimpleBroker("/topic", "/queue");

        // OPTION B: External broker relay (RabbitMQ) for multi-server
        config.enableStompBrokerRelay("/topic", "/queue")
              .setRelayHost("rabbitmq.internal")
              .setRelayPort(61613)
              .setClientLogin("chat-service")
              .setClientPasscode("secret");
    }

    @Override
    public void configureWebSocketTransport(WebSocketTransportRegistration registration) {
        registration.setMessageSizeLimit(512 * 1024);      // 512KB max message
        registration.setSendBufferSizeLimit(1024 * 1024);  // 1MB send buffer
        registration.setSendTimeLimit(15 * 1000);          // 15s timeout
    }
}
```

### 4.2 JWT Authentication During WebSocket Handshake

> [!WARNING]
> Standard `Authorization: Bearer` headers are not accessible during WebSocket upgrade in browsers (browser WebSocket API doesn't support custom headers). Solutions: JWT in query param (less secure, logged in URL) or in first message after connection (preferred).

```java
@Component
public class WebSocketAuthInterceptor implements HandshakeInterceptor {

    private final JwtTokenProvider jwtProvider;

    @Override
    public boolean beforeHandshake(ServerHttpRequest request,
                                   ServerHttpResponse response,
                                   WebSocketHandler handler,
                                   Map<String, Object> attributes) {

        if (request instanceof ServletServerHttpRequest servletRequest) {
            // Option 1: Token in query parameter (simpler, but token in URL logs)
            String token = servletRequest.getServletRequest().getParameter("token");

            // Option 2: Token in cookie (more secure for web clients)
            // Cookie[] cookies = servletRequest.getServletRequest().getCookies();

            if (token != null && jwtProvider.validateToken(token)) {
                String userId = jwtProvider.getUserIdFromToken(token);
                attributes.put("userId", userId);
                return true;
            }
        }
        return false; // reject handshake
    }
}
```

### 4.3 Session Tracking in Redis

```java
@Component
public class WebSocketSessionRegistry {

    private final RedisTemplate<String, String> redis;

    // On connection established
    public void registerSession(String userId, String sessionId, String serverId) {
        String key = "ws:session:" + userId;
        redis.opsForHash().put(key, "sessionId", sessionId);
        redis.opsForHash().put(key, "serverId", serverId);
        redis.expire(key, Duration.ofHours(24));
    }

    // Find which server holds user's connection
    public Optional<String> getServerForUser(String userId) {
        Object serverId = redis.opsForHash().get("ws:session:" + userId, "serverId");
        return Optional.ofNullable((String) serverId);
    }

    // On disconnect
    public void deregisterSession(String userId) {
        redis.delete("ws:session:" + userId);
        redis.delete("user:" + userId + ":online"); // clear presence
    }
}
```

### 4.4 Message Controller

```java
@Controller
public class ChatMessageController {

    private final MessageService messageService;
    private final SimpMessagingTemplate messagingTemplate;

    @MessageMapping("/chat.send")  // client sends to /app/chat.send
    public void sendMessage(@Payload ChatMessage message,
                            @Header("simpSessionAttributes") Map<String, Object> sessionAttrs) {

        String senderId = (String) sessionAttrs.get("userId");
        message.setSenderId(senderId);
        message.setTimestamp(Instant.now());
        message.setMessageId(UUID.randomUUID().toString());

        // Persist asynchronously
        messageService.persistAsync(message);

        // Route to recipient
        if (message.isGroupMessage()) {
            messagingTemplate.convertAndSend(
                "/topic/group." + message.getConversationId(), message);
        } else {
            messagingTemplate.convertAndSendToUser(
                message.getRecipientId(), "/queue/messages", message);
        }
    }
}
```

---

## 5. Message Flow — 1:1 Chat (Step by Step)

```
User A (Server 1)                 Kafka               User B (Server 2)
     │                               │                        │
     │─── WS: send message ─────────►│                        │
     │    {to: userB, content: "Hi"} │                        │
     │                               │                        │
     │         Chat Server 1:        │                        │
     │         1. Validate           │                        │
     │         2. Persist to         │                        │
     │            Cassandra          │                        │
     │         3. Publish to ────────►                        │
     │            Kafka topic        │                        │
     │                               │                        │
     │                               │ Consumer (Server 2):   │
     │                               │ 1. Receive message     │
     │                               │ 2. Check Redis: Is     │
     │                               │    userB on Server 2?  │
     │                               │ 3. YES → push via WS──►│
     │                               │                        │─► delivered to B
     │                               │                        │
     │◄── ack: message delivered ────┼────────────────────────│
```

If User B is offline:
```
Kafka Consumer:
  → Redis: user:userB:online → key missing (offline)
  → Cassandra: message already persisted ✓
  → FCM/APNs: send push notification "New message from User A"
  → On User B reconnect: fetch messages WHERE created_at > last_seen
```

---

## 6. Cross-Server Message Delivery

**The Problem:** User A on Server 1, User B on Server 2. Server 1 receives A's message — how does it reach B?

### Solution 1: Redis Pub/Sub per User (Recommended for medium scale)

```java
// Each Chat Server subscribes to channels for ALL its connected users
// On user connect:
redisTemplate.listenTo(ChannelTopic.of("user.inbox." + userId));

// Message publisher (any server)
public void routeToUser(String userId, ChatMessage msg) {
    Optional<String> targetServer = sessionRegistry.getServerForUser(userId);
    if (targetServer.isEmpty()) {
        // User offline - already persisted, send push notification
        pushNotificationService.send(userId, msg);
        return;
    }
    // Publish - the server holding user's WS connection will receive it
    redisTemplate.convertAndSend("user.inbox." + userId, msg);
}
```

### Solution 2: Consistent Hashing (Deterministic Routing)

```
User ID hash → deterministic Chat Server

UserID → hash(userId) % N → Server index

Benefit: no Redis pub/sub needed for routing
Problem: server crash → rehash → session disruption
Use: only if you have a small, stable cluster with ZooKeeper coordination
```

### Solution 3: Kafka Fan-Out (High Scale, Recommended)

```
All Chat Servers subscribe to Kafka topic "chat.delivery"
Each message contains: {recipientId, content, ...}
Each server: check if recipientId is connected locally → deliver or skip
```

| Strategy | Latency | Complexity | Scale | Failure Handling |
|---|---|---|---|---|
| Redis Pub/Sub | Very Low | Low | Medium (Redis throughput) | Redis SPOF |
| Consistent Hashing | Very Low | Medium | High | Server crash disrupts routing |
| Kafka Fan-Out | Low (few ms) | Medium | Very High | Kafka handles failures |
| HTTP Internal Call | Low | Low | Medium | Simple but tight coupling |

---

## 7. Message Storage — Cassandra Schema

### Why Cassandra for Chat

| Requirement | Cassandra Capability |
|---|---|
| High write throughput (100K msg/sec) | Log-structured merge-tree, fast writes |
| Time-ordered reads per conversation | Clustering columns with TIMEUUID |
| Infinite horizontal scale | Partitioned by conversation_id |
| No joins needed | Denormalized read patterns |
| Geo-distributed writes | Multi-region with tunable consistency |

### Schema Design

```sql
-- Primary message store: partitioned by conversation
CREATE TABLE messages_by_conversation (
    conversation_id  UUID,
    created_at       TIMEUUID,        -- naturally ordered, globally unique
    message_id       UUID,
    sender_id        UUID,
    content          TEXT,
    content_type     TEXT,            -- 'TEXT', 'IMAGE', 'VIDEO'
    media_url        TEXT,            -- S3 URL for media messages
    status           TEXT,            -- 'SENT', 'DELIVERED', 'READ'
    PRIMARY KEY (conversation_id, created_at)
) WITH CLUSTERING ORDER BY (created_at DESC)
  AND default_time_to_live = 0;       -- retain forever unless policy set

-- User's conversation list (inbox)
CREATE TABLE conversations_by_user (
    user_id          UUID,
    last_message_at  TIMEUUID,
    conversation_id  UUID,
    other_user_id    UUID,
    last_message     TEXT,            -- denormalized for inbox display
    unread_count     INT,
    PRIMARY KEY (user_id, last_message_at)
) WITH CLUSTERING ORDER BY (last_message_at DESC);
```

### Pagination — Cursor-Based (Never Offset)

```java
// Load messages before a given timestamp (infinite scroll)
public List<ChatMessage> getMessagesBefore(UUID conversationId,
                                            UUID beforeTimestamp,
                                            int pageSize) {
    // Cassandra query: partition key = conversationId, cursor on created_at
    return session.execute("""
        SELECT * FROM messages_by_conversation
        WHERE conversation_id = ?
        AND created_at < ?
        ORDER BY created_at DESC
        LIMIT ?
        """, conversationId, beforeTimestamp, pageSize)
        .map(this::mapToMessage)
        .all();
}
```

> [!TIP]
> **Battle-tested interview insight:** Why not offset-based pagination? With offset, page 2 is `SELECT ... OFFSET 20` — this requires scanning 20 rows before returning results. In a distributed DB like Cassandra, OFFSET doesn't exist natively. Cursor-based pagination uses the last seen message ID/timestamp as a marker — O(1) seek to the cursor position.

---

## 8. Online Presence

### Heartbeat Mechanism

```
Client → Server: PING (WebSocket ping frame or JSON {"type": "heartbeat"}) every 30s
Server: update Redis TTL on receipt

Redis key: SET user:{userId}:online 1 EX 60
           (TTL = 2× heartbeat interval — allows one missed heartbeat)

If no heartbeat for 60s: key expires → user appears offline
```

```java
@Scheduled(fixedDelay = 30_000)
public void renewPresence(String userId) {
    redisTemplate.opsForValue().set(
        "user:" + userId + ":online",
        Instant.now().toString(),
        Duration.ofSeconds(60)
    );
}

public boolean isUserOnline(String userId) {
    return Boolean.TRUE.equals(
        redisTemplate.hasKey("user:" + userId + ":online")
    );
}
```

### Presence Broadcast (Throttled)

```java
// Don't broadcast on every heartbeat - throttle to once per 5 minutes per user
// Or only broadcast on status change (online/offline transition)
@EventListener
public void onPresenceChange(UserPresenceEvent event) {
    String userId = event.getUserId();
    PresenceStatus newStatus = event.getStatus();

    // Notify only user's contacts (friends list)
    List<String> contacts = contactService.getContactIds(userId);
    for (String contactId : contacts) {
        messagingTemplate.convertAndSendToUser(
            contactId, "/queue/presence",
            new PresenceUpdate(userId, newStatus, Instant.now())
        );
    }
}
```

> [!WARNING]
> Naive presence broadcasts are a scalability killer. If a user with 1000 contacts comes online, you'd need to send 1000 WebSocket messages. At scale: batch presence updates, use interest-based subscriptions, or lazy presence (load when user opens a conversation).

---

## 9. Group Chat — Fan-Out Strategy

```
1:1 Message (simple):          Group Message (complex):
  Sender → 1 recipient          Sender → N recipients (N up to 100)
```

### Fan-Out Write (Write to each member's inbox)

```
On message send:
  for each member in group:
    INSERT INTO inbox_{memberId} (message)

Reads: each user reads their own inbox → very fast
Writes: 1 message × 100 members = 100 writes per message
```

### Fan-Out Read (Store once, read on demand)

```
On message send:
  INSERT INTO group_messages (groupId, message) → 1 write

Reads: SELECT * FROM group_messages WHERE groupId = ? → must query every read
```

| Strategy | Write Cost | Read Cost | Storage | Best For |
|---|---|---|---|---|
| Fan-out Write | High (N writes) | O(1) | N × message size | Small groups < 100 members |
| Fan-out Read | O(1) | Higher (group query) | 1 × message size | Large groups, celebrities |
| Hybrid | Mixed | Mixed | Mixed | Production (threshold ~100) |

### Hybrid Implementation

```java
public void sendGroupMessage(String groupId, ChatMessage message) {
    int memberCount = groupService.getMemberCount(groupId);
    messageRepository.save(message); // always persist once

    if (memberCount <= GROUP_FANOUT_THRESHOLD) {
        // Fan-out write: push to each member's delivery queue
        List<String> memberIds = groupService.getMemberIds(groupId);
        for (String memberId : memberIds) {
            if (!memberId.equals(message.getSenderId())) {
                kafkaTemplate.send("user.delivery." + memberId, message);
            }
        }
    } else {
        // Fan-out read: publish group event, members pull on demand
        kafkaTemplate.send("group.messages." + groupId, message);
        // Notify members via lightweight notification (no full message content)
        notifyGroupMembers(groupId, message.getMessageId());
    }
}
```

---

## 10. Read Receipts

```
Message lifecycle:
  SENT      → message leaves sender's device
  DELIVERED → message arrived at recipient's device (WS delivered or push notification sent)
  READ      → recipient opened the conversation

Implementation:
  DELIVERED: Kafka consumer ACK + update message status in Cassandra
  READ: client sends explicit WS message {"type": "READ", "conversationId": "...", "upTo": "messageId"}
```

```java
@MessageMapping("/chat.read")
public void markAsRead(@Payload ReadReceiptEvent event,
                       @Header("simpSessionAttributes") Map<String, Object> attrs) {
    String readerId = (String) attrs.get("userId");

    // Update Cassandra: mark all messages in conversation up to messageId as READ
    messageRepository.markAsRead(event.getConversationId(),
                                  event.getUpToMessageId(),
                                  readerId);

    // Notify sender of read receipt
    String senderId = messageRepository.getSenderId(event.getUpToMessageId());
    messagingTemplate.convertAndSendToUser(
        senderId, "/queue/receipts",
        new ReadReceiptNotification(event.getConversationId(), readerId, Instant.now())
    );
}
```

---

## 11. Offline Delivery

```
User B is offline when message arrives:

1. Message persisted to Cassandra ✓ (never lost)
2. Kafka consumer detects B is offline (Redis key missing)
3. Push notification sent via FCM (Android) / APNs (iOS)
   Content: "New message from User A" (no message content for privacy)

User B comes back online:

1. WebSocket connection established
2. Client sends: {"type": "SYNC", "lastSeenAt": "2024-01-01T10:00:00Z"}
3. Server queries Cassandra: WHERE created_at > lastSeenAt
4. Server pushes batch of missed messages over WS
5. Client renders and sends bulk READ receipts
```

```java
@MessageMapping("/chat.sync")
public void syncMessages(@Payload SyncRequest request,
                         @Header("simpSessionAttributes") Map<String, Object> attrs) {
    String userId = (String) attrs.get("userId");
    Instant lastSeen = request.getLastSeenAt();

    // Fetch all conversations user is part of
    List<UUID> conversationIds = conversationService.getConversationIds(userId);

    for (UUID convId : conversationIds) {
        List<ChatMessage> missed = messageRepository.getMessagesAfter(convId, lastSeen, 100);
        if (!missed.isEmpty()) {
            messagingTemplate.convertAndSendToUser(
                userId, "/queue/sync",
                new SyncResponse(convId, missed)
            );
        }
    }
}
```

---

## 12. Scalability Analysis

### WebSocket Server Scaling Challenges

```
Regular HTTP servers:         WebSocket servers:
  Stateless                     Stateful (hold open connections)
  Scale behind any LB           Need sticky sessions OR message relay
  Any server handles request     Only the server with user's WS handles delivery
```

**Sticky Sessions (Session Affinity):**
```
Load Balancer: route by consistent hash of user ID
  User A always → Server 1
  User B always → Server 2

Pro: No cross-server messaging needed
Con: Server 1 crash → all User A's sessions dropped, must reconnect
```

**Message Queue Relay (Recommended):**
```
No sticky sessions needed
Any server handles connection
Cross-server delivery via Kafka/Redis pub-sub
Pro: Server crash → reconnect to any server
Con: Extra hop for cross-server messages
```

### Capacity Calculation

```
Target: 50M DAU, 20% concurrent = 10M concurrent connections
Connections per WS server: 50,000 (practical limit: OS file descriptors + memory)
WS servers needed: 10M / 50K = 200 servers

Kafka throughput: 100K msg/sec → 10 partitions × 10K/partition
Cassandra writes: 100K/sec → 6-node cluster (writes distributed across nodes)
Redis: presence for 10M users = ~500MB (small, easily fits in single Redis)
```

---

## 13. Interview Q&A

**Q1: How do you guarantee message ordering in group chat?**

Per-conversation ordering is guaranteed by Cassandra's TIMEUUID clustering key — within a partition, rows are physically ordered by time. For strict ordering (causal consistency), assign a sequence number per conversation using a Redis INCR — each message gets `conv:abc123:seq` → 1, 2, 3... This prevents interleaving when two messages arrive simultaneously. The sequence number is embedded in the message and the client renders by sequence, not arrival order.

**Q2: What happens when a Chat Server crashes mid-message delivery?**

The message was already persisted to Cassandra before delivery attempt — so it's never lost. Kafka's consumer group handles this: if Server 2 crashes mid-consumption, its partitions are rebalanced to surviving consumers. The message will be re-delivered (at-least-once). To prevent duplicate delivery to clients: use idempotency key (messageId) and deduplicate at client side — client ignores messages with already-seen messageIds.

**Q3: How does WebSocket scale differently from HTTP? How do you handle 10M connections?**

HTTP is connectionless — a server with 10K RPS can handle millions of users because connections are transient. WebSocket connections are persistent — 10M users = 10M open file descriptors. Each WS connection uses ~50KB RAM (buffers). 10M × 50KB = 500GB RAM — you can't fit that on one server. Solution: horizontal scale to many servers (200 with 50K connections each), use event-loop servers (Netty/Vert.x, not one-thread-per-connection), tune OS file descriptor limits (`ulimit -n 1000000`), and use epoll for efficient I/O multiplexing.

**Q4: Design the "last seen" feature (WhatsApp-style).**

Two components: (1) Tracking: on heartbeat, update Redis key `user:{id}:last_seen` with current timestamp (string, not expiring). On disconnect, update same key. (2) Privacy: user controls visibility in settings — stored as enum: EVERYONE / CONTACTS / NOBODY. When User A requests B's last seen: check B's privacy setting, return timestamp or null. Optimization: don't query Redis on every profile load — cache last_seen in the conversation metadata, refresh when conversation is opened.

**Q5: How would you handle media (image) messages?**

Never send image bytes over WebSocket — that's a binary stream concern separate from messaging. Flow: (1) Sender requests pre-signed S3 upload URL from REST endpoint. (2) Sender uploads image directly to S3 (bypasses your servers). (3) Sender sends WebSocket message with content_type=IMAGE and s3_key. (4) Server stores the s3_key in Cassandra. (5) Recipients receive the message with s3_key. (6) Clients generate pre-signed download URLs or use CloudFront CDN URL. Benefits: servers never touch binary data, S3 handles throughput, CDN handles global distribution.

---

## 14. Revision Cheatsheet

```
TRANSPORT: WebSocket (full-duplex) > SSE (server→client only) > Long Polling

SPRING WEBSOCKET STACK:
  Raw WS: WebSocketHandler — fine-grained control
  STOMP: @EnableWebSocketMessageBroker — pub/sub semantics
  External broker: RabbitMQ/ActiveMQ relay for multi-server

AUTH: JWT in first post-connect message OR query param (avoid header — browser limitation)

SESSION REGISTRY: Redis hash → userId:sessionId:serverId

CROSS-SERVER ROUTING:
  Redis Pub/Sub:     each server subscribes to channels for its connected users
  Kafka fan-out:     all servers consume, each delivers to local connections
  Consistent hash:   deterministic routing, fragile on server changes

MESSAGE FLOW (1:1):
  1. Receive over WS
  2. Persist to Cassandra (before delivery — durability first)
  3. Route via Kafka to correct Chat Server
  4. Deliver over WS (or FCM if offline)

CASSANDRA SCHEMA:
  Partition key: conversation_id
  Clustering:    created_at DESC (TIMEUUID)
  Pagination:    cursor-based (created_at < last_seen), NOT offset

PRESENCE:
  Heartbeat: 30s interval
  Redis TTL: 60s (2× heartbeat)
  Broadcast: only on status CHANGE, throttled, to contacts only

GROUP CHAT FAN-OUT:
  < 100 members: fan-out WRITE (push to each inbox)
  > 100 members: fan-out READ (store once, notify)

READ RECEIPTS:
  DELIVERED: Kafka consumer ACK
  READ: explicit WS message from client

OFFLINE:
  Message in Cassandra ✓
  Push via FCM/APNs
  On reconnect: sync via lastSeenAt cursor

SCALE: 50M DAU → 200 WS servers (50K conn each), 10 Kafka partitions, 6-node Cassandra

WS SERVER SCALING:
  Sticky sessions: simple, fragile on crash
  Message relay (Kafka): preferred — any server can accept connections
```

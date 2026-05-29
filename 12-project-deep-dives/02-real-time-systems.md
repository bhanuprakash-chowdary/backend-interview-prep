# Presenting WebSocket / Real-Time Systems Experience

> [!NOTE]
> Real-time systems are a differentiator at senior levels. Most candidates know REST. Far fewer have production experience with stateful connections, fan-out, and reconnection strategies. This is yours to own.

---

## The 2-Minute Architecture Pitch

Fill in `[BRACKETS]` with your specifics. Practice this out loud.

```
"I built a real-time data pipeline using WebSockets for [our IoT dashboard / 
our collaborative application / our live notification system].

The core challenge was pushing live updates from backend services to [thousands of] 
connected clients with low latency — polling was not an option because [we needed 
sub-second updates / polling would have overloaded our backend].

The architecture was: backend services published events to [Kafka/Redis Pub-Sub] → 
a WebSocket server layer consumed those events and pushed to relevant connected clients.

The hard problems were:
1. Connection management — tracking which client is connected to which server instance,
   since we ran multiple WebSocket server instances behind a load balancer.
2. Authentication — HTTP tokens don't automatically apply to WebSocket upgrades, so 
   I implemented token validation during the upgrade handshake.
3. Reconnection — clients that disconnected needed to catch up on missed events 
   without losing data.

The result: [X] concurrent connections at peak, [Y]ms average push latency, 
[Z]% reduction in server load compared to our previous polling approach."
```

---

## Technical Depth Questions — With Answer Templates

### "Why WebSocket over polling (short/long) or SSE?"

**What they're testing:** Whether you made a deliberate technical choice or just used whatever was easiest.

**Answer framework:**

| Feature | Short Polling | Long Polling | SSE | WebSocket |
|---------|--------------|-------------|-----|-----------|
| Direction | Client→Server only | Client→Server only | Server→Client only | Bidirectional |
| Overhead | High (repeated HTTP) | Medium | Low | Very low (after upgrade) |
| Latency | High (poll interval) | Medium (held connection) | Low | Very low |
| Complexity | Low | Medium | Low | High |
| Browser support | Universal | Universal | Universal | Universal |
| Best for | Infrequent updates | Moderate frequency | Push-only streams | Bidirectional, high-freq |

**30-second answer:**
> "I chose WebSocket because the use case was bidirectional — clients were both receiving updates and sending commands, like subscribing to specific device IDs. SSE would have covered the push direction but required a separate REST connection for client commands, doubling connection overhead. Polling was ruled out early: at [X] clients each polling every second, you get [X] requests/second to a backend that could handle [Y] — not sustainable. WebSocket gave us a persistent, low-overhead connection that handled both directions. The tradeoff was operational complexity — we needed sticky sessions or a pub-sub layer for multi-instance deployments — but that was the right call for the scale."

---

### "How do you handle 10,000 concurrent WebSocket connections?"

**What they're testing:** Horizontal scaling knowledge, connection state management, pub-sub patterns.

**30-second answer:**
> "A single WebSocket server instance can handle thousands of connections — each connection is a file descriptor, so the limit is OS-level (ulimit). But you can't run just one instance in production. The problem is: when a client connects to instance A, but the backend event needs to reach that client — how does instance B know to forward to instance A?

> I solved this with Redis Pub-Sub. Each WebSocket server subscribed to a Redis channel for events. When backend services published an event, all WebSocket instances received it. Each instance maintained an in-memory map of {client_id → websocket_connection}. If the client was connected to that instance, it pushed the event directly. If not, it ignored it. This way, scaling WebSocket servers horizontally was transparent — no coordination protocol needed, just Redis fanout.

> For 10K connections specifically: we profiled memory per connection (~10KB heap per session), set OS file descriptor limits accordingly, and tuned JVM heap. We could comfortably fit ~5K connections per instance and ran 3 instances for headroom."

---

### "What happens when a WebSocket connection drops?"

**What they're testing:** Resilience design, message durability, client reconnection strategy.

**30-second answer:**
> "Connection drops are guaranteed — mobile networks, load balancer timeouts, client restarts. I designed for it at two layers.

> Client side: exponential backoff reconnection with jitter — immediate retry, then 1s, 2s, 4s, 8s, capped at 30s. The client stored the last event sequence number it received.

> Server side: when the client reconnected, it sent its last sequence number in the upgrade handshake headers. The server queried an event buffer — we used a Redis sorted set keyed by sequence number with a 5-minute TTL — and replayed any events the client missed.

> For clients that were offline longer than the buffer window, we'd send a full-state refresh on reconnect rather than a delta. The key insight: clients should always request missed events on reconnect, not assume they have the current state."

---

### "How do you authenticate WebSocket connections?"

**What they're testing:** Security awareness, the specific challenge of non-HTTP protocols.

**30-second answer:**
> "WebSocket authentication has a catch: the browser WebSocket API doesn't support custom headers during the initial handshake — only query parameters and cookies. This creates a security consideration.

> I used two approaches depending on client type:
> For browser clients: JWT in a query parameter during the upgrade request — `wss://api.example.com/ws?token=<jwt>`. The HTTP upgrade handler validated the JWT before completing the WebSocket upgrade. Short token expiry (15 minutes) mitigated exposure risk since query params can appear in server logs.
> For backend/mobile clients: Bearer token in the Authorization header via a custom protocol upgrade — non-browser clients support custom headers.

> Post-authentication, we stored the user context in the WebSocket session object and re-validated on privileged operations. We also had a background job that disconnected sessions with expired tokens — you can't rely on the client to disconnect gracefully."

---

### "How did you implement message fan-out at scale?"

**What they're testing:** Pub-sub patterns, Kafka/Redis knowledge, fan-out architecture.

**30-second answer:**
> "Fan-out means: one event needs to reach multiple subscribers. For example, a device status update needs to reach all dashboards currently viewing that device.

> I maintained a subscription registry: a Redis hash mapping `{topic → set of session_ids}`. When a client subscribed to device-123, we did SADD to that hash. When an event arrived for device-123, we did SMEMBERS to get all session IDs, then pushed to each connected session.

> The bottleneck was the SMEMBERS call under high fan-out — if a device had 1000 watchers, that's 1000 pushes per event. We batched these using async Java executors with a bounded queue. We also added a rate limit per topic to prevent a single hot topic from saturating the push layer.

> For extreme fan-out (broadcast to all connected clients), we used Redis Pub-Sub's channel broadcast — every WebSocket instance subscribed to the broadcast channel and forwarded to all locally-connected sessions."

---

## Discussing Scale Without Netflix Numbers

> [!TIP]
> You don't need millions of connections to sound credible. The principles you applied are the same. Here's how to frame it honestly.

**If your system was modest:**
> "Our production peak was [X] concurrent connections. But the architecture I designed was built for horizontal scale — the Redis pub-sub layer meant we could add WebSocket server instances without changing any code. The patterns I used — stateless WebSocket handlers, external session registry, event buffering for reconnects — are the same patterns you'd use at 100K connections. Scale changes the numbers on the Redis cluster and the number of instances, not the design."

**The principle:** Describe your architecture as designed for scale, even if you weren't at Netflix load. Interviewers assess design thinking, not just what you happened to run.

---

## The Pub-Sub Architecture Diagram

Draw this in interviews:

```
[Client A]──────┐
[Client B]──────┤    ┌─────────────────┐    ┌──────────────┐
[Client C]──────┼───►│ WebSocket       │◄───┤ Redis        │
[Client D]──────┤    │ Server Instance │    │ Pub-Sub      │
                │    │ 1 (5K sessions) │    │ Channel:     │
[Client E]──────┘    └─────────────────┘    │ events:*     │
                                            │              │
[Client F]──────┐    ┌─────────────────┐    │ Session map: │
[Client G]──────┤    │ WebSocket       │◄───┤ {topic →     │
[Client H]──────┼───►│ Server Instance │    │  session[]}  │
[Client I]──────┤    │ 2 (5K sessions) │    └──────────────┘
                │    └─────────────────┘           ▲
[Client J]──────┘                                  │
                         Backend Services ─────────┘
                         (publish events)
```

---

## Resume Bullet Points

**Bullet 1 — Architecture / Scale:**
```
Designed WebSocket-based real-time push infrastructure serving [X] concurrent connections,
using Redis Pub-Sub for horizontal scaling across multiple server instances with no shared 
state — enabling zero-downtime instance restarts.
```

**Bullet 2 — Reliability / Reconnection:**
```
Implemented stateful reconnection protocol with server-side event buffering (Redis sorted 
set, 5-min TTL) and client-side sequence tracking, ensuring zero message loss for 
connections dropped under [Y] minutes.
```

**Bullet 3 — Performance:**
```
Replaced polling-based update system with WebSocket fan-out, reducing server load by ~[Z]%
and update latency from [X]ms (poll interval) to [Y]ms (push latency) — supporting 
[N] concurrent subscriptions with [M]MB heap per instance.
```

---

## Advanced Topics (When Interviewers Go Deep)

<details>
<summary>Backpressure and Slow Consumers</summary>

**Question:** "What happens if a client can't consume events fast enough?"

**Answer:** "Slow consumers are a real problem — if a WebSocket client's send buffer fills up, the server blocks. I handled this by making all WebSocket sends non-blocking with a bounded queue per session. If the queue was full, I had a choice: drop the oldest event (acceptable for live telemetry) or disconnect the client (appropriate if the client is a backend system that should never be slow). For user-facing dashboards, we dropped stale events and sent a 'state refresh' notification telling the client to request a full reload rather than trying to catch up event-by-event."

</details>

<details>
<summary>Load Balancer Sticky Sessions</summary>

**Question:** "How did your load balancer handle WebSocket connections?"

**Answer:** "WebSocket connections are persistent — unlike HTTP, a single connection stays open for minutes or hours. You have two options with a load balancer: sticky sessions (client always routes to the same instance) or a session-agnostic design (any instance can serve any client).

Sticky sessions are operationally fragile — if an instance dies, all its connections die and clients reconnect potentially to a different instance. I preferred the session-agnostic approach: store all session state in Redis, make each WebSocket handler stateless. This means instance restarts are graceful — clients reconnect to any available instance and resume seamlessly."

</details>

<details>
<summary>WebSocket vs gRPC Streaming</summary>

**Question:** "Would you use gRPC streaming instead?"

**Answer:** "gRPC bidirectional streaming is compelling for service-to-service real-time communication — strongly typed, HTTP/2 multiplexing, native backpressure. But for browser clients, gRPC-Web has limitations — it requires a proxy (like Envoy) and doesn't support full bidirectional streaming natively. For mixed environments (browser + backend clients), WebSocket was simpler to operate. If our use case was purely backend-to-backend streaming, gRPC would have been my first choice."

</details>

---

## Common Mistakes in Presenting Real-Time Experience

> [!WARNING]

| Mistake | Fix |
|---------|-----|
| "We used WebSockets" — no architecture detail | Describe the pub-sub layer, the scaling approach, the reconnection design |
| Not mentioning multi-instance deployment | This is the first thing a senior interviewer thinks about — address it proactively |
| Skipping authentication specifics | "We authenticated users" is not an answer — explain the handshake-time JWT validation |
| Claiming "10K connections" without explaining how | If you cite numbers, explain the per-instance capacity and the horizontal scaling |
| No discussion of what happens on disconnect | Reconnection and message replay are core reliability features |

---

## Revision Cheatsheet

```
REAL-TIME SYSTEMS QUICK RECALL
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Why WebSocket:       Bidirectional, persistent, low overhead after upgrade
Multi-instance:      Redis Pub-Sub — each instance subscribes, forwards to local sessions
Authentication:      JWT in query param at upgrade handshake, validate before WS established
Reconnection:        Client tracks last sequence#, server buffers events (Redis sorted set + TTL)
Fan-out:             Redis SMEMBERS(topic) → push to each session ID
Slow consumers:      Bounded send queue per session, drop stale or disconnect
Scaling math:        ~10KB heap/connection, OS file descriptor limit, tune ulimit
vs SSE:              SSE = push-only; WebSocket = bidirectional — use SSE when one-way is fine
vs polling:          Polling = N clients * poll_freq requests/sec; WS = N persistent connections
Backpressure:        Non-blocking sends, bounded queues, drop vs disconnect policy
```

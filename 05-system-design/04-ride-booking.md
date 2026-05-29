# Ride Booking System Design (Uber/Ola)

> [!NOTE]
> Ride booking tests the widest range of system design concepts in a single design: geospatial indexing, real-time communication, matching algorithms, dynamic pricing, state machines, and payment integration. The depth is in the location service and matching — that is where interviewers probe.

---

## Requirements Gathering

### Functional Requirements
- Rider: request a ride, cancel before pickup, track driver in real-time
- Driver: accept/reject rides, update location every 5 seconds
- System: match nearest available driver to rider
- Real-time tracking: rider sees driver moving on map
- Surge pricing: dynamic pricing based on demand/supply
- Payment: charge rider at trip end
- Trip history: for both rider and driver

### Non-Functional Requirements
- Location update latency: driver location visible to rider within 5 seconds
- Driver matching: find best driver within 10 seconds of request
- Availability: 99.99% for ride matching (revenue-critical path)
- Scale: 1M concurrent drivers (peak), 500K concurrent trips
- Global: multi-city, each city operates somewhat independently

**Clarifying questions:**
- "Is this single-city or multi-city?" (affects sharding strategy)
- "Scheduled rides or on-demand only?"
- "Do we need driver earnings/settlement system?"
- "Carpooling or single-rider only?"

---

## Capacity Estimation

```
Scale assumptions:
  Active cities: 100
  Drivers per city (peak): 10,000
  Total active drivers: 1M
  
Driver location updates:
  Every driver sends GPS location every 5 seconds
  1,000,000 drivers × (1/5) updates/sec = 200,000 writes/sec to location store

Ride requests:
  500,000 active trips at any time
  New ride request: ~5,000/sec (peak)

Storage for driver locations:
  Location record: 64 bytes (driver_id, lat, lng, timestamp, status)
  1M drivers × 64 bytes = 64 MB in memory (trivial)
  → All active driver locations fit in a single Redis instance

Location history (for trip path):
  500K trips × avg 20 min × 12 updates/min × 32 bytes = ~3.8 GB/hour
  → Write to Cassandra time-series, not Redis
```

---

## High-Level Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                       RIDE BOOKING SYSTEM                            │
└──────────────────────────────────────────────────────────────────────┘

RIDER                              DRIVER
┌──────────┐                      ┌──────────┐
│ Rider    │                      │ Driver   │
│  App     │                      │  App     │
└─────┬────┘                      └─────┬────┘
      │ HTTPS / WebSocket               │ HTTPS + location updates
      ▼                                 ▼
┌─────────────────────────────────────────────────────┐
│                    API Gateway                       │
│         (auth, rate limit, routing)                  │
└──────┬──────────────────────────────────────┬────────┘
       │                                       │
       ▼                                       ▼
┌──────────────┐                    ┌────────────────────┐
│  Ride        │                    │  Location          │
│  Service     │◀───────────────────│  Service           │
│              │                    │                    │
│ - Request    │  find nearby       │ - Ingest GPS at    │
│ - Match      │  drivers           │  200K writes/sec   │
│ - State mgmt │──────────────────▶│ - Redis GEOSEARCH  │
│              │                    │ - Geohash index    │
└──────┬───────┘                    └────────────────────┘
       │
       │ publish events
       ▼
┌─────────────────────────────────────────────────────┐
│                     Kafka                            │
│  ride.requested  ride.matched  trip.started          │
│  trip.completed  location.updates                    │
└──────┬──────────────────────────────────────┬────────┘
       │                                       │
       ▼                                       ▼
┌──────────────┐                    ┌──────────────────┐
│  Real-time   │                    │  Analytics /     │
│  Tracking    │                    │  Surge Pricing   │
│  Service     │                    │  Engine          │
│  (WebSocket) │                    │                  │
└──────┬───────┘                    └──────────────────┘
       │
       ▼ WebSocket push
  ┌────────┐
  │ Rider  │ sees driver moving in real-time
  └────────┘

STORAGE
  ┌─────────────────────────────────────────────────────────┐
  │  Redis        → Active driver locations (GEOSEARCH)      │
  │  PostgreSQL   → Trips, users, drivers, payments         │
  │  Cassandra    → Location history (time-series)          │
  │  Kafka        → Event streaming                         │
  └─────────────────────────────────────────────────────────┘
```

---

## Location Service — The Technical Heart

### The Core Problem

```
Given: Rider at (12.9716, 77.5946) [Bangalore]
Find:  All available drivers within 5 km radius, sorted by proximity
Speed: < 100ms (user is waiting)

Naive approach:
  SELECT * FROM drivers 
  WHERE lat BETWEEN 12.927 AND 13.016
  AND lng BETWEEN 77.549 AND 77.640;
  
  Problems:
  - Full table scan on 1M rows
  - Euclidean distance ≠ actual road distance
  - Not efficient for "nearest N" queries
```

### Geohash — How It Works

```
Geohash encodes a (lat, lng) into a string:
  (12.9716, 77.5946) → "tdr1ux7"

Key property: Nearby locations share a common prefix
  "tdr1ux7" and "tdr1ux8" are adjacent cells
  "tdr1u" prefix covers a ~5km × 5km area
  "tdr1" prefix covers a ~40km × 40km area

Precision levels:
  Length 1: ±2,500 km
  Length 4: ±40 km
  Length 5: ±5 km    ← for city-level driver search
  Length 6: ±600 m   ← for precise pickup matching
  Length 8: ±20 m    ← for exact location

Nearby search:
  Compute geohash of rider at precision 5 = "tdr1u"
  Find drivers in cells: ["tdr1u", + 8 adjacent cells]
  (Always check 9 cells: center + 8 neighbors to handle boundary cases)
```

### Redis GEOSEARCH Implementation

```
Redis supports geospatial indexing natively:

Add driver location:
  GEOADD drivers:city:bangalore 77.5946 12.9716 "driver:123"
  GEOADD drivers:city:bangalore 77.6101 12.9850 "driver:456"

Find drivers within 5km:
  GEOSEARCH drivers:city:bangalore 
    FROMLONLAT 77.5946 12.9716 
    BYRADIUS 5 km 
    ASC 
    COUNT 20
    WITHCOORD
    WITHDIST

Result:
  1) "driver:456" 1.85 km  (77.6101, 12.9850)
  2) "driver:789" 3.21 km  (77.5800, 12.9600)

Update driver location (every 5 seconds):
  GEOADD drivers:city:bangalore <lng> <lat> "driver:123"
  (GEOADD updates existing entries)

Remove driver when they go offline:
  ZREM drivers:city:bangalore "driver:123"
```

### Geohash vs S2 Cells — The Tradeoff

| Factor | Geohash | S2 Cells |
|--------|---------|---------|
| Data structure | String prefix tree | Hilbert curve-based cell hierarchy |
| Boundary distortion | Rectangle cells — distort near poles | Sphere cells — accurate globally |
| Adjacent cell lookup | Check 8 neighbors | Built-in neighbor computation |
| Redis support | Native GEOSEARCH | Manual implementation needed |
| Accuracy for ride-hailing | Excellent for cities | Better for global applications |
| Implementation complexity | Low | High |
| **Used by** | Redis, most apps | Google Maps, Uber (S2) |

**For the interview:** "I'd use Redis GEOSEARCH with geohash for a city-level deployment. Uber uses S2 cells for global operations, but for this design, Redis native support is a significant operational advantage."

### Location Update Architecture

```
Driver sends GPS every 5 seconds:
  POST /location/update
  Body: {lat, lng, heading, speed, timestamp}

Location Service:
  1. Write to Redis GEOSEARCH (current location, for matching)
  2. Publish to Kafka: location.updates topic
     (only if driver has an active trip — save Kafka bandwidth)

Kafka consumers:
  Consumer 1: Real-time Tracking Service
    → Pushes location to rider's WebSocket connection
    → "Your driver is 2.3 km away, moving towards you"
  
  Consumer 2: Location History
    → Writes to Cassandra (time-series, for trip path reconstruction)
    → Schema: PRIMARY KEY (trip_id, timestamp) → chronological order

Bandwidth calculation for location updates:
  200K driver location updates/sec × 64 bytes = 12.8 MB/sec
  → Manageable on Kafka, but filter on active trips only
  → Inactive drivers: only write to Redis, skip Kafka
```

---

## Matching Algorithm

### Finding the Best Driver

```
Input: Rider location, ride requirements (car type, etc.)
Output: Best available driver to request

Step 1: Spatial query
  GEOSEARCH drivers:city:bangalore BYRADIUS 5km → returns 20 nearby drivers

Step 2: Filter available drivers
  Filter list from Redis for drivers with status = AVAILABLE
  (Driver status stored in Redis hash: HGET driver:{id} status)

Step 3: Score candidates
  score = f(distance, acceptance_rate, rating, wait_time_estimate)
  
  Weights (tunable):
    distance: 40% (proximity is most important)
    acceptance_rate: 30% (drivers who reject waste time)
    rating: 20% (quality signal)
    estimated_wait: 10% (traffic conditions)

Step 4: Offer to best driver
  Send ride offer via WebSocket/push notification
  Driver has 15 seconds to accept or reject

Step 5: Timeout handling
  If no response in 15s: offer to next driver in ranked list
  If all 20 candidates reject: expand radius to 10km, repeat
  After 3 expansion attempts: notify rider "no drivers available"
```

### Parallel Dispatch (Optimization)

```
Sequential dispatch (naive):
  Offer Driver A → wait 15s → offer Driver B → wait 15s...
  If 3 rejections: rider waits 45 seconds. BAD.

Parallel dispatch (Uber's approach):
  Offer to top 3 drivers simultaneously
  First one to accept gets the trip
  Cancel offers to other 2
  
  Tradeoff: driver who was "chosen" as #2 had time wasted
  Accept this: reduces rider wait time significantly
  
  Implementation:
    SET driver_offer:{ride_id}:{driver_id} "pending" EX 15
    All 3 drivers see offer simultaneously
    First to accept: atomically SET trip.driver = driver_id
    (Redis SETNX ensures only one gets it)
    Others: receive cancellation message
```

---

## Real-Time Tracking

### WebSocket Architecture

```
Rider's client maintains WebSocket connection:

  Rider App ←──── WebSocket ──── Chat/Tracking Server ←── Kafka consumer

Connection flow:
  1. Rider requests ride → gets rideId
  2. Rider opens WebSocket: ws://track.service/ride/{rideId}
  3. Tracking server stores: Redis SET active_riders:{rideId} {serverId}
  4. Driver sends location update → Kafka
  5. Kafka consumer reads location event
  6. Consumer looks up: Redis GET active_riders:{rideId} → serverId
  7. Consumer sends to correct tracking server (via pub/sub or direct HTTP)
  8. Tracking server pushes via WebSocket to rider

Location message format:
  {
    "type": "location_update",
    "rideId": "ride_123",
    "lat": 12.9716,
    "lng": 77.5946,
    "heading": 180,
    "estimatedArrival": "2 minutes"
  }
```

### SSE as Alternative (Simpler)

```java
@GetMapping(value = "/ride/{rideId}/track", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public SseEmitter trackRide(@PathVariable String rideId) {
    SseEmitter emitter = new SseEmitter(Long.MAX_VALUE);
    
    // Register emitter for this ride
    trackingService.register(rideId, emitter);
    
    emitter.onCompletion(() -> trackingService.deregister(rideId));
    emitter.onTimeout(() -> trackingService.deregister(rideId));
    
    return emitter;
}

// Called by Kafka consumer when driver location updated
public void pushLocationUpdate(String rideId, LocationUpdate update) {
    SseEmitter emitter = activeEmitters.get(rideId);
    if (emitter != null) {
        try {
            emitter.send(SseEmitter.event()
                .data(objectMapper.writeValueAsString(update))
                .name("location_update"));
        } catch (IOException e) {
            activeEmitters.remove(rideId);
        }
    }
}
```

---

## Surge Pricing

### The Algorithm

```
Surge multiplier = f(demand/supply ratio in geohash cell)

Demand:  active ride requests in last 10 minutes per geohash cell
Supply:  available drivers in geohash cell

Ratio → Multiplier:
  0.0 – 0.5:  1.0x (drivers far exceed demand)
  0.5 – 1.0:  1.0x (balanced)
  1.0 – 1.5:  1.2x (slight shortage)
  1.5 – 2.0:  1.5x
  2.0 – 3.0:  2.0x
  3.0 – 4.0:  2.5x
  > 4.0:      3.0x (max cap — regulatory in some markets)

Event-driven recalculation:
  Kafka: ride.requested, ride.completed, driver.available, driver.offline
  → Surge engine consumes these events
  → Updates Redis: HSET surge:city:bangalore cell:"tdr1u" multiplier:2.0
  → Recalculates every 5 minutes OR on significant demand spikes

User notification:
  Before confirming booking: show surge multiplier prominently
  "Surge pricing: 2.0x — fares are higher due to high demand"
  Regulatory requirement in many markets to disclose before confirmation
```

---

## Trip State Machine

```
States and transitions:

REQUESTED ──────────────────────────────────────▶ CANCELLED (by rider before match)
    │
    │ driver matched
    ▼
DRIVER_ASSIGNED ─────────────────────────────────▶ CANCELLED (rider or driver)
    │
    │ driver starts navigation to pickup
    ▼
DRIVER_EN_ROUTE
    │
    │ driver arrives at pickup location
    ▼
DRIVER_ARRIVED
    │
    │ rider enters vehicle, driver starts trip
    ▼
TRIP_IN_PROGRESS ────────────────────────────────▶ (emergency end)
    │
    │ driver ends trip
    ▼
TRIP_COMPLETED
    │
    │ payment processing
    ▼
PAYMENT_PROCESSED
    │
    │ rating request sent to both
    ▼
CLOSED

Cancellation fee rules:
  REQUESTED → CANCELLED: no fee
  DRIVER_ASSIGNED → CANCELLED: no fee if < 2 minutes
  DRIVER_EN_ROUTE → CANCELLED: cancellation fee applies (driver wasted time)
  DRIVER_ARRIVED → CANCELLED: full cancellation fee
```

---

## Payment Integration

```
Trip completion triggers payment:
  1. Driver taps "End Trip" 
  2. Ride Service: transition TRIP_IN_PROGRESS → TRIP_COMPLETED
  3. Fare calculation: (distance × per_km_rate + time × per_min_rate) × surge_multiplier
  4. Publish: Kafka "trip.completed" event with fare breakdown

Payment flow (asynchronous):
  Payment Service consumes "trip.completed"
  Charge rider's saved payment method (tokenized card)
  If payment fails:
    → Retry 3 times
    → If all fail: add to "outstanding balance" — block future rides until paid
    → Send notification: "Payment failed — please update payment method"

Driver earnings:
  Separate earnings ledger per driver
  Platform fee: 20-25% of fare
  Driver receives: 75-80%
  Weekly settlement to driver's bank account
```

---

## Scalability — City-Based Sharding

```
Key insight: rides happen within a city. A ride from Bangalore to
Mumbai is exceptional (outstation). Design for the common case.

City-based sharding:
  Each city gets its own:
  - Redis instance (driver locations for that city)
  - Kafka partitions (city code as partition key)
  - Database shard or schema

Benefits:
  - Location queries are inherently city-local
  - A city outage doesn't affect other cities
  - Easy to add new cities (new shard)
  - Regulatory data residency (India data in India region)

Routing:
  API Gateway routes by city: 
    /api/bangalore/rides → Bangalore cluster
    /api/mumbai/rides → Mumbai cluster
  User's registered city stored in JWT claims

Cross-city rides (airport pickups by inter-city drivers):
  Boundary zone: drivers in a 20km border zone are registered in both cities
  Rare case: handle manually or with a "border zone" abstraction
```

---

## Interview Q&A

**Q: How would you handle a driver's location update when they are in a tunnel (GPS lost)?**

A: Multiple fallback strategies. (1) Dead reckoning: use last known heading + speed to estimate position until GPS recovers. (2) Network cell tower triangulation as fallback (less accurate). (3) On app side: if no GPS for 30 seconds, show rider a "driver location temporarily unavailable" indicator. Driver app continues trying to reconnect GPS. (4) For fare calculation: if GPS drops during a trip, use network-based location or flag for manual review if trip distance seems anomalous.

---

**Q: How do you prevent two riders from being matched to the same driver simultaneously?**

A: Redis atomic operations. When a driver is being offered to a rider: `SET driver_trip:{driverId} {rideId} NX EX 15`. NX means "set only if not exists." If the SET returns nil, the driver is already assigned — skip them. This is an atomic check-and-set with a 15-second TTL (auto-clears if driver doesn't respond). Only one ride request can hold a driver's slot at a time.

---

**Q: How does your system handle surge pricing in a way that's transparent to regulators?**

A: We store the surge multiplier applied at booking time in the trip record (immutable). Riders see the exact multiplier and estimated fare range before confirming. We implement a hard cap (e.g., 3x) and use surge to incentivize more drivers to come online rather than to purely extract revenue. In India, IRDAI and state transport authorities have specific caps. The surge engine is auditable — we log every multiplier calculation with the demand/supply inputs.

---

**Q: What if the matching server goes down during a ride request?**

A: The matching service is stateless — rider's request is in Kafka. Kubernetes HPA maintains minimum 3 replicas with health checks. If all replicas fail simultaneously (extremely unlikely with rolling restarts), the ride request sits in Kafka for up to 30 seconds. Rider sees "connecting..." state. When service recovers, Kafka delivers the event and matching proceeds. The 30-second maximum wait is within acceptable UX bounds for ride matching.

---

**Q: How do you calculate the estimated fare before the trip starts?**

A: (1) Get origin and destination coordinates. (2) Call routing service (Google Maps Routes API or in-house OSRM) to get estimated distance and time. (3) Apply fare formula: `base_fare + (distance × per_km) + (time × per_min)`. (4) Apply surge multiplier from Redis. (5) Show as a range: `₹180–₹220` to account for traffic variation. Actual fare calculated at trip end using actual GPS-tracked distance and time. If actual significantly exceeds estimate (> 20%), flag for review.

---

## Revision Cheatsheet

```
RIDE BOOKING — KEY DECISIONS

Location store:  Redis GEOSEARCH (active drivers)
                 GEOADD updates existing entries, GEOSEARCH for radius query
                 64 MB for 1M drivers → fits in memory

Geospatial:      Geohash precision 5 (~5km cells)
                 Always check 9 cells (center + 8 neighbors) for border cases
                 Redis GEOSEARCH handles this natively

Location updates: 200K writes/sec → Redis handles this
                  Active trips only → Kafka for real-time tracking fan-out
                  All history → Cassandra time-series

Matching:        GEOSEARCH → filter available → score by (distance, acceptance, rating)
                 Parallel dispatch to top 3 drivers (Redis SETNX atomic assignment)
                 Timeout 15s → next candidate

Real-time:       Driver location → Kafka → consumer → WebSocket/SSE → rider
                 Track active rider sessions in Redis

Surge pricing:   demand/supply ratio per geohash cell
                 Kafka events trigger recalculation
                 Multiplier cached in Redis per cell

State machine:   REQUESTED → DRIVER_ASSIGNED → EN_ROUTE → ARRIVED
                 → IN_PROGRESS → COMPLETED → PAYMENT_PROCESSED → CLOSED

Scaling:         City-based sharding (rides are city-local)
                 Each city = own Redis + DB shard + Kafka partitions

SCALE NUMBERS
  1M active drivers → 200K location updates/sec
  1M drivers × 64 bytes = 64 MB in Redis (trivial)
  500K concurrent trips → 500K WebSocket connections across cluster

TRADEOFFS
  Geohash vs S2:        Geohash for Redis native support; S2 for global accuracy
  Sequential vs        Parallel dispatch cuts rider wait time significantly
  Parallel dispatch:   (at cost of occasional driver disappointment)
  WebSocket vs SSE:    WebSocket for bidirectional; SSE simpler for tracking only
```

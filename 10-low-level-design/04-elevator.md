# Elevator System — Low-Level Design

> **Interview tier**: L4/L5 | **Round type**: LLD Design + State Machine  
> **Core challenge**: Designing a fair, efficient scheduling algorithm with clean state transitions

---

## 1. Requirements

### Functional
| # | Requirement |
|---|-------------|
| 1 | N elevators, M floors — fully configurable |
| 2 | Floor button requests: UP/DOWN at any floor |
| 3 | Cabin button requests: destination floor from inside elevator |
| 4 | Capacity limits — refuse boarding when full |
| 5 | Door control: open/close with obstruction detection |
| 6 | Emergency stop and maintenance mode |
| 7 | Display: floor number, direction, door status |
| 8 | Fire safety mode: all elevators return to ground floor |

### Non-Functional
- Minimize average passenger wait time
- Minimize energy consumption (fewer direction reversals)
- Handle simultaneous requests from multiple floors
- Graceful degradation when one elevator is in maintenance

---

## 2. Object Modeling

### Core Classes
```
ElevatorSystem → manages fleet of Elevators
Elevator       → state machine, serves requests
ElevatorController → scheduling algorithm
Request        → ExternalRequest | InternalRequest
Direction      → UP, DOWN, IDLE
ElevatorState  → IDLE, MOVING_UP, MOVING_DOWN, DOOR_OPEN, MAINTENANCE, EMERGENCY
```

### Enums

```java
public enum Direction {
    UP, DOWN, IDLE
}

public enum ElevatorState {
    IDLE,           // Parked at a floor, no pending requests
    MOVING_UP,      // Ascending
    MOVING_DOWN,    // Descending
    DOOR_OPEN,      // At a floor, doors open for boarding/alighting
    MAINTENANCE,    // Out of service
    EMERGENCY       // Fire alarm — returning to ground
}

public enum RequestType {
    EXTERNAL,   // Floor button pressed (up/down)
    INTERNAL    // Cabin button pressed (destination floor)
}
```

### Request Classes

```java
public abstract class Request {
    protected final int floor;
    protected final long timestamp;
    protected final String requestId;

    protected Request(int floor) {
        this.floor = floor;
        this.timestamp = System.currentTimeMillis();
        this.requestId = UUID.randomUUID().toString();
    }

    public int getFloor() { return floor; }
    public long getTimestamp() { return timestamp; }
}

public class ExternalRequest extends Request {
    private final Direction direction; // UP or DOWN button pressed

    public ExternalRequest(int floor, Direction direction) {
        super(floor);
        this.direction = direction;
    }

    public Direction getDirection() { return direction; }
}

public class InternalRequest extends Request {
    public InternalRequest(int destinationFloor) {
        super(destinationFloor);
    }
}
```

---

## 3. Scheduling Algorithms

| Algorithm | Strategy | Starvation | Best For |
|-----------|----------|------------|----------|
| **FCFS** | First come, first served | Possible | Low-traffic buildings |
| **SSTF** | Nearest floor first | YES — far floors starve | High-traffic, small range |
| **SCAN** | Go to limit, reverse, service all | No | General purpose |
| **LOOK** | Reverse at last request, not floor limit | No | Production systems |
| **C-SCAN** | Circular scan — only one direction | No | Uniform demand |

**Recommended: LOOK Algorithm**  
Move in current direction, service all requests in that direction. When no more requests ahead, reverse. Unlike SCAN, does not travel to floor 0 or floor N if no requests there — saves energy.

---

## 4. State Machine Transitions

```
             request arrives
IDLE ─────────────────────────────► MOVING_UP / MOVING_DOWN
 ▲                                           │
 │ no more requests                          │ reached floor
 │                                           ▼
 └────────────────────────────── DOOR_OPEN ◄──┘
                                      │
                               doors close
                               after timeout
                                      │
                              ┌───────┴────────┐
                         more requests?    no more?
                              │                │
                         MOVING_*           IDLE

MAINTENANCE ─── admin command ──► IDLE
EMERGENCY   ─── reach ground  ──► DOOR_OPEN (hold)
```

---

## 5. Full Java Implementation

```java
// Elevator.java
public class Elevator {

    private final int elevatorId;
    private final int minFloor;
    private final int maxFloor;
    private final int maxCapacity;

    private int currentFloor;
    private Direction direction;
    private ElevatorState state;
    private int currentLoad;

    // LOOK algorithm: pending floors to service
    // TreeSet gives sorted order — O(log n) add/remove/ceiling/floor
    private final TreeSet<Integer> upQueue;    // Floors to service going UP
    private final TreeSet<Integer> downQueue;  // Floors to service going DOWN

    private final ReentrantLock lock = new ReentrantLock();

    public Elevator(int elevatorId, int minFloor, int maxFloor, int maxCapacity) {
        this.elevatorId = elevatorId;
        this.minFloor = minFloor;
        this.maxFloor = maxFloor;
        this.maxCapacity = maxCapacity;
        this.currentFloor = minFloor;
        this.direction = Direction.IDLE;
        this.state = ElevatorState.IDLE;
        this.upQueue = new TreeSet<>();
        this.downQueue = new TreeSet<>();
    }

    public void addRequest(int floor) {
        lock.lock();
        try {
            if (floor > currentFloor) {
                upQueue.add(floor);
            } else if (floor < currentFloor) {
                downQueue.add(floor);
            } else {
                // Same floor — open doors immediately
                openDoors();
                return;
            }
            // Kick off movement if idle
            if (state == ElevatorState.IDLE) {
                direction = floor > currentFloor ? Direction.UP : Direction.DOWN;
                state = floor > currentFloor ? ElevatorState.MOVING_UP : ElevatorState.MOVING_DOWN;
            }
        } finally {
            lock.unlock();
        }
    }

    // Called by simulation loop / tick-based engine
    public void step() {
        lock.lock();
        try {
            switch (state) {
                case MOVING_UP    -> moveUp();
                case MOVING_DOWN  -> moveDown();
                case DOOR_OPEN    -> closeDoors();
                case IDLE         -> checkForPendingRequests();
                case MAINTENANCE, EMERGENCY -> { /* no-op */ }
            }
        } finally {
            lock.unlock();
        }
    }

    private void moveUp() {
        if (upQueue.isEmpty()) {
            // No more up requests — switch direction
            if (!downQueue.isEmpty()) {
                direction = Direction.DOWN;
                state = ElevatorState.MOVING_DOWN;
            } else {
                state = ElevatorState.IDLE;
                direction = Direction.IDLE;
            }
            return;
        }

        currentFloor++;
        System.out.printf("Elevator %d moving UP → Floor %d%n", elevatorId, currentFloor);

        if (upQueue.contains(currentFloor)) {
            upQueue.remove(currentFloor);
            openDoors();
        }
    }

    private void moveDown() {
        if (downQueue.isEmpty()) {
            if (!upQueue.isEmpty()) {
                direction = Direction.UP;
                state = ElevatorState.MOVING_UP;
            } else {
                state = ElevatorState.IDLE;
                direction = Direction.IDLE;
            }
            return;
        }

        currentFloor--;
        System.out.printf("Elevator %d moving DOWN → Floor %d%n", elevatorId, currentFloor);

        if (downQueue.contains(currentFloor)) {
            downQueue.remove(currentFloor);
            openDoors();
        }
    }

    private void openDoors() {
        state = ElevatorState.DOOR_OPEN;
        System.out.printf("Elevator %d: DOORS OPEN at Floor %d%n", elevatorId, currentFloor);
    }

    private void closeDoors() {
        System.out.printf("Elevator %d: DOORS CLOSED at Floor %d%n", elevatorId, currentFloor);
        if (!upQueue.isEmpty()) {
            state = ElevatorState.MOVING_UP;
            direction = Direction.UP;
        } else if (!downQueue.isEmpty()) {
            state = ElevatorState.MOVING_DOWN;
            direction = Direction.DOWN;
        } else {
            state = ElevatorState.IDLE;
            direction = Direction.IDLE;
        }
    }

    private void checkForPendingRequests() {
        if (!upQueue.isEmpty()) {
            direction = Direction.UP;
            state = ElevatorState.MOVING_UP;
        } else if (!downQueue.isEmpty()) {
            direction = Direction.DOWN;
            state = ElevatorState.MOVING_DOWN;
        }
    }

    public void enterMaintenance() {
        lock.lock();
        try {
            state = ElevatorState.MAINTENANCE;
            upQueue.clear();
            downQueue.clear();
            System.out.printf("Elevator %d: MAINTENANCE MODE%n", elevatorId);
        } finally {
            lock.unlock();
        }
    }

    public void emergencyMode() {
        lock.lock();
        try {
            state = ElevatorState.EMERGENCY;
            upQueue.clear();
            downQueue.clear();
            downQueue.add(minFloor); // Return to ground floor
            System.out.printf("Elevator %d: EMERGENCY — returning to floor %d%n", elevatorId, minFloor);
        } finally {
            lock.unlock();
        }
    }

    public boolean canAcceptRequest() {
        return state != ElevatorState.MAINTENANCE && state != ElevatorState.EMERGENCY;
    }

    // Getters
    public int getCurrentFloor() { return currentFloor; }
    public Direction getDirection() { return direction; }
    public ElevatorState getState() { return state; }
    public int getElevatorId() { return elevatorId; }
    public boolean isFull() { return currentLoad >= maxCapacity; }

    public int pendingRequestCount() {
        return upQueue.size() + downQueue.size();
    }
}

// ElevatorController.java — Dispatch algorithm
public class ElevatorController {

    private final List<Elevator> elevators;

    public ElevatorController(List<Elevator> elevators) {
        this.elevators = elevators;
    }

    // Assign best elevator for an external request
    public Elevator dispatch(ExternalRequest request) {
        int requestFloor = request.getFloor();
        Direction requestDir = request.getDirection();

        Elevator best = null;
        int bestScore = Integer.MAX_VALUE;

        for (Elevator elevator : elevators) {
            if (!elevator.canAcceptRequest() || elevator.isFull()) continue;

            int score = computeScore(elevator, requestFloor, requestDir);
            if (score < bestScore) {
                bestScore = score;
                best = elevator;
            }
        }

        return best;
    }

    /**
     * Scoring function (lower = better):
     * - Idle elevator at same floor: 0
     * - Moving toward request in same direction: distance
     * - Moving toward but will pass: distance + penalty
     * - Moving away or wrong direction: large penalty
     */
    private int computeScore(Elevator elevator, int requestFloor, Direction requestDir) {
        int currentFloor = elevator.getCurrentFloor();
        ElevatorState state = elevator.getState();
        Direction direction = elevator.getDirection();

        // Idle — just use distance
        if (state == ElevatorState.IDLE) {
            return Math.abs(currentFloor - requestFloor);
        }

        // Moving toward request in same direction
        if (state == ElevatorState.MOVING_UP && requestDir == Direction.UP
                && requestFloor >= currentFloor) {
            return requestFloor - currentFloor;
        }

        if (state == ElevatorState.MOVING_DOWN && requestDir == Direction.DOWN
                && requestFloor <= currentFloor) {
            return currentFloor - requestFloor;
        }

        // Moving toward but wrong direction — will need to pass and come back
        // Penalize heavily
        return 100 + Math.abs(currentFloor - requestFloor) + elevator.pendingRequestCount() * 5;
    }
}

// ElevatorSystem.java — Entry point / facade
public class ElevatorSystem {

    private final List<Elevator> elevators;
    private final ElevatorController controller;
    private final int minFloor;
    private final int maxFloor;

    public ElevatorSystem(int elevatorCount, int minFloor, int maxFloor, int capacity) {
        this.minFloor = minFloor;
        this.maxFloor = maxFloor;
        this.elevators = new ArrayList<>();
        for (int i = 1; i <= elevatorCount; i++) {
            elevators.add(new Elevator(i, minFloor, maxFloor, capacity));
        }
        this.controller = new ElevatorController(elevators);
    }

    // External request: someone pressed UP/DOWN on a floor
    public void requestElevator(int floor, Direction direction) {
        if (floor < minFloor || floor > maxFloor) {
            throw new IllegalArgumentException("Floor out of range: " + floor);
        }
        ExternalRequest request = new ExternalRequest(floor, direction);
        Elevator assigned = controller.dispatch(request);
        if (assigned == null) {
            System.out.println("No elevator available for floor " + floor + " — queuing");
            // In production: add to global waiting queue, retry on next elevator state change
            return;
        }
        System.out.printf("Dispatching Elevator %d to Floor %d (%s)%n",
            assigned.getElevatorId(), floor, direction);
        assigned.addRequest(floor);
    }

    // Internal request: passenger pressed destination inside elevator
    public void requestFloor(int elevatorId, int destinationFloor) {
        Elevator elevator = elevators.stream()
            .filter(e -> e.getElevatorId() == elevatorId)
            .findFirst()
            .orElseThrow(() -> new IllegalArgumentException("Invalid elevator: " + elevatorId));
        elevator.addRequest(destinationFloor);
    }

    // Simulation tick — advance all elevators one step
    public void tick() {
        elevators.forEach(Elevator::step);
    }

    public void triggerFireAlarm() {
        System.out.println("FIRE ALARM — All elevators returning to ground floor");
        elevators.forEach(Elevator::emergencyMode);
    }

    public void printStatus() {
        elevators.forEach(e ->
            System.out.printf("Elevator %d | Floor: %d | State: %s | Direction: %s | Pending: %d%n",
                e.getElevatorId(), e.getCurrentFloor(), e.getState(),
                e.getDirection(), e.pendingRequestCount())
        );
    }
}

// Demo / usage
public class ElevatorDemo {
    public static void main(String[] args) throws InterruptedException {
        ElevatorSystem system = new ElevatorSystem(3, 0, 15, 10);

        // External requests
        system.requestElevator(5, Direction.UP);
        system.requestElevator(10, Direction.DOWN);
        system.requestElevator(3, Direction.UP);

        // Simulate 20 ticks
        for (int i = 0; i < 20; i++) {
            system.tick();
            system.printStatus();
            Thread.sleep(300);
        }

        // Internal request — passenger inside elevator 1 going to floor 12
        system.requestFloor(1, 12);

        for (int i = 0; i < 15; i++) {
            system.tick();
            system.printStatus();
            Thread.sleep(300);
        }
    }
}
```

---

## 6. Elevator Selection Algorithm Summary

```
Incoming external request at floor F, direction D:
  ├── For each eligible elevator (not MAINTENANCE, not FULL):
  │     Compute score:
  │       IDLE → |currentFloor - F|
  │       MOVING toward F, same direction as D → distance ahead
  │       Any other case → large penalty
  └── Assign to lowest-score elevator
      If all elevators overloaded → enqueue in global waiting list
```

---

## 7. Extensions

### Priority Elevator (Fire/Medical Emergency)
```java
public class PriorityElevator extends Elevator {
    private static final int EMERGENCY_FLOOR = 0;

    public void triggerMedicalEmergency(int patientFloor, int hospitalFloor) {
        clearQueues();
        // Override all requests — go directly to patient, then hospital
        addRequest(patientFloor);
        addRequest(hospitalFloor);
        setHighPriorityMode(true);
    }
}
```

### Express Elevators (Skip Floors)
```java
// Assign floors to elevator zones:
// Elevators 1-2 serve floors 1-15 (local)
// Elevators 3-4 serve floors 15-30 (express — skip 1-14)
public class ExpressElevator extends Elevator {
    private final int expressMinFloor;  // e.g., floor 15

    @Override
    public void addRequest(int floor) {
        if (floor < expressMinFloor && floor != 0) {
            throw new UnsupportedOperationException(
                "Express elevator does not serve floor " + floor);
        }
        super.addRequest(floor);
    }
}
```

### Energy Optimization: Sleep Mode
```java
// If idle for > 5 minutes, park at most-requested floor (statistically floor 1)
// Reduces door-to-door travel time for morning rush
private ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(1);

public void enableSleepMode() {
    scheduler.scheduleAtFixedRate(() -> {
        if (state == ElevatorState.IDLE && idleTimeSeconds() > 300) {
            addRequest(1); // Park at lobby
        }
    }, 0, 60, TimeUnit.SECONDS);
}
```

---

## 8. Follow-Up Interview Questions

<details>
<summary><strong>Q1: Why use TreeSet for up/down queues?</strong></summary>

TreeSet maintains sorted order. When moving UP, we need the next floor above current → `ceiling(currentFloor)`. Moving DOWN → `floor(currentFloor)`. Both are O(log n). An unsorted list would require O(n) scan. This is exactly the same data structure challenge as HDD disk scheduling, which is the mathematical foundation for the SCAN/LOOK algorithms.

</details>

<details>
<summary><strong>Q2: How do you handle the LOOK algorithm's edge case of simultaneous same-floor requests in both directions?</strong></summary>

When the elevator arrives at a floor, service ALL requests at that floor regardless of direction — passengers going both up and down can board/alight. The direction decision happens after doors close, based on which of `upQueue`/`downQueue` has the nearest pending request relative to current direction.

</details>

<details>
<summary><strong>Q3: How would you make this distributed (multiple buildings, central monitoring)?</strong></summary>

Each building's `ElevatorSystem` publishes state events to a message broker (Kafka). A central monitoring service aggregates telemetry — floor positions, door states, fault codes. Dispatch decisions remain local (latency-sensitive). Central service handles maintenance scheduling, cross-building analytics, and predictive failure detection via sensor data.

</details>

<details>
<summary><strong>Q4: How does the scoring function prevent elevator clustering?</strong></summary>

The penalty term `elevator.pendingRequestCount() * 5` discourages assigning to an already-busy elevator. This naturally spreads load. Additionally, an IDLE elevator with lower distance always wins over a busy one at the same distance, preventing all elevators from chasing the same request cluster.

</details>

<details>
<summary><strong>Q5: How would you test this system?</strong></summary>

Unit test the LOOK algorithm with fixed request sequences and assert floor visit order. Test state machine transitions — all valid and invalid transitions. Load test with 1,000 random requests across 10 floors, 4 elevators — measure average wait time. Test emergency mode ensures all elevators reach ground. Mock the tick-based engine for deterministic replay.

</details>

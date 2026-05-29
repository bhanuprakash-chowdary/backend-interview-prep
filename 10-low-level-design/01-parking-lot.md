# LLD: Parking Lot System

> One of the 5 most commonly asked LLD problems. Expected code in 45 minutes.

---

## Step 1 — Requirements Gathering

Ask these before designing. Interviewers give partial credit for good questions alone.

**Clarifying questions to ask:**

| Question | Why it matters |
|---|---|
| What types of vehicles? | Drives slot type modeling |
| Multiple floors? | Drives Floor abstraction |
| How is fee calculated? | Time-based? Flat rate? Per vehicle type? |
| Is the system distributed? | Single-process or microservice? |
| How do we find available slots? | Nearest spot? Any spot? |
| Entry/exit via tickets? | Drives Ticket and Gate modeling |

**Agreed requirements for this design:**

1. Vehicle types: Motorcycle, Car, Truck
2. Multiple floors, multiple slots per floor
3. Each slot type accommodates specific vehicle types (Motorcycle slot, Compact slot, Large slot)
4. Tickets generated at entry with timestamp; fee calculated at exit
5. Display available spots per floor per slot type
6. Parking strategy: nearest available slot from entry

---

## Step 2 — Object Modeling

### Core Entities

```
ParkingLot          ← Singleton
  ├── List<Floor>
  └── EntryGate, ExitGate

Floor
  ├── floorNumber
  └── List<ParkingSlot>

ParkingSlot
  ├── slotNumber
  ├── SlotType (MOTORCYCLE, COMPACT, LARGE)
  ├── isAvailable
  └── Vehicle (null if empty)

Vehicle (abstract)
  ├── licensePlate
  ├── VehicleType
  ├── Motorcycle extends Vehicle
  ├── Car extends Vehicle
  └── Truck extends Vehicle

Ticket
  ├── ticketId
  ├── Vehicle
  ├── ParkingSlot
  ├── entryTime
  └── exitTime

ParkingStrategy (interface)
  └── findSlot(Floor, VehicleType) → Optional<ParkingSlot>
      NearestSpotStrategy implements ParkingStrategy

FeeCalculator (interface)
  └── calculateFee(Ticket) → double
      HourlyFeeCalculator implements FeeCalculator
```

### Entity Relationships

| Relationship | Type | Meaning |
|---|---|---|
| ParkingLot → Floor | HAS-A (composition) | Floor can't exist without lot |
| Floor → ParkingSlot | HAS-A (composition) | Slot belongs to floor |
| ParkingSlot → Vehicle | HAS-A (association, nullable) | Slot may or may not hold a vehicle |
| Ticket → Vehicle | HAS-A | Ticket references the vehicle |
| Ticket → ParkingSlot | HAS-A | Ticket references the slot |

### Enums

```java
public enum VehicleType { MOTORCYCLE, CAR, TRUCK }
public enum SlotType { MOTORCYCLE, COMPACT, LARGE }
```

**Slot compatibility rule:**

| VehicleType | Compatible SlotTypes |
|---|---|
| MOTORCYCLE | MOTORCYCLE, COMPACT, LARGE |
| CAR | COMPACT, LARGE |
| TRUCK | LARGE |

---

## Step 3 — Design Patterns Applied

| Pattern | Where | Justification |
|---|---|---|
| **Singleton** | ParkingLot | Only one parking lot instance in the system |
| **Strategy** | ParkingStrategy | Slot allocation algorithm swappable (nearest, random, premium) |
| **Factory** | VehicleFactory | Create correct Vehicle subtype without switch-case in caller |
| **Observer** | SlotAvailabilityObserver | Notify display boards when slot availability changes |

---

## Step 4 — Full Java Implementation

```java
// ── Enums ───────────────────────────────────────────────────────────────────

public enum VehicleType { MOTORCYCLE, CAR, TRUCK }
public enum SlotType { MOTORCYCLE, COMPACT, LARGE }

// ── Vehicle hierarchy ───────────────────────────────────────────────────────

public abstract class Vehicle {
    private final String licensePlate;
    private final VehicleType vehicleType;

    public Vehicle(String licensePlate, VehicleType vehicleType) {
        this.licensePlate = licensePlate;
        this.vehicleType = vehicleType;
    }

    public String getLicensePlate() { return licensePlate; }
    public VehicleType getVehicleType() { return vehicleType; }
}

public class Motorcycle extends Vehicle {
    public Motorcycle(String licensePlate) {
        super(licensePlate, VehicleType.MOTORCYCLE);
    }
}

public class Car extends Vehicle {
    public Car(String licensePlate) {
        super(licensePlate, VehicleType.CAR);
    }
}

public class Truck extends Vehicle {
    public Truck(String licensePlate) {
        super(licensePlate, VehicleType.TRUCK);
    }
}

// ── VehicleFactory ──────────────────────────────────────────────────────────

public class VehicleFactory {
    public static Vehicle createVehicle(VehicleType type, String licensePlate) {
        return switch (type) {
            case MOTORCYCLE -> new Motorcycle(licensePlate);
            case CAR        -> new Car(licensePlate);
            case TRUCK      -> new Truck(licensePlate);
        };
    }
}

// ── ParkingSlot ─────────────────────────────────────────────────────────────

public class ParkingSlot {
    private final int slotId;
    private final SlotType slotType;
    private boolean isAvailable;
    private Vehicle parkedVehicle;

    public ParkingSlot(int slotId, SlotType slotType) {
        this.slotId = slotId;
        this.slotType = slotType;
        this.isAvailable = true;
    }

    public boolean canFit(VehicleType vehicleType) {
        return switch (vehicleType) {
            case MOTORCYCLE -> true;                           // fits any slot
            case CAR        -> slotType != SlotType.MOTORCYCLE;
            case TRUCK      -> slotType == SlotType.LARGE;
        };
    }

    public synchronized void park(Vehicle vehicle) {
        if (!isAvailable) throw new IllegalStateException("Slot " + slotId + " is already occupied");
        this.parkedVehicle = vehicle;
        this.isAvailable = false;
    }

    public synchronized Vehicle removeVehicle() {
        if (isAvailable) throw new IllegalStateException("Slot " + slotId + " is already empty");
        Vehicle v = this.parkedVehicle;
        this.parkedVehicle = null;
        this.isAvailable = true;
        return v;
    }

    public int getSlotId() { return slotId; }
    public SlotType getSlotType() { return slotType; }
    public boolean isAvailable() { return isAvailable; }
    public Vehicle getParkedVehicle() { return parkedVehicle; }
}

// ── Floor ───────────────────────────────────────────────────────────────────

public class Floor {
    private final int floorNumber;
    private final List<ParkingSlot> slots;

    public Floor(int floorNumber, List<ParkingSlot> slots) {
        this.floorNumber = floorNumber;
        this.slots = new ArrayList<>(slots);
    }

    public List<ParkingSlot> getSlots() { return Collections.unmodifiableList(slots); }
    public int getFloorNumber() { return floorNumber; }

    public Map<SlotType, Long> getAvailabilityDisplay() {
        return slots.stream()
            .filter(ParkingSlot::isAvailable)
            .collect(Collectors.groupingBy(ParkingSlot::getSlotType, Collectors.counting()));
    }
}

// ── Ticket ──────────────────────────────────────────────────────────────────

public class Ticket {
    private final String ticketId;
    private final Vehicle vehicle;
    private final ParkingSlot slot;
    private final Floor floor;
    private final LocalDateTime entryTime;
    private LocalDateTime exitTime;

    public Ticket(Vehicle vehicle, ParkingSlot slot, Floor floor) {
        this.ticketId = UUID.randomUUID().toString();
        this.vehicle = vehicle;
        this.slot = slot;
        this.floor = floor;
        this.entryTime = LocalDateTime.now();
    }

    public void markExit() { this.exitTime = LocalDateTime.now(); }

    public String getTicketId() { return ticketId; }
    public Vehicle getVehicle() { return vehicle; }
    public ParkingSlot getSlot() { return slot; }
    public Floor getFloor() { return floor; }
    public LocalDateTime getEntryTime() { return entryTime; }
    public LocalDateTime getExitTime() { return exitTime; }
}

// ── ParkingStrategy (Strategy Pattern) ─────────────────────────────────────

public interface ParkingStrategy {
    Optional<ParkingSlot> findSlot(List<Floor> floors, VehicleType vehicleType);
}

public class NearestSpotStrategy implements ParkingStrategy {
    @Override
    public Optional<ParkingSlot> findSlot(List<Floor> floors, VehicleType vehicleType) {
        // Scan floors in order — floor 1 is nearest to entrance
        for (Floor floor : floors) {
            for (ParkingSlot slot : floor.getSlots()) {
                if (slot.isAvailable() && slot.canFit(vehicleType)) {
                    return Optional.of(slot);
                }
            }
        }
        return Optional.empty();
    }
}

// ── FeeCalculator ───────────────────────────────────────────────────────────

public interface FeeCalculator {
    double calculateFee(Ticket ticket);
}

public class HourlyFeeCalculator implements FeeCalculator {
    private static final Map<VehicleType, Double> HOURLY_RATES = Map.of(
        VehicleType.MOTORCYCLE, 20.0,
        VehicleType.CAR,        40.0,
        VehicleType.TRUCK,      80.0
    );

    @Override
    public double calculateFee(Ticket ticket) {
        LocalDateTime exit = ticket.getExitTime() != null ? ticket.getExitTime() : LocalDateTime.now();
        long hours = ChronoUnit.HOURS.between(ticket.getEntryTime(), exit);
        long chargeableHours = Math.max(1, hours); // minimum 1 hour charge
        double rate = HOURLY_RATES.getOrDefault(ticket.getVehicle().getVehicleType(), 40.0);
        return chargeableHours * rate;
    }
}

// ── ParkingLot (Singleton) ──────────────────────────────────────────────────

public class ParkingLot {
    private static volatile ParkingLot instance;
    private final String name;
    private final List<Floor> floors;
    private final ParkingStrategy parkingStrategy;
    private final FeeCalculator feeCalculator;
    private final Map<String, Ticket> activeTickets; // ticketId → Ticket

    private ParkingLot(String name, List<Floor> floors,
                       ParkingStrategy strategy, FeeCalculator feeCalculator) {
        this.name = name;
        this.floors = new ArrayList<>(floors);
        this.parkingStrategy = strategy;
        this.feeCalculator = feeCalculator;
        this.activeTickets = new ConcurrentHashMap<>();
    }

    public static ParkingLot getInstance(String name, List<Floor> floors,
                                          ParkingStrategy strategy, FeeCalculator feeCalculator) {
        if (instance == null) {
            synchronized (ParkingLot.class) {
                if (instance == null) {
                    instance = new ParkingLot(name, floors, strategy, feeCalculator);
                }
            }
        }
        return instance;
    }

    // Entry: park vehicle, get ticket
    public Ticket parkVehicle(Vehicle vehicle) {
        Optional<ParkingSlot> slotOpt = parkingStrategy.findSlot(floors, vehicle.getVehicleType());
        if (slotOpt.isEmpty()) {
            throw new RuntimeException("No available slot for vehicle type: " + vehicle.getVehicleType());
        }

        ParkingSlot slot = slotOpt.get();
        Floor floor = findFloorForSlot(slot);

        synchronized (slot) {
            slot.park(vehicle);
        }

        Ticket ticket = new Ticket(vehicle, slot, floor);
        activeTickets.put(ticket.getTicketId(), ticket);
        System.out.println("Ticket issued: " + ticket.getTicketId()
            + " | Floor: " + floor.getFloorNumber()
            + " | Slot: " + slot.getSlotId());
        return ticket;
    }

    // Exit: calculate fee, free slot
    public double processExit(String ticketId) {
        Ticket ticket = activeTickets.remove(ticketId);
        if (ticket == null) throw new IllegalArgumentException("Invalid ticket: " + ticketId);

        ticket.markExit();
        double fee = feeCalculator.calculateFee(ticket);

        synchronized (ticket.getSlot()) {
            ticket.getSlot().removeVehicle();
        }

        System.out.printf("Exit processed. Fee: ₹%.2f for %s%n", fee,
            ticket.getVehicle().getLicensePlate());
        return fee;
    }

    public void displayAvailability() {
        System.out.println("=== " + name + " Availability ===");
        for (Floor floor : floors) {
            System.out.println("Floor " + floor.getFloorNumber() + ": "
                + floor.getAvailabilityDisplay());
        }
    }

    private Floor findFloorForSlot(ParkingSlot slot) {
        return floors.stream()
            .filter(f -> f.getSlots().contains(slot))
            .findFirst()
            .orElseThrow(() -> new IllegalStateException("Slot not found on any floor"));
    }
}
```

---

## Step 5 — Usage / Test Scenario

```java
public class ParkingLotDemo {
    public static void main(String[] args) {
        // Build floors
        List<ParkingSlot> floor1Slots = List.of(
            new ParkingSlot(1, SlotType.MOTORCYCLE),
            new ParkingSlot(2, SlotType.MOTORCYCLE),
            new ParkingSlot(3, SlotType.COMPACT),
            new ParkingSlot(4, SlotType.COMPACT),
            new ParkingSlot(5, SlotType.LARGE)
        );
        List<Floor> floors = List.of(new Floor(1, floor1Slots));

        // Initialize lot with strategy
        ParkingLot lot = ParkingLot.getInstance(
            "Central Parking",
            floors,
            new NearestSpotStrategy(),
            new HourlyFeeCalculator()
        );

        lot.displayAvailability();

        // Park vehicles
        Vehicle car1 = VehicleFactory.createVehicle(VehicleType.CAR, "MH01AB1234");
        Vehicle moto1 = VehicleFactory.createVehicle(VehicleType.MOTORCYCLE, "MH01CD5678");

        Ticket carTicket = lot.parkVehicle(car1);
        Ticket motoTicket = lot.parkVehicle(moto1);

        lot.displayAvailability();

        // Exit
        double fee = lot.processExit(carTicket.getTicketId());
        System.out.println("Total fee: ₹" + fee);

        lot.displayAvailability();
    }
}
```

---

## Step 6 — Extensibility Discussion

> [!TIP]
> This section is always asked in the last 5–10 minutes. Have clean answers ready.

**Q: How would you add EV charging support?**

> Add `SlotType.EV_CHARGING`. Create `EVChargingSlot extends ParkingSlot` with `chargingStatus`. Add `EVChargingFeeCalculator` that adds charging cost to parking fee. No changes to `ParkingLot`, `NearestSpotStrategy`, or existing slot types. Open/Closed principle respected.

**Q: How would you add dynamic/surge pricing?**

> Create `SurgePricingFeeCalculator implements FeeCalculator` that decorates `HourlyFeeCalculator` with a multiplier based on current occupancy percentage. Inject via constructor — no changes to `ParkingLot.processExit()`.

**Q: How would you scale this to a multi-location system?**

> `ParkingLot` becomes a value object, not a Singleton. A `ParkingNetwork` (Singleton or singleton-per-region) manages `Map<locationId, ParkingLot>`. A `ParkingSearchService` can find nearest lot with availability across all locations. Tickets get a `locationId` prefix.

**Q: How would you handle concurrent parking (multiple entry gates)?**

> `ParkingSlot.park()` is already `synchronized`. However, `findSlot` + `park` needs to be atomic. Use `ReentrantLock` per floor or optimistic locking: `findSlot` returns a candidate, attempt to acquire slot lock, if slot was taken meanwhile, retry. This avoids a global lock on the entire floor.

---

## Interview Tips — Parking Lot Specific

> [!WARNING]
> Common mistakes that kill scores:

1. **Not making `park()` synchronized** — Interviewers always ask "what if two cars try to take the same spot?"
2. **Making ParkingLot a static utility class** — Use Singleton with proper double-checked locking
3. **Hard-coding slot-vehicle compatibility** — Use the `canFit()` method on `ParkingSlot`, not a switch-case in `ParkingLot`
4. **Forgetting minimum charge** — At least 1 hour is a real-world rule; put it in `FeeCalculator`
5. **Not using an interface for ParkingStrategy** — The interviewer WILL ask "how would you change the allocation strategy?"

**Common follow-up questions:**

- "Design the display board that shows available slots" → Observer pattern
- "How would you add a reservation system?" → Pre-booking adds a `ReservedSlot` state
- "How do you handle VIP parking?" → Priority strategy or reserved floor designation
- "What if the parking lot has monthly subscribers?" → Add `SubscriberFeeCalculator` implementing `FeeCalculator`

---

## Revision Cheatsheet

```
Entities:     ParkingLot(Singleton) → Floor → ParkingSlot → Vehicle
Ticket:       vehicleId + slotId + floorId + entryTime + exitTime
Patterns:     Singleton(lot), Strategy(allocation+fee), Factory(vehicles), Observer(display)
Sync:         slot.park() is synchronized; find+park needs atomic flow
Enums:        VehicleType{MOTORCYCLE,CAR,TRUCK}, SlotType{MOTORCYCLE,COMPACT,LARGE}
Fit rule:     Motorcycle→any, Car→COMPACT+LARGE, Truck→LARGE only
Fee:          HourlyFeeCalculator, min 1 hour, rates per vehicle type
Extensibility: EV=new SlotType+Decorator, Surge=new FeeCalculator, Multi-loc=remove Singleton
```

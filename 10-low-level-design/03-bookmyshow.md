# BookMyShow — Low-Level Design

> **Interview tier**: L5/Senior | **Round type**: LLD Design + Coding  
> **Core challenge**: Concurrent seat booking at scale — this is what interviewers focus on

---

## 1. Requirements

### Functional
| # | Requirement |
|---|-------------|
| 1 | Search movies by city, language, genre, rating |
| 2 | Browse theaters and showtimes for a movie |
| 3 | View seat layout — availability, type, pricing |
| 4 | Select seats (hold temporarily) |
| 5 | Complete booking with payment |
| 6 | Cancel booking — full or partial |
| 7 | Send notifications (SMS, email, push) post-booking/cancellation |
| 8 | View booking history |

### Non-Functional
| Concern | Target |
|---------|--------|
| Peak load (IPL final, blockbuster) | 100K concurrent users, spike to 500K |
| Seat consistency | No double-booking under any race condition |
| Page load | < 3 seconds for movie search and seat layout |
| Booking latency | < 5 seconds end-to-end (hold → payment → confirm) |
| Availability | 99.9% uptime |

---

## 2. Object Modeling

### Domain Hierarchy
```
City → Theater → Screen → Show → Seat
Movie → Genre, Language, Rating
Booking → User, Show, List<Seat>, Payment
```

### Enums

```java
public enum SeatType {
    REGULAR, PREMIUM, RECLINER
}

public enum SeatStatus {
    AVAILABLE, HELD, BOOKED, BLOCKED
}

public enum BookingStatus {
    PENDING, CONFIRMED, CANCELLED, PAYMENT_FAILED
}

public enum Genre {
    ACTION, COMEDY, DRAMA, THRILLER, HORROR, ROMANCE, SCI_FI
}

public enum Language {
    HINDI, ENGLISH, TAMIL, TELUGU, KANNADA, MALAYALAM
}
```

### Core Domain Classes

```java
// City.java
public class City {
    private String cityId;
    private String name;
    private List<Theater> theaters;
}

// Theater.java
public class Theater {
    private String theaterId;
    private String name;
    private String address;
    private City city;
    private List<Screen> screens;
    private List<Amenity> amenities; // parking, food court, etc.
}

// Screen.java
public class Screen {
    private String screenId;
    private String name;         // "Screen 1", "Audi 2"
    private Theater theater;
    private int totalRows;
    private int seatsPerRow;
    private List<Seat> seats;
    private ScreenType type;     // STANDARD, IMAX, DOLBY
}

// Movie.java
public class Movie {
    private String movieId;
    private String title;
    private String description;
    private int durationMinutes;
    private Genre genre;
    private Language language;
    private String rating;       // UA, A, U
    private double imdbScore;
    private String posterUrl;
    private LocalDate releaseDate;
}

// Show.java
public class Show {
    private String showId;
    private Movie movie;
    private Screen screen;
    private LocalDateTime startTime;
    private LocalDateTime endTime;
    private Map<String, Double> seatPricing; // SeatType → price
    private ShowStatus status;   // SCHEDULED, ONGOING, COMPLETED, CANCELLED
}

// Seat.java
@Entity
public class Seat {
    @Id
    private String seatId;
    private String row;
    private int number;
    private SeatType seatType;
    private Screen screen;

    @Version
    private Long version;        // For optimistic locking

    @Enumerated(EnumType.STRING)
    private SeatStatus status;
}

// User.java
public class User {
    private String userId;
    private String name;
    private String email;
    private String phoneNumber;
    private List<Booking> bookingHistory;
}

// Booking.java
public class Booking {
    private String bookingId;
    private User user;
    private Show show;
    private List<Seat> seats;
    private double totalAmount;
    private BookingStatus status;
    private LocalDateTime bookingTime;
    private Payment payment;
}

// Payment.java
public class Payment {
    private String paymentId;
    private String bookingId;
    private double amount;
    private PaymentMethod method;  // UPI, CARD, WALLET, NET_BANKING
    private PaymentStatus status;  // PENDING, SUCCESS, FAILED, REFUNDED
    private LocalDateTime timestamp;
    private String transactionRef;
}
```

---

## 3. The Core Challenge: Concurrent Seat Booking

### The Problem

1,000 users clicking "Book" on Row D, Seat 12 of the same show simultaneously.  
Only one must succeed. The other 999 must see a failure or alternative.

### Solution 1: Optimistic Locking (`@Version` on Seat)

```java
// JPA handles version-checking automatically
@Entity
public class Seat {
    @Version
    private Long version;
    private SeatStatus status;
}

// In service layer:
seat.setStatus(SeatStatus.BOOKED);
seatRepository.save(seat);
// If another thread modified seat between read and write:
// Throws OptimisticLockException → retry or show "seat unavailable"
```

**Pros**: Simple, database-native  
**Cons**: High retry rate under peak load, thrashes DB with version conflicts

### Solution 2: Redis-Based Seat Hold (Recommended)

```java
// Redis key: seat:{showId}:{seatId}:hold
// Value: userId
// TTL: 120 seconds
String key = "seat:" + showId + ":" + seatId + ":hold";
Boolean held = redisTemplate.opsForValue().setIfAbsent(key, userId, Duration.ofSeconds(120));
// SETNX — atomic, only first caller wins
```

**Pros**: Extremely fast (microsecond latency), atomic SETNX, TTL auto-expires abandoned holds  
**Cons**: Redis must be highly available (use Sentinel/Cluster)

### Solution 3: Pessimistic Locking (SELECT FOR UPDATE)

```sql
SELECT * FROM seats WHERE seat_id = ? AND show_id = ? FOR UPDATE;
```

**Verdict**: Kills throughput under load. Rows locked for entire transaction duration.  
Only viable for very low-volume systems.

---

## 4. Production Seat Booking Flow

```
User selects seats
      │
      ▼
Redis SETNX seat:showId:seatId:hold → userId (TTL 120s)
      │ success? ─── NO ──→ "Seat already held by another user"
      │ YES
      ▼
Payment page (2-minute timer shown to user)
      │
      ├── Payment SUCCESS
      │       │
      │       ▼
      │   DB Transaction:
      │     UPDATE seats SET status = BOOKED
      │     INSERT INTO bookings
      │     DEL Redis hold key
      │     → Send confirmation notification
      │
      └── Payment FAILED / Timeout
              │
              ▼
          Redis TTL expires automatically
          Seats become available again
```

---

## 5. Full Java Implementation

```java
// SeatHoldService.java
@Service
public class SeatHoldService {

    private static final String HOLD_KEY_PREFIX = "seat:hold:";
    private static final long HOLD_TTL_SECONDS = 120;

    @Autowired
    private StringRedisTemplate redisTemplate;

    public boolean holdSeats(String showId, List<String> seatIds, String userId) {
        List<String> heldKeys = new ArrayList<>();
        try {
            for (String seatId : seatIds) {
                String key = buildKey(showId, seatId);
                Boolean success = redisTemplate.opsForValue()
                    .setIfAbsent(key, userId, Duration.ofSeconds(HOLD_TTL_SECONDS));
                if (Boolean.TRUE.equals(success)) {
                    heldKeys.add(key);
                } else {
                    // Rollback already-held seats for this user
                    releaseHolds(heldKeys);
                    return false;
                }
            }
            return true;
        } catch (Exception e) {
            releaseHolds(heldKeys);
            throw new SeatHoldException("Failed to hold seats", e);
        }
    }

    public void releaseHolds(List<String> keys) {
        if (!keys.isEmpty()) {
            redisTemplate.delete(keys);
        }
    }

    public void releaseSeats(String showId, List<String> seatIds) {
        List<String> keys = seatIds.stream()
            .map(id -> buildKey(showId, id))
            .collect(Collectors.toList());
        releaseHolds(keys);
    }

    public boolean isHeldByUser(String showId, String seatId, String userId) {
        String value = redisTemplate.opsForValue().get(buildKey(showId, seatId));
        return userId.equals(value);
    }

    private String buildKey(String showId, String seatId) {
        return HOLD_KEY_PREFIX + showId + ":" + seatId;
    }
}

// BookingService.java
@Service
@Transactional
public class BookingService {

    @Autowired private SeatHoldService seatHoldService;
    @Autowired private SeatRepository seatRepository;
    @Autowired private BookingRepository bookingRepository;
    @Autowired private PaymentService paymentService;
    @Autowired private NotificationService notificationService;

    public BookingResponse initiateBooking(BookingRequest request) {
        String showId = request.getShowId();
        List<String> seatIds = request.getSeatIds();
        String userId = request.getUserId();

        // Step 1: Validate seats are AVAILABLE in DB
        List<Seat> seats = seatRepository.findAllById(seatIds);
        validateSeatsAvailable(seats);

        // Step 2: Hold seats in Redis
        boolean held = seatHoldService.holdSeats(showId, seatIds, userId);
        if (!held) {
            throw new SeatsUnavailableException("One or more seats are already held");
        }

        // Step 3: Calculate pricing
        double totalAmount = calculateTotal(seats, request.getShowId());

        // Step 4: Create PENDING booking record
        Booking booking = createPendingBooking(userId, showId, seats, totalAmount);
        bookingRepository.save(booking);

        return BookingResponse.builder()
            .bookingId(booking.getBookingId())
            .amount(totalAmount)
            .holdExpiresAt(LocalDateTime.now().plusSeconds(120))
            .build();
    }

    public BookingConfirmation confirmBooking(String bookingId, PaymentDetails paymentDetails) {
        Booking booking = bookingRepository.findById(bookingId)
            .orElseThrow(() -> new BookingNotFoundException(bookingId));

        // Step 1: Process payment
        PaymentResult result = paymentService.processPayment(paymentDetails, booking.getTotalAmount());

        if (result.isSuccess()) {
            // Step 2: Mark seats as BOOKED in DB
            List<String> seatIds = booking.getSeats().stream()
                .map(Seat::getSeatId).collect(Collectors.toList());

            seatRepository.bulkUpdateStatus(seatIds, SeatStatus.BOOKED);

            // Step 3: Update booking status
            booking.setStatus(BookingStatus.CONFIRMED);
            booking.setPayment(result.getPayment());
            bookingRepository.save(booking);

            // Step 4: Release Redis hold (DB is now source of truth)
            seatHoldService.releaseSeats(booking.getShow().getShowId(), seatIds);

            // Step 5: Send notification async
            notificationService.sendBookingConfirmation(booking);

            return BookingConfirmation.success(booking);
        } else {
            booking.setStatus(BookingStatus.PAYMENT_FAILED);
            bookingRepository.save(booking);
            // Redis TTL will naturally expire, freeing seats
            return BookingConfirmation.failure("Payment failed: " + result.getErrorMessage());
        }
    }

    public CancellationResult cancelBooking(String bookingId, List<String> seatIdsToCancel) {
        Booking booking = bookingRepository.findById(bookingId)
            .orElseThrow(() -> new BookingNotFoundException(bookingId));

        if (booking.getStatus() != BookingStatus.CONFIRMED) {
            throw new InvalidBookingStateException("Can only cancel CONFIRMED bookings");
        }

        // Calculate refund
        double refundAmount = refundCalculator.calculate(booking, seatIdsToCancel);

        // Free seats
        seatRepository.bulkUpdateStatus(seatIdsToCancel, SeatStatus.AVAILABLE);

        // Process refund
        paymentService.refund(booking.getPayment().getPaymentId(), refundAmount);

        // Update booking (partial or full cancellation)
        if (seatIdsToCancel.size() == booking.getSeats().size()) {
            booking.setStatus(BookingStatus.CANCELLED);
        }
        bookingRepository.save(booking);

        notificationService.sendCancellationNotification(booking, refundAmount);
        return new CancellationResult(refundAmount, booking.getStatus());
    }

    private void validateSeatsAvailable(List<Seat> seats) {
        List<String> unavailable = seats.stream()
            .filter(s -> s.getStatus() != SeatStatus.AVAILABLE)
            .map(Seat::getSeatId)
            .collect(Collectors.toList());
        if (!unavailable.isEmpty()) {
            throw new SeatsUnavailableException("Seats not available: " + unavailable);
        }
    }

    private double calculateTotal(List<Seat> seats, String showId) {
        Show show = showRepository.findById(showId).orElseThrow();
        return seats.stream()
            .mapToDouble(seat -> show.getSeatPricing().get(seat.getSeatType().name()))
            .sum();
    }
}
```

---

## 6. Database Schema

```sql
CREATE TABLE movies (
    movie_id     VARCHAR(36) PRIMARY KEY,
    title        VARCHAR(255) NOT NULL,
    duration_min INT,
    genre        VARCHAR(50),
    language     VARCHAR(50),
    rating       VARCHAR(10),
    imdb_score   DECIMAL(3,1),
    release_date DATE
);

CREATE TABLE theaters (
    theater_id VARCHAR(36) PRIMARY KEY,
    name       VARCHAR(255),
    address    TEXT,
    city_id    VARCHAR(36),
    INDEX idx_city (city_id)
);

CREATE TABLE screens (
    screen_id   VARCHAR(36) PRIMARY KEY,
    theater_id  VARCHAR(36),
    name        VARCHAR(100),
    total_seats INT,
    type        VARCHAR(20),
    FOREIGN KEY (theater_id) REFERENCES theaters(theater_id)
);

CREATE TABLE shows (
    show_id    VARCHAR(36) PRIMARY KEY,
    movie_id   VARCHAR(36),
    screen_id  VARCHAR(36),
    start_time DATETIME,
    end_time   DATETIME,
    status     VARCHAR(20),
    INDEX idx_movie_time (movie_id, start_time),
    INDEX idx_screen_time (screen_id, start_time)
);

CREATE TABLE seats (
    seat_id   VARCHAR(36) PRIMARY KEY,
    screen_id VARCHAR(36),
    row_name  VARCHAR(5),
    seat_num  INT,
    seat_type VARCHAR(20),
    status    VARCHAR(20) DEFAULT 'AVAILABLE',
    version   BIGINT DEFAULT 0,
    INDEX idx_screen_status (screen_id, status)
);

CREATE TABLE bookings (
    booking_id    VARCHAR(36) PRIMARY KEY,
    user_id       VARCHAR(36),
    show_id       VARCHAR(36),
    total_amount  DECIMAL(10,2),
    status        VARCHAR(20),
    booking_time  DATETIME,
    INDEX idx_user (user_id),
    INDEX idx_show (show_id)
);

CREATE TABLE booking_seats (
    booking_id VARCHAR(36),
    seat_id    VARCHAR(36),
    price_paid DECIMAL(10,2),
    PRIMARY KEY (booking_id, seat_id)
);

CREATE TABLE payments (
    payment_id    VARCHAR(36) PRIMARY KEY,
    booking_id    VARCHAR(36),
    amount        DECIMAL(10,2),
    method        VARCHAR(30),
    status        VARCHAR(20),
    txn_ref       VARCHAR(100),
    created_at    DATETIME,
    UNIQUE KEY uk_booking (booking_id)
);
```

---

## 7. Pricing Strategy

```java
// Strategy Pattern for pricing
public interface PricingStrategy {
    double calculatePrice(Seat seat, Show show);
}

public class BasePricingStrategy implements PricingStrategy {
    private static final Map<SeatType, Double> BASE_PRICES = Map.of(
        SeatType.REGULAR,  150.0,
        SeatType.PREMIUM,  250.0,
        SeatType.RECLINER, 400.0
    );

    @Override
    public double calculatePrice(Seat seat, Show show) {
        return BASE_PRICES.get(seat.getSeatType());
    }
}

public class WeekendSurgePricingStrategy implements PricingStrategy {
    private final PricingStrategy base;
    private static final double WEEKEND_MULTIPLIER = 1.25;

    public WeekendSurgePricingStrategy(PricingStrategy base) {
        this.base = base;
    }

    @Override
    public double calculatePrice(Seat seat, Show show) {
        double basePrice = base.calculatePrice(seat, show);
        DayOfWeek day = show.getStartTime().getDayOfWeek();
        if (day == DayOfWeek.SATURDAY || day == DayOfWeek.SUNDAY) {
            return basePrice * WEEKEND_MULTIPLIER;
        }
        return basePrice;
    }
}

public class FirstDayFirstShowPricingStrategy implements PricingStrategy {
    private final PricingStrategy base;

    public FirstDayFirstShowPricingStrategy(PricingStrategy base) {
        this.base = base;
    }

    @Override
    public double calculatePrice(Seat seat, Show show) {
        double basePrice = base.calculatePrice(seat, show);
        boolean isReleaseDay = show.getMovie().getReleaseDate()
            .equals(show.getStartTime().toLocalDate());
        return isReleaseDay ? basePrice * 1.5 : basePrice;
    }
}

// Composed pricing using decorator chain
PricingStrategy strategy = new FirstDayFirstShowPricingStrategy(
    new WeekendSurgePricingStrategy(
        new BasePricingStrategy()
    )
);
```

---

## 8. Cancellation & Refund

```java
public class RefundCalculator {

    // Refund policy: more time before show = more refund
    public double calculate(Booking booking, List<String> cancelSeatIds) {
        LocalDateTime showTime = booking.getShow().getStartTime();
        long hoursUntilShow = ChronoUnit.HOURS.between(LocalDateTime.now(), showTime);

        double refundRate;
        if (hoursUntilShow > 24)       refundRate = 1.00;  // Full refund
        else if (hoursUntilShow > 12)  refundRate = 0.75;  // 75% refund
        else if (hoursUntilShow > 4)   refundRate = 0.50;  // 50% refund
        else if (hoursUntilShow > 1)   refundRate = 0.25;  // 25% refund
        else                           refundRate = 0.00;  // No refund

        double cancelledAmount = booking.getSeats().stream()
            .filter(s -> cancelSeatIds.contains(s.getSeatId()))
            .mapToDouble(s -> booking.getPricePaidForSeat(s.getSeatId()))
            .sum();

        return cancelledAmount * refundRate;
    }
}
```

---

## 9. Scalability: Virtual Queue for Peak Load

```java
// BookingQueueService.java — For ultra-high demand shows (IPL, blockbusters)
@Service
public class BookingQueueService {

    private static final String QUEUE_KEY = "booking:queue:";

    @Autowired
    private StringRedisTemplate redisTemplate;

    // Add user to virtual queue
    public long joinQueue(String showId, String userId) {
        String key = QUEUE_KEY + showId;
        double score = System.currentTimeMillis(); // FIFO by timestamp
        redisTemplate.opsForZSet().add(key, userId, score);
        return redisTemplate.opsForZSet().rank(key, userId) + 1; // Queue position
    }

    // Get next N users from queue for processing
    public Set<String> pollNextBatch(String showId, int batchSize) {
        String key = QUEUE_KEY + showId;
        Set<String> batch = redisTemplate.opsForZSet().range(key, 0, batchSize - 1);
        redisTemplate.opsForZSet().removeRange(key, 0, batchSize - 1);
        return batch;
    }

    // Position in queue (shown to user as "You are #4521 in queue")
    public long getPosition(String showId, String userId) {
        Long rank = redisTemplate.opsForZSet().rank(QUEUE_KEY + showId, userId);
        return rank != null ? rank + 1 : -1;
    }
}
```

**Architecture for peak load**:
- Incoming booking requests → Kafka topic `booking-requests`
- Consumer group processes in order, one consumer per show partition
- Eliminates thundering herd on DB; natural backpressure

---

## 10. Follow-Up Interview Questions

<details>
<summary><strong>Q1: How do you prevent double-booking if Redis fails mid-operation?</strong></summary>

Use Redis Sentinel (3-node) or Redis Cluster for HA. Add a DB-level unique constraint on `(show_id, seat_id, status='BOOKED')`. The seat hold in Redis is advisory — the DB commit is the final authority. If Redis fails after hold but before payment, the seat appears available again (safe failure mode). Never mark a seat as BOOKED in DB without first verifying payment success within a single transaction.

</details>

<details>
<summary><strong>Q2: How does seat layout rendering work at scale?</strong></summary>

Seat availability is read-heavy. Cache the seat layout (with statuses) in Redis as a Hash per show: `show:seats:{showId}` → field:seatId → value:status. Invalidate on every booking/cancellation. Use a CDN for the seat map image. Return only changed statuses via Server-Sent Events (SSE) for real-time updates.

</details>

<details>
<summary><strong>Q3: How do you handle payment gateway timeouts?</strong></summary>

Implement idempotency keys per booking attempt. On timeout, poll payment gateway for status before deciding. If truly unknown → mark booking as PENDING, run a background reconciliation job every 5 minutes. Redis hold TTL (120s) handles the seat release automatically on full timeout.

</details>

<details>
<summary><strong>Q4: How would you design the notification system?</strong></summary>

Decouple completely via event sourcing: `BookingConfirmedEvent` published to Kafka. Notification microservice consumes and fans out to SMS gateway (Twilio), email (SES), and push (FCM). Retry with exponential backoff. This ensures core booking flow is never blocked by notification failures.

</details>

<details>
<summary><strong>Q5: How do you design the search/discovery layer?</strong></summary>

Movies and shows are indexed in Elasticsearch. Fields: city, language, genre, rating, showtimes. Search hits ES, returns movie/show metadata. Seat availability checked separately from primary DB (or Redis). Apply cache headers aggressively on movie detail pages — content rarely changes.

</details>

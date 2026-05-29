# Streams and Lambdas — Functional Depth Beyond Syntax

> [!NOTE]
> Streams and lambdas questions in senior interviews are not about syntax — the interviewer assumes you can write a `filter().map().collect()`. The real questions probe lazy evaluation, `Spliterator` internals, parallel stream pitfalls, and custom `Collector` design. These questions filter engineers who use streams idiomatically from those who understand why they work.

---

## 1. Why Streams Matter in Interviews

Senior-level stream questions reveal two things:
1. **Code quality signal:** Can you write readable, correct, idiomatic Java 8+ code? Or do you still write imperative loops for everything?
2. **Depth signal:** Do you understand what happens *under the hood* when you chain `filter`, `flatMap`, and `collect`? Can you reason about performance?

Questions like "When would you NOT use parallel streams?" and "What is a Spliterator?" separate the top 20% from the rest.

---

## 2. Stream Internals — Lazy Evaluation

### 2.1 The Pipeline Model

```
Stream pipeline:
Source (Collection, array, I/O, generator)
    │
    ▼
Intermediate operations (lazy — no execution until terminal op)
    │  filter(predicate)
    │  map(function)
    │  flatMap(function)
    │  sorted(comparator)  ← stateful (must see all elements)
    │  distinct()          ← stateful
    │  limit(n)            ← short-circuit
    │  peek(consumer)      ← debugging only
    ▼
Terminal operation (triggers execution)
    │  collect(collector)
    │  forEach(consumer)
    │  reduce(identity, accumulator)
    │  count()
    │  findFirst()         ← short-circuit
    │  anyMatch(predicate) ← short-circuit
    │  toList()            ← Java 16+
```

**Lazy evaluation means:** calling `filter()` or `map()` does NOT process any elements. It builds a pipeline (linked list of operations). Only when a terminal operation is called does execution begin.

```java
List<String> names = List.of("Alice", "Bob", "Charlie", "David");

// No execution yet — just pipeline construction:
Stream<String> stream = names.stream()
    .filter(s -> {
        System.out.println("filter: " + s); // Never prints here
        return s.length() > 3;
    })
    .map(s -> {
        System.out.println("map: " + s); // Never prints here either
        return s.toUpperCase();
    });

System.out.println("Pipeline built");

// Execution starts HERE when terminal op is called:
List<String> result = stream.collect(Collectors.toList());

// Output order:
// Pipeline built
// filter: Alice  ← filter + map execute per-element, not all-filter then all-map
// map: Alice
// filter: Bob    ← Bob filtered out, map never runs for Bob
// filter: Charlie
// map: Charlie
// filter: David
// map: David
```

**Key insight:** Operations execute **vertically** (one element through the full pipeline), not **horizontally** (all elements through one stage, then all through the next). This enables short-circuit optimization.

### 2.2 Short-Circuit Optimization

```java
// findFirst() with filter — stops as soon as match is found:
Optional<String> first = largeList.stream()
    .filter(s -> s.startsWith("Z"))
    .findFirst();
// If first element starts with "Z", only one element is processed.
// Without short-circuit: would need to process all elements.

// limit() with expensive source:
Stream.iterate(0, n -> n + 1)  // Infinite stream
    .filter(n -> n % 2 == 0)
    .limit(10)                  // Short-circuit: stop after 10 elements
    .collect(Collectors.toList());
// Without limit(), this would run forever. limit() makes it terminate.

// anyMatch short-circuits:
boolean hasLong = names.stream()
    .anyMatch(s -> s.length() > 10);
// Stops at the first match — doesn't check remaining elements
```

### 2.3 Spliterator — The Source of Parallelism

`Spliterator` (Splittable Iterator) is the mechanism that enables both sequential and parallel streaming.

```java
// Every Collection has a spliterator():
Spliterator<String> spliterator = list.spliterator();

// Key operations:
spliterator.tryAdvance(e -> process(e)); // Process next element
spliterator.forEachRemaining(e -> process(e)); // Process all remaining

// The key method for parallelism:
Spliterator<String> prefix = spliterator.trySplit();
// Splits the source in half (approximately)
// 'prefix' covers the first half, 'spliterator' covers the second half
// ForkJoinPool uses this to distribute work across threads

// Spliterator characteristics (affect optimization decisions):
// SIZED: knows its size (List → yes, filter result → no)
// ORDERED: has defined encounter order (List → yes, HashSet → no)  
// SORTED: elements are sorted (TreeSet → yes, ArrayList → no)
// DISTINCT: no duplicates (Set → yes, List → no)
// IMMUTABLE: source cannot be modified during traversal
// CONCURRENT: source is safely modifiable during traversal

// Why characteristics matter:
// SIZED + SUBSIZED → parallel split is equally balanced → better parallelism
// ORDERED → parallel streams must maintain relative order → extra overhead
// For best parallel performance: SIZED, non-ORDERED sources (HashSet, arrays)
```

---

## 3. Parallel Streams

### 3.1 ForkJoinPool.commonPool()

```java
// Parallel streams use ForkJoinPool.commonPool() by default
// Common pool size = Runtime.getRuntime().availableProcessors() - 1

// Check what's running in a parallel stream:
list.parallelStream()
    .forEach(item -> 
        System.out.println(Thread.currentThread().getName())); 
// Prints: ForkJoinPool.commonPool-worker-1, ..., main

// Problem: All parallel streams in your JVM share ONE common pool
// A slow parallel stream can block other parallel operations
// Example: A slow PDF processing parallelStream() can delay your fast
//          payment validation parallelStream()
```

### 3.2 When Parallel Helps vs Hurts

```java
// Parallel helps when:
// 1. Large dataset (overhead < parallelism benefit)
// 2. CPU-intensive operations per element
// 3. Source is easily splittable (ArrayList, arrays — not LinkedList, I/O streams)
// 4. No shared mutable state in operations

// Parallel HURTS when:
// 1. Small dataset — thread coordination overhead > computation
// 2. I/O-bound operations (waiting for network/DB — threads block)
// 3. Source is not splittable (LinkedList splits poorly — O(n) to reach middle)
// 4. ORDERED stream with stateful operations (distinct(), sorted()) — 
//    must merge-sort results, complex coordination

// Rough threshold: parallel is worth considering at > 10,000 elements
// with non-trivial per-element computation. Benchmark with JMH.

// Example: CPU-intensive, large dataset — parallel wins
long count = IntStream.range(0, 10_000_000)
    .parallel()
    .filter(n -> isPrime(n)) // CPU-intensive
    .count();

// Example: Parallel HURTS here
List<String> urls = List.of("url1", "url2", "url3");
urls.parallelStream()
    .map(url -> httpClient.get(url)) // I/O bound — threads block, not useful
    .collect(Collectors.toList());
// Use CompletableFuture with a custom executor instead for I/O-bound parallelism
```

### 3.3 Thread Safety in Parallel Streams

```java
// CLASSIC BUG: mutable shared state in parallel stream
List<Integer> results = new ArrayList<>(); // Not thread-safe

list.parallelStream()
    .filter(n -> n > 0)
    .forEach(n -> results.add(n)); // DATA RACE — ArrayList.add() is not thread-safe
// Result: wrong size, missing elements, ArrayIndexOutOfBoundsException

// Fix 1: Use thread-safe collector (preferred)
List<Integer> results = list.parallelStream()
    .filter(n -> n > 0)
    .collect(Collectors.toList()); // Collectors handle thread safety internally

// Fix 2: Use concurrent collection
List<Integer> results = new CopyOnWriteArrayList<>(); // Safe but slow
list.parallelStream().filter(n -> n > 0).forEach(results::add);

// Fix 3: Use reduce (no shared state)
int sum = list.parallelStream()
    .filter(n -> n > 0)
    .reduce(0, Integer::sum); // reduce is inherently thread-safe
```

### 3.4 Custom ForkJoinPool for Parallel Streams

```java
// Override the common pool for a specific parallel stream:
ForkJoinPool customPool = new ForkJoinPool(4); // 4 threads

try {
    List<Result> results = customPool.submit(() ->
        largeList.parallelStream()
            .map(this::expensiveCompute)
            .collect(Collectors.toList())
    ).get();
} finally {
    customPool.shutdown();
}

// WHY: 
// - Isolate slow operations from common pool (don't starve other parallelStream calls)
// - Set a different thread count (e.g., fewer threads to limit CPU usage)
// - Use a named pool with custom ThreadFactory for monitoring
```

---

## 4. Collectors Internals

### 4.1 Collector Contract

A `Collector<T, A, R>` is defined by:
- `T`: input element type
- `A`: mutable accumulation type (intermediate container)
- `R`: result type
- `supplier()`: creates the accumulation container
- `accumulator()`: adds one element to container
- `combiner()`: merges two containers (for parallel)
- `finisher()`: transforms container to result
- `characteristics()`: flags (CONCURRENT, UNORDERED, IDENTITY_FINISH)

### 4.2 Common Collector Pitfalls

```java
// toMap() with duplicate keys — throws by default:
Map<String, User> byName = users.stream()
    .collect(Collectors.toMap(
        User::getName,
        user -> user
    ));
// If two users have same name: IllegalStateException: Duplicate key

// Fix: provide merge function
Map<String, User> byName = users.stream()
    .collect(Collectors.toMap(
        User::getName,
        user -> user,
        (u1, u2) -> u1  // Keep first on duplicate key
    ));

// groupingBy — groups into List by default:
Map<Department, List<Employee>> byDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::getDepartment));

// groupingBy with downstream collector:
Map<Department, Long> headcountByDept = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.counting()     // Downstream: count per group
    ));

Map<Department, Double> avgSalaryByDept = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.averagingDouble(Employee::getSalary)
    ));

// partitioningBy — two groups: true/false
Map<Boolean, List<Employee>> seniorJunior = employees.stream()
    .collect(Collectors.partitioningBy(e -> e.getYears() >= 5));
List<Employee> senior = seniorJunior.get(true);
List<Employee> junior = seniorJunior.get(false);
```

### 4.3 Custom Collector Implementation

```java
// Custom Collector: collect to a custom bounded container
public class BoundedListCollector<T> 
        implements Collector<T, List<T>, List<T>> {

    private final int maxSize;

    BoundedListCollector(int maxSize) { this.maxSize = maxSize; }

    @Override
    public Supplier<List<T>> supplier() {
        return ArrayList::new; // Create empty accumulation container
    }

    @Override
    public BiConsumer<List<T>, T> accumulator() {
        return (list, element) -> {
            if (list.size() < maxSize) list.add(element);
            // Silently drop elements beyond maxSize
        };
    }

    @Override
    public BinaryOperator<List<T>> combiner() {
        return (list1, list2) -> {
            // For parallel streams: merge two partial results
            list1.addAll(list2.subList(0, 
                Math.min(list2.size(), maxSize - list1.size())));
            return list1;
        };
    }

    @Override
    public Function<List<T>, List<T>> finisher() {
        return Function.identity(); // No transformation needed
    }

    @Override
    public Set<Characteristics> characteristics() {
        return Set.of(Characteristics.IDENTITY_FINISH);
    }
}

// Usage:
List<Integer> top10 = numbers.stream()
    .sorted(Comparator.reverseOrder())
    .collect(new BoundedListCollector<>(10));
```

---

## 5. Optional Best Practices

### 5.1 What Optional Is For

`Optional` is a return type signal: "this method may not return a value." It is NOT a general-purpose null replacement.

```java
// CORRECT use of Optional — return type indicating absence:
public Optional<User> findById(String id) {
    return repository.findById(id); // Returns Optional.empty() if not found
}

// Consuming:
findById(id)
    .map(User::getName)            // Transform if present
    .filter(name -> !name.isEmpty())
    .orElse("Anonymous");          // Default if absent

findById(id)
    .orElseThrow(() -> new UserNotFoundException(id)); // Throw if absent

findById(id)
    .ifPresent(user -> sendWelcomeEmail(user)); // Execute if present
```

### 5.2 What Optional Is NOT For

```java
// WRONG: Optional as field type
class User {
    private Optional<String> middleName; // Never do this
    // Breaks serialization (Optional is not Serializable)
    // Adds overhead for every field access
    // Use @Nullable annotation or null check instead
}

// WRONG: Optional as method parameter
void process(Optional<String> input) { // Never do this
    // Forces callers to wrap nulls in Optional
    // Just use @Nullable String input and null check
}

// WRONG: Optional.get() without isPresent() check
String name = findById(id).get(); // Throws NoSuchElementException if empty
// Never call get() without orElse/orElseThrow/ifPresent

// WRONG: Testing for null after getting Optional
Optional<User> opt = findById(id);
if (opt != null && opt.isPresent()) { // Optional itself is never null
    // Optional should always be non-null — the API contract guarantees it
}
```

### 5.3 flatMap for Chaining

```java
// Without flatMap — awkward nested Optional:
Optional<Optional<String>> nested = user
    .map(u -> findAddressById(u.getAddressId())); // Returns Optional<Optional<Address>>

// With flatMap — flat chain:
Optional<String> city = findUserById(userId)
    .flatMap(user -> findAddressById(user.getAddressId()))
    .flatMap(address -> Optional.ofNullable(address.getCity()))
    .filter(city -> !city.isEmpty());
// flatMap unwraps the inner Optional — no nesting
```

---

## 6. Functional Interfaces and Method References

### 6.1 The Core Four

```java
// Predicate<T>: T → boolean (filter condition)
Predicate<String> isLong = s -> s.length() > 10;
Predicate<String> isLongAndUpperCase = isLong.and(s -> s.equals(s.toUpperCase()));
Predicate<String> isLongOrShort = isLong.or(s -> s.length() < 3);
Predicate<String> isShort = isLong.negate();

// Function<T, R>: T → R (transform)
Function<String, Integer> strLen = String::length;
Function<String, String> trim = String::trim;
Function<String, String> trimAndLen = trim.andThen(String::toUpperCase); // chain
Function<Integer, Integer> doubleIt = n -> n * 2;
Function<Integer, Integer> addTen = n -> n + 10;
Function<Integer, Integer> doubleThenAdd = doubleIt.andThen(addTen);

// Consumer<T>: T → void (side effect)
Consumer<String> print = System.out::println;
Consumer<String> log = logger::info;
Consumer<String> printAndLog = print.andThen(log); // Chain consumers

// Supplier<T>: () → T (factory/lazy provider)
Supplier<List<String>> listFactory = ArrayList::new;
Supplier<Instant> now = Instant::now; // Lazy — each call creates new Instant
```

### 6.2 The Four Types of Method References

```java
// 1. Static method reference:
Function<String, Integer> parseInt = Integer::parseInt;
// Equivalent to: s -> Integer.parseInt(s)

// 2. Instance method of particular object:
String prefix = "Hello";
Predicate<String> startsWithHello = prefix::startsWith;
// Equivalent to: s -> prefix.startsWith(s) — but that's wrong order
// Actually: Predicate<String> p = s -> prefix.startsWith(s) — hmm
// More accurately: "Hello"::equals → s -> "Hello".equals(s)

// 3. Instance method of arbitrary object of a type:
Function<String, String> toUpper = String::toUpperCase;
// Equivalent to: s -> s.toUpperCase()
// The first argument becomes the object: String s → s.toUpperCase()

// 4. Constructor reference:
Function<String, StringBuilder> sbFactory = StringBuilder::new;
// Equivalent to: s -> new StringBuilder(s)

Supplier<List<String>> listSupplier = ArrayList::new;
// Equivalent to: () -> new ArrayList<>()
```

---

## 7. Common Stream Bugs

### Bug 1: Reusing a Stream

```java
Stream<String> stream = list.stream().filter(s -> s.length() > 3);
List<String> result1 = stream.collect(Collectors.toList());
List<String> result2 = stream.collect(Collectors.toList()); // IllegalStateException!
// "stream has already been operated upon or closed"

// Fix: Create a new stream each time, or use a Supplier<Stream>
Supplier<Stream<String>> streamSupplier = () -> list.stream().filter(s -> s.length() > 3);
List<String> r1 = streamSupplier.get().collect(Collectors.toList());
List<String> r2 = streamSupplier.get().collect(Collectors.toList()); // Correct
```

### Bug 2: forEach for Transformation

```java
// WRONG: using forEach where map should be used
List<String> upper = new ArrayList<>();
names.stream().forEach(s -> upper.add(s.toUpperCase())); // Side-effect — mutable

// CORRECT: use map for transformation
List<String> upper = names.stream()
    .map(String::toUpperCase)
    .collect(Collectors.toList());

// forEach is for side effects only (logging, calling external API, writing to DB)
// Never use forEach to build a collection — that's what map+collect is for
```

### Bug 3: Stateful Operations in Parallel Streams

```java
// WRONG: stateful lambda in parallel stream
List<Integer> seen = new ArrayList<>();
list.parallelStream()
    .filter(n -> {
        seen.add(n); // STATEFUL — mutating shared list — DATA RACE
        return n > 5;
    })
    .collect(Collectors.toList());

// WRONG: using an AtomicInteger counter in parallel stream
AtomicInteger index = new AtomicInteger(0);
list.parallelStream()
    .map(item -> new IndexedItem(index.getAndIncrement(), item))
    // Order of incrementing is non-deterministic — indices scrambled
```

### Bug 4: peek() in Production Code

```java
// peek() is for debugging ONLY:
list.stream()
    .peek(e -> System.out.println("Before filter: " + e))
    .filter(e -> e.isActive())
    .peek(e -> System.out.println("After filter: " + e))
    .collect(Collectors.toList());

// WRONG: using peek() for side effects (persisting to DB, updating state)
list.stream()
    .peek(user -> userRepository.save(user)) // WRONG — peek may not run on all elements
    // With short-circuit operations, peek won't run for skipped elements
    // peek's contract says it exists "mainly to support debugging"
    .collect(Collectors.toList());

// Use forEach for side effects after collection, or use map+collect pipeline
```

---

## 8. Performance Considerations

### 8.1 When NOT to Use Streams

```java
// Simple loops are often faster for small collections:
// JMH benchmark data: For < 1000 elements, enhanced for-loop is frequently faster
// than equivalent stream due to:
// - No pipeline object creation overhead
// - No boxing for IntStream.range() equivalent with List<Integer>
// - Better JIT optimization for simple loops

// Simple sum — use IntStream to avoid boxing:
int[] arr = {1, 2, 3, 4, 5};

// WRONG (boxing overhead):
int sum = Arrays.stream(arr).boxed().mapToInt(Integer::intValue).sum(); 
// Boxes each int to Integer, then unboxes — wasteful

// CORRECT (no boxing):
int sum = Arrays.stream(arr).sum(); // IntStream — primitive all the way

// Or:
int sum = IntStream.of(arr).sum();

// Or for List<Integer>:
int sum = list.stream().mapToInt(Integer::intValue).sum(); // Unbox once per element
// vs:
int sum = list.stream().reduce(0, Integer::sum); // Boxing: each sum creates Integer
```

### 8.2 Boxing Overhead

```java
// Stream<Integer> vs IntStream:
List<Integer> numbers = ...; // List<Integer> — boxed

// Slower: Stream<Integer> — each arithmetic operation boxes/unboxes
int sum = numbers.stream().reduce(0, Integer::sum);

// Faster: convert to IntStream — primitive operations
int sum = numbers.stream().mapToInt(Integer::intValue).sum();
// or:
int sum = numbers.stream().mapToInt(i -> i).sum(); // Auto-unboxing

// For large-scale numeric processing, always use IntStream/LongStream/DoubleStream
IntStream.range(0, 1_000_000).sum(); // No boxing
Stream.iterate(0, i -> i + 1).limit(1_000_000).mapToInt(i -> i).sum(); // Boxing!
```

---

## 9. Real Company-Style Questions

**Q1: What is the difference between `map()` and `flatMap()` in streams?**

<details><summary>Answer</summary>

`map()` applies a function that returns a single value per element — one-to-one transformation.

`flatMap()` applies a function that returns a Stream per element — one-to-many transformation — and then **flattens** all those streams into a single stream.

```java
// map: one input → one output
List<String> words = List.of("hello world", "foo bar");
List<String[]> arrays = words.stream()
    .map(s -> s.split(" "))
    .collect(Collectors.toList()); // [["hello","world"], ["foo","bar"]] — List of arrays

// flatMap: one input → multiple outputs (flattened)
List<String> allWords = words.stream()
    .flatMap(s -> Arrays.stream(s.split(" ")))
    .collect(Collectors.toList()); // ["hello", "world", "foo", "bar"] — flat List

// With Optional (flatMap unwraps):
Optional<Optional<String>> nested = Optional.of(Optional.of("value"));
Optional<String> flat = Optional.of("value")
    .flatMap(s -> Optional.ofNullable(transform(s))); // No nested Optional
```

**Use flatMap when:** the mapping function returns a collection/stream/optional, and you want to work with the individual elements, not the collections.
</details>

---

**Q2: Why is the following parallel stream code broken?**

```java
List<Integer> result = new ArrayList<>();
numbers.parallelStream().forEach(n -> result.add(n));
```

<details><summary>Answer</summary>

`ArrayList.add()` is not thread-safe. In a parallel stream, multiple threads call `result.add()` simultaneously, causing:
1. **Data races on internal `size` field** — two threads may get the same index, overwriting each other
2. **Array index out of bounds** — `size` is incremented but backing array hasn't grown
3. **Missing elements** — some adds are silently lost due to races

The result: wrong size, wrong elements, or an exception.

**Fixes in order of preference:**
```java
// Best: use collect() — thread-safe by design
List<Integer> result = numbers.parallelStream().collect(Collectors.toList());

// Alternative: ConcurrentLinkedQueue (still suboptimal)
Queue<Integer> result = new ConcurrentLinkedQueue<>();
numbers.parallelStream().forEach(result::add);

// Alternative: synchronized (defeats parallelism purpose)
List<Integer> result = Collections.synchronizedList(new ArrayList<>());
numbers.parallelStream().forEach(result::add);
```

Collectors internally use per-thread accumulators (no sharing) and combine them in the `combiner()` phase — this is why `collect()` is safe for parallel streams.
</details>

---

**Q3: Stream operations are described as lazy. What does this mean and why does it matter?**

<details><summary>Answer</summary>

Lazy evaluation means intermediate operations (`filter`, `map`, `flatMap`, etc.) do not execute when called. They build a **pipeline description**. Actual execution only begins when a **terminal operation** is invoked.

**Why it matters:**

1. **Short-circuit efficiency:** `findFirst()` after `filter()` stops as soon as the first match is found. Without laziness, `filter()` would process all elements eagerly before `findFirst()` gets to run.

2. **Infinite streams:** `Stream.iterate(0, n -> n + 1)` is infinite. Laziness allows `limit(100)` to make it finite — without laziness, iteration would never terminate.

3. **Avoiding unnecessary work:** In `.filter(expensive).map(alsoExpensive).findFirst()`, if `filter` finds a match early, `map` is only called on that one element, not all elements.

4. **Fusion optimization:** JVM's JIT can fuse adjacent operations (e.g., `filter` + `map`) into a single loop pass over the data — only possible because the pipeline is analyzed lazily at execution time.

```java
// Demonstration: findFirst() on filtered infinite stream
OptionalInt first = IntStream.iterate(0, n -> n + 1) // Infinite
    .filter(n -> n * n > 1000)  // Not evaluated yet
    .findFirst();                // Triggers evaluation — stops at first match (32)
```
</details>

---

**Q4: What does `Collectors.toUnmodifiableList()` give you that `Collectors.toList()` does not? (Java 10+)**

<details><summary>Answer</summary>

`Collectors.toList()` documentation says it returns a List with no guarantees on mutability, thread safety, or implementation type. In practice (HotSpot), it currently returns a mutable `ArrayList`, but this is an **implementation detail**, not a contract.

`Collectors.toUnmodifiableList()` (Java 10+) returns an **unmodifiable list** backed by the collected elements. Any `add()`, `remove()`, or `set()` throws `UnsupportedOperationException`. This is equivalent to wrapping with `Collections.unmodifiableList()` but more idiomatic.

```java
List<String> names = stream.collect(Collectors.toUnmodifiableList());
names.add("test"); // UnsupportedOperationException

// Java 16+: Stream.toList() — even more idiomatic
List<String> names = stream.toList(); // Unmodifiable, null-hostile, fastest
```

**Production relevance:** Returning unmodifiable lists from methods prevents callers from accidentally mutating your internal data structures. Defensive copying + returning unmodifiable views is a key immutability pattern for thread-safe data sharing.
</details>

---

## 10. Revision Cheatsheet

| Concept | Key Fact | Common Mistake |
|---------|----------|---------------|
| Lazy evaluation | Intermediate ops don't execute until terminal op | Thinking `filter()` runs immediately on call |
| Short-circuit ops | `findFirst`, `anyMatch`, `limit` — stop early | Not knowing which ops are short-circuit |
| Stream reuse | Streams are single-use — throws `IllegalStateException` | Storing a stream in a variable and using it twice |
| Parallel stream thread pool | ForkJoinPool.commonPool (shared by all parallel streams) | Using parallelStream() for I/O-bound tasks |
| Thread safety in parallel | Only use collectors for parallel accumulation; never shared mutable state | `forEach` with ArrayList accumulation in parallel |
| Custom pool | Wrap parallelStream in `ForkJoinPool.submit()` | Using commonPool for slow operations that starve other tasks |
| flatMap vs map | flatMap for Stream/Optional-returning functions, flattens | Using map when function returns Optional → nested Optional |
| Optional fields | Never use Optional as field or method parameter | `Optional<String> name` as class field |
| Boxing in streams | Use `IntStream`/`LongStream`/`DoubleStream` for primitives | `Stream<Integer>` with arithmetic — boxing overhead |
| peek() | Debug only — no side effects | Using peek() to persist to database |
| Stateful lambdas | Forbidden in parallel streams — data race | Shared counter in parallel stream lambda |
| Collector combiner | Used in parallel stream to merge partial results | Forgetting to implement combiner correctly in custom Collector |
| forEach vs map | forEach for side effects, map for transformation | Building a list using forEach + external add |

---

> You are now ahead of ~80% of candidates who write streams fluently but cannot explain Spliterator, lazy evaluation pipeline, or why their parallel stream silently dropped elements.

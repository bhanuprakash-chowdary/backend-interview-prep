# Collections Internals — Beyond "It's a Key-Value Store"

> [!NOTE]
> "How does HashMap work?" is asked at every level. What separates senior candidates is the answer they give after explaining hashing. Treeification, power-of-2 table sizing, the CAS model in ConcurrentHashMap Java 8 — these details signal production-level understanding. The interviewers at Razorpay, PhonePe, and CRED have written custom data structures in production. They can tell.

---

## 1. Why Internals Matter

- A HashMap with a deliberately poor `hashCode()` becomes O(n). This is a **HashDoS attack vector** used against production systems.
- A `ConcurrentHashMap` that uses `put()` for a check-then-act pattern has a race condition regardless of thread safety.
- `ArrayList.add()` at position 0 is O(n). This destroyed performance in a payment log system where prepend was used instead of a Deque.
- An `EnumSet` is orders of magnitude faster than `HashSet<MyEnum>`. Most candidates have never used it.

Collections knowledge at senior level is not about API — it is about making the right data structure choice under production constraints.

---

## 2. HashMap Internals (Java 8+)

### 2.1 Data Structure

```
HashMap internal structure:
table (array): [0][1][2]...[n-1]
                │
                ▼
         Node (or TreeNode) — singly linked list per bucket
         {hash, key, value, next}
                │
                ▼
         Node...Node... (chain)

After threshold 8 in one bucket + table size >= 64:
         TreeNode (Red-Black tree) per bucket
         → O(log n) per bucket vs O(n) for linked list
```

### 2.2 The Hashing Algorithm

```java
// HashMap's internal hash function (Java 8):
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}

// XORing high bits with low bits is called "spreading" or "mixing"
// WHY: Table index is computed as: (n - 1) & hash
// For small tables (n = 16), only the 4 lowest bits of hash matter.
// If hashCode() returns values that vary only in high bits (e.g., Float keys),
// all entries would land in the same bucket → O(n) performance.
// Spreading mixes high bits into low bits → more uniform distribution.

// Bucket index computation:
int index = (n - 1) & hash(key);
// n is always a power of 2, so (n-1) is a bitmask.
// This is equivalent to hash % n but much faster (no division).
```

### 2.3 Why Table Size Is Always Power of 2

```java
// (n-1) & hash vs hash % n
// For n = 16: (16-1) = 15 = 0000_1111
// hash & 15 uses the last 4 bits → fast bitwise AND

// For n = 12 (not power of 2):
// (12-1) = 11 = 0000_1011 — not a clean bitmask
// Bits 1 and 3 are 0 → buckets 2, 4, 6, 8, 10 can NEVER be used!
// Half the table is wasted, other half gets double the load.

// Power of 2 ensures perfectly uniform distribution when hash is uniform.
// Also makes resize easy: new_index = old_index OR (old_capacity)
// — no rehash needed, just check if the new high bit is 0 or 1
```

### 2.4 Load Factor and Resize

```java
// Default load factor: 0.75
// Resize threshold: capacity * loadFactor = 16 * 0.75 = 12 entries
// When 12th entry is added → resize to 32 buckets, rehash all entries

// WHY 0.75?
// Load factor 1.0: fewer resizes but more collisions → slower average lookup
// Load factor 0.5: faster lookup but twice the memory, more resizes
// 0.75: empirical sweet spot (from information-theoretic analysis of hash tables)

// Resize cost: O(n) — all entries are rehashed and redistributed.
// In HashMap, this happens on the calling thread.
// High-traffic services that pre-know their size should use:
new HashMap<>(expectedSize, 0.75f);
// Or:
new HashMap<>(expectedSize * 4 / 3 + 1); // Avoid first resize
```

### 2.5 Treeification — The Java 8 Fix for HashDoS

```java
// Before Java 8: Linked list per bucket → O(n) worst case with hash collisions
// Attack: An adversary can send keys that all hash to the same bucket
// Example: certain String hashCode() patterns create O(n) lookups → DoS

// Java 8 fix: Treeify when a bucket's chain length reaches TREEIFY_THRESHOLD = 8
// But only if table.length >= MIN_TREEIFY_CAPACITY = 64
// Otherwise: resize instead of treeify (resizing may redistribute the collision)

// After treeification: O(log n) per bucket instead of O(n)
// TreeNode uses red-black tree structure — self-balancing BST

// Untreeify: When bucket size drops below UNTREEIFY_THRESHOLD = 6 (after removes)

// For treeification to work, keys must be Comparable.
// If not Comparable, TreeNode falls back to System.identityHashCode() for ordering.
```

### 2.6 ConcurrentModificationException

```java
// HashMap has a modCount field that increments on structural changes
// Iterator checks modCount at each step — if changed, throws CME

// WRONG:
for (Map.Entry<K,V> entry : map.entrySet()) {
    if (shouldRemove(entry)) {
        map.remove(entry.getKey()); // Throws ConcurrentModificationException
    }
}

// CORRECT with Iterator:
Iterator<Map.Entry<K,V>> it = map.entrySet().iterator();
while (it.hasNext()) {
    Map.Entry<K,V> entry = it.next();
    if (shouldRemove(entry)) {
        it.remove(); // Safe — uses iterator's own remove, updates modCount
    }
}

// CORRECT with Java 8:
map.entrySet().removeIf(entry -> shouldRemove(entry));

// Note: CME can also happen across threads — it's a fail-fast mechanism,
// not a thread-safety guarantee. For thread safety, use ConcurrentHashMap.
```

### 2.7 HashMap vs Hashtable vs ConcurrentHashMap

| | HashMap | Hashtable | ConcurrentHashMap |
|--|---------|-----------|-------------------|
| Thread safety | No | Yes (synchronized methods) | Yes (CAS + per-bucket sync) |
| Null keys | 1 null key allowed | No | No |
| Null values | Allowed | No | No |
| Performance | Fast (no sync overhead) | Poor under contention (global lock) | High (fine-grained locking) |
| Iterator | Fail-fast | Fail-fast | Weakly consistent (no CME) |
| Extends | AbstractMap | Dictionary (legacy) | AbstractMap |
| Use when | Single-threaded | Never (use CHM) | Multi-threaded access |

---

## 3. ConcurrentHashMap Deep Dive

### 3.1 Java 7: Segment Locking

```
Java 7 ConcurrentHashMap:
Table divided into 16 Segments (default concurrency level)
Each Segment extends ReentrantLock

Segments: [Seg0][Seg1]...[Seg15]
                │
                ▼
         Each Segment contains its own small HashMap

put/get: Lock only the relevant Segment
Concurrency: Up to 16 threads can write simultaneously (one per segment)
```

### 3.2 Java 8: CAS + Per-Bucket Synchronization

```java
// Java 8 ConcurrentHashMap uses a flat array (no segments) + two mechanisms:

// 1. CAS for inserting into empty buckets:
casTabAt(tab, i, null, new Node<K,V>(hash, key, value)); 
// Compare-And-Swap: atomically set tab[i] if it is null
// No lock needed for inserting into an empty bucket

// 2. synchronized per-bucket for updates/collisions:
synchronized (f) { // f is the first node in the bucket (the "lock")
    // Only this bucket is locked — other buckets are accessible concurrently
    // Insert new node, update existing value, treeify if needed
}

// Size tracking:
// Not a simple counter (would be a bottleneck)
// Uses a CounterCell[] array (striped counter, similar to LongAdder)
// size() sums CounterCells — accurate but O(cells) not O(1)
```

### 3.3 Atomic Composite Operations

```java
ConcurrentHashMap<String, List<String>> map = new ConcurrentHashMap<>();

// WRONG — check-then-act race condition:
if (!map.containsKey(key)) {
    map.put(key, new ArrayList<>());
}
// Two threads can both see "not present" and both put, second put wins.

// CORRECT — atomic:
map.putIfAbsent(key, new ArrayList<>());  // Atomic, but creates list even if not needed

// BETTER — atomic + lazy creation:
map.computeIfAbsent(key, k -> new ArrayList<>()); 
// Computes value only if absent, entire operation is atomic per-bucket

// BEST for ConcurrentHashMap value initialization:
map.computeIfAbsent(key, k -> new CopyOnWriteArrayList<>());

// merge() — atomic compute-or-update:
map.merge(key, 1, Integer::sum); 
// If key absent: put(key, 1)
// If key present: put(key, existing + 1)
// Entire read-modify-write is atomic

// compute() — atomic transform (key always updated):
map.compute(key, (k, v) -> v == null ? 1 : v + 1);
// Equivalent to merge above but more general — can set to null (removes entry)
```

> [!WARNING]
> `computeIfAbsent` in ConcurrentHashMap synchronizes the bucket for the entire computation. If your value factory function is slow (e.g., loads from database), it holds the bucket lock for that duration. Other threads accessing the same bucket are blocked. Avoid slow operations in compute/computeIfAbsent lambdas.

---

## 4. LinkedHashMap — LRU Cache Pattern

```java
// LinkedHashMap maintains a doubly-linked list of entries in either:
// 1. Insertion order (default)
// 2. Access order (accessOrder=true) — moves accessed entries to the end

// LRU Cache implementation — classic interview question:
class LRUCache<K, V> extends LinkedHashMap<K, V> {
    private final int maxSize;

    LRUCache(int maxSize) {
        super(maxSize, 0.75f, true); // accessOrder = true
        this.maxSize = maxSize;
    }

    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > maxSize; // Remove LRU entry when over capacity
    }
}

// Usage:
LRUCache<String, User> cache = new LRUCache<>(1000);
cache.put("user:123", user);
User u = cache.get("user:123"); // Moves "user:123" to end (most recently used)
// When 1001st entry added, the least recently accessed entry is evicted

// Thread-safe LRU (wrap with synchronizedMap or add your own locking):
Map<K, V> syncLRU = Collections.synchronizedMap(new LRUCache<>(1000));
```

> [!TIP]
> Battle-tested interview insight: After showing this LRU cache, mention Caffeine as the production choice: `Caffeine.newBuilder().maximumSize(1000).expireAfterAccess(10, MINUTES).build()`. Shows you know the pattern AND the production library. Caffeine is used at Twitter, GitHub, and countless others.

---

## 5. TreeMap — Red-Black Tree

```java
// TreeMap: NavigableMap backed by red-black tree
// All operations: O(log n) — guaranteed (balanced BST)
// Keys must be Comparable or a Comparator must be provided
// Keys always sorted (natural order or Comparator order)

TreeMap<String, Integer> map = new TreeMap<>();
map.put("banana", 2);
map.put("apple", 1);
map.put("cherry", 3);

// Navigation operations (unique to TreeMap/NavigableMap):
map.firstKey();                     // "apple"
map.lastKey();                      // "cherry"
map.floorKey("avocado");           // "apple" — greatest key ≤ "avocado"
map.ceilingKey("avocado");         // "banana" — smallest key ≥ "avocado"
map.headMap("banana");             // {apple=1} — keys < "banana"
map.tailMap("banana");             // {banana=2, cherry=3} — keys >= "banana"
map.subMap("apple", "cherry");     // {apple=1, banana=2} — apple ≤ key < cherry

// Use cases:
// - Range queries (find all orders between $100-$200)
// - Sorted leaderboards
// - Time-window data (events in last 5 minutes)
// - OrderBook in trading systems (sorted bids/asks)
```

---

## 6. ArrayList vs LinkedList

| | ArrayList | LinkedList |
|--|-----------|------------|
| Internal structure | Dynamic array | Doubly-linked list |
| Random access `get(i)` | O(1) | O(n) |
| Insert at end `add(e)` | O(1) amortized | O(1) |
| Insert at middle | O(n) (shift elements) | O(n) to find + O(1) to insert |
| Delete from middle | O(n) (shift elements) | O(n) to find + O(1) to delete |
| Memory per element | ~4-8 bytes (reference only) | ~40-48 bytes (element + 2 pointers + overhead) |
| Cache locality | Excellent (contiguous memory) | Poor (nodes scattered in heap) |
| Iterator | Fast (array traversal) | Slower (pointer chasing) |

```java
// MYTH: "LinkedList is faster for insert/delete in the middle"
// REALITY: You have to iterate to find the middle position first (O(n))
// Then the insert is O(1) — but you paid O(n) to get there.
// ArrayList's O(n) shift is a contiguous memory operation — 
// the CPU's cache line loads the whole array, making it FAST in practice.

// Benchmark reality (Java, modern CPUs):
// For all practical sizes (< 100k elements), ArrayList beats LinkedList for ALL operations
// due to CPU cache friendliness. LinkedList causes cache misses at every node.

// When to use LinkedList:
// - Queue/Deque operations ONLY (addFirst/addLast/removeFirst/removeLast)
// - Even then: ArrayDeque is usually faster
```

---

## 7. PriorityQueue — Heap Implementation

```java
// PriorityQueue: min-heap (natural order) or max-heap (custom Comparator)
// All operations: O(log n) except peek() which is O(1)

PriorityQueue<Integer> minHeap = new PriorityQueue<>();
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Comparator.reverseOrder());

// Internal structure: complete binary tree stored in array
// For element at index i:
//   Left child:  2*i + 1
//   Right child: 2*i + 2
//   Parent:      (i-1) / 2

// Heap property (min-heap): parent ≤ both children
// add() (offer): add at end, bubble up (sift up) — O(log n)
// poll(): remove root, move last element to root, sift down — O(log n)
// peek(): return root — O(1)

// Use case: Top-K elements
PriorityQueue<Integer> topK = new PriorityQueue<>(k); // min-heap of size k
for (int num : stream) {
    topK.offer(num);
    if (topK.size() > k) topK.poll(); // Remove minimum — keep top-k largest
}
// Result: topK contains the k largest elements
```

---

## 8. ArrayDeque — Preferred Over Stack and LinkedList

```java
// ArrayDeque: resizable circular array — O(1) amortized for all deque ops
// Preferred over:
// - Stack (legacy, synchronized, extends Vector)
// - LinkedList as Deque (pointer chasing, memory overhead)

Deque<Integer> deque = new ArrayDeque<>();
deque.push(1);           // addFirst
deque.pop();             // removeFirst
deque.offer(2);          // addLast
deque.poll();            // removeFirst (returns null if empty)
deque.peek();            // peekFirst
deque.offerFirst(3);     // addFirst
deque.offerLast(4);      // addLast

// As Stack (LIFO):
Deque<String> stack = new ArrayDeque<>();
stack.push("a");         // push onto stack
stack.pop();             // pop from stack

// As Queue (FIFO):
Queue<String> queue = new ArrayDeque<>();
queue.offer("a");        // enqueue
queue.poll();            // dequeue

// No null elements allowed (differs from LinkedList which allows null)
```

---

## 9. EnumSet and EnumMap — Underused Performance Tools

```java
// EnumSet: bit vector backed, ultra-fast
// Backed by a single long (up to 64 enum values) or RegularEnumSet/JumboEnumSet
enum Permission { READ, WRITE, EXECUTE, ADMIN }

EnumSet<Permission> userPerms = EnumSet.of(Permission.READ, Permission.WRITE);
// Internally: long bitmask where bit 0 = READ, bit 1 = WRITE, etc.
// contains() = single bit check = O(1) and EXTREMELY fast
// Union (addAll) = bitwise OR — single instruction
// Intersection (retainAll) = bitwise AND — single instruction

// 10-100x faster than HashSet<Permission> for these operations
// Use whenever you have enum-based permission/flag sets

// EnumMap: array-backed, O(1) all operations
EnumMap<Permission, String> descriptions = new EnumMap<>(Permission.class);
// Backed by an array indexed by enum ordinal
// No hashing, no collision handling — just array[ordinal]
// Faster than HashMap<Permission, V> and uses less memory
```

---

## 10. Common Interview Traps

### Trap 1: "Why does HashMap allow one null key?"

The null key is handled specially — it always maps to bucket 0 (`hash(null) = 0`). This is a design choice, not a constraint. `Hashtable` predates this design and conservatively disallowed null. `ConcurrentHashMap` disallows null because you cannot distinguish "key not present" from "key maps to null" without an additional `containsKey()` call — which introduces a race condition in concurrent usage.

```java
map.get(key) // Returns null → key absent OR key maps to null?
// In HashMap: call containsKey() to disambiguate
// In ConcurrentHashMap: the race between get() and containsKey() makes this unsafe → null disallowed
```

### Trap 2: hashCode() Returning Constant 1

```java
@Override
public int hashCode() { return 1; } // Legal, but catastrophic

// Result: Every object goes to bucket 1 (after table hash mixing)
// HashMap becomes a linked list with O(n) operations
// Java 8: treeifies at 8 entries → O(log n) per bucket
// But still: all entries in ONE bucket — you've lost the hash table's advantage

// This is the basis of the "Hash Flooding" or "HashDoS" attack:
// Craft keys that all hash to the same bucket → degrade HashMap to O(n)
// Java's mitigation: String hash randomization (-XX:+UseStringDeduplication)
// and treeification (Java 8+)
```

### Trap 3: Avoiding ConcurrentModificationException Properly

```java
// The WRONG assumption: "ConcurrentHashMap's iterator doesn't throw CME, so it's safe"
// Truth: ConcurrentHashMap's iterator is WEAKLY CONSISTENT — it may or may not
// reflect changes made after the iterator was created. It will NOT throw CME.
// This is intentional: accept slightly stale iteration for concurrent safety.

// For atomic compound iteration operations on CHM:
// Use forEach(), replaceAll(), or compute() instead of iterate-and-modify

// Regular HashMap CME during iteration:
// The ONLY safe remove during iteration is Iterator.remove()
// Java 8+: removeIf() on keySet()/values()/entrySet() is also safe
```

---

## 11. Code Examples

### Thread-Safe Cache with Expiry

```java
// Production pattern: Caffeine cache (prefer over manual implementation)
import com.github.benmanes.caffeine.cache.Cache;
import com.github.benmanes.caffeine.cache.Caffeine;

Cache<String, UserProfile> profileCache = Caffeine.newBuilder()
    .maximumSize(10_000)
    .expireAfterWrite(5, TimeUnit.MINUTES)
    .recordStats()                          // Enable hit/miss metrics
    .build();

// Thread-safe get-or-load:
UserProfile profile = profileCache.get(userId, id -> userService.loadProfile(id));
// computeIfAbsent semantics — atomic per key, non-blocking for different keys

// Manual alternative with ConcurrentHashMap (no expiry):
ConcurrentHashMap<String, UserProfile> cache = new ConcurrentHashMap<>();
UserProfile profile = cache.computeIfAbsent(userId, id -> userService.loadProfile(id));
```

### Frequency Map Pattern

```java
// Count word frequencies — common interview + production pattern
Map<String, Long> freq = words.stream()
    .collect(Collectors.groupingBy(
        Function.identity(), 
        Collectors.counting()
    ));

// OR with merge():
Map<String, Integer> freq = new HashMap<>();
for (String word : words) {
    freq.merge(word, 1, Integer::sum); // Atomic in logic, not in threading
}

// Thread-safe frequency counting:
ConcurrentHashMap<String, LongAdder> freq = new ConcurrentHashMap<>();
for (String word : words) {
    freq.computeIfAbsent(word, k -> new LongAdder()).increment();
}
// LongAdder is more efficient than AtomicLong under high contention
```

---

## 12. Real Company-Style Questions

**Q1: HashMap has `n` entries and all keys happen to have the same hashCode(). What is the time complexity of get() in Java 7 vs Java 8?**

<details><summary>Answer</summary>

**Java 7:** All n entries land in the same bucket as a linked list. `get()` traverses the entire chain, comparing each key with `equals()`. Worst case: O(n).

**Java 8:** Same initial behavior, but when the chain reaches length 8 (and table size ≥ 64), the bucket is treeified into a Red-Black tree. After treeification, `get()` is O(log n) per bucket. If all n entries are in one bucket, this is O(log n).

**Caveat for Java 8 treeification:** The keys must be `Comparable` for TreeNode to sort them. If keys don't implement `Comparable`, TreeNode falls back to `System.identityHashCode()` for ordering — still O(log n) but with identity hash as tiebreaker.

**Production implication:** If you suspect a HashMap is under a HashDoS attack (e.g., adversarial HTTP headers/parameters being used as keys), Java 8+ limits damage via treeification, but the fix is proper input sanitization or using hash randomization.
</details>

---

**Q2: What is the difference between `computeIfAbsent` and `putIfAbsent` in ConcurrentHashMap?**

<details><summary>Answer</summary>

```java
// putIfAbsent: returns EXISTING value if present, null if was absent and value was put
// The new value is ALWAYS computed/created before calling putIfAbsent
V oldValue = map.putIfAbsent(key, expensiveComputation()); 
// expensiveComputation() runs even if key is already present — WASTED WORK

// computeIfAbsent: value function is called ONLY IF key is absent
// The computation is lazy AND the entire check-compute-insert is atomic per bucket
V value = map.computeIfAbsent(key, k -> expensiveComputation());
// expensiveComputation() runs only if key was absent — no wasted work

// Return value difference:
// putIfAbsent: returns null if was absent + inserted; returns existing value if was present
// computeIfAbsent: returns the (new or existing) value always
```

**Thread-safety nuance:** `computeIfAbsent` holds the bucket lock during computation. Two threads calling `computeIfAbsent` on the SAME key simultaneously: one gets the lock, computes, inserts. The second gets the lock, finds the value already present, returns it without calling the function. Function is called at most once. This is the correct initialization semantics.
</details>

---

**Q3: When would you choose TreeMap over HashMap?**

<details><summary>Answer</summary>

Choose TreeMap when you need:
1. **Sorted key iteration:** `entrySet()` of TreeMap iterates in natural key order. HashMap iteration order is undefined.
2. **Range queries:** `headMap(to)`, `tailMap(from)`, `subMap(from, to)` — efficient O(log n). Impossible with HashMap.
3. **Floor/ceiling/closest key:** `floorKey()`, `ceilingKey()`, `higherKey()`, `lowerKey()` — O(log n). Valuable for "find the nearest config to this timestamp" type queries.
4. **First/last key:** O(log n) for TreeMap vs O(n) scan for HashMap.

**Cost:** TreeMap is O(log n) for all operations vs O(1) amortized for HashMap. For pure key-value lookup with no ordering needs, HashMap is faster.

**Real use case:** An OrderBook in a trading system uses two TreeMaps — one for bids (sorted descending), one for asks (sorted ascending). `bids.firstKey()` = best bid, `asks.firstKey()` = best ask, both O(log n). A HashMap couldn't support this efficiently.
</details>

---

**Q4: Explain why `LinkedHashMap` with `accessOrder=true` implements LRU semantics.**

<details><summary>Answer</summary>

`LinkedHashMap` maintains an internal doubly-linked list that connects all entries in access or insertion order. With `accessOrder=true`, every call to `get()` or `put()` moves the accessed/inserted entry to the **tail** of the linked list. The **head** always holds the least recently accessed entry.

When `removeEldestEntry()` returns true (our override says "when size > maxSize"), `LinkedHashMap` removes the head entry — which is the LRU entry.

**Internal mechanics:**
```
Doubly-linked list: [LRU entry] ↔ [older entry] ↔ ... ↔ [MRU entry (tail)]
                         │
                    removeEldest() removes this

After get("key2"): "key2" moved to tail (MRU position)
```

**Time complexity:** O(1) for all LRU operations (get, put, eviction) because the linked list operations are constant-time pointer updates, and HashMap provides O(1) lookup.

**Thread safety:** Not thread-safe. For concurrent LRU: use `Collections.synchronizedMap(new LRUCache<>(...))` or Caffeine's `maximumSize()` cache which uses a more sophisticated concurrent LRU algorithm (Window TinyLFU).
</details>

---

## 13. Revision Cheatsheet

| Collection | Backing Structure | Ordering | Null? | Thread-safe | Complexity |
|-----------|-----------------|---------|-------|------------|-----------|
| HashMap | Array + LL → RBT | None | 1 null key | No | O(1) avg get/put |
| LinkedHashMap | HashMap + DLL | Insertion/Access | Yes | No | O(1) avg |
| TreeMap | Red-Black Tree | Natural/Comparator | No null key | No | O(log n) all |
| Hashtable | Array + LL | None | No | Yes (global lock) | O(1) avg, poor concurrency |
| ConcurrentHashMap | Array + LL → RBT | None | No | Yes (CAS + bucket) | O(1) avg |
| ArrayList | Dynamic array | Insertion | Yes | No | O(1) get, O(n) insert middle |
| LinkedList | Doubly-linked | Insertion | Yes | No | O(n) get, O(1) at ends |
| ArrayDeque | Circular array | FIFO/LIFO | No | No | O(1) amortized |
| PriorityQueue | Heap array | Priority | No | No | O(log n) insert/poll |
| EnumSet | Bit vector | Enum ordinal | No | No | O(1) all, ultra-fast |
| EnumMap | Array by ordinal | Enum ordinal | No null key | No | O(1) all, fast |

| Key Fact | Detail |
|----------|--------|
| HashMap table size | Always power of 2 — enables fast `(n-1) & hash` indexing |
| Load factor 0.75 | Empirical sweet spot between time (collision) and space (resize) |
| Treeification threshold | 8 (chain → RBT) / 6 (RBT → chain, on remove) |
| Min treeify capacity | 64 — resize instead of treeify for small tables |
| CHM Java 8 locking | CAS for empty buckets, synchronized per-bucket for collisions |
| computeIfAbsent | Lazy, atomic, holds bucket lock during computation |
| LRU with LinkedHashMap | `accessOrder=true` + `removeEldestEntry()` override |
| null in CHM | Not allowed — ambiguous `get()` return value in concurrent usage |

---

> You are now ahead of ~85% of candidates who know HashMap uses hashing but have never explained treeification, load factor rationale, or ConcurrentHashMap's Java 8 CAS model.

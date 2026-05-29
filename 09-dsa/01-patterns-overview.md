# DSA Pattern Recognition Guide

> Pattern-first. Not problem-first. Never brute-force-first.

---

## How to Use This Guide

For each pattern: read the trigger keywords, internalize the template, then solve the key problems. Do NOT memorize solutions — understand *why* the template fits. That's what transfers to unseen problems.

---

## Pattern 1 — Sliding Window

**What it is:** Maintain a "window" (contiguous subarray/substring) and slide it across the input, updating state incrementally instead of recomputing from scratch.

**When to recognize it:**
- "Subarray of size K with max/min/sum"
- "Longest/shortest substring with some property"
- "Find a contiguous sequence satisfying a constraint"

| Variant | Description |
|---|---|
| Fixed window | Window size K is given |
| Variable window | Expand right, shrink left when constraint violated |

### Core Template

```java
// Variable size sliding window
public int slidingWindow(int[] arr, int target) {
    int left = 0, result = 0;
    // windowState: could be a sum, a HashMap<Character, Integer>, etc.
    int windowSum = 0;

    for (int right = 0; right < arr.length; right++) {
        // 1. Expand window — add arr[right] to state
        windowSum += arr[right];

        // 2. Shrink window while constraint violated
        while (windowSum > target) {
            windowSum -= arr[left];
            left++;
        }

        // 3. Update result (window is valid here)
        result = Math.max(result, right - left + 1);
    }
    return result;
}
```

### Key Problems

| Problem | LC # | Variant | Key Insight |
|---|---|---|---|
| Maximum Sum Subarray of Size K | — | Fixed | Simple prefix sum alternative |
| Longest Substring Without Repeating Chars | 3 | Variable | HashMap tracks last seen index |
| Minimum Window Substring | 76 | Variable | Two frequency maps, shrink when valid |
| Fruit Into Baskets | 904 | Variable | At most 2 distinct elements |
| Longest Subarray with Ones after Deletion | 1493 | Variable | At most 1 zero allowed |

**Time:** O(n) — each element enters/leaves window once
**Space:** O(1) fixed window; O(k) variable (for the state map)

> [!WARNING]
> Common mistake: resetting windowState instead of incrementally updating when shrinking. This turns O(n) into O(n²).

---

## Pattern 2 — Two Pointers

**What it is:** Use two indices to traverse an array, moving them based on conditions. Eliminates the nested loop.

**When to recognize it:**
- "Sorted array" + "pair/triplet with target sum"
- "Palindrome check"
- "Remove duplicates in-place"
- "Partition array around a value"

| Variant | Movement | Use case |
|---|---|---|
| Opposite direction | Start at both ends, move inward | Pair sum, palindrome, container |
| Same direction | Both move forward, different speeds | Remove duplicates, partition |

### Core Template

```java
// Opposite direction — pair sum in sorted array
public int[] twoSum(int[] nums, int target) {
    int left = 0, right = nums.length - 1;
    while (left < right) {
        int sum = nums[left] + nums[right];
        if (sum == target) return new int[]{left + 1, right + 1};
        else if (sum < target) left++;
        else right--;
    }
    return new int[]{-1, -1};
}

// Same direction — remove duplicates in-place
public int removeDuplicates(int[] nums) {
    int slow = 0;
    for (int fast = 1; fast < nums.length; fast++) {
        if (nums[fast] != nums[slow]) {
            slow++;
            nums[slow] = nums[fast];
        }
    }
    return slow + 1;
}
```

### Key Problems

| Problem | LC # | Variant | Key Insight |
|---|---|---|---|
| Two Sum II | 167 | Opposite | Sorted input enables two pointers |
| Remove Duplicates from Sorted Array | 26 | Same direction | Slow pointer tracks write position |
| Container With Most Water | 11 | Opposite | Move the shorter line to maximize area |
| Trapping Rain Water | 42 | Opposite | Water at position = min(maxLeft, maxRight) - height |
| 3Sum | 15 | Opposite + outer loop | Fix one element, two-pointer the rest |

**Time:** O(n) — O(n log n) if sorting required first
**Space:** O(1)

> [!WARNING]
> Common mistake on 3Sum: forgetting to skip duplicate values of the outer fixed element and the inner two pointers after finding a valid triplet.

---

## Pattern 3 — Fast & Slow Pointers (Floyd's Algorithm)

**What it is:** Two pointers moving at different speeds through a linked list or array. The fast pointer moves 2x the speed of the slow pointer.

**When to recognize it:**
- "Detect cycle in linked list"
- "Find middle of linked list"
- "Find duplicate number" (array as implicit linked list)

### Core Template

```java
// Cycle detection
public boolean hasCycle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) return true;
    }
    return false;
}

// Find start of cycle (Floyd's meeting point)
public ListNode detectCycle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) {
            // Reset slow to head, keep fast at meeting point
            slow = head;
            while (slow != fast) {
                slow = slow.next;
                fast = fast.next;
            }
            return slow; // start of cycle
        }
    }
    return null;
}
```

### Key Problems

| Problem | LC # | Key Insight |
|---|---|---|
| Linked List Cycle | 141 | Fast catches slow if cycle exists |
| Linked List Cycle II | 142 | Reset slow to head, move both 1x to find entry |
| Middle of Linked List | 876 | When fast reaches end, slow is at middle |
| Find the Duplicate Number | 287 | Array values as next pointers — cycle = duplicate |

**Time:** O(n) **Space:** O(1)

> [!NOTE]
> LC 287 (Find Duplicate) is a classic — array treated as a linked list where value at index is the "next" pointer. This is a FAANG favorite for testing pattern transfer.

---

## Pattern 4 — Merge Intervals

**What it is:** Sort intervals by start time, then greedily merge overlapping ones by comparing current interval's start with the last merged interval's end.

**When to recognize it:**
- "Given a list of intervals, merge overlapping ones"
- "Insert interval into a sorted list"
- "Find minimum meeting rooms required"
- "Find employee free time"

### Core Template

```java
public int[][] merge(int[][] intervals) {
    // 1. Sort by start time
    Arrays.sort(intervals, (a, b) -> a[0] - b[0]);

    List<int[]> result = new ArrayList<>();
    int[] current = intervals[0];

    for (int i = 1; i < intervals.length; i++) {
        if (intervals[i][0] <= current[1]) {
            // Overlapping — merge by extending end
            current[1] = Math.max(current[1], intervals[i][1]);
        } else {
            result.add(current);
            current = intervals[i];
        }
    }
    result.add(current);
    return result.toArray(new int[0][]);
}
```

### Key Problems

| Problem | LC # | Key Insight |
|---|---|---|
| Merge Intervals | 56 | Sort + greedy merge |
| Insert Interval | 57 | Handle 3 cases: before, overlapping, after |
| Meeting Rooms II | 253 | Min heap of end times = room count |
| Employee Free Time | 759 | Merge all intervals, gaps are free time |

**Time:** O(n log n) — dominated by sort
**Space:** O(n) for output

> [!TIP]
> Meeting Rooms II (LC 253) is the most common variant at product companies. The insight: use a min-heap of end times. If next meeting starts after earliest end, reuse that room.

---

## Pattern 5 — Cyclic Sort

**What it is:** For arrays containing numbers 1 to N, each number can be placed at index (number - 1). Iterate and swap until every number is at its correct position.

**When to recognize it:**
- "Array contains numbers from 1 to N"
- "Find missing number(s)"
- "Find duplicate number(s)"
- "Find the smallest missing positive"

### Core Template

```java
public void cyclicSort(int[] nums) {
    int i = 0;
    while (i < nums.length) {
        int correctIndex = nums[i] - 1; // where nums[i] should be
        if (nums[i] != nums[correctIndex]) {
            // Swap to correct position
            int temp = nums[i];
            nums[i] = nums[correctIndex];
            nums[correctIndex] = temp;
        } else {
            i++; // already in place
        }
    }
}

public int findMissingNumber(int[] nums) {
    cyclicSort(nums); // sort first
    for (int i = 0; i < nums.length; i++) {
        if (nums[i] != i + 1) return i + 1;
    }
    return nums.length + 1;
}
```

### Key Problems

| Problem | LC # | Key Insight |
|---|---|---|
| Find Missing Number | 268 | After cyclic sort, first index where nums[i] != i+1 |
| Find All Duplicates in Array | 442 | After sort, nums[i] != i+1 means nums[i] is duplicate |
| First Missing Positive | 41 | Apply cyclic sort for range [1, n] only |

**Time:** O(n) **Space:** O(1)

---

## Pattern 6 — Binary Search

**What it is:** Eliminate half the search space each iteration. Works on any monotonic function, not just sorted arrays.

**When to recognize it:**
- "Sorted array, find element"
- "Rotated sorted array"
- "Minimize/maximize some value" + feasibility check is monotonic
- "Find Kth element in sorted structure"

| Variant | Template change |
|---|---|
| Standard | `lo <= hi`, return mid |
| Find leftmost | `lo < hi`, `hi = mid` when found |
| Binary search on answer | Define `feasible(mid)`, search the answer space |

### Core Template

```java
// Standard binary search
public int binarySearch(int[] nums, int target) {
    int lo = 0, hi = nums.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2; // avoid overflow
        if (nums[mid] == target) return mid;
        else if (nums[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}

// Binary search on ANSWER (most powerful variant)
// Template: find minimum X such that condition(X) is true
public int binarySearchOnAnswer(int[] arr, int limit) {
    int lo = 1, hi = Arrays.stream(arr).max().getAsInt();
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (feasible(arr, mid, limit)) hi = mid; // mid works, try smaller
        else lo = mid + 1;                        // mid too small
    }
    return lo;
}
```

### Key Problems

| Problem | LC # | Variant | Key Insight |
|---|---|---|---|
| Binary Search | 704 | Standard | Baseline template |
| Search in Rotated Sorted Array | 33 | Rotated | One half always sorted — check which |
| Find Minimum in Rotated Array | 153 | Rotated | Compare mid with right to determine pivot side |
| Koko Eating Bananas | 875 | On answer | Minimize eating speed; check hours feasibility |
| Capacity to Ship Packages | 1011 | On answer | Minimize capacity; greedy feasibility check |
| Median of Two Sorted Arrays | 4 | Hard | Binary search on partition of smaller array |

**Time:** O(log n) **Space:** O(1)

> [!WARNING]
> The most common bug: `mid = (lo + hi) / 2` causes integer overflow when lo + hi exceeds Integer.MAX_VALUE. Always use `lo + (hi - lo) / 2`.

> **Battle-tested interview insight:** "Binary search on answer" (Koko, Ship Packages, Minimum Days to Bloom) is the pattern that separates senior candidates. The key realization: "I'm not searching an array — I'm searching the answer space and checking feasibility."

---

## Pattern 7 — Tree Traversals

**What it is:** Systematic traversal of binary trees using either DFS (recursive/stack) or BFS (queue).

**When to recognize it:**
- "Level order traversal" → BFS
- "Path sum", "max depth", "serialize/deserialize" → DFS
- "Validate BST" → In-order DFS
- "LCA" → Post-order DFS

### Core Templates

```java
// BFS — Level Order
public List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> result = new ArrayList<>();
    if (root == null) return result;
    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);
    while (!queue.isEmpty()) {
        int size = queue.size(); // CRITICAL: snapshot level size
        List<Integer> level = new ArrayList<>();
        for (int i = 0; i < size; i++) {
            TreeNode node = queue.poll();
            level.add(node.val);
            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
        result.add(level);
    }
    return result;
}

// DFS — Post-order (useful for path problems)
public int maxPathSum(TreeNode root) {
    int[] globalMax = {Integer.MIN_VALUE};
    dfs(root, globalMax);
    return globalMax[0];
}

private int dfs(TreeNode node, int[] globalMax) {
    if (node == null) return 0;
    int left = Math.max(0, dfs(node.left, globalMax));   // ignore negative paths
    int right = Math.max(0, dfs(node.right, globalMax));
    globalMax[0] = Math.max(globalMax[0], left + node.val + right); // path through node
    return node.val + Math.max(left, right); // return best single-branch path upward
}

// Validate BST — In-order with range
public boolean isValidBST(TreeNode root) {
    return validate(root, Long.MIN_VALUE, Long.MAX_VALUE);
}
private boolean validate(TreeNode node, long min, long max) {
    if (node == null) return true;
    if (node.val <= min || node.val >= max) return false;
    return validate(node.left, min, node.val) && validate(node.right, node.val, max);
}
```

### Key Problems

| Problem | LC # | Traversal | Key Insight |
|---|---|---|---|
| Binary Tree Level Order Traversal | 102 | BFS | Snapshot queue size per level |
| Binary Tree Maximum Path Sum | 124 | Post-order DFS | Return best single path up; track global max |
| Validate BST | 98 | Pre-order DFS | Pass min/max range down recursion |
| Lowest Common Ancestor | 236 | Post-order DFS | If both subtrees return non-null, root is LCA |
| Serialize and Deserialize Binary Tree | 297 | Pre-order DFS | Use null markers for structure preservation |
| Binary Tree Right Side View | 199 | BFS | Last element of each level |

**Time:** O(n) **Space:** O(h) DFS (h = height); O(w) BFS (w = max width)

---

## Pattern 8 — Backtracking

**What it is:** Systematically explore all possibilities by making choices, recursing, and undoing choices (backtrack). Builds a decision tree and prunes invalid branches early.

**When to recognize it:**
- "Generate all combinations/permutations/subsets"
- "Find all paths in a grid/tree"
- "Solve a constraint satisfaction problem (Sudoku, N-Queens)"

### Core Template

```java
// Generic backtracking template
void backtrack(State current, List<State> result, /* constraints */) {
    // Base case — valid complete solution
    if (isComplete(current)) {
        result.add(new ArrayList<>(current)); // deep copy!
        return;
    }

    for (Choice choice : getChoices(current)) {
        if (isValid(choice, current)) {
            // CHOOSE
            current.add(choice);
            // EXPLORE
            backtrack(current, result, /* updated constraints */);
            // UNCHOOSE (backtrack)
            current.remove(current.size() - 1);
        }
    }
}

// Concrete: Generate all subsets
public List<List<Integer>> subsets(int[] nums) {
    List<List<Integer>> result = new ArrayList<>();
    backtrack(nums, 0, new ArrayList<>(), result);
    return result;
}

private void backtrack(int[] nums, int start, List<Integer> current, List<List<Integer>> result) {
    result.add(new ArrayList<>(current)); // add current state (all subsets valid)
    for (int i = start; i < nums.length; i++) {
        current.add(nums[i]);                          // choose
        backtrack(nums, i + 1, current, result);       // explore (i+1 prevents reuse)
        current.remove(current.size() - 1);            // unchoose
    }
}
```

### Key Problems

| Problem | LC # | Pruning strategy | Key Insight |
|---|---|---|---|
| Subsets | 78 | None needed | Add at every node of decision tree |
| Subsets II (with duplicates) | 90 | Skip duplicate at same level | Sort first, skip if nums[i] == nums[i-1] at same start |
| Combinations | 77 | Stop when remaining < needed | `i <= n - (k - current.size()) + 1` |
| Permutations | 46 | Used[] boolean array | No start index — use visited set |
| Word Search | 79 | Out of bounds, visited check | Mark cell visited in-place, restore after backtrack |
| N-Queens | 51 | Column + diagonal sets | O(1) diagonal check with sets |

**Time:** Generally O(2^n) or O(n!) — exponential by nature
**Space:** O(n) recursion depth

> [!WARNING]
> Common mistake: not making a deep copy when adding to results. `result.add(current)` adds a reference — when you backtrack and modify `current`, all previously added entries change too.

---

## Pattern 9 — Dynamic Programming

**What it is:** Break problem into overlapping subproblems. Solve each subproblem once, store results. Two implementations: top-down (memoization) or bottom-up (tabulation).

**When to recognize it:**
- "Optimal (minimum/maximum) value"
- "Count the number of ways"
- "Overlapping subproblems visible in recursive tree"
- "Choices at each step affect future choices"

| Sub-pattern | Signature | Examples |
|---|---|---|
| 0/1 Knapsack | Include or exclude each item | Subset Sum, Partition Equal Subset |
| Unbounded Knapsack | Items reusable | Coin Change, Combination Sum IV |
| LCS / LIS | Compare two sequences | Edit Distance, Longest Common Subsequence |
| Matrix DP | 2D grid traversal | Unique Paths, Minimum Path Sum |
| State machine DP | States transition | Buy/Sell Stock with cooldown |

### Core Templates

```java
// Top-down memoization template
Map<String, Integer> memo = new HashMap<>();

public int solve(int[] arr, int idx, int remaining) {
    String key = idx + "," + remaining; // cache key
    if (memo.containsKey(key)) return memo.get(key);

    // base cases
    if (remaining == 0) return 0;
    if (idx >= arr.length) return Integer.MAX_VALUE / 2; // impossible

    // choices
    int result = Math.min(
        1 + solve(arr, idx, remaining - arr[idx]),  // use current
        solve(arr, idx + 1, remaining)               // skip current
    );
    memo.put(key, result);
    return result;
}

// Bottom-up — Coin Change
public int coinChange(int[] coins, int amount) {
    int[] dp = new int[amount + 1];
    Arrays.fill(dp, amount + 1); // initialize to "impossible"
    dp[0] = 0;
    for (int i = 1; i <= amount; i++) {
        for (int coin : coins) {
            if (coin <= i) {
                dp[i] = Math.min(dp[i], dp[i - coin] + 1);
            }
        }
    }
    return dp[amount] > amount ? -1 : dp[amount];
}

// 0/1 Knapsack
public boolean canPartition(int[] nums) {
    int sum = Arrays.stream(nums).sum();
    if (sum % 2 != 0) return false;
    int target = sum / 2;
    boolean[] dp = new boolean[target + 1];
    dp[0] = true;
    for (int num : nums) {
        for (int j = target; j >= num; j--) { // iterate backwards for 0/1
            dp[j] = dp[j] || dp[j - num];
        }
    }
    return dp[target];
}
```

### Key Problems

| Problem | LC # | Sub-pattern | Recurrence |
|---|---|---|---|
| Climbing Stairs | 70 | Linear DP | dp[i] = dp[i-1] + dp[i-2] |
| House Robber | 198 | Linear DP | dp[i] = max(dp[i-1], dp[i-2] + nums[i]) |
| Coin Change | 322 | Unbounded Knapsack | dp[i] = min(dp[i-coin] + 1) for all coins |
| Longest Increasing Subsequence | 300 | LIS | dp[i] = max(dp[j]+1) for j < i where nums[j] < nums[i] |
| Edit Distance | 72 | LCS variant | dp[i][j] = min insert/delete/replace |
| Partition Equal Subset Sum | 416 | 0/1 Knapsack | Can we reach target with subset? |
| Word Break | 139 | Unbounded | dp[i] = true if dp[j] && s[j..i] in dict |

**Time:** O(n²) typical; O(n) with space optimization
**Space:** O(n) or O(n²) for 2D DP; often reducible to O(1) with rolling array

> **Battle-tested interview insight:** Start by asking "What is the state?" and "What is the transition?". Say these out loud. Interviewers award partial credit for a correct recurrence relation even if the implementation has bugs.

---

## Pattern 10 — Graph Traversals

**What it is:** BFS for shortest paths (unweighted) and level-by-level exploration; DFS for connected components, cycle detection, topological sort.

**When to recognize it:**
- "Number of islands / connected components" → DFS/BFS
- "Shortest path in unweighted graph" → BFS
- "Detect cycle / topological ordering" → DFS with color states
- "Course prerequisites" → Topological sort (Kahn's or DFS)

### Core Templates

```java
// DFS — Number of Islands
public int numIslands(char[][] grid) {
    int count = 0;
    for (int i = 0; i < grid.length; i++) {
        for (int j = 0; j < grid[0].length; j++) {
            if (grid[i][j] == '1') {
                dfs(grid, i, j);
                count++;
            }
        }
    }
    return count;
}

private void dfs(char[][] grid, int r, int c) {
    if (r < 0 || r >= grid.length || c < 0 || c >= grid[0].length || grid[r][c] != '1') return;
    grid[r][c] = '0'; // mark visited
    dfs(grid, r+1, c); dfs(grid, r-1, c);
    dfs(grid, r, c+1); dfs(grid, r, c-1);
}

// Topological Sort — Kahn's Algorithm (BFS-based)
public boolean canFinish(int numCourses, int[][] prerequisites) {
    int[] inDegree = new int[numCourses];
    List<List<Integer>> adj = new ArrayList<>();
    for (int i = 0; i < numCourses; i++) adj.add(new ArrayList<>());

    for (int[] pre : prerequisites) {
        adj.get(pre[1]).add(pre[0]);
        inDegree[pre[0]]++;
    }

    Queue<Integer> queue = new LinkedList<>();
    for (int i = 0; i < numCourses; i++) {
        if (inDegree[i] == 0) queue.offer(i);
    }

    int processed = 0;
    while (!queue.isEmpty()) {
        int course = queue.poll();
        processed++;
        for (int next : adj.get(course)) {
            if (--inDegree[next] == 0) queue.offer(next);
        }
    }
    return processed == numCourses; // false = cycle exists
}
```

### Key Problems

| Problem | LC # | Algorithm | Key Insight |
|---|---|---|---|
| Number of Islands | 200 | DFS/BFS | Flood fill — sink visited land |
| Clone Graph | 133 | BFS + HashMap | Map old→new node, avoid re-cloning |
| Course Schedule | 207 | Topological sort | Cycle detection = can't finish all courses |
| Pacific Atlantic Water Flow | 417 | Reverse BFS | BFS from ocean boundaries inward |
| Word Ladder | 127 | BFS | Level = transformation steps |
| Dijkstra's (basic) | — | BFS + PQ | Use `int[] dist` + min-heap for weighted |

**Time:** O(V + E) **Space:** O(V + E)

---

## Pattern 11 — Heap / Priority Queue

**What it is:** A binary heap that gives O(log n) insert and O(1) peek/O(log n) extract. Java's `PriorityQueue` is a min-heap by default.

**When to recognize it:**
- "Kth largest/smallest element"
- "Top K frequent elements"
- "Merge K sorted lists/arrays"
- "Sliding window maximum"
- "Find median from data stream"

| Use case | Heap type |
|---|---|
| Kth **largest** | Min-heap of size K (root = Kth largest) |
| Kth **smallest** | Max-heap of size K (root = Kth smallest) |
| Top K frequent | Min-heap of size K, keyed by frequency |
| Merge K sorted | Min-heap with (value, listIndex, elementIndex) |

### Core Template

```java
// Kth Largest Element — maintain min-heap of size K
public int findKthLargest(int[] nums, int k) {
    PriorityQueue<Integer> minHeap = new PriorityQueue<>(); // min-heap
    for (int num : nums) {
        minHeap.offer(num);
        if (minHeap.size() > k) minHeap.poll(); // evict smallest
    }
    return minHeap.peek(); // root = Kth largest
}

// Merge K Sorted Lists
public ListNode mergeKLists(ListNode[] lists) {
    PriorityQueue<ListNode> pq = new PriorityQueue<>((a, b) -> a.val - b.val);
    for (ListNode head : lists) {
        if (head != null) pq.offer(head);
    }
    ListNode dummy = new ListNode(0), cur = dummy;
    while (!pq.isEmpty()) {
        cur.next = pq.poll();
        cur = cur.next;
        if (cur.next != null) pq.offer(cur.next);
    }
    return dummy.next;
}

// Find Median from Data Stream
class MedianFinder {
    PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder()); // lower half
    PriorityQueue<Integer> minHeap = new PriorityQueue<>(); // upper half

    public void addNum(int num) {
        maxHeap.offer(num);
        minHeap.offer(maxHeap.poll()); // balance: ensure minHeap has top elements
        if (maxHeap.size() < minHeap.size()) maxHeap.offer(minHeap.poll());
    }

    public double findMedian() {
        return maxHeap.size() > minHeap.size()
            ? maxHeap.peek()
            : (maxHeap.peek() + minHeap.peek()) / 2.0;
    }
}
```

### Key Problems

| Problem | LC # | Heap type | Key Insight |
|---|---|---|---|
| Kth Largest Element in Array | 215 | Min-heap size K | Root of min-heap after processing all = Kth largest |
| Top K Frequent Elements | 347 | Min-heap by frequency | Bucket sort is O(n) alternative |
| Merge K Sorted Lists | 23 | Min-heap | Track list + position per entry |
| Find Median from Data Stream | 295 | Two heaps | Max-heap lower half + min-heap upper half |

**Time:** O(n log k) typical **Space:** O(k)

---

## Pattern 12 — Monotonic Stack

**What it is:** A stack that maintains elements in monotonically increasing or decreasing order. Used to find the "next greater/smaller" element in O(n).

**When to recognize it:**
- "Next greater element to the right/left"
- "Previous smaller element"
- "Largest rectangle in histogram"
- "Daily temperatures" (days until warmer)

### Core Template

```java
// Next Greater Element — monotonic decreasing stack
public int[] nextGreaterElement(int[] nums) {
    int[] result = new int[nums.length];
    Arrays.fill(result, -1);
    Deque<Integer> stack = new ArrayDeque<>(); // stores INDICES

    for (int i = 0; i < nums.length; i++) {
        // Pop elements smaller than current — current is their "next greater"
        while (!stack.isEmpty() && nums[stack.peek()] < nums[i]) {
            result[stack.pop()] = nums[i];
        }
        stack.push(i);
    }
    return result;
}
```

### Key Problems

| Problem | LC # | Stack type | Key Insight |
|---|---|---|---|
| Daily Temperatures | 739 | Monotonic decreasing | Days until warmer = index difference |
| Largest Rectangle in Histogram | 84 | Monotonic increasing | Pop when shorter bar found, compute area |
| Next Greater Element I | 496 | Monotonic decreasing | Precompute map, then answer queries |
| Trapping Rain Water | 42 | Two-pointer or stack | Stack variant: pop when taller right bar found |

**Time:** O(n) — each element pushed/popped once **Space:** O(n)

---

## Pattern 13 — Trie (Prefix Tree)

**What it is:** A tree where each path from root to node represents a string prefix. Insert and search are O(m) where m = word length.

**When to recognize it:**
- "Autocomplete / prefix search"
- "Word search with prefix queries"
- "Count words with given prefix"

### Core Template

```java
class TrieNode {
    TrieNode[] children = new TrieNode[26];
    boolean isEnd = false;
}

class Trie {
    TrieNode root = new TrieNode();

    public void insert(String word) {
        TrieNode node = root;
        for (char c : word.toCharArray()) {
            int idx = c - 'a';
            if (node.children[idx] == null) node.children[idx] = new TrieNode();
            node = node.children[idx];
        }
        node.isEnd = true;
    }

    public boolean search(String word) {
        TrieNode node = root;
        for (char c : word.toCharArray()) {
            int idx = c - 'a';
            if (node.children[idx] == null) return false;
            node = node.children[idx];
        }
        return node.isEnd;
    }

    public boolean startsWith(String prefix) {
        TrieNode node = root;
        for (char c : prefix.toCharArray()) {
            int idx = c - 'a';
            if (node.children[idx] == null) return false;
            node = node.children[idx];
        }
        return true; // node exists = prefix exists
    }
}
```

### Key Problems

| Problem | LC # | Key Insight |
|---|---|---|
| Implement Trie | 208 | Baseline implementation |
| Word Search II | 212 | Backtracking + Trie (prune using startsWith) |
| Replace Words | 648 | Find shortest root prefix in Trie |
| Design Search Autocomplete System | 642 | Trie + frequency tracking per node |

**Time:** O(m) insert/search (m = word length) **Space:** O(ALPHABET_SIZE × N × M)

---

## Pattern 14 — Union Find (Disjoint Set Union)

**What it is:** Data structure to efficiently track connected components. Supports union (merge components) and find (which component is an element in) operations.

**When to recognize it:**
- "Number of connected components"
- "Detect cycle in undirected graph"
- "Accounts merge" (group by common email)
- "Minimum spanning tree" (Kruskal's)

### Core Template

```java
class UnionFind {
    int[] parent, rank;

    UnionFind(int n) {
        parent = new int[n];
        rank = new int[n];
        for (int i = 0; i < n; i++) parent[i] = i; // each node is its own parent
    }

    public int find(int x) {
        if (parent[x] != x) parent[x] = find(parent[x]); // path compression
        return parent[x];
    }

    public boolean union(int x, int y) {
        int px = find(x), py = find(y);
        if (px == py) return false; // already connected
        // Union by rank
        if (rank[px] < rank[py]) parent[px] = py;
        else if (rank[px] > rank[py]) parent[py] = px;
        else { parent[py] = px; rank[px]++; }
        return true;
    }
}
```

### Key Problems

| Problem | LC # | Key Insight |
|---|---|---|
| Number of Connected Components | 323 | Count successful union operations |
| Accounts Merge | 721 | Union accounts sharing an email |
| Redundant Connection | 684 | Cycle detected when union returns false |
| Number of Islands II | 305 | Dynamic union-find as islands added |

**Time:** O(α(n)) per operation (inverse Ackermann — effectively O(1))
**Space:** O(n)

---

## Quick Reference — Complexity Summary

| Pattern | Time | Space | Trigger |
|---|---|---|---|
| Sliding Window | O(n) | O(1)–O(k) | Subarray/substring property |
| Two Pointers | O(n) | O(1) | Sorted array, pair sum |
| Fast & Slow | O(n) | O(1) | Cycle, middle of list |
| Merge Intervals | O(n log n) | O(n) | Overlapping intervals |
| Cyclic Sort | O(n) | O(1) | Numbers 1 to N |
| Binary Search | O(log n) | O(1) | Sorted / monotonic answer |
| Tree DFS/BFS | O(n) | O(h)/O(w) | Tree problems |
| Backtracking | O(2^n) / O(n!) | O(n) | Generate all solutions |
| Dynamic Programming | O(n²) typical | O(n)–O(n²) | Optimal with overlapping subproblems |
| Graph BFS/DFS | O(V+E) | O(V+E) | Components, paths |
| Heap | O(n log k) | O(k) | Kth, top K, merge K |
| Monotonic Stack | O(n) | O(n) | Next greater/smaller |
| Trie | O(m) per op | O(n×m) | Prefix matching |
| Union Find | O(α(n)) | O(n) | Connected components |

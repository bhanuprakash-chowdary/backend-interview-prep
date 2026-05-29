# Blind 75 — Interview Problem List

> Organized by pattern. Priority-tagged for a 4.5yr backend engineer targeting 25–30 LPA.

---

> [!NOTE]
> The "Blind 75" is a curated list by a Facebook engineer that covers the essential interview problem space. You do not need to know all 75 equally — **prioritize Must-do first, then Important**. For 25–30 LPA product companies, this list covers 90%+ of what you'll encounter.

---

## Top 10 Problems That Appear Most at FAANG / Product Companies

> [!TIP]
> If you have only 2 weeks, master these 10. They appear in over 60% of reported interview experiences at Flipkart, Amazon, Google, Microsoft, Swiggy, Zomato, CRED, PhonePe, Razorpay.

| Rank | Problem | LC # | Why It Appears |
|---|---|---|---|
| 1 | Two Sum | 1 | Tests HashMap thinking; baseline for all pair problems |
| 2 | Merge Intervals | 56 | Calendar, scheduling — every product company uses this |
| 3 | LRU Cache | 146 | Tests LinkedHashMap or custom DLL+HashMap; system-relevance |
| 4 | Binary Tree Level Order | 102 | BFS template — appears in 40%+ tree rounds |
| 5 | Coin Change | 322 | DP fundamentals; most common DP warm-up |
| 6 | Number of Islands | 200 | Graph DFS — every company asks a grid problem |
| 7 | Search in Rotated Array | 33 | Binary search variant — tests real pattern understanding |
| 8 | Meeting Rooms II | 253 | Heap + intervals — directly maps to real scheduling |
| 9 | Word Break | 139 | DP + string — asked at Flipkart, Amazon, Google |
| 10 | Clone Graph | 133 | BFS + pointer tracking — tests graph fundamentals |

---

## Arrays & Strings

| # | Problem | LC # | Pattern | Difficulty | Priority | Key Insight |
|---|---|---|---|---|---|---|
| 1 | Two Sum | 1 | Hash Map | Easy | **Must-do** | Complement lookup in O(1) |
| 2 | Best Time to Buy and Sell Stock | 121 | Greedy | Easy | **Must-do** | Track min price seen so far |
| 3 | Contains Duplicate | 217 | Hash Set | Easy | Must-do | HashSet O(1) lookup |
| 4 | Product of Array Except Self | 238 | Prefix/Suffix | Medium | **Must-do** | Left product × right product, no division |
| 5 | Maximum Subarray | 53 | Kadane's | Medium | **Must-do** | dp[i] = max(nums[i], dp[i-1]+nums[i]) |
| 6 | Maximum Product Subarray | 152 | DP | Medium | Important | Track both max and min (negatives flip) |
| 7 | Find Minimum in Rotated Array | 153 | Binary Search | Medium | **Must-do** | Binary search pivot |
| 8 | Search in Rotated Array | 33 | Binary Search | Medium | **Must-do** | One half always sorted |
| 9 | 3Sum | 15 | Two Pointers | Medium | **Must-do** | Fix one, two-pointer remaining sorted |
| 10 | Container With Most Water | 11 | Two Pointers | Medium | **Must-do** | Move shorter line inward |

---

## Sliding Window

| # | Problem | LC # | Pattern | Difficulty | Priority | Key Insight |
|---|---|---|---|---|---|---|
| 11 | Best Time to Buy & Sell Stock | 121 | Sliding Window | Easy | Must-do | Min left, max profit |
| 12 | Longest Substring Without Repeating | 3 | Sliding Window | Medium | **Must-do** | HashMap of last seen index, update left |
| 13 | Longest Repeating Char Replacement | 424 | Sliding Window | Medium | **Must-do** | window - maxFreq <= k is valid |
| 14 | Minimum Window Substring | 76 | Sliding Window | Hard | Important | Two frequency maps, formed counter |
| 15 | Sliding Window Maximum | 239 | Monotonic Deque | Hard | Nice-to-have | Deque stores indices in decreasing order |

---

## Binary Search

| # | Problem | LC # | Pattern | Difficulty | Priority | Key Insight |
|---|---|---|---|---|---|---|
| 16 | Binary Search | 704 | Binary Search | Easy | Must-do | Baseline template |
| 17 | Search in Rotated Array | 33 | Binary Search | Medium | Must-do | (covered above) |
| 18 | Find Minimum in Rotated Array | 153 | Binary Search | Medium | Must-do | (covered above) |
| 19 | Koko Eating Bananas | 875 | BS on Answer | Medium | Important | Minimize speed, check hours feasibility |
| 20 | Median of Two Sorted Arrays | 4 | Binary Search | Hard | Nice-to-have | Partition smaller array, binary search |

---

## Linked List

| # | Problem | LC # | Pattern | Difficulty | Priority | Key Insight |
|---|---|---|---|---|---|---|
| 21 | Reverse Linked List | 206 | Iterative/Recursive | Easy | **Must-do** | Three pointers: prev, curr, next |
| 22 | Merge Two Sorted Lists | 21 | Two Pointers | Easy | **Must-do** | Dummy head simplifies edge cases |
| 23 | Linked List Cycle | 141 | Fast & Slow | Easy | **Must-do** | Fast catches slow in cycle |
| 24 | Reorder List | 143 | Multiple patterns | Medium | Important | Find mid, reverse second half, merge |
| 25 | Remove Nth Node From End | 19 | Two Pointers | Medium | **Must-do** | Fast pointer N steps ahead |
| 26 | Merge K Sorted Lists | 23 | Heap | Hard | **Must-do** | Min-heap of list heads |
| 27 | LRU Cache | 146 | DLL + HashMap | Medium | **Must-do** | O(1) get/put via doubly linked list |

---

## Trees

| # | Problem | LC # | Pattern | Difficulty | Priority | Key Insight |
|---|---|---|---|---|---|---|
| 28 | Maximum Depth of Binary Tree | 104 | DFS | Easy | Must-do | max(left, right) + 1 |
| 29 | Same Tree | 100 | DFS | Easy | Must-do | Recursive structural comparison |
| 30 | Invert Binary Tree | 226 | DFS | Easy | Must-do | Swap left/right at each node |
| 31 | Binary Tree Level Order | 102 | BFS | Medium | **Must-do** | Queue + level size snapshot |
| 32 | Validate BST | 98 | DFS + range | Medium | **Must-do** | Pass min/max bounds through recursion |
| 33 | Lowest Common Ancestor | 236 | Post-order DFS | Medium | **Must-do** | Both subtrees non-null → current is LCA |
| 34 | Binary Tree Maximum Path Sum | 124 | Post-order DFS | Hard | **Must-do** | Return best branch up, track global max |
| 35 | Serialize and Deserialize BT | 297 | Pre-order DFS | Hard | Important | Use null markers, queue for deserialization |
| 36 | Subtree of Another Tree | 572 | DFS | Easy | Important | isSameTree at every node |
| 37 | Kth Smallest in BST | 230 | In-order DFS | Medium | Important | In-order = sorted for BST |
| 38 | Construct BT from Preorder+Inorder | 105 | Recursion | Medium | Important | preorder[0] = root; find root in inorder |
| 39 | Binary Tree Right Side View | 199 | BFS | Medium | Important | Last element per BFS level |

---

## Dynamic Programming

| # | Problem | LC # | Pattern | Difficulty | Priority | Key Insight |
|---|---|---|---|---|---|---|
| 40 | Climbing Stairs | 70 | Linear DP | Easy | Must-do | Fibonacci-style: dp[i] = dp[i-1] + dp[i-2] |
| 41 | House Robber | 198 | Linear DP | Medium | **Must-do** | dp[i] = max(dp[i-1], dp[i-2]+nums[i]) |
| 42 | House Robber II | 213 | DP | Medium | Important | Run House Robber on [0..n-2] and [1..n-1] |
| 43 | Longest Palindromic Substring | 5 | DP/Expand | Medium | **Must-do** | Expand around center, O(n²) |
| 44 | Palindromic Substrings | 647 | DP/Expand | Medium | Important | Count expansions, not find them |
| 45 | Decode Ways | 91 | Linear DP | Medium | **Must-do** | dp[i] = dp[i-1] (1 digit) + dp[i-2] (2 digits) |
| 46 | Coin Change | 322 | Unbounded Knapsack | Medium | **Must-do** | dp[i] = min(dp[i-coin]+1) |
| 47 | Maximum Product Subarray | 152 | DP | Medium | Important | (covered above) |
| 48 | Word Break | 139 | DP | Medium | **Must-do** | dp[i] = true if dp[j] && word in dict |
| 49 | Longest Increasing Subsequence | 300 | DP / Binary Search | Medium | **Must-do** | dp[i] = max(dp[j]+1) for j<i; O(n log n) with patience sort |
| 50 | Unique Paths | 62 | Matrix DP | Medium | Important | dp[i][j] = dp[i-1][j] + dp[i][j-1] |
| 51 | Jump Game | 55 | Greedy | Medium | **Must-do** | Track max reachable index |
| 52 | Partition Equal Subset Sum | 416 | 0/1 Knapsack | Medium | Important | Find subset summing to total/2 |

---

## Graphs

| # | Problem | LC # | Pattern | Difficulty | Priority | Key Insight |
|---|---|---|---|---|---|---|
| 53 | Number of Islands | 200 | DFS/BFS | Medium | **Must-do** | Flood fill — mark visited |
| 54 | Clone Graph | 133 | BFS + HashMap | Medium | **Must-do** | Map old→new, avoid recopy |
| 55 | Course Schedule | 207 | Topological Sort | Medium | **Must-do** | Cycle = can't finish courses |
| 56 | Course Schedule II | 210 | Topological Sort | Medium | Important | Return sorted order (Kahn's) |
| 57 | Pacific Atlantic Water Flow | 417 | Multi-source BFS | Medium | Important | BFS from both oceans inward |
| 58 | Number of Connected Components | 323 | Union Find / DFS | Medium | Important | Count components |
| 59 | Graph Valid Tree | 261 | Union Find | Medium | Important | n-1 edges + no cycle = tree |
| 60 | Alien Dictionary | 269 | Topological Sort | Hard | Nice-to-have | Build graph from adjacent words |

---

## Heap / Priority Queue

| # | Problem | LC # | Pattern | Difficulty | Priority | Key Insight |
|---|---|---|---|---|---|---|
| 61 | Top K Frequent Elements | 347 | Min-Heap | Medium | **Must-do** | Min-heap of size K by frequency |
| 62 | Find Median from Data Stream | 295 | Two Heaps | Hard | Important | Max-heap lower + min-heap upper |
| 63 | Merge K Sorted Lists | 23 | Heap | Hard | Must-do | (covered above) |

---

## Intervals

| # | Problem | LC # | Pattern | Difficulty | Priority | Key Insight |
|---|---|---|---|---|---|---|
| 64 | Merge Intervals | 56 | Greedy | Medium | **Must-do** | Sort by start, merge if overlap |
| 65 | Insert Interval | 57 | Greedy | Medium | **Must-do** | Three-phase: before, merge, after |
| 66 | Non-overlapping Intervals | 435 | Greedy | Medium | Important | Sort by end time, greedily keep |
| 67 | Meeting Rooms II | 253 | Heap | Medium | **Must-do** | Min-heap of end times |

---

## Matrix

| # | Problem | LC # | Pattern | Difficulty | Priority | Key Insight |
|---|---|---|---|---|---|---|
| 68 | Set Matrix Zeroes | 73 | Array | Medium | Must-do | Use first row/col as flags |
| 69 | Spiral Matrix | 54 | Simulation | Medium | Important | Boundary shrink after each pass |
| 70 | Rotate Image | 48 | Matrix | Medium | Important | Transpose then reverse each row |
| 71 | Word Search | 79 | Backtracking | Medium | **Must-do** | DFS with in-place visited marking |

---

## Bit Manipulation

| # | Problem | LC # | Pattern | Difficulty | Priority | Key Insight |
|---|---|---|---|---|---|---|
| 72 | Number of 1 Bits | 191 | Bit Manipulation | Easy | Must-do | n & (n-1) clears lowest set bit |
| 73 | Counting Bits | 338 | DP + Bits | Easy | Must-do | dp[i] = dp[i >> 1] + (i & 1) |
| 74 | Reverse Bits | 190 | Bit Manipulation | Easy | Important | Shift and OR for 32 iterations |
| 75 | Missing Number | 268 | XOR / Math | Easy | Must-do | XOR all indices and values cancels |

---

## The 25 Most Important Problems for a 4.5yr Backend Engineer

> [!NOTE]
> These 25 are the most likely to appear at Flipkart, Razorpay, PhonePe, CRED, Swiggy, Zomato, Amazon, Microsoft. Master these before expanding.

| # | Problem | LC # | Why it matters for backend |
|---|---|---|---|
| 1 | LRU Cache | 146 | Directly maps to caching systems |
| 2 | Merge Intervals | 56 | Scheduling, calendar APIs |
| 3 | Meeting Rooms II | 253 | Resource allocation problems |
| 4 | Top K Frequent Elements | 347 | Analytics, recommendation engines |
| 5 | Course Schedule | 207 | Dependency resolution, service init order |
| 6 | Word Break | 139 | Tokenization, URL routing |
| 7 | Number of Islands | 200 | Network connectivity, cluster detection |
| 8 | Search in Rotated Array | 33 | Log search, time-series data |
| 9 | Binary Tree Level Order | 102 | JSON tree traversal, org charts |
| 10 | Lowest Common Ancestor | 236 | Category trees, ACL hierarchies |
| 11 | Merge K Sorted Lists | 23 | Merge sorted database results, log merging |
| 12 | Longest Substring Without Repeating | 3 | Token parsing, stream processing |
| 13 | Product of Array Except Self | 238 | Tests space-time tradeoff thinking |
| 14 | Find Median from Data Stream | 295 | Monitoring, percentile calculation |
| 15 | 3Sum | 15 | Tests two-pointer mastery |
| 16 | House Robber | 198 | DP fundamentals for optimization |
| 17 | Coin Change | 322 | Pricing, denomination problems |
| 18 | Word Ladder | 127 | Graph BFS, state transition systems |
| 19 | Trapping Rain Water | 42 | Tests problem visualization ability |
| 20 | Jump Game | 55 | Greedy — optimal step problems |
| 21 | Pacific Atlantic Water Flow | 417 | Multi-source BFS in grid systems |
| 22 | Design Add and Search Words | 211 | Trie application, prefix search |
| 23 | Serialize and Deserialize BT | 297 | JSON/XML tree serialization |
| 24 | Partition Equal Subset Sum | 416 | 0/1 Knapsack — resource partitioning |
| 25 | Maximum Path Sum | 124 | Tree DP — tests recursion depth |

---

## Time Complexity Reference Card

| Operation | Array | HashMap | LinkedList | BST | Heap | Trie |
|---|---|---|---|---|---|---|
| Access by index | O(1) | — | O(n) | — | — | — |
| Search | O(n) | O(1) avg | O(n) | O(log n) | O(n) | O(m) |
| Insert | O(n) | O(1) avg | O(1) | O(log n) | O(log n) | O(m) |
| Delete | O(n) | O(1) avg | O(1) | O(log n) | O(log n) | O(m) |
| Min/Max | O(n) | — | O(n) | O(log n) | O(1) peek | — |

> m = string length for Trie operations

---

## Sorting Algorithm Reference

| Algorithm | Best | Average | Worst | Space | Stable | Use when |
|---|---|---|---|---|---|---|
| QuickSort | O(n log n) | O(n log n) | O(n²) | O(log n) | No | General purpose |
| MergeSort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes | Stable sort needed |
| HeapSort | O(n log n) | O(n log n) | O(n log n) | O(1) | No | In-place + worst case guarantee |
| TimSort (Java) | O(n) | O(n log n) | O(n log n) | O(n) | Yes | Java's Arrays.sort for objects |
| Counting Sort | O(n+k) | O(n+k) | O(n+k) | O(k) | Yes | Small integer range |
| Bucket Sort | O(n+k) | O(n+k) | O(n²) | O(n+k) | Yes | Uniform distribution |

---

## Revision Cheatsheet

```
PATTERN → TRIGGER → TEMPLATE → KEY PROBLEMS

Sliding Window    → subarray/substring property → expand right, shrink left
Two Pointers      → sorted, pair sum            → opposite or same direction
Fast & Slow       → cycle, middle               → Floyd's algorithm
Binary Search     → sorted / minimize answer    → lo + (hi-lo)/2, never overflow
Tree DFS          → path sum, validate, LCA     → pre/in/post order recursion
Tree BFS          → level order, right view     → queue + level size snapshot
Backtracking      → generate ALL solutions      → choose → explore → unchoose
DP                → optimal, count ways         → state + transition + base case
Graph DFS/BFS     → components, shortest path   → visited set + adjacency list
Heap              → Kth, top K, merge K         → min/max heap with size K
Monotonic Stack   → next greater/smaller        → push index, pop when condition met
Union Find        → components, cycle detect    → parent array + path compression
Trie              → prefix search               → TrieNode[26], isEnd flag
Merge Intervals   → overlapping intervals       → sort by start, compare with last
```

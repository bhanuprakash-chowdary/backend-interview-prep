# 90-Day DSA Schedule — Working Professional Edition

> Target: 7.5–8.5 / 10 | 30 min weekdays · 60 min weekends | Pattern-based progression

---

## The Core Philosophy

> [!NOTE]
> **DSA is a tool, not a fetish.**
>
> You are a backend engineer with 4.5 years of production experience. DSA is a gate you need to pass — not a career in itself. A 7.5/10 DSA score paired with a 9.5/10 backend depth score will get you to 25–30 LPA at every serious product company. Don't optimize for the wrong thing.

| Mindset trap | Reality |
|---|---|
| "I need to solve 300 problems" | 75 well-understood problems = 7.5/10 |
| "I must solve Hard problems daily" | Product companies rarely go past Medium |
| "I should spend equal time on all patterns" | Binary Search, Trees, DP = 60% of all interviews |
| "I should practice 3 hours every day" | 30 min focused daily > 3 hour cramming weekly |

**The 90-day contract with yourself:**
- 30 minutes weekdays — no exceptions, no skipping
- 60 minutes on one weekend day — the deep practice session
- The other weekend day — rest or review only (no new problems)

---

## Schedule Overview

| Phase | Weeks | Focus | Goal |
|---|---|---|---|
| Foundation | 1–2 | Arrays + Strings (Sliding Window, Two Pointers) | Build core problem-solving instincts |
| Precision | 3–4 | Binary Search + Sorting Algorithms | Master the most tested single-topic pattern |
| Structure | 5–6 | Linked Lists + Trees | Handle pointer manipulation + recursive thinking |
| Optimization | 7–8 | Dynamic Programming foundations | Convert brute force to DP systematically |
| Scale | 9–10 | Graphs + Heaps | Multi-step problems, complex state |
| Hardening | 11–12 | Mixed practice + Hard problems | Build confidence, handle curve balls |
| Performance | 13 | Mock interview mode | Convert knowledge to live execution |

---

## Week 1 — Sliding Window Foundations

**Pattern focus:** Fixed and variable sliding window
**Daily time:** 30 min weekdays, 60 min one weekend day

| Day | Problem | LC # | Pattern variant | Time goal |
|---|---|---|---|---|
| Mon | Maximum Sum Subarray of Size K | — | Fixed window | 20 min |
| Tue | Longest Substring Without Repeating Chars | 3 | Variable window | 25 min |
| Wed | Fruits Into Baskets | 904 | Variable, 2 distinct | 30 min |
| Thu | Permutation in String | 567 | Fixed window + frequency | 30 min |
| Fri | Review: re-solve LC 3 without looking | 3 | Variable window | 15 min |
| Weekend | Longest Repeating Character Replacement | 424 | Variable + maxFreq trick | 60 min |

**Expected outcome:** Recognize sliding window pattern in under 60 seconds. Code the variable window template cleanly.

> [!TIP]
> The `maxFreq` trick in LC 424 is non-obvious. Understand why we don't need to decrease `maxFreq` when shrinking — this is the key interview insight.

---

## Week 2 — Two Pointers + Cyclic Sort

**Pattern focus:** Two pointers (opposite + same direction), Cyclic Sort

| Day | Problem | LC # | Pattern | Time goal |
|---|---|---|---|---|
| Mon | Two Sum II | 167 | Two Pointers, opposite | 15 min |
| Tue | Remove Duplicates from Sorted Array | 26 | Two Pointers, same direction | 15 min |
| Wed | Container With Most Water | 11 | Two Pointers | 25 min |
| Thu | 3Sum | 15 | Two Pointers + outer loop | 35 min |
| Fri | Trapping Rain Water | 42 | Two Pointers | 40 min |
| Weekend | Find Missing Number + Find All Duplicates | 268, 442 | Cyclic Sort | 60 min |

**Expected outcome:** Can instinctively apply two pointers to sorted array problems. No longer reach for nested loops.

---

## Week 3 — Binary Search Mastery

**Pattern focus:** Standard binary search, rotated array, binary search on answer

> [!WARNING]
> Binary search is tested far more than candidates expect. It appears in 40%+ of medium-difficulty interviews at product companies. Do not rush this week.

| Day | Problem | LC # | Variant | Time goal |
|---|---|---|---|---|
| Mon | Binary Search | 704 | Standard | 10 min (template practice) |
| Tue | Search in Rotated Sorted Array | 33 | Rotated | 30 min |
| Wed | Find Minimum in Rotated Array | 153 | Rotated | 25 min |
| Thu | Koko Eating Bananas | 875 | BS on Answer | 40 min |
| Fri | Capacity to Ship Packages in D Days | 1011 | BS on Answer | 40 min |
| Weekend | Median of Two Sorted Arrays | 4 | Hard — partition technique | 60 min |

**Expected outcome:** Recognize "binary search on answer" pattern. No off-by-one errors in binary search implementation.

---

## Week 4 — Sorting + Fast & Slow Pointers

**Pattern focus:** Merge Intervals, Fast & Slow Pointers

| Day | Problem | LC # | Pattern | Time goal |
|---|---|---|---|---|
| Mon | Merge Intervals | 56 | Merge Intervals | 30 min |
| Tue | Insert Interval | 57 | Merge Intervals | 30 min |
| Wed | Meeting Rooms II | 253 | Intervals + Heap | 35 min |
| Thu | Linked List Cycle | 141 | Fast & Slow | 20 min |
| Fri | Find Duplicate Number | 287 | Fast & Slow | 35 min |
| Weekend | Middle of Linked List + Reorder List | 876, 143 | Fast & Slow | 60 min |

**Expected outcome:** Can implement Floyd's cycle detection cleanly. Can identify interval overlap conditions instantly.

---

## Week 5 — Linked List Foundations

**Pattern focus:** Linked list pointer manipulation, dummy head technique

| Day | Problem | LC # | Difficulty | Time goal |
|---|---|---|---|---|
| Mon | Reverse Linked List | 206 | Easy | 15 min — both iterative and recursive |
| Tue | Merge Two Sorted Lists | 21 | Easy | 20 min — master dummy head |
| Wed | Remove Nth Node From End | 19 | Medium | 25 min |
| Thu | LRU Cache | 146 | Medium | 50 min — this is critical |
| Fri | Review + Clean LRU implementation | 146 | Medium | 30 min |
| Weekend | Reverse Nodes in K-Group | 25 | Hard | 60 min |

**Expected outcome:** LRU Cache implementable in under 25 minutes. Dummy head technique automatic.

> **Battle-tested interview insight:** LRU Cache (LC 146) is asked at nearly every fintech/e-commerce company. It tests your knowledge of Java's LinkedHashMap or your ability to build a doubly-linked list + HashMap. Know both versions.

---

## Week 6 — Trees: DFS + BFS

**Pattern focus:** Tree traversals, BST operations, LCA

| Day | Problem | LC # | Traversal | Time goal |
|---|---|---|---|---|
| Mon | Binary Tree Level Order Traversal | 102 | BFS | 25 min |
| Tue | Validate BST | 98 | Pre-order DFS | 25 min |
| Wed | Lowest Common Ancestor | 236 | Post-order DFS | 30 min |
| Thu | Binary Tree Maximum Path Sum | 124 | Post-order DFS | 45 min |
| Fri | Kth Smallest Element in BST | 230 | In-order DFS | 20 min |
| Weekend | Serialize and Deserialize BT | 297 | Hard | 60 min |

**Expected outcome:** Can identify pre/in/post/BFS traversal required by any tree problem within 2 minutes. Can implement level order traversal from memory.

---

## Week 7 — DP Part 1: Linear + 1D

**Pattern focus:** Fibonacci-style DP, House Robber pattern, string DP

> [!NOTE]
> DP is the pattern that separates 6/10 candidates from 8/10 candidates. Spend extra time here. The investment pays dividends across many problem types.

| Day | Problem | LC # | Sub-pattern | Time goal |
|---|---|---|---|---|
| Mon | Climbing Stairs | 70 | Linear DP | 15 min |
| Tue | House Robber | 198 | Linear DP | 25 min |
| Wed | House Robber II | 213 | Circular DP | 30 min |
| Thu | Decode Ways | 91 | String DP | 35 min |
| Fri | Jump Game | 55 | Greedy/DP | 25 min |
| Weekend | Longest Palindromic Substring | 5 | Expand around center | 60 min |

**Expected outcome:** Can articulate the state definition and recurrence relation before coding. Understand why bottom-up is often preferable.

---

## Week 8 — DP Part 2: Knapsack + Subsequences

**Pattern focus:** 0/1 Knapsack, Unbounded Knapsack, LIS/LCS patterns

| Day | Problem | LC # | Sub-pattern | Time goal |
|---|---|---|---|---|
| Mon | Coin Change | 322 | Unbounded Knapsack | 30 min |
| Tue | Partition Equal Subset Sum | 416 | 0/1 Knapsack | 40 min |
| Wed | Word Break | 139 | DP + Set | 35 min |
| Thu | Longest Increasing Subsequence | 300 | LIS | 40 min |
| Fri | Edit Distance | 72 | LCS variant | 45 min |
| Weekend | Unique Paths + Minimum Path Sum | 62, 64 | Matrix DP | 60 min |

**Expected outcome:** Recognize Knapsack framing ("include or exclude"), know when to iterate backwards for 0/1 vs forward for unbounded.

---

## Week 9 — Graphs

**Pattern focus:** DFS/BFS on graphs, connected components, topological sort

| Day | Problem | LC # | Algorithm | Time goal |
|---|---|---|---|---|
| Mon | Number of Islands | 200 | DFS/BFS | 20 min |
| Tue | Clone Graph | 133 | BFS + Map | 30 min |
| Wed | Course Schedule | 207 | Topological Sort | 35 min |
| Thu | Course Schedule II | 210 | Topological Sort | 30 min |
| Fri | Pacific Atlantic Water Flow | 417 | Multi-source BFS | 45 min |
| Weekend | Number of Connected Components + Accounts Merge | 323, 721 | Union Find | 60 min |

**Expected outcome:** Implement BFS/DFS on adjacency list from memory. Explain Kahn's algorithm verbally.

---

## Week 10 — Heaps + Monotonic Stack

**Pattern focus:** Priority queues for top-K problems, monotonic stack

| Day | Problem | LC # | Pattern | Time goal |
|---|---|---|---|---|
| Mon | Kth Largest Element | 215 | Min-Heap | 25 min |
| Tue | Top K Frequent Elements | 347 | Min-Heap by freq | 30 min |
| Wed | Find Median from Data Stream | 295 | Two Heaps | 50 min |
| Thu | Daily Temperatures | 739 | Monotonic Stack | 25 min |
| Fri | Largest Rectangle in Histogram | 84 | Monotonic Stack | 50 min |
| Weekend | Sliding Window Maximum | 239 | Monotonic Deque | 60 min |

**Expected outcome:** Know when to use min-heap vs max-heap for Kth problems. Implement monotonic stack without reference.

---

## Week 11 — Mixed Practice + Trie + Union Find

**Pattern focus:** Consolidation, less-common but tested patterns

| Day | Problem | LC # | Pattern | Time goal |
|---|---|---|---|---|
| Mon | Implement Trie | 208 | Trie | 30 min |
| Tue | Design Add and Search Words | 211 | Trie + DFS | 40 min |
| Wed | Word Search II | 212 | Trie + Backtracking | 60 min |
| Thu | Graph Valid Tree | 261 | Union Find | 30 min |
| Fri | Redundant Connection | 684 | Union Find | 30 min |
| Weekend | Pick 3 random Medium problems from any pattern | — | Mixed | 60 min |

---

## Week 12 — Hard Problems + Weak Pattern Reinforcement

**Goal:** Build confidence on Hard problems. Identify remaining weak spots.

| Day | Activity |
|---|---|
| Mon | Self-assessment: solve 1 problem per pattern (14 total this week, 2/day) |
| Tue | Hard problem: Binary Tree Maximum Path Sum (if not solved cleanly yet) |
| Wed | Hard problem: Merge K Sorted Lists (from memory) |
| Thu | Hard problem: Minimum Window Substring |
| Fri | Hard problem: Trapping Rain Water — O(1) space solution |
| Weekend | 2-hour timed session: 4 problems (1 easy, 2 medium, 1 hard) |

> [!TIP]
> The 2-hour timed session on the weekend is your first real interview simulation. Set a timer. No hints, no looking. This reveals your actual level vs perceived level.

---

## Week 13 — Mock Interview Mode

**Goal:** Convert knowledge to live performance. This is the most important week.

| Day | Activity | Partner / Tool |
|---|---|---|
| Mon | Mock interview: 2 problems in 45 min | Pramp / LeetCode mock |
| Tue | Review interview performance — identify hesitation points | Self-review |
| Wed | Mock interview: 2 problems, focus on verbal explanation | Pramp |
| Thu | Blind 75 quick-run: solve your 25 prioritized problems titles-only, verify you know the approach | Paper / whiteboard |
| Fri | Rest — light review of patterns cheatsheet only | — |
| Weekend | Full mock interview: 3 problems in 90 min | Friend / Pramp / interviewing.io |

**During mock interviews, practice saying out loud:**
1. "I recognize this is a [pattern] problem because [trigger]"
2. "My initial approach is O(n²) — let me think if we can do better"
3. "The edge cases I need to handle are..."
4. "The time complexity of this solution is O(n log n) and space is O(n)"

---

## Weekly Time Commitment Summary

| Week | Weekday total (5×30min) | Weekend (1×60min) | Total/week |
|---|---|---|---|
| 1–4 | 150 min | 60 min | ~3.5 hrs |
| 5–8 | 150 min | 60 min | ~3.5 hrs |
| 9–12 | 150 min | 60 min | ~3.5 hrs |
| 13 | 150 min | 90 min | ~4 hrs |
| **Total 90 days** | — | — | **~46 hours** |

> [!WARNING]
> 46 hours of deliberate practice is enough to reach 7.5–8.5/10. 200 hours of unfocused grinding without pattern understanding is not. The schedule is the difference.

---

## Progress Tracking Template

Use this weekly self-assessment. Rate yourself 1–5 per pattern:

| Pattern | Week 4 | Week 8 | Week 12 | Week 13 |
|---|---|---|---|---|
| Sliding Window | | | | |
| Two Pointers | | | | |
| Binary Search | | | | |
| Tree DFS/BFS | | | | |
| Dynamic Programming | | | | |
| Graphs | | | | |
| Heap | | | | |
| Backtracking | | | | |
| Monotonic Stack | | | | |
| Union Find / Trie | | | | |

**Scoring:**
- 1 = Can't recognize the pattern
- 2 = Can recognize, can't implement cleanly
- 3 = Can implement with minor bugs
- 4 = Clean implementation, might need 5–10 min for medium
- 5 = Can code medium in under 15 min, can explain variations

**Target by Week 13:** No pattern below 3. Core patterns (Sliding Window, Two Pointers, Binary Search, Trees, DP) at 4+.

---

## DSA Is a Tool — Keeping Perspective

> [!NOTE]
> **The 80/20 rule for your specific target:**
>
> You need to pass the DSA gate. The companies you're targeting (25–30 LPA product companies) have a 45–60 minute DSA round. In that time, you'll get 1–2 problems, almost always Medium difficulty. The bar is:
>
> 1. Recognize the pattern within 3–5 minutes
> 2. Code a working solution within 20–25 minutes
> 3. Handle edge cases and optimize if time allows
> 4. Discuss complexity clearly
>
> That's a 7.5/10 performance. It passes. Then you win the system design and backend rounds where you're genuinely strong. That's the game plan.

---

## Revision Cheatsheet — 90-Day Snapshot

```
Phase 1 (Week 1-4):  Sliding Window, Two Pointers, Binary Search, Intervals, Fast&Slow
Phase 2 (Week 5-8):  Linked Lists (LRU!), Trees (BFS/DFS), DP (Linear + Knapsack)
Phase 3 (Week 9-12): Graphs (BFS/DFS/Topo), Heap (Kth/Median), Monotonic Stack, Trie, UF
Phase 4 (Week 13):   Mock interviews — performance under pressure

Must-memorize templates:
- Variable sliding window (expand right, shrink left)
- Binary search: lo + (hi-lo)/2, never lo+hi/2
- Tree BFS: queue + level size snapshot
- Backtracking: choose → explore → unchoose, DEEP COPY on add
- Union Find: path compression + union by rank
- Topological Sort: Kahn's BFS with in-degree array
```

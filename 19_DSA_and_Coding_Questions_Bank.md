# 19. DSA & Coding Interview Questions Bank

> **Target Roles:** SWE I / II → Senior Software Engineer → Staff Engineer / FAANG & Big Tech  
> **Primary Language:** TypeScript (with concise Python comparison snippets for tricky idioms like `heapq`, `bisect`, and DP)  
> **Coverage:** 12 core algorithmic patterns, **54 canonical interview problems** with full runnable code, intuition, complexity, edge cases, and follow-ups.

---

## Table of Contents

1. [Pattern Selection Decision Tree](#pattern-selection-decision-tree)
2. [Big-O & Input-Size Constraint Cheat Sheet](#big-o--input-size-constraint-cheat-sheet)
3. [Pattern 1: Arrays, Two Pointers & Prefix Sum](#pattern-1-arrays-two-pointers--prefix-sum)
4. [Pattern 2: Sliding Window](#pattern-2-sliding-window)
5. [Pattern 3: Hashing & Intervals](#pattern-3-hashing--intervals)
6. [Pattern 4: Binary Search (Index & Answer Space)](#pattern-4-binary-search-index--answer-space)
7. [Pattern 5: Stack, Queue & Monotonic Stack](#pattern-5-stack-queue--monotonic-stack)
8. [Pattern 6: Linked Lists](#pattern-6-linked-lists)
9. [Pattern 7: Trees, BST & Trie](#pattern-7-trees-bst--trie)
10. [Pattern 8: Heaps / Priority Queue & Top-K](#pattern-8-heaps--priority-queue--top-k)
11. [Pattern 9: Graphs (BFS, DFS, Topo Sort, Union-Find, Shortest Path)](#pattern-9-graphs-bfs-dfs-topo-sort-union-find-shortest-path)
12. [Pattern 10: Backtracking](#pattern-10-backtracking)
13. [Pattern 11: Dynamic Programming (1D, 2D, Knapsack, Strings, Intervals)](#pattern-11-dynamic-programming-1d-2d-knapsack-strings-intervals)
14. [Pattern 12: Greedy & Bit Manipulation](#pattern-12-greedy--bit-manipulation)
15. [Coding Interview Framework & Edge Cases Checklist](#coding-interview-framework--edge-cases-checklist)

---

## Pattern Selection Decision Tree

```mermaid
flowchart TD
    A["Analyze Input & Goal"] --> B{"Sorted array or\nmonotonic predicate?"}
    B -->|Yes| C{"Find pair/triplet\nor target?"}
    C -->|Yes| D["Two Pointers / Binary Search"]
    C -->|Min/Max valid value| E["Binary Search on Answer"]
    B -->|No| F{"Contiguous subarray\nor substring?"}
    F -->|Yes| G{"All positive / shrinkable?"}
    G -->|Yes| H["Sliding Window"]
    G -->|Negatives / exact sum K| I["Prefix Sum + HashMap"]
    F -->|No| J{"Next greater/smaller\nor nested matching?"}
    J -->|Yes| K["Stack / Monotonic Stack"]
    J -->|No| L{"Top-K, streaming median,\nor repeated min/max?"}
    L -->|Yes| M["Heap / Priority Queue"]
    L -->|No| N{"Tree / Graph / Grid?"}
    N -->|Shortest unweighted| O["BFS / Multi-source BFS"]
    N -->|Weighted non-negative| P["Dijkstra"]
    N -->|Dependencies / cycle| Q["Topological Sort / DFS"]
    N -->|Dynamic connectivity| R["Union-Find (DSU)"]
    N -->|No| S{"All subsets, perms,\nor constraint search?"}
    S -->|Yes| T["Backtracking"]
    S -->|Optimal / count ways\nwith overlapping subproblems| U["Dynamic Programming"]
    S -->|Local choice = global opt| V["Greedy"]
```

---

## Big-O & Input-Size Constraint Cheat Sheet

| Input Size `n` | Max Safe Time Complexity | Typical Algorithms / Patterns |
| :--- | :--- | :--- |
| $n \le 10$ | $O(n!)$ | Permutations, TSP brute force, N-Queens (with pruning) |
| $n \le 20$ | $O(2^n)$ or $O(n \cdot 2^n)$ | Subsets, backtracking, bitmask DP |
| $n \le 100$ | $O(n^3)$ | Floyd-Warshall, interval DP, matrix chain multiplication |
| $n \le 10^3$–$5 \times 10^3$ | $O(n^2)$ | 2D DP (LCS, Edit Distance), nested loops |
| $n \le 10^5$–$2 \times 10^5$ | $O(n \log n)$ | Sorting, Binary Search, Heaps, Merge Sort, LIS (`n log n`) |
| $n \le 10^6$ | $O(n)$ | Two Pointers, Sliding Window, Prefix Sum, Hashing, Monotonic Stack |
| $n \ge 10^8$ | $O(\log n)$ or $O(1)$ | Binary Search, Math formula, Bit Manipulation |

### Common Complexity Reference

| Operation / Structure | Time | Space |
| :--- | :--- | :--- |
| HashMap / HashSet lookup, insert, delete | $O(1)$ avg, $O(n)$ worst | $O(n)$ |
| Binary Heap push / pop / peek | $O(\log n)$ / $O(\log n)$ / $O(1)$ | $O(n)$ |
| Balanced BST search / insert / delete | $O(\log n)$ | $O(n)$ |
| Graph BFS / DFS | $O(V + E)$ | $O(V)$ |
| Dijkstra (Binary Heap) | $O((V + E) \log V)$ | $O(V + E)$ |
| Union-Find (Path Comp + Union by Rank) | $O(\alpha(n)) \approx O(1)$ amortized | $O(n)$ |
| Sorting (TimSort / MergeSort) | $O(n \log n)$ | $O(n)$ (or $O(\log n)$ QuickSort stack) |

---

## Pattern 1: Arrays, Two Pointers & Prefix Sum

### 1.1 Two Sum
- **Difficulty:** Easy | **Pattern:** Hash Map (Complement Lookup)
- **Problem Summary:** Given integer array `nums` and `target`, return indices of the two distinct elements summing to `target`.
- **Core Intuition:** Store each visited number's index in a hash map. For current `x`, check if `target - x` was already seen — turns $O(n^2)$ pair search into one $O(n)$ pass.

```typescript
function twoSum(nums: number[], target: number): number[] {
  const seen = new Map<number, number>();
  for (let i = 0; i < nums.length; i++) {
    const comp = target - nums[i];
    if (seen.has(comp)) return [seen.get(comp)!, i];
    seen.set(nums[i], i);
  }
  return [];
}
```
- **Complexity:** Time $O(n)$ | Space $O(n)$
- **Edge Cases:** Negative numbers, duplicate values (`[3,3], target=6`), no solution, integer overflow in typed languages.
- **Follow-Up:** What if the array is sorted? Use Two Pointers for $O(1)$ space. What if you must support duplicate pairs or streaming inputs?

### 1.2 3Sum
- **Difficulty:** Medium | **Pattern:** Sort + Two Pointers
- **Problem Summary:** Return all unique triplets `[a, b, c]` in `nums` such that `a + b + c === 0`.
- **Core Intuition:** Sort the array so duplicates sit adjacent and two pointers can converge from both ends. Fix `i` (skip duplicates), then run Two Sum II on `[i+1, n-1]`.

```typescript
function threeSum(nums: number[]): number[][] {
  nums.sort((a, b) => a - b);
  const res: number[][] = [];
  for (let i = 0; i < nums.length - 2; i++) {
    if (nums[i] > 0) break; // sorted: no triplet can sum to 0
    if (i > 0 && nums[i] === nums[i - 1]) continue;
    let l = i + 1, r = nums.length - 1;
    while (l < r) {
      const sum = nums[i] + nums[l] + nums[r];
      if (sum < 0) l++;
      else if (sum > 0) r--;
      else {
        res.push([nums[i], nums[l], nums[r]]);
        l++; r--;
        while (l < r && nums[l] === nums[l - 1]) l++;
        while (l < r && nums[r] === nums[r + 1]) r--;
      }
    }
  }
  return res;
}
```
- **Complexity:** Time $O(n^2)$ | Space $O(\log n)$–$O(n)$ depending on sort implementation (excluding output)
- **Edge Cases:** All zeros `[0,0,0,0]`, fewer than 3 elements, no valid triplets, duplicates across `i`, `l`, and `r`.
- **Follow-Up:** Generalize to `kSum` using recursion with Two Pointers base case (`k = 2`), yielding $O(n^{k-1})$.

### 1.3 Container With Most Water
- **Difficulty:** Medium | **Pattern:** Opposite-Direction Two Pointers (Greedy)
- **Problem Summary:** Given vertical line heights `height[i]`, find two lines forming the container with maximum water area `min(h[l], h[r]) * (r - l)`.
- **Core Intuition:** Area is bottlenecked by the shorter wall. Moving the taller wall can only shrink width without raising the height bound — so always advance the shorter pointer.

```typescript
function maxArea(height: number[]): number {
  let l = 0, r = height.length - 1, best = 0;
  while (l < r) {
    const area = Math.min(height[l], height[r]) * (r - l);
    if (area > best) best = area;
    if (height[l] < height[r]) l++;
    else r--;
  }
  return best;
}
```
- **Complexity:** Time $O(n)$ | Space $O(1)$
- **Edge Cases:** Equal heights (either pointer can move), heights containing `0`, strictly increasing/decreasing arrays.
- **Follow-Up:** What if walls have non-negligible thickness, or you need the top-K containers?

### 1.4 Trapping Rain Water
- **Difficulty:** Hard | **Pattern:** Two Pointers (Prefix/Suffix Max Optimization)
- **Problem Summary:** Given elevation map `height`, compute total rainwater trapped after raining.
- **Core Intuition:** Water above index `i` is `min(maxLeft[i], maxRight[i]) - height[i]`. With two pointers maintaining `leftMax` and `rightMax`, whenever `leftMax <= rightMax`, the left side's bottleneck is guaranteed to be `leftMax`.

```typescript
function trap(height: number[]): number {
  let l = 0, r = height.length - 1;
  let leftMax = 0, rightMax = 0, water = 0;
  while (l < r) {
    if (height[l] <= height[r]) {
      leftMax = Math.max(leftMax, height[l]);
      water += leftMax - height[l];
      l++;
    } else {
      rightMax = Math.max(rightMax, height[r]);
      water += rightMax - height[r];
      r--;
    }
  }
  return water;
}
```
- **Complexity:** Time $O(n)$ | Space $O(1)$
- **Edge Cases:** Empty array or length `< 3` traps `0`, flat terrain, monotonic slopes, single deep valley.
- **Follow-Up:** Solve in 2D (`Trapping Rain Water II`) using a MinHeap starting from the matrix boundary.

### 1.5 Subarray Sum Equals K
- **Difficulty:** Medium | **Pattern:** Prefix Sum + Hash Map
- **Problem Summary:** Count contiguous subarrays whose elements sum to `k` (array may contain negatives and zeros).
- **Core Intuition:** If `prefix[j] - prefix[i] === k`, then subarray `(i, j]` sums to `k`. Track frequencies of seen prefix sums; seed with `{0: 1}` to count subarrays starting at index `0`.

```typescript
function subarraySum(nums: number[], k: number): number {
  const freq = new Map<number, number>([[0, 1]]);
  let prefix = 0, count = 0;
  for (const num of nums) {
    prefix += num;
    count += freq.get(prefix - k) ?? 0;
    freq.set(prefix, (freq.get(prefix) ?? 0) + 1);
  }
  return count;
}
```
- **Complexity:** Time $O(n)$ | Space $O(n)$
- **Edge Cases:** Negative numbers (breaks Sliding Window!), `k === 0`, multiple zeros producing overlapping subarrays.
- **Follow-Up:** Check if a subarray sum is a multiple of `k` (`Continuous Subarray Sum`) by storing `prefix % k` and earliest index.

---

## Pattern 2: Sliding Window

### 2.1 Longest Substring Without Repeating Characters
- **Difficulty:** Medium | **Pattern:** Variable Sliding Window
- **Problem Summary:** Find the length of the longest substring without duplicate characters.
- **Core Intuition:** Expand `r` across the string; track each character's last seen index. When a repeat falls inside `[l, r]`, jump `l` directly to `lastSeen + 1`.

```typescript
function lengthOfLongestSubstring(s: string): number {
  const last = new Map<string, number>();
  let l = 0, best = 0;
  for (let r = 0; r < s.length; r++) {
    const ch = s[r];
    if (last.has(ch) && last.get(ch)! >= l) {
      l = last.get(ch)! + 1;
    }
    last.set(ch, r);
    best = Math.max(best, r - l + 1);
  }
  return best;
}
```
- **Complexity:** Time $O(n)$ | Space $O(\min(n, \Sigma))$ where $\Sigma$ is charset size
- **Edge Cases:** Empty string, all identical chars `"aaaa"`, repeat before current `l` (must NOT move `l` backward!), Unicode/spaces.
- **Follow-Up:** Extend to at most `k` distinct characters (`Longest Substring with At Most K Distinct Characters`).

### 2.2 Minimum Window Substring
- **Difficulty:** Hard | **Pattern:** Variable Sliding Window (Frequency Deficit)
- **Problem Summary:** Find the shortest substring of `s` containing every character of `t` (with multiplicities).
- **Core Intuition:** Maintain `need` counts and `formed` (how many unique characters satisfy their required frequency). Expand `r` until `formed === required`, then shrink `l` greedily to minimize window length.

```typescript
function minWindow(s: string, t: string): string {
  if (!t.length || s.length < t.length) return "";
  const need = new Map<string, number>();
  for (const ch of t) need.set(ch, (need.get(ch) ?? 0) + 1);

  const window = new Map<string, number>();
  const required = need.size;
  let formed = 0, l = 0, bestLen = Infinity, bestStart = 0;

  for (let r = 0; r < s.length; r++) {
    const ch = s[r];
    window.set(ch, (window.get(ch) ?? 0) + 1);
    if (need.has(ch) && window.get(ch) === need.get(ch)) formed++;

    while (formed === required) {
      if (r - l + 1 < bestLen) {
        bestLen = r - l + 1;
        bestStart = l;
      }
      const leftCh = s[l++];
      window.set(leftCh, window.get(leftCh)! - 1);
      if (need.has(leftCh) && window.get(leftCh)! < need.get(leftCh)!) formed--;
    }
  }
  return bestLen === Infinity ? "" : s.slice(bestStart, bestStart + bestLen);
}
```
- **Complexity:** Time $O(|s| + |t|)$ | Space $O(\Sigma)$
- **Edge Cases:** Duplicate chars in `t`, `t` longer than `s`, no valid window, `s === t`.
- **Follow-Up:** Filter `s` to only indices where `s[i]` is in `t` when `s` is sparse relative to `t`.

### 2.3 Sliding Window Maximum
- **Difficulty:** Hard | **Pattern:** Sliding Window + Monotonic Decreasing Deque
- **Problem Summary:** Given `nums` and window size `k`, return the maximum in every contiguous window of length `k`.
- **Core Intuition:** Store **indices** in a decreasing deque of values. Pop from the back while `nums[back] <= nums[i]` (smaller older elements can never win). Pop from the front when out of window (`front <= i - k`). Front is always the max.

```typescript
function maxSlidingWindow(nums: number[], k: number): number[] {
  const dq: number[] = []; // indices; use head pointer for O(1) pop-front
  let head = 0;
  const res: number[] = [];

  for (let i = 0; i < nums.length; i++) {
    while (dq.length > head && nums[dq[dq.length - 1]] <= nums[i]) dq.pop();
    dq.push(i);
    if (dq[head] <= i - k) head++;
    if (i >= k - 1) res.push(nums[dq[head]]);
  }
  return res;
}
```
- **Complexity:** Time $O(n)$ (each index pushed/popped at most once) | Space $O(k)$ (or $O(n)$ with unshifted `head` pointer; compact with ring buffer for strict $O(k)$)
- **Edge Cases:** `k === 1`, `k === nums.length`, all duplicates, strictly decreasing array.
- **Follow-Up:** Return both min and max per window (two deques), or find longest subarray with `max - min <= limit`.

```python
from collections import deque

def max_sliding_window(nums: list[int], k: int) -> list[int]:
    dq, res = deque(), []
    for i, x in enumerate(nums):
        while dq and nums[dq[-1]] <= x:
            dq.pop()
        dq.append(i)
        if dq[0] <= i - k:
            dq.popleft()
        if i >= k - 1:
            res.append(nums[dq[0]])
    return res
```

### 2.4 Longest Repeating Character Replacement
- **Difficulty:** Medium | **Pattern:** Fixed-to-Expanding Sliding Window
- **Problem Summary:** Given uppercase string `s` and integer `k`, return the longest substring that can be made all the same letter with at most `k` replacements.
- **Core Intuition:** A window is valid iff `windowLen - maxFreq <= k`. We never need to decrement `maxFreq` when shrinking, because only a *strictly higher* `maxFreq` can produce a longer valid window later.

```typescript
function characterReplacement(s: string, k: number): number {
  const counts = new Array<number>(26).fill(0);
  let l = 0, maxFreq = 0, best = 0;
  for (let r = 0; r < s.length; r++) {
    const idx = s.charCodeAt(r) - 65;
    counts[idx]++;
    maxFreq = Math.max(maxFreq, counts[idx]);
    while (r - l + 1 - maxFreq > k) {
      counts[s.charCodeAt(l) - 65]--;
      l++;
    }
    best = Math.max(best, r - l + 1);
  }
  return best;
}
```
- **Complexity:** Time $O(n)$ | Space $O(1)$ (26-element array)
- **Edge Cases:** `k === 0`, `k >= s.length`, single character string.
- **Follow-Up:** Support arbitrary Unicode characters with a `Map<string, number>`.

---

## Pattern 3: Hashing & Intervals

### 3.1 Group Anagrams
- **Difficulty:** Medium | **Pattern:** Hashing (Canonical Frequency Key)
- **Problem Summary:** Group an array of strings so that all anagrams share a bucket.
- **Core Intuition:** Avoid $O(k \log k)$ sorting per string by building a 26-letter frequency signature key (e.g., `"1#0#2..."`) in $O(k)$.

```typescript
function groupAnagrams(strs: string[]): string[][] {
  const groups = new Map<string, string[]>();
  for (const s of strs) {
    const count = new Array<number>(26).fill(0);
    for (let i = 0; i < s.length; i++) count[s.charCodeAt(i) - 97]++;
    const key = count.join("#");
    if (!groups.has(key)) groups.set(key, []);
    groups.get(key)!.push(s);
  }
  return Array.from(groups.values());
}
```
- **Complexity:** Time $O(n \cdot k)$ where $k$ is average string length | Space $O(n \cdot k)$
- **Edge Cases:** Empty strings `["", ""]`, single-character strings, delimiter `"#"` prevents collisions like `[1, 11]` vs `[11, 1]`.
- **Follow-Up:** What if strings contain full Unicode? Sort each string or use prime/hash-map keys.

### 3.2 Longest Consecutive Sequence
- **Difficulty:** Medium | **Pattern:** Hash Set (Sequence Start Detection)
- **Problem Summary:** Find the length of the longest consecutive integer sequence in an unsorted array in $O(n)$ time.
- **Core Intuition:** Put all numbers into a `Set`. Only begin counting upward from `x` if `x - 1` is **not** in the set — guarantees every element is visited at most twice.

```typescript
function longestConsecutive(nums: number[]): number {
  const set = new Set(nums);
  let best = 0;
  for (const x of set) {
    if (set.has(x - 1)) continue; // not the start of a sequence
    let cur = x, len = 1;
    while (set.has(cur + 1)) {
      cur++;
      len++;
    }
    if (len > best) best = len;
  }
  return best;
}
```
- **Complexity:** Time $O(n)$ | Space $O(n)$
- **Edge Cases:** Empty array, duplicates (`[1, 2, 0, 1]`), negative integers, single element.
- **Follow-Up:** Iterate over `set` (not `nums`) to avoid re-processing duplicate starts!

### 3.3 Merge Intervals
- **Difficulty:** Medium | **Pattern:** Sort by Start + Linear Sweep
- **Problem Summary:** Merge all overlapping intervals `[start, end]` and return the disjoint result.
- **Core Intuition:** Sorting by `start` ensures any interval overlapping the current merged range must appear immediately next.

```typescript
function merge(intervals: number[][]): number[][] {
  if (intervals.length <= 1) return intervals;
  intervals.sort((a, b) => a[0] - b[0]);
  const res: number[][] = [intervals[0]];
  for (let i = 1; i < intervals.length; i++) {
    const prev = res[res.length - 1];
    const [start, end] = intervals[i];
    if (start <= prev[1]) prev[1] = Math.max(prev[1], end);
    else res.push([start, end]);
  }
  return res;
}
```
- **Complexity:** Time $O(n \log n)$ | Space $O(n)$
- **Edge Cases:** Touching intervals (`[1,4]` and `[4,5]` merge), fully nested intervals (`[1,10]` and `[2,5]`), unsorted input.
- **Follow-Up:** Support online insertion into already merged sorted intervals (`Insert Interval`) in $O(n)$.

### 3.4 Meeting Rooms II
- **Difficulty:** Medium | **Pattern:** Intervals / Sweep Line (Two Sorted Arrays)
- **Problem Summary:** Return the minimum number of conference rooms required to host all meetings `[start, end]`.
- **Core Intuition:** Sort all start times and end times separately. Walk both arrays with two pointers: each start needs a room unless a previous meeting ended at or before that start (`starts[s] >= ends[e]`).

```typescript
function minMeetingRooms(intervals: number[][]): number {
  const starts = intervals.map((i) => i[0]).sort((a, b) => a - b);
  const ends = intervals.map((i) => i[1]).sort((a, b) => a - b);
  let s = 0, e = 0, rooms = 0, maxRooms = 0;
  while (s < starts.length) {
    if (starts[s] < ends[e]) {
      rooms++;
      s++;
      if (rooms > maxRooms) maxRooms = rooms;
    } else {
      rooms--;
      e++;
    }
  }
  return maxRooms;
}
```
- **Complexity:** Time $O(n \log n)$ | Space $O(n)$
- **Edge Cases:** Back-to-back meetings (`[0,10], [10,20]` need only 1 room), empty input, identical start/end times.
- **Follow-Up:** Also solvable with a MinHeap of active end times — useful when you need to assign *specific* room IDs (`Meeting Rooms III`).

---

## Pattern 4: Binary Search (Index & Answer Space)

### 4.1 Search in Rotated Sorted Array
- **Difficulty:** Medium | **Pattern:** Modified Binary Search
- **Problem Summary:** Search for `target` in a distinct sorted array rotated at an unknown pivot in $O(\log n)$.
- **Core Intuition:** At every midpoint `mid`, **at least one half** (`[l..mid]` or `[mid..r]`) is guaranteed to be strictly sorted. Check whether `target` falls inside that sorted half to discard the other half cleanly.

```typescript
function searchRotated(nums: number[], target: number): number {
  let l = 0, r = nums.length - 1;
  while (l <= r) {
    const mid = l + ((r - l) >> 1);
    if (nums[mid] === target) return mid;
    if (nums[l] <= nums[mid]) {
      // Left half is sorted
      if (nums[l] <= target && target < nums[mid]) r = mid - 1;
      else l = mid + 1;
    } else {
      // Right half is sorted
      if (nums[mid] < target && target <= nums[r]) l = mid + 1;
      else r = mid - 1;
    }
  }
  return -1;
}
```
- **Complexity:** Time $O(\log n)$ | Space $O(1)$
- **Edge Cases:** Two-element arrays (`l === mid`), unrotated array, target not present, single element.
- **Follow-Up:** With **duplicates** (`Search in Rotated Sorted Array II`), when `nums[l] === nums[mid] === nums[r]`, shrink `l++; r--;` (degrades worst case to $O(n)$).

### 4.2 Find First and Last Position of Element in Sorted Array
- **Difficulty:** Medium | **Pattern:** Binary Search (Lower & Upper Bound)
- **Problem Summary:** Given sorted `nums` and `target`, return `[firstIndex, lastIndex]` or `[-1, -1]`.
- **Core Intuition:** Run two lower-bound searches: `lowerBound(target)` and `lowerBound(target + 1) - 1`. Avoiding ad-hoc mid adjustments eliminates off-by-one bugs.

```typescript
function searchRange(nums: number[], target: number): number[] {
  const lowerBound = (x: number): number => {
    let l = 0, r = nums.length;
    while (l < r) {
      const mid = l + ((r - l) >> 1);
      if (nums[mid] < x) l = mid + 1;
      else r = mid;
    }
    return l;
  };
  const left = lowerBound(target);
  if (left === nums.length || nums[left] !== target) return [-1, -1];
  return [left, lowerBound(target + 1) - 1];
}
```
- **Complexity:** Time $O(\log n)$ | Space $O(1)$
- **Edge Cases:** Empty array, target smaller than min / larger than max, all elements equal to target.
- **Follow-Up:** In Python, `bisect_left` and `bisect_right` express this in 3 lines:
```python
from bisect import bisect_left, bisect_right

def search_range(nums: list[int], target: int) -> list[int]:
    l = bisect_left(nums, target)
    if l == len(nums) or nums[l] != target:
        return [-1, -1]
    return [l, bisect_right(nums, target) - 1]
```

### 4.3 Koko Eating Bananas
- **Difficulty:** Medium | **Pattern:** Binary Search on Answer Space
- **Problem Summary:** Given banana `piles` and `h` hours, find the minimum integer eating speed `k` (bananas/hour) to finish all piles within `h` hours.
- **Core Intuition:** Feasibility `canFinish(k)` is **monotonic**: if speed `k` works, every speed `> k` also works. Binary search `k` over `[1, max(piles)]`.

```typescript
function minEatingSpeed(piles: number[], h: number): number {
  let l = 1, r = Math.max(...piles);
  while (l < r) {
    const mid = l + ((r - l) >> 1);
    let hours = 0;
    for (const p of piles) hours += Math.ceil(p / mid);
    if (hours <= h) r = mid;
    else l = mid + 1;
  }
  return l;
}
```
- **Complexity:** Time $O(n \log(\max(piles)))$ | Space $O(1)$
- **Edge Cases:** `h === piles.length` (must return `max(piles)`), single huge pile, avoid `l + r` overflow in typed languages.
- **Follow-Up:** Same template solves `Capacity To Ship Packages Within D Days`, `Split Array Largest Sum`, and `Aggressive Cows`.

### 4.4 Median of Two Sorted Arrays
- **Difficulty:** Hard | **Pattern:** Binary Search on Partition
- **Problem Summary:** Find the median of two sorted arrays `A` and `B` of sizes `m` and `n` in $O(\log(\min(m, n)))$ time.
- **Core Intuition:** Partition the **smaller** array at index `i`, forcing the larger array's partition `j = half - i` so the combined left half has `floor((m + n + 1) / 2)` elements. Valid partition iff `maxLeftA <= minRightB && maxLeftB <= minRightA`.

```typescript
function findMedianSortedArrays(A: number[], B: number[]): number {
  if (A.length > B.length) return findMedianSortedArrays(B, A);
  const m = A.length, n = B.length;
  const half = (m + n + 1) >> 1;
  let l = 0, r = m;

  while (l <= r) {
    const i = (l + r) >> 1;
    const j = half - i;

    const maxLeftA = i === 0 ? -Infinity : A[i - 1];
    const minRightA = i === m ? Infinity : A[i];
    const maxLeftB = j === 0 ? -Infinity : B[j - 1];
    const minRightB = j === n ? Infinity : B[j];

    if (maxLeftA <= minRightB && maxLeftB <= minRightA) {
      if ((m + n) % 2 === 1) return Math.max(maxLeftA, maxLeftB);
      return (Math.max(maxLeftA, maxLeftB) + Math.min(minRightA, minRightB)) / 2;
    } else if (maxLeftA > minRightB) {
      r = i - 1;
    } else {
      l = i + 1;
    }
  }
  throw new Error("Input arrays are not sorted");
}
```
- **Complexity:** Time $O(\log(\min(m, n)))$ | Space $O(1)$
- **Edge Cases:** One empty array, all elements of `A` smaller than `B`, even vs. odd combined length, duplicates across both arrays.
- **Follow-Up:** Generalize to finding the `k`-th smallest element in two (or `m`) sorted arrays.

---

## Pattern 5: Stack, Queue & Monotonic Stack

### 5.1 Valid Parentheses
- **Difficulty:** Easy | **Pattern:** Stack (Nested Matching)
- **Problem Summary:** Determine if string `s` of `()[]{}` has properly opened and closed brackets in valid order.
- **Core Intuition:** Push expected closing brackets (or opening brackets) onto a stack; every closing bracket must match the stack top.

```typescript
function isValid(s: string): boolean {
  if (s.length % 2 === 1) return false;
  const match: Record<string, string> = { ")": "(", "]": "[", "}": "{" };
  const stack: string[] = [];
  for (const ch of s) {
    if (ch in match) {
      if (stack.pop() !== match[ch]) return false;
    } else {
      stack.push(ch);
    }
  }
  return stack.length === 0;
}
```
- **Complexity:** Time $O(n)$ | Space $O(n)$
- **Edge Cases:** Empty string (valid), odd length, unclosed leading openers `"((("`, mismatched closing `"(]"`.
- **Follow-Up:** Minimum insertions/removals to make valid (`Minimum Remove to Make Valid Parentheses`).

### 5.2 Daily Temperatures
- **Difficulty:** Medium | **Pattern:** Monotonic Decreasing Stack
- **Problem Summary:** For each day `i`, return how many days until a strictly warmer temperature (or `0` if none).
- **Core Intuition:** Maintain a stack of indices with unresolved temperatures in decreasing order. Whenever `temps[i] > temps[top]`, pop `top` and record `i - top`.

```typescript
function dailyTemperatures(temps: number[]): number[] {
  const res = new Array<number>(temps.length).fill(0);
  const stack: number[] = [];
  for (let i = 0; i < temps.length; i++) {
    while (stack.length && temps[i] > temps[stack[stack.length - 1]]) {
      const idx = stack.pop()!;
      res[idx] = i - idx;
    }
    stack.push(i);
  }
  return res;
}
```
- **Complexity:** Time $O(n)$ | Space $O(n)$
- **Edge Cases:** Strictly decreasing temperatures (all `0`s), equal temperatures (must be *strictly* warmer), single day.
- **Follow-Up:** Circular array variant (`Next Greater Element II`) — iterate `0` to `2n - 1` using `i % n`.

### 5.3 Largest Rectangle in Histogram
- **Difficulty:** Hard | **Pattern:** Monotonic Increasing Stack
- **Problem Summary:** Given bar heights of width 1, return the area of the largest axis-aligned rectangle.
- **Core Intuition:** For each bar, its max rectangle spans until the first shorter bar on the left and right. Maintain an increasing stack; appending a sentinel `0` flushes every remaining bar cleanly at the end.

```typescript
function largestRectangleArea(heights: number[]): number {
  const stack: number[] = [];
  let maxArea = 0;
  for (let i = 0; i <= heights.length; i++) {
    const h = i === heights.length ? 0 : heights[i];
    while (stack.length && heights[stack[stack.length - 1]] > h) {
      const barH = heights[stack.pop()!];
      const leftBound = stack.length ? stack[stack.length - 1] : -1;
      const width = i - leftBound - 1;
      maxArea = Math.max(maxArea, barH * width);
    }
    stack.push(i);
  }
  return maxArea;
}
```
- **Complexity:** Time $O(n)$ | Space $O(n)$
- **Edge Cases:** Single bar, all equal heights, strictly increasing (flushed by sentinel `0`), heights containing `0`.
- **Follow-Up:** Powers `Maximal Rectangle` in a binary 2D matrix by building row-wise histogram heights.

### 5.4 Min Stack
- **Difficulty:** Medium | **Pattern:** Auxiliary Stack State
- **Problem Summary:** Design a stack supporting `push`, `pop`, `top`, and `getMin` all in $O(1)$ time.
- **Core Intuition:** Store `{ val, min }` pairs (or maintain a parallel min stack) so every element knows the minimum of the stack at the moment it was pushed.

```typescript
class MinStack {
  private stack: { val: number; min: number }[] = [];

  push(val: number): void {
    const min = this.stack.length
      ? Math.min(val, this.stack[this.stack.length - 1].min)
      : val;
    this.stack.push({ val, min });
  }

  pop(): void {
    this.stack.pop();
  }

  top(): number {
    return this.stack[this.stack.length - 1].val;
  }

  getMin(): number {
    return this.stack[this.stack.length - 1].min;
  }
}
```
- **Complexity:** Time $O(1)$ all operations | Space $O(n)$
- **Edge Cases:** Duplicate minimum values, negative numbers, calling `pop` when minimum is duplicated.
- **Follow-Up:** Space-optimized version pushes to `minStack` only when `val <= currentMin` (pop when equal).

---

## Pattern 6: Linked Lists

```typescript
class ListNode {
  constructor(public val: number = 0, public next: ListNode | null = null) {}
}
```

### 6.1 Reverse Linked List (Iterative & Recursive)
- **Difficulty:** Easy | **Pattern:** In-Place Pointer Rewiring
- **Problem Summary:** Reverse a singly linked list and return the new head.
- **Core Intuition:** Save `next`, point `cur.next` backward to `prev`, then advance both pointers. Prefer iterative in production to avoid $O(n)$ stack overflow.

```typescript
function reverseListIter(head: ListNode | null): ListNode | null {
  let prev: ListNode | null = null, cur = head;
  while (cur) {
    const next = cur.next;
    cur.next = prev;
    prev = cur;
    cur = next;
  }
  return prev;
}

function reverseListRec(head: ListNode | null): ListNode | null {
  if (!head || !head.next) return head;
  const newHead = reverseListRec(head.next);
  head.next.next = head;
  head.next = null;
  return newHead;
}
```
- **Complexity:** Iterative: Time $O(n)$, Space $O(1)$ | Recursive: Time $O(n)$, Space $O(n)$ call stack
- **Edge Cases:** Empty list (`null`), single node, forgetting `head.next = null` in recursive version (creates a 2-node cycle!).
- **Follow-Up:** Reverse sub-list `[left, right]` (`Reverse Linked List II`) or every `k` nodes (`Reverse Nodes in k-Group`).

### 6.2 Detect & Find Cycle Start (Floyd's Tortoise and Hare)
- **Difficulty:** Medium | **Pattern:** Fast & Slow Pointers
- **Problem Summary:** Given a linked list, detect if a cycle exists and return the node where the cycle begins (or `null`).
- **Core Intuition:** If `slow` (1 step) and `fast` (2 steps) meet inside a cycle, resetting one pointer to `head` and advancing both by 1 step guarantees they collide at the exact cycle entry (distance math: $a \equiv c \pmod{L}$).

```typescript
function detectCycle(head: ListNode | null): ListNode | null {
  let slow = head, fast = head;
  while (fast && fast.next) {
    slow = slow!.next;
    fast = fast.next.next;
    if (slow === fast) {
      let entry = head;
      while (entry !== slow) {
        entry = entry!.next;
        slow = slow!.next;
      }
      return entry;
    }
  }
  return null;
}
```
- **Complexity:** Time $O(n)$ | Space $O(1)$
- **Edge Cases:** Empty list, single node pointing to itself, cycle starts at `head`, no cycle.
- **Follow-Up:** Same Floyd's algorithm solves `Find the Duplicate Number` in an array without modifying it or extra space.

### 6.3 Merge K Sorted Lists
- **Difficulty:** Hard | **Pattern:** Divide & Conquer (or MinHeap)
- **Problem Summary:** Merge `k` sorted linked lists into one sorted linked list.
- **Core Intuition:** Pairwise merge halves the number of lists each round (just like Merge Sort), avoiding the $O(k \cdot N)$ bottleneck of merging sequentially one by one.

```typescript
function mergeTwo(a: ListNode | null, b: ListNode | null): ListNode | null {
  const dummy = new ListNode();
  let tail = dummy;
  while (a && b) {
    if (a.val <= b.val) { tail.next = a; a = a.next; }
    else { tail.next = b; b = b.next; }
    tail = tail.next;
  }
  tail.next = a ?? b;
  return dummy.next;
}

function mergeKLists(lists: Array<ListNode | null>): ListNode | null {
  if (!lists.length) return null;
  let interval = 1;
  while (interval < lists.length) {
    for (let i = 0; i + interval < lists.length; i += interval * 2) {
      lists[i] = mergeTwo(lists[i], lists[i + interval]);
    }
    interval *= 2;
  }
  return lists[0];
}
```
- **Complexity:** Time $O(N \log k)$ where $N$ is total nodes | Space $O(1)$ auxiliary (iterative D&C)
- **Edge Cases:** Empty outer array, lists containing `null`, `k === 1`, duplicate node values.
- **Follow-Up:** With a streaming MinHeap of size `k`, you can yield merged nodes lazily in $O(\log k)$ per node.

### 6.4 LRU Cache (O(1) Doubly Linked List + HashMap)
- **Difficulty:** Medium / High-Frequency System Coding | **Pattern:** Hash Map + Doubly Linked List
- **Problem Summary:** Implement an LRU cache with `get(key)` and `put(key, value)` both in strict $O(1)$ time.
- **Core Intuition:** A `Map` gives $O(1)$ node lookup; a doubly linked list with sentinel `head` (MRU) and `tail` (LRU) gives $O(1)$ unlink and insert-at-front without null checks.

```typescript
class DNode {
  prev: DNode | null = null;
  next: DNode | null = null;
  constructor(public key: number = 0, public val: number = 0) {}
}

class LRUCache {
  private map = new Map<number, DNode>();
  private head = new DNode(); // MRU sentinel
  private tail = new DNode(); // LRU sentinel

  constructor(private capacity: number) {
    this.head.next = this.tail;
    this.tail.prev = this.head;
  }

  private remove(node: DNode): void {
    node.prev!.next = node.next;
    node.next!.prev = node.prev;
  }

  private insertFront(node: DNode): void {
    node.next = this.head.next;
    node.prev = this.head;
    this.head.next!.prev = node;
    this.head.next = node;
  }

  get(key: number): number {
    const node = this.map.get(key);
    if (!node) return -1;
    this.remove(node);
    this.insertFront(node);
    return node.val;
  }

  put(key: number, value: number): void {
    if (this.map.has(key)) {
      const node = this.map.get(key)!;
      node.val = value;
      this.remove(node);
      this.insertFront(node);
      return;
    }
    if (this.map.size >= this.capacity) {
      const lru = this.tail.prev!;
      this.remove(lru);
      this.map.delete(lru.key);
    }
    const node = new DNode(key, value);
    this.map.set(key, node);
    this.insertFront(node);
  }
}
```
- **Complexity:** Time $O(1)$ `get` & `put` | Space $O(\text{capacity})$
- **Edge Cases:** Updating existing key must NOT trigger eviction; `capacity === 1`; storing `key` on `DNode` is required to delete from `map` on eviction.
- **Follow-Up:** Implement **LFU Cache** (frequency buckets of DLLs) or thread-safe sharded LRU for concurrent workloads.

---

## Pattern 7: Trees, BST & Trie

```typescript
class TreeNode {
  constructor(
    public val: number = 0,
    public left: TreeNode | null = null,
    public right: TreeNode | null = null
  ) {}
}
```

### 7.1 Binary Tree Level Order Traversal
- **Difficulty:** Medium | **Pattern:** BFS (Queue Snapshot)
- **Problem Summary:** Return node values grouped level by level from top to bottom, left to right.
- **Core Intuition:** Snapshot `levelSize = queue.length` at the start of each iteration to process exactly one depth layer at a time.

```typescript
function levelOrder(root: TreeNode | null): number[][] {
  if (!root) return [];
  const res: number[][] = [];
  const q: TreeNode[] = [root];
  let head = 0;

  while (head < q.length) {
    const levelSize = q.length - head;
    const level: number[] = [];
    for (let i = 0; i < levelSize; i++) {
      const node = q[head++];
      level.push(node.val);
      if (node.left) q.push(node.left);
      if (node.right) q.push(node.right);
    }
    res.push(level);
  }
  return res;
}
```
- **Complexity:** Time $O(n)$ | Space $O(w)$ where $w$ is max width (up to $n/2$)
- **Edge Cases:** Empty tree, skewed tree (linked list shape), single node.
- **Follow-Up:** `Right Side View` (last element per level) or `Zigzag Level Order` (reverse odd levels).

### 7.2 Lowest Common Ancestor of a Binary Tree
- **Difficulty:** Medium | **Pattern:** Post-Order DFS
- **Problem Summary:** Find the deepest node that has both `p` and `q` as descendants (a node can be a descendant of itself).
- **Core Intuition:** Recurse left and right. If both subtrees return non-null, current `root` is the split point (LCA). Otherwise bubble up whichever non-null result was found.

```typescript
function lowestCommonAncestor(
  root: TreeNode | null, p: TreeNode, q: TreeNode
): TreeNode | null {
  if (!root || root === p || root === q) return root;
  const left = lowestCommonAncestor(root.left, p, q);
  const right = lowestCommonAncestor(root.right, p, q);
  if (left && right) return root;
  return left ?? right;
}
```
- **Complexity:** Time $O(n)$ | Space $O(h)$ recursion stack
- **Edge Cases:** `p` is an ancestor of `q`, skewed tree.
- **Follow-Up:** In a **BST**, walk down iteratively in $O(h)$ time and $O(1)$ space by comparing `root.val` to `p.val` and `q.val`. What if `p` or `q` might not exist in the tree? Track boolean `foundP`/`foundQ` flags.

### 7.3 Validate Binary Search Tree
- **Difficulty:** Medium | **Pattern:** Top-Down Range Bounds DFS
- **Problem Summary:** Verify that every node obeys strict BST ordering (`left < node < right` across the *entire* subtree, not just immediate children).
- **Core Intuition:** Pass valid `(min, max)` exclusive bounds downward. Left child narrows `max` to `node.val`; right child raises `min` to `node.val`.

```typescript
function isValidBST(
  root: TreeNode | null,
  min: number = -Infinity,
  max: number = Infinity
): boolean {
  if (!root) return true;
  if (root.val <= min || root.val >= max) return false;
  return isValidBST(root.left, min, root.val) && isValidBST(root.right, root.val, max);
}
```
- **Complexity:** Time $O(n)$ | Space $O(h)$
- **Edge Cases:** Duplicate values (invalid for strict BST), grandchild violating ancestor bound, node value equal to `Number.MIN_SAFE_INTEGER` (use `-Infinity`/`Infinity`).
- **Follow-Up:** Alternative: Inorder traversal must yield a strictly increasing sequence.

### 7.4 Serialize and Deserialize Binary Tree
- **Difficulty:** Hard | **Pattern:** Pre-Order DFS + Null Sentinels
- **Problem Summary:** Encode a binary tree to a string and reconstruct the exact same structure from that string.
- **Core Intuition:** Pre-order traversal with explicit `"#"` markers for `null` children uniquely determines a binary tree without needing an inorder sequence.

```typescript
function serialize(root: TreeNode | null): string {
  const out: string[] = [];
  const dfs = (node: TreeNode | null) => {
    if (!node) { out.push("#"); return; }
    out.push(String(node.val));
    dfs(node.left);
    dfs(node.right);
  };
  dfs(root);
  return out.join(",");
}

function deserialize(data: string): TreeNode | null {
  const tokens = data.split(",");
  let idx = 0;
  const build = (): TreeNode | null => {
    const tok = tokens[idx++];
    if (tok === "#") return null;
    const node = new TreeNode(Number(tok));
    node.left = build();
    node.right = build();
    return node;
  };
  return build();
}
```
- **Complexity:** Time $O(n)$ | Space $O(n)$
- **Edge Cases:** Empty tree (`"#"`), negative/multi-digit values, severely skewed tree.
- **Follow-Up:** Serialize an N-ary tree by recording each node's child count alongside its value.

### 7.5 Binary Tree Maximum Path Sum (and Diameter Pattern)
- **Difficulty:** Hard | **Pattern:** Post-Order DFS (Split vs. Extend)
- **Problem Summary:** Find the maximum sum of any non-empty path between any two nodes in a binary tree (node values may be negative).
- **Core Intuition:** At each node, compute two things: (1) **split path** through `node` (`leftGain + node.val + rightGain`) to update global `best`; (2) **extendable gain** returned upward (`node.val + max(leftGain, rightGain)`). Clamp negative child gains to `0`.

```typescript
function maxPathSum(root: TreeNode | null): number {
  let best = -Infinity;
  const gain = (node: TreeNode | null): number => {
    if (!node) return 0;
    const left = Math.max(0, gain(node.left));
    const right = Math.max(0, gain(node.right));
    best = Math.max(best, node.val + left + right);
    return node.val + Math.max(left, right);
  };
  gain(root);
  return best;
}
```
- **Complexity:** Time $O(n)$ | Space $O(h)$
- **Edge Cases:** All negative values (must initialize `best = -Infinity`, NOT `0`!), single node.
- **Follow-Up:** `Diameter of Binary Tree` uses the exact same template with edge count `left + right` instead of sums.

### 7.6 Implement Trie (Prefix Tree)
- **Difficulty:** Medium | **Pattern:** Trie
- **Problem Summary:** Support `insert(word)`, `search(word)`, and `startsWith(prefix)` in $O(L)$ where $L$ is word length.
- **Core Intuition:** Each node maps characters to child nodes and carries an `isEnd` boolean distinguishing complete words from prefixes.

```typescript
class TrieNode {
  children = new Map<string, TrieNode>();
  isEnd = false;
}

class Trie {
  private root = new TrieNode();

  insert(word: string): void {
    let cur = this.root;
    for (const ch of word) {
      if (!cur.children.has(ch)) cur.children.set(ch, new TrieNode());
      cur = cur.children.get(ch)!;
    }
    cur.isEnd = true;
  }

  private findNode(prefix: string): TrieNode | null {
    let cur = this.root;
    for (const ch of prefix) {
      const next = cur.children.get(ch);
      if (!next) return null;
      cur = next;
    }
    return cur;
  }

  search(word: string): boolean {
    return this.findNode(word)?.isEnd ?? false;
  }

  startsWith(prefix: string): boolean {
    return this.findNode(prefix) !== null;
  }
}
```
- **Complexity:** Time $O(L)$ per op | Space $O(\text{total chars stored})$
- **Edge Cases:** Prefix is itself a word vs. not (`"app"` vs `"apple"`), empty string, Unicode characters (`Map` handles them seamlessly).
- **Follow-Up:** Add wildcard `.` matching (`Word Dictionary`) or combine with DFS backtracking (`Word Search II`).

---

## Pattern 8: Heaps / Priority Queue & Top-K

> **JS/TS Interview Tip:** TypeScript has no built-in heap in the standard library. Memorize this clean, generic `Heap<T>` comparator template — flipping `(a, b) => a - b` to `(a, b) => b - a` turns a MinHeap into a MaxHeap.

### 8.1 Custom Binary MinHeap (Generic Priority Queue) from Scratch
- **Difficulty:** Medium (Foundation) | **Pattern:** Binary Heap
- **Problem Summary:** Implement a generic binary heap supporting `push`, `pop`, `peek`, and `size` in $O(\log n)$ / $O(1)$.
- **Core Intuition:** Store a complete binary tree in a flat array: for index `i`, parent is `(i - 1) >> 1`, left child is `2 * i + 1`, right child is `2 * i + 2`.

```typescript
class Heap<T> {
  private data: T[] = [];
  constructor(private compare: (a: T, b: T) => number) {}

  get size(): number { return this.data.length; }
  peek(): T | undefined { return this.data[0]; }

  push(val: T): void {
    this.data.push(val);
    this.siftUp(this.data.length - 1);
  }

  pop(): T | undefined {
    if (!this.data.length) return undefined;
    const top = this.data[0];
    const last = this.data.pop()!;
    if (this.data.length) {
      this.data[0] = last;
      this.siftDown(0);
    }
    return top;
  }

  private siftUp(i: number): void {
    while (i > 0) {
      const p = (i - 1) >> 1;
      if (this.compare(this.data[i], this.data[p]) >= 0) break;
      [this.data[i], this.data[p]] = [this.data[p], this.data[i]];
      i = p;
    }
  }

  private siftDown(i: number): void {
    const n = this.data.length;
    while (true) {
      let best = i;
      const l = 2 * i + 1, r = 2 * i + 2;
      if (l < n && this.compare(this.data[l], this.data[best]) < 0) best = l;
      if (r < n && this.compare(this.data[r], this.data[best]) < 0) best = r;
      if (best === i) break;
      [this.data[i], this.data[best]] = [this.data[best], this.data[i]];
      i = best;
    }
  }
}
```
- **Complexity:** `push`/`pop` $O(\log n)$ | `peek`/`size` $O(1)$ | Space $O(n)$
- **Edge Cases:** Popping empty heap, popping last remaining element (must NOT overwrite `data[0]`), equal priority items.
- **Follow-Up:** Floyd's `heapify` builds a heap from an array in $O(n)$ by calling `siftDown` from `(n >> 1) - 1` down to `0`.

### 8.2 Top K Frequent Elements
- **Difficulty:** Medium | **Pattern:** Bucket Sort (Optimal $O(n)$) / MinHeap ($O(n \log k)$)
- **Problem Summary:** Return the `k` most frequent elements in `nums`.
- **Core Intuition:** Maximum possible frequency is `n`. Place elements into `buckets[freq]`, then scan downward from `n` to `1` collecting the first `k` elements — beats $O(n \log k)$ heap!

```typescript
function topKFrequent(nums: number[], k: number): number[] {
  const freq = new Map<number, number>();
  for (const x of nums) freq.set(x, (freq.get(x) ?? 0) + 1);

  const buckets: number[][] = Array.from({ length: nums.length + 1 }, () => []);
  for (const [val, count] of freq) buckets[count].push(val);

  const res: number[] = [];
  for (let f = nums.length; f >= 1 && res.length < k; f--) {
    for (const val of buckets[f]) {
      res.push(val);
      if (res.length === k) return res;
    }
  }
  return res;
}
```
- **Complexity:** Time $O(n)$ | Space $O(n)$
- **Edge Cases:** `k === unique count`, all elements identical, negative numbers.
- **Follow-Up:** For **streaming** or massive `n` where `k` is tiny, use a MinHeap of size `k` ($O(n \log k)$ time, $O(k)$ heap space).

### 8.3 Find Median from Data Stream
- **Difficulty:** Hard | **Pattern:** Two Heaps (MaxHeap Lower + MinHeap Upper)
- **Problem Summary:** Support `addNum(num)` and `findMedian()` efficiently on an unbounded number stream.
- **Core Intuition:** Maintain two balanced halves: `low` (MaxHeap, smaller half) and `high` (MinHeap, larger half), preserving invariant `0 <= low.size - high.size <= 1`.

```typescript
class MedianFinder {
  private low = new Heap<number>((a, b) => b - a);  // MaxHeap
  private high = new Heap<number>((a, b) => a - b); // MinHeap

  addNum(num: number): void {
    this.low.push(num);
    this.high.push(this.low.pop()!);
    if (this.high.size > this.low.size) {
      this.low.push(this.high.pop()!);
    }
  }

  findMedian(): number {
    if (this.low.size > this.high.size) return this.low.peek()!;
    return (this.low.peek()! + this.high.peek()!) / 2;
  }
}
```
- **Complexity:** `addNum` $O(\log n)$ | `findMedian` $O(1)$ | Space $O(n)$
- **Edge Cases:** First element added, odd vs. even total count, negative numbers, all identical numbers.
- **Follow-Up:** If all numbers lie in `[0, 100]`, use a 101-element frequency array for $O(1)$ `addNum` and $O(1)$ `findMedian`.

```python
import heapq

class MedianFinder:
    def __init__(self):
        self.low, self.high = [], []  # low stores negated values (MaxHeap)

    def add_num(self, num: int) -> None:
        heapq.heappush(self.low, -num)
        heapq.heappush(self.high, -heapq.heappop(self.low))
        if len(self.high) > len(self.low):
            heapq.heappush(self.low, -heapq.heappop(self.high))

    def find_median(self) -> float:
        if len(self.low) > len(self.high):
            return float(-self.low[0])
        return (-self.low[0] + self.high[0]) / 2.0
```

---

## Pattern 9: Graphs (BFS, DFS, Topo Sort, Union-Find, Shortest Path)

### 9.1 Number of Islands
- **Difficulty:** Medium | **Pattern:** Grid DFS / Flood Fill
- **Problem Summary:** Count connected components of `'1'` (land) cells connected 4-directionally in an `m x n` grid.
- **Core Intuition:** Scan every cell; when encountering unvisited land, increment `islands` and flood-fill its entire component to `'0'` (or mark visited) so it is never counted twice.

```typescript
function numIslands(grid: string[][]): number {
  const m = grid.length, n = grid[0].length;
  let islands = 0;

  const dfs = (r: number, c: number): void => {
    if (r < 0 || r >= m || c < 0 || c >= n || grid[r][c] !== "1") return;
    grid[r][c] = "0";
    dfs(r + 1, c);
    dfs(r - 1, c);
    dfs(r, c + 1);
    dfs(r, c - 1);
  };

  for (let r = 0; r < m; r++) {
    for (let c = 0; c < n; c++) {
      if (grid[r][c] === "1") {
        islands++;
        dfs(r, c);
      }
    }
  }
  return islands;
}
```
- **Complexity:** Time $O(m \cdot n)$ | Space $O(m \cdot n)$ worst-case DFS stack
- **Edge Cases:** All water, all land, `1x1` grid, stack overflow on huge grids (use iterative BFS queue instead).
- **Follow-Up:** If grid mutation is disallowed, use a separate `visited` set/matrix. For streaming land additions, use Union-Find (`Number of Islands II`).

### 9.2 Clone Graph
- **Difficulty:** Medium | **Pattern:** Graph DFS + HashMap Memo
- **Problem Summary:** Deep-copy a connected undirected graph that may contain cycles.
- **Core Intuition:** Map each original `GraphNode` to its cloned `GraphNode`. Insert the clone into the map **before** recursing into neighbors to break cycles cleanly.

```typescript
class GraphNode {
  constructor(public val: number = 0, public neighbors: GraphNode[] = []) {}
}

function cloneGraph(node: GraphNode | null): GraphNode | null {
  if (!node) return null;
  const clones = new Map<GraphNode, GraphNode>();

  const dfs = (orig: GraphNode): GraphNode => {
    if (clones.has(orig)) return clones.get(orig)!;
    const copy = new GraphNode(orig.val);
    clones.set(orig, copy);
    for (const nei of orig.neighbors) {
      copy.neighbors.push(dfs(nei));
    }
    return copy;
  };
  return dfs(node);
}
```
- **Complexity:** Time $O(V + E)$ | Space $O(V)$
- **Edge Cases:** `null` input, single node with no neighbors, self-loop, disconnected graph.
- **Follow-Up:** Same memo-before-recurse pattern clones random-pointer linked lists (`Copy List with Random Pointer`).

### 9.3 Course Schedule I & II (Kahn's Topological Sort)
- **Difficulty:** Medium | **Pattern:** BFS Topological Sort (DAG / Cycle Detection)
- **Problem Summary:** Given `numCourses` and `[course, prereq]` edges, return a valid ordering to finish all courses (or `[]` if a cycle exists).
- **Core Intuition:** Track each node's `indegree`. Enqueue all nodes with `indegree === 0`. Repeatedly pop a node, append to `order`, and decrement neighbors' indegrees. If `order.length === numCourses`, no cycle exists!

```typescript
function findOrder(numCourses: number, prerequisites: number[][]): number[] {
  const adj: number[][] = Array.from({ length: numCourses }, () => []);
  const indegree = new Array<number>(numCourses).fill(0);

  for (const [course, pre] of prerequisites) {
    adj[pre].push(course);
    indegree[course]++;
  }

  const q: number[] = [];
  for (let i = 0; i < numCourses; i++) {
    if (indegree[i] === 0) q.push(i);
  }

  const order: number[] = [];
  let head = 0;
  while (head < q.length) {
    const cur = q[head++];
    order.push(cur);
    for (const next of adj[cur]) {
      if (--indegree[next] === 0) q.push(next);
    }
  }
  return order.length === numCourses ? order : [];
}
```
- **Complexity:** Time $O(V + E)$ | Space $O(V + E)$
- **Edge Cases:** No prerequisites, cycle (`[0,1], [1,0]`), disconnected components, duplicate edges.
- **Follow-Up:** For `Course Schedule I`, just return `order.length === numCourses`. For lexicographically smallest valid order, swap queue with a MinHeap.

### 9.4 Rotting Oranges (Multi-Source BFS)
- **Difficulty:** Medium | **Pattern:** Multi-Source BFS
- **Problem Summary:** Every minute, any fresh orange (`1`) adjacent to a rotten orange (`2`) rots. Return minimum minutes until none are fresh, or `-1` if impossible.
- **Core Intuition:** Seed the BFS queue with **all** initially rotten oranges simultaneously at minute `0`. BFS wave levels directly equal elapsed minutes.

```typescript
function orangesRotting(grid: number[][]): number {
  const m = grid.length, n = grid[0].length;
  const q: [number, number][] = [];
  let fresh = 0;

  for (let r = 0; r < m; r++) {
    for (let c = 0; c < n; c++) {
      if (grid[r][c] === 2) q.push([r, c]);
      else if (grid[r][c] === 1) fresh++;
    }
  }
  if (fresh === 0) return 0;

  const dirs = [[1, 0], [-1, 0], [0, 1], [0, -1]];
  let minutes = 0, head = 0;

  while (head < q.length && fresh > 0) {
    const size = q.length - head;
    for (let i = 0; i < size; i++) {
      const [r, c] = q[head++];
      for (const [dr, dc] of dirs) {
        const nr = r + dr, nc = c + dc;
        if (nr >= 0 && nr < m && nc >= 0 && nc < n && grid[nr][nc] === 1) {
          grid[nr][nc] = 2;
          fresh--;
          q.push([nr, nc]);
        }
      }
    }
    minutes++;
  }
  return fresh === 0 ? minutes : -1;
}
```
- **Complexity:** Time $O(m \cdot n)$ | Space $O(m \cdot n)$
- **Edge Cases:** Zero fresh oranges initially (return `0`), isolated unreachable fresh orange (return `-1`), no rotten oranges at all.
- **Follow-Up:** Same multi-source BFS solves `01 Matrix` and `Walls and Gates`.

### 9.5 Disjoint Set Union (Union-Find w/ Path Compression & Union by Rank)
- **Difficulty:** Medium (Foundation) | **Pattern:** Union-Find / DSU
- **Problem Summary:** Maintain dynamic connected components supporting `find(x)` and `union(a, b)` in nearly $O(1)$ amortized time.
- **Core Intuition:** **Path compression** flattens parent pointers during `find`; **union by rank** attaches the shorter tree under the taller tree so depth stays $O(\alpha(n))$.

```typescript
class UnionFind {
  private parent: number[];
  private rank: number[];
  public components: number;

  constructor(n: number) {
    this.parent = Array.from({ length: n }, (_, i) => i);
    this.rank = new Array<number>(n).fill(0);
    this.components = n;
  }

  find(x: number): number {
    if (this.parent[x] !== x) {
      this.parent[x] = this.find(this.parent[x]); // path compression
    }
    return this.parent[x];
  }

  union(a: number, b: number): boolean {
    let ra = this.find(a), rb = this.find(b);
    if (ra === rb) return false; // already connected (cycle detected!)
    if (this.rank[ra] < this.rank[rb]) [ra, rb] = [rb, ra];
    this.parent[rb] = ra;
    if (this.rank[ra] === this.rank[rb]) this.rank[ra]++;
    this.components--;
    return true;
  }
}
```
- **Complexity:** Time $O(\alpha(n)) \approx O(1)$ amortized per op | Space $O(n)$
- **Edge Cases:** Self-union, calling `union` on already-connected nodes (`returns false` — great for `Redundant Connection` & Kruskal's MST!).
- **Follow-Up:** Powers `Accounts Merge`, `Number of Connected Components`, and `Minimum Spanning Tree (Kruskal)`.

### 9.6 Dijkstra's Shortest Path (Non-Negative Weighted Graph)
- **Difficulty:** Medium / High-Frequency | **Pattern:** Shortest Path (MinHeap)
- **Problem Summary:** Given directed weighted graph edges `[u, v, w]` ($w \ge 0$) and source `src`, return shortest distances to all nodes `0..n-1` (or `Infinity` if unreachable).
- **Core Intuition:** Always pop the unvisited node with the smallest tentative distance from a MinHeap and relax its outgoing edges. Skip stale heap entries where `d > dist[u]`.

```typescript
function dijkstra(n: number, edges: [number, number, number][], src: number): number[] {
  const adj: [number, number][][] = Array.from({ length: n }, () => []);
  for (const [u, v, w] of edges) adj[u].push([v, w]);

  const dist = new Array<number>(n).fill(Infinity);
  dist[src] = 0;

  const pq = new Heap<[number, number]>((a, b) => a[0] - b[0]); // [dist, node]
  pq.push([0, src]);

  while (pq.size > 0) {
    const [d, u] = pq.pop()!;
    if (d > dist[u]) continue; // stale entry
    for (const [v, w] of adj[u]) {
      const nd = d + w;
      if (nd < dist[v]) {
        dist[v] = nd;
        pq.push([nd, v]);
      }
    }
  }
  return dist;
}
```
- **Complexity:** Time $O((V + E) \log V)$ | Space $O(V + E)$
- **Edge Cases:** Negative edge weights (Dijkstra **fails** — use Bellman-Ford!), disconnected nodes, parallel edges, zero-weight edges.
- **Follow-Up:** Add edge-count constraint → `Cheapest Flights Within K Stops` (Bellman-Ford or state-space Dijkstra).

---

## Pattern 10: Backtracking

### 10.1 Subsets (Power Set)
- **Difficulty:** Medium | **Pattern:** Backtracking (Choose / Explore / Unchoose)
- **Problem Summary:** Return all $2^n$ possible subsets of distinct integers `nums`.
- **Core Intuition:** At each recursive call, record a snapshot of `path`, then iterate `i` from `start` to `n - 1`, push `nums[i]`, recurse with `i + 1`, and pop to restore state.

```typescript
function subsets(nums: number[]): number[][] {
  const res: number[][] = [];
  const path: number[] = [];

  const backtrack = (start: number): void => {
    res.push([...path]);
    for (let i = start; i < nums.length; i++) {
      path.push(nums[i]);
      backtrack(i + 1);
      path.pop();
    }
  };
  backtrack(0);
  return res;
}
```
- **Complexity:** Time $O(n \cdot 2^n)$ | Space $O(n)$ recursion stack (excluding output)
- **Edge Cases:** Empty input (`[[]]`), forgetting `[...path]` copy (pushes mutated references!).
- **Follow-Up:** With duplicates (`Subsets II`), sort first and add `if (i > start && nums[i] === nums[i - 1]) continue;`.

### 10.2 Permutations
- **Difficulty:** Medium | **Pattern:** Backtracking (`used[]` Array)
- **Problem Summary:** Return all $n!$ permutations of distinct integers `nums`.
- **Core Intuition:** Unlike subsets, order matters — always loop `i` from `0` to `n - 1` and skip indices already marked in `used[]`.

```typescript
function permute(nums: number[]): number[][] {
  const res: number[][] = [];
  const used = new Array<boolean>(nums.length).fill(false);
  const path: number[] = [];

  const dfs = (): void => {
    if (path.length === nums.length) {
      res.push([...path]);
      return;
    }
    for (let i = 0; i < nums.length; i++) {
      if (used[i]) continue;
      used[i] = true;
      path.push(nums[i]);
      dfs();
      path.pop();
      used[i] = false;
    }
  };
  dfs();
  return res;
}
```
- **Complexity:** Time $O(n \cdot n!)$ | Space $O(n)$ auxiliary
- **Edge Cases:** Single element, negative numbers.
- **Follow-Up:** With duplicates (`Permutations II`), sort and skip `if (i > 0 && nums[i] === nums[i - 1] && !used[i - 1]) continue;`.

### 10.3 Combination Sum
- **Difficulty:** Medium | **Pattern:** Backtracking (Unlimited Reuse)
- **Problem Summary:** Given distinct positive `candidates` and `target`, find all unique combinations summing to `target` (elements may be reused).
- **Core Intuition:** Pass `i` (NOT `i + 1`) when recursing so the same candidate can be reused while preventing permutations of earlier choices. Sort first to prune early once `candidates[i] > remain`.

```typescript
function combinationSum(candidates: number[], target: number): number[][] {
  candidates.sort((a, b) => a - b);
  const res: number[][] = [];
  const path: number[] = [];

  const dfs = (start: number, remain: number): void => {
    if (remain === 0) { res.push([...path]); return; }
    for (let i = start; i < candidates.length; i++) {
      if (candidates[i] > remain) break; // sorted pruning
      path.push(candidates[i]);
      dfs(i, remain - candidates[i]);
      path.pop();
    }
  };
  dfs(0, target);
  return res;
}
```
- **Complexity:** Time $O(N^{T/M + 1})$ where $T$ is target, $M$ is min candidate | Space $O(T/M)$
- **Edge Cases:** No valid combination, target equals a single candidate, negative numbers (breaks pruning).
- **Follow-Up:** If each number may only be used once (`Combination Sum II`), pass `i + 1` and deduplicate adjacent equals.

### 10.4 N-Queens
- **Difficulty:** Hard | **Pattern:** Backtracking + Diagonal Bit/Set Hashing
- **Problem Summary:** Place `n` queens on an `n x n` chessboard so no two queens attack each other. Return all distinct board configurations.
- **Core Intuition:** Place exactly one queen per row. Track occupied `cols`, main diagonals (`r - c`), and anti-diagonals (`r + c`) in three `Set`s for $O(1)$ conflict checks.

```typescript
function solveNQueens(n: number): string[][] {
  const res: string[][] = [];
  const cols = new Set<number>();
  const diag = new Set<number>();     // r - c
  const antiDiag = new Set<number>(); // r + c
  const board = Array.from({ length: n }, () => new Array<string>(n).fill("."));

  const dfs = (r: number): void => {
    if (r === n) {
      res.push(board.map((row) => row.join("")));
      return;
    }
    for (let c = 0; c < n; c++) {
      if (cols.has(c) || diag.has(r - c) || antiDiag.has(r + c)) continue;
      cols.add(c); diag.add(r - c); antiDiag.add(r + c);
      board[r][c] = "Q";
      dfs(r + 1);
      board[r][c] = ".";
      cols.delete(c); diag.delete(r - c); antiDiag.delete(r + c);
    }
  };
  dfs(0);
  return res;
}
```
- **Complexity:** Time $O(n!)$ | Space $O(n^2)$ board / $O(n)$ sets
- **Edge Cases:** `n === 1` (1 solution), `n === 2` or `n === 3` (0 solutions).
- **Follow-Up:** Use integer bitmasks instead of `Set`s for faster constant factors in `N-Queens II` (count only).

---

## Pattern 11: Dynamic Programming (1D, 2D, Knapsack, Strings, Intervals)

### 11.1 Climbing Stairs / House Robber
- **Difficulty:** Easy–Medium | **Pattern:** 1D Linear DP ($O(1)$ Rolling State)
- **Problem Summary:** Given `nums` representing cash in each house along a street, compute the maximum amount you can rob without robbing two adjacent houses.
- **Core Intuition:** At house `i`, choose `max(skip, take)` = `max(dp[i-1], dp[i-2] + nums[i])`. Only the last two states are needed, compressing space from $O(n)$ to $O(1)$.

```typescript
function rob(nums: number[]): number {
  let prev2 = 0, prev1 = 0;
  for (const money of nums) {
    const cur = Math.max(prev1, prev2 + money);
    prev2 = prev1;
    prev1 = cur;
  }
  return prev1;
}
```
- **Complexity:** Time $O(n)$ | Space $O(1)$
- **Edge Cases:** Empty array, 1 house, 2 houses, all zeros.
- **Follow-Up:** Circular street (`House Robber II`): return `max(rob(0..n-2), rob(1..n-1))`. Tree version (`House Robber III`): return `[robNode, skipNode]` from post-order DFS.

### 11.2 Coin Change
- **Difficulty:** Medium | **Pattern:** Unbounded Knapsack (Min Coins)
- **Problem Summary:** Return the fewest coins needed to make `amount` (infinite supply of each denomination), or `-1` if impossible.
- **Core Intuition:** Bottom-up `dp[a]` = min coins to form amount `a`, initialized to `Infinity` with `dp[0] = 0`. Transition: `dp[a] = min(dp[a], dp[a - coin] + 1)`.

```typescript
function coinChange(coins: number[], amount: number): number {
  const dp = new Array<number>(amount + 1).fill(Infinity);
  dp[0] = 0;
  for (let a = 1; a <= amount; a++) {
    for (const c of coins) {
      if (a >= c) dp[a] = Math.min(dp[a], dp[a - c] + 1);
    }
  }
  return dp[amount] === Infinity ? -1 : dp[amount];
}
```
- **Complexity:** Time $O(\text{amount} \cdot |\text{coins}|)$ | Space $O(\text{amount})$
- **Edge Cases:** `amount === 0` (returns `0`), impossible amount (greedy fails on `[1,3,4], amount=6`!).
- **Follow-Up:** Count *number of combinations* (`Coin Change II`) by iterating **coins in the outer loop** and amounts in the inner loop to avoid counting permutations.

### 11.3 Longest Increasing Subsequence (LIS) — $O(n \log n)$
- **Difficulty:** Medium | **Pattern:** Patience Sorting + Binary Search
- **Problem Summary:** Find the length of the longest strictly increasing subsequence in `nums`.
- **Core Intuition:** Maintain `tails[k]` = smallest possible tail value of an increasing subsequence of length `k + 1`. For each `x`, binary search the first element `>= x` and replace it (or append if `x` extends the longest).

```typescript
function lengthOfLIS(nums: number[]): number {
  const tails: number[] = [];
  for (const x of nums) {
    let l = 0, r = tails.length;
    while (l < r) {
      const mid = l + ((r - l) >> 1);
      if (tails[mid] < x) l = mid + 1;
      else r = mid;
    }
    tails[l] = x;
  }
  return tails.length;
}
```
- **Complexity:** Time $O(n \log n)$ | Space $O(n)$
- **Edge Cases:** Empty array, all equal elements (strictly increasing → returns `1`), strictly decreasing array (`1`). Note: `tails` gives the **length**, not necessarily the actual subsequence!
- **Follow-Up:** Powers `Russian Doll Envelopes` (sort width asc, height desc, then LIS on height).

```python
from bisect import bisect_left

def length_of_lis(nums: list[int]) -> int:
    tails = []
    for x in nums:
        i = bisect_left(tails, x)
        if i == len(tails):
            tails.append(x)
        else:
            tails[i] = x
    return len(tails)
```

### 11.4 0/1 Knapsack (1D Space Optimization)
- **Difficulty:** Medium (Foundation) | **Pattern:** 0/1 Knapsack DP
- **Problem Summary:** Given items with `weights[i]` and `values[i]` and capacity `W`, maximize total value picking each item **at most once**.
- **Core Intuition:** Compressing the 2D table to 1D `dp[w]` requires iterating capacity **`w` backward** (`W` down to `weights[i]`) so each item is only used once per transition.

```typescript
function knapsack01(weights: number[], values: number[], W: number): number {
  const dp = new Array<number>(W + 1).fill(0);
  for (let i = 0; i < weights.length; i++) {
    const wt = weights[i], val = values[i];
    for (let w = W; w >= wt; w--) {
      dp[w] = Math.max(dp[w], dp[w - wt] + val);
    }
  }
  return dp[W];
}
```
- **Complexity:** Time $O(n \cdot W)$ | Space $O(W)$
- **Edge Cases:** `W === 0`, item heavier than `W`, iterating `w` forward accidentally converts 0/1 into *unbounded* knapsack!
- **Follow-Up:** Same template solves `Partition Equal Subset Sum` and `Target Sum`.

### 11.5 Longest Common Subsequence (LCS)
- **Difficulty:** Medium | **Pattern:** 2D String DP
- **Problem Summary:** Find the length of the longest subsequence present in both `text1` and `text2`.
- **Core Intuition:** If `text1[i-1] === text2[j-1]`, extend diagonal `1 + dp[i-1][j-1]`; otherwise take `max(dp[i-1][j], dp[i][j-1])`.

```typescript
function longestCommonSubsequence(text1: string, text2: string): number {
  const m = text1.length, n = text2.length;
  const dp: number[][] = Array.from({ length: m + 1 }, () => new Array<number>(n + 1).fill(0));
  for (let i = 1; i <= m; i++) {
    for (let j = 1; j <= n; j++) {
      if (text1[i - 1] === text2[j - 1]) {
        dp[i][j] = dp[i - 1][j - 1] + 1;
      } else {
        dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);
      }
    }
  }
  return dp[m][n];
}
```
- **Complexity:** Time $O(m \cdot n)$ | Space $O(m \cdot n)$ (compressible to $O(\min(m, n))$ with two rolling rows)
- **Edge Cases:** Empty strings, identical strings, no common characters.
- **Follow-Up:** Reconstruct the actual subsequence by backtracking from `dp[m][n]`, or apply to `s` and `reverse(s)` for `Longest Palindromic Subsequence`.

### 11.6 Edit Distance (Levenshtein Distance)
- **Difficulty:** Medium / Hard | **Pattern:** 2D String Transformation DP
- **Problem Summary:** Minimum insert, delete, or replace operations to transform `word1` into `word2`.
- **Core Intuition:** `dp[i][j]` is the cost for prefixes `word1[0..i)` and `word2[0..j)`. Matching chars cost `0`; mismatches take `1 + min(replace, delete, insert)`.

```typescript
function minDistance(word1: string, word2: string): number {
  const m = word1.length, n = word2.length;
  const dp: number[][] = Array.from({ length: m + 1 }, () => new Array<number>(n + 1).fill(0));

  for (let i = 0; i <= m; i++) dp[i][0] = i;
  for (let j = 0; j <= n; j++) dp[0][j] = j;

  for (let i = 1; i <= m; i++) {
    for (let j = 1; j <= n; j++) {
      if (word1[i - 1] === word2[j - 1]) {
        dp[i][j] = dp[i - 1][j - 1];
      } else {
        dp[i][j] = 1 + Math.min(dp[i - 1][j - 1], dp[i - 1][j], dp[i][j - 1]);
      }
    }
  }
  return dp[m][n];
}
```
- **Complexity:** Time $O(m \cdot n)$ | Space $O(m \cdot n)$ (compressible to $O(\min(m, n))$)
- **Edge Cases:** Either string empty (distance = length of other), identical strings (`0`).
- **Follow-Up:** Weighted edit costs or Damerau-Levenshtein (allowing adjacent transpositions).

### 11.7 Word Break
- **Difficulty:** Medium | **Pattern:** 1D Prefix DP + Dictionary Set
- **Problem Summary:** Determine if string `s` can be segmented into a space-separated sequence of words from `wordDict`.
- **Core Intuition:** `dp[i]` is `true` if `s[0..i)` can be segmented. For each `i`, check if any `j < i` has `dp[j] === true` and `s.slice(j, i)` is in the dictionary set.

```typescript
function wordBreak(s: string, wordDict: string[]): boolean {
  const dict = new Set(wordDict);
  const dp = new Array<boolean>(s.length + 1).fill(false);
  dp[0] = true;

  for (let i = 1; i <= s.length; i++) {
    for (let j = 0; j < i; j++) {
      if (dp[j] && dict.has(s.slice(j, i))) {
        dp[i] = true;
        break;
      }
    }
  }
  return dp[s.length];
}
```
- **Complexity:** Time $O(n^2 \cdot L)$ where $L$ is max slice cost | Space $O(n + |D|)$
- **Edge Cases:** Reusing the same dictionary word multiple times, overlapping prefixes (`"catsandog"`).
- **Follow-Up:** Optimize inner loop with max word length `maxLen` or a Trie; return *all* valid sentences (`Word Break II`) using memoized DFS.

---

## Pattern 12: Greedy & Bit Manipulation

### 12.1 Jump Game I & II
- **Difficulty:** Medium | **Pattern:** Greedy Frontier Reach
- **Problem Summary:** Given max jump lengths `nums[i]`: (I) can you reach the last index? (II) find the minimum number of jumps to reach the last index.
- **Core Intuition:** Track `farthest` reachable index as you scan left to right. For Jump Game II, treat each jump as a BFS level: when `i === currentEnd`, increment `jumps` and extend `currentEnd = farthest`.

```typescript
function canJump(nums: number[]): boolean {
  let farthest = 0;
  for (let i = 0; i < nums.length; i++) {
    if (i > farthest) return false;
    farthest = Math.max(farthest, i + nums[i]);
  }
  return true;
}

function jump(nums: number[]): number {
  let jumps = 0, currentEnd = 0, farthest = 0;
  for (let i = 0; i < nums.length - 1; i++) {
    farthest = Math.max(farthest, i + nums[i]);
    if (i === currentEnd) {
      jumps++;
      currentEnd = farthest;
    }
  }
  return jumps;
}
```
- **Complexity:** Time $O(n)$ | Space $O(1)$
- **Edge Cases:** Single element `[0]` (0 jumps, reachable), leading zero `[0, 1]` (unreachable in I).
- **Follow-Up:** `Jump Game III` allows backward jumps — switch to BFS/DFS with a `visited` array.

### 12.2 Gas Station
- **Difficulty:** Medium | **Pattern:** Greedy Reset
- **Problem Summary:** Given circular arrays `gas[i]` and `cost[i]`, find the unique starting station index to complete the full circuit (or `-1`).
- **Core Intuition:** If total `sum(gas - cost) < 0`, no solution exists. Otherwise, whenever running `tank` drops below `0` at station `i`, no station in `[start..i]` can succeed — greedily reset `start = i + 1` and `tank = 0`.

```typescript
function canCompleteCircuit(gas: number[], cost: number[]): number {
  let total = 0, tank = 0, start = 0;
  for (let i = 0; i < gas.length; i++) {
    const diff = gas[i] - cost[i];
    total += diff;
    tank += diff;
    if (tank < 0) {
      start = i + 1;
      tank = 0;
    }
  }
  return total >= 0 ? start : -1;
}
```
- **Complexity:** Time $O(n)$ | Space $O(1)$
- **Edge Cases:** Single station, exact zero net balance, `total < 0` returns `-1`.
- **Follow-Up:** Explain *why* resetting to `i + 1` never skips a valid start (every intermediate station started with `>= 0` surplus and still went negative at `i`).

### 12.3 Single Number I & II
- **Difficulty:** Easy (I) / Medium (II) | **Pattern:** Bit Manipulation (XOR & Bit Counting)
- **Problem Summary:** (I) Every element appears twice except one — find it. (II) Every element appears three times except one — find it in $O(1)$ space.
- **Core Intuition:** In (I), `a ^ a === 0` and `a ^ 0 === a`, so XORing everything cancels pairs. In (II), sum each bit position `0..31` mod `3` to isolate the lone number's bits.

```typescript
function singleNumber(nums: number[]): number {
  let ans = 0;
  for (const x of nums) ans ^= x;
  return ans;
}

function singleNumberII(nums: number[]): number {
  let ans = 0;
  for (let bit = 0; bit < 32; bit++) {
    let sum = 0;
    for (const x of nums) sum += (x >>> bit) & 1;
    if (sum % 3 !== 0) ans |= 1 << bit;
  }
  return ans;
}
```
- **Complexity:** Time $O(n)$ | Space $O(1)$
- **Edge Cases:** Negative 32-bit integers (`>>>` unsigned shift + `ans |= 1 << bit` handles JS signed 32-bit ints correctly!).
- **Follow-Up:** `Single Number III` (two unique elements): XOR all → isolate lowest set bit `diff = xor & -xor` → partition array into two groups.

### 12.4 Counting Bits
- **Difficulty:** Easy | **Pattern:** Bit DP
- **Problem Summary:** Return an array `ans` of length `n + 1` where `ans[i]` is the number of `1` bits in `i`.
- **Core Intuition:** Right-shifting drops the least significant bit: `popcount(i) = popcount(i >> 1) + (i & 1)`.

```typescript
function countBits(n: number): number[] {
  const ans = new Array<number>(n + 1).fill(0);
  for (let i = 1; i <= n; i++) {
    ans[i] = ans[i >> 1] + (i & 1);
  }
  return ans;
}
```
- **Complexity:** Time $O(n)$ | Space $O(n)$ output
- **Edge Cases:** `n === 0` returns `[0]`.
- **Follow-Up:** Alternative recurrence using Brian Kernighan's trick: `ans[i] = ans[i & (i - 1)] + 1`.

---

## Coding Interview Framework & Edge Cases Checklist

### The 6-Step Interview Execution Loop

1. **Clarify (2–3 min):** Confirm input bounds, duplicates, sorted order, negatives, empty inputs, mutability rules, return format, and overflow behavior.
2. **Brute Force (1–2 min):** State the naive solution and its complexity immediately to anchor correctness.
3. **Optimize (3–5 min):** Use the **Pattern Selection Decision Tree** to drop a factor ($n^2 \to n \log n \to n$). State the exact data structure, invariant, and complexity trade-offs before coding.
4. **Trace (2 min):** Walk through a small non-trivial example *and* an edge case step by step to validate your invariants.
5. **Code (12–18 min):** Write clean, modular code with clear variable names. Avoid clever one-liners that hide bugs.
6. **Test & Edge Cases (3–5 min):** Dry-run your actual written lines on boundary inputs, catch off-by-one errors, and discuss follow-ups/scaling.

### Top 15 Edge Cases Checklist

1. Empty input (`[]`, `""`, `null` root / head)
2. Single-element input (`[x]`, 1-node tree/list, `1x1` grid)
3. All identical elements or heavy duplicates
4. Negative numbers & zero (especially for Sliding Window / Kadane / Product / Bit ops)
5. Already sorted / reverse-sorted / strictly monotonic inputs
6. Even vs. odd lengths (medians, binary search midpoints, palindromes)
7. Integer overflow (use `l + ((r - l) >> 1)` in typed languages; note JS `number` 53-bit safe integer limit)
8. Cycles & self-loops in linked lists and graphs
9. Disconnected graphs or unreachable targets (return `-1`, `[]`, or `Infinity`)
10. Boundary indices (`i === 0`, `i === n - 1`, touching intervals `[1,4]` and `[4,5]`)
11. Mutating shared/pushed array references in backtracking (always copy `[...path]`)
12. All-negative values in max-sum problems (initialize `best = -Infinity`, NOT `0`)
13. Recursion depth stack overflow on skewed trees or huge grids (mention iterative BFS/stack fallback)
14. Stale heap entries in Dijkstra (`if (d > dist[u]) continue`)
15. Unreleased/unbounded cache eviction order (updating existing LRU key must NOT evict)

### Quick Revision: Pattern-to-Problem Matrix

| Pattern | Trigger Keywords in Prompt | Canonical Anchor Problems |
| :--- | :--- | :--- |
| **Two Pointers** | Sorted array, pair/triplet, water container, in-place | 3Sum, Container With Most Water, Trapping Rain Water |
| **Prefix Sum + Map** | Subarray sum `= k`, negatives allowed, range queries | Subarray Sum Equals K, Continuous Subarray Sum |
| **Sliding Window** | Longest/shortest contiguous subarray/substring | Min Window Substring, Sliding Window Max, Char Replacement |
| **Hashing / Intervals** | Anagrams, consecutive, merge/schedule ranges | Group Anagrams, Longest Consecutive, Merge Intervals, Meeting Rooms II |
| **Binary Search** | Sorted/rotated, min/max feasible `k`, partition | Rotated Array, Koko Eating Bananas, Median of Two Sorted Arrays |
| **Monotonic Stack** | Next greater/smaller, histogram area, span | Daily Temperatures, Largest Rectangle in Histogram |
| **Linked List Pointers** | In-place reverse, cycle, O(1) cache | Reverse List, Floyd's Cycle, Merge K Lists, LRU Cache |
| **Trees / BST / Trie** | Hierarchy, ancestor, serialize, prefix match | LCA, Validate BST, Serialize Tree, Max Path Sum, Trie |
| **Heap / Two Heaps** | Top-K, streaming median, smallest/largest K | Binary Heap, Top K Frequent, Median from Stream |
| **Graphs (BFS/DFS/DSU)** | Grid islands, prereqs, shortest path, connectivity | Islands, Course Schedule II, Rotting Oranges, DSU, Dijkstra |
| **Backtracking** | All subsets, permutations, combinations, board | Subsets, Permutations, Combination Sum, N-Queens |
| **Dynamic Programming** | Min/max/count ways, overlapping subproblems | House Robber, Coin Change, LIS, 0/1 Knapsack, LCS, Edit Distance, Word Break |
| **Greedy / Bits** | Local optimal reach, circular trip, XOR/popcount | Jump Game I/II, Gas Station, Single Number I/II, Counting Bits |

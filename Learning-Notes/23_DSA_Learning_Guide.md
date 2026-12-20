# Data Structures & Algorithms (DSA): The Complete Zero-to-Hero Learning Course

> **How this book fits into your prep:** Think of `19_DSA_and_Coding_Questions_Bank.md` as your *gym workout bank* (2,300+ lines of interview problems). **This book is your textbook and personal tutor.** It teaches *every* data structure and algorithm from scratch — with plain-English intuition, real-world analogies, ASCII diagrams, hand-traced dry runs, and runnable TypeScript/JavaScript + key Python implementations — so you never have to memorize a solution blindly again.

---

## Course Overview

- **Who this is for:** Developers, bootcamp grads, and self-taught engineers who can write basic code (variables, loops, functions) and want a crystal-clear, intuitive mastery of DSA — from absolute beginner to senior-interview ready.
- **Prerequisites:** Comfort with basic programming syntax in JavaScript/TypeScript *or* Python (arrays, loops, conditionals, functions, objects/dictionaries, classes). No prior CS degree or heavy math required.
- **Language convention:** Primary runnable code is in **TypeScript** (clean, readable, typed — runs directly with `npx tsx` or Node 22+ `--experimental-strip-types`). Key **Python** snippets are included where Python's standard library (`heapq`, `deque`, slicing) or conciseness makes an idea click instantly.
- **Teaching loop used in every section:**
  1. **Analogy & Intuition** — why does this exist in the real world?
  2. **Visual Diagram** — see the memory layout, pointers, or recursion tree in ASCII.
  3. **Build It From Scratch** — clean, runnable implementation with no black boxes.
  4. **Dry-Run Trace** — walk through a tiny input step by step, line by line.
  5. **Complexity & Pitfalls** — Big-O time/space and the exact bugs beginners hit.

---

## Learning Objectives

By the end of this course, you will be able to:
1. Read any function and estimate its **Big-O time and space complexity** accurately.
2. Trace **recursion and call stack frames** on paper without getting lost.
3. Implement **Hash Maps, Linked Lists, Stacks, Queues, Heaps, Tries, and Union-Find** from scratch.
4. Choose the right **search, sort, traversal, or shortest-path** algorithm based on constraints.
5. Recognize and apply the **6 core problem-solving patterns**: Two Pointers/Sliding Window, Monotonic Stack, Backtracking, Greedy, Dynamic Programming, and Graph Search.
6. Build **3 real-world mini-projects** (LRU Cache with TTL, Autocomplete Engine, Mini GPS Route-Finder) from scratch.

---

## 10-Week Study Timeline

| Week | Focus Area | Modules / Milestones | Daily Time |
| :--- | :--- | :--- | :--- |
| **Week 1** | Complexity, Recursion & Arrays | Module 1 (1.1 – 1.4) + Exercises 1–2 | 60–90 min |
| **Week 2** | Hash Maps, Linked Lists & Stacks/Queues | Module 2 (2.1 – 2.3) + Exercises 3–4 | 60–90 min |
| **Week 3** | Binary Search & Sorting | Module 2 (2.4 – 2.5) + Exercise 5 | 60–90 min |
| **Week 4** | Binary Trees & BSTs | Module 3 (3.1 – 3.2) + Exercise 6 | 75–90 min |
| **Week 5** | Heaps & Tries | Module 3 (3.3 – 3.4) + Exercise 7 + Mini-Project 2 | 75–90 min |
| **Week 6** | Graphs, BFS/DFS, Topo Sort & Union-Find | Module 3 (3.5 – 3.8) + Exercise 8 | 75–90 min |
| **Week 7** | Two Pointers, Sliding Window & Backtracking | Module 4 (4.1 – 4.2) | 75–90 min |
| **Week 8** | Greedy & Dynamic Programming | Module 4 (4.3 – 4.4) + Exercises 9–10 | 90 min |
| **Week 9** | Shortest Paths, Bits, KMP & Intervals | Module 4 (4.5 – 4.7) + Mini-Projects 1 & 3 | 90 min |
| **Week 10** | Review, Mistakes Audit & Bank Practice | Module 7 + timed practice from `19_DSA_and_Coding_Questions_Bank.md` | 90 min |

---

## Table of Contents

- [Module 1: Absolute Beginner](#module-1-absolute-beginner)
  - [1.1 What Is DSA & Why Does It Matter?](#11-what-is-dsa--why-does-it-matter)
  - [1.2 Big-O Time & Space Complexity](#12-big-o-time--space-complexity)
  - [1.3 Recursion & the Call Stack Mental Model](#13-recursion--the-call-stack-mental-model)
  - [1.4 Arrays & Strings from Scratch](#14-arrays--strings-from-scratch)
- [Module 2: Core Data Structures](#module-2-core-data-structures)
  - [2.1 Hash Maps & Sets Under the Hood](#21-hash-maps--sets-under-the-hood)
  - [2.2 Linked Lists — Singly & Doubly from Scratch](#22-linked-lists--singly--doubly-from-scratch)
  - [2.3 Stacks & Queues (+ Monotonic Stack Intuition)](#23-stacks--queues--monotonic-stack-intuition)
  - [2.4 Binary Search (Exact Invariant Template)](#24-binary-search-exact-invariant-template)
  - [2.5 Sorting Algorithms & Big-O Comparison](#25-sorting-algorithms--big-o-comparison)
- [Module 3: Intermediate Trees, Heaps & Graphs](#module-3-intermediate-trees-heaps--graphs)
  - [3.1 Binary Trees & Traversals](#31-binary-trees--traversals)
  - [3.2 Binary Search Trees (BST)](#32-binary-search-trees-bst)
  - [3.3 Heaps / Priority Queue from Scratch](#33-heaps--priority-queue-from-scratch)
  - [3.4 Tries (Prefix Tree) from Scratch](#34-tries-prefix-tree-from-scratch)
  - [3.5 Graph Representations](#35-graph-representations)
  - [3.6 BFS vs DFS with Step-by-Step Trace](#36-bfs-vs-dfs-with-step-by-step-trace)
  - [3.7 Topological Sort (Kahn's Algorithm)](#37-topological-sort-kahns-algorithm)
  - [3.8 Union-Find (Disjoint Set Union)](#38-union-find-disjoint-set-union)
- [Module 4: Advanced Algorithmic Paradigms](#module-4-advanced-algorithmic-paradigms)
  - [4.1 Two Pointers & Sliding Window Mastery](#41-two-pointers--sliding-window-mastery)
  - [4.2 Backtracking (Decision Tree Template)](#42-backtracking-decision-tree-template)
  - [4.3 Greedy Intuition & When It Fails](#43-greedy-intuition--when-it-fails)
  - [4.4 Dynamic Programming Step-by-Step](#44-dynamic-programming-step-by-step)
  - [4.5 Shortest Paths (Dijkstra, Bellman-Ford, Floyd-Warshall)](#45-shortest-paths-dijkstra-bellman-ford-floyd-warshall)
  - [4.6 Bit Manipulation Tricks](#46-bit-manipulation-tricks)
  - [4.7 String Matching (KMP Intuition) & Intervals](#47-string-matching-kmp-intuition--intervals)
- [Module 5: 3 Progressive Build-From-Scratch Mini-Projects](#module-5-3-progressive-build-from-scratch-mini-projects)
- [Module 6: 10 Practice Exercises with Complete Solutions & Dry Runs](#module-6-10-practice-exercises-with-complete-solutions--dry-runs)
- [Module 7: Common Beginner Mistakes & Mastery Checklist](#module-7-common-beginner-mistakes--mastery-checklist)

---

# Module 1: Absolute Beginner

## 1.1 What Is DSA & Why Does It Matter?

### The Library Analogy
Imagine a library with **1,000,000 books**:
- **Poor Data Structure:** Someone dumps all 1,000,000 books into a giant pile on the floor. To find *Dune*, you pick up books one by one. In the worst case, you inspect 1,000,000 books.
- **Good Data Structure:** Books are shelved alphabetically by author and indexed by a card catalog. You jump straight to the right shelf and find *Dune* in ~20 checks.

- **Data Structure** = *how you organize and store data* (pile vs. sorted shelves vs. card catalog vs. road map).
- **Algorithm** = *the step-by-step recipe you run on that data* (check every book vs. open the middle shelf and discard half).

### The Maps Analogy
When Google Maps computes a route across a city:
- Intersections and roads are modeled as a **Graph**.
- Finding the fastest route uses **Dijkstra's Algorithm** powered by a **Min-Heap**.
- Looking up a street address as you type uses a **Trie**.

Good code works for 10 items. **Great DSA keeps your code fast, cheap, and alive when 10 items become 10,000,000.**

---

## 1.2 Big-O Time & Space Complexity

Big-O answers one practical question: **"As the input size `n` grows huge, how fast does the number of operations (or memory) grow?"**

It ignores constants (`2n` is still `O(n)`) and smaller terms (`n^2 + 100n + 5` is still `O(n^2)`), because as `n` reaches millions, the **dominant growth curve** dwarfs everything else.

### Visual Growth Curves (Operations vs. Input Size `n`)

```text
Ops ^
    |  * O(2^n)   * O(n^2)
    |  *          *
    |   *          *           / O(n log n)
    |    *          *        /
    |     *          *     /     __-- O(n)
    |      *           * / __--""
    |       **   ___---*--""
    |  _______*--_____________________ O(log n)
    |_________________________________ O(1)
    +------------------------------------> Input size (n)
```

### Concrete Code Comparisons

```typescript
// O(1) — Constant Time: always 1 step, whether array has 5 or 5 million items
function getFirst(arr: number[]): number | undefined {
  return arr[0];
}

// O(log n) — Logarithmic Time: cuts search space in half each step
function binarySearchBasic(sorted: number[], target: number): number {
  let lo = 0, hi = sorted.length - 1;
  while (lo <= hi) {
    const mid = Math.floor((lo + hi) / 2);
    if (sorted[mid] === target) return mid;
    if (sorted[mid] < target) lo = mid + 1;
    else hi = mid - 1;
  }
  return -1;
}

// O(n) — Linear Time: one pass through the input
function sumAll(arr: number[]): number {
  let total = 0;
  for (const x of arr) total += x;
  return total;
}

// O(n^2) — Quadratic Time: nested loop over the same input
function hasDuplicateSlow(arr: number[]): boolean {
  for (let i = 0; i < arr.length; i++) {
    for (let j = i + 1; j < arr.length; j++) {
      if (arr[i] === arr[j]) return true;
    }
  }
  return false;
}

// O(n) Time, O(n) Space — trading memory for speed with a Set!
function hasDuplicateFast(arr: number[]): boolean {
  const seen = new Set<number>();
  for (const x of arr) {
    if (seen.has(x)) return true;
    seen.add(x);
  }
  return false;
}
```

### Cheat Sheet: Numbers That Should Feel Instinctive

| Big-O | Name | If `n = 1,000` | If `n = 1,000,000` | Typical Example |
| :--- | :--- | :--- | :--- | :--- |
| `O(1)` | Constant | 1 | 1 | Hash map lookup, array index |
| `O(log n)` | Logarithmic | ~10 | ~20 | Binary search, heap push/pop |
| `O(n)` | Linear | 1,000 | 1,000,000 | Single loop, BFS/DFS |
| `O(n log n)` | Linearithmic | ~10,000 | ~20,000,000 | Merge sort, Timsort |
| `O(n^2)` | Quadratic | 1,000,000 | 10^12 (too slow!) | Nested loops, Bubble sort |
| `O(2^n)` | Exponential | heat death of universe | impossible | Naive recursive Fibonacci |

> **Space Complexity Reminder:** Count *extra* memory your algorithm allocates (arrays, maps, sets, **and recursion call stack depth**). The input array itself usually doesn't count as auxiliary space.

---

## 1.3 Recursion & the Call Stack Mental Model

A **recursive function** is a function that solves a problem by solving a *smaller version of the exact same problem*. Every valid recursive function needs **two parts**:
1. **Base case** — the smallest input you know the answer to immediately (stops the recursion).
2. **Recursive step** — shrinks the problem toward the base case and trusts the recursive call to return the right sub-answer.

### The Call Stack Trace Diagram: `factorial(4)`

```typescript
function factorial(n: number): number {
  if (n <= 1) return 1;            // 1. Base case
  return n * factorial(n - 1);     // 2. Recursive step
}
```

Every call pushes a new **stack frame** onto the Call Stack. When a call returns, its frame pops off and hands its value to the caller below it:

```text
GOING DOWN (pushing frames)            COMING BACK UP (popping & multiplying)
+-------------------------+
| factorial(1) -> base!   |            returns 1
+-------------------------+            --------------------
| factorial(2): 2 * f(1)  |            2 * 1 = 2  (returns 2)
+-------------------------+            --------------------
| factorial(3): 3 * f(2)  |            3 * 2 = 6  (returns 6)
+-------------------------+            --------------------
| factorial(4): 4 * f(3)  |            4 * 6 = 24 (returns 24)
+-------------------------+
```

- **Time Complexity:** `O(n)` (4 calls for `n=4`).
- **Space Complexity:** `O(n)` (4 stack frames exist simultaneously at peak depth).

### Branching Recursion Warning: Naive Fibonacci

```python
def fib(n: int) -> int:
    if n <= 1:
        return n
    return fib(n - 1) + fib(n - 2)
```

```text
                 fib(4)
               /        \
           fib(3)      fib(2)   <-- fib(2) is computed TWICE!
          /     \      /    \
      fib(2)  fib(1) fib(1) fib(0)
      /    \
  fib(1) fib(0)
```

Notice the **overlapping subproblems** — `fib(2)` is computed repeatedly. For `n = 50`, naive `fib` makes over 40 billion calls (`O(2^n)`). We will fix this permanently in **Module 4.4 (Dynamic Programming)**.

---

## 1.4 Arrays & Strings from Scratch

### How Arrays Live in Memory
An array is a **contiguous block of memory slots** placed side-by-side:

```text
Index:     0      1      2      3      4
Address:  1000   1004   1008   1012   1016   (4 bytes per int32)
Value:   [ 10 ] [ 20 ] [ 30 ] [ 40 ] [ 50 ]
```

Because every slot has the same byte width, the CPU calculates the address of `arr[i]` in **one arithmetic step**:
`address = base_address + i * element_size` → **O(1) random access!**

- **Appending at the end (`push`):** `O(1)` amortized. Dynamic arrays (JS arrays, Python lists) double their backing capacity when full: `4 -> 8 -> 16 -> 32`. Copying happens rarely enough that the *average* cost per push is `O(1)`.
- **Inserting/Deleting in the middle or front (`unshift`/`splice`):** `O(n)` because every element to the right must shift by one slot.

### Building a Dynamic Array From Scratch (TypeScript)

```typescript
class DynamicArray<T> {
  private data: (T | undefined)[];
  private length = 0;
  private capacity: number;

  constructor(initialCapacity = 2) {
    this.capacity = initialCapacity;
    this.data = new Array(initialCapacity);
  }

  get(index: number): T {
    if (index < 0 || index >= this.length) throw new RangeError("Index out of bounds");
    return this.data[index] as T;
  }

  push(value: T): void {
    if (this.length === this.capacity) {
      this.resize(this.capacity * 2); // double capacity -> O(1) amortized push
    }
    this.data[this.length++] = value;
  }

  pop(): T | undefined {
    if (this.length === 0) return undefined;
    const val = this.data[--this.length];
    this.data[this.length] = undefined;
    return val;
  }

  size(): number {
    return this.length;
  }

  private resize(newCapacity: number): void {
    const next = new Array<T | undefined>(newCapacity);
    for (let i = 0; i < this.length; i++) next[i] = this.data[i];
    this.data = next;
    this.capacity = newCapacity;
  }
}
```

### Strings & Immutability
In **JavaScript/TypeScript, Python, and Java**, strings are **immutable**. Every time you write `s = s + "a"` inside a loop, the runtime allocates a brand-new string and copies all previous characters:
- Doing `s += ch` `n` times is **`O(n^2)` total work!**
- **Fix:** Push characters into an array `parts.push(ch)` and call `parts.join("")` once at the end → **`O(n)`**. (In Python: `"".join(parts)`.)

---

# Module 2: Core Data Structures

## 2.1 Hash Maps & Sets Under the Hood

### Analogy: Coat Check Ticket
You hand your coat to a clerk, they compute a **bucket number** from your name, and hang it on hook `#3`. Later, you don't scan all 100 hooks — you jump straight to hook `#3`. **Average `O(1)` get, set, and delete.**

### How Hashing & Collisions Work

```text
Key "alice" ---> hash("alice") % 5 = 2
Key "bob"   ---> hash("bob")   % 5 = 0
Key "cara"  ---> hash("cara")  % 5 = 2  <-- COLLISION with "alice"!

Buckets (Separate Chaining):
[0] -> ("bob", 91) -> null
[1] -> null
[2] -> ("alice", 88) -> ("cara", 95) -> null
[3] -> null
[4] -> null
```

Two common ways to handle collisions:
1. **Separate Chaining:** Each bucket stores a small linked list/array of entries (shown above).
2. **Open Addressing (Linear Probing):** If bucket `i` is occupied, try `i+1`, `i+2`, ... until an empty slot is found.

When the **load factor** (`size / buckets.length`) exceeds ~0.75, the map **doubles** the bucket array and **rehashes** every key to keep chains short (`O(1)` average).

### Building a Hash Map From Scratch (TypeScript)

```typescript
class MyHashMap<V> {
  private buckets: [string, V][][];
  private count = 0;

  constructor(private capacity = 8) {
    this.buckets = Array.from({ length: capacity }, () => []);
  }

  private hash(key: string): number {
    let h = 0;
    for (let i = 0; i < key.length; i++) {
      h = (h * 31 + key.charCodeAt(i)) % this.capacity;
    }
    return h;
  }

  set(key: string, value: V): void {
    const bucket = this.buckets[this.hash(key)];
    for (const pair of bucket) {
      if (pair[0] === key) {
        pair[1] = value; // update existing key
        return;
      }
    }
    bucket.push([key, value]);
    this.count++;
    if (this.count / this.capacity > 0.75) this.resize();
  }

  get(key: string): V | undefined {
    const bucket = this.buckets[this.hash(key)];
    for (const [k, v] of bucket) if (k === key) return v;
    return undefined;
  }

  delete(key: string): boolean {
    const bucket = this.buckets[this.hash(key)];
    const idx = bucket.findIndex(([k]) => k === key);
    if (idx === -1) return false;
    bucket.splice(idx, 1);
    this.count--;
    return true;
  }

  private resize(): void {
    const oldBuckets = this.buckets;
    this.capacity *= 2;
    this.count = 0;
    this.buckets = Array.from({ length: this.capacity }, () => []);
    for (const bucket of oldBuckets) {
      for (const [k, v] of bucket) this.set(k, v);
    }
  }
}
```

A **Hash Set** is simply a Hash Map where you only care about the **keys** (existence check in `O(1)`).

---

## 2.2 Linked Lists — Singly & Doubly from Scratch

### Analogy: Scavenger Hunt
Unlike an array (one contiguous row of lockers), a Linked List scatters **nodes** anywhere in memory. Each node holds a value and a **pointer (`next`)** telling you where to find the next node.

```text
Singly Linked List:
 head                                       tail
  |                                          |
[ 10 | * ] ---> [ 20 | * ] ---> [ 30 | * ] ---> null

Doubly Linked List:
 head                                                 tail
  |                                                    |
null <--[ * | 10 | * ]<-->[ * | 20 | * ]<-->[ * | 30 | * ]--> null
```

| Operation | Array | Singly Linked List | Doubly Linked List |
| :--- | :--- | :--- | :--- |
| Access by index | `O(1)` | `O(n)` | `O(n)` |
| Insert/Delete at head | `O(n)` | `O(1)` | `O(1)` |
| Insert at tail (with tail ptr) | `O(1)` amortized | `O(1)` | `O(1)` |
| Delete given node pointer | `O(n)` | `O(n)` (need prev) | **`O(1)`** |

### Singly Linked List + Reversal From Scratch

```typescript
class ListNode<T> {
  constructor(public val: T, public next: ListNode<T> | null = null) {}
}

class SinglyLinkedList<T> {
  head: ListNode<T> | null = null;
  tail: ListNode<T> | null = null;

  prepend(val: T): void {
    const node = new ListNode(val, this.head);
    this.head = node;
    if (!this.tail) this.tail = node;
  }

  append(val: T): void {
    const node = new ListNode(val);
    if (!this.tail) {
      this.head = this.tail = node;
    } else {
      this.tail.next = node;
      this.tail = node;
    }
  }

  // Classic in-place reversal: O(n) time, O(1) space
  reverse(): void {
    let prev: ListNode<T> | null = null;
    let curr = this.head;
    this.tail = this.head;
    while (curr) {
      const next = curr.next; // 1. save next
      curr.next = prev;       // 2. flip arrow
      prev = curr;            // 3. advance prev
      curr = next;            // 4. advance curr
    }
    this.head = prev;
  }
}
```

### Doubly Linked List Node (Used in LRU Cache — Module 5)

```typescript
class DLLNode<K, V> {
  prev: DLLNode<K, V> | null = null;
  next: DLLNode<K, V> | null = null;
  constructor(public key: K, public val: V) {}
}
```

> **Pro Tip — Fast & Slow Pointers (Tortoise & Hare):** Move `slow` by 1 step and `fast` by 2 steps. If there's a cycle, they *must* meet. If there's no cycle, when `fast` hits `null`, `slow` is at the **exact middle** of the list!

---

## 2.3 Stacks & Queues (+ Monotonic Stack Intuition)

- **Stack = LIFO** (Last-In, First-Out): a stack of plates. `push`, `pop`, `peek` are all `O(1)`.
- **Queue = FIFO** (First-In, First-Out): a coffee shop line. `enqueue`, `dequeue`, `peek` are all `O(1)` — **if implemented with a Linked List or Circular Array!** (Warning: `array.shift()` in JS is `O(n)`!)

```text
Stack (LIFO):              Queue (FIFO):
  push/pop -> [ 30 ] top     dequeue <- [ 10 | 20 | 30 ] <- enqueue
              [ 20 ]                    front        back
              [ 10 ]
```

### Python Quick Tip: Always Use `collections.deque` for Queues
```python
from collections import deque
q = deque([1, 2, 3])
q.append(4)     # O(1) enqueue at right
q.popleft()     # O(1) dequeue from left (unlike list.pop(0) which is O(n)!)
```

### Monotonic Stack Intuition
A **monotonic stack** keeps its elements strictly increasing (or decreasing). Whenever a new element breaks the order, you **pop** smaller elements — which instantly reveals the **"Next Greater Element"** for every popped item in **O(n) total time** (each item is pushed once and popped at most once).

#### Dry-Run Trace: Next Greater Element for `[2, 1, 5, 3]`

```text
Stack holds indices waiting for a greater value to their right.
Result initialized to: [-1, -1, -1, -1]

i=0, val=2: stack empty -> push 0           stack=[0(val 2)]
i=1, val=1: 1 <= 2      -> push 1           stack=[0(2), 1(1)]
i=2, val=5: 5 > 1! pop 1 -> ans[1] = 5      stack=[0(2)]
            5 > 2! pop 0 -> ans[0] = 5      stack=[]
            push 2                          stack=[2(5)]
i=3, val=3: 3 <= 5      -> push 3           stack=[2(5), 3(3)]
End of loop -> remaining indices stay -1.

Final Answer: [5, 5, -1, -1]
```

```typescript
function nextGreater(nums: number[]): number[] {
  const res = new Array(nums.length).fill(-1);
  const stack: number[] = []; // stores indices
  for (let i = 0; i < nums.length; i++) {
    while (stack.length && nums[i] > nums[stack[stack.length - 1]]) {
      const idx = stack.pop()!;
      res[idx] = nums[i];
    }
    stack.push(i);
  }
  return res;
}
```

---

## 2.4 Binary Search (Exact Invariant Template)

Binary search is famous for **off-by-one bugs**. You eliminate them forever by committing to **one clear invariant**:

> **Closed-interval invariant `[lo, hi]`:** "If the target exists, it is *guaranteed* to be inside indices `lo` through `hi` (inclusive)."

- Loop condition: `while (lo <= hi)` (interval still has ≥ 1 element).
- Midpoint overflow-safe formula: `const mid = lo + Math.floor((hi - lo) / 2)`.
- Since `mid` was already checked, exclude it: `lo = mid + 1` or `hi = mid - 1`.

```typescript
// Template 1: Exact match in sorted array
function binarySearch(nums: number[], target: number): number {
  let lo = 0, hi = nums.length - 1;
  while (lo <= hi) {
    const mid = lo + Math.floor((hi - lo) / 2);
    if (nums[mid] === target) return mid;
    if (nums[mid] < target) lo = mid + 1;
    else hi = mid - 1;
  }
  return -1;
}

// Template 2: Lower Bound — first index where nums[i] >= target (or nums.length)
function lowerBound(nums: number[], target: number): number {
  let lo = 0, hi = nums.length; // half-open [lo, hi)
  while (lo < hi) {
    const mid = lo + Math.floor((hi - lo) / 2);
    if (nums[mid] < target) lo = mid + 1;
    else hi = mid; // keep mid as a candidate!
  }
  return lo;
}
```

### Dry-Run Trace: `binarySearch([2, 5, 8, 12, 16, 23, 38], 16)`
```text
Step 1: lo=0, hi=6 -> mid=3, nums[3]=12 < 16  --> lo = 4
Step 2: lo=4, hi=6 -> mid=5, nums[5]=23 > 16  --> hi = 4
Step 3: lo=4, hi=4 -> mid=4, nums[4]=16 == 16 --> return 4!
```

> **Binary Search on the Answer:** Even if there's no sorted array, if a helper `canFinish(x)` flips from `false, false, false, true, true, true`, you can binary search `x` using Template 2!

---

## 2.5 Sorting Algorithms & Big-O Comparison

| Algorithm | Best | Average | Worst | Space | Stable? | Core Intuition |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Bubble Sort** | `O(n)` | `O(n^2)` | `O(n^2)` | `O(1)` | Yes | Swap adjacent out-of-order pairs; biggest "bubbles" right |
| **Insertion Sort** | `O(n)` | `O(n^2)` | `O(n^2)` | `O(1)` | Yes | Sort playing cards in your hand one card at a time |
| **Merge Sort** | `O(n log n)` | `O(n log n)` | `O(n log n)` | `O(n)` | Yes | Split in half recursively, then merge two sorted halves |
| **Quick Sort** | `O(n log n)` | `O(n log n)` | `O(n^2)` | `O(log n)` | No | Pick a pivot, partition `< pivot` left and `> pivot` right |
| **Counting Sort** | `O(n + k)` | `O(n + k)` | `O(n + k)` | `O(k)` | Yes | Count occurrences when values are small integers `[0..k]` |

### Merge Sort Visual Diagram (`[38, 27, 43, 3]`)

```text
         [38, 27, 43, 3]
            /       \
       [38, 27]   [43, 3]        <-- divide (log n levels)
        /    \     /    \
      [38]  [27] [43]   [3]
        \    /     \    /
       [27, 38]   [3, 43]        <-- merge (O(n) work per level)
            \       /
         [3, 27, 38, 43]
```

```typescript
function mergeSort(arr: number[]): number[] {
  if (arr.length <= 1) return arr;
  const mid = Math.floor(arr.length / 2);
  const left = mergeSort(arr.slice(0, mid));
  const right = mergeSort(arr.slice(mid));
  return merge(left, right);
}

function merge(a: number[], b: number[]): number[] {
  const out: number[] = [];
  let i = 0, j = 0;
  while (i < a.length && j < b.length) {
    if (a[i] <= b[j]) out.push(a[i++]);
    else out.push(b[j++]);
  }
  while (i < a.length) out.push(a[i++]);
  while (j < b.length) out.push(b[j++]);
  return out;
}

function quickSort(arr: number[], lo = 0, hi = arr.length - 1): number[] {
  if (lo >= hi) return arr;
  const pivot = arr[hi];
  let i = lo;
  for (let j = lo; j < hi; j++) {
    if (arr[j] < pivot) {
      [arr[i], arr[j]] = [arr[j], arr[i]];
      i++;
    }
  }
  [arr[i], arr[hi]] = [arr[hi], arr[i]];
  quickSort(arr, lo, i - 1);
  quickSort(arr, i + 1, hi);
  return arr;
}
```

> **JS Gotcha:** `[10, 2, 1].sort()` returns `[1, 10, 2]` because default sort compares *strings*! Always pass `(a, b) => a - b` for numbers.

---

# Module 3: Intermediate Trees, Heaps & Graphs

## 3.1 Binary Trees & Traversals

A **tree** is a hierarchy with a single `root` and no cycles. In a **binary tree**, every node has at most two children: `left` and `right`.

```text
          1
        /   \
       2     3
      / \     \
     4   5     6
```

- **Pre-order** (`Root → Left → Right`): `1, 2, 4, 5, 3, 6` (great for cloning/serializing a tree)
- **In-order** (`Left → Root → Right`): `4, 2, 5, 1, 3, 6` (produces **sorted order** on a BST!)
- **Post-order** (`Left → Right → Root`): `4, 5, 2, 6, 3, 1` (great for deleting a tree or computing heights)
- **Level-order / BFS** (row by row with a queue): `1, 2, 3, 4, 5, 6`

```typescript
class TreeNode {
  constructor(
    public val: number,
    public left: TreeNode | null = null,
    public right: TreeNode | null = null
  ) {}
}

function inorder(root: TreeNode | null, out: number[] = []): number[] {
  if (!root) return out;
  inorder(root.left, out);
  out.push(root.val);
  inorder(root.right, out);
  return out;
}

function levelOrder(root: TreeNode | null): number[][] {
  if (!root) return [];
  const res: number[][] = [];
  const queue: TreeNode[] = [root];
  let head = 0; // O(1) dequeue pointer!
  while (head < queue.length) {
    const levelSize = queue.length - head;
    const level: number[] = [];
    for (let i = 0; i < levelSize; i++) {
      const node = queue[head++];
      level.push(node.val);
      if (node.left) queue.push(node.left);
      if (node.right) queue.push(node.right);
    }
    res.push(level);
  }
  return res;
}
```

---

## 3.2 Binary Search Trees (BST)

**BST Invariant:** For every node `x`, *every* value in `x.left` is `< x.val`, and *every* value in `x.right` is `> x.val`.

- Search, insert, and delete take **`O(h)`** where `h` is the tree height.
- Balanced tree: `h = O(log n)` → blazing fast.
- **Degenerate tree trap:** Inserting already-sorted numbers `1, 2, 3, 4, 5` produces a linked list (`h = O(n)`). Production databases solve this with self-balancing trees (AVL, Red-Black, B-Trees).

```typescript
function bstInsert(root: TreeNode | null, val: number): TreeNode {
  if (!root) return new TreeNode(val);
  if (val < root.val) root.left = bstInsert(root.left, val);
  else if (val > root.val) root.right = bstInsert(root.right, val);
  return root;
}
```

**Deleting from a BST has 3 cases:**
1. **Leaf node:** remove it (`return null`).
2. **One child:** replace it with its only child.
3. **Two children:** replace its value with its **in-order successor** (smallest node in the right subtree), then delete that successor from the right subtree.

---

## 3.3 Heaps / Priority Queue from Scratch

### Analogy: Emergency Room Triage
Patients don't leave in arrival order (Queue) — the **most critical** patient is always treated next. A **Min-Heap** keeps the *smallest* value at index `0` in `O(1)` peek, `O(log n)` push, and `O(log n)` pop!

### Complete Binary Tree Packed in an Array
```text
Tree view:              Array view:
        1               index: 0  1  2  3  4  5
       / \              value:[1, 3, 5, 7, 9, 6]
      3   5
     / \ /              Parent of i  = Math.floor((i - 1) / 2)
    7  9 6              Left child   = 2 * i + 1
                        Right child  = 2 * i + 2
```

```typescript
class MinHeap<T> {
  private heap: T[] = [];
  constructor(private compare: (a: T, b: T) => number) {}

  get size(): number {
    return this.heap.length;
  }
  peek(): T | undefined {
    return this.heap[0];
  }

  push(val: T): void {
    this.heap.push(val);
    this.siftUp(this.heap.length - 1);
  }

  pop(): T | undefined {
    if (this.heap.length === 0) return undefined;
    const top = this.heap[0];
    const last = this.heap.pop()!;
    if (this.heap.length > 0) {
      this.heap[0] = last;
      this.siftDown(0);
    }
    return top;
  }

  private siftUp(i: number): void {
    while (i > 0) {
      const parent = Math.floor((i - 1) / 2);
      if (this.compare(this.heap[i], this.heap[parent]) >= 0) break;
      [this.heap[i], this.heap[parent]] = [this.heap[parent], this.heap[i]];
      i = parent;
    }
  }

  private siftDown(i: number): void {
    const n = this.heap.length;
    while (true) {
      let smallest = i;
      const left = 2 * i + 1;
      const right = 2 * i + 2;
      if (left < n && this.compare(this.heap[left], this.heap[smallest]) < 0) smallest = left;
      if (right < n && this.compare(this.heap[right], this.heap[smallest]) < 0) smallest = right;
      if (smallest === i) break;
      [this.heap[i], this.heap[smallest]] = [this.heap[smallest], this.heap[i]];
      i = smallest;
    }
  }
}
```

```python
# Python has heapq built in (min-heap by default; negate values for a max-heap!)
import heapq
pq = []
heapq.heappush(pq, 5)
heapq.heappush(pq, 1)
smallest = heapq.heappop(pq)  # -> 1
```

---

## 3.4 Tries (Prefix Tree) from Scratch

A **Trie** stores strings character-by-character so words with shared prefixes share the same path. Lookup time depends only on **word length `L`**, not on how many million words are stored!

```text
Words stored: "cat", "car", "dog"
        (root)
        /    \
       c      d
       |      |
       a      o
      / \     |
    t*   r*   g*    (* = isEndOfWord = true)
```

```typescript
class TrieNode {
  children = new Map<string, TrieNode>();
  isEnd = false;
}

class Trie {
  private root = new TrieNode();

  insert(word: string): void {
    let curr = this.root;
    for (const ch of word) {
      if (!curr.children.has(ch)) curr.children.set(ch, new TrieNode());
      curr = curr.children.get(ch)!;
    }
    curr.isEnd = true;
  }

  private findNode(prefix: string): TrieNode | null {
    let curr = this.root;
    for (const ch of prefix) {
      if (!curr.children.has(ch)) return null;
      curr = curr.children.get(ch)!;
    }
    return curr;
  }

  search(word: string): boolean {
    return this.findNode(word)?.isEnd === true;
  }

  startsWith(prefix: string): boolean {
    return this.findNode(prefix) !== null;
  }
}
```

---

## 3.5 Graph Representations

A graph `G = (V, E)` consists of **vertices (nodes)** and **edges (connections)** — directed or undirected, weighted or unweighted.

| Representation | Space | Check if edge `(u,v)` exists | Iterate neighbors of `u` | Best for |
| :--- | :--- | :--- | :--- | :--- |
| **Adjacency List** (`Map<node, node[]>`) | `O(V + E)` | `O(deg(u))` | `O(deg(u))` | **Sparse graphs (95% of interviews & real apps)** |
| **Adjacency Matrix** (`V x V` grid) | `O(V^2)` | `O(1)` | `O(V)` | Dense graphs, small `V`, Floyd-Warshall |

---

## 3.6 BFS vs DFS with Step-by-Step Trace

```text
Graph:  A -- B -- D
        |    |
        C -- E
```

- **BFS (Queue — ripples outward layer by layer):** Guarantees **shortest path in unweighted graphs**.
  - Starting at `A`: `queue=[A]`, visit `A` → enqueue `B, C` → visit `B` → enqueue `D, E` → visit `C` → visit `D` → visit `E`.
  - Order: **`A, B, C, D, E`**.
- **DFS (Stack / Recursion — dives deep down one branch before backtracking):** Great for **cycle detection, connected components, and topological sort**.
  - Starting at `A`: `A → B → D` (dead end, backtrack) `→ E → C`.
  - Order: **`A, B, D, E, C`**.

> **Golden Rule:** Always mark a node `visited` **when you enqueue it** (not when you dequeue it), or you will enqueue the same node multiple times and blow up memory/time!

```typescript
function bfsShortestPath(graph: Map<string, string[]>, start: string, target: string): number {
  const queue: [string, number][] = [[start, 0]];
  const visited = new Set([start]);
  let head = 0;
  while (head < queue.length) {
    const [node, dist] = queue[head++];
    if (node === target) return dist;
    for (const next of graph.get(node) ?? []) {
      if (!visited.has(next)) {
        visited.add(next);
        queue.push([next, dist + 1]);
      }
    }
  }
  return -1;
}
```

---

## 3.7 Topological Sort (Kahn's Algorithm)

**Use case:** Ordering tasks with prerequisites (build systems, course schedules, spreadsheet cells). Works only on a **DAG (Directed Acyclic Graph)**.

**Kahn's Algorithm (BFS by in-degree):**
1. Count each node's **in-degree** (number of incoming prerequisites).
2. Enqueue all nodes with `in-degree === 0`.
3. Pop a node, add it to `order`, and decrement the in-degree of all its neighbors. If a neighbor hits `0`, enqueue it.
4. **Cycle check:** If `order.length < numNodes`, there is a **cycle** (impossible to finish)!

```typescript
function topoSort(numNodes: number, edges: [number, number][]): number[] | null {
  const adj: number[][] = Array.from({ length: numNodes }, () => []);
  const inDegree = new Array(numNodes).fill(0);
  for (const [u, v] of edges) {
    adj[u].push(v);
    inDegree[v]++;
  }
  const queue: number[] = [];
  for (let i = 0; i < numNodes; i++) if (inDegree[i] === 0) queue.push(i);

  const order: number[] = [];
  let head = 0;
  while (head < queue.length) {
    const u = queue[head++];
    order.push(u);
    for (const v of adj[u]) {
      if (--inDegree[v] === 0) queue.push(v);
    }
  }
  return order.length === numNodes ? order : null;
}
```

---

## 3.8 Union-Find (Disjoint Set Union)

Tracks **connected components** dynamically in near-constant **`O(α(n)) ≈ O(1)`** time per operation using two tricks:
1. **Path Compression:** On `find(x)`, point `x` directly to the root.
2. **Union by Rank:** Always attach the shorter tree under the taller tree's root.

```text
Before path compression:       After find(3):
   0                              0
   |                           /  |  \
   1                          1   2   3
   |
   2
   |
   3
```

```typescript
class UnionFind {
  private parent: number[];
  private rank: number[];
  components: number;

  constructor(n: number) {
    this.parent = Array.from({ length: n }, (_, i) => i);
    this.rank = new Array(n).fill(0);
    this.components = n;
  }

  find(x: number): number {
    if (this.parent[x] !== x) {
      this.parent[x] = this.find(this.parent[x]); // path compression
    }
    return this.parent[x];
  }

  union(a: number, b: number): boolean {
    const ra = this.find(a), rb = this.find(b);
    if (ra === rb) return false; // already connected (adding this edge creates a cycle!)
    if (this.rank[ra] < this.rank[rb]) this.parent[ra] = rb;
    else if (this.rank[ra] > this.rank[rb]) this.parent[rb] = ra;
    else {
      this.parent[rb] = ra;
      this.rank[ra]++;
    }
    this.components--;
    return true;
  }
}
```

---

# Module 4: Advanced Algorithmic Paradigms

## 4.1 Two Pointers & Sliding Window Mastery

### Pattern A: Opposite-End Two Pointers (`O(n)`)
Used on **sorted arrays** or **palindromes**. Move `left` right or `right` left to shrink the search space without nested loops.

```typescript
function twoSumSorted(nums: number[], target: number): [number, number] | null {
  let l = 0, r = nums.length - 1;
  while (l < r) {
    const sum = nums[l] + nums[r];
    if (sum === target) return [l, r];
    if (sum < target) l++;
    else r--;
  }
  return null;
}
```

### Pattern B: Variable-Size Sliding Window (`O(n)`)
Use when asked for the **longest/shortest contiguous subarray or substring** satisfying a condition:
- **Expand `right`** to bring new elements into the window.
- **Shrink `left`** in a `while` loop whenever the window becomes invalid.

```typescript
// Longest substring without repeating characters
function lengthOfLongestSubstring(s: string): number {
  const seen = new Set<string>();
  let left = 0, best = 0;
  for (let right = 0; right < s.length; right++) {
    while (seen.has(s[right])) {
      seen.delete(s[left++]); // shrink until valid
    }
    seen.add(s[right]);
    best = Math.max(best, right - left + 1);
  }
  return best;
}
```

---

## 4.2 Backtracking (Decision Tree Template)

Backtracking is **DFS over a tree of choices**: **Choose → Explore → Unchoose**.

```text
Subsets of [1, 2]:
                  []
             /          \
        pick 1         skip 1
          [1]            []
        /     \        /    \
    pick 2  skip 2  pick 2 skip 2
    [1,2]    [1]     [2]    []
```

```typescript
function subsets(nums: number[]): number[][] {
  const res: number[][] = [];
  const path: number[] = [];

  function backtrack(start: number): void {
    res.push([...path]); // copy current path!
    for (let i = start; i < nums.length; i++) {
      path.push(nums[i]);    // 1. Choose
      backtrack(i + 1);      // 2. Explore
      path.pop();            // 3. Unchoose (restore state!)
    }
  }
  backtrack(0);
  return res;
}
```

---

## 4.3 Greedy Intuition & When It Fails

A **Greedy** algorithm makes the locally best choice at each step hoping it yields the globally best answer.
- **When Greedy works:** *Activity/Interval Selection* — always pick the meeting that **ends earliest**. That leaves the maximum time for remaining meetings (provably optimal).
- **When Greedy fails:** *Coin Change* with coins `[1, 3, 4]` and target `6`:
  - Greedy picks `4 + 1 + 1` = **3 coins**.
  - Optimal answer is `3 + 3` = **2 coins**!
  - Whenever a local choice can block a better global combo, reach for **Dynamic Programming**.

---

## 4.4 Dynamic Programming Step-by-Step

Dynamic Programming (DP) = **Recursion + Caching** (or building the table bottom-up). Always follow this exact 4-step ladder!

### Worked Example: House Robber
*Given non-negative house values `nums`, find the max money you can rob without robbing two adjacent houses.*

**Step 1: Pure Recursion (`O(2^n)`) — find the recurrence**
At house `i`, either *skip* it (`f(i-1)`) or *rob* it (`nums[i] + f(i-2)`).

```typescript
function robRec(nums: number[], i = nums.length - 1): number {
  if (i < 0) return 0;
  return Math.max(robRec(nums, i - 1), nums[i] + robRec(nums, i - 2));
}
```

**Step 2: Top-Down Memoization (`O(n)` time, `O(n)` space)**
```typescript
function robMemo(nums: number[], i = nums.length - 1, memo = new Map<number, number>()): number {
  if (i < 0) return 0;
  if (memo.has(i)) return memo.get(i)!;
  const ans = Math.max(robMemo(nums, i - 1, memo), nums[i] + robMemo(nums, i - 2, memo));
  memo.set(i, ans);
  return ans;
}
```

**Step 3: Bottom-Up Tabulation (`O(n)` time, `O(n)` space)**
```typescript
function robTab(nums: number[]): number {
  if (nums.length === 0) return 0;
  if (nums.length === 1) return nums[0];
  const dp = new Array(nums.length).fill(0);
  dp[0] = nums[0];
  dp[1] = Math.max(nums[0], nums[1]);
  for (let i = 2; i < nums.length; i++) {
    dp[i] = Math.max(dp[i - 1], nums[i] + dp[i - 2]);
  }
  return dp[nums.length - 1];
}
```

**Step 4: Space Optimization (`O(n)` time, `O(1)` space!)**
Since `dp[i]` only depends on the *last two* values:
```typescript
function robOptimal(nums: number[]): number {
  let prev2 = 0, prev1 = 0;
  for (const val of nums) {
    const curr = Math.max(prev1, val + prev2);
    prev2 = prev1;
    prev1 = curr;
  }
  return prev1;
}
```

---

## 4.5 Shortest Paths (Dijkstra, Bellman-Ford, Floyd-Warshall)

| Algorithm | Handles Negative Weights? | Time Complexity | Use Case |
| :--- | :--- | :--- | :--- |
| **BFS** | N/A (unweighted) | `O(V + E)` | Unweighted graphs / grids |
| **Dijkstra** | **No** | `O((V + E) log V)` | GPS, network routing (non-negative weights) |
| **Bellman-Ford** | **Yes** (+ detects negative cycles) | `O(V * E)` | Currency arbitrage, negative edge weights |
| **Floyd-Warshall** | **Yes** (no neg. cycles) | `O(V^3)` | All-pairs shortest paths on small graphs |

```typescript
// Dijkstra using our MinHeap from Module 3.3
function dijkstra(
  graph: Map<string, [string, number][]>,
  start: string
): Map<string, number> {
  const dist = new Map<string, number>([[start, 0]]);
  const pq = new MinHeap<[string, number]>((a, b) => a[1] - b[1]);
  pq.push([start, 0]);

  while (pq.size > 0) {
    const [u, d] = pq.pop()!;
    if (d > (dist.get(u) ?? Infinity)) continue; // skip stale heap entry!
    for (const [v, weight] of graph.get(u) ?? []) {
      const nd = d + weight;
      if (nd < (dist.get(v) ?? Infinity)) {
        dist.set(v, nd);
        pq.push([v, nd]);
      }
    }
  }
  return dist;
}
```

---

## 4.6 Bit Manipulation Tricks

| Goal | Expression | Example |
| :--- | :--- | :--- |
| Check even / odd | `(n & 1) === 0` | `6 & 1 === 0` (even) |
| Multiply / divide by 2 | `n << 1` / `n >> 1` | `5 << 1 === 10` |
| Clear lowest set bit | `n & (n - 1)` | `1100 & 1011 = 1000` |
| Is power of 2? | `n > 0 && (n & (n - 1)) === 0` | `8 -> true`, `6 -> false` |
| Find unique number (others appear twice) | XOR all numbers (`a ^ a = 0`, `a ^ 0 = a`) | `[4,1,2,1,2] -> 4` |

---

## 4.7 String Matching (KMP Intuition) & Intervals

### KMP (Knuth-Morris-Pratt) — Why Naive Matching Is Slow
When matching pattern `"ABABAC"` against text, a naive search restarts from index 0 after every mismatch (`O(n * m)`). **KMP** precomputes an **LPS array** (Longest Proper Prefix which is also a Suffix). On a mismatch, the pattern slides forward using `lps[j - 1]` so the text pointer `i` **never moves backward** → **`O(n + m)`**.

```typescript
function buildLPS(pattern: string): number[] {
  const lps = new Array(pattern.length).fill(0);
  let len = 0, i = 1;
  while (i < pattern.length) {
    if (pattern[i] === pattern[len]) {
      lps[i++] = ++len;
    } else if (len > 0) {
      len = lps[len - 1];
    } else {
      lps[i++] = 0;
    }
  }
  return lps;
}
```

### Intervals Pattern (Merge Overlapping Intervals)
**Golden Rule for 90% of interval problems:** Sort by `start` time first! Two intervals `[a, b]` and `[c, d]` (with `a <= c`) overlap if and only if **`c <= b`**.

```typescript
function mergeIntervals(intervals: [number, number][]): [number, number][] {
  if (intervals.length === 0) return [];
  intervals.sort((a, b) => a[0] - b[0]);
  const merged: [number, number][] = [intervals[0]];
  for (let i = 1; i < intervals.length; i++) {
    const last = merged[merged.length - 1];
    if (intervals[i][0] <= last[1]) {
      last[1] = Math.max(last[1], intervals[i][1]); // extend end
    } else {
      merged.push(intervals[i]);
    }
  }
  return merged;
}
```

---

# Module 5: 3 Progressive Build-From-Scratch Mini-Projects

## Project 1: LRU Cache with TTL (Hash Map + Doubly Linked List)

**Real-world use:** Redis, CDN edge caches, browser caches. Evicts the **Least Recently Used** key when full, and automatically ignores entries older than their **TTL (Time To Live)**.
- `get(key)` and `put(key, value, ttlMs)` are both **`O(1)`**!

```text
Hash Map: key -> DLLNode pointer
Doubly Linked List (sentinel head <-> most recent ... least recent <-> sentinel tail)
```

```typescript
class CacheNode<K, V> {
  prev: CacheNode<K, V> | null = null;
  next: CacheNode<K, V> | null = null;
  constructor(public key: K, public value: V, public expiresAt: number) {}
}

class LRUCacheWithTTL<K, V> {
  private map = new Map<K, CacheNode<K, V>>();
  private head = new CacheNode<K, V>(null as K, null as V, Infinity);
  private tail = new CacheNode<K, V>(null as K, null as V, Infinity);

  constructor(private capacity: number, private defaultTtlMs = 60_000) {
    this.head.next = this.tail;
    this.tail.prev = this.head;
  }

  private remove(node: CacheNode<K, V>): void {
    node.prev!.next = node.next;
    node.next!.prev = node.prev;
  }

  private insertFront(node: CacheNode<K, V>): void {
    node.next = this.head.next;
    node.prev = this.head;
    this.head.next!.prev = node;
    this.head.next = node;
  }

  get(key: K): V | undefined {
    const node = this.map.get(key);
    if (!node) return undefined;
    if (Date.now() > node.expiresAt) {
      this.remove(node);
      this.map.delete(key);
      return undefined;
    }
    this.remove(node);
    this.insertFront(node); // mark as most recently used
    return node.value;
  }

  put(key: K, value: V, ttlMs = this.defaultTtlMs): void {
    const expiresAt = Date.now() + ttlMs;
    const existing = this.map.get(key);
    if (existing) {
      existing.value = value;
      existing.expiresAt = expiresAt;
      this.remove(existing);
      this.insertFront(existing);
      return;
    }
    if (this.map.size >= this.capacity) {
      const lru = this.tail.prev!;
      this.remove(lru);
      this.map.delete(lru.key);
    }
    const node = new CacheNode(key, value, expiresAt);
    this.insertFront(node);
    this.map.set(key, node);
  }
}

// Demo:
const cache = new LRUCacheWithTTL<string, string>(2, 5000);
cache.put("a", "alpha");
cache.put("b", "beta");
cache.get("a");          // "alpha" (now "b" is LRU!)
cache.put("c", "gamma"); // evicts "b"
console.log(cache.get("b"), cache.get("c")); // undefined "gamma"
```

---

## Project 2: Autocomplete Engine (Trie + Frequency Ranking)

**Real-world use:** Search bars, IDE code completion, contact lookup. Walks the Trie to the prefix node in `O(L)`, collects matching words, and returns the **top `k` ranked by search frequency**.

```typescript
class RankedTrieNode {
  children = new Map<string, RankedTrieNode>();
  word: string | null = null;
  freq = 0;
}

class AutocompleteEngine {
  private root = new RankedTrieNode();

  recordSearch(term: string, count = 1): void {
    let curr = this.root;
    for (const ch of term.toLowerCase()) {
      if (!curr.children.has(ch)) curr.children.set(ch, new RankedTrieNode());
      curr = curr.children.get(ch)!;
    }
    curr.word = term;
    curr.freq += count;
  }

  suggest(prefix: string, k = 3): string[] {
    let curr = this.root;
    for (const ch of prefix.toLowerCase()) {
      if (!curr.children.has(ch)) return [];
      curr = curr.children.get(ch)!;
    }
    const matches: { word: string; freq: number }[] = [];
    const dfs = (node: RankedTrieNode) => {
      if (node.word !== null) matches.push({ word: node.word, freq: node.freq });
      for (const child of node.children.values()) dfs(child);
    };
    dfs(curr);
    matches.sort((a, b) => b.freq - a.freq || a.word.localeCompare(b.word));
    return matches.slice(0, k).map((m) => m.word);
  }
}

// Demo:
const engine = new AutocompleteEngine();
engine.recordSearch("react", 50);
engine.recordSearch("redux", 20);
engine.recordSearch("remix", 35);
engine.recordSearch("redis", 45);
console.log(engine.suggest("re", 3)); // ["react", "redis", "remix"]
```

---

## Project 3: Mini Route-Finder GPS (Dijkstra + Path Reconstruction)

**Real-world use:** Road navigation, packet routing, flight layover planners. Tracks a `prev` map during Dijkstra to reconstruct the **exact shortest path** and total distance/time.

```typescript
type Edge = { to: string; minutes: number };

class MiniGPS {
  private adj = new Map<string, Edge[]>();

  addRoad(from: string, to: string, minutes: number, bidirectional = true): void {
    if (!this.adj.has(from)) this.adj.set(from, []);
    this.adj.get(from)!.push({ to, minutes });
    if (bidirectional) {
      if (!this.adj.has(to)) this.adj.set(to, []);
      this.adj.get(to)!.push({ to: from, minutes });
    }
  }

  findFastestRoute(start: string, goal: string): { path: string[]; totalMinutes: number } | null {
    const dist = new Map<string, number>([[start, 0]]);
    const prev = new Map<string, string>();
    const pq = new MinHeap<[string, number]>((a, b) => a[1] - b[1]);
    pq.push([start, 0]);

    while (pq.size > 0) {
      const [u, d] = pq.pop()!;
      if (d > (dist.get(u) ?? Infinity)) continue;
      if (u === goal) break;
      for (const { to, minutes } of this.adj.get(u) ?? []) {
        const nd = d + minutes;
        if (nd < (dist.get(to) ?? Infinity)) {
          dist.set(to, nd);
          prev.set(to, u);
          pq.push([to, nd]);
        }
      }
    }
    if (!dist.has(goal)) return null;
    const path: string[] = [];
    let curr: string | undefined = goal;
    while (curr !== undefined) {
      path.push(curr);
      curr = prev.get(curr);
    }
    path.reverse();
    return { path, totalMinutes: dist.get(goal)! };
  }
}

// Demo:
const gps = new MiniGPS();
gps.addRoad("Home", "Bridge", 10);
gps.addRoad("Home", "Tunnel", 4);
gps.addRoad("Tunnel", "Downtown", 15);
gps.addRoad("Bridge", "Downtown", 5);
console.log(gps.findFastestRoute("Home", "Downtown"));
// { path: ["Home", "Bridge", "Downtown"], totalMinutes: 15 }
```

---

# Module 6: 10 Practice Exercises with Complete Solutions & Dry Runs

### Exercise 1 (Easy — Hash Map): Two Sum
Return indices of two numbers that add up to `target`.
- **Dry run:** `nums=[2,7,11,15], target=9`: `i=0 (val 2)` need `7`, store `{2:0}`; `i=1 (val 7)` need `2` → found `0`! Return `[0, 1]`.
- **Complexity:** `O(n)` time, `O(n)` space.
```typescript
function twoSum(nums: number[], target: number): [number, number] | null {
  const seen = new Map<number, number>();
  for (let i = 0; i < nums.length; i++) {
    const need = target - nums[i];
    if (seen.has(need)) return [seen.get(need)!, i];
    seen.set(nums[i], i);
  }
  return null;
}
```

### Exercise 2 (Easy — Two Pointers): Valid Palindrome
Check if string `s` reads the same forward/backward ignoring non-alphanumeric chars and case.
- **Dry run:** `"A man, a plan, a canal: Panama"` → `l` skips spaces/commas, matches `a==a`, `m==m`, ..., returns `true`.
- **Complexity:** `O(n)` time, `O(1)` space.
```typescript
function isPalindrome(s: string): boolean {
  const clean = (ch: string) => /[a-z0-9]/i.test(ch);
  let l = 0, r = s.length - 1;
  while (l < r) {
    while (l < r && !clean(s[l])) l++;
    while (l < r && !clean(s[r])) r--;
    if (s[l].toLowerCase() !== s[r].toLowerCase()) return false;
    l++; r--;
  }
  return true;
}
```

### Exercise 3 (Easy — Stack): Valid Parentheses
Return `true` if brackets `()[]{}` are properly closed and nested.
- **Dry run:** `"{[]}"` → push `{`, push `[`, see `]` pops `[` (match), see `}` pops `{` (match), stack empty → `true`.
- **Complexity:** `O(n)` time, `O(n)` space.
```typescript
function isValidParens(s: string): boolean {
  const pair: Record<string, string> = { ")": "(", "]": "[", "}": "{" };
  const stack: string[] = [];
  for (const ch of s) {
    if (ch in pair) {
      if (stack.pop() !== pair[ch]) return false;
    } else stack.push(ch);
  }
  return stack.length === 0;
}
```

### Exercise 4 (Easy — Linked List): Detect Cycle (Floyd's)
Return `true` if a linked list contains a loop.
- **Dry run:** `1 -> 2 -> 3 -> 2`: `(s=1,f=1)` → `(s=2,f=3)` → `(s=3,f=3)` match! Return `true`.
- **Complexity:** `O(n)` time, `O(1)` space.
```typescript
function hasCycle<T>(head: ListNode<T> | null): boolean {
  let slow = head, fast = head;
  while (fast && fast.next) {
    slow = slow!.next;
    fast = fast.next.next;
    if (slow === fast) return true;
  }
  return false;
}
```

### Exercise 5 (Medium — Binary Search): Search in Rotated Sorted Array
Find `target` in a sorted array rotated at some pivot (e.g., `[4,5,6,7,0,1,2]`).
- **Key insight:** At every `mid`, *at least one half* (`[lo..mid]` or `[mid..hi]`) is guaranteed sorted. Check if `target` lies inside the sorted half!
- **Dry run:** `[4,5,6,7,0,1,2], target=0`: `lo=0, hi=6, mid=3 (7)`. Left `[4..7]` sorted; `0` not in `[4..7]` → `lo=4`. Now `mid=5 (1)`, left `[0..1]` sorted; `0` in `[0..1]` → `hi=4`. Now `mid=4 (0)` → return `4`!
- **Complexity:** `O(log n)` time, `O(1)` space.
```typescript
function searchRotated(nums: number[], target: number): number {
  let lo = 0, hi = nums.length - 1;
  while (lo <= hi) {
    const mid = lo + Math.floor((hi - lo) / 2);
    if (nums[mid] === target) return mid;
    if (nums[lo] <= nums[mid]) {
      if (nums[lo] <= target && target < nums[mid]) hi = mid - 1;
      else lo = mid + 1;
    } else {
      if (nums[mid] < target && target <= nums[hi]) lo = mid + 1;
      else hi = mid - 1;
    }
  }
  return -1;
}
```

### Exercise 6 (Medium — Tree): Maximum Depth & Balanced Check
Compute max depth of a binary tree; return `-1` early if any subtree is unbalanced (`|left - right| > 1`).
- **Dry run:** Single leaf returns `1`; balanced 2-level tree returns `2`; skewed 3-node chain returns `-1`.
- **Complexity:** `O(n)` time, `O(h)` space.
```typescript
function isBalanced(root: TreeNode | null): boolean {
  function height(node: TreeNode | null): number {
    if (!node) return 0;
    const lh = height(node.left);
    if (lh === -1) return -1;
    const rh = height(node.right);
    if (rh === -1 || Math.abs(lh - rh) > 1) return -1;
    return 1 + Math.max(lh, rh);
  }
  return height(root) !== -1;
}
```

### Exercise 7 (Medium — Heap): Kth Largest Element in an Array
Keep a **Min-Heap of size `k`**. The root is always the `k`th largest seen so far!
- **Dry run:** `nums=[3,2,1,5,6,4], k=2`: heap evolves `[3]` → `[2,3]` → `[2,3]` (pop 1) → `[3,5]` → `[5,6]` → `[5,6]` (pop 4). Root = `5`.
- **Complexity:** `O(n log k)` time, `O(k)` space.
```typescript
function findKthLargest(nums: number[], k: number): number {
  const heap = new MinHeap<number>((a, b) => a - b);
  for (const n of nums) {
    heap.push(n);
    if (heap.size > k) heap.pop();
  }
  return heap.peek()!;
}
```

### Exercise 8 (Medium — Graph DFS/BFS): Number of Islands
Given a 2D grid of `"1"` (land) and `"0"` (water), count connected islands.
- **Dry run:** Scan row by row; on finding `"1"`, increment `count` and flood-fill its neighbors to `"0"` so it isn't recounted.
- **Complexity:** `O(R * C)` time, `O(R * C)` worst-case recursion stack.
```typescript
function numIslands(grid: string[][]): number {
  const R = grid.length, C = grid[0].length;
  let count = 0;
  function sink(r: number, c: number): void {
    if (r < 0 || c < 0 || r >= R || c >= C || grid[r][c] !== "1") return;
    grid[r][c] = "0";
    sink(r + 1, c); sink(r - 1, c); sink(r, c + 1); sink(r, c - 1);
  }
  for (let r = 0; r < R; r++) {
    for (let c = 0; c < C; c++) {
      if (grid[r][c] === "1") { count++; sink(r, c); }
    }
  }
  return count;
}
```

### Exercise 9 (Medium — Dynamic Programming): Coin Change (Min Coins)
Find the fewest coins needed to make `amount` (or `-1` if impossible).
- **Dry run:** `coins=[1,3,4], amount=6`: `dp = [0, 1, 2, 1, 1, 2, 2]` (`dp[6] = min(dp[5]+1, dp[3]+1, dp[2]+1) = 2`!).
- **Complexity:** `O(amount * coins.length)` time, `O(amount)` space.
```typescript
function coinChange(coins: number[], amount: number): number {
  const dp = new Array(amount + 1).fill(Infinity);
  dp[0] = 0;
  for (let a = 1; a <= amount; a++) {
    for (const c of coins) {
      if (a - c >= 0) dp[a] = Math.min(dp[a], dp[a - c] + 1);
    }
  }
  return dp[amount] === Infinity ? -1 : dp[amount];
}
```

### Exercise 10 (Medium — Intervals): Minimum Meeting Rooms Needed
Given meeting intervals `[start, end]`, find the peak number of concurrent rooms.
- **Key insight (Sweep Line):** Track `+1` at every `start` and `-1` at every `end` (process `-1` before `+1` on ties). Track running max!
- **Dry run:** `[[0,30],[5,10],[15,20]]` → events `(0,+1), (5,+1), (10,-1), (15,+1), (20,-1), (30,-1)` → running rooms `1,2,1,2,1,0` → max = `2`.
- **Complexity:** `O(n log n)` time, `O(n)` space.
```typescript
function minMeetingRooms(intervals: [number, number][]): number {
  const events: [number, number][] = [];
  for (const [s, e] of intervals) {
    events.push([s, 1], [e, -1]);
  }
  events.sort((a, b) => a[0] - b[0] || a[1] - b[1]); // ends before starts on tie
  let active = 0, peak = 0;
  for (const [, delta] of events) {
    active += delta;
    peak = Math.max(peak, active);
  }
  return peak;
}
```

---

# Module 7: Common Beginner Mistakes & Mastery Checklist

## Top 12 Common Beginner Mistakes (Save Yourself Hours)

1. **JS default `.sort()` on numbers** → always pass `(a, b) => a - b`.
2. **Using `array.shift()` in BFS loops** → it's `O(n)` per pop! Use a `head` index pointer in JS or `collections.deque.popleft()` in Python.
3. **Forgetting to mark `visited` on enqueue** → causes duplicate queue entries and TLE/MLE.
4. **Shallow-copy trap in 2D DP:** `new Array(R).fill(new Array(C).fill(0))` links every row to the *same* array! Always use `Array.from({ length: R }, () => new Array(C).fill(0))`.
5. **Forgetting to copy the path in Backtracking:** `res.push(path)` pushes a reference that ends up empty `[]`! Always write `res.push([...path])`.
6. **Binary search infinite loop:** mixing `while (lo < hi)` with `hi = mid - 1` or `mid` rounding toward `lo` when setting `lo = mid`. Stick to the two templates in Section 2.4.
7. **Mutating a `Set`/`Map` or array carelessly while iterating by index.**
8. **Missing the base case in recursion** → `Maximum call stack size exceeded`.
9. **Assuming Greedy always works** → test a tiny counterexample like coins `[1, 3, 4], target = 6` before committing.
10. **Building strings with `+=` in a tight loop** → push to an array and `.join("")` once at the end.
11. **Ignoring edge cases:** empty input `[]`/`""`, single element `[1]`, all duplicates `[2,2,2]`, negative numbers, integer overflow.
12. **Skipping the dry run:** always hand-trace a 3-element input *before* submitting code!

---

## Self-Assessment Mastery Checklist

### Level 1: Beginner
- [ ] I can compute time & space complexity for any loop or recursive function.
- [ ] I can draw the call stack frames for a recursive function without guessing.
- [ ] I understand dynamic array resizing and why string concatenation in a loop is `O(n^2)`.

### Level 2: Core Data Structures
- [ ] I can explain hash collisions, chaining vs. open addressing, and load factor resizing.
- [ ] I can reverse a singly linked list in-place in `O(1)` space without dropping nodes.
- [ ] I can implement a monotonic stack for "Next Greater Element" in `O(n)`.
- [ ] I can write exact-match and lower-bound binary search bug-free on the first try.
- [ ] I know the Big-O and stability trade-offs between Merge, Quick, Insertion, and Counting sort.

### Level 3: Intermediate Trees, Heaps & Graphs
- [ ] I can trace Pre/In/Post/Level-order traversals on any binary tree.
- [ ] I can implement a `MinHeap` from scratch using array index math.
- [ ] I can implement a `Trie` and explain why prefix lookup is `O(L)`.
- [ ] I know when to use BFS vs. DFS, Kahn's Topological Sort, and Union-Find.

### Level 4: Advanced & Mastery
- [ ] I can solve sliding window and two-pointer problems in one pass.
- [ ] I can write backtracking using `choose → explore → unchoose`.
- [ ] I can evolve a DP problem from **Recursion → Memoization → Tabulation → Space Optimization**.
- [ ] I can build an LRU Cache with TTL, a ranked Autocomplete Engine, and Dijkstra with path reconstruction from scratch.

---

## What to Do Next
1. Re-implement each data structure in Modules 2–3 **from a blank file** once without peeking.
2. Open `19_DSA_and_Coding_Questions_Bank.md` and solve **2 problems per day** using spaced repetition (re-solve any missed problem after 3 days, then 7 days).
3. Whenever you get stuck, name the **pattern first** (Window? Binary Search? Heap? Graph? DP?) before writing a single line of code.

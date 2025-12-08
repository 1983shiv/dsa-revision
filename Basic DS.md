# Data Structure

A **data structure** is an organized way of storing and managing data so it can be accessed and used efficiently.

---

# ⭐ **1. Arrays**

An **array** is useful because it stores multiple values in a single structure with fast, constant-time access using indices.

* Collection of elements stored in contiguous memory
* Fast access using index
* Example: `[10, 20, 30]`

**Used for:** searching, sorting, sliding window, intervals

---

# ⭐ **2. Linked Lists**

A **linked list** is useful because it allows efficient insertions and deletions without shifting elements.


* Nodes connected through pointers
* Each node contains `value + next pointer`
* Types: singly, doubly, circular

**Used for:** dynamic memory, queues, stacks, pointer-based problems

---

# ⭐ **3. Stacks**

A **stack** is useful because it manages data in a last-in, first-out (LIFO) order, ideal for undo operations, recursion, and expression evaluation.

* LIFO (Last In, First Out) structure
* Operations: `push`, `pop`, `peek`

**Used for:**
✔ Undo/redo,
✔ Expression evaluation,
✔ DFS,
✔ Balanced parentheses,
✔ Backtracking

---

# ⭐ **4. Queues**

A **queue** is useful because it processes data in a first-in, first-out (FIFO) order, ideal for scheduling and task processing.

* FIFO (First In, First Out) structure
* Operations: `enqueue`, `dequeue`

**Used for:**
✔ BFS
✔ Scheduling
✔ Producer–consumer problems

---

# ⭐ **5. Hash Tables (Hash Map / Dictionary)**

A **hash map (dictionary)** is useful because it provides fast, constant-time access to data using key-value pairs.

* Store key–value pairs
* Fast lookup on average O(1)

**Used for:**
✔ Frequency counting
✔ Caches
✔ Fast searching
✔ Removing duplicates

---

# ⭐ **6. Trees**

A **tree** is useful because it organizes data hierarchically, enabling efficient searching, insertion, and representation of relationships.

* Hierarchical structure
* Special types:

  * Binary Tree
  * Binary Search Tree (BST)
  * AVL / Red-Black Tree (advanced)

**Used for:**
✔ Searching
✔ Hierarchical data
✔ Parsing expressions

---

# ⭐ **7. Graphs**

A **graph** is useful because it models relationships between entities, enabling solutions for networks, paths, and connectivity problems.

* Nodes (vertices) connected by edges
* Directed/undirected

**Used for:**
✔ Social networks
✔ Maps, routing
✔ Cycles, connectivity
✔ BFS/DFS problems

---

# ⭐ **8. Heaps (Priority Queue)**

A **heap (priority queue)** is useful because it efficiently retrieves the highest or lowest priority element in logarithmic time.

* Special tree-based structure
* Max-heap / Min-heap

**Used for:**
✔ Top K problems
✔ Scheduling
✔ Dijkstra’s algorithm

---

# ⭐ **9. Sets**

A **set** is useful because it stores unique elements and allows fast membership testing.

* Store **unique** elements only
* Fast membership testing

**Used for:**
✔ Removing duplicates
✔ Tracking visited elements

---

# ⭐ **10. Tries (Basic Prefix Tree)**

A **trie (prefix tree)** is useful because it enables fast retrieval of strings and efficient prefix-based searches.

* Tree for storing strings by prefix
* Useful for autocomplete / spell check

---

# 🎯 **If you're starting DSA, begin with these 5 first:**

1. Arrays
2. Strings
3. Hash Maps
4. Stacks & Queues
5. Linked Lists

Then move to: Trees → Graphs → Heap → Advanced DS.

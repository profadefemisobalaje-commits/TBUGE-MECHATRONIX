# Glossary

**A\*** — a shortest-path search that uses a distance estimate to explore toward the goal. Correct when the estimate never overstates the true cost.

**Adjacency list** — a graph stored as a list of neighbours per node. Memory is proportional to the number of edges.

**Adjacency matrix** — a graph stored as a two-dimensional array of weights, one cell per ordered pair of nodes.

**Allocation** — the act of reserving memory at run time, and the operation whose failure makes a heap-based structure unreliable.

**Amortised cost** — the average cost of an operation over a long sequence, used when occasional operations are expensive and most are cheap.

**Arena** — a block of memory handed out linearly and reset all at once. Nothing is freed individually, so nothing can fragment.

**Array** — a contiguous block of elements of one type, addressed by index in constant time.

**Asymptotic** — describing how cost grows as the input grows, ignoring constant factors and small inputs.

**AVL tree** — a balanced search tree that keeps the heights of sibling subtrees within one.

**Balanced tree** — a search tree that maintains a logarithmic height by rearranging nodes after changes.

**Base case** — the condition that stops a recursive function.

**Bellman-Ford** — a shortest-path algorithm that tolerates negative edge weights and costs nodes times edges.

**Big O** — notation for an upper bound on growth, as in O(n log n) for a merge sort.

**Binary search** — a search that halves a sorted interval at each step, costing about log2 n probes.

**Binary search tree** — a tree in which every left descendant is smaller and every right descendant larger than the node.

**Bitmask** — an integer used as a set of flags, one per bit.

**Breadth-first search** — traversal that expands in rings from the start, giving shortest paths counted in edges.

**B-tree** — a tree that stores many keys per node, sized so that one node fills a disk block.

**Bucket** — a slot in a hash table, or a range of values in a bucket sort.

**Cache** — small fast memory between the processor and main memory. A hit costs nanoseconds; a miss costs tens.

**Cache line** — the block of memory, typically 64 bytes, moved into cache as a unit.

**Capacity** — the number of elements a container can hold without growing.

**Chaining** — resolving hash collisions by keeping a list at each slot.

**Clustering** — the grouping of occupied slots that makes open addressing slow as the table fills.

**Collision** — two different keys hashing to the same index.

**Comparison sort** — any sort that learns the order only by comparing pairs, and therefore needs at least n log n comparisons.

**Complexity** — the growth of a resource, usually time or memory, with input size.

**Constant time** — cost independent of input size, written O(1).

**Counting sort** — a sort over small integer keys that counts occurrences instead of comparing.

**Cycle** — a path in a graph that returns to its starting node. A dependency cycle makes an ordering impossible.

**Data structure** — an arrangement of data in memory that makes some operations cheap and others expensive.

**Dense graph** — a graph with close to the maximum possible number of edges.

**Depth-first search** — traversal that follows one branch as far as it goes before backtracking.

**Deque** — a double-ended queue, with insertion and removal at both ends.

**Dijkstra's algorithm** — a shortest-path search for non-negative weights that grows a settled set out from the start.

**Directed graph** — a graph whose edges have a direction.

**Dynamic array** — an array that grows by allocating a larger block and copying, usually doubling.

**Edge** — a connection between two nodes in a graph.

**External fragmentation** — free memory split into pieces too small to satisfy a request, though the total is sufficient.

**FIFO** — first in, first out, the discipline of a queue.

**Fixed capacity** — a container whose maximum size is decided at compile time and never exceeded.

**Free store** — the region of memory managed by an allocator, also called the heap, and not to be confused with the heap data structure.

**Graph** — a set of nodes and the edges between them.

**Hash function** — a function that maps a key to an index, fast, deterministic and evenly spread.

**Hash table** — a structure that stores values at the index computed from their keys, giving constant-time lookup at moderate load.

**Head** — the position of the newest element in a queue or ring buffer.

**Heap** — a tree in which every parent is smaller (or larger) than its children, stored in an array, giving constant-time access to the minimum.

**Heap property** — the ordering rule that every parent compares smaller than its children.

**Immutable** — unable to be changed after creation, which removes a class of aliasing bugs.

**Index** — a position within an array, or a structure that speeds up lookup by a key.

**In-order traversal** — visiting left subtree, node, then right subtree, which yields sorted keys.

**Insertion sort** — a sort that slides each element back into its place. Quadratic overall, excellent on small or nearly sorted data.

**Internal fragmentation** — unused space inside an allocated block.

**Interpolation search** — a search that guesses the position from the value, fast on uniformly distributed data.

**Interval tree** — a search tree that also records the maximum end point in each subtree, used for range queries over intervals.

**Invariant** — a statement about a structure that is always true, and that every operation must preserve.

**Iterator** — an object that walks a container, defining the order in which elements are visited.

**Key** — the part of a record used to identify it or to order it.

**LIFO** — last in, first out, the discipline of a stack.

**Linear scan** — checking elements one by one. Optimal for small collections, and the baseline against which clever structures are measured.

**Linked list** — a sequence of separately allocated nodes joined by pointers.

**Load factor** — entries divided by slots in a hash table. Above about 0.7, performance degrades sharply.

**Logarithmic** — cost proportional to the logarithm of input size, so ten steps for a thousand items.

**Map** — a structure associating keys with values.

**Memoisation** — caching the results of a computation so that repeated calls are cheap.

**Merge sort** — a stable sort that splits, sorts and merges, always costing n log n and needing extra memory.

**Node** — an element of a tree or graph.

**Open addressing** — resolving collisions by probing forward to the next free slot.

**Overflow** — the condition in which a container is full and cannot accept another element.

**Pool** — a set of fixed-size blocks reserved in advance and handed out on demand.

**Priority queue** — a container that returns the most important element first, usually implemented as a heap.

**Probing** — the sequence of slots examined when resolving a collision.

**Queue** — a container with first-in, first-out access.

**Quicksort** — a sort that partitions around a pivot. Fastest in practice, with a quadratic worst case.

**Rehashing** — allocating a larger table and reinserting every key, done when the load factor is exceeded.

**Recursion** — a function that calls itself on a smaller instance of the same problem.

**Ring buffer** — a fixed array used circularly, so that new data overwrites the oldest.

**Root** — the top node of a tree.

**Rotation** — a local rearrangement of three nodes that restores balance in a tree.

**Sentinel** — a value marking a boundary, such as the end of a list, so that the inner loop needs no special case.

**Sift down** — moving an element toward the leaves of a heap to restore the heap property.

**Sift up** — moving an element toward the root of a heap.

**Sparse graph** — a graph whose edges are close in number to its nodes.

**Stable sort** — a sort that preserves the relative order of equal elements.

**Stack** — a container with last-in, first-out access, and also the region of memory used by function calls.

**Struct** — a record grouping named fields of different types.

**Tail** — the position of the oldest element in a queue.

**Topological sort** — an ordering of the nodes of a directed graph such that every edge points forward.

**Tree** — a connected graph with no cycles, usually with one root.

**Underflow** — the condition of removing from an empty container.

**Weighted graph** — a graph whose edges carry a cost.

**Worst case** — the most expensive input for an algorithm, and the only figure that can be relied on when a deadline must be met.

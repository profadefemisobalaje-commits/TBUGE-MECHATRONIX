# Arrays, Lists and Strings

A motion controller began to stutter once per second. The scan of the position log grew with time: a new entry was appended each cycle, and the append called a function that reserved a little more room. After four hours the log held half a million entries, and once a second the reservation moved the whole thing to a larger block of memory.

Copying half a million entries takes about a millisecond. On a machine with a four-millisecond cycle it is survivable; on one with a one-millisecond cycle it is a missed deadline, once per second, forever.

The bug was a growth policy. It is worth understanding because arrays, lists and strings are where most of a program's memory behaviour is decided, and the decisions are usually invisible.

## The Array

An array is a contiguous block of memory divided into equal pieces. Element i begins at the start plus i times the element size, so finding it costs one multiplication and one addition — a handful of nanoseconds, no matter how large the array.

That single fact explains the array's virtues.

Scanning is fast, because the processor reads a cache line of 64 bytes at a time — sixteen four-byte integers — and each fetch pays for the next fifteen elements.

It is compact. A million four-byte numbers are 4 megabytes and nothing else.

It is predictable. There is no pointer to chase, no allocation, no branch that depends on history.

Its costs are equally clear. Inserting in the middle requires moving everything after the insertion point. Searching for a value in an unsorted array requires looking at every element. And the array's size is fixed at allocation unless the language hides a reallocation behind a friendly interface — which is exactly what happened in the opening story.

| Operation | Cost | Why |
|---|---|---|
| Index access | 1–2 ns | Arithmetic plus cache |
| Scan | 0.5–4 ns per element | Sequential, cached |
| Insert at end (room available) | 1 ns | One store |
| Insert at end (no room) | Copies everything | Reallocation |
| Insert in middle | Moves the tail | 4 bytes per element |
| Delete in middle | Moves the tail | 4 bytes per element |

## Amortised Growth

A growable array does not grow by one element; it grows by a factor, usually 1.5 or 2. When the capacity is exhausted, it allocates a new block, copies, and frees the old one.

With doubling, appending a million elements causes about twenty reallocations, and the total copying is about two million elements — twice the final size. That is the meaning of **amortised** constant time: a few operations are expensive, and the average is small.

Two consequences that are worth knowing in a control system.

The first is the one in the opening story: the expensive operation exists, and it will happen at a predictable time if the growth is predictable. Logging structures should be pre-sized or fixed-size, not grown.

The second is memory. A vector with a million elements and a capacity of two million holds a million elements' worth of unused space, which may be unacceptable on a controller with 64 megabytes.

| Capacity | Elements appended | Reallocations | Total copies |
|---|---|---|---|
| Grows by 1 | 10,000 | 10,000 | 50 million |
| Doubles | 10,000 | 14 | about 20,000 |
| Pre-sized | 10,000 | 0 | 0 |

## The Linked List

A linked list is a chain of separately allocated nodes, each holding a value and a pointer to the next.

Its virtues are the mirror image of the array's. Insertion and deletion are constant time *if you already hold a pointer to the node before the insertion point*, because nothing moves. Concatenation is constant time. A list can grow without any copying.

Its costs are the reason it is used far less than textbooks suggest. Finding the nth element requires walking n nodes. Every node is a separate allocation, so the nodes are scattered in memory and each step is a likely cache miss — 100 nanoseconds rather than 1. And every node carries a pointer, which on a 64-bit machine is eight bytes, so a list of small integers doubles or triples its memory.

| Structure | Scan 1M integers | Memory |
|---|---|---|
| Array | 4 ms | 4 MB |
| Linked list | 100+ ms | 12–16 MB |

Twenty-five times slower, for the same algorithm and the same number of comparisons. This is the single most useful fact about data structures on modern hardware, and it is the reason "linked lists are better for insertion" is advice that needs qualifying: they are better for insertion when the insertion point is already known and the list is small enough that the memory access pattern does not matter.

## Strings, Which Are Arrays With Rules

A string is an array of characters, usually with a length or a terminator, and usually immutable in the languages that are friendlier to beginners.

Immutability is the source of a classic performance bug: building a message by concatenation in a loop.

> result = ""
> for each part: result = result + part

Each addition creates a new string and copies the old one. After n additions the total copied is proportional to n^2. For a hundred parts of twenty bytes, that is 200 kilobytes of copying — nothing. For ten thousand parts, it is a gigabyte and the program appears to hang.

The repair is to collect the parts in a list and join once, or to use a buffer that grows. Both turn quadratic work into linear, and both require knowing that the problem exists.

| Operation | Cost |
|---|---|
| Compare two strings of length L | O(L), stops at first difference |
| Concatenate n strings naively | O(n^2) |
| Join n strings in a buffer | O(n) |
| Substring (copying) | O(length) |
| Substring (a view) | O(1), and a lifetime trap |

That last row deserves a warning. Many languages offer a substring that is a view into the original: constant time, and it keeps the entire original string alive as long as the view exists. Parsing a large document into ten thousand small field views can therefore retain the whole document in memory, which is a leak that looks like a mystery.

## Layout, and the Structure of Structs

The final decision is how to lay out records: an array of structures, or a structure of arrays.

> array of structures: [(x, y, z), (x, y, z), ...]
> structure of arrays: [x, x, x, ...], [y, y, y, ...], [z, z, z, ...]

The first is natural to write and good when the program uses all fields together. The second is natural for a program that processes one field at a time across many records — summing all x values, for instance — because each cache line then contains sixteen useful numbers instead of two.

A million three-dimensional points stored as structures of three floats occupy 12 megabytes, of which a scan of x uses one third of each cache line. Stored as three arrays, the same scan uses all of it.

| Layout | Good for | Bad for |
|---|---|---|
| Array of structures | Per-item processing | Column-wise scans |
| Structure of arrays | Vectorised scans | Random per-item access |

This is not a micro-optimisation to be deferred forever. It is the difference between a filter running at 30 hertz and at 200, and in a vision or signal-processing pipeline it is often the first thing to change.

## Two Dimensions, and the Order That Matters

Machine data often arrives as a grid: an image, a distance map, a table of samples against time. A grid is an array with the arithmetic of two indices folded into one, and the folding order decides the cost.

Stored row by row, the element at row r, column c sits at r × width + c. A traversal that walks along a row touches consecutive addresses, which the processor fetches in cache lines of about sixty-four bytes — sixteen floats at a time. A traversal that walks down a column touches addresses a whole row apart, and each touch is a new cache line.

Take a thousand by a thousand grid of four-byte values: four megabytes, larger than most caches. Walking it row by row touches four megabytes in order, which is about 62,500 cache lines. Walking it column by column touches the same four megabytes but in a pattern that revisits nothing useful; the cache line fetched for one element holds fifteen neighbours that will not be needed for another thousand accesses.

The arithmetic: a cache hit costs about one nanosecond, a miss about a hundred. A million accesses with a nine-in-ten miss rate cost roughly ninety milliseconds where the same million accesses in order cost four. That is a factor of twenty from an ordering decision, with no change to the algorithm.

| Layout | Element access | Consecutive walk | Cost for 1M accesses |
|---|---|---|---|
| Row-major | r × width + c | Along a row | About 4 ms |
| Row-major | r × width + c | Down a column | About 90 ms |
| Struct of arrays | One array per field | Over one field | About 4 ms |
| Array of structs | One record per item | Over one field | About 4 × slower |

The same reasoning explains a layout choice that looks like a matter of taste. A thousand particles, each with position and velocity, can be stored as an array of records — x, y, vx, vy together — or as four arrays, one per component. The first is easier to read. The second is faster when the code updates all the positions and touches no velocities, because it packs only the values it needs into each cache line, and it allows a vector instruction to work on four positions at once.

The rule: store together what is used together. The layout should follow the loop, not the diagram.

## Exercises

1. A growable array of 100,000 integers doubles from an initial capacity of 16. How many reallocations occur, and roughly how many elements are copied?
2. Estimate the time to scan 10 million integers in an array at 1 nanosecond per element, and in a linked list at 100 nanoseconds per node.
3. A log message is built by concatenating 5,000 parts of 10 bytes each. How much data is copied in total, and what is the alternative?
4. Explain why a substring view can keep an entire document in memory.
5. A vision loop sums the red channel of 2 million pixels. Which layout would you choose, and why?
6. A colleague proposes a linked list for a queue of 40 items updated 1,000 times per second. Is it a problem? What if the queue holds 400,000 items?

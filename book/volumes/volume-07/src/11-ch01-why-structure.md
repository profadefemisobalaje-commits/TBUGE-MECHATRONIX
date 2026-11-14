# Why Structure Matters

The cell had a four-millisecond cycle. It ran for a year, then a new product family arrived, and the recipe table grew from two hundred entries to fifty thousand. The cycle time became five milliseconds, then eight, and the machine started missing its timing deadline once or twice an hour.

The cause was three lines of code: a search through the recipe table, one entry at a time, comparing a string. With two hundred entries it averaged a hundred comparisons and cost almost nothing. With fifty thousand it averaged twenty-five thousand comparisons, and each one touched a different part of memory, because the table had grown past the processor's cache.

Nothing about the search was wrong. It was simply chosen when the numbers were small, and nobody re-chose it when the numbers changed.

## Three Currencies

Data structures are bought with three currencies, and every design decision is an exchange between them.

**Comparisons** — how many times the program must look at a piece of data to decide what to do. This is the currency of algorithm analysis, because it is independent of the machine and it grows predictably with the size of the problem.

**Bytes** — how much memory the structure occupies, including the hidden overhead of pointers, padding and capacity that has been reserved but not used.

**Microseconds** — how much time the work takes on a real processor, which is not proportional to comparisons, because memory is not uniform. A comparison between two values in the cache costs about a nanosecond; a comparison that requires fetching from main memory costs about a hundred.

The third currency is the one that decides whether a control loop meets its deadline, and it is the one that the first currency hides. A linked list and an array both take linear time to scan. One of them is often twenty times slower.

| Operation | Cache hit | Main memory | Disk | Network |
|---|---|---|---|---|
| Read a value | 1 ns | 100 ns | 100 µs | 500 µs |
| Compare strings | 5–50 ns | 100 ns | — | — |
| Lookup in a table | 5 ns | 120 ns | — | — |

The table is why the opening story happened. The search's *comparison count* grew by a factor of two hundred and fifty, but its *time* grew by more, because the larger table no longer fitted in cache.

## The Question Behind the Structure

Before choosing, ask what the program will do most often. Four questions cover most cases.

Will it look things up by a key? A hash table or a balanced tree.

Will it need the items in order? A sorted array or a tree, never a hash table.

Will it add and remove at the ends only, quickly? A queue, a stack, a ring buffer.

Will it need the smallest item repeatedly? A heap.

The answers are usually obvious, and the mistakes come from not asking. A program that stores events in a list and then sorts them every cycle is paying for a decision; a program that keeps the list sorted as it inserts is paying for a different one.

## What Each Structure Costs

| Structure | Lookup by key | Insert | Ordered scan | Memory per item |
|---|---|---|---|---|
| Unsorted array | O(n) | O(1) at end | Requires sort | 4–8 bytes |
| Sorted array | O(log n) | O(n) | O(n) | 4–8 bytes |
| Linked list | O(n) | O(1) with handle | O(n), slow | 8–16 bytes extra |
| Hash table | O(1) average | O(1) average | Not supported | 8–16 bytes extra |
| Balanced tree | O(log n) | O(log n) | O(n) | 24 bytes extra |
| Heap | O(n), O(1) for min | O(log n) | Not ordered | 4–8 bytes |

The table hides as much as it shows. "O(1) average" for a hash table means the expected number of comparisons, and a badly chosen hash function turns it into a linear scan. "O(log n)" for a tree assumes balance; an unbalanced tree built from sorted input is a linked list wearing a costume.

Even the memory column is misleading, because a hundred thousand separate nodes allocated at different times will be scattered across memory, and the scatter costs more than the bytes.

## The Cost of Changing Your Mind

Data structures are cheap to change at design time and expensive to change later, because the structure leaks into every function that touches the data.

The recipe table in the opening story was a list. Changing it to a hash map keyed on the recipe name would have touched perhaps a dozen functions — acceptable. Changing the same structure in a system where a thousand places iterate over it in order is a month of work, because the iteration order was never specified and something now depends on it.

The practical rule: choose for the access pattern you will have in three years, and say so in a comment. "This is a list because it has four elements and never will have more" is a decision with a date on it. Without the comment, the next engineer cannot tell whether the list is a choice or an oversight.

## A Worked Comparison

Take the task of finding whether a scanned serial number has been seen before, in a list of 50,000 scans.

Linear search through an array: on average 25,000 comparisons, each a string comparison of about twenty bytes. At 20 nanoseconds per comparison in cache, but with a miss every few comparisons, the realistic figure is about 1.5 milliseconds.

Hash lookup: compute a hash of the string (about 100 nanoseconds for twenty bytes), index a table, compare one or two candidates. Total under 300 nanoseconds.

That is a factor of five thousand, for a change of data structure and no change of logic.

| Method | Comparisons | Time per query | Fits in 1 ms cycle? |
|---|---|---|---|
| Linear scan, 50,000 items | 25,000 | 1.5 ms | No |
| Linear scan, sorted, early exit | ~2 | 0.1 µs | Yes, but only on a hit |
| Binary search, sorted array | 16 | 0.4 µs | Yes |
| Hash table | 1–2 | 0.3 µs | Yes |

The second row is worth a pause. An early exit changes the average case dramatically and the worst case not at all; a program that relies on it is fast until the day it meets a serial number that is not in the list, which is the case that matters.

## What the Numbers Look Like in Memory

The second currency is easier to compute than the first, and it is the one that decides whether a design fits on the hardware.

Suppose a machine keeps a million records of a hundred bytes each: a hundred megabytes. That is the data. Now suppose the program needs to answer "is this identifier present" for each incoming scan.

A hash table of the identifiers costs about sixteen bytes per entry — eight for the key, four for the record index, four for the slot's chain pointer — so sixteen megabytes, plus a small overhead. A sorted array of the same keys costs eight megabytes and answers with twenty probes.

A bitmap is cheaper still, when the identifier happens to be a small integer. A million flags as one bit each is 125 kilobytes, one eighth of a megabyte, and a lookup is one shift and one mask. Four million flags are half a megabyte. This is why digital input states, error codes and axis numbers are stored as bits: the arithmetic of the ratio is a factor of thirty-two against an array of integers, and a factor of a hundred and twenty-eight against an array of pointers.

| Representation | Memory for 1,000,000 items | Lookup |
|---|---|---|
| Bitmap of flags | 125 kB | One mask |
| Array of 4-byte indices | 4 MB | One index |
| Sorted array of 8-byte keys | 8 MB | 20 probes |
| Hash table, 8-byte key | 16 MB | 1 to 2 probes |
| Array of pointers to records | 8 MB | Two dereferences |
| Tree of nodes, 24 bytes each | 24 MB | 20 node visits |

The table is not an argument for bitmaps. It is an argument for knowing the numbers, because the difference between 125 kilobytes and 24 megabytes is the difference between a design that fits a microcontroller and one that needs a processor with an operating system.

Memory and time also interact, which the table hides. A hash table looks up in one probe, but each probe is a random access to a structure sixteen megabytes wide, and random access to memory costs about a hundred nanoseconds. A binary search over an eight-megabyte array makes twenty probes, but each is a cache miss for the first few levels and a cache hit thereafter. In practice the binary search is often the faster of the two for tables that do not fit in cache, which is exactly the opposite of what the operation counts say.

That is the recurring lesson of this book in one example: the count of operations is the first estimate, and the memory access pattern is the correction.

## Problems

1. A loop performs 10,000 comparisons, each hitting the cache. Estimate the time. Repeat with a structure that misses cache on half of them.
2. A program stores 200,000 events and, once per cycle, finds the oldest. Which structure would you choose, and why not a hash table?
3. Explain, in two sentences, why an algorithm with fewer comparisons can be slower.
4. A table holds 50,000 strings and grows by one entry per shift. Would you keep it sorted, hashed, or unsorted? Justify with the access pattern.
5. A colleague says a linked list is faster for insertion. Give one case where that is true and one where it is misleading.
6. Estimate the memory used by 10,000 tree nodes holding a four-byte key, a four-byte value and two pointers, and compare with the same data in an array.

# Heaps and Priority Queues

A real-time scheduler checked every task on every tick. With twelve tasks and a one-kilohertz tick, that was twelve thousand comparisons a second — nothing. Then the system grew to two hundred tasks, and the tick handler began to consume a fifth of the processor simply deciding what to do next.

The scheduler did not need to know the order of all tasks. It needed to know which one was next. That is a much smaller question, and there is a structure designed for exactly it.

## The Heap Property

A binary heap is a tree with one rule: every parent is smaller than its children. (Or larger, for a max-heap; the arithmetic is identical.)

Notice what the rule does not say. It says nothing about the left child versus the right child, or about nodes in different branches. A heap is not sorted, and scanning it in order is impossible without removing everything. What it guarantees is that the smallest element is at the root, and that is all a priority queue needs.

| Structure | Minimum | Sorted order | Insert | Memory |
|---|---|---|---|---|
| Unsorted array | O(n) | No | O(1) | Compact |
| Sorted array | O(1) | Yes | O(n) | Compact |
| Heap | O(1) | No | O(log n) | Compact |
| Balanced tree | O(log n) | Yes | O(log n) | Pointers |

The heap's advantage over the sorted array is insertion; over the tree, simplicity and memory. It is stored in a plain array with no pointers at all, which is why it is fast.

## An Array That Behaves Like a Tree

The heap's trick is to store the tree in an array and compute the relationships.

> parent of i = (i − 1) / 2
> left child of i = 2i + 1
> right child of i = 2i + 2

No pointers, no allocation, perfect cache behaviour. This is the reason a heap can hold a million entries in eight megabytes and still be quick.

## Inserting, by Hand

Start with the array [3, 8, 10, 15, 20, 30] and insert 4.

Place it at the end: [3, 8, 10, 15, 20, 30, 4], index 6.

Its parent is at index (6 − 1) / 2 = 2, which holds 10. Since 4 < 10, they swap: [3, 8, 4, 15, 20, 30, 10].

Now 4 is at index 2, and its parent is index 0, holding 3. Since 4 > 3, stop.

The array is a valid heap, and the insertion cost three comparisons — the height of the tree, which for a million entries would be twenty.

## Removing the Minimum

The root is the smallest. Remove it, put the last element in its place, and push it down.

From [3, 8, 4, 15, 20, 30, 10], remove 3 and move 10 to the root: [10, 8, 4, 15, 20, 30].

Compare 10 with its children, 8 and 4. The smaller is 4, so swap: [4, 8, 10, 15, 20, 30].

Now 10 is at index 2, with children 30 and nothing. 10 < 30, so stop.

Total cost: two comparisons per level, so about twice the height. For a thousand items, about twenty comparisons; for a million, about forty.

## Building a Heap From Nothing

Adding n items one at a time costs n log n. Building the heap in place, by pushing down from the middle of the array to the front, costs about 2n — because most nodes are near the bottom and need no work at all.

For a hundred thousand events loaded at start-up, that is the difference between 1.7 million comparisons and 200,000, which matters if the load happens inside a start-up deadline.

The distinction is worth remembering in general: the obvious way to build a structure is rarely the cheapest, and the cheapest way usually works from the bottom up.

## Where the Heap Appears in Machines

**Deadline scheduling.** Tasks in a priority queue keyed on next deadline; the tick handler pops the earliest. Two hundred tasks, one comparison at the root, a few on each reschedule.

**Event simulation.** The next event to process is the earliest in time; a heap gives it in constant time.

**Top-k selection.** To find the ten largest readings from a million, keep a heap of ten: each new reading is compared against the root, and most are rejected in one comparison.

**Dijkstra's algorithm**, which is the subject of a later chapter, is a loop around a priority queue.

**Timer wheels.** A refinement for scheduling many timers: buckets for coarse delays, a heap only for the nearest. Worth knowing when there are ten thousand timers and the heap's log n is still too much.

## What a Heap Cannot Do

It cannot find an arbitrary element efficiently. To change the priority of a task already in the heap — an event rescheduled, a deadline extended — the program must know where the element sits, which the heap does not record. The usual solutions are to store an index alongside the element, or to insert a new entry and ignore the stale one when it surfaces.

It cannot produce sorted output without removing everything, which costs n log n — the same as a sort, so if a full ordering is wanted, sort.

And it offers no range queries at all. "All the events between nine and ten" is a tree question, not a heap question.

| Question | Structure |
|---|---|
| What is next? | Heap |
| What is between A and B? | Tree |
| Where is this key? | Hash table |
| Everything, in order? | Sorted array or tree |

That table is the whole chapter compressed. Most data-structure mistakes are a question asked of a structure that was chosen for a different question.

## A Scheduler, Counted

The opening story deserves its arithmetic.

Two hundred tasks, each with a next-due time, and a tick handler that decides what to run.

Scanning: 200 comparisons per tick, at a thousand ticks per second, is 200,000 comparisons a second. If each comparison touches a task record and each record is a separate allocation, most of those comparisons miss cache; at a hundred nanoseconds each, 200,000 misses is twenty milliseconds a second, two per cent of the processor, spent on nothing.

A heap: the earliest deadline is at the root, one comparison. When that task runs and is rescheduled, its new deadline is pushed down the heap, about eight comparisons for two hundred elements, since log2 200 is 7.6. The cost per tick is roughly nine comparisons instead of two hundred, and nine cache-friendly touches of a contiguous array instead of two hundred scattered ones.

Two hundredths of the time, and it does not grow: four hundred tasks add one comparison.

| Tasks | Scan per tick | Heap per tick | Ratio |
|---|---|---|---|
| 20 | 20 | 5 | 4 |
| 200 | 200 | 9 | 22 |
| 2,000 | 2,000 | 12 | 160 |

The table shows why the crossover is early. A heap is barely worse than a scan for twenty items — five comparisons against twenty is four to one, but both are trivial — and it is overwhelmingly better at two thousand.

There is a reason to prefer the scan anyway, and it is worth stating: with a scan, every task is inspected every tick, so a task whose deadline has passed is noticed immediately. With a heap, a task that is late sits at the root, and the handler notices it when it pops it — which is the same moment, in a working scheduler. But a task that is *added* with a deadline already past enters the heap in log n steps and is found at the next pop. Neither arrangement is wrong; the heap is faster and the scan is simpler to prove. On a machine with two hundred tasks and a processor that is otherwise idle, either will do; on one with a thousand and a millisecond budget, only the heap will.

## Problems

1. Insert 7 into the heap [4, 9, 12, 20, 15, 30], showing the array after each swap.
2. Remove the minimum from [2, 5, 8, 9, 6, 12], showing each step.
3. A heap holds 1,000 items. How many comparisons does an insertion need, at most? How many does a removal need?
4. Explain why building a heap by pushing down from the middle is cheaper than inserting one at a time.
5. A scheduler must handle 500 tasks. Would you check all of them each tick, or use a heap? State the comparison counts for both.
6. Design a scheme to find the five highest torque readings in a shift of a million samples, using constant memory.

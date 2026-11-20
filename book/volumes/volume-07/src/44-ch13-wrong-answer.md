# When the Data Structure Is the Wrong Answer

A team spent six weeks building a spatial index for a warehouse robot. The index divided the floor into cells, tracked which cells each obstacle occupied, and answered proximity queries in logarithmic time. It was correct and well tested.

The robot carried a list of forty obstacles. A linear scan of forty entries, on modern hardware, takes about a hundred nanoseconds — comparable with the cost of calling the index. The six weeks bought nothing measurable, and they added a component that later had to be debugged when an obstacle's cell assignment drifted after a re-zeroing.

The team had optimised the second-most expensive thing in the system. The most expensive was a coordinate transform that ran four times per obstacle per cycle, which nobody had looked at because it was in the motion library.

## The First Question Is Not "Which Structure"

The order of questions that produces good decisions is:

1. How large is n, now and in the worst credible future?
2. How often does the operation run?
3. What does it cost now, measured?
4. What dominates the time?

Only after those four does the choice of structure matter, and often the answer is that the simple structure is fine.

The arithmetic from the first chapter is the discipline. A linear scan of forty items is forty comparisons; at a cycle rate of one kilohertz that is 40,000 comparisons a second, which on any processor from the last two decades is a fraction of a per cent. There is nothing to fix.

| n | Linear scan | Worth a better structure? |
|---|---|---|
| Up to 16 | 16 comparisons | No |
| 32 to 64 | Tens of comparisons | Only in a hot loop |
| Hundreds | Hundreds | Probably yes |
| Thousands and up | Too slow if hot | Yes |

The thresholds are not laws; they are a starting position. What matters is that a number is written down before a structure is chosen, and the number is compared against a measured cost.

## Four Ways a Structure Becomes the Wrong Answer

**It answers a question nobody asks.** The spatial index answered proximity queries, but the robot asked "is anything within this box", which is a rectangle overlap test over forty items. The structure was more general than the problem.

**It optimises the wrong operation.** A structure that makes lookup fast and insertion slow is a mistake in a system that inserts a thousand times for every lookup. The three currencies of time, memory and code should be spent on the operation that dominates.

**It adds a failure mode.** Every structure has states it can be in, and every state must be handled. The index's cell assignment could drift; a linear scan cannot drift. Complexity is not free even when it is fast.

**It fixes a problem that is not there.** The six weeks would have been better spent measuring. Almost every experienced engineer has a story of an optimisation that made a system slower and harder to read at the same time.

## The Summary of the Whole Book

Three currencies pay for every structure: time, memory, and the cost of being wrong. Six questions cover nearly all of the choices:

| Question | Structure |
|---|---|
| Where is this exact key? | Hash table |
| What is between A and B? | Balanced tree |
| What is next? | Heap |
| Everything, in order? | Sort, then array |
| Fewest steps, or cheapest route? | Breadth-first, then Dijkstra |
| What must happen before what? | Topological sort |

And three habits turn the table from knowledge into judgement.

Measure before choosing, so that the number is known rather than assumed.

Compute the cost at the size that will exist, not the size in the test data — the logarithms and the squares only separate at scale.

Write the invariant down, because the structure will outlive the person who chose it, and the invariant is what makes it safe to change.

## The Last Word: Structure Is a Decision

The first chapter said that choosing a structure is a decision about what the program will be able to do cheaply, and what it will find expensive for as long as it exists. Thirteen chapters later that is still the whole of it.

An array is a bet that the items belong together in memory. A hash table is a bet that keys are stable and order does not matter. A tree is a bet that the data changes and the order matters. A heap is a bet that only the extreme is needed. A ring buffer is a bet that the recent past is enough.

Each bet is paid for in memory, in time, and in the attention of whoever reads the code next. The engineer's job is to make the bet knowingly, write down the terms, and measure whether it was right.

## Working Notes

1. A cycle scans 200 items once per millisecond. Compute the comparisons per second and state whether a hash table is justified.
2. Give an example of a structure that is faster for lookup and slower for insertion, and say when that trade is wrong.
3. Name one failure mode that a linear scan does not have but a spatial index does.
4. Take the six questions in the table and write down one problem from your own work for each.
5. Estimate the cost of an optimisation you have made or seen made, before and after, and say whether it was measured.
6. Write, in two sentences, the bet that your current project's main data structure makes.

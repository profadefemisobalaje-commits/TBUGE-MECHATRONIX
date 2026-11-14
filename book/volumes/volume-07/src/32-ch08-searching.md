# Searching: Bounds, Predicates and the Off-by-One

A calibration table held 1,024 entries, sorted by voltage, and a routine looked up the entry for a measured value. It returned "not found" for a handful of values that were plainly in the table. The cause was a single line: the loop condition used `<` where it needed `≤`, so the search stopped one element short at the end of the array.

The bug had been present for months and appeared only for values in the last interval, which were rare. Nobody had looked up one of those values until a new sensor shifted the range.

## Binary Search, and Why It Is Hard

The algorithm is three lines long and most professional programmers cannot write it correctly on the first attempt. That is not a comment on programmers; it is a comment on the problem, which has more edge cases than it appears to.

The idea: keep an interval that is known to contain the answer, and halve it.

> lo = 0, hi = n − 1
> while lo ≤ hi:
>    mid = (lo + hi) / 2
>    if a[mid] == target: return mid
>    if a[mid] < target: lo = mid + 1
>    else: hi = mid − 1
> return not found

Trace it on [3, 7, 11, 18, 24, 31, 42, 56] looking for 42, indices 0 to 7.

> lo 0, hi 7, mid 3, a[3] = 18 < 42, so lo = 4
> lo 4, hi 7, mid 5, a[5] = 31 < 42, so lo = 6
> lo 6, hi 7, mid 6, a[6] = 42, found

Three probes for eight items; ten for a thousand; twenty for a million. That is the whole value of the technique.

## The Bounds Problem

Real lookups rarely want "any index where the value occurs". They want the **first** index at which a condition becomes true.

Three variants, all of which arise in engineering data:

**First occurrence.** A table of a hundred identical readings; which one is the earliest?

**Insertion point.** Where would this value go, if inserted while keeping order?

**Threshold crossing.** At which sample does the temperature first exceed 80 °C?

All three are the same search, written with a different invariant. The best formulation drops the early exit and maintains: *lo is the first index that might satisfy the predicate; hi is one past the last index that might*. Then:

> while lo < hi:
>    mid = lo + (hi − lo) / 2
>    if predicate(a[mid]): hi = mid
>    else: lo = mid + 1
> return lo

When the loop ends, lo equals hi equals the first index satisfying the predicate. No early exit means no missed boundary, and there is only one place to get the arithmetic wrong instead of three.

Written this way, the search also answers the insertion-point question for free: if no element satisfies the predicate, the answer is n, and that is where the value belongs.

## The Three Classic Bugs

**The overflow.** `(lo + hi) / 2` overflows when both are large. For arrays above a billion elements — or for signed integers near their limit in a language without bounds — the sum wraps and the index becomes negative. `lo + (hi − lo) / 2` never overflows and costs one extra subtraction.

**The off-by-one.** `lo = mid` instead of `lo = mid + 1` produces an infinite loop when the interval has two elements. `hi = mid` instead of `hi = mid − 1` does the same. Both are invisible in testing, because testing rarely hits the two-element case at the end of the range.

**Unsorted input.** Binary search on unsorted data returns a plausible wrong answer, or no answer, silently. If the data is loaded from a file, from a network, or from a colleague, the sort must be checked — or the search replaced by a linear scan, which is slower but honest.

| Bug | Symptom | Fix |
|---|---|---|
| Wrong mid | Crash on large arrays | lo + (hi − lo) / 2 |
| Missing +1 | Hang, or last interval missed | Careful invariant |
| Unsorted data | Wrong result, no error | Verify order at load |
| Off-by-one bound | Boundary case not found | Search first-true form |

## Searching Data That Is Not Sorted

Not every search needs a sort. Three alternatives.

**Linear scan**, when the array is small or the search happens once. For a hundred entries it is faster than the setup cost of anything clever.

**Hash lookup**, when the question is "where is this exact key" and order does not matter — the subject of the earlier chapter.

**Interpolation search**, when the data is uniformly distributed. Guess the position from the value: for a value v in a range from a[0] to a[n−1], probe at roughly n × (v − a[0]) / (a[n−1] − a[0]). On uniform data this takes about log log n probes — three for a million entries. On clustered data it degrades to linear, which is why it is a specialist tool.

Sensor calibration tables are often uniform, which makes interpolation search unusually well suited to them. A 1,024-entry table of evenly spaced voltages takes three probes instead of ten.

## Searching in Space and Time

Two extensions worth knowing by name.

**Searching a stream** — the data does not fit in memory, or has not all arrived. The technique is a bounded buffer and a running statistic, so the answer is approximate but the memory is fixed. Useful for detecting a threshold crossing in a continuous signal without storing the signal.

**Searching a space** — the "array" is a set of points in two or three dimensions and the question is "which points are near this one". A grid or a tree over space, not a binary search over an array, because there is no natural order in two dimensions.

## Searching for a Number, Not an Item

There is a class of problem where the thing being searched for is a value, and there is no array to search. It is still a binary search, and recognising it is worth a page.

The form: a function f takes a number x and returns yes or no, and the property is monotone — once it becomes yes, it stays yes as x increases. The question is the smallest x for which f says yes.

Example. A machine has a cycle time t between 0.5 and 8 milliseconds, and a requirement that no computation in the cycle exceeds eighty per cent of t. As t increases, the requirement becomes easier to satisfy, so the property "the cycle meets its deadline at t" is monotone. Find the smallest t that works.

There is no array. There is a range and a predicate, and the search is:

> lo = 0.5, hi = 8.0
> while hi − lo > 0.001:
>    mid = (lo + hi) / 2
>    if feasible(mid): hi = mid
>    else: lo = mid

Twenty iterations take the interval from 7.5 milliseconds to beneath a microsecond, since 7.5 / 2^20 is about seven microseconds, and twenty-three take it below one. Each iteration runs a feasibility analysis, so the cost is twenty analyses instead of a search across a fine grid of thousands.

The same form appears whenever a design parameter is chosen against a constraint: the smallest buffer that never overflows on a trace, the lowest speed that meets a throughput target, the largest gain that keeps a settling time inside the requirement, the shortest timeout that never fires falsely.

| Problem | Predicate | Range |
|---|---|---|
| Smallest cycle time | Deadlines met | 0.5 to 8 ms |
| Smallest buffer | No overflow on trace | 1 to 4,096 slots |
| Lowest speed | Throughput reached | 0 to rated |
| Largest gain | Settling time met | 0 to instability |
| Shortest timeout | No false trips | 1 to 500 ms |

Two cautions. The predicate must genuinely be monotone; if it is not, the search returns a boundary of something else and the answer looks plausible. And the predicate must be cheap enough to run twenty times — which it usually is, because it is a simulation or an analysis rather than a measurement on real hardware.

## Working Notes

1. Trace the binary search for 24 in [3, 7, 11, 18, 24, 31, 42, 56], counting probes.
2. How many probes does a binary search need for 4,096 entries? For a million?
3. State the predicate and the expected answer for: "the first sample where pressure exceeds 6 bar" in a sorted array of pressures.
4. Write the insertion point for the value 20 in the array above, and say how the first-true search returns it.
5. Explain how a search over unsorted data can produce a wrong answer without any error being raised, and how to prevent it.
6. A calibration table has 2,000 entries spaced evenly from 0.5 V to 4.5 V. Estimate the probes for an interpolation search, and say what assumption could break it.

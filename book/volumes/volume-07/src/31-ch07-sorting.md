# Sorting: The Cost of Putting Things in Order

A commissioning engineer had forty thousand lines of a machine log and wanted to know whether the torque spikes coincided with the speed changes. Sorting both series by timestamp took four seconds in the script she had written, and she ran it thirty times while adjusting the analysis. Two minutes of waiting, for a task whose arithmetic could have been done in a tenth of a second.

The script was not wrong. It used a sort whose cost grows with the square of the input, which is invisible at a hundred lines and ruinous at forty thousand.

## Counting Comparisons

Sorting by comparison has a floor. With n items there are n! possible orderings, and each comparison yields one bit, so at least log2(n!) comparisons are needed. By Stirling's approximation that is about n log2 n.

For forty thousand items: 40,000 × 15.3 ≈ 612,000 comparisons.

A quadratic sort — bubble, insertion, selection — needs about n^2/2 comparisons, which for forty thousand is 800 million. That is a factor of 1,300, and it is the whole difference between a tenth of a second and four seconds.

| Items | n^2 / 2 comparisons | n log2 n comparisons | Ratio |
|---|---|---|---|
| 100 | 5,000 | 664 | 8 |
| 1,000 | 500,000 | 9,966 | 50 |
| 10,000 | 50 million | 133,000 | 376 |
| 100,000 | 5,000 million | 1.66 million | 3,000 |

The lesson is not that quadratic sorts are bad — for eight items, insertion sort is faster than any clever alternative, because it has no overhead. The lesson is that the crossover happens early, around twenty or thirty items, and that a script written for a sample may be run on a log.

## The Sorts Worth Knowing

**Insertion sort.** Walk the array, take each item, and slide it back to its place. O(n^2), excellent constant factor, and the best choice for small arrays and for data that is nearly sorted already.

**Merge sort.** Split, sort each half, merge. O(n log n) always, stable, and needs a second array of the same size. The predictable cost makes it the safe choice where timing matters.

**Quicksort.** Partition around a pivot, recurse. O(n log n) average, O(n^2) worst, and in practice the fastest for arrays that fit in memory. The worst case is avoided by choosing the pivot well — median of three, or randomised.

**Heapsort.** Build a heap, repeatedly extract. O(n log n) always and in place, but it touches memory in a pattern that defeats caches, so it usually loses to quicksort.

**Counting and bucket sorts.** When keys are small integers, skip comparisons entirely: count occurrences, then write out in order. Sorting 70,000 samples that range over 0 to 1,023 takes one pass and one array of 1,024 counters.

That last one is not a curiosity in machine work. Sensor values, error codes, encoder counts within a turn, and digital input states are all small integers, and a counting sort over them costs microseconds where a comparison sort costs milliseconds.

## Stability, Which Is a Requirement in Disguise

A stable sort preserves the relative order of items that compare equal.

This matters when sorting by more than one key. To order a fault log by machine, and within each machine by time, sort by time first and then by machine with a stable sort. The second sort leaves the time order intact within each machine.

With an unstable sort the same procedure produces a plausible-looking report with the times scrambled inside each group. That is the sort of bug that survives review, because the output looks right.

| Sort | Worst case | Stable | Extra memory |
|---|---|---|---|
| Insertion | n^2 | Yes | None |
| Merge | n log n | Yes | n |
| Quicksort | n^2 | No | log n |
| Heapsort | n log n | No | None |
| Counting | n + k | Yes | k |

## Sorting as a Diagnostic

Before optimising anything, sort and look. A sorted list of cycle times shows the tail that the average hides. A sorted list of error codes shows which one dominates. A sorted list of message latencies shows whether the slow requests are rare or normal.

This is why sorting is the first tool in profiling: it converts a distribution into a shape you can see, and the shape usually answers the question.

The corollary is that sorting a million records to read the top ten is wasteful. A heap of ten does the job in one pass, as the last chapter showed. Sort when the whole order matters; select when only one end does.

## Sorting More Than Memory Holds

A log of four gigabytes will not fit in the eight megabytes of working memory available to the analysis program, and the sort must be done in stages.

The technique is an external merge. Read as much as fits — eight megabytes — sort it in memory, and write it to disk as a run. Four gigabytes divided by eight megabytes gives 500 runs. Then merge: open 500 files at once, or merge them in passes of fifty, taking the smallest available head at each step.

The arithmetic of the cost: reading and writing four gigabytes at a hundred megabytes a second is forty seconds each way, so the first pass costs eighty seconds. With 500 runs, a single merge pass would need all 500 open at once, which is usually impossible; merging fifty at a time takes two passes over the data, another 160 seconds. Total, about four minutes.

Compare with sorting in memory: 700 million items at n log n is 700 million × 29.4 ≈ 20 billion comparisons, but the disk time dominates by orders of magnitude, so the comparison count is not the number that matters.

The design decisions that follow from that:

**Make the runs as large as possible**, because the number of runs sets the merge depth. Twelve runs merge in one pass; five hundred will not.

**Merge in a single pass when you can**, by using a heap of 500 heads — the previous chapter's structure, in its most classical application besides Dijkstra.

**Avoid the sort altogether** when the answer is a summary. A histogram over the range, or a top-100 via a heap, reads the four gigabytes once and writes almost nothing.

That last point is the most useful in practice. Most questions asked of a large log — what is the distribution, what are the worst cases, how often does this happen — do not require the log in order.

| Approach | Passes over data | Time for 4 GB at 100 MB/s |
|---|---|---|
| In-memory sort, impossible | — | — |
| External merge, 12 runs | 2 | About 80 s |
| External merge, 500 runs | 4 | About 160 s |
| Histogram, one pass | 1 | About 40 s |
| Top-100 by heap | 1 | About 40 s |

## Things to Try

1. Time an insertion sort and a merge sort on 1,000 and 10,000 random numbers. Compute the ratios and compare with the table above.
2. Sort 10,000 log entries by time, then by severity with a stable sort, and check that the times remain ordered within each severity.
3. Count the comparisons made by a merge sort on eight items and compare with the theoretical minimum of log2(8!) ≈ 15.
4. Take a list of 50,000 sensor readings in the range 0 to 255 and sort with a counting sort. How does the time compare with a comparison sort?
5. Explain, with the arithmetic of the ratio, why a script that sorts in four seconds on 40,000 lines would take about seven minutes on 500,000.
6. Find the ten slowest requests in a million-line log without sorting the log, and state the memory you used.

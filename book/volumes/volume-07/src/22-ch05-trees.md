# Trees: Order, Balance and the Cost of Height

A furnace controller stored its recipes as a binary search tree keyed on temperature, and it looked up the recipe with the largest threshold below the measured value. This worked for two years. Then a new engineer added recipes in ascending order of temperature, because that is how the process table was laid out in the spreadsheet.

The tree became a straight line. Five hundred recipes, and the average lookup walked two hundred and fifty nodes instead of nine. The controller still worked; it simply spent four milliseconds per cycle on a lookup that should have taken microseconds, and the cycle was eight milliseconds long.

## The Idea of a Search Tree

A binary search tree is a set of nodes where every node has a key, and for every node:

everything in the left subtree has a smaller key, and everything in the right subtree has a larger one.

That invariant allows a search to discard half the remaining data at each step. To find 40 in a tree whose root is 50, go left; whose child is 30, go right; and so on.

The cost of a search is the tree's height, in the best case logarithmic. For a thousand keys that is about ten comparisons, and for a million about twenty. This is the property that makes trees the standard answer for ordered data.

| Keys | Balanced height | Comparisons per search | Degenerate height |
|---|---|---|---|
| 100 | 7 | 7 | 100 |
| 1,000 | 10 | 10 | 1,000 |
| 10,000 | 14 | 14 | 10,000 |
| 1,000,000 | 20 | 20 | 1,000,000 |

The last column is the trap. A tree's height depends on the order of insertion, and a sorted insertion order produces the worst possible tree — a linked list with two pointers per node.

## Balance, Which Is a Maintenance Contract

A balanced tree maintains the invariant that no path is more than about twice as long as any other. AVL trees do it by keeping the heights of the two subtrees within one; red-black trees by colouring nodes and enforcing rules about paths. Both guarantee a height of about 1.44 log2 n.

The cost is maintenance. Every insertion may require rotations — local rearrangements of three nodes — and the code is longer and subtler than a plain search tree. The benefit is the guarantee: a balanced tree's worst case is the same as its average case, which is what a control system wants.

For most engineering work the choice is made for you, by a standard library that provides a balanced map. The important part is knowing that a plain search tree is not the thing you probably want, and that sorted input into an unbalanced tree is a performance bug waiting for the right data.

## Traversal: The Reason to Keep Order

A tree can be walked in three useful orders, and the difference between them is the answer to different questions.

**In-order** visits left, then node, then right — producing the keys in sorted order. This is the traversal that makes a tree useful for reports, for range queries, and for anything that needs "all the items between A and B".

**Pre-order** visits node, then children — natural for copying a tree or serialising it.

**Post-order** visits children first — natural for evaluating an expression tree, where operands must be computed before the operator.

An in-order traversal of a thousand keys takes a thousand steps, which is why a sorted report from a tree is cheap while the same report from a hash table requires sorting first.

## Ranges, and the Question Trees Answer Best

The furnace problem is a range query: given a temperature, find the recipe whose interval contains it. Intervals do not sort well by their start, because a long interval starting early may cover a temperature that a later, shorter one begins after.

The standard structure is an **interval tree**: a search tree keyed on the start of each interval, with each node recording the maximum end point in its subtree. A search can then prune branches whose stored maximum ends before the query begins, which is the only way to avoid scanning everything.

The arithmetic of why this matters: with 500 recipes and a linear scan, a lookup costs 500 interval checks. With an interval tree it costs about nine node visits plus the number of matches, which is usually one. The difference is the difference between meeting an eight-millisecond cycle and missing it.

## Trees in Memory, and on Disk

A tree node in a typical language costs more than the data it holds: two child pointers of eight bytes each, plus allocation overhead, for a key of four. A million keys therefore occupy twenty-four megabytes or more, scattered across memory so that each node visit is likely to miss cache.

That is why trees are often replaced in performance-critical code by structures that store several keys per node, so that one cache line holds sixteen of them. The idea scales up to disks, where the same reasoning produces the B-tree: a node sized to a disk block, so that one read brings in hundreds of keys.

| Structure | Keys per node | Best for |
|---|---|---|
| Binary search tree | 1 | Teaching, small sets |
| Balanced binary tree | 1 | Ordered maps in memory |
| B-tree | 100s | Disks, databases |
| Sorted array | n | Static data, binary search |

The last row is worth remembering. If the data does not change after loading, a sorted array beats every tree: it is compact, cache-friendly, and binary search over it costs the same comparisons as a balanced tree search. Trees are for data that changes.

## Ordered Data on Disk

A million records in a file cannot be searched by a binary tree of one node per record, because each node visit is a seek and a rotation costs another. The arithmetic makes this plain: a balanced tree of a million keys has height twenty, so a search is twenty disk reads, and at ten milliseconds each that is a fifth of a second.

The fix is to make the node large. Choose a node of four kilobytes, one disk block, and let it hold 256 keys with 256 child pointers — eight bytes each, leaving room for the header. Now a million keys fit in a tree of height three: one read for the root, one for the level below, one for the leaf.

| Node size | Keys per node | Height for 1M keys | Reads per search |
|---|---|---|---|
| One key | 1 | 20 | 20 |
| 512 bytes | 32 | 4 | 4 |
| 4 kilobytes | 256 | 3 | 3 |
| 64 kilobytes | 4,096 | 2 | 2 |

Three reads instead of twenty is the whole reason databases are built around B-trees and their variants, and the reason the index is usually small enough to stay in cache while the data does not.

The same reasoning applies in memory, less dramatically. A node with 16 keys fits in a cache line and reduces the height by four, which is why high-fanout trees appear in performance-sensitive libraries even where the disk is not involved. The principle is the same one from the arrays chapter: pack what is used together, and fetch a whole cache line or disk block with every access.

## Working Notes

1. Insert 50, 30, 70, 20, 40, 60, 80 into an empty search tree and state the height. Now insert the same keys in ascending order and state the height.
2. A tree holds 10,000 keys and is balanced. How many comparisons does a search cost, and how does that change if the tree degenerates?
3. Write down the in-order traversal of the tree from question 1.
4. Explain why an in-order traversal of a search tree yields sorted output, in one sentence.
5. A program stores 200,000 timestamps and answers "how many events between 9:00 and 10:00". Which structure, and why not a hash table?
6. Estimate the memory used by 100,000 balanced tree nodes holding a four-byte key and two eight-byte pointers, and compare with a sorted array of the same keys.

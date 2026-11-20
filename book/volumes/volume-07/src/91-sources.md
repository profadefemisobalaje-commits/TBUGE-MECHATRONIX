# Sources and Further Reading

Data structures are an old subject, and the classics are still the best accounts of it. The list below is what to read, and roughly in what order.

**Knuth, D. E., *The Art of Computer Programming, Volume 3: Sorting and Searching*, second edition, Addison-Wesley, 1998.** Exhaustive, precise, and full of the derivations that most textbooks skip. Read the sections on sorting and on balanced trees when a claim needs checking.

**Cormen, T. H., Leiserson, C. E., Rivest, R. L. and Stein, C., *Introduction to Algorithms*, fourth edition, MIT Press, 2022.** The standard reference. Its proofs are worth reading once; its chapter on hash tables is the clearest treatment of the arithmetic of collisions.

**Sedgewick, R. and Wayne, K., *Algorithms*, fourth edition, Addison-Wesley, 2011.** The most practical of the big books, with implementations that are short enough to learn from and explanations that keep cost in view.

**Skiena, S. S., *The Algorithm Design Manual*, third edition, Springer, 2020.** Unusually good on choosing between structures, with a catalogue of problems and the technique each one wants. The war stories alone justify it.

**Bentley, J., *Programming Pearls*, second edition, Addison-Wesley, 1999.** Short chapters on real problems, several of which are about the cost of the wrong structure. The binary search chapter is the best few pages written on the subject.

**Hoare, C. A. R., "Quicksort", *The Computer Journal*, 1962.** The original paper, and a model of how to explain an algorithm.

**Williams, J. W. J., "Algorithm 232: Heapsort", *Communications of the ACM*, 1964.** The heap, described in three pages.

**Bayer, R. and McCreight, E., "Organization and Maintenance of Large Ordered Indices", *Acta Informatica*, 1972.** The B-tree, invented for disks and still the reason databases work.

**Bloom, B. H., "Space/Time Trade-offs in Hash Coding with Allowable Errors", *Communications of the ACM*, 1970.** The argument that a structure may be allowed to be wrong, if wrongness is cheap to check. Worth reading for the reasoning as much as the structure.

**Tarjan, R. E., "Depth-First Search and Linear Graph Algorithms", *SIAM Journal on Computing*, 1972.** Where the modern treatment of graphs begins.

**Barr, M. and Massa, A., *Programming Embedded Systems*, second edition, O'Reilly, 2006.** The practical side of fixed memory: ring buffers, pools, and the discipline of counting bytes before writing code.

**Douglass, B. P., *Design Patterns for Embedded Systems in C*, Newnes, 2011.** How to arrange the structures of a control program so that they can be changed, with patterns that are smaller than their names suggest.

**Liu, C. L. and Layland, J. W., "Scheduling Algorithms for Multiprogramming in a Real-Time Environment", *Journal of the ACM*, 1973.** The paper that made deadlines a mathematical subject, and the origin of the priority queue in real-time scheduling.

**MISRA C:2012, Guidelines for the Use of the C Language in Critical Systems.** Not a book about structures, but the rules that decide which structures are permitted in safety-related code — no dynamic allocation, no recursion, bounded loops.

Two habits are worth more than any of these. Measure the structure at the size it will really reach, because the difference between a linear scan and a tree only appears at scale. And write the invariant down next to the code, because the structure will outlive whoever chose it and the invariant is the only thing that makes it safe to change.

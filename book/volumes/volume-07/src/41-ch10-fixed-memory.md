# Memory Is the Constraint

On a controller with sixty-four kilobytes of memory, a diagnostic service kept a linked list of the last thousand events. Each node carried a timestamp, a code, and a message of up to forty characters, with a pointer to the next node. The arithmetic was done at design time and looked comfortable: forty bytes a node, forty kilobytes in total, against sixty-four available.

The failure came during a motion profile, when the service was also holding a buffer for a trace. Allocation returned null, the error handler wrote a message to the same list, and the controller reset. The list had been the largest consumer of memory in the system and nobody had counted the allocator's own overhead — eight bytes per block, which added another eight kilobytes.

## Two Kinds of Memory, and the One That Matters

Memory in an embedded system arrives in three forms.

**Static**, reserved at compile time. Its size is in the map file and cannot change at run time.

**Stack**, used by function calls and local variables. Its size is bounded by analysis of the deepest call path.

**Free store**, the heap, returned by allocation and released by deallocation.

Only the third can fail at run time, and it fails in the least convenient circumstances: under load, in the middle of a cycle, when the error path itself needs memory.

For a control system, the useful default is to give the heap nothing and prove the static and stack budgets. The technique that makes this possible for the structures in this book is the fixed-capacity container.

## A Ring Buffer With No Allocation

A sample buffer of 1,024 readings, each a four-byte float, is four kilobytes — reserved once, never grown, never freed.

> float samples[1024];
> int head = 0;
> int count = 0;
>
> push(float v):
>    samples[head] = v;
>    head = (head + 1) & 1023;    // 1024 is a power of two
>    if (count < 1024) count = count + 1;
>
> oldest():  return samples[(head - count) & 1023];

The mask replaces the modulo, which removes a division from the cycle. The capacity is a compile-time constant, so the compiler can check every access and the map file shows the cost.

This is the same ring buffer as the earlier chapter on stacks and queues, with the allocation removed. That single change turns a structure that could fail at the worst moment into one that cannot fail at all.

| Structure | Allocated at run time | Worst-case timing | Can fail |
|---|---|---|---|
| Linked list | Yes, per node | Allocator-dependent | Yes |
| Dynamic array | Yes, on growth | Copy on reallocation | Yes |
| Ring buffer | No | Fixed | No |
| Static array | No | Fixed | No |
| Fixed pool | No, blocks reserved up front | Fixed | No |

## Pools, for When Freedoms Are Real

Some systems genuinely need to allocate varying objects — message buffers of different sizes, sessions that come and go. The compromise is a pool: reserve a fixed number of fixed-size blocks at start-up, and hand them out and take them back.

Allocation from a pool is a few instructions, because it is a free-list pop. Deallocation is a push. There is no search for a suitable block, no coalescing of neighbours, and therefore no fragmentation — the three reasons the general heap has unpredictable timing.

The design work is choosing the block size and the count. The arithmetic: a message protocol whose largest frame is 256 bytes and whose peak concurrency is twelve frames needs twelve blocks of 256 bytes, which is three kilobytes, or a little over three with the free-list header. That number goes in the design document, and the start-up check refuses to run if the pool cannot be created.

## Counting Before It Fails

The discipline that makes fixed memory work is arithmetic done on paper, before the code.

For the opening example, done properly:

> Events: 1,000
> Per event: timestamp 4 + code 2 + message 40 + next pointer 8 = 54 bytes
> Allocator overhead: 8 bytes per block, so 62
> Total: 62,000 bytes
> Against 64 kilobytes minus stack (8 kilobytes) minus other statics (12 kilobytes) = 44 kilobytes

The list did not fit, and the arithmetic that showed it took five minutes. That is the whole argument for doing it. Reserve a static array of 1,000 records of 46 bytes instead — no pointers, no per-block overhead — and the total is 46,000 bytes, which still does not fit in 44 kilobytes, and now the design is forced to change the message length to twenty characters or the count to 700. Either choice is fine; discovering it in the design review is much cheaper than discovering it during a motion profile.

## The Stack Is a Budget Too

The stack is the other region that is easy to leave uncounted, because it is used implicitly: every function call pushes a return address and locals, and nobody adds up the total.

The arithmetic is a walk down the deepest call path. A cycle handler calls a control function, which calls a filter, which calls a matrix routine, which calls a general-purpose solver. If each frame takes about 200 bytes — locals, saved registers, alignment — and the path is eight deep, the depth is 1.6 kilobytes. Add an interrupt on top of that, with its own five-deep path, and the worst case is the main path plus the interrupt path, not the larger of the two.

That is why real-time coding standards forbid recursion. A recursive routine has a depth that depends on the data, and the data is not something a timing analysis can bound. A tree traversal written recursively at depth twenty is fine at twenty and fatal at two thousand, and the input that makes it two thousand is a corrupted file that arrives once, in the field.

Two habits keep the stack predictable. First, no recursion in any path that runs in a cycle; replace it with an explicit stack whose capacity is checked. Second, a stack-painting check at commissioning: fill the unused stack with a known pattern, run the full sequence, and see how much was overwritten. That measurement turns a guess into a number, and it takes an afternoon.

| Frame | Bytes | Depth | Stack used |
|---|---|---|---|
| Shallow helper | 64 | 12 | 768 |
| Typical function | 200 | 8 | 1,600 |
| Matrix routine | 1,024 | 3 | 3,072 |
| Interrupt path | 300 | 5 | 1,500 |

The last row is added to the deepest main path, not compared with it. A stack budget that forgets the interrupt is the classic way to discover the problem: the machine works until a burst of encoder pulses arrives while the solver is running.

## Things to Try

1. Compute the memory for 1,000 events of 54 bytes with 8 bytes of overhead each, and compare with a static array of the same data without pointers.
2. A ring buffer of 256 samples, four bytes each, on a controller with 8 kilobytes of RAM. What fraction of memory does it use?
3. Explain why a ring buffer cannot fail at run time while a linked list can.
4. Design a pool for a protocol with frames of up to 128 bytes and a peak of twenty concurrent frames. State the block size, the count, and the total.
5. Take a structure you have written and compute its worst-case memory. Compare with the figure you assumed when you chose it.
6. Give one situation in which the heap is the right choice even in an embedded system, and say what makes it acceptable.

# Fragmentation, and the Failure That Takes Weeks

A machine ran for three days in commissioning, then failed. Restart it and it ran for three days again. The fault was always the same: allocation returned null, in a routine that had worked for years, on a machine with four megabytes of RAM and a reported usage of one and a half.

A soak test had never been run. The failure was not a leak, in the sense of memory that was never freed. It was memory that was free and unusable — the fragmentation problem, and the reason long-run behaviour is a different question from average behaviour.

## Two Kinds of Wasted Space

**Internal fragmentation** is space inside an allocated block that is not used. Ask for 20 bytes, receive a 32-byte block, and 12 bytes are lost. The allocator does this because blocks are aligned and have size classes.

**External fragmentation** is free space that is split into pieces too small to satisfy a request. A thousand free bytes in ten scattered pieces cannot satisfy a request for two hundred, even though the total free space is sufficient.

An illustrative arithmetic: a heap of 6,400 bytes holding ninety-nine blocks of 64 bytes, which are freed in a scattered pattern. The free space is 6,336 bytes, but no contiguous run exceeds 64. A request for 100 bytes fails while ninety-nine per cent of the heap is free.

That is the whole phenomenon, and it is why "how much memory is free" is not a useful question on a system with a general heap.

| Allocator behaviour | Internal waste | External waste | Timing |
|---|---|---|---|
| Fixed blocks, one size | Up to block − request | None | Constant |
| Size classes | Up to class − request | None to small | Near-constant |
| General purpose | Small | Unbounded over time | Variable |

## Why the Timing Matters as Much as the Space

A general-purpose allocator must search its free lists for a block big enough, and may split or coalesce. The time it takes depends on the state of the heap, which depends on the entire history of the program.

This makes the worst-case execution time of any code that allocates both unknown and unbounded. For a system with a deadline, that is disqualifying on its own, independent of space. A function that usually takes two microseconds and occasionally takes four hundred is not a function with a two-microsecond cost.

That is why the real-time coding standards forbid allocation in interrupt handlers and in cyclic tasks, and why the suppliers of certified compilers ship allocators that are documented as unsuitable for hard real-time use.

## The Structures That Avoid It

Three patterns cover almost every case.

**Static capacity.** The container reserves its maximum size at compile time and refuses to grow. Overflow is a design error caught by a check, not an allocation failure.

**Arena per cycle.** A block of memory is reset to empty at the start of each cycle and handed out linearly during it. No free operation exists, so no fragmentation can accumulate. This suits a control cycle that builds a temporary list of work each pass.

**Fixed-size pools.** As the previous chapter described, one block size means no splitting and no coalescing, so the free list cannot fragment.

> Reset arena at start of cycle: used = 0
> Allocate: p = base + used; used = used + size; if used > capacity: fail
> Free: nothing, the whole arena goes back at the next reset

The arena's only cost is that objects cannot be freed individually, which is exactly what a per-cycle scratch buffer wants anyway.

## Detecting It Before the Customer Does

A soak test is the only way to find long-run behaviour. The recipe:

Run the system for at least ten times the longest expected mission, with realistic data rates, and record the high-water mark of heap usage and the size of the largest free block. A system whose largest free block shrinks steadily during a soak test has a fragmentation problem whether or not it has failed yet.

Two numbers, logged every minute, tell the story: total free, and largest contiguous free. If the first stays constant while the second falls, the heap is breaking up. If both fall, something is leaking.

The distinction is useful because the two problems have different fixes. A leak is a missing free somewhere in a path; fragmentation is a design that needs a pool or an arena, and no amount of careful freeing will fix it.

## Working Notes

1. A heap of 8,192 bytes holds 128 blocks of 64 bytes. All are freed in alternating order. What is the largest request that can succeed, and how much memory is free?
2. Explain the difference between internal and external fragmentation with an example of each from an embedded system.
3. Why does the worst-case execution time of an allocator depend on the program's history?
4. Describe an arena that is reset each cycle, and state one structure it cannot support.
5. A soak test logs total free memory flat and largest free block falling. What is the diagnosis, and what are two possible fixes?
6. A colleague argues that a leak is impossible because the free-memory figure is unchanged. What would you check, and why?

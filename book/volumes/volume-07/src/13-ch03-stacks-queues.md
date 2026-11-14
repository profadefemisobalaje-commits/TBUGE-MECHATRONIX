# Stacks, Queues and the Shape of a Process

A data logger sampled a torque sensor at one thousand hertz and wrote each sample into a buffer that a slower task drained at nine hundred hertz. The buffer held 1,024 samples.

The arithmetic is unforgiving: the producer adds one thousand items a second, the consumer removes nine hundred, so a hundred items accumulate every second. After ten seconds the buffer is full. After ten seconds and one sample, depending on the policy, either the oldest data is lost or the newest is, and either way the log stops being a record of what happened.

The system worked perfectly in every test shorter than ten seconds, which is to say in every test.

## Two Orders

A **stack** returns items in the reverse of the order they arrived: last in, first out. A **queue** returns them in the same order: first in, first out.

The stack's uses are about nesting: function calls, undo histories, expression evaluation, depth-first traversal. The queue's uses are about flow: sensor samples waiting to be processed, commands waiting to be executed, messages waiting for a handler.

The distinction matters because the two have different failure modes. A stack that overflows loses the oldest context — which in a call stack means the program crashes, because the outermost frame is the one that must return. A queue that overflows loses either the oldest or the newest data, and which one is lost determines whether the system is stale or discontinuous.

| Structure | Order | Overflow loses | Typical use |
|---|---|---|---|
| Stack | Last in, first out | The deepest item | Call frames, undo |
| Queue | First in, first out | Oldest (or newest) | Sensor buffers |
| Ring buffer | First in, first out | Oldest, overwritten | Fixed-rate sampling |
| Priority queue | Smallest first | Lowest priority | Scheduling |

## The Ring Buffer, Which Is Everywhere

The standard implementation of a fixed-size queue is a ring: an array with two indices, one for the next item to write and one for the next to read, both wrapping around at the end.

> write_index = (write_index + 1) mod capacity
> read_index = (read_index + 1) mod capacity

With a capacity that is a power of two, the modulo becomes a bitwise AND — one instruction instead of a division — which is why so many buffers have 256, 1,024 or 65,536 slots.

A capacity of 1,024 samples at one kilohertz holds 1.024 seconds of history. That number is the system's latency budget for the consumer: anything slower than one second behind will lose data.

The ring's one subtlety is telling empty from full. With only two indices, both wrap to the same value in both cases. Two solutions: keep a count, or leave one slot unused. The count is simpler to reason about and costs four bytes; the unused slot saves the bytes and confuses the next reader.

## Overflow Policy, Which Is a Requirement

When a ring buffer is full and another item arrives, the system must choose. The choice is a requirement, and it is almost never written down.

**Overwrite the oldest.** The buffer always holds the most recent data. Good for a display, a rolling calculation, a "current state" cache. Bad for a log, because the evidence of what led to the problem has been discarded.

**Reject the newest.** The buffer holds the oldest unprocessed data and the producer is told that it failed. Good for a log, and for anything where completeness matters more than recency. Requires the producer to check and handle the failure, which it usually does not.

**Block the producer.** The producer waits until there is room. This is correct when the producer has nothing better to do and catastrophic in a control loop, where blocking turns a data problem into a missed deadline.

| Policy | Data retained | Producer behaviour | Use when |
|---|---|---|---|
| Overwrite oldest | Most recent | Never blocked | Recency matters |
| Reject newest | Oldest | Must handle failure | Completeness matters |
| Block | All | Stalls | Producer can wait |
| Grow | All | Allocates | Never in a control loop |

The fourth row is the one that appears by accident, when a "buffer" is implemented as a growable array. It works until memory runs out, and the failure arrives as a crash rather than a dropped sample, which is much harder to diagnose.

Whatever the policy, the system should count what it lost. A drop counter turned into a diagnostic — "1,412 samples dropped in the last hour" — converts a silent data problem into a visible one, and it costs four bytes.

## Stacks, and the Depth You Did Not Budget

A stack is trivial to implement and dangerous to recurse into.

Every recursive call consumes a frame: return address, parameters, local variables. On a desktop, a stack of eight megabytes accommodates tens of thousands of frames. On a microcontroller, a stack of two kilobytes accommodates perhaps thirty.

A recursive descent parser, a tree walk or a flood fill that works on a desktop will overflow on a microcontroller, and the failure is not a clean error message: it is a corrupted return address and a jump into nowhere.

The remedies are known and dull: convert the recursion to an explicit stack in a fixed array, bound the depth and check it, or design the algorithm iteratively. All three are cheaper than debugging a crash that occurs only on the largest input.

## Queues in a Real-Time System

An RTOS offers queues with priorities and blocking semantics, and the choice between blocking and polling determines the shape of the system's timing.

A **blocking** receive puts the task to sleep until data arrives. It is efficient and introduces a scheduling delay: the task wakes some microseconds after the data, and those microseconds add to the loop's latency.

A **polling** receive returns immediately, with or without data. It wastes processor time and gives predictable latency, which is often what a control loop wants.

The combination that works in most machines: sensor tasks block on their inputs and run at high priority; the control task polls a shared buffer that the sensor task writes, and the write is atomic; logging tasks block and run at low priority, where their lateness does not matter.

The rule behind that arrangement is worth stating: **priority should follow deadline, not importance**. The logging task is important and has a deadline of seconds; the control task is critical and has a deadline of milliseconds.

## Queues Between Programs, and How Deep

When the producer and the consumer are separate programs — a data logger and an analysis tool, a field controller and a supervisory system — the queue between them is usually implemented somewhere else: a socket buffer, a message queue in an operating system, a file that is written and read.

The depth question is the same, and the arithmetic that answers it is worth knowing by name. If messages arrive at a rate of r and each is in the queue for an average time t, the average number in the queue is r × t. This is Little's law, and it is exact for averages, whatever the arrival pattern.

A supervisory system polls every fifty milliseconds and forty messages arrive per second. Each message averages twenty-five milliseconds of waiting, so the queue holds about one. But "average" hides the burst: if the poll is occasionally late by three hundred milliseconds, as a garbage collector or a garbage-collected language runtime will make it, forty messages per second times 0.3 seconds is twelve messages that must be held. A queue of eight overflows, and the twelve become four dropped readings.

That is where the depth calculation belongs: on the worst gap between polls, not on the average latency. A thousand messages a second with a half-second gap is five hundred messages that must be held, and a depth of 512 is a different design from a depth of sixteen.

The other design decision is what the queue means when it is full. A logger should overwrite the oldest, because the recent data is what matters. A command channel should reject the newest and tell the sender, because a command that could not be applied must be reported rather than silently discarded. An alarm channel should never be allowed to overflow at all, which means the depth must be justified by the worst case or the producer must be slowed.

None of these are data-structure questions. They are requirements, and the data structure is where the requirement becomes visible — or, if nobody wrote it down, where it becomes an incident.

## Problems

1. A producer writes at 2,000 hertz and a consumer reads at 1,950. A buffer holds 4,096 items. How long before it overflows?
2. A ring buffer holds 256 samples at 500 hertz. What history does it represent, and why is a power-of-two capacity convenient?
3. Explain the difference between a full buffer and an empty one when both indices are equal, and give two ways to distinguish them.
4. A recursive function has a maximum depth of 5,000 and each frame uses 64 bytes. What stack does it need?
5. A control task must respond within 200 microseconds. Would you have it block on a queue? Justify.
6. Design the buffer policy for a logger that must never lose the sample that caused a fault, and say what happens when it is full.

# Structure That Survives a Handover

It was three in the morning and the machine had stopped. The maintenance engineer opened the source and found a structure called `st3` with eleven fields named `a`, `b`, `f1` through `f7`, and `tmp`. Two of them, `f3` and `f6`, were used by the motion code. Nothing recorded which field held what, and the person who wrote it had left the company nine months earlier.

The fault was in the third element of an array of these structures. The engineer found it after four hours, of which twenty minutes were the fix and the rest was guessing.

Data structures are read far more often than they are written, and the reader is usually not the author. The cost of a structure is therefore not just memory and time; it is the time of everyone who has to understand it.

## Names Are the Design

A structure's field names are the most-read documentation in the program. `speed_mm_s` says what the unit is and what the quantity is. `speed` says less. `s` says nothing.

Three conventions pay for themselves within a week.

**Units in the name.** Every physical quantity has a unit, and the bug where metres are fed to a function expecting millimetres is common enough that the name should prevent it.

**Intent, not representation.** `limit_switch_engaged` describes a fact; `di3` describes a wiring choice, and wiring changes.

**Collection names that say what the collection is.** `pending_orders` rather than `list`, `sample_ring` rather than `buffer`, `task_heap` rather than `pq`.

Units deserve a second mention because they are where structure and physics meet. A single struct that mixes millimetres and metres will eventually mix them in an expression, and the compiler will not complain because both are `float`.

| Field name | What a reader learns |
|---|---|
| `t` | Nothing |
| `temp` | Probably temperature, no unit, scale unknown |
| `temperature_c` | Temperature, degrees Celsius |
| `temperature_c_x10` | Temperature, tenths of a degree Celsius |
| `temperature_c_x10_filtered` | As above, after filtering |

The last two are longer and worth it: they remove three questions a reader would otherwise have to ask a colleague.

## One Owner, One Invariant

Every structure should have one module that owns it and one sentence describing what is always true of it.

"The ring buffer holds the most recent 1,024 samples, `count` never exceeds 1,024, and `head` always points one past the newest."

That sentence is the invariant. Everything else — the functions, the checks, the tests — exists to keep it true. When a second module writes to the same structure without the invariant, the invariant becomes a hope.

The practical arrangement is a small interface: `ring_push`, `ring_oldest`, `ring_count`, all in one file, with the fields visible only there. The compiler then enforces the ownership, which is stronger than a comment.

## The Structures That Age Badly

Some designs are fine when written and become liabilities with time. Four patterns recur.

**The do-everything structure.** One struct holding configuration, state, diagnostics and cached values. Every module needs it, so every module depends on every field, and no field can be changed. Split by lifetime: what is set at start-up, what changes each cycle, what is logged.

**The parallel arrays.** `speed[10]`, `position[10]`, `axis_state[10]`, with the convention that index i is axis i. The convention is invisible in the code, and one insertion into the middle of one array breaks everything. An array of structures makes the association explicit.

**The flag soup.** Twelve booleans, of which only some combinations are legal. The legal combinations are the real design, and they should be an enumeration or a state machine.

**The public buffer.** A raw array shared between two modules, each of which assumes the other maintains a convention. Replace with an interface, even a trivial one.

| Smell | What it costs later | Replacement |
|---|---|---|
| Fields `a`, `b`, `f1` | Hours of guessing | Names with units |
| Parallel arrays | Index mismatches | Array of structures |
| Twelve booleans | Illegal states reachable | Enumeration |
| Shared raw buffer | Undefined ownership | Interface functions |
| One giant struct | Cannot change anything | Split by lifetime |

## Tests That Protect a Structure

The cheapest defence for a data structure is a test that exercises its invariant at the boundaries: empty, full, one element, and the wrap-around.

For a ring buffer, four tests cover nearly every bug:

> push into empty, read oldest
> push to full, read oldest and newest
> push past full, confirm the oldest was discarded
> wrap the index several times, confirm the order

For a hash table: insert then find, insert duplicate keys, delete, and grow past the load factor. For a heap: insert ascending, insert descending, remove until empty.

These tests take an hour to write and catch the four mistakes — off-by-one, wraparound, empty case, full case — that account for most defects in hand-written containers.

## Documentation That Lives With the Structure

The invariant and the capacity belong in the code, in the two places a maintainer will actually read: the comment above the definition, and the name of the constant.

A structure with a header like this answers most of the questions the engineer at three in the morning would otherwise have to ask:

> // Holds the most recent SAMPLE_COUNT samples of torque, newest at head.
> // Count never exceeds SAMPLE_COUNT. Access from the control task only.
> static float torque_samples[SAMPLE_COUNT];

Three facts, in as many lines: what it holds, what is always true, and who may touch it. The last one prevents a whole class of faults, because it tells the reader that calling from the logging task is wrong.

Two rules make such comments useful. They describe invariants rather than restating the code — "count never exceeds capacity" is information, "count is the count" is not. And they are maintained, because a comment that describes the structure as it was in 2019 is worse than none: it is believed.

The practical test is a handover: give the header and the functions to an engineer who has not seen the module, and ask what happens when the buffer is full. If the answer comes from the header, the documentation is doing its job; if it takes ten minutes in the implementation, it is not.

## Exercises

1. Take a struct you have written and rename three fields to include units. What ambiguity disappears?
2. Write the invariant, in one sentence, for a ring buffer of your choice.
3. Give an example of flag soup, and the enumeration that would replace it.
4. Why are parallel arrays more fragile than an array of structures?
5. List the four tests for a ring buffer, and the bug each catches.
6. Six modules use one structure and none can change it. Propose a split by lifetime.

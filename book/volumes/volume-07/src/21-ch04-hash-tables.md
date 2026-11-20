# Hash Tables, and the Arithmetic of Collisions

A tool tracking system flagged duplicate parts whenever a new scan arrived. It compared the new serial number against a table of recent scans, and it was right almost always. Then a supplier changed its serial format from six digits to eight, and the duplicate rate jumped to thirty per cent — not because parts were duplicated, but because the table had become a list of collisions.

The hash function took the last two characters of the serial number, on the entirely reasonable grounds that the first six were a product code and the last two varied. When the format changed, the last two characters became a checksum with only sixteen possible values.

The table still worked. It just stopped being a table.

## What a Hash Function Does

A hash function turns a key — a string, a number, a record — into an index into an array. A good one has three properties.

It is fast, because it runs on every lookup.

It distributes keys evenly, so that no index receives far more than its share.

It is deterministic, so that the same key always produces the same index.

A common construction for strings is a rolling multiply-and-add:

> h = 0
> for each character c: h = (h × 31 + code(c)) mod table_size

Worked, on the four characters of "PUMP" with a table of sixteen slots. Codes: P = 80, U = 85, M = 77, P = 80.

> h = (0 × 31 + 80) mod 16 = 0
> h = (0 × 31 + 85) mod 16 = 5
> h = (5 × 31 + 77) mod 16 = 232 mod 16 = 8
> h = (8 × 31 + 80) mod 16 = 328 mod 16 = 8

The key lands in slot 8. Change one character and the arithmetic scatters the result, which is the property that matters: similar keys should not land in similar places.

The multiplier 31 is a convention; any odd number with a reasonable spread works. The table size matters more. A power of two makes the modulo a bit mask, which is fast, but then the low bits of the hash must be well mixed, or keys that differ only in their high bits collide in clusters.

## Collisions, and What They Cost

Two keys can hash to the same index. That is not a failure; it is unavoidable, because there are more possible keys than slots.

Two ways to handle it.

**Chaining** keeps a small list at each slot, and collisions join the list. Simple, tolerant of high load factors, and costs an allocation per entry.

**Open addressing** stores the entry in the next free slot and searches forward. No pointers, better cache behaviour, and performance degrades sharply as the table fills.

The arithmetic of degradation is the useful part:

| Load factor | Chaining, average probes | Linear probing, average probes |
|---|---|---|
| 0.25 | 1.1 | 1.2 |
| 0.50 | 1.3 | 1.5 |
| 0.75 | 1.4 | 2.5 |
| 0.90 | 1.5 | 5.5 |
| 0.99 | 1.5 | 50+ |

Chaining degrades gently, because the average list length is the load factor. Open addressing degrades catastrophically near full, because a collision sends the search into a region that is itself crowded — the phenomenon called clustering.

The practical rule: keep open-addressed tables below about 0.7 load, and grow and rehash when they exceed it. The rehash costs one pass over the table, amortised over all the insertions, exactly like the array doubling of the previous chapter.

## When the Hash Is the Bug

Three failure modes, each with a recognisable symptom.

**Poor distribution.** A hash function that looks at one part of the key — a prefix, a suffix, a modulus of a number — collides catastrophically on keys that share that part. The symptom is a table whose lookups slow down dramatically with certain data, while being fast on test data. The opening story is this, and it is common in systems that ingest identifiers from outside.

**Adversarial keys.** If an attacker can choose keys that collide, they can turn a hash table into a linked list and exhaust the server's processor. This is why some languages randomise the hash seed per process.

**Mutable keys.** A key that changes after insertion lands in the wrong slot and can never be found. The symptom is an entry that exists and cannot be retrieved, which is worse than one that is missing.

| Symptom | Likely cause | Check |
|---|---|---|
| Fast on test data, slow in production | Poor distribution | Histogram of bucket lengths |
| Lookup fails for keys that were inserted | Mutable key | Hash recomputed on query |
| Performance degrades after a week | Load factor climbing | Table size vs entry count |
| One bucket with thousands of entries | Deliberately similar keys | Longest chain length |

The diagnostic is cheap and rarely done: after loading the table, compute the distribution of chain lengths. A table with a thousand entries and a maximum chain of eight is healthy; one with a maximum of two hundred and an average of three is not.

## What a Hash Table Cannot Do

It cannot answer questions about order. There is no "next key after this one", no "all keys between A and M", no minimum.

That single limitation rules out a large class of uses. A scheduler that needs the earliest deadline, a range query on timestamps, a spatial search for all points inside a rectangle — none of these can be served by a hash table, however fast it is, because the information needed is not in the index.

The alternatives for ordered work are the subject of the next two chapters: balanced trees for order and range, heaps for the minimum.

There is also a subtler cost: iteration. Walking a hash table visits slots in index order, which is arbitrary with respect to the keys. A program that happens to depend on iteration order — a serialisation format, a test that compares output — is a program with a latent bug that appears when the table grows and reshuffles.

## Sizing a Table, on Paper

The duplicate-scan detector of the opening is a good subject for the arithmetic, because its numbers are ordinary.

Scans arrive at 50,000 an hour, and a scan is a duplicate if it matches one in the last ten minutes. Ten minutes is one sixth of an hour, so the table must hold 8,333 keys.

Choose a load factor of 0.7, which keeps linear probing near one and a half probes. Capacity needed: 8,333 / 0.7 = 11,905 slots. Round up to a power of two, because the modulo then becomes a mask: 16,384 slots.

Memory: each slot holds an eight-byte key, a four-byte timestamp and a one-byte state, with padding it is sixteen bytes. That is 262 kilobytes for the table. The keys themselves are stored in the slots, not pointed to, which avoids an allocation per entry and a cache miss per probe.

Working lifetime: at 8,333 live keys and a table of 16,384, an entry is evicted by its timestamp when it is more than ten minutes old, so the table is never full. The eviction needs a sweep; the simplest version runs every second and removes expired entries by walking the table, which costs 16,384 checks per second — about sixteen microseconds, or one and a half per cent of a millisecond tick.

| Quantity | Value | Where it comes from |
|---|---|---|
| Arrival rate | 50,000 per hour | Requirement |
| Retention | 10 minutes | Duplicate window |
| Live keys | 8,333 | Rate × retention |
| Slots at 0.7 | 11,905 | Keys / load factor |
| Chosen capacity | 16,384 | Next power of two |
| Memory | 262 kB | Slots × 16 bytes |
| Sweep cost | 16,384 checks per second | Capacity × sweep rate |

Every number in that table was written down before any code, and each one can be defended. That is what a data-structure design looks like: not a decision, but a set of quantities that a reviewer can check.

The alternative — a table that grows itself — hides the same numbers in an allocator and discovers the memory ceiling in the field. On a system with a gigabyte to spare, growing is fine. On a controller with a fixed budget, the table above is the design document.

## Exercises

1. Hash the string "VALVE" with the multiply-by-31 rule and a table of 16. Which slot does it land in?
2. A table holds 800 entries in 1,024 slots. What is the load factor, and what do the tables suggest for linear probing?
3. Explain why a hash function that takes the last two characters works well for one identifier format and badly for another.
4. A program inserts keys and then iterates over the table to write a report. Why might the report's order change between runs, and why does that matter for tests?
5. Design a scheme for detecting duplicate scans in a system that will see 50,000 scans an hour, noting the memory and the failure mode when the table fills.
6. Give one query that a hash table cannot answer at all, and name the structure you would use instead.

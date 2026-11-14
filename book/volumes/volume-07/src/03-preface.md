# Preface

There is a class of program that works perfectly and is unusable. It computes the right answer in four hundred milliseconds, on a processor that must produce it every ten. It runs for an hour and then stops, because a buffer filled. It handles one sensor and collapses with forty.

None of those failures is about intelligence. They are about arrangement: where the data sits, how it is found, and what happens when there is more of it than expected. That is the subject of this volume, and it is the subject most often skipped by people learning to make machines think.

## The argument of the book

Every data structure is a trade. An array is fast to scan and slow to insert into the middle. A hash table is fast to look up and cannot answer questions about order. A tree keeps order and costs memory and pointer chases. A heap finds the smallest thing instantly and knows nothing about the second smallest until you remove the first.

So this book does not present structures as a catalogue to be memorised. It presents them as answers to questions, and it spends its time on the arithmetic that decides which answer applies: how many comparisons, how many bytes, how many microseconds.

## What is counted, and why

The chapters count three things.

Comparisons, because they dominate search and sort and they are independent of the machine.

Bytes, because a robot controller has a fixed amount of memory and a cache that punishes pointer-chasing.

Microseconds, because a control loop has a deadline and a missed deadline is a fault, not a slowdown.

The three counts disagree often, and the disagreements are where the interesting engineering is. An algorithm with fewer comparisons can be slower because it jumps around memory. A structure with a small footprint can be unusable because it cannot be searched in order.

## What this is not

It is not a textbook of proofs. Where an argument needs a proof it is given a paragraph of reasoning and a worked number instead, on the principle that a reader who has counted a million operations understands more about growth than one who has read a definition of the order notation.

It is not language-specific. The examples are written in a pidgin that any programmer will read: a loop, an index, an array, a comparison. Where a language's details matter — allocation, copying, string handling — they are named, because those details are where the bugs live.

## The promise

By the last chapter you should be able to look at a slow program, a full buffer or a crashed controller and say, before profiling, which structure is wrong and what it should have been. That judgement is worth more than any amount of optimisation, because it is made at the moment the design is still changeable.

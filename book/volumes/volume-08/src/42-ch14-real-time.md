# Real Time, and the Arithmetic Budget

A drive ran two current loops, each with a filter, in a ten-kilohertz interrupt. Measured on the bench, the interrupt took ninety microseconds of the hundred available. Then the machine gained a third axis, the interrupt took a hundred and thirty, and the control loop began to miss its deadline one cycle in fifty — a small, intermittent, and completely invisible fault that appeared only at high speed.

The arithmetic had never been written down. It had been measured once, on one channel, and the margin had been consumed by features.

## The Budget, Which Is a Subtraction

Every cyclic task has four numbers: the period, the time taken, the time available, and the margin.

> available = period - compute - overhead

At ten kilohertz the period is 100 microseconds. A well-designed loop spends half of it and keeps the rest. A loop that spends ninety per cent has no room for a second channel, a new feature, or the occasional interrupt that arrives from the field bus.

The useful discipline is to write the budget in a table before writing code, and to measure the worst case afterwards, not the average.

| Task | Period | Compute | Overhead | Margin |
|---|---|---|---|---|
| Current loop | 100 us | 45 us | 10 us | 45 us |
| Speed loop | 1 ms | 80 us | 20 us | 900 us |
| Filter block | 1 ms | 120 us | 30 us | 850 us |
| Logger | 10 ms | 400 us | 100 us | 9.5 ms |

## What a Filter Costs, Precisely

The cost of a digital filter is known before it runs, which is unusual in software and worth exploiting.

A biquad is five multiplications and four additions per sample. A first-order section is two and two. A 64-point convolution is 64 and 63, or a fast transform at about 300 operations when computed as a block.

Worked for eight channels at 48 kilohertz with two biquads each:

> multiplications = 8 x 2 x 5 x 48,000 = 3.84 million per second
> additions = 8 x 2 x 4 x 48,000 = 3.07 million per second

On a processor with a single-cycle multiply running at 100 megahertz, that is under eight per cent of the cycles, before the overhead of loading samples and storing results. The same arithmetic on a processor without a hardware multiplier is forty times more expensive and probably impossible in real time.

| Operation | Mults per sample | At 48 kHz | At 1 kHz |
|---|---|---|---|
| First-order | 2 | 96,000/s | 2,000/s |
| Biquad | 5 | 240,000/s | 5,000/s |
| 32-point FIR | 32 | 1.54 M/s | 32,000/s |
| 1,024-point FFT | 25,600 per block | 1.2 M/s at 20 blocks | 25,600 per block |

## Latency, Which Is Not the Same as Cost

A filter can be cheap and slow. The moving average of a hundred samples costs two additions and delays by fifty samples; the recursive filter of the same damping costs one multiply and delays less.

The total latency of a measurement path is the sum of four terms, and all four must be budgeted:

> latency = conversion + block fill + filter group delay + transfer

Conversion is a few microseconds. Block fill is the block size divided by the rate, and it is usually the largest term. Filter group delay is computable and often forgotten. Transfer is the bus or the network, and it is the term that surprises people, because it is not under the control of the control engineer.

A 64-sample block at 48 kilohertz contributes 1.33 milliseconds before a single multiplication is done. A loop that assumed 100 microsecond latency has a 1.3 millisecond delay in it, which is thirteen times the cycle — enough to destabilise a fast loop with no help from anyone.

## Implementing It Without Surprises

Four habits keep a signal-processing path predictable, and all four are cheap.

**Move data with direct memory access.** The converter fills a buffer without the processor, and the processor is interrupted when a block is ready. Polling wastes cycles; interrupting per sample costs an entry and exit per sample.

**Double-buffer.** While one block is being processed, the next is being filled. Half the memory, twice the safety.

**Do not allocate.** Every structure has a fixed capacity decided at design time, for the reasons the previous volume gave at length.

**Measure the worst case.** Toggle a pin at the start and end of the processing and look at it with a scope. The scope shows the distribution of times, including the long ones that the average hides, and it takes ten minutes to set up.

## The Clock, Which Is Also a Signal

A sampling clock is a signal with its own noise, and the noise appears as amplitude error in the samples. The arithmetic is short and explains several design decisions.

> signal-to-noise limit = -20 x log10(2 x pi x f x jitter)

Worked at 1 megahertz and 1 nanosecond: the product is 6.3 milliradians, the logarithm is -44 decibels, and no converter with more than seven effective bits can do better than that.

At 1 kilohertz the same jitter gives 104 decibels, which is beyond any converter you will meet. So a temperature channel can be clocked by a tired microcontroller timer, and an ultrasound channel needs a crystal oscillator and a clock distribution designed with some care.

The practical consequences are three. Sample high-frequency signals with a clock whose jitter is specified, not merely whose frequency is. Keep the clock away from switching supplies and from the converter's digital outputs, which are themselves a source of jitter through the supply pins. And when a system's noise floor is worse than the converter's specification predicts, measure the jitter before blaming the analogue front end.

## When It Does Not Fit

If the arithmetic does not fit in the period, there are only four honest options, and it is worth listing them because teams spend months avoiding the fourth.

Reduce the work: fewer channels, a cheaper filter, a smaller block.

Move the work: a second processor, a hardware accelerator, a dedicated digital filter chip.

Change the period: a slower loop, which changes the dynamics and must be re-analysed rather than assumed.

Change the design: a different sensor that delivers the answer already computed.

The dishonest option — accepting a deadline that is met most of the time — is the one that produces the fault that appears at high speed, one cycle in fifty, on one machine, in one plant.

## Problems

1. A task has a 200 microsecond period and takes 140 microseconds including overhead. What margin remains, as a percentage?
2. Compute the multiplications per second for four channels of three biquads at 96 kilohertz.
3. A path has a 32-sample block at 16 kilohertz, a filter group delay of 3 samples and a 200 microsecond transfer. What is the total latency?
4. Why is a per-sample interrupt worse than a block interrupt at high rates?
5. Give the four honest options when the arithmetic does not fit.
6. A loop runs correctly on the bench and misses deadlines in the field once an hour. Name three measurements that would find the cause.

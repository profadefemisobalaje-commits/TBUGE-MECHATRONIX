# Preface

A sensor, in the end, gives a number. Between the physical quantity and that number there is a chain: a transducer, an amplifier, a wire, an analogue filter, a converter, an arithmetic, and a decision. This volume is about the arithmetic.

The subject is usually taught as mathematics, which is a shame, because almost all of it can be done with counting. A filter costs a certain number of multiplications per sample. A sampling rate fixes the highest frequency you can see and the lowest delay you can achieve. An average of a hundred measurements buys twenty decibels and costs a hundred times as long. Every one of those statements is arithmetic, and every one of them decides whether a machine works.

## The argument of the book

Signal processing is not about turning noisy data into clean data. It is about moving noise and signal into places where you can separate them, and paying for the move in delay, memory and arithmetic.

That is why the book spends so long on three questions, in this order. How fast must the sampling be, and what does that exclude? How many bits are enough, and what does the answer do to the noise floor? And what does each filter cost in microseconds, because a filter that meets its specification and misses its deadline has failed twice.

## What is counted, and why

Samples, because the sampling rate decides what can be seen, and no later arithmetic recovers a frequency that was never sampled properly.

Multiplications, because they are the currency of filters and transforms, and because a small processor can do a few million of them a second, not a few billion.

Decibels, because noise and attenuation span enormous ranges, and because a specification written in decibels is a specification you can check.

The three counts interact. Halving the sample rate halves the arithmetic and halves the bandwidth. Doubling the resolution doubles the memory and gains six decibels. Averaging a hundred samples gains twenty decibels and adds delay. Every design is a choice between those trades, and the good ones are made with the numbers in front of the designer.

## What this is not

It is not a mathematics text. The Fourier transform appears here as a thing that sorts a signal into frequencies at a known cost, not as an integral to be evaluated. Where a formula is unavoidable it is given in plain letters and worked with numbers.

It is not a book about audio for its own sake, although audio appears often, because it is the signal everyone can hear when it is wrong.

It is not a catalogue of filters. There are perhaps eight filters worth knowing by name, and the book concentrates on what they cost and what they do to phase, rather than on the coefficients of the other eighty.

## The promise

By the last chapter you should be able to look at a specification — a bandwidth, a resolution, a noise level, a deadline — and say what sampling rate it requires, how many bits it needs, and roughly what the filter will cost. That judgement is usually made in an hour at a desk, and it decides whether the next six months are spent debugging hardware or software.

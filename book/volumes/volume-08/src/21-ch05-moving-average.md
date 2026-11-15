# The Moving Average, and Convolution

A filling line weighed each container on the fly. The load cell reading jittered by three kilograms, which was a tenth of the fill, so the operator saw the fill weight wander. Four samples were averaged, the display settled, and the line ran for a week before anyone noticed that every container was overfilled by about forty grams.

The average had done exactly what it was asked. It had also delayed the reading by a sample and a half, and the filling valve was closing on a weight that was a sample and a half old. At the speed of the line, a sample and a half was the forty grams.

## The Operation, Which Is Simpler Than Its Name

A moving average of N samples replaces each value with the mean of the last N. In the arithmetic of the machine:

> y[n] = (x[n] + x[n-1] + x[n-2] + x[n-3]) / 4

Four multiplications and three additions, or four additions and one multiply if the sum is shared, which is how it is written in practice: keep a running sum, add the new sample, subtract the one that fell out, divide by N.

Worked, on a step. The input sits at zero for four samples and then jumps to 8:

| n | x[n] | Sum of last 4 | y[n] |
|---|---|---|---|
| 1 | 0 | 0 | 0 |
| 2 | 0 | 0 | 0 |
| 3 | 0 | 0 | 0 |
| 4 | 8 | 8 | 2 |
| 5 | 8 | 16 | 4 |
| 6 | 8 | 24 | 6 |
| 7 | 8 | 32 | 8 |

The output reaches the input after four samples, in a straight ramp. That ramp is the step response, and it is the clearest picture of what an average does: it spreads every change over N samples, which is why it smooths noise and why it delays.

## The Delay, Which Is Exactly Half

A symmetric average of N samples delays the signal by (N-1)/2 samples. For four samples that is 1.5 samples; for sixteen, 7.5.

At a kilohertz, sixteen samples are 7.5 milliseconds of delay. In a temperature loop that is nothing. In a force loop running at a kilohertz it is most of the phase margin, and in the filling line it was forty grams.

The delay is not a defect to be corrected. It is the cost of the smoothing, and the two cannot be separated: an average that removes more noise must be longer, and a longer average delays more.

| N (at 1 kHz) | Delay | Noise reduction | Bandwidth |
|---|---|---|---|
| 2 | 0.5 ms | 3 dB | 250 Hz |
| 4 | 1.5 ms | 6 dB | 125 Hz |
| 16 | 7.5 ms | 12 dB | 31 Hz |
| 64 | 31.5 ms | 18 dB | 7.8 Hz |

## The Frequency View of an Average

Plot the average's gain against frequency and the shape is a set of humps. The first null is at fs/N: for four samples at a kilohertz, 250 hertz. Frequencies near the null are removed almost completely, which is why a moving average tuned to the period of a disturbance — a 50 hertz hum with a 20 millisecond average — is a classic and effective trick.

Between the nulls the response rises again, so a moving average is not a proper low-pass: it has stop bands rather than a stop band. A component at twice the null frequency passes almost unattenuated. This is the reason an average is used for smoothing a slow measurement and not for anti-aliasing.

## Convolution, Which Is the General Case

A moving average is one example of convolution: a weighted sum of past samples, with all weights equal to one quarter.

> y[n] = b0 x[n] + b1 x[n-1] + b2 x[n-2] + ... + b(k) x[n-k]

Any set of weights defines a filter, and the weights are called the impulse response, because feeding in a single one and then zeros makes the output the weights themselves. That definition is worth remembering: **the impulse response is what the filter does to a single spike**, and every linear filter is completely described by it.

Two consequences follow, and both are used constantly.

Filters in series convolve: their impulse responses combine, and the result is another filter. This is why two stages of four-sample averaging behave like one stage of a longer, differently shaped average — and why cascade design works at all.

Filters are commutative: applying A then B gives the same result as B then A. That is not obvious in the time domain and is trivially obvious in the frequency domain, where both are multiplications.

## Cost, Which Decides the Implementation

A convolution with K weights costs K multiplications and K-1 additions per sample. At 48 kilohertz with 64 weights that is 3 million multiplications a second per channel, which a small processor can manage and a large one does without noticing.

The moving average is the special case that costs almost nothing, because its weights are equal: a running sum means two additions per sample whatever N is. This is a rare and valuable property, and it is why averages appear in code where a proper filter would be too expensive.

The two implementations differ in one more way. The running-sum version accumulates rounding error in fixed-point arithmetic, because it adds and subtracts repeatedly; the direct form does not. On a processor without floating point, this shows up as a slow drift in the output, which is diagnosed by comparing the two versions on the same data.

## Shaping the Weights

Equal weights are the simplest choice and not the best. A filter's response is decided by its weights, so a set of weights chosen deliberately can give a much steeper transition for the same length.

The standard method is to take the ideal filter's weights — a sinc function, which is the transform of a perfect rectangle — and taper them with a window from the previous part of the book. A 33-tap low-pass designed this way attenuates 60 decibels at twice its cutoff, where a 33-point moving average attenuates almost nothing at that frequency.

| Filter | Length | Attenuation at 2x cutoff | Multiplies per sample |
|---|---|---|---|
| Moving average | 33 | About 13 dB | 2, with a running sum |
| Windowed sinc | 33 | 60 dB | 33, or 17 with symmetry |
| Windowed sinc | 65 | 80 dB | 65, or 33 with symmetry |
| Four cascaded biquads | 8 states | 80 dB | 20 |

Symmetric weights halve the cost: the first and last weights multiply the same pair of samples mirrored in time, so their products can be added before scaling. That symmetry also gives linear phase — the delay is the same at every frequency, which is the property that preserves the shape of a transient. Consequently a symmetric FIR is the right filter for an impact measurement and the wrong one for a control loop, where its delay of (N-1)/2 samples is often too much.

The full cost picture for 64 taps at 48 kilohertz: 64 multiplications per sample is 3.07 million per second, which is affordable; a symmetric version is 1.54 million. Neither is as cheap as a biquad, and neither rings the way a sharp recursive filter does. The choice is arithmetic against phase, which is the recurring trade of the subject.

## Working Notes

1. Compute the outputs of a 4-point moving average for the input 4, 8, 12, 16, 20.
2. What is the delay of a 32-point average at 2 kilohertz, in milliseconds?
3. At what frequency is the first null of an 8-point average at 4 kilohertz?
4. Explain why a moving average is a poor anti-alias filter.
5. A filling line is overfilled after averaging is added. Estimate the error from the delay, and give two ways to remove it.
6. Why does the running-sum implementation drift in fixed point while the direct form does not?

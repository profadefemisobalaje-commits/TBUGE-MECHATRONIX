# Correlation, and Signals Buried in Noise

An eddy-current probe measured the lift-off of a bearing cage: a change of half a micrometre, producing ten microvolts at the coil. The amplifier's own noise was two millivolts wide, and the probe was useless for a week.

The signal was recovered by multiplying it with a reference at the coil's excitation frequency and averaging the product. The noise, which had no relationship to the reference, averaged toward zero. The signal, which was exactly in step with the reference, did not. The improvement was 46 decibels, and the measurement took five seconds.

## The Idea, Which Is One Multiplication

Correlation means multiplying two signals together and averaging. If they are related, the products have a consistent sign and the average is large. If they are unrelated, the products change sign at random and the average is close to zero.

Everything else follows from that. To find a signal at a known frequency, multiply by a reference sine at that frequency and average: the product contains a constant term proportional to the signal's amplitude, plus a term at twice the frequency, plus noise products. Averaging removes the twice-frequency term and the noise.

In practice the reference is applied as two sines, ninety degrees apart, giving two averages called I and Q. Their magnitudes give the amplitude, and their ratio gives the phase:

> amplitude = 2 x sqrt(I x I + Q x Q)
> phase = atan2(Q, I)

Two multiplications and two accumulations per sample, plus a little arithmetic at the end. That is the entire lock-in amplifier, and it is the most sensitive measurement technique in ordinary engineering use.

## Why It Works: The Bandwidth Argument

The lock-in does not amplify the signal. It reduces the bandwidth in which noise is admitted.

An average over a time T acts as a filter with a bandwidth of roughly 1/(2T) hertz. A measurement that takes five seconds therefore admits noise from a band 0.1 hertz wide, instead of the ten kilohertz the amplifier passes.

The noise amplitude falls with the square root of the bandwidth. Going from 10,000 hertz to 0.1 hertz is a factor of 100,000 in power and 316 in amplitude, which is 50 decibels.

| Noise bandwidth | Reduction from 10 kHz | Time |
|---|---|---|
| 100 Hz | 20 dB | 5 ms |
| 1 Hz | 40 dB | 0.5 s |
| 0.1 Hz | 50 dB | 5 s |
| 0.01 Hz | 60 dB | 50 s |

The table is the trade in its purest form: every further 10 decibels costs a factor of ten in time. A lock-in that reads a nanovolt takes minutes, and there is no way around it, because the information is being extracted from noise by integration.

## The Cost, Which Is Small

Two multiplications and two additions per sample. At 48 kilohertz that is under 200,000 operations a second for one channel, which is nothing.

The real costs are elsewhere. The reference must be stable in frequency and phase; if it drifts, the averaged vector rotates and the result shrinks — the classic symptom of a lock-in whose reference is slightly off. And the arithmetic must be wide enough: the accumulators hold sums of tens of thousands of products, so 32-bit is the minimum, and 64-bit is normal.

## Cross-Correlation, Which Finds a Delay

The same multiplication finds the time difference between two signals: multiply one by the other at a range of delays, and the delay with the largest average is the time offset.

Two accelerometers on a water pipe two metres apart, listening for a leak. The leak is 0.6 metres from the first sensor. The compression wave travels at 1,200 metres per second, so it reaches the first sensor 0.67 milliseconds before the second, and the cross-correlation peaks at that delay.

The location follows from the delay: 0.6 metres from one sensor and 1.4 from the other. This is how leak detectors and acoustic emission systems locate sources, and the arithmetic is the same multiplication and average as the lock-in, done at many delays instead of one.

The cost is higher: with a delay range of a thousand samples, the correlation is a thousand times the work, though a fast transform computes all delays at once at about the cost of three transforms.

## Autocorrelation, Which Finds a Period

Correlating a signal with itself finds how similar it is to a delayed copy of itself. A peak at delay d means the signal repeats every d samples, even when the repetition is buried in noise.

That is how a pitch is found in a noisy recording, and how a rotation rate is found from a vibration signal when the encoder has failed. The peak is often weak and the search must be restricted to plausible periods, or the result will be a multiple of the true one — the same octave error that afflicts every period detector.

## Phase as a Measurement

The same arithmetic measures something that is otherwise hard to see: the phase difference between two signals at the same frequency.

Two encoders on a shaft, one at each end, produce pulses whose relative timing reveals how far the shaft has twisted. The twist is proportional to torque, so a shaft becomes a torque sensor, and the resolution is a matter of counting.

Worked. A thousand pulses per revolution at one revolution per second gives a pulse every millisecond. The two encoders are compared, and their timing difference measured to a microsecond. One microsecond in a millisecond is 0.36 degrees of twist, which on a metre of steel shaft with a 30 millimetre diameter corresponds to a few newton metres.

| Pulses per turn | Pulse interval at 1 rev/s | 1 us of timing | Twist resolution |
|---|---|---|---|
| 1,000 | 1 ms | 0.36 deg | Coarse |
| 10,000 | 100 us | 0.036 deg | Good |
| 100,000 | 10 us | 0.0036 deg | Excellent, expensive |

The arithmetic makes the design decision obvious, and it explains why torque flanges are wired with high-resolution encoders rather than strain gauges when the application cannot tolerate the slip rings a rotating gauge would need.

The same phase measurement appears in impedance analysis, in power measurement, and in every system that compares a drive signal with its response. In each case the tool is the pair of correlators from the lock-in, and the resolution is decided by how long the average runs and how finely the timing is measured.

## Problems

1. A lock-in averages for 20 seconds. What noise bandwidth does it admit, and how much does that reduce noise from a 5 kilohertz band?
2. Why are two references, ninety degrees apart, needed rather than one?
3. A lock-in's reading slowly shrinks over an hour. What is the likely cause?
4. Two microphones 0.5 metres apart receive a knock. The cross-correlation peaks at 1.4 milliseconds. What is the speed of sound in the material, and where is the source?
5. Explain why the lock-in does not need a low-noise amplifier to work.
6. An autocorrelation shows peaks at 240 and 480 samples. What is the period, and why is the smaller peak the answer?

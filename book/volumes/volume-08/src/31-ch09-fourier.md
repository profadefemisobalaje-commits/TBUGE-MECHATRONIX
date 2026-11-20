# The Fourier Transform, and What It Buys

A technician recorded one second of vibration at one kilohertz and looked for the source of a slow modulation he could hear in the machine. The spectrum had a resolution of one hertz and showed nothing between the shaft peak and the gear mesh peak.

The modulation was at 0.4 hertz. It was not between the peaks; it was narrower than a bin. The record length, not the transform, was the limit: one second of data can resolve one hertz and nothing finer, whatever the algorithm.

## What the Transform Produces

A transform takes N samples and returns N numbers describing the frequencies present. For a real signal, half of them are redundant, so the useful output is N/2 values covering the range from zero to half the sample rate.

The spacing between those values is the resolution:

> resolution = sample rate / N = 1 / record length

Both forms are worth knowing, because they answer different questions. To resolve 0.4 hertz, the record must be 2.5 seconds long, which at one kilohertz is 2,500 samples. To resolve 10 hertz, a tenth of a second suffices.

| N | Rate | Record | Resolution | Bins to 500 Hz |
|---|---|---|---|---|
| 256 | 1 kHz | 0.256 s | 3.9 Hz | 128 |
| 1,024 | 1 kHz | 1.024 s | 0.98 Hz | 512 |
| 4,096 | 1 kHz | 4.1 s | 0.24 Hz | 2,048 |
| 1,024 | 10 kHz | 0.1 s | 9.8 Hz | 512 |

The table's lesson is that resolution is bought with time, not with processing. A processor ten times faster does not resolve ten times finer; a longer record does.

## The Cost, Which Is Why the Algorithm Exists

Computing a transform directly means, for each of the N/2 output values, multiplying the signal by a sine and a cosine and summing: about N squared multiplications.

For 1,024 samples that is 1.05 million multiplications. The fast transform reduces it to (N/2) times log2(N) butterflies — 5,120 for the same size — each of which costs about five multiplications, so roughly 25,000. A factor of forty, and the factor grows with size: at a million samples the saving is over fifty thousand to one.

| N | Direct multiplications | Fast | Ratio |
|---|---|---|---|
| 256 | 65,536 | 1,024 | 64 |
| 1,024 | 1,048,576 | 5,120 | 205 |
| 4,096 | 16.8 million | 24,576 | 682 |
| 65,536 | 4.3 billion | 524,288 | 8,192 |

That is the whole reason the algorithm is famous. It is not a different mathematical result; it is the same result computed with the arithmetic reorganised.

## Amplitude, and the Factor of Two

A sine of amplitude A, sampled N times with an exact number of cycles in the record, appears in the spectrum as a single bin of magnitude A times N/2 (for the scaled convention used in most code). Getting the scaling wrong is the most common error in spectrum work, and it is invisible unless a known signal is used to check.

The practical rule: put a known calibration signal through the whole chain — attenuator, filter, converter, transform, scaling — and confirm the displayed amplitude. Two minutes of work, and it settles the convention question permanently for that codebase.

## Zero Padding, and What It Does Not Do

Appending zeros to a record before transforming is common. It places more points on the spectrum and makes the peaks look smoother, and it does not improve resolution by a single hertz.

The distinction is between resolving and interpolating. Resolution — the ability to distinguish two close frequencies — needs a longer record. Interpolation — placing a value between bins — needs only arithmetic, and zero padding is a legitimate way to get it. Confusing the two leads to specifications that promise a resolution the record length cannot deliver.

## Many Short Records Instead of One Long One

A single transform of N samples produces a spectrum whose values scatter: each bin is a noisy estimate, and the scatter is as large as the value itself, whether the spectrum is computed from a hundred samples or a million.

The cure is to compute several spectra and average them, which is the method usually called Welch's: split the record into overlapping blocks, window each, transform it, and average the magnitudes.

Overlapping by half is the usual choice. It reuses data, so a record of a thousand samples yields fifteen blocks of 128 rather than seven, and the average is smoother for no extra measurement time. The cost is arithmetic: twice as many transforms as a non-overlapping split.

| Blocks averaged | Scatter in each bin | Blocks per second at 1 kHz, 256 samples |
|---|---|---|
| 1 | 100% | 3.9 |
| 16 | 25% | 3.9 |
| 100 | 10% | 3.9 |

The scatter falls as the square root of the number of blocks, which is the same arithmetic as averaging in the time domain. And the resolution is set by the block length, not by the total record — so a long measurement with short blocks gives a smooth, low-resolution spectrum, while a short measurement with long blocks gives a rough, high-resolution one.

That trade is the whole of spectrum estimation in one sentence, and it is worth stating to anyone who asks why the analyser takes so long: the analyser is not slow, it is buying resolution with time and smoothness with repetitions.

## What a Spectrum Cannot Tell You

A spectrum is an average over the record. It has no time axis. A brief event during the record appears as a broad, low rise spread across many bins, and looks like a slightly higher noise floor.

Three techniques recover the missing dimension, and are worth knowing by name. A **spectrogram** computes successive transforms and stacks them side by side, giving time along one axis. A **short-time transform** with overlapping windows does the same with better time resolution. A **wavelet** or filter bank analyses bands with resolution proportional to frequency, which suits impacts and transients.

All three trade frequency resolution for time resolution, and none of them escapes the rule that the product of the two is fixed by the record: you can have a fine frequency axis or fine timing, not both.

## Problems

1. A record of 500 samples at 2 kilohertz: what is its length, and what resolution does it give?
2. How long a record is needed to resolve two components 0.5 hertz apart?
3. Compute the direct and fast multiplication counts for 8,192 samples and the ratio.
4. A calibration signal of 1 volt peak reads 0.5 volts in the spectrum. What scaling error is likely?
5. Why does zero padding not improve resolution?
6. The spectrum shows a broad rise of 3 decibels across the band during one record. What kind of event would produce that, and which technique would place it in time?

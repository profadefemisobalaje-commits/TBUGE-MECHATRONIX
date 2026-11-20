# Images and Audio: Two Kinds of Signal

A vision system inspected weld seams at thirty frames a second. The image was noisy, so a blur was applied; the seam edge softened; the measurement of seam width became unstable at exactly the tolerance limit. The blur had removed the noise and the evidence in the same operation, because both lived at the same spatial frequency.

The lesson is the one from the first chapter, in two dimensions: a filter removes what is in a band, and it does not care whether that band contains noise or information.

## A Picture Is a Signal With Two Indices

An image is an array of samples. Each pixel is a measurement of light, quantised to eight or twelve bits, and the two axes replace time as the independent variable.

Everything from the one-dimensional case carries over, with one change of vocabulary: frequency becomes spatial frequency, measured in cycles per millimetre or in line pairs per pixel. A fine texture is high spatial frequency; a broad shading gradient is low.

Filtering is two-dimensional convolution: a small kernel is placed over each pixel and the weighted sum becomes the output.

> out[y][x] = sum over i, j of k[i][j] x in[y+i][x+j]

A 3 by 3 kernel is nine multiplications and eight additions per pixel. For a 1920 by 1080 frame that is 18.7 million multiplications, and at thirty frames a second it is 560 million a second. That number is why image processing is done on specialised hardware, and why the choice of kernel matters so much.

| Kernel | Multiplies per pixel | Per 1080p frame | At 30 fps |
|---|---|---|---|
| 3 by 3 | 9 | 18.7 million | 560 M/s |
| 5 by 5 | 25 | 51.8 million | 1.6 G/s |
| 5 by 5 separable | 10 | 20.7 million | 620 M/s |
| 9 by 9 separable | 18 | 37.3 million | 1.1 G/s |

## Separability, Which Halves the Cost

A kernel that can be written as the product of a row and a column can be applied in two passes: once across, once down.

A Gaussian blur of five by five is the standard example. Applied directly it costs 25 multiplications per pixel; applied as a row of five and a column of five it costs ten, and it gives exactly the same result. For larger kernels the saving grows linearly with size.

This is the single most valuable optimisation in image processing, and it is a property of the kernel, not of the hardware: separable filters are those that treat the two axes independently, and most smoothing kernels do.

## Filters That Are Not Smoothing

The median filter is worth knowing because it is not linear and does not follow the rules of this book's earlier chapters. It replaces each pixel with the median of its neighbourhood, and its purpose is to remove isolated outliers — dust, dead pixels, impulse noise — without softening edges.

A 3 by 3 median costs nine comparisons and a sort, which is more than a 3 by 3 convolution on most processors and worth it, because no linear filter can remove an impulse while preserving an edge: a linear filter must blur the edge to reject the impulse.

Edge detection is the opposite trade. A Sobel kernel responds to gradients and ignores flat regions, and its output is high where the image changes. It is a high-pass filter in two dimensions, and it amplifies noise for exactly the reason high-pass filters always do.

| Operation | Cost per pixel | Removes | Preserves |
|---|---|---|---|
| Mean 3 by 3 | 9 multiplies | Noise | Nothing sharp |
| Gaussian 5 by 5 | 25 or 10 | Noise | Edges, partly |
| Median 3 by 3 | 9 comparisons plus sort | Outliers | Edges |
| Sobel | 18 multiplies | Flat regions | Edges, amplifies noise |

## Audio, Which Is One Dimension and a Strict Clock

Audio is the one-dimensional case with three peculiarities that matter.

The first is that the sample rate is fixed by convention and by hardware: 44.1 or 48 kilohertz, in blocks delivered by a converter at exact intervals. A missed block is an audible click, so the arithmetic must be finished before the next block arrives — with no exceptions and no retries.

The second is that the ear is far more sensitive to discontinuities than to noise. A filter that is mathematically correct but produces a step at a block boundary sounds broken. This is why audio processing uses overlap-add: successive blocks are windowed, transformed, processed and added back with overlapping tapers, so that the joins are smooth.

The third is latency. A block of 64 samples at 48 kilohertz is 1.33 milliseconds, which is inaudible in a recording and unacceptable in a live monitor path combined with other delays. Block size is a direct trade between arithmetic efficiency and delay, and it cannot be avoided.

| Block size at 48 kHz | Latency | CPU efficiency | Suits |
|---|---|---|---|
| 16 | 0.33 ms | Poor | Live monitoring |
| 64 | 1.33 ms | Good | General |
| 256 | 5.3 ms | Better | Recording |
| 1,024 | 21 ms | Best | Offline |

## Storage, Which Is Also Arithmetic

Numbers decide the plumbing. A 1080p colour frame at eight bits per channel is 6.2 megabytes; thirty a second is 187 megabytes a second, which no ordinary bus will carry uncompressed. Hence compression, hence the artefacts that compression introduces, and hence the advice to do the measurement before the compression rather than after.

Audio is gentler: 48 kilohertz, two channels, three bytes each, is 288 kilobytes a second — a few gigabytes an hour, which is manageable and still worth thinking about before logging a month of it.

## Things to Try

1. Compute the multiplications per second for a 7 by 7 Gaussian applied directly and separably to 1080p at 25 frames a second.
2. Explain why a linear filter cannot remove an impulse without softening an edge.
3. A blur is applied to remove sensor noise and the measurement becomes unstable. What has gone wrong, and what are two alternatives?
4. Why does audio processing use overlapping blocks?
5. A live audio path has 8 milliseconds of budget. What block size, and what does it cost in efficiency?
6. Estimate the storage for a week of 48 kilohertz stereo audio at three bytes per sample.

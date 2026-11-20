# How This Volume Is Arranged

**Part One — The Signal Itself** starts before any arithmetic: what arrives from a sensor, how often it must be looked at, and what the converter does to it. Sampling and quantisation are treated as the two decisions that everything later depends on, because they are.

**Part Two — Filters and Their Arithmetic** is the heart of the book. A moving average is worked by hand, then the one-line recursive filter, then the frequency response of both, and finally the step from a written requirement to a set of coefficients that meets it.

**Part Three — Measuring in Noise** is about extraction rather than smoothing: the Fourier transform and what it costs, windows and the amplitudes they distort, averaging that actually reduces noise, and correlation, which can find a signal a thousand times smaller than the noise around it.

**Part Four — Signals in Machines** brings the arithmetic back to hardware. Images and audio as two very different kinds of signal, the real-time budget of a filter, fixed-point arithmetic on a processor without a floating-point unit, and the cases where the correct answer is not a filter at all but a better cable.

The chapters vary in shape: one is a worked table of folded frequencies, one a walk through a filter design, one an argument about what a filter cannot fix. Uniformity would misrepresent a subject that is, in practice, a collection of specific situations.

Every chapter ends with work: Problems, Exercises, Working Notes, Things to Try.

# Glossary

**Aliasing** — the appearance of a frequency above half the sample rate as a lower one, because the samples cannot distinguish them.

**Amplitude** — the size of a signal, usually its peak value, and the quantity a spectrum is scaled to display.

**Anti-alias filter** — an analogue low-pass placed before the converter, whose job is to remove content above half the sample rate before it can fold.

**Anti-imaging filter** — the analogue low-pass after a converter that removes the images the sampling process creates, so that the output is a smooth waveform.

**Attenuation** — a reduction in amplitude, usually quoted in decibels, and the thing a filter is specified by.

**Averaging** — summing repeated measurements and dividing; improves signal-to-noise by the square root of the number of averages when the noise is random.

**Bandwidth** — the range of frequencies a channel passes, conventionally down to 3 decibels.

**Biquad** — a second-order filter section, five coefficients and two states, the standard building block of digital filters.

**Bit** — one binary digit of resolution; each bit buys about six decibels of dynamic range.

**Block processing** — handling samples in batches rather than one at a time, trading latency for efficiency.

**Butterworth** — a filter response that is maximally flat in the passband, with no peak at the cutoff.

**Cascade** — filters in series, whose responses multiply and whose impulse responses convolve.

**Chebyshev** — a filter response that allows passband ripple in exchange for a sharper transition.

**Coherent sampling** — arranging the record to contain an exact whole number of cycles, so that no window is needed.

**Common-mode** — an interference voltage shared by both input wires, rejected by a differential input.

**Correlation** — multiplying two signals and averaging the product; large when they are related, near zero when they are not.

**Crossover frequency** — the frequency at which a control loop's open-loop gain falls to one, and where its stability is decided.

**Cutoff** — the frequency at which a filter's response is 3 decibels below its passband value, though the word is used loosely.

**Decibel** — twenty times the logarithm of an amplitude ratio, or ten times the logarithm of a power ratio.

**Decimation** — reducing the sample rate by keeping every nth sample, after filtering to prevent aliasing.

**Difference equation** — the recurrence that defines a recursive filter, expressing each output from past inputs and outputs.

**Differential input** — an input that measures the difference between two wires rather than one wire against ground.

**Dither** — a small deliberate noise added before conversion so that averaging can resolve below one step.

**Drift** — slow change in an offset or a reference, which averaging cannot remove.

**Dynamic range** — the ratio between the largest and smallest signals a channel can handle, in decibels.

**Effective bits** — the resolution a converter actually delivers once noise and distortion are counted, usually a few bits below the nominal figure.

**FFT** — the fast Fourier transform, an algorithm that computes a spectrum in N log N operations instead of N squared.

**FIR** — a filter whose output depends only on past inputs, with no feedback; always stable, and linear phase when symmetric.

**Flat-top window** — a window designed for amplitude accuracy rather than resolution.

**Fourier transform** — the decomposition of a signal into sine components, giving amplitude and phase against frequency.

**Frame** — one complete image in a sequence, or one block of samples in a stream.

**Frequency response** — gain and phase plotted against frequency, the complete description of a linear filter.

**Gain** — the factor by which a stage multiplies a signal.

**Group delay** — the delay of a signal's envelope, equal to the time-constant for a first-order low-pass and (N-1)/2 samples for a symmetric average.

**Hann window** — a raised-cosine taper with side lobes 31 decibels down, the usual choice for general spectrum work.

**Harmonic** — a component at an integer multiple of a fundamental frequency, usually produced by nonlinearity or by periodic mechanical events.

**IIR** — a filter that uses feedback, so each output depends on past outputs; cheap, and capable of instability.

**Impulse response** — the output produced by a single input spike; the complete description of a linear filter.

**Integration time** — the period over which a correlation or an average accumulates, which fixes the noise bandwidth.

**Interpolation** — estimating values between known samples, which zero padding does in the frequency domain.

**Jitter** — variation in the sampling instant, which appears as amplitude error that grows with frequency.

**Kernel** — the small array of weights used in image convolution.

**Latency** — the total delay from a physical event to the number that describes it.

**Leakage** — the spreading of a tone across many bins when the record does not contain a whole number of cycles.

**Linear phase** — a response whose delay is the same at every frequency, so that transient shapes are preserved.

**Lock-in amplifier** — an instrument that multiplies a signal by a reference and averages, extracting a small tone from large noise.

**Loop bandwidth** — the frequency up to which a control loop still responds, set by the plant and by the filtering in the measurement path.

**Median filter** — a nonlinear filter that replaces each sample with the median of its neighbours, removing outliers without softening edges.

**Modulation** — variation of one signal's amplitude, frequency or phase by another, producing sum and difference components.

**Moving average** — the mean of the last N samples, the simplest smoothing filter, with a delay of (N-1)/2 samples.

**Multiplexer** — a switch that connects several inputs to one converter in turn, and whose settling time limits accuracy.

**Noise floor** — the level of the smallest measurable signal, set by the converter, the amplifier and the bandwidth.

**Notch filter** — a filter that removes a narrow band, at the cost of a long ringing response.

**Nyquist frequency** — half the sample rate, the highest frequency a sampled signal can represent.

**Order tracking** — sampling at a fixed number of points per revolution so that rotation harmonics stay in fixed bins as speed changes.

**Oversampling** — sampling far above the required rate, which relaxes the analogue filter and can buy resolution.

**Overlap-add** — assembling processed blocks with tapered overlaps so that the joins between them are smooth.

**Phase** — the position of a sine within its cycle, and the quantity that decides whether a control loop is stable.

**Phase lag** — delay expressed as an angle, which grows with frequency and with filter order.

**Q factor** — the sharpness of a resonance; a high Q produces a peak at the cutoff and ringing in time.

**Quantisation** — the rounding of a continuous value to the nearest step of a converter.

**Quantisation noise** — the error introduced by that rounding, about 0.29 steps in amplitude.

**Record length** — the duration of the data transformed, which sets the frequency resolution.

**Resolution** — the smallest change a channel can represent or distinguish.

**Resonance** — a frequency at which a system or a filter responds far more strongly than elsewhere.

**Ringing** — oscillation following a step or a transient, caused by a sharp resonance or a high-Q filter.

**Sample-and-hold** — the circuit that freezes the input while the converter measures it; its aperture jitter sets the highest frequency the channel can handle.

**Sample rate** — the number of samples taken per second, which fixes the bandwidth and the arithmetic.

**Settling time** — the time for a response to come within a stated tolerance of its final value.

**Side lobe** — a secondary peak in a window's response, and the mechanism by which leakage appears.

**Signal-to-noise ratio** — the ratio of signal amplitude to noise amplitude, quoted in decibels.

**Sinc** — the ideal low-pass impulse response, a sine divided by its argument, used as the basis of FIR design.

**Spectrogram** — a sequence of spectra plotted against time, recovering the time axis a single spectrum lacks.

**Spectrum** — the distribution of a signal's amplitude against frequency.

**Synchronous averaging** — averaging triggered by a once-per-revolution pulse, which removes everything asynchronous.

**Time constant** — the time for a first-order response to close 63 per cent of a step; the reciprocal of its bandwidth.

**Transfer function** — the ratio of output to input in the frequency domain.

**Transient** — a brief event whose information is in its shape and timing, and which filtering destroys.

**Window** — a taper applied to a record before transforming, to reduce leakage at the cost of resolution.

**Zero padding** — appending zeros before transforming, which interpolates the spectrum without improving resolution.

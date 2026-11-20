# From Requirement to Coefficients

A junior engineer needed a 50 hertz low-pass and found a set of coefficients on a website. They were correct coefficients for a 50 hertz filter at a 10 kilohertz sample rate. He used them at one kilohertz. The filter became a 5 hertz filter with a large peak near 400 hertz, and the machine's control loop hummed until someone noticed.

The coefficients were not wrong. They were answers to a different question, and the only defence against using them is to be able to derive them.

## Step One: Write the Requirement Properly

A usable requirement has four numbers, and a fifth if phase matters.

> Passband: flat within 0.5 dB to 20 Hz
> Stopband: at least 40 dB down above 200 Hz
> Sample rate: 1 kHz
> Phase: not critical

From those, the design follows mechanically. The ratio between stopband edge and passband edge is ten, and the attenuation needed is 40 decibels. A second-order Butterworth gives 40 decibels at a decade above its cutoff, so it meets the requirement exactly — with no margin, which means the third-order is the honest choice, or the cutoff moved down.

Requirements written as "about 50 hertz" cannot be designed to, cannot be tested, and will be argued about at commissioning. That is not a stylistic preference; it is why the first step is the one that saves the most time.

## Step Two: Count the Order

The order follows from the two attenuations and the frequency ratio. For a Butterworth response of order n, the attenuation at a frequency ratio r is:

> attenuation = 10 x log10(1 + r^(2n)) dB

Worked at r = 10 and n = 2: r to the fourth is 10,000, the log is 4.0, and the attenuation is 40.0 decibels. At n = 3: r to the sixth is a million, and the attenuation is 60 decibels. The extra factor of a thousand in the argument is why one extra pole buys so much.

| Order | At 2x cutoff | At 5x cutoff | At 10x cutoff |
|---|---|---|---|
| 1 | 7 dB | 14 dB | 20 dB |
| 2 | 12 dB | 28 dB | 40 dB |
| 3 | 18 dB | 42 dB | 60 dB |

The table is the Butterworth formula evaluated, not the straight-line sketch. The difference between the two is the 3 decibel offset at the cutoff, which matters near the edge and is negligible far above it: at ten times the cutoff the exact and asymptotic figures agree to a tenth of a decibel.

Reading the table for the requirement above — 40 decibels at ten times the passband edge — the second order meets it exactly and the third gives 20 decibels of margin. The margin is usually worth its extra cost, because component tolerances and sample-rate error both eat into an exact fit.

## Step Three: Compute the Coefficients

For a second-order low-pass with cutoff fc and sample rate fs, the standard design uses the normalised frequency and its cosine and sine:

> w = 2 x pi x fc / fs
> c = cos(w), s = sin(w)
> alpha = s / (2 x Q), with Q = 0.707 for Butterworth
> a0 = 1 + alpha
> b0 = (1 - c) / 2 / a0
> b1 = 2 x b0
> b2 = b0
> y1 coefficient = 2 x c / a0
> y2 coefficient = -(1 - alpha) / a0

Worked, for fc = 50 hertz and fs = 1,000 hertz:

> w = 0.31416, c = 0.95106, s = 0.30902
> alpha = 0.30902 / 1.4142 = 0.21851
> a0 = 1.21851
> b0 = 0.02447 / 1.21851 = 0.02008
> b1 = 0.04017, b2 = 0.02008
> y1 = 1.90211 / 1.21851 = 1.5609
> y2 = -0.78149 / 1.21851 = -0.6414

The filter is then:

> y[n] = 0.02008 x[n] + 0.04017 x[n-1] + 0.02008 x[n-2]
>        + 1.5609 y[n-1] - 0.6414 y[n-2]

Two checks before any code is written. At zero frequency the gain should be one: the sum of the input coefficients is 0.08033, and dividing by (1 - 1.5609 + 0.6414) gives 1.00. And the output coefficient above one — 1.5609 — is a warning for fixed-point work, since a Q15 format cannot represent it.

## Step Four: Check It, Then Implement It

The checks are cheap and catch nearly every error: compute the response at zero, at the cutoff and at ten times the cutoff; feed a step and confirm it settles without overshoot; and confirm the sample rate in the code matches the one used in the design.

The last check is the one that fails. Filters are designed at one rate and run at another when a timer is changed, a decimation stage is added or a scheduler slows down. Every filter should carry its design rate in its name or its comment, and the code should refuse to run if the actual rate differs.

In fixed point, scale the coefficients to the format and keep the state wider than the output. A common arrangement is Q15 coefficients with a 32-bit accumulator and a 16-bit output, which gives enough headroom for the sum of five products.

## Step Five: The Fixed-Point Version

A processor without a floating-point unit needs the coefficients in integer form, and the conversion is where good designs acquire bad behaviour.

Choose a format, conventionally Q15: a signed 16-bit number representing values from -1 to just under +1, with a resolution of 1/32,768.

> coefficient in Q15 = round(coefficient x 32,768)

For the worked example, the input coefficients become 658, 1,316 and 658. The feedback coefficient of 1.5609 cannot be represented at all, because it exceeds the Q15 range — it becomes 51,147, which is a negative number in a signed 16-bit word. The conversion is not wrong; the format is.

The cure is to scale the whole filter. Multiply numerator and denominator by a factor smaller than one, or use a Q12 format for the feedback coefficients where the range covers ±8. Either way, the state accumulator must be wider than the output: a 32-bit accumulator holding sums of five products of Q15 numbers, shifted back to 16 bits at the end.

| Quantity | Floating point | Q15 | Comment |
|---|---|---|---|
| b0 | 0.02008 | 658 | Fine |
| b1 | 0.04017 | 1,316 | Fine |
| a1 | 1.5609 | - | Out of range |
| a1 in Q12 | 1.5609 | 6,394 | Fits |
| State | 1.0 | 32,767 | Saturate |

Two checks catch most fixed-point errors before they reach a machine. Feed a full-scale square wave and confirm the output neither wraps nor sticks at a rail; and run the same data through the floating-point version and compare, sample by sample, looking for a difference that grows.

## Working Notes

1. Design a first-order low-pass with a 10 hertz cutoff at 500 hertz sampling, and compute the coefficient a.
2. For the worked example above, compute the gain at 500 hertz using the asymptote and say why the figure is optimistic.
3. Why must the input coefficients sum to the same value as the feedback terms at zero frequency?
4. A filter designed for 1 kilohertz is run at 900 hertz. What happens to its cutoff and its stability?
5. Scale the three input coefficients of the worked example to Q15 and state the rounding error in each.
6. Write a four-line specification for a filter on a force channel sampled at 2 kilohertz, then state the order it requires.

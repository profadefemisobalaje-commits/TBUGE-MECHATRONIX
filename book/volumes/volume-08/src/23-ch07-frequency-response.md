# Frequency Response Without the Mathematics

Two filters were specified for the same torque channel. Both had a 100 hertz cutoff, both met the specification on paper, and both were built. The first was smooth and quiet. The second rang for twenty milliseconds after every impact, and the control loop closed through it oscillated at 2.2 kilohertz.

The difference was the shape of the response above the cutoff, which the specification had not mentioned and which nobody had checked.

## What a Response Curve Says

A filter's frequency response is two curves: gain against frequency, and delay against frequency. The first says what it keeps, the second says when it arrives.

The gain curve has three regions. Below the cutoff it is flat and near unity. At the cutoff it is down 3 decibels, which is 0.707 in amplitude. Above it, the gain falls at a rate set by the filter's order: 6 decibels per octave per pole, or 20 decibels per decade.

That single number, the slope, decides almost everything about how much a filter costs and how well it removes what it is meant to remove.

| Poles | Slope | At 10× cutoff | At 100× cutoff |
|---|---|---|---|
| 1 | 20 dB/decade | -20 dB | -40 dB |
| 2 | 40 dB/decade | -40 dB | -80 dB |
| 3 | 60 dB/decade | -60 dB | -120 dB |
| 4 | 80 dB/decade | -80 dB | -160 dB |

The table is a design tool. If a disturbance at 500 hertz must be reduced by 60 decibels and the cutoff is 50 hertz, the ratio is ten, so three poles are the minimum and four give margin.

## Resonance, and the Price of Sharpness

A second-order filter with a high quality factor — a high Q — does not fall smoothly. It rises to a peak near the cutoff before falling, and in the time domain it rings.

The peak is 20 times the logarithm of Q in decibels, so Q of 5 gives 14 decibels of gain at the cutoff. A filter that amplifies a disturbance fivefold is rarely what the specification intended, and a mild resonance at 2.2 kilohertz was enough to destabilise the loop in the opening story.

The classical named filters are three answers to the same question, and the differences are worth knowing in one sentence each.

**Butterworth** is maximally flat in the passband: no peak, and a gentle transition. The default choice.

**Chebyshev** allows a ripple in the passband in exchange for a sharper transition. Useful when the sample rate is low and the transition band is narrow.

**Bessel** has the flattest delay, so it preserves the shape of transients, at the cost of a slower transition. The right choice for an impact measurement and the wrong one for removing a tone.

| Type | Passband | Transition | Transient shape |
|---|---|---|---|
| Butterworth | Flat | Moderate | Some overshoot |
| Chebyshev | Rippled | Sharp | Rings |
| Bessel | Flat | Gentle | Preserved |

## Phase, Delay and Why Two Channels Disagree

The gain curves of a Butterworth and a Bessel of the same order can be nearly identical while their delays differ by a factor of two in the transition region.

This matters whenever two signals are compared in time. A phase current and a voltage, a force and a position, two ends of a shaft: if the channels are filtered differently, the comparison contains the difference in delays, and a control loop built on it will be wrong in a way that looks like a mechanical fault.

The practical rules are short. Filter comparable channels identically. Compute the group delay and subtract it when timing matters. And prefer a filter with a linear phase — a symmetric one — when the shape of a transient is the measurement.

## The Biquad, Which Is the Standard Block

Almost every digital filter in a machine is built from second-order sections, called biquads, cascaded as needed. One biquad has five coefficients and two states:

> y[n] = b0 x[n] + b1 x[n-1] + b2 x[n-2] + a1 y[n-1] + a2 y[n-2]

Five multiplications, four additions, four stored values. At 48 kilohertz that is 240,000 multiplications a second per channel, which any processor with a hardware multiplier will do without noticing.

The reason for the second-order form rather than a single high-order equation is numerical: high-order direct forms are extremely sensitive to coefficient rounding, and a fourth-order filter written as one equation can become unstable in single precision where the same filter written as two biquads is perfectly well behaved.

## Cascading Small Filters

Two first-order filters in series give a second-order response with the same corner and twice the slope. Three give a third-order response. This is how most practical filters are built, and it has an advantage beyond convenience.

Each first-order section costs one coefficient and one state, and the design of each is independent: choose the time constants so that the corners coincide, and the result is a Butterworth-like response; choose them spread apart, and the response is gentler still.

The reason to prefer several small sections to one large one is numerical. A single sixth-order equation with seven coefficients is extremely sensitive to rounding; the same filter as three biquads is well behaved. The reason not to prefer them is cost: three sections is fifteen multiplications per sample against seven for the single equation.

| Arrangement | Mults per sample | Corner | Slope at 10x |
|---|---|---|---|
| One first-order | 2 | fc | 20 dB |
| Two first-order | 4 | fc | 40 dB |
| Three biquads | 15 | fc | 120 dB |
| One sixth-order equation | 13 | fc | 120 dB, numerically fragile |

The practical rule that follows: build with sections, keep each section's coefficients in a range where the fixed-point format can represent them, and check the whole cascade's gain at the corner rather than assuming the sections simply add in decibels. They do add — but only in the region where each is already well down.

## What a Datasheet's Cutoff Means

The word "cutoff" is used for at least three different frequencies: the point 3 decibels down, the point where the response leaves the passband tolerance, and the corner of an asymptotic straight-line sketch. They are within a few per cent for a first-order filter and can differ by thirty per cent for a sharp one.

The number that matters is the attenuation at the frequency of the disturbance, not the name of the cutoff. A specification that says "100 hertz cutoff" is a wish; one that says "less than 1 decibel of change below 40 hertz, more than 40 decibels of attenuation above 400 hertz" is a specification that can be designed to and tested.

## Exercises

1. A first-order filter has a 10 hertz cutoff. What is the attenuation at 100 hertz and at 1 kilohertz?
2. How many poles are needed to get 60 decibels at 200 hertz with a 20 hertz cutoff?
3. A second-order filter has Q = 8. What is the peak gain at the cutoff, in decibels?
4. Name the three classical filter types and the measurement each suits.
5. Count the multiplications per second for one biquad at 48 kilohertz, and for eight channels.
6. Rewrite this specification so it can be designed and tested: "a smooth filter near 50 Hz".

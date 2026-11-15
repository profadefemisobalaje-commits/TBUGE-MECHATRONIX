# Recursion: One Line That Filters

A vibration channel in a drive used a single line of code to smooth its signal:

> y = y + (x - y) / 16

That is the whole filter: one subtraction, one shift, one addition, and a state variable. It ran inside a one-kilohertz interrupt, cost fourteen processor cycles, and gave a 15 hertz low-pass that was entirely adequate.

It also, on one machine, sat at the positive rail for an hour after start-up. The state variable was a global, the compiler's start-up code set it to zero, and the first real sample was three thousand counts away from zero. The filter took two seconds to arrive — during which the drive saw a large, smooth, entirely fictional signal and did what it was told.

## The Same Filter, Written Differently

The line above is a first-order recursive filter, usually written with a coefficient:

> y[n] = a x[n] + (1 - a) y[n-1]

With a = 1/16 = 0.0625. The output moves a sixteenth of the way toward each new input, every sample.

Worked, on a step from 0 to 100 with a = 0.1, at one kilohertz:

| Sample | x | y |
|---|---|---|
| 1 | 100 | 10.0 |
| 2 | 100 | 19.0 |
| 3 | 100 | 27.1 |
| 4 | 100 | 34.4 |
| 5 | 100 | 40.9 |
| 10 | 100 | 65.1 |
| 22 | 100 | 90.0 |
| 44 | 100 | 99.0 |

The approach is exponential: each sample closes ten per cent of the remaining gap. After 22 samples the output is at ninety per cent, after 44 at ninety-nine.

## The Time Constant, and Why It Is the Useful Number

The rate of approach is described by a time constant, the time to close 63 per cent of the gap:

> tau = -T / ln(1 - a)

where T is the sample period. For a = 0.1 at one millisecond, tau = 1 ms / 0.105 = 9.5 milliseconds. The equivalent cutoff frequency, for a first-order filter, is 1 / (2 x pi x tau), which is 16.7 hertz.

That pair of numbers — time constant and cutoff — is what a specification is written in, and the coefficient is derived from them, not chosen by taste.

| a | tau at 1 kHz | Cutoff | Settling to 1% |
|---|---|---|---|
| 0.5 | 1.44 ms | 110 Hz | 6.6 ms |
| 0.25 | 3.5 ms | 46 Hz | 16 ms |
| 0.1 | 9.5 ms | 16.7 Hz | 44 ms |
| 0.01 | 99.5 ms | 1.6 Hz | 460 ms |

## What It Costs, and What It Buys

One multiplication, one addition, one state variable, and no history buffer. Compare with a moving average giving the same cutoff: at a kilohertz, a 16.7 hertz cutoff needs a 30-point average, which is 30 adds or a running sum plus a divide.

The recursive filter wins on arithmetic and loses on phase. Its delay at low frequency equals its time constant, 9.5 milliseconds, where the equivalent moving average delays (30-1)/2 = 14.5 samples, or 14.5 milliseconds — so here the recursive filter is actually better. In general, a first-order recursive filter achieves a given attenuation with less delay than a moving average of the same length, and that is why it is the default smoother in control code.

It loses in another way: it has a coefficient that must be chosen and a state that must be initialised, and both are opportunities for a bug. The moving average has neither.

## Three Ways It Goes Wrong

**Starting from the wrong state.** The story at the opening. The cure is one line: on the first sample after start-up, set y to x rather than to zero. Every recursive filter in a machine needs this, and it is usually forgotten until a machine does something strange for two seconds after power-on.

**A coefficient outside the range.** For stability, a must be between zero and two, and for sensible behaviour between zero and one. A value above one makes the output diverge, and a value at or below zero makes it oscillate or freeze. A typo in a scaling constant produces a filter that works on the bench and destroys itself after ten seconds in the field.

**Drift in fixed point.** With integer arithmetic, the term (x - y) divided by 16 truncates toward zero. When the input is close to the state, the correction is smaller than one count and rounds to nothing, so the output sticks a few counts away from the true value and stays there. The standard cures are to keep an internal state with more bits than the output, or to use error feedback: carry the discarded remainder into the next sample.

| Symptom | Likely cause | Cure |
|---|---|---|
| Large transient after power-on | State initialised to zero | Initialise to first sample |
| Output grows without limit | Coefficient above one | Check scaling, clamp |
| Output sticks near but not at the value | Truncation in fixed point | Wider state, error feedback |
| Output oscillates at half the sample rate | Negative coefficient | Check sign convention |

## The Filter That Also Estimates

A recursive filter does more than smooth: it holds a model of what the signal was doing, and that model can be asked for other things.

The clearest example is velocity from position. The arithmetic seems trivial — subtract consecutive positions and divide by the sample period — and it is a disaster, because differencing amplifies noise by the reciprocal of the period. At a one millisecond period, a single count of quantisation error produces a thousand counts per second of apparent velocity.

| Position noise | Period | Velocity noise |
|---|---|---|
| 1 count | 1 ms | 1,000 counts/s |
| 1 count | 100 us | 10,000 counts/s |
| 0.1 count | 1 ms | 100 counts/s |

The standard cure is to difference and then smooth, which is exactly a filtered derivative, or to use a recursive estimator that carries position and velocity as states and corrects both toward each measurement. That estimator is a two-state filter, and with a tuning that weights measurement against prediction it becomes the Kalman filter, which is the same idea with the weights computed from the noise statistics rather than chosen by hand.

The engineering point is that the choice is not between "filter" and "no filter" but between "filter now" and "filter later". A position signal that is differenced without smoothing produces a velocity that must be smoothed, and the delay is the same wherever it is applied — except that applying it before differencing also removes the noise that the differencing would have amplified.

## The Complement, Which Is Free

A low-pass filter's complement is a high-pass, obtained by subtracting:

> high = x - low

One extra subtraction gives a signal with the slow drift removed and the fast content kept, which is exactly what an edge detector or a vibration channel wants. Two such filters in series, one fast and one slow, produce three bands for the price of two filters.

This is the cheapest useful signal-processing trick in embedded work, and it is underused. A position signal split into a slow component and a fast one can be controlled in two ways at once: the slow part with a stiff loop and the fast part with a soft one.

## Problems

1. Compute the first five outputs of y = 0.2 x + 0.8 y for a step to 50, starting from zero.
2. What coefficient gives a 100 millisecond time constant at a 100 Hz sample rate?
3. A filter with a = 0.05 at 2 kilohertz: what is its cutoff frequency?
4. Explain why the state variable must be initialised to the first sample, and what happens for two seconds if it is not.
5. Give the two cures for truncation drift, and say which one costs memory.
6. A high-pass is formed as x minus a low-pass of x. Sketch what a step in x produces at the output, and explain the decay.

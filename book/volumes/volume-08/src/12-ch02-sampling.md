# Sampling, and the Aliasing That Follows

A turbine ran with a subsynchronous whirl at 700 hertz. The monitoring system sampled at one thousand hertz and reported a strong component at 300 hertz. The engineer balanced the rotor for a 300 hertz resonance that did not exist, and the whirl continued.

The 300 hertz was not a mistake in the arithmetic. It was a true statement about a different signal: a 700 hertz sine, looked at a thousand times a second, is indistinguishable from a 300 hertz sine. The samples are identical. No amount of processing afterwards can tell which one produced them.

## The Rule, in Plain Words

A signal sampled at a rate of fs can represent frequencies up to fs/2, and nothing above it. Any content above that limit does not disappear. It appears, folded, at a lower frequency, exactly as if it had been there all along.

This is not a defect of cheap converters. It is arithmetic: two sines whose frequencies sum to the sample rate produce the same sequence of samples, so they are the same data.

The folding rule is simple enough to do on paper. A frequency f above fs/2 lands at:

> folded = |f - k x fs|, choosing k so the result is below fs/2

With fs = 1,000 hertz, the folding table looks like this:

| Actual frequency | Samples per cycle | Appears as |
|---|---|---|
| 100 Hz | 10 | 100 Hz |
| 400 Hz | 2.5 | 400 Hz |
| 500 Hz | 2 | 500 Hz (the limit) |
| 600 Hz | 1.67 | 400 Hz |
| 700 Hz | 1.43 | 300 Hz |
| 900 Hz | 1.11 | 100 Hz |
| 1,000 Hz | 1 | 0 Hz, a constant |
| 1,200 Hz | 0.83 | 200 Hz |

The last rows are the ones that hurt. A signal at exactly the sample rate becomes a constant offset — a "DC drift" that no filter can remove, because as far as the data is concerned it is a constant. A signal at 900 hertz becomes a slow 100 hertz wave that looks like a genuine oscillation, complete with a plausible amplitude.

## Why It Is So Convincing

Aliasing produces clean data. There is no tell-tale fuzz, no missing samples, no error flag. The folded sine has a stable amplitude and a stable frequency and passes every check a signal can be given.

Two observations occasionally reveal it. The first is that the apparent frequency moves when the sample rate changes and the real one does not — which is useful in a laboratory and useless in a machine that has already been built. The second is that a signal near the fold lands low: a 900 hertz component appearing as 100 hertz is a hint, in the same way that a shadow pointing the wrong way is a hint.

A third check is available at design time and is worth more than both: list every frequency the sensor can pick up, including switching supplies, motor commutation, gear mesh and the resonant frequencies of the mounting, and confirm that each is either below half the sample rate or is removed before the converter by something analogue.

## The Filter That Must Come First

An anti-alias filter sits between the sensor and the converter, and it must be analogue. This is not a preference. A digital filter runs on samples, and by the time a sample exists the folding has already happened.

The filter's job is to make sure that whatever is above half the sample rate arrives at the converter small enough to be ignored. "Small enough" is a number: below one least significant bit, or below the noise floor, whichever is higher.

The arithmetic that decides the filter's order is the same arithmetic as any other low-pass. A single pole falls by 20 decibels per decade, so a 5 kilohertz filter attenuates 50 kilohertz by 20 decibels — a factor of ten, which is nowhere near enough for a signal that arrives at a volt when the converter resolves microvolts. Two poles give 40 decibels, four give 80, and 80 decibels is what a serious anti-alias filter usually needs.

| Sample rate | Signal can reach | Filter at | Order for 80 dB |
|---|---|---|---|
| 1 kHz | 500 Hz | 200 Hz | 4 poles |
| 10 kHz | 5 kHz | 2 kHz | 4 poles |
| 48 kHz | 24 kHz | 20 kHz | 6 poles |

## Oversampling, and the Trade It Makes

The standard way to make the analogue filter's job easy is to sample much faster than the signal requires and then reduce the rate digitally.

Take an audio signal with useful content to 20 kilohertz. Sampling at 48 kilohertz needs a sharp analogue filter right at 24 kilohertz, and sharp analogue filters are expensive and drift. Sampling instead at 384 kilohertz leaves 364 kilohertz of room, so a gentle two-pole filter suffices; the digital stage then filters precisely and decimates to 48 kilohertz, keeping one sample in eight.

The cost is arithmetic and memory: eight times the samples to move, and a digital filter to run. The benefit is an analogue filter that can be built with parts that do not need adjusting, which is worth far more than the arithmetic.

Oversampling also buys resolution, for a reason that belongs to the next chapter: averaging samples that contain noise gains bits.

## Sampling a Machine, Not a Signal

A machine rarely delivers samples on a perfect grid. Two variations matter, and both change the arithmetic.

**Non-uniform sampling.** An encoder read by a polling loop is sampled when the loop gets there, not when the clock says. If the loop takes 200 microseconds with a jitter of 30, the effective sampling interval varies by fifteen per cent, and a spectrum computed from those samples has its peaks smeared in proportion.

The cure is either to sample on a timer and interpolate, or to accept the jitter and keep the analysis in the angle domain, where it does not matter.

**Sampling jitter.** Even a perfect clock has jitter, and jitter converts to amplitude error that grows with the frequency of the signal.

> amplitude error = 2 x pi x f x (jitter)

Worked: 1 nanosecond of jitter on a 1 kilohertz signal is 6.3 microvolts per volt, which is 104 decibels down and irrelevant. The same jitter on a 1 megahertz signal is 6.3 millivolts per volt, which is 44 decibels and may well dominate the converter's own noise.

| Jitter | At 1 kHz | At 100 kHz | At 1 MHz |
|---|---|---|---|
| 100 ps | -124 dB | -84 dB | -64 dB |
| 1 ns | -104 dB | -64 dB | -44 dB |
| 10 ns | -84 dB | -44 dB | -24 dB |

The table explains two things that are otherwise mysterious: why high-resolution audio converters specify picosecond clocks, and why a cheap microcontroller's timer is perfectly adequate for a temperature channel.

## Working Notes

1. A signal at 1,150 hertz is sampled at 1,000 hertz. What frequency appears in the data?
2. A vibration monitor samples at 2,000 hertz. Name two frequencies from a gearbox that would be invisible to it.
3. Explain, without mathematics, why a 700 hertz sine and a 300 hertz sine give the same samples at 1,000 hertz.
4. Why must the anti-alias filter be analogue?
5. An engineer doubles the sampling rate to "get more resolution". What does that fix and what does it not fix?
6. A machine shows a 50 hertz oscillation that disappears when the sample rate is changed. What is it likely to be, and what would you do about it?

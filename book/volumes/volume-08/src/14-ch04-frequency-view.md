# The Frequency View

A gearbox passed every check the maintenance team had. The vibration waveform looked like a waveform: no spikes, no steps, nothing above the alarm threshold. When the same signal was plotted by frequency, there was a small peak at the input shaft speed and two smaller peaks either side of it, spaced by the frequency of a bearing cage.

The gearbox failed four months later. The waveform had contained the evidence all along, in three components too small to see in the time domain and unmistakable in the frequency domain.

## A Signal as a Sum of Sines

Fourier's claim, stated for engineers: any signal that repeats, and most that do not, can be written as a sum of sines at different frequencies, each with its own amplitude and its own delay.

The claim is useful because of what it does to the tools. Filters, which are hard to reason about in the time domain, become simple in the frequency domain: a low-pass filter multiplies each frequency by a number, large for the ones it keeps and small for the ones it rejects. Noise, which is unpredictable in time, becomes a description of how energy is spread across frequency. And a machine's faults acquire signatures: a bearing defect has a frequency, an imbalance has one per revolution, a gear has one per tooth.

## Harmonics, and Where They Come From

A pure sine has one frequency. Real signals have many, and the extra ones are not random — they are produced by identifiable mechanisms.

**Nonlinearity.** Any device that does not respond proportionally generates harmonics: 2×, 3×, 5× the input frequency. A magnetic circuit near saturation does it, and so does an amplifier driven too hard.

**Periodic mechanical events.** A gear with twenty teeth produces a component at twenty times its shaft rate. A three-phase motor produces torque ripple at six times the electrical frequency.

**Modulation.** When one frequency varies the amplitude of another, the result contains the sum and difference of the two. That is what produced the sidebands in the gearbox: a bearing fault modulating a shaft-speed component.

**Switching.** A converter or a drive switching at 8 kilohertz puts energy at 8 kilohertz and its multiples, and those frequencies are usually far outside the band of interest — but they fold if the sampling is wrong.

The practical value of the list is diagnostic. A component at exactly twice the supply frequency is a rectifier. A component at the number of teeth times shaft speed is the gear mesh. A component that moves with load is usually electrical; one that moves with speed is mechanical.

## Decibels, the Only Sane Scale

Signal and noise differ by factors that are hard to read as ratios. A microphone might have a signal a million times larger than its noise floor. Written as 120 decibels, the number is at least legible.

The definition, for amplitudes: 20 times the base-ten logarithm of the ratio. For power: 10 times. The factors worth remembering are few.

| Ratio (amplitude) | Decibels | Meaning |
|---|---|---|
| 1.12 | 1 dB | Just detectable |
| 1.41 | 3 dB | Half power |
| 2 | 6 dB | One bit of resolution |
| 3.16 | 10 dB | A factor of ten in power |
| 10 | 20 dB | A decade |
| 100 | 40 dB | Ten thousand in power |
| 1,000 | 60 dB | A thousand to one |
| 10,000 | 80 dB | The useful limit of most analogue design |

Two consequences follow from the table and are used constantly. Attenuation adds: two filters of 20 decibels each in series give 40. And averaging reduces random noise by the square root of the number of averages, so a hundred averages give 20 decibels, which is the same as a factor of ten in amplitude.

## Bandwidth, and What It Costs

The bandwidth of a measurement is the range of frequencies it passes without appreciable attenuation — conventionally, down to 3 decibels, which is a factor of 0.707 in amplitude.

Bandwidth is not free. Wide bandwidth means a high sampling rate, more arithmetic and more noise admitted. Narrow bandwidth means more filtering, more delay, and a slower response to real changes.

The trade appears in every measurement chain. A torque sensor with a 10 kilohertz bandwidth can see the individual combustion events of an engine and is noisy for control purposes. The same sensor filtered to 100 hertz is quiet and cannot see a fault that lasts a millisecond.

| Measurement | Useful bandwidth | Sample rate | Why |
|---|---|---|---|
| Temperature | 1 Hz | 10 Hz | Thermal mass |
| Position | 100 Hz | 1 kHz | Control loop |
| Torque | 1 kHz | 5 kHz | Torsional resonance |
| Vibration | 10 kHz | 50 kHz | Gear mesh |
| Acoustic emission | 200 kHz | 1 MHz | Crack growth |

## Phase, Which Is the Part People Forget

Two filters can have identical gain at every frequency and behave completely differently, because they delay different frequencies by different amounts.

A delay that varies with frequency distorts the shape of a transient even when it preserves the sine content. That is why a measurement of an impact through a filter looks smoothed and late, and why two channels filtered differently cannot be compared in time without correcting for it.

The number to know is group delay: the delay of the envelope. For a simple first-order low-pass with time constant tau, the group delay at low frequency is tau. For a symmetric moving average of N samples, it is (N-1)/2 samples. Both are easy to compute and both are usually omitted from the specification, which is why filter delay is discovered during commissioning rather than design.

## What the Frequency View Hides

A spectrum is an average over the window it was computed from. A single event — one impact, one missed encoder edge, one brief saturation — is spread across the whole spectrum and appears as a slight rise in the noise floor, if it appears at all.

This is the reason both views are necessary. The time domain finds events and the frequency domain finds periodicities, and a maintenance engineer who looks at only one of them will eventually miss a fault that the other would have shown in a second.

## Things to Try

1. A shaft turns at 1,500 revolutions per minute. What is its frequency in hertz, and what is the gear mesh frequency for a 24-tooth gear on that shaft?
2. Convert a signal-to-noise ratio of 500 to decibels, and a 46 decibel ratio back to a factor.
3. A filter attenuates by 3 decibels at 100 hertz, 20 at 1 kilohertz and 40 at 10 kilohertz. What order is it, and what does the first figure tell you?
4. Explain how a bearing fault can produce sidebands around a shaft-speed component.
5. Compute the group delay of an 8-sample moving average at 1 kilohertz, in milliseconds.
6. Give one fault that a spectrum would show and a waveform would not, and one that the reverse is true for.

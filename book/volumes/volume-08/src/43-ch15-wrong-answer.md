# When the Filter Is the Wrong Answer

A load cell on a batching scale read fifty hertz hum. Three weeks went into notch filters: one at 50 hertz, then one at 49.8 because the mains wandered, then a wider one because the machine's speed changed the frequency again. Each filter rang for a hundred milliseconds, so the scale could no longer weigh a fast batch, and the operators stopped trusting it.

The hum came from a cable shield connected at both ends. One afternoon with a meter and a soldering iron removed it, along with the filters, the ringing and the three weeks.

## The Order of Remedies

Signal problems are usually solved in the wrong order, because arithmetic is more interesting than wiring. The order that works is:

**Mechanical.** Isolate the sensor from the vibration, stiffen the bracket, damp the resonance, move the cable away from the drive. Many "noisy signals" are a mounting that rings at 400 hertz.

**Electrical.** Shield and earth correctly, twist pairs, keep signal cables away from power cables, use differential inputs, break ground loops with an isolation amplifier. This is where the majority of hum and offset problems live.

**Transducer.** A thermocouple replaced by a four-wire resistance sensor, a voltage output replaced by a current loop, an analogue signal replaced by a digital bus. Changing the sensor is often cheaper than the engineering it saves.

**Arithmetic.** Filter, average, correlate, transform. Last, because it is the only remedy that costs delay and the only one that cannot remove an error that shares a band with the signal.

| Symptom | First suspect | Not the answer |
|---|---|---|
| 50 or 60 Hz hum | Ground loop, shielding | A notch filter |
| Offset that follows a motor | Common-mode, grounding | Averaging |
| Spikes at switching edges | Coupling, layout | Smoothing |
| Random noise across the band | Amplifier, thermal noise | Higher sampling rate |
| Slow drift | Thermal, reference | A high-pass |

## Why Notch Filters Are a Trap

A notch filter removes a narrow band completely, and its cost is a long ringing response: the narrower the notch, the longer the ring. A notch 1 hertz wide at 50 hertz has a settling time of about a third of a second, which is a long time to wait for a weight.

Two further problems make notches fragile in machines.

The interfering frequency moves. Mains frequency is specified to within a per cent in most countries and wanders continuously within that; a 50.000 hertz notch will be slightly off, and a slightly-off narrow notch attenuates less and rings more.

The machine's own dynamics change. A notch placed at a resonance is correct at one load and wrong at another, and there is no way for the filter to know which it is.

The honest uses of a notch are narrow: a known, stable interference frequency, and a signal whose bandwidth is far from it.

## When Noise Is In Band

If the noise occupies the same band as the signal, no filter can separate them, and the only remaining techniques are statistical: averaging, correlation, or a better sensor.

The distinction is worth writing down as a question, because it resolves most arguments about filtering in one sentence: *what frequency band does the signal occupy, and what band does the noise occupy?* If the answer is "the same", the work is in the transducer or the mechanics, not the arithmetic.

Averaging helps when the signal is stationary and the noise is random, because the noise averages toward zero and the signal does not. The lock-in helps when the signal has a known frequency. Neither helps when the disturbance is a genuine part of the measurement.

## The Symptoms of Over-Filtering

A control loop with too much filtering behaves like a mechanism with too much friction, and the diagnosis is usually made in the wrong place.

The symptoms are a response that lags the command, an error that persists during acceleration, and an instability that appears when the gain is raised to fix the lag. The cause is a phase loss that the tuning cannot recover, and the cure is to look at the measurement chain's delay before touching the gains.

The arithmetic is the same as ever: a filter with a time constant tau contributes a phase lag of about 57 degrees at a frequency of 1/(2 pi tau). A loop that crosses over at that frequency has lost most of its margin to the filter.

## The Whole Book in One Table

Signal processing, done well, is the management of three currencies: samples, multiplications and decibels. Six questions spend them.

| Question | Answer | Cost |
|---|---|---|
| Can I see this frequency? | Sample above twice it | Samples |
| Can I resolve this change? | Bits, gain, averaging | Converter, time |
| Is the noise in band? | Filter, or fix the cause | Filter delay |
| How much noise must go? | 6 dB per bit, 3 dB per doubling | Time, arithmetic |
| How fast must the answer come? | Block size and filter delay | Latency |
| What does it cost to run? | Multiplications per second | Processor |

Three habits make the table usable.

Write the numbers before the code: bandwidth, resolution, noise, deadline. They decide the hardware, and they are cheap to change at that point.

Measure with a known signal, through the whole chain, using the window and scaling the software will really use. This catches every convention error at once.

And keep the time domain and the frequency domain in view together, because one finds events and the other finds periodicities, and a machine will eventually present a fault that only one of them can show.

## Working Notes

1. A scale reads 50 hertz hum. List four remedies in the order you would try them, and say why the notch is last.
2. Estimate the phase lag at 20 hertz of a filter with a 10 millisecond time constant.
3. Give one measurement where averaging cannot help, and say what would.
4. A notch is placed at 50.0 hertz and the mains runs at 49.8. What happens to the attenuation and the ringing?
5. Write the six questions from the table and answer each for a force channel sampled at 2 kilohertz with a 200 hertz requirement.
6. Name a fault that only a waveform shows, and one that only a spectrum shows, from a machine you know.

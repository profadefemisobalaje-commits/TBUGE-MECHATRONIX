# Signals in the Real World

A heated press reported its platen temperature as a smooth line that dipped every time the hydraulic pump started. The thermocouple was fine. The dip was the pump's return current raising the potential of the machine frame by thirty millivolts, and the thermocouple amplifier, which had a gain of two hundred, dutifully amplified the difference between the frame and the platen.

The temperature had not changed. The number had. Everything that followed — the control loop, the alarm, the trend log — was arithmetic performed on a voltage that had stopped being a temperature.

That is the first lesson of signal processing, and it is not about filters: know what your number is before you compute with it.

## What a Sensor Gives You

Every sensor converts one physical quantity into another, and the second one is what the electronics see. A thermocouple gives tens of microvolts per degree. A strain gauge gives a fractional change in resistance, measured as millivolts in a bridge. An accelerometer gives charge, or a voltage, or a number over a digital bus. An encoder gives pulses, which a counter turns into a position.

Three consequences follow, and each of them is a chapter later in this book.

The signal is small, so it is amplified, and everything on the way to the amplifier is also amplified. Grounds, cable runs, motor currents and the mains supply all arrive at the amplifier along with the measurement.

The signal is continuous, so it must be sampled, and sampling has rules that, when broken, produce a wrong answer that looks entirely plausible.

The signal is noisy, so it must be filtered, and filtering costs delay, which a control loop may not have.

| Sensor | What it produces | Typical size | Chief enemy |
|---|---|---|---|
| Thermocouple | Voltage | 40 microvolts per degree | Ground offsets, cold junction |
| Strain gauge bridge | Voltage ratio | 2 millivolts per volt | Lead resistance, temperature |
| Accelerometer | Charge or voltage | 100 millivolts per g | Cable movement, resonance |
| Encoder | Pulses | 1 to 100,000 per turn | Missed edges, index drift |
| Current shunt | Voltage | 50 millivolts at rated | Common-mode step from switching |

## Three Questions Before Any Arithmetic

A signal chain is designed by answering three questions in order. The answers cost money, arithmetic and delay, so they should be written down before a component is chosen.

**How fast does it change?** Not how fast the processor is, but the highest frequency present in the quantity that matters. A temperature changes over minutes. A pressure in a hydraulic line changes in milliseconds. A vibration from a gear mesh changes in microseconds. The rule that follows is unkind: the sampling rate must be more than twice the highest frequency present, and "present" includes everything the sensor can pick up, not only the part you want.

**How fine must it be?** A resolution is a decision about the smallest change that matters. A level measurement that must detect two millimetres over a two-metre range needs one part in a thousand, which is ten bits, before any allowance for noise.

**How quiet must it be?** Noise is specified in relation to the signal, not in absolute terms. A reading of a hundred degrees with a tenth of a degree of noise is excellent; the same tenth of a degree on a signal of one degree is unusable.

| Requirement | Decides | Chapter |
|---|---|---|
| Bandwidth | Sampling rate, anti-alias filter | Two |
| Resolution | Converter bits, gain | Three |
| Noise | Filtering, averaging, shielding | Five to twelve |
| Deadline | Block size, arithmetic budget | Fourteen |

## Four Kinds of Signal

The arithmetic of a signal chain depends on which kind of signal it is, and the four kinds want different treatment.

**Slow and steady.** Temperature, level, weight, gas concentration. The bandwidth is a few hertz, the noise is broadband, and the answer is nearly always a long average. The danger is delay: an average that is long enough to be quiet may be too slow to control with.

**Periodic.** Rotation, vibration, mains hum, pump ripple. The energy sits at a few frequencies, which makes it removable by a filter tuned to those frequencies, and visible in a spectrum even when it is invisible in the waveform.

**Transient.** Impacts, valve closures, electrical faults. The information is in the shape and the timing, so filtering that smooths the shape destroys the measurement. These want bandwidth and a fast sample rate, and they are the reason a control system sometimes needs two signal paths with different filters.

**Counting.** Encoders, flow meters, event counters. The number is exact and the resolution is one count; the noise appears not in the value but in the timing of when it is read, which is the subject of a later chapter on jitter.

## What Arithmetic Cannot Fix

The chain has a rule that is worth stating as bluntly as possible. A filter can remove noise that occupies a different frequency band from the signal. It cannot remove noise that occupies the same band, and it cannot remove an error that has already been turned into a number.

The press temperature is the example. The thirty millivolts of ground offset is not noise in a band; it is a slow, plausible signal that happens to be the pump current. A low-pass filter passes it happily. Averaging makes it more stable, not less wrong. The fix is a differential measurement, a better ground, or isolation — hardware, or wiring, or both.

The general form of this mistake is common enough to name: filtering a signal that is not the signal. It is diagnosed by asking what the number would look like if the transducer were disconnected, and it is cured by finding out why the reading changes when the machine does something unrelated.

## Problems

1. A thermocouple produces 40 microvolts per degree and is amplified by 200. What is the output in millivolts at 250 degrees, and what does a 2 millivolt ground offset correspond to in degrees?
2. A level sensor must resolve 2 millimetres over a 2 metre range. How many counts, and how many bits, before any allowance for noise?
3. Name the four kinds of signal and give one example of each from a machine you know.
4. Why is a long average the wrong treatment for an impact measurement?
5. A reading of 100 degrees has 0.1 degree of noise, and another of 1 degree has the same. Which is usable, and why is the answer not about the noise figure?
6. A pressure reading rises whenever a nearby motor starts. Give two explanations and the measurement that distinguishes them.

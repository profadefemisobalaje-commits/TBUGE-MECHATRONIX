# Quantisation, Bits and the Noise Floor

A weighbridge reported weight in steps of five kilograms. The customer wanted two. The converter was twelve bits over a range of twenty tonnes, and the arithmetic had been done at the outset: twenty thousand kilograms divided by four thousand and ninety-six counts is 4.9 kilograms per count. The instrument could not read two kilograms because nothing in the chain could represent it.

The supplier's answer was to average the readings, which reduced the visible jitter and left the five kilogram steps exactly where they were. Averaging cannot put information back into counts that were never there.

## Bits Are Counts

A converter with n bits produces 2 to the n distinct values across its range. Divide the range by the count and you have the step size, which is the smallest change the instrument can represent, whether or not it can measure it.

| Bits | Counts | Step over 0-10 V | Step over ±10 V | Step over 0-100 mV |
|---|---|---|---|---|
| 8 | 256 | 39 mV | 78 mV | 0.39 mV |
| 10 | 1,024 | 9.8 mV | 19.5 mV | 98 microvolts |
| 12 | 4,096 | 2.44 mV | 4.88 mV | 24 microvolts |
| 16 | 65,536 | 153 microvolts | 305 microvolts | 1.5 microvolts |
| 24 | 16.7 million | 0.6 microvolts | 1.2 microvolts | 6 nanovolts |

The table has a trap in it that catches more designs than any other: the step is a fraction of the range, not of the signal. A hundred millivolt sensor read on a ten volt range has its signal compressed into four hundred counts of a four thousand count converter, and the instrument has thrown away three bits and a half of its resolution before any noise appears.

The fix is gain, applied before the converter, so that the signal fills the range. A programmable amplifier is the standard answer, and its cost is a settling time and a switching artefact, both of which must be allowed for.

## Six Decibels a Bit

Quantisation can be treated as a noise source, and the arithmetic is memorable: each bit buys about six decibels.

A converter's theoretical signal-to-noise ratio is 6.02 times the number of bits, plus 1.76 decibels. Twelve bits give about 74 decibels; sixteen give 98; ten give 62. In practice four to eight decibels are lost to distortion, clock jitter and the converter's own noise, so a twelve-bit part that delivers 68 decibels is doing well.

The quantisation noise itself is one step divided by the square root of twelve, which is about 0.29 steps. That is a small number, and it explains why a converter with a noisy input looks better than one with a clean input used badly: noise that spans a step or two actually improves the average, by a mechanism the next section describes.

| Bits | Ideal SNR | Realistic | Step as a fraction of range |
|---|---|---|---|
| 8 | 50 dB | 45 dB | 1/256 |
| 10 | 62 dB | 58 dB | 1/1,024 |
| 12 | 74 dB | 68 dB | 1/4,096 |
| 16 | 98 dB | 90 dB | 1/65,536 |

## Averaging Buys Bits, Under One Condition

If the input contains noise of at least one step, successive samples land in different counts, and their average is not confined to the step grid. Four samples give one extra bit; sixteen give two; a hundred give three and a bit. This is why a 24-bit converter on a load cell is specified as "19 bits noise-free at 10 hertz": the part has the resolution, the input noise and the settling time decide how much of it is usable.

The condition matters. If the input is perfectly quiet and sits exactly between two counts, averaging returns the same value every time and gains nothing. The cure is dither: a small deliberate noise, added before conversion, that spreads the value across counts so the average recovers the position. The name sounds like a trick and is not; it is the standard way to preserve resolution below one step.

Averaging also costs time and buys delay, which is the recurring trade of this book. A hundred averages at a hundred samples a second is one second of measurement, and a control loop with a one-second measurement has a one-second loop.

## The Front End, Where the Bits Are Lost

A twelve-bit converter on a ten volt range has 2.4 millivolt steps. A 50 millivolt sensor connected directly to it uses five hundred of the four thousand counts, which is nine bits — and only if the amplifier's own noise is smaller than a step, which is unlikely.

The arithmetic of front-end design is therefore a matter of matching the signal to the converter's range, and the tools are few.

**Gain.** A programmable amplifier with the gain set to fill the range recovers the lost bits.

**Differential input.** Measuring the difference between two wires rejects whatever both wires share, which is the definition of common-mode interference. A single-ended input measures one wire against a ground that is carrying the drive current.

**Filtering before the converter.** A simple resistor and capacitor at the input removes radio-frequency interference that would otherwise be rectified by the amplifier's nonlinearity and appear as an offset.

**Layout.** The converter's reference, its ground and its input return must meet at one point, or the switching currents of the processor will be measured along with the sensor.

Crosstalk deserves a number. A multiplexer that has just sampled a 10 volt channel holds charge on its internal capacitance, and when it switches to a 10 millivolt channel that charge enters the source impedance. The result is a step of tens of millivolts that takes milliseconds to settle — which is why a multiplexed instrument that samples at 1 kilohertz and ignores settling reports the previous channel's value on the first sample of each new one. The fix is a longer acquisition time, a lower source impedance, or sampling each channel twice.

| Error | Cause | Cure |
|---|---|---|
| Offset that changes with temperature | Amplifier bias current | Lower source impedance |
| First sample after a channel change is wrong | Multiplexer settling | Longer acquisition |
| Noise that rises with gain | Amplifier noise | A better first stage |
| Reading follows a motor | Common-mode | Differential input |

## The Weighbridge, Done Properly

Return to the twenty tonne weighbridge and the requirement of two kilograms.

Two kilograms in twenty thousand is one part in ten thousand, which is fourteen bits; adding a factor of four for noise margin gives sixteen. So the converter must be sixteen bits, and the load cells must be good enough that their own noise and nonlinearity do not dominate — which in practice means the cells are the limit, not the electronics.

An alternative is to narrow the range. Most of the time a weighbridge carries a few tonnes, not twenty; a dual-range instrument that switches gain above five tonnes reads two kilograms where it matters and accepts coarse steps at the top.

## Exercises

1. A twelve-bit converter spans 0 to 5 volts. What is the step, and what is the largest signal that can be resolved to 1 millivolt?
2. A 50 millivolt sensor is read through a 0-5 V converter. What fraction of the range is used, and how many effective bits are lost?
3. Compute the theoretical SNR for 14 bits and compare with a realistic figure.
4. Explain why averaging four samples gains one bit, and state the condition under which it does not.
5. A 24-bit load cell converter is specified as 19 bits noise-free. Where did the other five bits go?
6. Averaging is proposed to fix a five kilogram step. What is wrong, and what are two real fixes?

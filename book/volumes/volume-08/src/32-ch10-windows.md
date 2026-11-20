# Windows, Leakage and the Amplitude You Actually Get

A calibration laboratory measured a 50 hertz reference and got 0.96 volts on Monday, 1.04 volts on Tuesday, and 0.99 on Wednesday. The source was stable to a thousandth. The analyser had a resolution of 1 hertz, the tone fell at 49.7 hertz, and the answer depended on where the tone sat relative to a bin.

Nothing had changed but the arithmetic of where the tone landed, and it cost the laboratory a week of investigation.

## Why Leakage Happens

A transform assumes the record repeats forever. A record that starts and ends at different values therefore contains a step at the join, and a step contains every frequency. The result is that a single tone spreads across many bins instead of landing in one.

The spreading is called leakage, and it is not a numerical error. It is the transform correctly analysing a signal with a discontinuity in it.

The cure is to taper the record toward zero at both ends before transforming, so that the join is smooth. That taper is a window.

## Three Windows Worth Knowing

**Rectangular** — no window at all. Sharpest resolution, worst leakage: the first side lobe is only 13 decibels below the peak, and the amplitude of a tone between bins can read 3.9 decibels low. Correct when the record contains an exact whole number of cycles.

**Hann** — a raised cosine taper. Side lobes fall to 31 decibels, the amplitude error for a tone between bins is 1.4 decibels, and the main lobe is twice as wide. The workhorse for general spectrum work.

**Flat-top** — a window designed for amplitude accuracy rather than resolution. Amplitude error under 0.01 decibels, main lobe four times as wide. The right choice when the question is "how big is this component" rather than "what frequencies are present".

| Window | Side lobes | Amplitude error | Main lobe | Use |
|---|---|---|---|---|
| Rectangular | -13 dB | 3.9 dB | 1 bin | Exact cycles |
| Hann | -31 dB | 1.4 dB | 2 bins | General |
| Flat-top | -44 dB | 0.01 dB | 4 bins | Calibration |
| Blackman | -58 dB | 1.1 dB | 3 bins | Wide dynamic range |

## The Correction Factors Nobody Remembers

A window scales the signal, so the displayed amplitude must be corrected. The correction for a Hann window is a factor of two in amplitude; for a flat-top it is nearly one, depending on the definition used.

The safe procedure is the one from the previous chapter, extended: apply a known signal, with the window the software will use, at a frequency deliberately between bins, and confirm the displayed amplitude reads true. That single test catches both the window correction and any scaling error, and it is worth more than any table.

## The Alternative: Coherent Sampling

If the record can be made to contain an exact whole number of cycles, a rectangular window is perfect and none of the above matters.

The practical way is to lock the sampling clock to the signal, or to choose the record length and rate so that the ratio of tone frequency to resolution is an integer. In a machine with a shaft encoder this is often possible: sample at a fixed number of points per revolution, and every rotation-harmonic lands exactly in a bin.

Order tracking does exactly this, and it is the reason vibration analysis on variable-speed machines is done in the angle domain rather than the time domain. The spectrum of samples taken per revolution does not smear when the speed changes, because the speed is the unit.

| Sampling | Axis | Effect of speed change |
|---|---|---|
| Fixed rate | Time | Peaks smear and shift |
| Fixed points per revolution | Angle | Peaks stay in their bins |

## Choosing the Record, Which Decides Everything Else

A window is a correction applied after the record has been taken, and the record itself is the decision that matters more. Three numbers have to agree before the transform is computed, and they are usually chosen in the wrong order.

>The record length must be a whole number of the window's period, so that a Hann window begins and ends at zero.
>The tone must be far enough from the edge of the spectrum to keep its main lobe inside, which means avoiding the lowest two bins.
>The record must be long enough that the resolution is finer than the spacing of the components to be separated.

A 1,024-sample record at one kilohertz satisfies the first two easily and fails the third if a bearing tone sits 0.5 hertz from a shaft harmonic: the resolution is one hertz and the two merge into a single peak. The cure is a longer record, not a different window.

| Requirement | Decides | Typical mistake |
|---|---|---|
| Separate two tones | Record length | Reaching for a sharper window |
| Read an amplitude | Window type | Forgetting the correction factor |
| See a transient | Block length | Using a long record and losing the time |
| Suppress a nearby strong tone | Window side lobes | Using a rectangle |

## What Windows Cost

Every window removes information at the ends of the record: the samples with the smallest weights contribute least. The effective record is shorter than the actual one, which widens the main lobe and costs resolution — a Hann window needs about twice the record length to match a rectangular window's resolution.

The trade is therefore the same one as everywhere else in this book: leakage suppression in exchange for resolution, and resolution bought back with time.

## Exercises

1. A 50 hertz tone is analysed with a 1 hertz resolution and falls at 49.6 hertz. What amplitude error does a rectangular window give, and what does a Hann window give?
2. Why does a record that does not start and end at the same value leak?
3. State the side lobe level and main lobe width of the three windows in the table.
4. Explain why order tracking removes the smearing caused by a changing speed.
5. A laboratory needs amplitude accuracy of 0.1 decibels. Which window, and what does it cost in resolution?
6. A colleague zero-pads a record and reports that the peaks are now sharper. What has actually improved?

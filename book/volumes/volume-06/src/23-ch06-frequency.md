# Frequency Response: Thinking in Sine Waves

Ask an engineer why a loop oscillates at four hertz and the honest answer is usually "we don't know, but it started when we increased the gain". The disciplined answer comes from a different question: what does the loop do to a signal at four hertz?

Frequency response is the habit of describing a machine by how it responds to sine waves of different frequencies. It sounds like a mathematical convenience. It is actually the only practical way to reason about delay, because delay is invisible in a step response until it makes something unstable.

## The Basic Fact

For a linear system, a sine input produces a sine output of the same frequency, with a different amplitude and a different phase. That is all.

Two numbers per frequency:

**Gain** — output amplitude divided by input amplitude. One means the system passes the signal unchanged; below one it attenuates; above one it amplifies.

**Phase** — how far the output lags or leads. Negative means lagging, which is the usual case for a machine.

Plot both against frequency, with frequency on a logarithmic axis, and you have a Bode plot. Read it and you know how the machine will behave in a loop.

## A Worked Sketch

Take the motor with a 0.4-second time constant. Its gain at frequency f is

> |G| = 1 / sqrt(1 + (2 x pi x f x tau)^2)

and its phase is

> phase = -arctan(2 x pi x f x tau)

| Frequency | Gain | Gain in dB | Phase |
|---|---|---|---|
| 0.1 Hz | 0.97 | −0.3 dB | −14° |
| 0.4 Hz | 0.71 | −3 dB | −45° |
| 1 Hz | 0.37 | −8.6 dB | −68° |
| 2 Hz | 0.20 | −14 dB | −79° |
| 5 Hz | 0.08 | −22 dB | −85° |

The frequency at which the gain falls to 0.71, or minus three decibels, is the **bandwidth**: 0.40 hertz for this machine. Below it the machine follows; above it, it increasingly cannot.

The phase is the more important column. At one hertz the machine is already sixty-eight degrees late, and that is before any delay, filter or sampling is counted.

## Why This Is the Right Language for Control

Three reasons, each of which answers a question that a step response cannot.

**Delay is linear in frequency.** A fifty-millisecond delay costs 18 degrees at one hertz, 36 at two, 90 at five. You can read the cost straight off the plot, and you can see immediately why fast loops are hard: the faster the loop, the more the delay costs.

**Margin becomes visible.** The point where the loop's gain crosses one tells you where to look for the phase. If it is minus a hundred and twenty degrees there, you have sixty degrees of margin. If it is minus a hundred and seventy, you have ten and a bad afternoon ahead.

**Disturbance rejection has a shape.** A loop with integral action has very high gain at low frequency, which means it pushes back hard against slow disturbances like a sagging load or a warming motor. It has low gain at high frequency, which means it ignores sensor noise. The shape of the plot is the description of what the loop is good at.

| Frequency band | What lives there | What the loop should do |
|---|---|---|
| Below 0.1 Hz | Load changes, thermal drift | Reject strongly (high gain) |
| 0.1 to 2 Hz | Setpoint following | Track (gain near one) |
| 2 to 20 Hz | Structural resonance, sensor noise | Attenuate, do not amplify |
| Above 20 Hz | Electrical noise, quantisation | Ignore entirely |

## Resonance, Which Breaks the Rules

A rigid machine behaves as described above. A compliant one does not: at some frequency it rings, and around that frequency the gain rises above one and the phase falls sharply.

A robot link with a resonance at 45 hertz might amplify disturbances by a factor of six at that frequency and lag by a hundred and eighty degrees just above it. A loop with enough bandwidth to reach 45 hertz will oscillate there, and tuning the loop harder will not help: the resonant mode is a physical property of the structure.

The remedies are mechanical and electrical. Stiffen the structure; add damping material; mount the sensor closer to the thing being controlled; or lower the loop bandwidth so that the gain has fallen well below one before the resonance is reached. The last is the one that costs performance, and it is usually the one that works.

## From Plot to Setting

The procedure for using a Bode plot to choose a gain is short.

Measure or estimate the plant's gain and phase over the frequency range of interest.

Add the known lags: sensor filter, sampling, delay.

Choose the crossover frequency — where the loop gain is one — from the phase available. A common rule is to keep the phase margin at 45 degrees, which usually places the crossover a factor of three to five below the frequency where the phase reaches minus 135 degrees.

Set the gain so that the loop crosses at that frequency.

The fourth step is arithmetic: if the plant's gain at the chosen frequency is 0.05, and the loop must have unity gain there, the controller's gain must be 20.

The fifth step, which the procedure omits and which matters more than the other four, is to verify on the machine. The model's phase may have missed the bracket, the load or the delay in the network cable.

## Stiffness, in Units You Can Feel

A loop's ability to resist a push is called its stiffness, and it is the frequency-domain property most easily understood by hand.

Suppose a joint is pushed with a torque of 10 newton-metres — a person leaning on the arm, a part resisting during assembly. The loop responds by commanding a correction proportional to the resulting displacement. If the loop's effective stiffness is 200 newton-metres per radian, the arm moves

> 10 / 200 = 0.05 radians = 2.9 degrees

before the correction balances the push. Raise the stiffness to 1,000 and the same push produces 0.01 radians, about 0.6 degrees — a noticeably firmer machine.

Stiffness is not a gain in the controller; it is a property of the closed loop, and it varies with frequency. At low frequency, where the loop has high gain, the stiffness is high and the arm barely yields. At high frequency, where the gain has fallen, a quick push meets only the machine's own inertia and the arm moves freely. This is why a robot feels rigid to a slow shove and springy to a tap.

The same arithmetic explains a limitation. A loop that is stiff at all frequencies would need infinite gain, which would mean infinite bandwidth and perfect sensing. Real stiffness is bought near the frequencies where disturbances live — usually below a couple of hertz — and abandoned above them.

## Exercises

1. A first-order machine has a time constant of 0.1 seconds. Compute its gain and phase at 1 Hz and at 5 Hz.
2. A plant has a gain of 0.02 at 3 Hz. What controller gain gives unity loop gain there?
3. A delay of 80 milliseconds: compute the phase lag at 1, 2 and 4 Hz. At what frequency does it reach 90 degrees?
4. Explain why integral action improves disturbance rejection at low frequency and makes oscillation more likely overall.
5. A resonance at 30 Hz amplifies by a factor of 5. What loop bandwidth would you consider safe, and why?
6. Sketch, in words, what the Bode plot of a well-tuned position loop should look like from 0.01 Hz to 100 Hz.

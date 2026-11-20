# Stability, and What Makes a Loop Misbehave

A gantry crane was fitted with an anti-sway controller: measure the load's swing, correct the trolley, and the load settles rather than oscillating for half a minute. On the test load it worked well. On a long, heavy load it made the swing worse, and the harder the controller tried, the larger the swing became.

The mechanism is instructive. The controller measured the trolley's motion and inferred the load's swing from it, because there was no sensor on the load. With a long load, the delay between trolley movement and load response was longer than the controller assumed. The controller was correcting a swing that had already changed phase, which is to say it was pushing at the wrong moment — and pushing at the wrong moment is the definition of instability.

Stability is not a mysterious property. It is a question about timing: does the correction arrive while it still helps, or after it has started to hurt?

## The Feedback Sign

A feedback loop subtracts the measurement from the setpoint. That subtraction assumes the measurement responds in the same direction as the input: push right, move right.

If the response is delayed by half a cycle, the correction arrives when the error has reversed, and it now adds to the error instead of reducing it. Push right, and by the time the push takes effect the load is already moving left, so the push increases the leftward motion. The next correction is larger. This is a runaway, and it looks exactly like the crane.

Every unstable loop is this, in some form. The gain determines whether the mis-timed correction grows or fades; the phase determines whether it is mis-timed in the first place.

## Four Signatures in a Step Response

Stability is visible before it is calculated, if you know what to look for.

| Response | Description | Interpretation |
|---|---|---|
| Overdamped | Rises slowly, no overshoot | Stable, sluggish |
| Underdamped | Rises quickly, overshoots, settles | Stable, well tuned |
| Sustained oscillation | Constant amplitude, endless | Marginally stable, at the edge |
| Growing oscillation | Amplitude increases each cycle | Unstable |

The third row is the dangerous one in practice, because it looks acceptable in a short test. A loop oscillating at constant amplitude for ten seconds appears to be "settling"; it is not, and any small change — a warmer motor, a heavier part, a slightly higher gain — will tip it into the fourth row.

The diagnostic that catches this is simple: log the oscillation for two minutes, not twenty seconds, and compare the amplitude at the start and end.

## What Eats the Phase

Four mechanisms, all of which appear in real machines.

**Lag.** Any first-order response has a phase lag that grows with frequency, from zero at low frequency towards ninety degrees at high. The motor's 0.4-second time constant contributes sixty-eight degrees of lag at one hertz.

**Delay.** Pure transport or computation delay contributes lag in direct proportion to frequency: at two hertz, a fifty-millisecond delay costs thirty-six degrees.

**Sampling.** A digital loop that updates every ten milliseconds behaves like a delay of about half a sample, plus whatever jitter the timing has.

**Resonance.** A compliant mount or a flexible link has a frequency at which it rings. Above that frequency the phase falls rapidly, sometimes by a hundred and eighty degrees in a narrow band.

| Source | Lag at 1 Hz | Lag at 2 Hz |
|---|---|---|
| First-order, 0.4 s | 68° | 79° |
| Delay, 50 ms | 18° | 36° |
| Both together | 86° | 115° |

Read the last row and note the conclusion: at two hertz, the loop already has a hundred and fifteen degrees of lag, leaving sixty-five degrees before the phase reaches the point of no return. Every additional lag source — the sensor's filter, the valve's response, the sample rate — eats into that margin.

## Margins, and Why They Are Quoted

Two numbers summarise how far a loop is from instability.

**Phase margin** is how much additional lag could be added at the frequency where the loop gain is one, before the loop oscillates. It is quoted in degrees, and 30 to 45 degrees is the usual target.

**Gain margin** is how much the gain could be increased before the loop oscillates. It is quoted in decibels, and 6 to 10 decibels is normal — a factor of two to three.

A margin is a statement about the unknown. The model used to compute it is incomplete; the machine will change; the load will vary. A loop with a phase margin of five degrees is not "almost stable"; it is stable today.

The practical test that requires no model at all: raise the gain slowly until the loop oscillates continuously, note that gain, and set the working gain at a third to a half of it. This is crude, effective, and responsible for a great deal of working machinery. It is also risky on a machine that can damage itself, which is why it belongs on a test rig and not on a production cell.

## The Instabilities That Are Not in the Textbook

Four failures that surprise people because the loop is textbook-stable.

**Compliance in the mount.** A sensor bolted to a bracket that flexes measures the bracket as well as the machine. The flex adds a resonance inside the control bandwidth, and the loop oscillates at the bracket's frequency — typically 20 to 60 hertz, audible as a buzz.

**Two loops fighting.** A position loop commanding a velocity loop, with the velocity loop tuned too slowly, produces a slow oscillation that looks like a badly tuned position loop. Tuning the outer loop harder makes it worse. The problem is the inner loop, and it must be fixed first.

**Interacting axes.** On a machine where two axes share a structure, correcting one deflects the other. Each loop sees the other's disturbance as an error and corrects it, and the pair oscillates at a frequency neither would produce alone.

**The load that arrives later.** A conveyor belt's mass changes with what is on it. A loop tuned empty is over-gained when full and under-gained when empty. The symptom is a loop that works in the morning and misbehaves after lunch.

## The Idea Behind the Criterion

There is a graphical way to decide stability that requires no algebra and gives better intuition than the formula it replaces.

Plot the loop's response as a curve in the complex plane: for each frequency, a point whose distance from the origin is the gain and whose angle is the phase. As frequency rises, the curve sweeps round, usually spiralling inwards as the gain falls.

The dangerous point is the one at a distance of one from the origin, on the negative real axis: that is where a signal returns to its own input exactly inverted and undiminished, which is the definition of a self-sustaining oscillation.

The criterion is then a question of geometry: does the curve encircle that point? If it does not, the loop is stable. If it does, the loop oscillates. And the further the curve stays from the point without encircling it, the more margin you have.

Two consequences follow, and both are more useful than the theorem.

The distance from the curve to the dangerous point is the margin, visually. A curve that passes close to the point is a loop that is nearly oscillating, whatever its gain and phase margins say when quoted separately.

The curve's shape tells you what to fix. If it passes close to the point at a frequency where the phase is falling steeply, there is a resonance there. If it approaches slowly across a wide band, the problem is delay. Two different shapes, two different remedies: stiffen the structure, or shorten the delay.

This is the picture engineers carry in their heads when they say a loop "looks tight". It is the same information as a Bode plot, rotated.

## Problems

1. A loop has 50 milliseconds of delay and a first-order lag of 0.25 seconds. Compute the total phase lag at 1 Hz and at 3 Hz.
2. At what frequency does the loop in question 1 reach 180 degrees of lag, ignoring any other dynamics?
3. A loop oscillates continuously at a gain of 12. What gain would you choose if you wanted a gain margin of 6 decibels?
4. Explain why a constant-amplitude oscillation observed for twenty seconds should be investigated rather than accepted.
5. A sensor is mounted on a bracket with a resonance at 40 Hz. Describe what you would see in a step response and what you would do.
6. Two axes of a gantry share a crossbeam. Explain how correcting one axis can destabilise the other, and give one mechanical and one software remedy.

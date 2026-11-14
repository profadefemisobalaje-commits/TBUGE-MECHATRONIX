# Digital Control: Sampled, Delayed, Quantised

An extrusion line developed an oscillation in its melt-pressure loop at a frequency that did not change when the gain was adjusted. It was 12.5 hertz, exactly one eighth of the loop's update rate of 100 hertz, and it was there because the pressure sensor's signal was being read every ten milliseconds while the drive was being updated every forty, and the two rates had been set independently by two different engineers.

Nothing in the continuous-time theory of the previous chapters predicts that number. The oscillation was created by the sampling itself.

## A Control Loop Is a Sequence

In a computer, a loop is not continuous. It repeats:

read the sensor; compute the error; compute the output; write the output; wait.

Everything in that sequence takes time, and the sum is the **loop period**. Its reciprocal is the loop rate.

Three consequences follow immediately, and they are all phase lag.

**The hold.** Between updates, the output is constant. On average, the command is applied half a sample late, which is equivalent to a delay of half the loop period.

**The computation.** Reading, filtering and arithmetic take time. Ten milliseconds of loop period may contain three milliseconds of computation.

**The actuator's own response.** A valve or drive takes time to act, and that time is in series with everything else.

| Loop rate | Period | Hold delay | Phase at 5 Hz |
|---|---|---|---|
| 1,000 Hz | 1 ms | 0.5 ms | 1° |
| 100 Hz | 10 ms | 5 ms | 9° |
| 50 Hz | 20 ms | 10 ms | 18° |
| 20 Hz | 50 ms | 25 ms | 45° |

Read the last row and imagine adding it to a machine that already has 60 degrees of lag: the loop is unstable before any gain is applied.

## Choosing a Rate

The rule of thumb that survives contact with practice: sample at ten to twenty times the bandwidth you need.

A position loop that must follow at 2 hertz wants 20 to 40 hertz of update rate. A current loop in a servo drive that must respond at 500 hertz wants 5 to 10 kilohertz. A temperature loop with a 300-second time constant is content with once a second.

The rule has an obvious failing: it is often quoted as "ten times the frequency of interest", and people apply it to the highest frequency in the machine rather than to the loop's bandwidth. Sampling at ten times a structural resonance is generous; sampling at ten times the control bandwidth is the actual requirement.

## Aliasing, Revisited

The sampling theorem's practical form: a signal that changes faster than half the sample rate is not merely missed, it is misrepresented. A 30-hertz oscillation sampled at 40 hertz appears at 10 hertz — and a controller responding to that 10-hertz phantom is responding to something that is not there.

This is not hypothetical in machines with compliance. A bracket resonance at 60 hertz, sampled at 100 hertz, appears at 40 hertz, inside the control bandwidth, and the loop dutifully fights a vibration that exists only in its own data.

The cure is a low-pass filter before the sampler, set below half the sample rate. That filter adds phase lag, which is the price; the alternative is a control loop reacting to an artefact.

## The Discrete Controller

The three terms, written for a computer:

> error = setpoint − measurement
> integral = integral + error × dt
> derivative = (error − previous_error) / dt
> output = Kp × error + Ki × integral + Kd × derivative

Two practical points that are almost always got wrong the first time.

The gains depend on dt. Halve the loop period and the integral term doubles for the same Ki, and the derivative halves. A controller moved from a 100-hertz loop to a 200-hertz loop without rescaling its gains will behave differently, and the difference will look like a mystery.

The derivative on raw error spikes at every setpoint change. Compute it on the measurement instead, or filter it with a time constant of a few samples.

| Issue | Symptom | Fix |
|---|---|---|
| Gains not scaled with dt | Retuning needed after any rate change | Scale Ki and Kd by dt |
| Derivative on noiseless assumption | Buzz, motor heating | Filter, or drop the term |
| Integral running while saturated | Overshoot after large moves | Anti-windup |
| Loop time varying | Irregular oscillation | Fixed-rate scheduling |

## Jitter, the Quiet One

A loop that runs "every ten milliseconds" rarely does. The operating system schedules other work, the network delivers a packet late, a garbage collector pauses. Measured jitter of 2 to 5 milliseconds on a nominal 10-millisecond loop is common on general-purpose computers.

Jitter acts as a random delay, and random delay reduces phase margin in a way that averaging hides. The symptom is a loop that is stable in the lab and marginal in the field, with no change to any parameter.

The remedies are engineering rather than mathematics: run the loop in a real-time task, avoid dynamic memory allocation inside it, keep the logging out of the critical path, and measure the loop time — log the maximum, not the mean. A loop whose maximum period is three times its nominal period is not a 100-hertz loop; it is a 33-hertz loop with good manners most of the time.

## Quantisation and the Derivative

The last digital effect is the coarsest: the sensor's resolution.

An encoder with 4,096 counts per revolution, sampled every 5 milliseconds, produces a velocity estimate in steps of 0.088 degrees per 5 milliseconds, which is about 17.6 degrees per second. On a slow-moving axis, the velocity estimate is a staircase: zero, zero, zero, then a jump. Differentiating that gives spikes, and multiplying spikes by a derivative gain gives the buzz that everybody has heard from a badly tuned servo.

The standard remedies: filter, or estimate velocity over a longer interval, or use the drive's own velocity estimate, which is computed with better information than the position alone.

## Timing the Loop on a Real Computer

A control loop is a promise about timing, and a general-purpose computer does not keep promises.

The loop must start at a fixed interval, finish before the next interval, and take roughly the same time every cycle. Three things break that.

**Scheduling.** The operating system may run other work first. A loop that shares a core with a web server will occasionally be late, and its lateness will be correlated with traffic — which is to say, with the busiest production periods.

**Memory.** Allocating memory inside a loop can trigger a collection or a page fault, either of which can take milliseconds. The remedy is to allocate everything at start-up and to touch it once, so that the loop never requests memory.

**Input and output.** Reading a sensor over a field bus may block. Writing to a drive may queue. Both add variability that the arithmetic of the nominal period does not capture.

The practical measures, in order of effect:

Run the loop on a real-time scheduler with a priority above everything else non-critical.

Keep the loop body short — read, compute, write, and nothing else. Logging goes to a buffer that another task drains.

Measure the timing. Record the interval between loop starts, and report the maximum and the 99th percentile, not the mean. A loop with a 10-millisecond mean and a 40-millisecond maximum is a 25-hertz loop with a good average.

| Measure | Reasonable target | Why |
|---|---|---|
| Mean period | Nominal | Should be boring |
| 99th percentile | Under 1.5× nominal | Occasional lateness is tolerable |
| Maximum | Under 2× nominal | Beyond this, margins erode |
| Jitter | Under 10% of period | Below that, phase loss is small |

The last row is the one most often ignored, and the one that explains the loop that works on the bench and misbehaves in the cell. The bench had nothing else running.

## Problems

1. A loop runs at 50 Hz. What is the equivalent hold delay, and what phase lag does it contribute at 2 Hz?
2. A machine has a 45-hertz resonance. At what sample rate would it be safely above the sampled band, and what anti-alias filter cutoff would you choose?
3. A controller has Ki = 0.5 at a 100-hertz update. What should Ki be at 200 hertz if the behaviour is to be identical?
4. Explain, with the arithmetic, why a velocity estimate from an encoder is a staircase at low speeds.
5. A loop's nominal period is 10 ms but its maximum is 28 ms. What bandwidth would you design for, and why?
6. Two engineers set the sensor read rate to 100 hertz and the drive update to 25 hertz. Describe the artefact this produces and how you would detect it from a log.

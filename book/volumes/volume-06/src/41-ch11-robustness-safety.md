# When the Model Is Wrong: Robustness and Safety

A hydraulic press had run for six years when a pressure transducer failed. It failed in the way that instruments most often fail: not by dying, but by sticking at its last reading. The controller saw a constant pressure, decided everything was fine, and continued to command more flow. The relief valve did its job, and the only damage was to the pump, which was replaced along with the transducer.

The failure was not in the control loop. It was in the assumption that a number from a sensor is a fact.

## The Model Is Always Wrong

Every controller contains a model — sometimes explicitly, usually implicitly in its gains — and every model is wrong in some particular way.

| Source of error | Typical size | Consequence |
|---|---|---|
| Gain variation with load | ±30% | Overshoot or sluggishness |
| Dead time underestimated | 10–50 ms | Reduced stability margin |
| Friction changing with temperature | ±40% | Stiction, limit cycles |
| Resonance shifting with payload | 10–30% | Oscillation at new frequency |
| Sensor gain drift | 1–2% per year | Steady-state error |

Robustness is the property of working despite these. It is not a single number; it is a set of design habits.

**Margins.** The gain and phase margins of Chapter Five are exactly the currency of robustness. A loop with six decibels of gain margin still works when the plant's gain rises by a factor of two.

**Modest bandwidth.** A loop running well below the frequency where the phase collapses tolerates more error in the model. Fast loops are fragile because they operate where the model's uncertainties are largest.

**Integral limits.** An integral that can grow without bound is a loop that will eventually command something impossible.

**Feedforward for the known.** The more of the command that comes from a computed model, the less the feedback has to invent, and the smaller the gains can be.

## Sensor Failures, and How They Look

Sensors fail in five ways, and only the first is obvious.

**Dead.** No signal, or a signal outside the plausible range. Detected by a range check.

**Stuck.** The value stops changing. Detected by a rate check: if a temperature has not moved by a hundredth of a degree in ten minutes while the heater is at full power, the sensor is not measuring.

**Drifting.** The value is plausible and slowly wrong. Detected only by comparison with a reference or a second sensor.

**Noisy.** The value is right on average and unusable instant by instant. Detected by a variance check, and mitigated by filtering.

**Plausibly wrong.** The value responds to something other than the controlled variable — a thermocouple reading the heater rather than the product. Detected by reasoning, and not by any automatic check.

| Check | Catches | Cost |
|---|---|---|
| Range | Dead, disconnected | Trivial |
| Rate of change | Stuck | Trivial |
| Cross-channel comparison | Drift, single failure | Moderate |
| Physical plausibility | Wiring swapped, wrong sensor | Moderate |
| Periodic calibration | Drift | Scheduled |

The second and third rows are the ones worth implementing first, because they catch the failures that a control loop cannot see. A loop with a stuck sensor is a loop with no feedback, and it will hold its last output until something else intervenes.

## Actuator Failures

Three, with different consequences.

**Stuck.** The output does not respond to command. In a position loop, the error grows until the integral saturates, and the machine pushes at full authority against whatever is stuck.

**Runaway.** The output goes to maximum regardless of command — a shorted thyristor, a jammed valve spool. Nothing in the controller can stop it; only a physical protection can.

**Degraded.** The actuator responds but weakly: a worn pump, a clogged filter, a failing brake. The loop compensates by asking for more, and the compensation hides the degradation until there is nothing left to ask for.

All three have the same answer in principle: the controller must be able to tell that its commands are having no effect. That is a comparison of commanded against achieved, applied to the actuator rather than the sensor.

## The Safety Layer Is Separate

A control loop is not a safety system, and treating it as one is a category error with consequences.

Safety functions must be independent of the controller: a hard-wired emergency stop that removes power, a mechanical relief valve, a limit switch that cuts the drive, a light curtain with its own logic. They must fail safe — loss of power must stop the machine, not leave it running — and they must be testable, with a documented test that is actually performed.

Three principles, in order of importance:

The machine must be safe when the controller is doing something stupid. Every control loop will, at some point, do something stupid.

The machine must be safe when the controller is dead. A watchdog that requires a heartbeat from the computer, and removes power when the heartbeat stops, covers this case.

The machine must be safe when someone is inside it. Lockout, guards and procedures, which are not control engineering at all and are more effective than any algorithm.

## Silent Failures Are the Dangerous Kind

A failure that announces itself is an inconvenience. A failure that does not is an accident.

The pattern to look for is a loop that keeps working after its input has stopped being true. The stuck pressure transducer was one. Others:

A position encoder that loses counts and reports a position offset by a constant. The loop holds the offset faithfully; every part is made in the wrong place.

A camera whose focus has drifted, reporting blurred edges that the algorithm interprets as soft material.

A load cell whose zero has shifted, so every part is 50 grams heavy.

Each is detectable, and none is detected by the loop itself. What detects them is a reference: a known artefact measured every cycle, a periodic check against a gauge, a comparison between two independent measurements.

For every measurement the system depends on, ask how you would know if it were wrong. If the answer is "the product would be wrong", it needs a reference.

## Redundancy, and Its Arithmetic

When a measurement matters enough, it is measured twice. The arithmetic of doing so is worth knowing, because redundancy is often proposed without it.

Suppose a sensor has a 1% chance of failing in a year, independently of any other.

One sensor: the probability of a silent failure during the year is 1%, or roughly 3.5 days of the year spent measuring nothing while the loop believes otherwise.

Two sensors, with a check that alarms when they disagree by more than a threshold: the failure is detected unless both fail in the same way at the same time. The probability of both failing is 0.01 × 0.01 = 0.0001, or one in ten thousand per year.

Three sensors with majority voting: a single failure is outvoted and the loop continues, so the machine is safe and running. Two simultaneous failures are needed to mislead it, at roughly three times the two-sensor probability, or 0.03% per year.

| Arrangement | Undetected failure per year | Availability | Cost |
|---|---|---|---|
| One sensor | 1% | High | 1× |
| Two, with comparison | 0.01% | Lower: disagreement may stop the machine | 2× |
| Three, majority vote | 0.03% | Highest | 3× plus voting logic |

The table contains the reason redundancy arguments go wrong. Two sensors catch failures but also produce spurious trips whenever the two disagree for benign reasons — a drifting zero, a temperature difference, a loose connector. A plant that installs two sensors to improve safety often finds its availability has fallen, and then disables the comparison, which is the worst of both worlds.

Majority voting costs more and avoids the trip, because the third sensor breaks the tie. It also imposes a discipline: the three sensors must be genuinely independent, which means separate wiring, separate power and, ideally, separate measurement principles. Three identical sensors on one cable are one sensor with a spare.

And no redundancy helps against a common cause: a design flaw, a batch of defective parts, a calibration procedure that was wrong for all three. Independence is a property of the whole arrangement, not of the count.

## Exercises

1. A loop has 3 dB of gain margin. How far can the plant gain rise before instability? Is that enough for a load that varies by a factor of 2?
2. Describe a rate-of-change test for a stuck furnace thermocouple, with the threshold and the reasoning.
3. An encoder loses 20 counts in one noisy transition. What does the loop do, and how would you detect it?
4. Why must an emergency stop not be a software command?
5. An integral term saturates the actuator for eight seconds. Describe the motion that results and two changes that prevent it.
6. Design a reference check for a robot placing parts to ±0.1 mm.

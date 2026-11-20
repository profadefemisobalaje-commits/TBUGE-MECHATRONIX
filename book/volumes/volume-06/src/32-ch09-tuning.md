# Tuning, and the Discipline of Getting It Right

Three engineers tuned the same servo axis on the same afternoon. The first produced a loop that was fast, overshot by fifteen per cent and buzzed faintly at standstill. The second produced one that was smooth, slow and lagged visible behind the command. The third produced one that was stable, reasonably quick, and completely different from either.

All three were "tuned". Only one was tuned to a specification, and the specification was what the axis actually had to do.

## Metrics, Before Methods

A tuning argument without numbers is an argument about taste. Six numbers settle most of it.

**Rise time** — from 10% to 90% of the step.

**Overshoot** — the peak beyond the target, as a percentage.

**Settling time** — until the response stays within a band, usually 2% or 5%, of the target.

**Steady-state error** — the residue after everything has settled.

**Disturbance rejection** — the peak deviation when a known load is applied.

**Control effort** — the size of the commands, which determines heating, noise and wear.

| Metric | Typical demand | Why it matters |
|---|---|---|
| Overshoot | Under 5% | Avoid impact at end stops |
| Settling time | Under 0.4 s | Cycle time |
| Steady error | Zero at rest | Accuracy |
| Disturbance peak | Under 1° per 5 N·m | Rigidity |
| Control effort | Within drive rating | Reliability |

Deciding these before tuning changes the conversation from "does it feel right" to "does it meet the requirement". It also exposes the cases where the requirements are contradictory — a demand for both 0.1-second settling and zero overshoot is a demand for a machine with more torque than it has.

## The Manual Procedure

The procedure that most experienced engineers use, whether or not they admit it:

Set integral and derivative to zero. Raise proportional gain until the response is fast enough with an acceptable overshoot, or until it starts to ring, then back off.

Add integral action, starting small, until the steady-state error disappears within an acceptable time. Watch for the overshoot growing.

Add derivative only if overshoot or ringing remains, and only with a filtered derivative. Watch the control effort.

Re-check at the extremes of load and temperature, and reduce the gains if necessary to cover them.

Each step is a single-variable experiment, and the discipline is to change one thing at a time and to record what happened. Engineers who change three gains and then declare the result "better" have learned nothing they can reproduce.

## Ziegler-Nichols, and What It Is Good For

The classical recipe starts from the gain at which the loop oscillates continuously — the **ultimate gain** — and the period of that oscillation.

Worked. A loop oscillates continuously with Kp = 8 and a period of 1.2 seconds. For a PID controller the classic table gives:

> Kp = 0.6 × Ku = 4.8
> Ti = Pu / 2 = 0.6 s
> Td = Pu / 8 = 0.15 s

In the parallel form, Ki = Kp / Ti = 8.0 and Kd = Kp × Td = 0.72.

The result is famously aggressive: about 25% overshoot on a step, and a response that many machines cannot tolerate. Two milder variants exist.

| Variant | Kp | Ti | Td | Overshoot |
|---|---|---|---|---|
| Classic | 0.6 Ku | 0.5 Pu | 0.125 Pu | About 25% |
| Some overshoot | 0.33 Ku | 0.5 Pu | 0.33 Pu | About 10% |
| No overshoot | 0.2 Ku | 0.5 Pu | 0.33 Pu | Near zero |

The table is useful as a starting point and dangerous as a destination. Ziegler and Nichols designed it for processes with a particular shape, and for a machine whose dynamics differ — a servo with resonance, a system with a large delay — the result can be unstable.

There is a second method, using the response to a step in open loop, for processes that cannot be allowed to oscillate. Measure the gain K, the apparent dead time L and the time constant T of the response, then:

> Kp = 1.2 × T / L, Ti = 2L, Td = 0.5L

With K = 2, L = 0.3 s and T = 1.8 s, that gives Kp = 7.2, Ti = 0.6 s, Td = 0.15 s. Note how the ratio T/L dominates: a process with a long delay relative to its time constant gets a low gain, which is exactly the physics of Chapter Five.

## Tuning to a Bandwidth

The method used when the requirement is known rather than discovered.

Choose the crossover frequency from the phase margin you want, as in Chapter Six. Set the gain so the loop crosses there. Place the integral time so that the integral action begins a decade below the crossover, and the derivative time so that derivative action begins a decade above it.

The result is a loop that meets a specification, and the process is repeatable, which is the point: a tuning you can reproduce is worth more than one that happens to be excellent.

## What Tuning Cannot Do

Four problems that look like bad tuning and are not.

**Backlash.** The loop cannot know where the output is; no gain compensates for a measurement that is not of the controlled variable.

**Stiction.** Small corrections produce no motion, so the loop over-corrects and jumps. More gain makes it worse.

**Resonance inside the bandwidth.** The loop will oscillate at the resonance whatever the gains. Reduce the bandwidth or stiffen the structure.

**Saturation.** The loop spends part of every large move outside its authority. Anti-windup and feedforward help; tuning does not.

The professional response to each is to say what the limit is, in numbers. "This axis can reach 8 radians per second and not more, because the mount resonates at 45 hertz and the sensor is on the wrong side of it" is a sentence that ends the argument. "It is as good as it gets" does not.

## Recording the Result

A tuning that is not written down is a tuning that will be rediscovered badly.

The record needs five lines, and every one of them will be wanted later.

The gains, with their units and the parameter names used by the drive, because three manufacturers use three different definitions of integral time.

The test conditions: payload, speed, temperature, and which axis.

The metrics measured, using the definitions from the start of this chapter, so that "settling time" means the same thing in two years.

What was tried and rejected, with the reason. The rejected settings are often more useful than the accepted ones, because they mark where the limit is.

The date and the person. Tuning is engineering work, and engineering work is attributed.

A loop with such a record can be retuned in an hour after a gearbox change, by someone who has never seen the machine. A loop without one is retuned from scratch by trial, and the trial is usually worse than the original, because the person doing it has less time than the person who did it the first time.

## Things to Try

Take any system with a visible response — a quadcopter simulator, a game with a physics engine, a small DC motor with an encoder — and perform the manual procedure on it, recording the metrics after each change. The exercise teaches more than the theory, because it shows how strongly settling time and overshoot trade against each other and how quickly the third significant change makes the first two irrelevant.

Then tune the same system twice: once by Ziegler-Nichols, once to a specification of 10% overshoot and a given settling time. Compare the control effort. The difference is usually larger than the difference in response, and it is what the machine's gearbox will experience.

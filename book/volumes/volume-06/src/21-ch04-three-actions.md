# The Three Actions

A filling machine delivered 997 millilitres when asked for a litre. Not 990, not 1,010. Consistently, repeatably, 997. The operator had adjusted the setpoint to 1,003 and the machine delivered a litre, and everybody was content until an audit noticed that the machine had been "corrected" by an offset rather than repaired.

The offset was not a fault. It was the steady-state error of a proportional controller doing exactly what proportional controllers do: supplying output in proportion to error, and therefore requiring an error to exist. The machine had no integral action, so the error was permanent, and the operator had supplied the missing term by hand.

This chapter is the arithmetic of the three terms — proportional, integral, derivative — and of the very different jobs they do.

## Proportional: Output in Proportion to Error

> output = Kp × error

The proportional term is immediate, simple, and always leaves a residue. The residue is computable, which is the point of this section.

Take a motor with a gain of 2 rpm per per cent of drive, controlled by a proportional controller with Kp = 4, commanded to 1,000 rpm.

At equilibrium the drive output D produces the speed, and the error is what remains:

> speed = 2 × D
> D = 4 × (1,000 − speed)
> speed = 8 × (1,000 − speed)
> 9 × speed = 8,000
> speed = 889 rpm

An error of 111 rpm, or 11%. The arithmetic generalises: for a proportional loop with plant gain K and controller gain Kp, the steady-state error as a fraction of the setpoint is

> fractional error = 1 / (1 + K × Kp)

With K × Kp = 8, that is 1/9, or 11%. To reduce the error to 1%, the loop gain must be 99 — a Kp of about 50 for this motor. At that gain, the loop will almost certainly oscillate, because the motor's lag and the loop's delay have not gone away.

This is the central tension of proportional control, and it is worth stating as a rule rather than a formula: **error and stability are bought with the same currency.**

## Raising the Gain, and What Happens

Increase Kp and watch four things.

The response gets faster, because a small error produces a larger correction.

The steady-state error shrinks, as the arithmetic above predicts.

The overshoot grows, then becomes ringing, then becomes sustained oscillation, then becomes instability.

The response to noise grows, because noise is an error like any other and the controller cannot tell the difference.

| Loop gain | Steady-state error | Response | Comment |
|---|---|---|---|
| 2 | 33% | Sluggish | Safe, uselessly slow |
| 8 | 11% | Reasonable | The worked example |
| 20 | 5% | Brisk, slight overshoot | Often the practical choice |
| 50 | 2% | Ringing | Marginal on a real machine |
| 100 | 1% | Oscillating | Unstable in practice |

The table is the whole reason integral action exists: below a gain where the loop misbehaves, the error cannot be removed by the proportional term alone.

## Integral: Output in Proportion to Accumulated Error

> output = Ki × (sum of past errors)

The integral term keeps adding the error over time. A small persistent error eventually accumulates into a large correction, which is exactly what is needed to eliminate the residue.

Steady state, with integral action, requires the error to be zero — because if it were not, the integral would keep growing and the output would keep changing. That is the whole proof, and it is why machines with integral action reach their setpoints exactly.

The cost is time and overshoot. The integral term has memory, so it keeps pushing after the error has gone, and the loop overshoots. It also makes the loop slower to settle, because the accumulated correction must be unwound.

Worked, in the same motor. With Ki chosen so that the integral contributes 4 rpm per per cent of accumulated error per second, an initial error of 111 rpm accumulates 111 rpm-seconds in one second, which at that gain is a substantial extra push. The motor reaches 1,000 rpm, overshoots to about 1,030, and settles within two seconds — a better outcome than the 889 rpm of proportional-only, at the price of a visible overshoot.

## Windup, Which Is the Classic Bug

Integral action has one failure mode that every control engineer has met.

Suppose the machine is asked for an impossible move: a large step that requires more than the actuator can give. The actuator saturates at 100%, the error remains large because the machine cannot keep up, and the integral term keeps accumulating — it does not know that the output has stopped responding.

When the machine finally arrives, the accumulated integral drives the output hard in the opposite direction. The result is a large overshoot, then a slow unwinding, and often a second overshoot. On a machine with a physical stop, it is an impact.

The remedies are standard and cheap:

Stop integrating when the output is saturated. This is the usual meaning of **anti-windup**.

Limit the integral term to a maximum value, chosen from the actuator's range.

Reset the integral when the loop is disabled or the setpoint changes drastically.

A loop with integral action and no anti-windup is a loop that will one day make a large move, and the behaviour on that day will not resemble the tuning that produced it.

## Derivative: Output in Proportion to Rate of Change

> output = Kd × (rate of change of error)

The derivative term responds to how fast the error is changing, and its effect is anticipation: as the error closes rapidly, the derivative pushes back, reducing overshoot.

It is the least used of the three and the most often misused, for one reason: differentiation amplifies noise. A small high-frequency ripple in the measurement becomes a large, jittery correction, which heats motors and buzzes valves.

Worked. An encoder signal with ±2 counts of noise, sampled every 5 milliseconds, has an apparent rate of change of up to 800 counts per second even when the joint is stationary. Multiplying by a derivative gain of 0.01 produces a spurious output of 8 units of drive — on a stationary machine.

The repairs: filter the measurement before differentiating, with a time constant a few samples long; or use the derivative of the measurement rather than the error, so that setpoint changes do not produce a spike; or omit the derivative term and get damping from the mechanics and the proportional gain.

| Term | Acts on | Removes offset | Adds overshoot | Amplifies noise |
|---|---|---|---|---|
| Proportional | present error | No | Some | Yes |
| Integral | past error | Yes | Yes | Little |
| Derivative | future trend | No | Reduces it | Strongly |

## The Whole Controller, and Its Two Forms

The three terms together:

> output = Kp x e + Ki x (running sum of e) + Kd x (rate of change of e)

In software, the integral is a running sum and the derivative is a difference between successive samples. Two forms are common in industrial practice.

The **parallel** form uses three independent gains, as above.

The **standard** or **ISA** form uses a proportional gain and two times:

> output = Kp x [ e + (1/Ti) x (running sum of e) + Td x (rate of change of e) ]

The standard form is preferable when tuning by hand, because changing Kp scales the whole response and the times have physical meaning: Ti is roughly how long the integral takes to match the proportional contribution, and Td is roughly the lead time it anticipates.

Most industrial controllers expose the standard form; most textbooks use the parallel form. Confusing them is a reliable way to spend an afternoon.

## Exercises

1. A plant has a gain of 5 and the controller a Kp of 2. What fractional steady-state error results? What Kp would give 2%?
2. With the same plant, estimate the settling behaviour if Ki is doubled. What would you expect to see in a step response?
3. A valve saturates for four seconds during a large setpoint change, with an integral gain of 20 units per error-second and an average error of 30 units. How much integral accumulates, and what happens when the valve responds again?
4. An encoder has ±1 count of noise and is sampled at 200 Hz. What is the apparent rate of change, in counts per second? What derivative gain would turn that into 5 units of output?
5. Explain why derivative action on the setpoint (rather than the measurement) produces a spike at every setpoint change.
6. A filling machine settles 0.3% low. Give the proportional-only explanation, and describe the two ways to remove the offset — one in software and one that a careless operator would choose.

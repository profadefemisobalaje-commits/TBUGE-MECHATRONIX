# Modelling: Turning a Machine Into an Equation

Before a loop is built, somebody has to answer a simple question: if I apply a step change to the input, what does the output do, and how fast?

The answer can be measured, calculated, or guessed. All three are respectable, and the guessed answer is usually the worst of the three — not because guessing is wrong, but because it is rarely written down, and so it cannot be checked when the machine behaves differently.

This chapter is about the two models that cover most industrial machines, and about the one number that matters more than any other: the delay.

## The First-Order Lag

Most machines respond to a step in a way that begins quickly and then flattens. A motor accelerating to a commanded speed, a heater warming a small tank, a voltage settling across a capacitor: all of them follow the same curve.

> response(t) = final_value x (1 - e^(-t/tau))

where tau is the **time constant**: the time to reach 63% of the change. After three time constants the response is at 95%; after five, at 99%.

Worked, on a motor. A drive commands 100% and the motor's no-load speed is 2,000 rpm. The measured time constant is 0.4 seconds.

| Time | Fraction of change | Speed |
|---|---|---|
| 0.4 s | 63% | 1,264 rpm |
| 0.8 s | 86% | 1,728 rpm |
| 1.2 s | 95% | 1,900 rpm |
| 2.0 s | 99% | 1,990 rpm |

Two things follow, and both are engineering decisions rather than mathematics.

The motor never quite reaches its final speed, in the same way the thermostat never quite reaches its setpoint. For most purposes 95% is reached, and the last five per cent is not worth waiting for.

The time constant sets the pace of everything the loop can do. A controller cannot make the motor reach speed faster than the motor's own physics allows; it can only shape the approach.

The relationship between time constant and frequency, which Chapter Six develops, is worth having now: a first-order lag with time constant tau behaves like a low-pass filter with a corner frequency of

> f = 1 / (2 x pi x tau)

At 0.4 seconds, that is 0.40 hertz. Above that frequency, the machine simply cannot follow.

## Gain

The second number is the **gain**: how much output change results from a unit of input change.

If the motor turns at 2,000 rpm when the drive commands 100%, the gain is 20 rpm per percentage point. A heater rated 2,000 watts with a control signal from 0 to 100% has a gain of 20 watts per point. A valve that delivers 40 litres per minute when fully open has a gain of 0.4 litres per point.

Gain and time constant together are enough to predict a great deal. A machine with high gain responds strongly and is easy to control precisely, until the gain is so high that small disturbances produce large swings. A machine with a long time constant is slow and forgiving; one with a short time constant is quick and twitchy.

| Machine | Gain | Time constant | Character |
|---|---|---|---|
| Small motor, no load | 20 rpm/% | 0.1 s | Fast, easy, noisy |
| Motor with gearbox and load | 4 rpm/% | 0.6 s | Slower, steadier |
| Large tank heater | 1.5 K/% | 300 s | Very slow, forgiving |
| Hydraulic cylinder | 8 mm/% | 0.05 s | Very fast, stiff |

Reading the table downwards, note how the fast machines are the ones that need care and the slow ones are the ones that need patience. This is not a coincidence; it is the same trade that appears in every engineering discipline, wearing different units.

## The Second Order, and the Overshoot

A machine with mass and a spring — or inertia and elasticity — does not settle. It overshoots, comes back, and rings.

The response is described by two numbers. The **natural frequency** sets how fast it rings, in radians per second. The **damping ratio** sets how much it rings, and it is the number worth remembering.

| Damping ratio | Overshoot | Character |
|---|---|---|
| 0.2 | 53% | Wildly oscillatory |
| 0.3 | 37% | Oscillatory, visible ringing |
| 0.5 | 16% | Practically useful |
| 0.7 | 5% | The usual target |
| 1.0 | 0% | No overshoot, slowest without ringing |

A damping ratio of 0.7 is the standard compromise: fast enough, with about five per cent overshoot. A robot joint driving to a position wants something near it; a crane positioning a load often wants higher, because overshoot in a suspended mass is expensive.

Worked. A joint with a natural frequency of 10 radians per second (about 1.6 hertz) and a damping ratio of 0.3 will overshoot its target by roughly 37% of the step. Commanding a move of 10 degrees produces a peak of 13.7 degrees. If the mechanism stops hard at the end of travel, that overshoot is an impact.

The reason a real machine's damping ratio is rarely what the designer intended is that damping comes from friction, and friction changes: it is higher when the joint is cold and lubricated, lower when it is warm and dry. A loop that relies on friction for damping is relying on the weather.

## Delay, Which Is the Real Enemy

A pure delay does not change the shape of a response; it moves it. The command arrives at the motor late, the sensor reports the result late, or both.

Delay is measured in seconds and specified in the same units, and it is the quantity that limits achievable gain more than any other. Two examples of where it comes from:

Transport delay: a conveyor moving material from a heater to a sensor. At 0.5 metres per second over 1.5 metres, the delay is three seconds.

Computational delay: a vision system that takes 40 milliseconds to produce a measurement, plus 10 milliseconds of network, plus the time until the next control update. Total delay, 50 to 60 milliseconds, which at a control rate of 100 hertz is five or six cycles of blindness.

A delay of 50 milliseconds sounds negligible. At a control bandwidth of 2 hertz, it corresponds to a phase lag of

> 360 × 0.05 × 2 = 36 degrees

Thirty-six degrees of phase, taken out of the stability margin before any other lag is counted. This is why machines with delay cannot be controlled aggressively, and why the honest response to "can we speed up the loop" is often "not without reducing the delay".

## Linearisation, and Its Limits

The models above are linear: double the input and the output doubles. Real machines are not.

A pump delivers less flow per unit of valve opening as the pressure rises. A motor's torque falls as speed rises. A heater's output is radiative at high temperatures and convective at low ones. A valve is sticky near closed and free near open.

The standard approach is to model the machine in a small region around the operating point, where the curve is nearly straight, and to accept that the model is local. A furnace controller tuned for 800 degrees may behave differently at 200, and a robot arm tuned with the arm horizontal may misbehave with it vertical, because gravity's effect on the joint is not the same in both positions.

Writing down *where* the model is valid is part of writing it down. "Gain 20 rpm per per cent, time constant 0.4 seconds, valid between 200 and 1,800 rpm, no load" is a model. The same numbers without the qualifiers are a rumour.

## Exercises

1. A machine has a time constant of 2.5 seconds. What fraction of a step is reached after 5 seconds? After 10 seconds?
2. A drive commands 0–100% and a motor reaches 1,200 rpm. What is the gain? What speed results from 35%?
3. A system with a damping ratio of 0.5 is commanded to move 20 mm. Estimate the peak overshoot in millimetres.
4. A sensor is 4 metres from a heater on a conveyor moving at 0.8 m/s. What is the transport delay, and what control bandwidth does that delay make unrealistic?
5. Explain why a robot joint's damping ratio changes between a cold start and an hour of operation, and what that implies for a tuning constant.
6. A valve's flow is 30 L/min at 50% opening and 45 L/min at 100%. What is the local gain near 50% and near 100%, and why does the difference matter?

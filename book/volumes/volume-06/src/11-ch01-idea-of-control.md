# The Idea of a Controlled Thing

A small workshop was fitted with an electric heater and a thermostat. In January the room sat at sixteen degrees while the thermostat was set to twenty, and the fitter complained that the heater was undersized. It was replaced with a unit twice as powerful. In February the room still sat at sixteen degrees, and now it also swung between fifteen and twenty-two degrees twice an hour.

The second heater had not been the answer, and neither was the first heater at fault. The room was losing heat faster than the heater could replace it on the coldest days — because a window had been left open behind a bench, where nobody could see it.

This is the first fact of the subject, and it is not a fact about controllers: a control system manages a balance, and it cannot create energy that is not there. What it can do is notice the imbalance and act on it, which is what separates a machine that runs from a machine that works.

## The Balance

Everything controlled is a balance between what goes in and what goes out.

In the workshop, heat goes in from the heater and out through the walls, the roof and the window. The room's temperature is the accumulated difference between the two, divided by the room's capacity to store heat. Written as arithmetic, with values chosen to be checkable:

> heat loss = 40 W per degree of difference between inside and outside
> heater power = 2,000 W at full output
> room capacity = 60,000 J per degree

With the outside at five degrees and the room at twenty, the loss is 40 × 15 = 600 watts. The heater needs to supply 600 of its 2,000 watts — thirty per cent — to hold the room still. That is a steady state, and it is the state most control problems are trying to reach.

Now open the window, and suppose it adds another 20 watts per degree of loss. To hold twenty degrees, the heater must supply 900 watts. If it is set to a fixed thirty per cent, it supplies 600, the room settles lower, and the arithmetic says where: at equilibrium, 600 = 60 × (T − 5), so T = 15 degrees. A five-degree error, produced by a physical change and invisible to any setting of the dial.

## Open Loop

A system without feedback applies a fixed input and hopes. The workshop heater on a fixed duty cycle is such a system, and its behaviour is entirely determined by the balance it happens to be in.

Open-loop control is not foolish. It is correct when the relationship between input and output is stable and known: a conveyor motor running at a fixed speed, a pump delivering a fixed flow, a lamp that must be on. It is also correct when feedback is impossible — when there is no sensor, or when the delay is so long that measurement is useless.

What it cannot do is notice that anything has changed. The window, a worn belt, a blocked filter, a colder morning: all of them change the balance, and none of them changes the dial.

| Condition | Open loop | Closed loop |
|---|---|---|
| Setpoint constant, plant constant | Fine | Fine |
| Disturbance appears | Output drifts | Output recovers |
| Plant wears or changes | Output drifts | Output recovers, within limits |
| Sensor fails | Unaffected | Catastrophic unless detected |
| Very long delay | Unaffected | Prone to oscillation |

## Closed Loop, in Three Lines

Feedback measures the output, compares it with the target, and uses the difference.

> error = target − measured
> output = f(error)

The function f is the controller, and everything in the rest of this book is a choice about it. The simplest choice is a constant multiple:

> output = K × error

With K large, small errors produce large corrections, which is why the fitter's instinct — turn it up — is partly right. The limitation is that a proportional controller needs a nonzero error to produce any output at all, so it always settles slightly short of the target. That shortfall is called **steady-state error**, and it is the reason a proportional-only heater never quite reaches its setpoint on a cold day.

## On and Off

The cheapest closed-loop controller is a switch with a dead band. The thermostat turns the heater on below 19.5 degrees and off above 20.5, and the room oscillates gently between the two.

The arithmetic of that oscillation is worth doing, because it explains why the cycle rate matters. With the heater on, the net input is 2,000 − 600 = 1,400 watts into a 60,000 joule-per-degree room:

> rate of rise = 1,400 / 60,000 = 0.023 degrees per second

Rising one degree takes about 43 seconds; crossing a one-degree dead band takes 43 seconds. With the heater off, the loss of 600 watts gives 0.010 degrees per second, so falling one degree takes 100 seconds. The cycle period is about 143 seconds — a bit over two minutes — and the room stays within a degree of the setting.

Now double the heater, as the fitter did. The rise rate doubles, the fall rate is unchanged, and the period drops to about 114 seconds. Nothing has improved; the room still swings, and it swings more often. The oscillation was never about power. It was about the dead band and the lag between the heater switching and the room feeling it.

## Disturbance and Setpoint

Two different things provoke a controller, and the distinction matters because they are handled differently.

A **setpoint change** is a request: the operator wants 22 degrees instead of 20. A **disturbance** is an intrusion: the window opens, the load changes, the incoming material is colder.

Feedforward is the technique for disturbances that can be measured before they act. If a sensor on the window detects it opening, the controller can add heat immediately, without waiting for the room to cool and the error to appear. Feedback then cleans up whatever the feedforward got wrong.

The pattern appears everywhere: a robot arm that adds the computed gravity torque before the position error develops; a furnace that pre-heats when a cold billet is detected on the entry conveyor; a servo that compensates for a known friction. In each case, the model does the predictable part and the feedback does the rest.

## What Feedback Cannot Fix

Three limits, stated now because they are the themes of later chapters.

It cannot act faster than the loop can see. If the sensor updates once a second, the controller is blind for a second, and no gain setting changes that.

It cannot exceed the actuator. A heater at full power is at full power; a valve fully open is fully open. When the demand exceeds the capacity, the loop is open again, whether or not the software knows it.

It cannot survive a lying sensor. A thermostat reading a warm radiator instead of the room will hold the radiator at twenty degrees forever. Feedback trusts its measurement, and a control system that does not check whether its measurement is plausible is a control system waiting to fail.

## Three Jobs a Loop Can Be Given

The word "control" covers three tasks that look alike on a block diagram and behave quite differently in practice. Naming the one you have changes what you tune for.

**Regulation** holds a variable at a fixed value against disturbances. A furnace holding 850 degrees, a tank holding a level, a press holding pressure. The setpoint does not move; the disturbance does. What matters is how quickly and completely the loop rejects disturbances, and how little its output wanders when nothing is happening.

**Tracking** follows a setpoint that moves. A robot joint following a trajectory, a conveyor following the line speed, a telescope following a star. What matters is how far the output lags the command while it is moving — the following error — and how much it overshoots when the command stops.

**Sequencing** moves through a series of states: fill, heat, hold, drain. Here the loop's job is to reach each state and confirm it, and the difficult part is usually the transitions, where one condition hands over to another. A sequencing problem disguised as a tuning problem is common: a machine that "overshoots" at the end of a step may simply be being asked to do the next thing too early.

| Job | Setpoint | Disturbance | The number that matters |
|---|---|---|---|
| Regulation | Fixed | Varying | Recovery time, deviation |
| Tracking | Varying | Present | Following error |
| Sequencing | Discrete steps | Process-dependent | Transition timing |

A loop tuned for regulation — heavy integral action, modest proportional gain — will lag badly when asked to track, because its integral is always catching up with a moving target. A loop tuned for tracking, with high proportional gain and feedforward, will be jumpy when asked to regulate a quiet process. The same machine can need two different settings for two operating modes, and the honest design says so rather than compromising.

## Problems

1. A room loses 50 W per degree, outside 2 degrees. What power holds 21 degrees, and what happens if the heater is limited to 800 W?
2. With a 3,000 W heater, 45 W per degree of loss and 80,000 J per degree of capacity, compute the rise rate and the time to cross a one-degree band.
3. Explain why doubling the heater power does not reduce the amplitude of an on-off oscillation.
4. A conveyor is driven open loop at a fixed speed. Name two disturbances that will change the actual belt speed and describe what an operator would see.
5. Give one example each of a setpoint change, a measurable disturbance and an unmeasurable one, in a welding cell.
6. A sensor updates every 200 ms. What is the fastest oscillation the loop can correct, and why?

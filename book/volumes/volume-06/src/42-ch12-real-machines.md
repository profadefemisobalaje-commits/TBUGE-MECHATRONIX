# Real Machines: Friction, Wear and the Second Year

A machine was commissioned in the spring and ran beautifully for a year. In its second summer the positioning loop developed a slow hunt at standstill — a small oscillation, two or three times a second, visible as a faint shiver at the tool tip. Nothing had been changed. The grease had.

Lubricant viscosity falls as temperature rises. The joint's friction fell with it, and the loop had been relying on that friction for damping, because the derivative term had been set to zero during commissioning "to avoid noise". The margin that had been implicit in the grease was gone.

This chapter is about the things that are true of real machines and not of models: wear, temperature, friction, and the fact that a machine is a different object in its second year.

## Friction, Which Is Three Behaviours

Friction is not one thing, and the three kinds behave differently in a loop.

**Static friction** — stiction — holds the mechanism still until the commanded torque exceeds a threshold. In a joint with 0.8 newton-metres of stiction, any command below that produces no motion at all; the controller integrates, the command grows, and eventually the joint breaks free and jumps.

**Coulomb friction** is roughly constant while moving, opposing motion. It produces a steady offset that reverses direction with the direction of travel, which is why a position error often has the same magnitude in both directions but opposite sign.

**Viscous friction** rises with speed, and is the friendly one: it damps oscillation, which is exactly what was lost in the summer.

| Friction type | Behaviour | Effect on a loop |
|---|---|---|
| Static | Holds until threshold | Sticking, jump, limit cycles |
| Coulomb | Constant opposing motion | Direction-dependent offset |
| Viscous | Proportional to speed | Damping, stabilising |

Three remedies, in increasing cost: keep the loop's own damping adequate so that friction is not load-bearing; add a friction feedforward computed from the velocity; use a joint with lower friction and a torque sensor, and control torque rather than position.

## Backlash and Wear

Backlash is lost motion between the motor and the load, and it grows. A new gearbox with 0.1 degrees of backlash may have 0.3 after two years of reversing loads, and the increase is invisible until a positioning test is repeated.

The symptoms are diagnostic. A position error that depends on the direction of approach. A loop that is stable moving one way and oscillates moving back. A machine that passes its acceptance test and fails its annual calibration.

The remedies are procedural before they are mechanical: always approach a critical position from the same direction, so the backlash is taken up identically each time. The cost is a small overshoot and return, perhaps 150 milliseconds per move, and it removes the error entirely.

The measurement that should be scheduled: command a position from one side, record it, approach the same position from the other side, record again. The difference is the backlash, in units of the encoder, and its growth over years is the wear record.

## Temperature, Which Moves Everything

Heat changes five things at once, and none of them announces itself.

Sensor gain: most sensors have a temperature coefficient, often quoted per degree.

Structure: a 500-millimetre steel frame grows about 6 micrometres per degree — 60 micrometres over a ten-degree swing, which at a 0.05-millimetre resolution is more than a pixel of error.

Drive electronics: current limits and switching behaviour drift, so the same command produces slightly different torque.

Friction: as in the opening story.

Fluids: viscosity changes lift, flow and damping in hydraulic and pneumatic systems.

The engineering answer is not to eliminate the effects but to make them visible: log the temperature, run a warm-up cycle before production, and check a reference artefact at the start of each shift. A machine that warms up for twenty minutes and then holds is a machine whose specification should say so.

## Resonance, and the Payload That Changes It

A structure's resonance depends on what is attached to it. A robot arm with a 1-kilogram tool rings at 45 hertz; with a 10-kilogram fixture it may ring at 28. A loop tuned for the first case has its gain well below one at 45 hertz and well above one at 28, which is exactly the condition for instability.

This is why the specification of a machine must state the range of payloads, and why tuning must be done at the heaviest, not the lightest. It is also why a machine that gains a heavier fixture three years later develops a problem that "nobody changed".

| Change | What moves | What to re-check |
|---|---|---|
| Heavier payload | Resonance, inertia | Gains at worst case |
| Warmer workshop | Friction, structure | Reference position, damping |
| Worn gearbox | Backlash | Approach direction, accuracy |
| New tooling | Resonance, offset | Full re-tune, reference check |

## The Commissioning Record

The document that separates a professional installation from an expensive experiment is a page of numbers recorded on the day the machine was accepted.

Gains, with units and the parameter names as they appear in the drive.

Step response metrics: overshoot, settling time, steady-state error.

Bandwidth or crossover frequency, if measured.

Backlash, in encoder counts and millimetres.

Repeatability: thirty moves to the same point, with the standard deviation.

Reference check: what artefact, what reading, at what temperature.

Without that page, every later problem is argued from memory. With it, "it used to be better" becomes a comparison of two numbers, and the diagnosis is usually immediate.

## A Maintenance Schedule Built From Measurements

Maintenance intervals are usually inherited from a manual or invented by a planner. Both are guesses, and the machine will tell you the answer if you measure it.

The method is a trend. Choose the quantity that fails first — backlash, repeatability, following error at a known speed, motor current at a known load — and record it monthly under the same conditions. Plot it. A quantity drifting steadily gives a date, and the date is the maintenance interval.

Worked. A joint's following error at a standard test move is recorded as 0.08 degrees at installation, 0.11 after a year, 0.15 after two. If the acceptable limit is 0.20 degrees, the trend reaches it in about fourteen months, so the gearbox is scheduled for inspection at twelve. The schedule now has a reason attached to it, which is the difference between a plan and a ritual.

Three quantities are worth trending on almost any machine.

Repeatability, measured by thirty moves to one point. It degrades before accuracy does, and it is the earliest sign of wear.

Backlash, measured by approaching from both sides. It grows slowly and then faster.

Motor current at a fixed load, which rises with friction, misalignment and belt tension. A current trend catches problems that the position loop is still successfully hiding.

| Quantity | Measure how | Frequency | Early warning of |
|---|---|---|---|
| Repeatability | 30 moves, standard deviation | Monthly | Wear, looseness |
| Backlash | Approach both ways | Quarterly | Gearbox, coupling |
| Current at load | Log during a fixed cycle | Continuous | Friction, alignment |
| Reference position | Known artefact | Weekly | Drift, collision |

The last row is the cheapest and the most valuable. A reference artefact measured every week turns a class of silent failures — a bumped mount, a shifted zero, a slow thermal drift — into a number on a chart, and the chart is what allows a problem to be fixed before it becomes a batch of scrap.

## What the Second Year Costs

A machine's control system is specified against its behaviour when new. Its behaviour in the second year is a different specification, and the difference is not a failure of the design; it is arithmetic that was not done.

The costs arrive in a predictable order. Backlash grows, so accuracy falls and the machine compensates by moving more slowly into position, which costs cycle time. Friction rises, so the loop needs more gain to hold the same accuracy, which costs stability margin. Filters are added to hide noise, which costs bandwidth. By the third year the machine is doing the same work with less margin on every axis, and the reason is not one change but the accumulation of several small ones.

Two habits keep this visible.

Record the baseline at commissioning, using the same test every year: a standard move, measured thirty times, with the standard deviation and the following error written down.

Review the trend, not the value. A repeatability of 0.03 millimetres means nothing on its own. A repeatability that has gone from 0.01 to 0.03 in eighteen months means a gearbox inspection and probably a plan for replacement.

The alternative — waiting for a quality problem — means discovering the wear at the moment it produces scrap, which is the most expensive possible time to learn it.

## Things to Try

On any machine with an accessible position readout, perform the backlash test: approach a point from one side, record; approach from the other, record. Do it at the start of a shift and again after an hour of running, and note the difference. The exercise produces two numbers that most installations do not have, and it takes twenty minutes.

Then command a slow move at a very low speed and watch the position error. If it moves in steps rather than smoothly, you are seeing stiction, and every subsequent attempt to tune the loop tighter will make the steps larger.

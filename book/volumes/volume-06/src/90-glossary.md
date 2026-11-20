# Glossary

**Actuator** — the device that converts a command into physical effect: a motor, valve, heater or cylinder.

**Aliasing** — the misrepresentation of a fast signal as a slow one when it is sampled too rarely.

**Anti-windup** — a mechanism that stops an integral term accumulating while the actuator is saturated.

**Backlash** — lost motion between an input and an output, usually in a gear train, that depends on direction.

**Bandwidth** — the frequency at which a system's response falls to about seventy per cent of its low-frequency value.

**Bode plot** — a graph of gain and phase against frequency.

**Cascade control** — nested loops, where a fast inner loop supplies a slower outer one.

**Closed loop** — control in which the output is measured and used to adjust the input.

**Controllability** — the property that the input can influence every state of a system.

**Coulomb friction** — friction that is roughly constant while moving, opposing motion.

**Crossover frequency** — the frequency at which a loop's gain is one.

**Damping ratio** — a number describing how much a second-order system oscillates; 0.7 is the usual target.

**Dead band** — a range of input within which no output change occurs.

**Dead time** — pure delay between an action and its effect.

**Derivative action** — control proportional to the rate of change of error; anticipates, and amplifies noise.

**Digital control** — control implemented in a computer, with discrete samples and a fixed loop period.

**Discretisation** — converting a continuous controller into one that runs at a sample rate.

**Disturbance** — an external influence that moves the controlled variable away from its target.

**Error** — the difference between the setpoint and the measurement.

**Feedback** — using a measurement of the output to modify the input.

**Feedforward** — acting on a known disturbance or a model before the error appears.

**First-order lag** — a response that approaches its final value exponentially, characterised by a time constant.

**Gain** — the ratio of output change to input change.

**Gain margin** — how much the loop gain can rise before instability, in decibels.

**Gravity compensation** — feedforward torque computed from pose and mass to support a mechanism's weight.

**Impedance control** — controlling the relationship between force and displacement rather than position alone.

**Integral action** — control proportional to accumulated error; removes steady-state error and risks windup.

**Integral windup** — the runaway accumulation of an integral term during saturation.

**Jerk** — the rate of change of acceleration; limiting it reduces mechanical shock.

**Limit cycle** — a self-sustaining oscillation caused by nonlinearity such as stiction or saturation.

**Loop period** — the time between successive control updates.

**Observability** — the property that the states of a system can be deduced from its measurements.

**Observer** — an algorithm that estimates unmeasured states from a model and the available measurements.

**Open loop** — control that applies an input without measuring the output.

**Overshoot** — the amount by which a response exceeds its target.

**Phase margin** — how much additional lag the loop can tolerate before instability, in degrees.

**Pole placement** — choosing feedback gains so that the closed-loop dynamics have specified characteristics.

**Proportional action** — control proportional to the present error.

**Rate limit** — the maximum speed at which an actuator can change.

**Repeatability** — the closeness of repeated measurements of the same quantity.

**Resolution** — the smallest change an instrument can report.

**Resonance** — a frequency at which a structure amplifies vibration.

**Robustness** — the property of continuing to work when the model is wrong.

**Saturation** — the condition in which an actuator cannot deliver more, so the loop is effectively open.

**Settling time** — the time for a response to remain within a band around its target.

**Setpoint** — the desired value of the controlled variable.

**State** — the smallest set of variables that, with future inputs, predicts a system's future.

**State feedback** — a control law that acts on a weighted combination of states.

**Steady-state error** — the residual error after a response has settled.

**Stiction** — static friction that must be overcome before motion begins.

**Time constant** — the time for a first-order response to reach sixty-three per cent of its final change.

**Trajectory** — the planned path of a motion in position, velocity and acceleration.

**Ultimate gain** — the proportional gain at which a loop oscillates continuously.

**Watchdog** — a timer that stops a machine when the controller stops signalling that it is alive.

**Zero-order hold** — the assumption that a digital output stays constant between updates.

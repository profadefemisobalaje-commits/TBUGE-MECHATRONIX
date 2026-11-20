# State Space: Many Things at Once

A self-balancing two-wheeled cart is the classic example, and it is worth starting with because it cannot be controlled by the methods of the previous chapters.

The cart has a position, a velocity, a tilt angle and a tilt rate. A proportional controller on position will drive it towards the target and tip it over. A controller on angle will hold it upright and let it wander. Neither works, because the two problems are coupled: moving towards the target requires leaning, and leaning accelerates.

What is needed is a controller that acts on several quantities at once, weighting them according to their importance. That is state feedback, and its vocabulary — state, gains, observability — is the vocabulary of the last fifty years of control theory.

## The State

The **state** is the smallest set of numbers that, together with the future inputs, predicts the future behaviour.

For a mass on a spring, the state is position and velocity. Position alone is not enough: two identical positions, one moving towards the centre and one away, will evolve differently.

For a motor, the state is angle and speed. For a thermal system, it is temperature and sometimes a second, slower temperature representing the mass of the sensor. For the cart, it is four numbers.

Writing the model in state-space form means writing two equations: how the state changes, and what is measured.

> state_change = A × state + B × input
> measurement = C × state

The matrices A, B and C are just a tidy way of writing the dynamics and the sensor. A is how the states influence each other's rates of change, B is how the input affects them, C is which combination the sensor reports.

## A Worked Two-State Example

Take a carriage driven by a motor, with position p and velocity v.

> p_change = v
> v_change = (force − friction) / mass

Ignoring friction and with a mass of 2 kilograms, define the input as force and write the pair:

> p' = v
> v' = 0.5 × force

In matrix form: A = [[0, 1], [0, 0]], B = [[0], [0.5]].

The eigenvalues of A describe the natural behaviour. Here both are zero, which means the carriage neither springs back nor runs away on its own; it simply keeps whatever velocity it was given. That is what an undamped, unfrictioned carriage does, and it is why position control of such a system needs to act on velocity as well.

Now add a spring pulling the carriage to the origin:

> v' = 0.5 × (force − 4 × p)

A becomes [[0, 1], [-2, 0]], and the eigenvalues are plus and minus j times the square root of 2 — a pair on the imaginary axis, which is a system that oscillates forever. Every time you see a pair of complex eigenvalues with no real part, you are looking at a system with no damping.

## Feedback on the Whole State

The control law is a weighted sum:

> force = −(k1 × p + k2 × v)

Choose the weights and you choose where the closed-loop eigenvalues go, which is to say you choose the damping and the speed of the response. This is called pole placement, and for a two-state system it can be done with two equations and a pencil.

The engineering reading is simpler than the algebra. k1 is a spring: it pulls the carriage home, and its size sets how hard. k2 is a damper: it resists velocity, and its size sets how much the system settles instead of oscillating.

A cart, an arm or a drone is the same idea with more terms. The controller computes a desired acceleration from a weighted combination of position error and velocity, and the weighting is the design.

| State | Role in the control law | Physical analogy |
|---|---|---|
| Position error | Pull towards target | Spring |
| Velocity | Resist motion | Damper |
| Angle | Correct orientation | Alignment |
| Angle rate | Resist rotation | Rotary damper |

## What You Cannot Measure

State feedback needs the state. Real machines rarely measure all of it: encoders give position, not velocity; a tilt sensor gives angle, not rate; a temperature sensor gives one temperature, not the two that describe a motor's thermal behaviour.

Two answers.

Derive the missing state. Velocity is the derivative of position, filtered. It is noisy at low speed and lagging at high, and it is what most industrial drives use.

Estimate it. An **observer** runs a model of the machine in parallel with reality, predicts what the sensor should read, and corrects the prediction with the difference between prediction and measurement. It is the same predict-then-correct structure as tracking an object across video frames, and it produces a clean velocity estimate from noisy position data.

Two properties decide whether the whole arrangement can work, and both have plain-language meanings.

**Controllability**: can the input affect every state? A cart whose wheels cannot reverse cannot control its position, only its tilt — the input has no authority over one of the states.

**Observability**: can the states be deduced from the measurements? A machine whose only sensor is a position encoder can have its velocity deduced, because velocity leaves a signature in position over time. A machine with two identical masses connected by a spring and one sensor on one mass may have an internal oscillation that leaves no trace at the sensor, and no observer will find it.

## When to Use This, and When Not

State feedback is worth its complexity when several quantities interact and a single loop cannot express the requirement. Balancing, flight, multi-axis coordination, and anything with a flexible mode inside the bandwidth.

It is overkill for a single axis that a cascade of PID loops handles well, and it is worse than PID when the model is poor, because the gains are computed from the model rather than adjusted against the machine.

| Approach | Needs | Good for |
|---|---|---|
| Single PID | One sensor, one actuator | Speed, temperature, level |
| Cascaded PID | Two sensors, two loops | Position with velocity inner loop |
| State feedback | A model, several states | Balancing, coupled axes |
| State feedback plus observer | Model plus sensor set | Machines without full sensing |

The middle row is the one that runs most of the world's robots, and the next chapter but one is about why it works so well.

## The Estimator in Practice

An observer is a model that runs alongside the machine and is corrected by measurements. Written out, it is three lines:

> predicted_state = previous_state + model × input × dt
> error = measurement − predicted_measurement
> state = predicted_state + L × error

L is the observer gain, and it plays exactly the role the Kalman gain played in tracking an object across video frames: it decides how much to trust the measurement over the model's prediction.

Worked, for a velocity estimate from a position sensor. Suppose the predicted position is 100.4 millimetres, the measured position is 100.0, and L is 0.3. The corrected position is 100.4 − 0.3 × 0.4 = 100.28 millimetres. The correction is applied not only to position but to velocity, by an amount proportional to the same error, which is how the observer infers that the machine is running slightly slower than the model thought.

Two tuning considerations matter more than the algebra.

**Trust.** A large L makes the estimate follow the measurement, including its noise. A small L makes it follow the model, including its errors. The right value is where the model is good and the measurement is poor, and it changes with the machine's condition.

**Model error and bias.** A model with a systematic error — a gain that is 5% low — produces an estimate that lags reality by a constant amount when L is small. Adding integral action inside the observer is common for exactly this reason: it removes the steady bias just as it does in a controller.

The failure mode to know: an observer fed a faulty measurement will produce a smooth, plausible, wrong estimate, and every downstream loop will trust it. An observer does not make bad sensing better; it makes bad sensing less visibly bad, which is not the same thing.

## Exercises

1. A system has states x and y with x' = y and y' = −4x. What are its eigenvalues, and what does the response look like?
2. For the carriage with mass 2 kg, write the closed-loop equations if k1 = 3 and k2 = 2. Are the eigenvalues real or complex?
3. Explain, in two sentences, why a proportional controller on position alone cannot balance an inverted pendulum.
4. A machine measures only position. Describe how an observer produces a velocity estimate and what happens when the model's gain is wrong.
5. Give an example of an uncontrollable state and one of an unobservable state, both from machines you know.
6. A drone must hold position in wind. Which states would you include, and which would you measure?

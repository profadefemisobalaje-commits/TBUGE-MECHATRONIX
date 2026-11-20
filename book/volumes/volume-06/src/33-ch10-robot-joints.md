# Control in Robots: Joints, Legs and Arms

An arm was assembled, powered and commanded to hold its shoulder horizontal. The joint sagged two degrees and stayed there. The controller had integral action, so within a few seconds it corrected the sag, the arm came up, and everybody was satisfied until the arm was asked to move: it lurched upward, overshot by fifteen degrees, and took a second to settle.

The cause was the integral term doing its job on a disturbance it should never have been asked to handle. Gravity is not a disturbance to be integrated out; it is a torque that can be computed.

## Gravity Is Predictable

The torque required to hold a mass at the end of a link is

> torque = mass × gravity × horizontal distance

Worked. A 5-kilogram payload at 0.4 metres, arm horizontal:

> 5 × 9.81 × 0.4 = 19.6 newton-metres

With the arm vertical, the horizontal distance is zero and the required torque is zero. In between, it varies as the cosine of the angle. A controller that must discover this through its integral term will be discovering it continuously, always lagging, and always worst at the moment the arm starts to move.

The remedy is **gravity compensation**: compute the torque from the angle and the mass, and add it to the command as a feedforward term. The feedback loop then only has to handle what the model got wrong — friction, unmodelled payload, the elasticity of the joint.

The same pattern applies to a whole arm. The torques for each joint can be computed from the pose and the known link masses, and each joint's controller receives its share. When the model is good, the feedback gains can be low, which makes the machine quiet and compliant. When the payload is unknown, the feedforward is wrong and the feedback must be able to cope, which is a requirement that should be stated rather than discovered.

## The Cascade Inside One Joint

A single joint usually contains three loops, nested.

| Loop | Rate | Controls | Sensor |
|---|---|---|---|
| Current | 1–10 kHz | Torque | Motor current |
| Velocity | 100–500 Hz | Speed | Encoder derivative |
| Position | 10–100 Hz | Angle | Encoder |

The inner loop is fastest because it is closest to the physics. The rule for nesting is that each loop must be at least five times slower than the one inside it; ten is comfortable.

The reason is stability: the outer loop sees the inner one as part of the plant, and an inner loop that is only twice as fast behaves like a delay, with all the phase consequences of Chapter Six. A position loop at 50 hertz wrapped around a velocity loop at 60 hertz is a badly tuned position loop no matter how its gains are set.

This nesting is also the answer to a common complaint: "the axis is slow but the gains are already high". The inner loop is the constraint, and the outer loop's gain is doing nothing except revealing it.

## Compliance, Impedance and the Case for Softness

A robot that must push against something — assembling a peg into a hole, polishing a surface, handing an object to a person — cannot be stiff. A stiff position controller fights the environment, and the fight is lost by whichever is weaker, usually the part.

The industrial answer is to control the relationship between force and displacement rather than the position itself. In its simplest form, the controller behaves like a spring and a damper:

> commanded torque = K × (target − actual) − D × velocity

With K = 500 newton-metres per radian and D = 20, the joint resists being moved with a stiffness of 500 and settles without ringing. Reduce K and the arm yields more readily; increase it and it holds firm.

**Impedance control** is this idea generalised: choose the stiffness and damping the task requires, and let the position follow whatever the environment imposes. It is why collaborative robots stop when they meet a hand rather than pushing through it, and why assembly tasks that are impossible for a stiff position loop become routine.

The cost is a good torque estimate, which means either a torque sensor or a current-based estimate that is accurate enough. That is why the current loop, the humblest of the three, sits at the top of the table.

## The Arm Is Not a Set of Independent Joints

Everything above treats each joint separately, and for slow motions that is nearly right. For fast motions it is not.

When the elbow moves, the shoulder feels a reaction. When the arm extends, its inertia increases, and a joint tuned with the arm folded is over-gained with it extended. The couplings are captured by an inertia matrix — a table of how each joint's acceleration affects every other joint's torque — and by Coriolis and centripetal terms that grow with the square of speed.

The practical consequences, in order of how often they bite:

Tune at the worst case. An axis should be tuned with the payload and posture that make it hardest to control, not the lightest.

Limit the speed. Coupling terms grow with the square of velocity, so a machine that is well behaved at half speed may be unacceptable at full.

Use feedforward. The computed torque for a trajectory can be calculated in advance from the model, leaving the feedback loops to correct small errors instead of generating the whole command.

## Trajectories, Which Are Half the Control Problem

A joint commanded to move ten degrees in half a second can be commanded badly or well, and the difference is a matter of shape.

The simplest command is a step, which demands infinite acceleration and produces the saturation, overshoot and mechanical shock that follow from it.

A trapezoidal profile accelerates at a constant rate, holds a constant speed, and decelerates. For a move of 10 degrees in 0.5 seconds, the peak speed is 1.5 x 10 / 0.5 = 30 degrees per second, and the acceleration is 6 x 10 / 0.25 = 240 degrees per second squared.

An S-curve profile additionally limits the rate of change of acceleration — the jerk. It is slower for the same move and vastly gentler on the mechanics: gearboxes, belts and bearings all fail from jerk more than from speed.

| Profile | Peak speed | Peak acceleration | Character |
|---|---|---|---|
| Step | Infinite | Infinite | Shock, saturation |
| Trapezoid | 1.5 A/t | 6 A/t² | Standard |
| S-curve | Slightly higher | Similar, but jerked | Smooth, preferred |

The last column of that table is the reason a well-designed robot moves in a way that looks almost lazy. It is not being cautious; it is not exciting the structure, which is the same objective as every stability margin in this book.

## Problems

1. A 3-kilogram payload is held at 0.6 metres. What torque is needed horizontally? What is it at 45 degrees?
2. A joint has a current loop at 4 kHz and a velocity loop at 200 Hz. Is the ratio adequate? What about position at 80 Hz?
3. An impedance controller with K = 200 and D = 15 is pushed 0.05 radians off target. What torque does it produce?
4. A move of 20 degrees must complete in 0.8 seconds. Compute the peak speed and acceleration for a trapezoidal profile.
5. Explain why a joint tuned with no payload can become unstable with a heavy one, using the idea of inertia.
6. Design the loop rates for a joint that must position to 0.05 degrees with a 12-hertz bandwidth. Justify each number.

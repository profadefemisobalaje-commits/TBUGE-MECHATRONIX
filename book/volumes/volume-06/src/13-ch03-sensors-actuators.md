# Sensors, Actuators and the Error You Cannot Remove

A pick-and-place arm visited the same six positions ten thousand times a day. Every hour or so, a part was placed a millimetre off, always in the same direction, always at position four. The controller was fine. The encoder was fine. The gearbox had a worn keyway, and the arm's output shaft could move half a degree before the encoder, which sat on the motor, noticed anything at all.

Half a degree at 200 millimetres of reach is 1.7 millimetres of error, and no gain setting removes it, because it is not a control error. It is a measurement that has stopped describing the thing being controlled.

This chapter is about the physical limits on a loop: what sensors can report, what actuators can do, and how the two combine into an error budget that no tuning can improve.

## Four Words That Are Not Synonyms

**Resolution** is the smallest change a sensor can report. An encoder with 4,096 counts per revolution has a resolution of 0.088 degrees.

**Accuracy** is how close the reported value is to the truth. A sensor can have fine resolution and poor accuracy — a clock that ticks in milliseconds but runs five minutes fast.

**Repeatability** is how closely repeated measurements of the same quantity agree. It is usually the number that matters for control, because a controller responds to changes and can be calibrated for constant offsets.

**Drift** is how accuracy changes over time, temperature and use. A load cell that was calibrated in the workshop and installed on a hot press will drift, and the drift will look like a control error.

| Property | Question | Typical culprit |
|---|---|---|
| Resolution | Can it see the change? | Encoder counts, ADC bits |
| Accuracy | Is the number right? | Calibration, mounting |
| Repeatability | Does it say the same thing twice? | Noise, hysteresis |
| Drift | Does it stay right? | Temperature, ageing |

## Counting the Error

An error budget is a table of every contribution to the difference between the commanded position and the achieved one, in the same units. It is the most useful single document in a motion project, and it is usually missing.

Worked, for a robot joint driven through a 50:1 gearbox with a 4,096-count encoder on the motor:

| Source | Contribution at the joint |
|---|---|
| Encoder resolution | 0.088° / 50 = 0.0018° |
| Encoder noise, filtered | 0.01° |
| Gearbox backlash | 0.50° |
| Link thermal expansion over 300 mm at 10 K | about 0.05° equivalent |
| Servo following error at 50% speed | 0.08° |
| Combined, root sum of squares of the random terms | about 0.51° |

The table is worth reading carefully, because it contains the whole lesson. The sensor's resolution is a thousandth of a degree and contributes nothing. The backlash is a quarter of the total, contributes everything, and is a mechanical fact that no filter, gain or model can fix.

Any two random contributions combine as the square root of the sum of squares, which is why small terms can often be ignored and why one large term dominates. A budget assembled this way tells you where to spend money: not on a better encoder.

## Where Sensors Lie

Four ways, all common.

**Lag.** A thermocouple in a sheath may take five seconds to respond to a change in the medium. The controller sees a delayed truth and acts on it, which is the delay discussed in the previous chapter, wearing a different hat.

**Noise.** Every measurement carries random variation. Filtering reduces it and adds lag; the trade cannot be avoided, only chosen. A filter with a time constant of 20 milliseconds adds about 20 milliseconds of delay to a loop that may only be able to afford five.

**Hysteresis.** Some sensors report different values for the same quantity depending on whether it was approached from above or below. Mechanical gauges, some pressure sensors and most gearboxes do this.

**Mounting.** A sensor measuring the wrong thing measures it very accurately. An encoder on the motor measures the motor; the arm is a spring and a backlash away.

## Where Actuators Fail

Three limits that are frequently discovered during commissioning.

**Saturation.** Every actuator has a maximum. When the controller asks for more than the maximum, the loop is no longer closed: the output is fixed regardless of error. This matters because the controller's internal state — particularly its integral — keeps accumulating during the saturated period, and then has to be unwound when the demand falls. That behaviour is called windup and is treated properly in the next chapter.

**Rate limits.** A valve that takes two seconds to travel from closed to open cannot be commanded faster, and a controller that assumes otherwise will oscillate around a demand the valve is still catching up with.

**Dead band and stiction.** Small commands produce no motion at all, because static friction holds the mechanism. A joint with 0.8 newton-metres of stiction and a 0.05 newton-metre resolution cannot resolve small torque corrections; it can only be nudged, which is why precision positioning often uses a dither or a friction model rather than gain.

| Limit | Symptom in the loop | Remedy |
|---|---|---|
| Saturation | Slow recovery after large demands | Anti-windup, feedforward |
| Rate limit | Oscillation at the demanded rate | Limit the command's slew |
| Stiction | Sticking then jumping | Dither, friction compensation |
| Backlash | Direction-dependent error | Preload, two encoders, approach from one side |

That last remedy is worth a sentence. If a mechanism has backlash, the cheapest fix is often procedural: always approach a position from the same direction, so that the backlash is taken up the same way every time. It costs a little cycle time and removes a whole class of error.

## Calibration, and the Cost of Not Doing It

Calibration ties the sensor's numbers to physical reality: volts to newtons, counts to millimetres, resistance to temperature.

Two rules. Calibrate at the operating point, not at room temperature on a bench, because most sensors' errors are functions of the conditions they will meet. And record the date and the reference used, because a calibration certificate that cannot be found is a calibration that did not happen.

Drift then becomes a scheduled activity rather than a surprise. A check against a reference mass, a gauge block or a known position, performed monthly, will detect the slow failures — a load cell whose zero has shifted, a camera whose mount has moved — before they appear as defects in a customer's goods.

## Fusing Two Measurements

When two instruments measure the same quantity, their combination is better than either — but only if they are weighted by how much each deserves.

The arithmetic is short. If one measurement has a standard deviation of 0.5 millimetres and another has 1.0 millimetre, the weights that minimise the combined uncertainty are proportional to the inverse of the variance:

> weight_1 = (1/0.25) / (1/0.25 + 1/1.0) = 4 / 5 = 0.80
> weight_2 = 0.20
> combined standard deviation = sqrt(1 / 5) = 0.45 mm

The good instrument gets four fifths of the vote, and the combination is better than either — 0.45 against 0.5 for the better one alone. That is the entire content of the method, and it is the same weighted average used in tracking and in observers.

Where this appears in machines: an encoder measuring motor position and a camera measuring the tool's position in the cell; a load cell and a motor current estimate; two encoders on either side of a gearbox, which together reveal backlash as a disagreement.

Three cautions.

The weights assume the errors are independent. Two sensors sharing a power supply, a mounting bracket or a calibration procedure fail together, and averaging them gives confidence without safety.

The assumption of known standard deviations is usually optimistic. Measure them, or use conservative weights.

Fusion hides disagreement. Two instruments that disagree are evidence of a fault, and averaging them produces a plausible number that conceals it. A comparison check alongside the fusion is what turns redundancy into detection.

## Problems

1. A 2,000-count encoder on a 20:1 gearbox: what is the resolution at the output? If backlash is 0.3 degrees, how many counts is that?
2. A joint's error budget contains 0.02° of noise, 0.15° of following error and 0.20° of backlash. Combine the random terms and state the dominant contributor.
3. Explain why a finer encoder does not improve a mechanism whose error is dominated by backlash.
4. A valve takes 1.5 seconds to travel fully open. What is the fastest setpoint change it can track without lagging, in terms of the loop's needed bandwidth?
5. A load cell reads 2.01 kg for a 2.00 kg mass when cold, and 2.03 kg when warm. What kind of error is this, and what would you do about it?
6. Design a monthly check that would detect drift in a robot's positioning within one shift of it becoming a problem.

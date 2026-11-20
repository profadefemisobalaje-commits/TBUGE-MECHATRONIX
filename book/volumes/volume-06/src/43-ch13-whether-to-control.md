# Deciding Whether to Control It At All

A conveyor feeding a furnace had a problem: parts arrived at irregular intervals, and the furnace door opened and closed for each one, losing heat. The proposal was a servo door with a motion controller, a light curtain, a safety-rated drive and a schedule that opened the door only when a part was close. It cost 41,000.

The alternative that was fitted was a counterweighted flap, hinged at the top, opened by the part as it passed and closed by gravity. It cost 900, held the heat better than a powered door because it was lighter and faster, and never needed tuning.

The flap was not a cleverer control system. It was the recognition that the control system was solving a problem that the mechanism could remove.

## When Not to Control

Control is the right answer when a disturbance exists and cannot be prevented, when the actuator has authority over it, and when the measurement arrives in time to act. It is the wrong answer in four common situations.

**The disturbance can be removed.** Vibration isolation, a stabilised supply, a consistent incoming material, a warmer workshop. All are cheaper than a faster loop and do not oscillate.

**The requirement is constant.** If the machine only ever needs one speed, one temperature, one position, and the conditions are stable, a fixed setting with a periodic manual check may be adequate. Many slow processes are controlled because control is available, not because it is needed.

**A passive mechanism solves it.** Counterweights, springs, dampers, accumulators, flywheels, thermal mass. These are control systems made of physics, and they never need retuning.

**The sensing is inadequate.** If the measurement is delayed, noisy beyond use, or of the wrong quantity, a controller will amplify the deficiency. The honest answer is often to fix the instrument or to accept open loop, not to add a filter and hope.

| Situation | Better answer than a control loop |
|---|---|
| Irregular feed causing door losses | Counterweighted flap |
| Vibration from a neighbouring press | Isolated foundation |
| Temperature swings from a shared supply | Local thermal mass |
| Position varies with part size | Mechanical stop, adjustable |
| Slow drift with manual correction | Scheduled inspection |

## The Arithmetic of Justification

Where control is genuinely needed, the case is a calculation, and it has four lines.

Worked, for a positioning system that will reduce scrap on a machining line.

> Production: 200,000 parts per year
> Scrap before: 3% = 6,000 parts, at 2.40 each = 14,400
> Scrap after: 0.5% = 1,000 parts = 2,400
> Annual saving: 12,000

Capital for the retrofit, including the drives, the controller, the commissioning and the training, is 38,000. The simple payback is 3.2 years.

Three things decide whether that case survives scrutiny.

The scrap reduction must be attributable to the control change and not to the operator who was also retrained that month.

The capital must be complete. The servo, the drive and the software are perhaps half of it; mounting, wiring, guarding, integration and the first year of support are the rest.

The benefit must be real rather than theoretical. A machine that produces at the same rate with less scrap saves money; a machine that produces the same parts with a better report does not.

## What the Machine Will Do When It Is Wrong

A control system is a machine that can be wrong in expensive ways, and the design must say what happens then.

Three questions, worth answering in writing before commissioning.

What does it do when the sensor fails? Stop, hold, or continue with the last value? The third is never acceptable for a safety-relevant measurement and is depressingly common for a production one.

What does it do when it cannot reach the target? Alarm, continue, or reduce the target? A loop that silently applies full power forever is a loop that will burn something.

What does a person do when it misbehaves? Where is the stop, who is allowed to touch the gains, and how is the machine returned to a known state?

These are not control theory. They are the difference between a system that can be operated and one that can only be demonstrated.

## Turning Wishes Into Numbers

A requirement such as "the axis should be fast and accurate" cannot be tested, costed or argued with. The following four sentences can:

> Position to ±0.05 millimetres at rest, with a repeatability of ±0.01.
> Reach 90% of a 100-millimetre move in 0.35 seconds.
> Hold position within ±0.02 millimetres when a 20-newton load is applied.
> Recover from a 10-millimetre disturbance within 0.2 seconds without exceeding the end stops.

Each is measurable, each implies a bandwidth, and each can be checked against a machine that does not yet exist. The third sentence is the one most often missing, because it is the one that describes the machine doing its job rather than performing a move.

A specification written this way also decides the sensor. A repeatability of 0.01 millimetres cannot be achieved with an encoder that resolves 0.02, and the contradiction is visible in the document rather than discovered in acceptance testing.

## A Closing Checklist

Ten questions. A project that can answer all ten before the drives are ordered has a reasonable chance of being a good project.

1. What is the controlled variable, exactly, and what is its unit?
2. What disturbs it, how often, and how much?
3. What is the sensor, what is its resolution, and what does it actually measure?
4. What is the actuator's authority, and where does it saturate?
5. How much delay is there between command and effect, in milliseconds?
6. What is the fastest the loop must respond, and does the sample rate support it?
7. What is the gain margin and the phase margin, and how were they established?
8. What does the machine do at the extremes of load, temperature and wear?
9. How would a failure of the sensor or actuator be detected before it becomes a defect?
10. What is the annual saving, the complete capital cost, and the payback?

Notice how few of the ten are about tuning. Tuning is the last ten per cent of a control project and the first thing everybody discusses. The questions above decide whether there will be anything worth tuning.

## For Practice

Take a machine you know — a heating system, a vehicle, a robot, a production line — and answer the ten questions for one of its loops. Where you cannot answer, write down what you would measure.

Then take the machinery on the same machine that has no loop at all and ask whether it needs one. The answer is frequently no, and being able to say so, with a reason and a number, is the mark of someone who has commissioned machines rather than merely programmed them.

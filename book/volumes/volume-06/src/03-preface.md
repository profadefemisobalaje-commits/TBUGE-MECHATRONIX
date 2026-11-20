# Preface

Every machine that works reliably does so because something is watching its output and correcting its input. A thermostat, a cruise control, a drone holding position, a robot arm arriving at a coordinate without overshooting — these are one idea in different clothes: measure what happened, compare it with what was wanted, and act on the difference.

That idea is simple enough to state in one sentence and difficult enough to occupy an engineering discipline for a century. The difficulty is not the comparison. It is everything else: delay between acting and seeing the result, friction that resists small corrections, sensors that report noise as if it were truth, actuators that saturate, models that are right on a test bench and wrong on a cold morning.

This volume is written for people who will build or specify control systems, not for people who will prove theorems about them. It uses arithmetic and graphs. Where a formula appears it is followed by a worked number, and the numbers are small enough to check on paper.

## The order of the book

The first part is conceptual: what feedback is, how a machine becomes an equation, and what sensors and actuators actually contribute to the error you are trying to remove. Nothing here is difficult, and everything here is decisive — most badly tuned loops are badly specified before they are badly controlled.

The second part is the classical toolkit, and it is still the toolkit that runs the world: proportional, integral and derivative action; stability as a property you can see in a step response; frequency response as a way of thinking about delay; and the arithmetic of doing all of it inside a computer at a fixed sample rate.

The third part goes beyond a single loop: multiple interacting states, tuning as a procedure rather than a ritual, and the particular problems of joints and arms, where gravity is always pulling in the same direction and friction is never quite the same twice.

The fourth part is about the world. Models are wrong, machines wear, people press buttons, and a control system that is elegant and unsafe is worse than a switch. The closing chapter is a checklist for deciding whether a control loop is the right answer at all.

## What you need

Arithmetic, a graph, and patience with exponential decay. No calculus is required to follow the arguments, though readers who have met derivatives will recognise old friends. A spreadsheet is genuinely useful: several chapters ask you to compute a response step by step, and a column of numbers teaches more than a paragraph of theory.

## A warning about tuning

The single most common failure in this subject is a loop that has been tuned until the graph looks good, on a bench, once. The graph is a measurement of one machine in one condition. The chapter on robustness exists because of what happens next.

## The promise

By the end you should be able to look at a mechanism, name the loop, estimate its bandwidth and its delay, say what will limit its accuracy, and describe what it will do when something breaks. That is more than most control systems receive before they are shipped.

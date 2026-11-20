# Averaging, in Time and in Frequency

A bearing fault produced a tone at 3.2 kilohertz that was twelve decibels below the noise floor of a single measurement. It was invisible: a single spectrum showed a bumpy floor, and no amount of staring found the tone.

Sixty-four measurements were averaged, and the tone appeared — not because the average made it larger, but because the floor became smoother and the tone, which was at the same place in every measurement, stood out of it.

## The Arithmetic of Averaging Random Noise

Averaging N independent measurements improves the signal-to-noise ratio by the square root of N, provided the noise is random and the signal is not.

The square root is the important part, because it is unkind. Four averages buy 6 decibels. Sixteen buy 12. A hundred buy 20. To buy 40 decibels, which is a factor of a hundred in amplitude, you need ten thousand averages.

| Averages | Improvement | Time at 1 kHz, 1,024 samples |
|---|---|---|
| 4 | 6 dB | 4 s |
| 16 | 12 dB | 16 s |
| 64 | 18 dB | 64 s |
| 256 | 24 dB | 4 min |
| 10,000 | 40 dB | 2.8 hours |

The last column is the point. Averaging works, and it works slowly, and the time is the price. That is why an instrument that advertises "0.001 degree resolution" also advertises a response time of ten seconds: the two numbers are the same number.

## Synchronous Averaging, Which Is Much Stronger

If a periodic event is available — one pulse per revolution from an encoder — the averages can be triggered on it, so that sample k in every block corresponds to the same angular position.

The result is stronger than random averaging, because everything not synchronous with the trigger is removed, not merely diluted. A gearbox spectrum built this way shows the tooth mesh and suppresses the noise, the once-per-revolution imbalance of a neighbouring machine, and the rumble of the floor.

A hundred revolutions give 20 decibels of suppression of everything asynchronous, and the suppression is exact rather than statistical, because the asynchronous content adds with random phase and cancels. This is the basis of every serious vibration monitoring system, and its limitation is equally exact: it can only find faults that repeat with the rotation.

| Method | Removes | Needs |
|---|---|---|
| Block averaging | Random noise | A stationary signal |
| Synchronous averaging | Everything asynchronous | A trigger per revolution |
| Exponential smoothing | Noise and drift together | A time constant, and delay |

## Averaging the Waveform or the Spectrum

Averaging before the transform and averaging after it are different operations, and the difference matters.

Averaging waveforms reduces noise by the square root of N and keeps the signal intact, because the signal adds coherently. Averaging *magnitudes* of spectra reduces the scatter of the noise floor but not its average level, since magnitudes are positive and do not cancel. What appears is a smoother floor, which makes a small peak easier to see — the story at the opening — without any improvement in the signal-to-noise ratio of the underlying measurement.

Choosing between them is a matter of what the question is. To detect a known periodic signal, average the waveform. To estimate the shape of a spectrum, average the magnitudes. To find a transient, average neither.

## Averaging Inside the Machine

On a controller, averaging is rarely a separate instrument; it is a few lines inside a cyclic task. Three arrangements are common, and they differ in what they cost.

**Block averaging.** Accumulate N samples, divide, output, reset. Simple, exact, and it delivers one result every N samples — a factor of N less often than the input, which for a control loop may be too slow.

**Exponential averaging.** The recursive filter of an earlier chapter, run with a coefficient that gives the desired equivalent number of averages. It outputs every sample, costs one multiplication, and never forgets old data entirely.

**Sliding-window averaging.** A ring buffer and a running sum: outputs every sample, forgets data exactly when it leaves the window, and costs two additions and a division. The division can be avoided when N is a power of two.

| Arrangement | Output rate | Arithmetic per sample | Memory |
|---|---|---|---|
| Block | 1 in N | One add, one divide per block | N samples |
| Exponential | Every sample | One multiply, one add | One state |
| Sliding | Every sample | Two adds, one shift | N samples |

The choice is decided by whether the loop needs a fresh number every cycle. If it does, the block average is wrong however accurate it is, because a control loop given a new measurement once every N cycles is a loop running at 1/N of its rate.

## When Averaging Fails

Three conditions break the arithmetic, and each has a recognisable symptom.

**Drift.** If the signal wanders while the averages accumulate, the average contains the wander. The symptom is a result that depends on how long the average ran. The cure is to remove the mean, or to use a high-pass, before averaging.

**Non-stationary noise.** If the noise level changes between averages — a motor starting halfway through — the improvement is less than predicted. The usual fix is to discard records whose overall level is anomalous, which requires a threshold and a reason for it.

**Speed change.** If the machine changes speed, synchronous averaging smears the peaks unless the sampling is angle-based. This is the case that motivates order tracking, and it is the most common reason an averaged spectrum looks blurred.

## Working Notes

1. How many averages are needed for 30 decibels of improvement?
2. An instrument averages 256 blocks of 1,024 samples at 2 kilohertz. How long does one complete measurement take?
3. Explain the difference between averaging waveforms and averaging spectrum magnitudes.
4. Why does synchronous averaging suppress a neighbouring machine's vibration?
5. A 64-average measurement gives a different answer each time it is run. What are two likely causes?
6. A bearing tone is 12 decibels below the noise floor. How many averages make it visible, and how long does that take at 64 blocks per second?

# Sources and Further Reading

Control theory has a long literature and only a small part of it is useful to someone building machines. The list below leans practical.

**Åström, K. J. and Murray, R. M., *Feedback Systems: An Introduction for Scientists and Engineers*, second edition, Princeton University Press, 2021.** Free online, and the best single book on the subject. It explains why feedback works before it explains how to compute it, and its chapter on PID is honest about the gap between theory and tuning.

**Ogata, K., *Modern Control Engineering*, fifth edition, Pearson, 2010.** The standard undergraduate text. Heavy on Laplace and state space, thorough, and useful as a reference when a derivation is needed.

**Franklin, G. F., Powell, J. D. and Emami-Naeini, A., *Feedback Control of Dynamic Systems*, eighth edition, Pearson, 2019.** Strong on frequency response and digital control, with worked examples that resemble real hardware.

**Ziegler, J. G. and Nichols, N. B., "Optimum Settings for Automatic Controllers", *Transactions of the ASME*, 1942.** The original paper, four pages, and worth reading to see what the rules were derived from and what they assumed.

**Skogestad, S., "Simple Analytic Rules for Model Reduction and PID Controller Tuning", *Journal of Process Control*, 2003.** A modern, well-argued alternative to Ziegler-Nichols, with rules that are far less aggressive and much easier to justify in a specification.

**Siciliano, B. and Khatib, O. (eds.), *Springer Handbook of Robotics*, second edition, 2016.** The chapters on joint control, force control and impedance control are the best short treatments available.

**Spong, M. W., Hutchinson, S. and Vidyasagar, M., *Robot Modeling and Control*, second edition, Wiley, 2020.** Gravity compensation, computed torque and the dynamics of arms, written for engineers rather than mathematicians.

**Ellis, G., *Control System Design Guide*, fourth edition, Butterworth-Heinemann, 2012.** Unusually practical on servo systems, resonance and the details of tuning industrial drives.

**VDI/VDE 3850 and IEC 61131-3** for the industrial conventions: how PID blocks are specified and how control code is structured on real machines. Dry, and the reason two engineers can argue about a tuning and mean the same thing.

Two habits are worth more than any book. Log everything: every tuning change, every reference check, every temperature, with dates. And measure the loop time, including its worst case, because a control system's behaviour is a property of its timing as much as its arithmetic.

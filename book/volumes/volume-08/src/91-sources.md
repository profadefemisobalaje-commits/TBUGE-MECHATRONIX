# Sources and Further Reading

Signal processing has an enormous literature, most of it written for mathematicians. The list below leans towards books that show the arithmetic and stop.

**Oppenheim, A. V. and Schafer, R. W., *Discrete-Time Signal Processing*, third edition, Pearson, 2010.** The standard reference. Its treatment of sampling and windows is the one to consult when a formula needs checking, and its problems are unusually good.

**Lyons, R. G., *Understanding Digital Signal Processing*, third edition, Prentice Hall, 2010.** Written for engineers who need to make something work. The chapters on the discrete Fourier transform and on windows are the clearest anywhere, and the worked examples use numbers rather than symbols.

**Smith, S. W., *The Scientist and Engineer's Guide to Digital Signal Processing*, California Technical Publishing, 1997.** Free online, and unusually generous: it explains the same idea three ways and assumes nothing. The chapter on filter design by hand is worth reading before any software is opened.

**Proakis, J. G. and Manolakis, D. G., *Digital Signal Processing: Principles, Algorithms and Applications*, fifth edition, Pearson, 2013.** More formal than Lyons and more practical than Oppenheim. Good on adaptive filters, which this volume leaves out.

**Bendat, J. S. and Piersol, A. G., *Random Data: Analysis and Measurement Procedures*, fourth edition, Wiley, 2010.** The reference for spectra of noisy measurements: how many averages, what confidence interval, and why a single spectrum is not an estimate of anything stable.

**Harris, F. J., "On the Use of Windows for Harmonic Analysis with the Discrete Fourier Transform", *Proceedings of the IEEE*, 1978.** The paper from which every window table in every textbook is derived, including the ones in this volume.

**Cooley, J. W. and Tukey, J. W., "An Algorithm for the Machine Calculation of Complex Fourier Series", *Mathematics of Computation*, 1965.** Four pages that reorganised the arithmetic of the century.

**Shannon, C. E., "Communication in the Presence of Noise", *Proceedings of the IRE*, 1949.** The sampling theorem, stated by the person who made it a theorem rather than a rule of thumb.

**Nyquist, H., "Certain Topics in Telegraph Transmission Theory", *Transactions of the AIEE*, 1928.** Where the frequency limit first appears, twenty years before the proof.

**Welch, P. D., "The Use of Fast Fourier Transform for the Estimation of Power Spectra", *IEEE Transactions on Audio and Electroacoustics*, 1967.** The overlapping-block method, described in three pages and still the standard practice.

**Kalman, R. E., "A New Approach to Linear Filtering and Prediction Problems", *Journal of Basic Engineering*, 1960.** The paper behind every estimator that carries a state and corrects it toward a measurement, and a model of how little mathematics it takes to say something exact.

**Kester, W. (ed.), *The Data Conversion Handbook*, Analog Devices, 2005.** Free, and the best account of what happens between a sensor and a number: settling, crosstalk, references, jitter and the arithmetic of effective bits.

**Zolzer, U., *DAFX: Digital Audio Effects*, second edition, Wiley, 2011.** Audio signal processing from the practical side, with block structures and latency budgets that match the ones in the last part of this volume.

Two habits are worth more than any of these. Test with a known signal through the whole chain, using the window and the scaling the software will really use, because every convention error hides until that test is done. And write the numbers down before writing the code — bandwidth, resolution, noise, deadline — because the first three decide the hardware and the fourth decides whether any of it can run.

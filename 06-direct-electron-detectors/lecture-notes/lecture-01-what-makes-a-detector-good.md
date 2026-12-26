---
title: "Lecture 1 — What Makes a Detector Good"
subtitle: "Direct Electron Detectors"
---

# Learning objectives

By the end of this lecture you should be able to:

1. Follow the signal through a scintillator camera, a thinned CMOS sensor and a hybrid pixel detector.
2. Define MTF, noise power spectrum and DQE, and say why DQE is the one that matters.
3. Derive the DQE of an integrating detector from the spread of deposited energy.
4. Match a detector type to an experiment.

---

# 1. Three ways to catch an electron

**Scintillator camera.** The electron hits a phosphor or a crystal and makes a flash of light. Fibre optics or a lens carry the light to a CCD or CMOS chip, protected from the beam. The camera is robust, but the light spreads sideways, and electrons scatter back out of the scintillator and support, so one electron leaves a signal many micrometres wide.

**Monolithic active pixel sensor (MAPS).** The electron passes straight through a silicon chip that contains both the sensitive layer and the readout transistors. The layer is only some ten micrometres thick, and the chip is thinned from behind so that few electrons scatter back. The charge stays within one or two pixels. Because each electron deposits only a small part of its energy, the chip survives and pixels can be small, typically 5 to 15 µm. This is what is usually meant by a **direct electron detector**.

**Hybrid pixel detector.** A thick sensor, usually several hundred micrometres of silicon, absorbs the electron completely. It is bonded pixel by pixel to a separate readout chip with its own amplifier and counter or integrator. The chip is well shielded, fast, and tolerates the full beam. The pixels are large, 55 to 150 µm, and at 200 to 300 kV an electron wanders through several of them before it stops. These detectors are at their best at 60 to 120 kV and for diffraction.

| | Scintillator | Thinned CMOS (MAPS) | Hybrid pixel |
|---|---|---|---|
| Pixel size | 5 to 20 µm | 5 to 15 µm | 55 to 150 µm |
| Pixels per side | 2k to 4k and above | 4k and above | 128 to about 1k |
| Tolerates the direct beam | with care | only when spread out | yes |
| Best voltage | any | 200 to 300 kV | 30 to 120 kV, usable to 300 |
| Typical use | general imaging | low-dose imaging, in-situ movies | 4D-STEM, diffraction |

---

# 2. Signal, noise and DQE

Three functions of spatial frequency $k$ describe a detector:

- **MTF$(k)$**, the modulation transfer function: how much of the contrast at frequency $k$ survives. It is the Fourier transform of the blur of a single electron.
- **NPS$(k)$**, the noise power spectrum: how much noise the detector gives at frequency $k$ under uniform illumination.
- **DQE$(k)$**, the detective quantum efficiency: what remains of the signal-to-noise ratio.

$$
\boxed{\ \mathrm{DQE}(k) = \frac{\mathrm{SNR}^2_{\rm out}(k)}{\mathrm{SNR}^2_{\rm in}(k)} = \frac{\bar S^2\,\mathrm{MTF}^2(k)}{N\;\mathrm{NPS}(k)}\ }
$$

Here $N$ is the number of incident electrons per area and $\bar S$ the mean output signal. For a perfect counter, with Poisson noise only, $\mathrm{SNR}^2_{\rm in}=N$.

DQE has a direct meaning: **a detector with DQE 0.5 needs twice the dose to give the same image**. MTF alone can mislead. You can sharpen any image in software and raise its MTF to 1, but the noise rises with it and DQE does not change. No filtering of the finished image can increase DQE. (Electron counting, Section 3, can, because it works on single events in the raw frames before they are added.)

The highest frequency a pixel grid can carry is the Nyquist frequency, one cycle per two pixels. There even an ideal square pixel has $\mathrm{MTF}=2/\pi=0.64$, and its DQE is about 0.4. That is why people who need every electron work at a magnification where the detail of interest lies near half Nyquist.

---

# 3. Why integrating loses information

Suppose a detector adds up charge. Each electron deposits an energy $E$ that varies from one to the next, with mean $\mu$ and standard deviation $\sigma_E$. If $n$ electrons arrive with Poisson statistics, the total signal has

$$
\bar S = n\mu, \qquad \mathrm{var}(S) = n(\mu^2+\sigma_E^2) + \sigma_{\rm read}^2 .
$$

The first term in the variance is counting noise. The second is new: it comes from not knowing how much each electron contributes. Insert both into the definition of DQE at low frequency:

$$
\boxed{\ \mathrm{DQE}(0) = \frac{1}{1+\sigma_E^2/\mu^2+\sigma_{\rm read}^2/(n\mu^2)}\ }
$$

In a thin silicon layer the deposited energy follows a **Landau distribution**, with a sharp peak and a long tail towards large values from rare hard collisions. If $\sigma_E/\mu=0.7$, the DQE cannot exceed 0.67 even with perfect electronics. Read noise makes it worse at low dose: when $n$ is small, the last term dominates.

There is a way to remove both terms. If you can recognise each electron as a separate event, you can replace its random energy by the number 1. That is **electron counting**, the subject of the next lecture.

---

# 4. Reading a data sheet

- **DQE at which voltage?** Thinner tracks at 300 kV favour MAPS. The same chip can lose much of its advantage at 80 or 100 kV.
- **DQE at which dose rate?** Counting detectors are specified at a low rate. Ask for the value at the rate you will use.
- **DQE(0) or DQE at half Nyquist?** The first governs whether you can find a particle, the second how much detail you see in it.
- **Pixels or super-resolution pixels?** Doubling the pixel number in software does not double the information.
- **Frame rate at which size?** The highest rates usually apply to a small part of the sensor or a reduced bit depth.
- **Dynamic range.** For diffraction, ask how many electrons per pixel per second can be measured without saturating. The EMPAD, for example, was designed for a ratio of $10^6$ within one frame, so that the direct beam and single scattered electrons are recorded together.

---

# Recitation / self-check questions

1. Derive the variance formula in Section 3 for a sum of a random number of random terms.
2. A detector has $\sigma_E/\mu=0.7$ and a read noise equal to 10% of the mean signal of one electron per pixel. Compute DQE(0) at 10, 1 and 0.01 electrons per pixel per frame.
3. An image is sharpened by dividing its Fourier transform by the MTF. Show that the DQE is unchanged.
4. Why do hybrid detectors have large pixels, and why is that acceptable for diffraction?
5. A cryo-EM project may use 40 e⁻/Å². How many of these electrons are "wasted" by a detector with DQE 0.35, compared with one of 0.8?

# Further reading

- G. McMullan, A. R. Faruqi, D. Clare, R. Henderson, "Comparison of optimal performance at 300 keV of three direct electron detectors for use in low dose electron microscopy", *Ultramicroscopy* **147**, 156 (2014). [doi:10.1016/j.ultramic.2014.08.002](https://doi.org/10.1016/j.ultramic.2014.08.002)
- M. W. Tate et al., "High dynamic range pixel array detector for scanning transmission electron microscopy", *Microscopy and Microanalysis* **22**, 237 (2016). [doi:10.1017/S1431927615015664](https://doi.org/10.1017/S1431927615015664)

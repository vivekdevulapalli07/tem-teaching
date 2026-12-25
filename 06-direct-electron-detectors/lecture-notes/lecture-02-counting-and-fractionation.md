---
title: "Lecture 2 — Counting Electrons and Fractionating the Dose"
subtitle: "Direct Electron Detectors"
---

# Learning objectives

By the end of this lecture you should be able to:

1. Explain electron counting and estimate coincidence loss.
2. Choose dose rate and frame rate for a counting experiment.
3. Explain why movies can be sharper than single exposures.
4. Find a sensible number of frames, and use dose weighting.

---

# 1. Counting

At low intensity a fast frame from a thinned sensor is mostly empty. Each electron appears as a small bright cluster. Counting finds each cluster, checks that its charge exceeds a threshold, and writes a 1 at its position. This removes two of the noise terms from Lecture 1 at once:

- the Landau spread, because every event has the same weight;
- the read noise, because everything below the threshold is set to zero.

What remains is a DQE(0) limited by the fraction of electrons that are detected at all. The threshold needs care. Set it too low, and noise is counted as electrons. Set it too high, and the weak events in the lower part of the Landau curve are lost.

**Super-resolution.** The charge of one electron is shared between neighbouring pixels, and the centre of that charge can be located to a fraction of a pixel. Events can then be written on a finer grid. This moves the Nyquist limit outwards, so the frequencies just below the old limit are no longer spoiled by aliasing. It adds only a little true signal beyond the physical Nyquist frequency.

---

# 2. Coincidence loss

Two electrons that land close together in the same frame are counted as one. If a cluster occupies an effective area of $a$ pixels and $n$ electrons arrive per pixel per frame, the chance that an electron has no neighbour within that area is $e^{-na}$. Roughly half of each colliding pair survives as one count, so for small $n$

$$
\boxed{\ \frac{n_{\rm counted}}{n} \approx 1-\frac{na}{2}\ }
$$

With $a\approx9$ pixels, a rate of 0.02 electrons per pixel per frame already loses about 9%. The loss also bends the response: bright regions lose more than dark ones, so contrast falls and DQE falls faster than the number of counts.

Only the product of dose rate and frame time matters. A camera at 400 frames per second reaches 0.02 per frame at 8 electrons per pixel per second. A camera at 1500 frames per second allows 30.

**Working rule.** Fix the electrons per pixel per frame first, normally between 0.01 and 0.03. Then set the beam to match, and obtain the total dose with exposure time.

**Interactive.** Open the [Electron Counting Lab](../widgets/electron-counting-lab.html). Raise the dose rate until integrating becomes better than counting.

---

# 3. Fractionation: one exposure as many frames

If reading out adds no noise, there is no penalty for dividing an exposure into frames and adding them later. The benefits are large:

- **Motion can be undone.** The specimen drifts, and a thin film also moves under the beam, fastest during the first few electrons per Å². Shift every frame back before summing.
- **Damage can be managed.** Late frames show a damaged specimen. You can leave them out, or reduce their weight.

## Aligning frames

Cross-correlate each frame with the sum of all the others, shift it to the peak, and iterate. How many frames should there be? There are two errors, and they pull in opposite directions:

$$
\text{blur inside a frame} \propto \frac{1}{F}, \qquad \text{signal for aligning each frame} \propto \frac{D}{F}.
$$

With too few frames the drift within each one stays in the image. With too many, the correlation peak drowns in noise, and the frame is aligned to an arbitrary place. Low-pass filtering the correlation helps. So does the knowledge that drift is smooth: forcing the shifts onto a smooth path combines the evidence of many frames. Patch-based programs such as MotionCor2 extend this to motion that varies across the image.

**Interactive.** Open the [Dose Fractionation Lab](../widgets/dose-fractionation-lab.html). At 50 e⁻/Å² vary the number of frames from 1 to 80, find where alignment fails, and then switch on *Force a smooth path*.

---

# 4. Dose weighting

Radiation destroys fine detail first. At spatial frequency $k$ the signal amplitude decays as

$$
A(k,D) = A_0(k)\,e^{-D/2D_e(k)}, \qquad D_e(k) = 0.245\,k^{-1.665}+2.81 ,
$$

with $D$ in e⁻/Å² and $k$ in Å$^{-1}$. This empirical critical dose was measured by Grant and Grigorieff at 300 kV on a protein, frozen in ice. At 3 Å resolution it gives $D_e\approx4.3$ e⁻/Å², and at 20 Å about 39 e⁻/Å².

So no single exposure is right for all details. The solution is to weight each frame at each frequency by the signal it still contains:

$$
\boxed{\ \mathrm{Sum}(k) = \frac{\sum_f w_f(k)\,F_f(k)}{\sqrt{\sum_f w_f^2(k)}}, \qquad w_f(k)=e^{-D_f/2D_e(k)}\ }
$$

Early frames supply the resolution, late frames the contrast, and nothing is thrown away. The same idea applies to beam-sensitive materials such as zeolites, metal–organic frameworks and polymers, once you have measured their own $D_e(k)$ from fading diffraction spots.

---

# 5. Putting it together

| Experiment | Detector | Settings to decide first |
|---|---|---|
| Low-dose HRTEM of a framework | thinned CMOS, counting | critical dose, then 0.02 e⁻/px/frame, then number of frames |
| In-situ movie of a fast process | thinned CMOS, integrating or counting | frame time from blur (Chapter 04), then dose rate |
| 4D-STEM orientation map | hybrid pixel | patterns per second, direct beam within range |
| Ptychography or CoM at 80 kV | hybrid pixel | electrons per position, largest useful angle |
| Survey images, teaching | scintillator camera | none that matter |

This chapter closes a loop that began in Chapter 03. Correctors made the lens good enough that the specimen became the limit. Counting detectors made nearly every electron useful. What is left is to decide, before the experiment, which electrons to spend on which question.

---

# Recitation / self-check questions

1. Derive the coincidence formula for small $na$ by counting the pairs of electrons that fall within the same cluster area.
2. In the counting lab, find the rate at which 10% of electrons are lost, and extract the effective area $a$.
3. You need 40 e⁻/Å² at a pixel size of 0.8 Å with 0.02 electrons per pixel per frame at 400 frames/s. How long is the exposure? What drift rate keeps the total drift below 10 Å?
4. In the fractionation lab at 120 e⁻/Å², compare the full sum, the first 30% and the dose-weighted sum. Which wins at low frequency, which at high?
5. Why does counting make fractionation almost free, while with a noisy integrating camera it costs signal? Use the read-noise term of the DQE formula in Lecture 1.

# Further reading

- X. Li et al., "Electron counting and beam-induced motion correction enable near-atomic-resolution single-particle cryo-EM", *Nature Methods* **10**, 584 (2013). [doi:10.1038/nmeth.2472](https://doi.org/10.1038/nmeth.2472)
- T. Grant, N. Grigorieff, "Measuring the optimal exposure for single particle cryo-EM using a 2.6 Å reconstruction of rotavirus VP6", *eLife* **4**, e06980 (2015).
- S. Q. Zheng et al., "MotionCor2: anisotropic correction of beam-induced motion for improved cryo-electron microscopy", *Nature Methods* **14**, 331 (2017).

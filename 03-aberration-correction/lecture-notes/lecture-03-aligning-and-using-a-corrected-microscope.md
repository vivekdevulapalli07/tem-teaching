---
title: "Lecture 3 — Aligning and Using a Corrected Microscope"
subtitle: "Aberration Correction in Electron Microscopy"
---

# Learning objectives

By the end of this lecture you should be able to:

1. Explain how tilting the beam turns invisible aberrations into visible ones.
2. Read a Zemlin tableau and name the dominant aberration.
3. Compute how small each coefficient must be for a given aperture.
4. Say what correction gains for HRTEM and STEM, and what it costs.

---

# 1. The central diffractogram hides most aberrations

The power spectrum of an image of a thin amorphous film (a **diffractogram**) shows Thon rings, the squared phase-contrast transfer function:

$$
D(\boldsymbol\omega) \propto \sin^2\chi_{\rm even}(\boldsymbol\omega).
$$

Only the even part of $\chi$ appears. The odd terms, coma $B_2$ and three-fold astigmatism $A_2$, shift phases but leave the rings of an untilted image unchanged. A microscope can show perfectly round rings and still be badly misaligned.

---

# 2. Tilt makes them visible

Tilt the beam by $\boldsymbol\tau$ (as a complex number, $\tau$). Every ray now passes through the lens around a new centre, so we expand $W$ about $\tau$. The second-order terms of that expansion look like an ordinary defocus and an ordinary two-fold astigmatism, but their values depend on the tilt:

$$
\boxed{\ C_1(\tau) = C_1 + 4\,\mathrm{Re}(B_2\tau) + 2C_3|\tau|^2 \ }
$$

$$
\boxed{\ A_1(\tau) = A_1 + 2\bar B_2\,\tau + 2A_2\,\bar\tau + C_3\,\tau^2 \ }
$$

(You can check the first with $C_1(\tau)=2\,\partial_\omega\partial_{\bar\omega}W$ and the second with $A_1(\tau)=2\,\partial_{\bar\omega}^2W$.) Record diffractograms on one or two rings of tilts, place each at the position of its tilt, and you have the **Zemlin tableau**. Each aberration leaves its own signature:

| Aberration | Signature in the tableau |
|---|---|
| $A_1$ | all tiles elliptical in the same way, including the centre |
| $B_2$ | opposite tiles differ in defocus |
| $A_2$ | centre round, opposite tiles have crossed astigmatism |
| $C_3$ | all outer tiles have shifted defocus and radial or tangential astigmatism, growing as $\tau^2$ |

Each tile gives three numbers, $C_1$ and the two components of $A_1$. A tableau of 19 tiles gives 57 numbers for 8 unknowns up to $C_3$, so a linear least-squares fit solves for all of them with room to spare. The corrector software does this, then applies the correction and repeats.

**Interactive.** Open the [Zemlin Tableau Lab](../widgets/zemlin-tableau-lab.html). Diagnose the four single-aberration cases by eye before you use the *Measure tableau* button.

STEM instruments get the same information from a **Ronchigram**, the shadow image of an amorphous film in the diffraction plane with the aperture removed. The local magnification of the shadow at each angle is set by the second derivatives of $W$, which are again $C_1(\tau)$ and $A_1(\tau)$. The flat, featureless disc in the middle is the usable aperture.

---

# 3. How good is good enough?

Ask each term of $\chi$ to stay below $\pi/4$ at the edge of the aperture $\alpha$:

$$
|A_1| < \frac{\lambda}{4\alpha^2}, \qquad |B_2| < \frac{\lambda}{8\alpha^3}, \qquad |A_2| < \frac{3\lambda}{8\alpha^3}, \qquad |C_3| < \frac{\lambda}{2\alpha^4}.
$$

| 300 kV | $A_1$ | $B_2$ | $A_2$ | $C_3$ |
|---|---|---|---|---|
| $\alpha=15$ mrad | 2.2 nm | 73 nm | 220 nm | 19 µm |
| $\alpha=25$ mrad | 0.8 nm | 16 nm | 47 nm | 2.5 µm |

The low orders have the tightest absolute limits, and they are also the ones that drift. Two-fold astigmatism has to be touched up every few minutes, while a good $C_3$ correction can last for hours to days. This is why an operator spends the session on $C_1$ and $A_1$ and runs the full tableau only at the start.

---

# 4. What correction buys

**STEM: a smaller probe with more current.** The diffraction-limited size $0.61\lambda/\alpha$ falls from about 0.13 nm at 9 mrad to 0.05 nm at 25 mrad. The probe current at fixed source brightness grows as $(\alpha d)^2$, so at equal probe size a corrected instrument has several times more current. That current is what made atomic-resolution EELS and EDX maps routine.

**HRTEM: less delocalisation.** In an uncorrected field-emission microscope the information in one atomic column spreads over nanometres, because different spatial frequencies are displaced by $\nabla\chi$. Removing $C_3$ removes most of this, which matters most at interfaces and particle surfaces. A small **negative** $C_3$ combined with overfocus gives bright-atom contrast and makes light elements such as oxygen visible next to heavy ones.

**Room.** Because $C_3$ no longer sets the resolution, the pole-piece gap can be larger. That space is what in-situ holders (Chapter 04) and large detectors need.

---

# 5. What it costs

- **Depth of field.** It shrinks as $\delta z\approx 2\lambda/\alpha^2$: from about 49 nm at 9 mrad to 6 nm at 25 mrad. Parts of an ordinary foil are now out of focus. This is also an opportunity, because you can section a specimen in depth.
- **Dose.** The same current in a smaller probe means a higher dose per area. In many materials the specimen, not the lens, becomes the limit. Chapter 06 returns to this.
- **Chromatic limits.** Near 60 kV, $C_c$ of 1.2 mm and 0.35 eV spread give a focal spread of about 7 nm. At 30 mrad this alone corresponds to a phase error of about 4 rad.
- **Interpretation.** A finer probe channels more strongly along atomic columns. Quantitative work still needs the multislice simulation of Chapter 02, Lecture 6.

---

# Recitation / self-check questions

1. Derive $C_1(\tau)$ for $C_3$ alone by substituting $\omega\to\omega+\tau$ in $\tfrac14 C_3(\omega\bar\omega)^2$ and collecting terms in $\omega\bar\omega$.
2. In the tableau lab, load *Only A₂*. Predict the orientation of the ellipses at $+\tau$ and $-\tau$ before you look.
3. Your tableau is fitted with an outer tilt of 8 mrad and an error of 1 nm per tile in $C_1$ and $A_1$. Estimate the error in $C_3$. Repeat for 30 mrad.
4. A session starts with $A_1$ corrected to 0.5 nm, and it drifts by 1 nm per 10 minutes. How long can you work at 25 mrad? At 15 mrad?
5. You need to image a 40 nm thick foil with all of it in focus. What is the largest useful convergence angle at 300 kV, and what probe size follows?

# Further reading

- F. Zemlin et al., "Coma-free alignment of high resolution electron microscopes with the aid of optical diffractograms", *Ultramicroscopy* **3**, 49 (1978).
- P. E. Batson, N. Dellby, O. L. Krivanek, "Sub-ångstrom resolution using aberration corrected electron optics", *Nature* **418**, 617 (2002).

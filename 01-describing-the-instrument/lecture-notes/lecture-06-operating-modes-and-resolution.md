---
title: "Lecture 6 — Operating Modes and Resolution"
subtitle: "Describing the Instrument"
---

# Learning objectives

By the end of this lecture you should be able to:

1. Describe TEM, STEM, SAED, CBED and spectroscopy as settings of the same instrument.
2. Use the reciprocity theorem to relate TEM and STEM images.
3. Choose detector angles for bright-field, annular dark-field and HAADF imaging.
4. Apply the Rayleigh and Abbe criteria to electrons and name what limits resolution in practice.
5. Choose a mode for a given question, and know which chapter treats it.

---

# 1. Two choices define a mode

Every operating mode is an answer to two questions.

1. **What reaches the specimen?** A wide parallel beam or a small focused probe.
2. **What is recorded?** An image plane, a diffraction plane, or an energy spectrum.

| Illumination | Recorded | Mode | Treated in |
|---|---|---|---|
| parallel | image | TEM, bright and dark field, HRTEM | this chapter, 02 |
| parallel | diffraction pattern | selected-area diffraction (SAED) | 02 |
| focused, fixed | diffraction pattern | convergent-beam diffraction (CBED) | 02 |
| focused, scanned | total signal on a detector | STEM (BF, ADF, HAADF) | this chapter, 03 |
| focused, scanned | whole pattern at each point | 4D-STEM | 05 |
| focused, scanned | spectrum at each point | EELS and EDX mapping | not yet covered |

---

# 2. STEM

In scanning transmission microscopy the lenses *above* the specimen do the critical work. They form the probe. Deflectors scan it, and at every position detectors in the diffraction plane collect a number. No image-forming lens is needed after the specimen, so energy losses in the specimen do not blur the image. This helps for thick specimens.

For a probe with convergence semi-angle $\alpha$, detectors are defined by the angles they collect:

| Detector | Angles | Contrast |
|---|---|---|
| Bright field (BF) | 0 to about $\alpha$ or less | phase and diffraction, similar to TEM |
| Annular bright field (ABF) | about $\alpha/2$ to $\alpha$ | light atoms next to heavy ones |
| Annular dark field (ADF) | above $\alpha$, up to about 50 mrad | mixed diffraction and $Z$ |
| High-angle annular dark field (HAADF) | above about 50 to 80 mrad, or $3\alpha$ | mostly $Z$, close to $Z^{1.6}$ to $Z^2$ |

HAADF images are popular because bright means heavy, over a wide range of focus and thickness. The price is that few electrons are used. Light elements are hard to see beside heavy ones, for example oxygen next to a rare earth.

---

# 3. Reciprocity

Elastic scattering has a simple symmetry. The amplitude at a point B from a source at A equals the amplitude at A from the same source at B. Turn a TEM upside down in your mind:

- the small STEM bright-field detector takes the place of the TEM source,
- the STEM source takes the place of a TEM camera pixel.

So a **BF-STEM image with collection semi-angle $\beta$ equals a TEM image with illumination semi-angle $\beta$**, for the same lens and elastic scattering. This explains why BF-STEM with a small detector shows lattice fringes and contrast reversals with focus, and why it is noisy. A small detector uses few of the electrons. In TEM, all pixels are recorded in parallel.

---

# 4. Small beams in diffraction

If you converge the beam, each diffraction spot opens into a **disc of radius $\alpha$**. In a thin crystal the discs are uniform. In a thicker one they show fringes, which measure thickness, orientation and crystal symmetry.

- $\alpha$ smaller than half the Bragg angle spacing: separate discs, for CBED and strain mapping. The probe is about $0.61\lambda/\alpha$, typically 1 nm for 1.5 mrad at 200 kV.
- $\alpha$ larger than half the spacing: the discs overlap and interfere. The overlap carries the phase. Atomic-resolution STEM and ptychography need it.

To resolve a spacing $d$ in STEM, the discs must overlap, $2\alpha>\lambda/d$. This is Abbe's limit $d=\lambda/2\alpha$ in another form.

*Try it.* Add convergence in the [Column Ray Lab](../widgets/column-ray-lab.html), in diffraction mode, and watch spots become discs.

---

# 5. Resolution

The image of a point through a perfect round aperture is an **Airy pattern**:

$$
I(r) = I_0\left[\frac{2J_1(x)}{x}\right]^2, \qquad x=\frac{2\pi r\,\alpha}{\lambda}.
$$

Its first zero, at $x=3.83$, gives Rayleigh's criterion. Abbe's argument, that at least two neighbouring diffraction orders must pass the lens, gives a very similar number:

$$
\boxed{\ d_{R} = \frac{0.61\,\lambda}{\sin\alpha}\ } \qquad d_{A} = \frac{\lambda}{2\sin\alpha}.
$$

For electrons there is no immersion liquid, so $n=1$ and $\mathrm{NA}=\sin\alpha\approx\alpha$.

| | $\lambda$ | Aperture | Rayleigh limit | In wavelengths |
|---|---|---|---|---|
| Light, oil immersion | 550 nm | NA 1.4 | 240 nm | 0.44 |
| TEM/STEM, 200 kV, uncorrected | 2.51 pm | 10 mrad | 153 pm | 61 |
| STEM, 200 kV, corrected | 2.51 pm | 30 mrad | 51 pm | 20 |

**Notebook.** [Diffraction-limited resolution](../diffraction-limit-resolution.ipynb) derives the Airy pattern and compares the light and electron cases.

## What stops you from opening the aperture

For a lens with spherical aberration $C_3$, the probe is smallest at

$$
\alpha_{opt} = \left(\frac{4\lambda}{C_3}\right)^{1/4}, \qquad
d_{min} \approx 0.43\,C_3^{1/4}\lambda^{3/4}.
$$

For $C_3=1.2$ mm at 200 kV this gives 9.6 mrad and 0.16 nm. The fourth root is discouraging: reducing $C_3$ ten times improves the resolution by less than a factor of two. Chapter 03 derives these relations and shows how correctors go further, down to 50 pm.

## What else can limit you

Resolution is not one number that belongs to the microscope. Depending on the experiment, the limit may be

- the **source size**, at high current (Lecture 2),
- **chromatic aberration**, at low voltage or with thick specimens,
- **vibration, drift and stray fields**,
- the **pixel size**: you need at least two pixels per smallest period,
- the **specimen**: thickness, contamination, thermal motion,
- the **number of electrons**.

The last one is often the true limit. To detect a feature of contrast $C$ in a pixel, its signal should exceed the noise by about a factor of 5 (Rose's criterion). With $N$ electrons per pixel this requires $CN>5\sqrt N$, or

$$
N > \frac{25}{C^2}.
$$

A contrast of 5 % needs $10^4$ electrons per resolution element. For 0.1 nm that is $10^4$ e Å$^{-2}$, which organic crystals do not survive by a factor of about a thousand. For such a specimen a better lens alone gains nothing.

---

# 6. Which mode for which question?

| Question | Start with |
|---|---|
| What is the grain size? | bright field and dark field |
| Which phase is it? | SAED, then EDX |
| Where are the dislocations, and of what type? | two-beam bright field and dark field |
| Where are the heavy atoms? | HAADF-STEM |
| Where are the light atoms? | ABF or phase retrieval |
| How do orientation or strain vary? | 4D-STEM |
| What is the oxidation state? | EELS |
| What happens on heating? | TEM or STEM movie, with a dose estimate |

A sensible order for an unknown specimen is low magnification, bright field, diffraction, tilt to a zone axis, then high resolution. The diffraction pattern tells you the orientation, and high-resolution images are hard to interpret without it.

---

# 7. What Chapter 02 takes from here

| You now have | Chapter 02 does this with it |
|---|---|
| $\lambda$ and $k=2\pi/\lambda$ | writes the wave equation for the electron |
| the potential as a phase shift | solves for scattering by one atom, then by a crystal |
| the back focal plane as a Fourier transform | defines structure factors and the reciprocal lattice |
| short mean free paths | shows where single scattering fails, and replaces it |
| bright field and dark field | predicts their intensity with thickness and tilt |

This chapter describes the instrument. The next one explains what the specimen does to the wave.

---

# Recitation / self-check questions

1. For each mode in the first table, state the position of the intermediate lens focus or explain why it does not matter.
2. You close the BF detector in STEM from 10 to 1 mrad. Which TEM setting does this correspond to, and what happens to contrast and noise?
3. At 80 kV, which convergence angle is needed to resolve 0.2 nm by Abbe's criterion? Is it available without a corrector with $C_3=1.2$ mm?
4. How many electrons per pixel do you need for 1 % contrast? With 50 pA, how long is the dwell time?
5. Plan a session: a catalyst with 5 nm platinum particles on carbon. Choose the voltage, mode, detector angles and first five steps.

---

# Further reading

- D. B. Williams and C. B. Carter, *Transmission Electron Microscopy*, 2nd ed. (Springer, 2009), chapters 6, 9, 20 and 22.
- J. M. Cowley, "Image contrast in a transmission scanning electron microscope", *Appl. Phys. Lett.* **15**, 58 (1969).
- S. J. Pennycook and P. D. Nellist (eds.), *Scanning Transmission Electron Microscopy: Imaging and Analysis* (Springer, 2011).
- R. F. Egerton, P. Li and M. Malac, "Radiation damage in the TEM and SEM", *Micron* **35**, 399 (2004).

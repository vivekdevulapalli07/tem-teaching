---
title: "Lecture 1 — Why Round Lenses Aberrate"
subtitle: "Aberration Correction in Electron Microscopy"
---

# Learning objectives

By the end of this lecture you should be able to:

1. Derive the chromatic aberration coefficient of a magnetic lens and show that it cannot be negative.
2. State Scherzer's theorem, including the assumptions that make it true.
3. Write the aberration function $\chi$ and say what each low-order term does to a probe.
4. Estimate the best aperture and resolution of an uncorrected microscope from $\lambda$ and $C_3$.

---

# 1. The wavelength is not the limit

Chapter 01 gave a 300 kV electron a wavelength of 1.97 pm. If the lens were perfect, an aperture of 100 mrad would resolve about 12 pm. Real uncorrected instruments reach roughly 200 pm, a hundred wavelengths. A light microscope does far better in its own units: it resolves about half a wavelength.

The difference is the lens. Optical designers cancel aberrations by combining convex and concave surfaces. Electron microscopes, for their first sixty years, had no concave lens. This lecture shows why that was not a failure of engineering.

---

# 2. Chromatic aberration: a derivation you can do in five lines

In a rotationally symmetric magnetic field $B(z)$, an electron near the axis obeys the **paraxial ray equation**, written in the frame that rotates with the image:

$$
r'' = -\kappa^2(z)\, r, \qquad \kappa^2(z) = \frac{e B^2(z)}{8 m_0 V^*},
$$

where $V^*$ is the relativistically corrected accelerating voltage. The field enters squared. Reversing the current rotates the image the other way but still focuses, so **a round magnetic lens always converges**.

Let $h(z)$ be the ray that leaves the axis at the object with unit slope, $h(z_o)=0$, $h'(z_o)=1$. A ray leaving at angle $\alpha$ is $r=\alpha h$, and it returns to the axis at the image plane. Now give the electron a slightly different energy, $V^*\to V^*+\delta V$. The focusing strength changes by $-\kappa^2\,\delta V/V^*$, which acts as a small extra force:

$$
\delta r'' + \kappa^2\,\delta r = \kappa^2\,\alpha h\,\frac{\delta V}{V^*}.
$$

Solving with the Green's function of the left-hand side (the method of Chapter 02, Lecture 2, in one dimension) and referring the result back to the object plane gives a displacement

$$
\delta r_o = -\,C_c\,\alpha\,\frac{\delta V}{V^*}, \qquad
\boxed{\ C_c = \int_{z_o}^{z_i} \kappa^2(z)\, h^2(z)\, dz \ >\ 0\ }
$$

The minus sign says that a faster electron is focused less. $C_c$ itself is positive: the integrand is a product of squares. No choice of $B(z)$ makes it negative, or even zero. You can only make it small, by making the lens strong and short. In practice $C_c$ is about as large as the focal length, 1 to 2 mm.

---

# 3. Spherical aberration and Scherzer's theorem

The next correction comes from rays that are far from the axis. Off the axis the field is stronger than $B(z)$, so outer rays are focused too much. They cross the axis before the Gaussian image plane, and at the specimen they miss by

$$
\delta r_o = C_3\,\alpha^3 .
$$

($C_3$ is also written $C_s$.) The coefficient is again an integral over the field. In 1936 Scherzer showed that, after integrating by parts, its integrand can also be rearranged into a sum of squares. The result is known as **Scherzer's theorem**:

> $C_3$ and $C_c$ are positive for every electron lens that is (a) rotationally symmetric, (b) static, (c) free of charge on the axis, (d) a lens and not a mirror, and that (e) forms a real image of a real object.

A theorem with a list of assumptions is also a list of ways out. In 1947 Scherzer himself proposed breaking them one at a time. Every one has since been tried: foils on the axis break (c), electron mirrors break (d), pulsed fields break (b). The way that won breaks (a), and it is the subject of Lecture 2.

---

# 4. The aberration function

Wave optics turns a ray displacement into a phase. If $W(\boldsymbol\omega)$ is the path difference between the real wavefront and the ideal spherical one at angle $\boldsymbol\omega$, then

$$
\chi(\boldsymbol\omega) = \frac{2\pi}{\lambda}\,W(\boldsymbol\omega), \qquad \delta\mathbf r = \nabla_\omega W .
$$

Writing the angle as one complex number $\omega = \omega_x + i\omega_y$ lets each term show its symmetry:

$$
W = \mathrm{Re}\Big\lbrace \tfrac12 C_1\,\omega\bar\omega + \tfrac12 A_1\,\bar\omega^2 + B_2\,\omega^2\bar\omega + \tfrac13 A_2\,\bar\omega^3 + \tfrac14 C_3(\omega\bar\omega)^2 + \dots \Big\rbrace
$$

| Term | Name | Grows as | Symmetry |
|---|---|---|---|
| $C_1$ | defocus | $\theta^2$ | round |
| $A_1$ | two-fold astigmatism | $\theta^2$ | two-fold |
| $B_2$ | axial coma | $\theta^3$ | one-fold |
| $A_2$ | three-fold astigmatism | $\theta^3$ | three-fold |
| $C_3$ | spherical aberration | $\theta^4$ | round |

The probe is the Fourier transform of the aperture filled with this phase, $\psi(\mathbf r)=\mathcal F^{-1}[A(\boldsymbol\omega)\,e^{-i\chi}]$. A useful tolerance is the **quarter-wave rule** in its stricter form: keep $|\chi|$ below $\pi/4$ inside the aperture.

**Interactive.** Open the [Aberration Explorer](../widgets/aberration-explorer.html). Add one aberration at a time and match its phase plate to the table above.

---

# 5. The best an uncorrected microscope can do

With $C_3$ fixed, the only free knob is defocus. Underfocus ($C_1<0$) has the opposite sign to $C_3$ and can cancel part of it. For a STEM probe the standard compromise is

$$
C_1 = -\sqrt{C_3\lambda}, \qquad \alpha_{\rm opt} = 1.41\left(\frac{\lambda}{C_3}\right)^{1/4}, \qquad
\boxed{\ d \approx 0.43\, C_3^{1/4}\lambda^{3/4}\ }
$$

**Worked example.** At 300 kV with $C_3=1.2$ mm: $C_1=-49$ nm, $\alpha_{\rm opt}=9.0$ mrad, $d\approx 0.13$ nm. The aperture is a tenth of what the wavelength would justify.

Note the fourth root. Halving $C_3$ improves the resolution by only 16%. That is why decades of better pole pieces gave slow progress, and why the alternative, a higher voltage, was so expensive: the 1 MV instruments of the 1980s and 1990s were built to shrink $\lambda^{3/4}$. Reducing $C_3$ a hundredfold is a different matter, and needs a different kind of element.

---

# Recitation / self-check questions

1. In the derivation of Section 2, where exactly did rotational symmetry enter? Where did "static" enter?
2. A colleague proposes a lens with two fields of opposite sign, so that the second undoes the aberrations of the first. Use the ray equation to show why this fails.
3. Compute $\alpha_{\rm opt}$ and $d$ at 80 kV ($\lambda=4.18$ pm) for the same $C_3$. By what factor does the resolution get worse?
4. In the Aberration Explorer, set the uncorrected 300 kV preset and vary defocus. Does the narrowest central peak occur at the same defocus as the highest Strehl ratio?
5. A chromatic focal spread is $\Delta f = C_c\,\Delta E/E$ times a relativistic factor of 1.23 at 300 kV and 1.06 at 60 kV. Compare the two voltages for $C_c=1.2$ mm and $\Delta E=0.35$ eV.

# Further reading

- O. Scherzer, "Über einige Fehler von Elektronenlinsen", *Zeitschrift für Physik* **101**, 593 (1936).
- O. Scherzer, "Sphärische und chromatische Korrektur von Elektronen-Linsen", *Optik* **2**, 114 (1947).

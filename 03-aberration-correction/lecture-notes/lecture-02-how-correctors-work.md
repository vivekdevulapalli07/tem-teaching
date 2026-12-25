---
title: "Lecture 2 — How Correctors Work"
subtitle: "Aberration Correction in Electron Microscopy"
---

# Learning objectives

By the end of this lecture you should be able to:

1. Explain why a multipole can do what a round lens cannot.
2. Derive the negative spherical aberration of a pair of extended hexapoles.
3. Explain the role of the transfer doublet, and what goes wrong when it is misadjusted.
4. Compare the hexapole and the quadrupole–octupole corrector.

---

# 1. Multipoles in one line

In a region without current, a magnetic field that is constant along $z$ comes from a scalar potential that obeys the two-dimensional Laplace equation. Its solutions of order $n$ are $\mathrm{Re}(w^n)$ and $\mathrm{Im}(w^n)$ with $w=x+iy$, and the resulting transverse kick on an electron is

$$
w'' = k_n\, \bar w^{\,n-1}.
$$

| Element | $n$ | Kick | What it does |
|---|---|---|---|
| Dipole | 1 | constant | deflects |
| Quadrupole | 2 | $\bar w$ | focuses in one plane, defocuses in the other |
| Hexapole (sextupole) | 3 | $\bar w^2$ | three-fold distortion, quadratic in $r$ |
| Octupole | 4 | $\bar w^3$ | four-fold distortion, cubic in $r$ |

Spherical aberration is a cubic kick towards the axis, proportional to $-w^2\bar w$. An octupole has the right power but the wrong symmetry: it pushes outward along four directions and inward along the four between them. A hexapole has the wrong power as well. Neither works alone, and each points to one family of correctors.

---

# 2. One long hexapole

Take a parallel ray at $w_0$ entering a hexapole of strength $k$ and length $L$. Solve $w''=k\bar w^2$ by successive approximation. To first order in $k$ the ray does not move, so

$$
w_1' = k\bar w_0^2\, z, \qquad w_1 = \tfrac12 k \bar w_0^2\, z^2 .
$$

This is the three-fold distortion, and it is large. But the ray has now moved by $w_1$, so the rest of the hexapole kicks it from a slightly different place. Expand $\bar w^2 \approx \bar w_0^2 + 2\bar w_0\bar w_1$ and put in $\bar w_1 = \tfrac12 \bar k\, w_0^2 z^2$:

$$
w_2'' = 2k\,\bar w_0\,\bar w_1 = |k|^2\, w_0^2\bar w_0\, z^2
\quad\Longrightarrow\quad
\boxed{\ w_2'(L) = \tfrac13 |k|^2 L^3\; |w_0|^2 w_0\ }
$$

Look at the result. It is **round** (it depends on $|w_0|^2 w_0$), it is **cubic**, and it points **outward**. That is the concave lens that Scherzer's theorem denies to round fields. It is a second-order effect, so it grows with the square of the current, and it needs a finite length: for $L\to0$ at fixed $kL$ it vanishes.

---

# 3. Two hexapoles and a transfer doublet

One hexapole gives the desired term together with a much bigger undesired one, the three-fold distortion $w_1$. The fix, proposed by Rose and built by Haider, Rose, Urban and co-workers, is a second identical hexapole with a pair of round lenses in between.

The **transfer doublet** images the centre of the first hexapole onto the centre of the second with magnification $-1$, so $w\to-w$ and $w'\to-w'$. Follow the two terms through:

- **First-order term.** Its slope arrives as $-k\bar w_0^2L$. The second hexapole sees the ray at $-w_0$, but $(-\bar w_0)^2=\bar w_0^2$, so it adds $+k\bar w_0^2L$. The sum is zero.
- **Second-order term.** The slope from hexapole 1 arrives as $-\tfrac13|k|^2L^3|w_0|^2w_0$, which is outward for a ray at $-w_0$. Hexapole 2 adds the same again. The sum doubles.

For an objective lens of focal length $f$, a ray at height $w$ corresponds to the angle $\theta=w/f$. Converting the slope to a spherical aberration coefficient gives

$$
\boxed{\ C_3^{\rm corr} = -\tfrac23\,|k|^2 L^3 f^4\ }
$$

**Worked example.** For $f=1.7$ mm and $L=30$ mm, cancelling 1.2 mm needs $k\approx 2.8\times10^{6}\ \mathrm{m^{-2}}$. At 300 kV and 5 mm from the axis this is a field of about 0.15 T, which an ordinary iron-core multipole can supply. The hard part is stability: $C_3^{\rm corr}$ goes as current squared, so a relative current drift of $10^{-3}$ already changes $C_3$ by 2.4 µm.

**Interactive.** Open the [Hexapole Corrector Lab](../widgets/hexapole-corrector-lab.html). Follow the ring of rays through hexapole 1 and watch hexapole 2 remove the triangle. Then rotate hexapole 2 by a few tenths of a degree.

---

# 4. The quadrupole–octupole corrector

The other family uses the cubic kick of the octupole directly. Its four-fold symmetry is defeated by squeezing the beam. A quadrupole forms a line focus, and an octupole placed there acts on a beam that has extent in one direction only, say $x$. Along that line the octupole kick is simply proportional to $x^3$, with a sign you can choose.

1. An octupole at a line focus along $x$ corrects $C_3$ in $x$.
2. A second one at a line focus along $y$ corrects $C_3$ in $y$.
3. A third, on a round beam, removes the four-fold remainder.

At least four quadrupoles are needed to make the two line foci and restore a round beam. Krivanek, Dellby and Lupini built an early STEM corrector on this principle. Because quadrupoles can combine electric and magnetic fields with different energy dependence, this family can also correct $C_c$.

| | Hexapole | Quadrupole–octupole |
|---|---|---|
| Correction comes from | second-order effect of a strong element | first-order effect of an octupole |
| Beam in the corrector | nearly round | two line foci |
| Main strength | few elements, tolerant alignment, large field of view in TEM | low power, can be extended to $C_c$ |
| Corrects $C_c$ | no | yes, with added electric–magnetic quadrupoles |

---

# 5. What a corrector leaves behind

Removing $C_3$ exposes whatever was hidden beneath it:

- **Parasitic aberrations** $A_1$, $B_2$, $A_2$ from machining and alignment errors. They are measured and removed by the procedure in Lecture 3.
- **Fifth order**: $C_5$ and six-fold astigmatism $A_5$. In practice $C_3$ is set to a small non-zero value to balance $C_5$, exactly as defocus balances $C_3$ in an uncorrected lens.
- **Chromatic aberration.** The corrector adds a little of its own. Below about 100 kV this is usually the limit, and the remedy is a monochromator or a $C_c$ corrector.

---

# Recitation / self-check questions

1. Repeat the derivation of Section 2 for a ray with a small initial slope. Which new terms appear, and why does the design keep the beam parallel in the hexapoles?
2. In the Hexapole Corrector Lab, press *Hexapole 1 only*. The total $C_3$ drops from 1.2 to 0.6 mm. Explain this value from the boxed formula.
3. Hexapole 2 is rotated by an angle $\varphi$. Show that the uncancelled first-order kick is proportional to $|1-e^{3i\varphi}|$, and so to $3\varphi$ for small angles.
4. By what factor must the hexapole current change when you go from 300 kV to 80 kV with the same optics? (Hint: write $k$ in terms of the field and the electron momentum.)
5. Which assumption of Scherzer's theorem does each corrector family break?

# Further reading

- H. Rose, "Outline of a spherically corrected semiaplanatic medium-voltage transmission electron microscope", *Optik* **85**, 19 (1990).
- M. Haider et al., "Electron microscopy image enhanced", *Nature* **392**, 768 (1998). [doi:10.1038/33823](https://doi.org/10.1038/33823)
- O. L. Krivanek, N. Dellby, A. R. Lupini, "Towards sub-Å electron beams", *Ultramicroscopy* **78**, 1 (1999).

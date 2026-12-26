---
title: "Lecture 2 — Electron Sources and Illumination"
subtitle: "Describing the Instrument"
---

# Learning objectives

By the end of this lecture you should be able to:

1. Compare thermionic, Schottky and cold field emission sources.
2. Define brightness and explain why no lens can increase it.
3. Estimate the current you can put into a probe of a given size.
4. Explain what the condenser lenses and the condenser aperture do.
5. Choose between parallel and convergent illumination for a given experiment.

---

# 1. Getting electrons out of a solid

Electrons are held in a metal by the work function $\Phi$, a few electronvolts. There are two ways past it.

**Heat.** At a high temperature some electrons have enough energy to escape over the barrier. The current density follows Richardson's law,

$$
J = A\,T^2\,e^{-\Phi/k_BT}.
$$

The exponential dominates, so a low work function matters more than anything else. Tungsten ($\Phi=4.5$ eV) needs about 2700 K. Lanthanum hexaboride, LaB$_6$ ($\Phi=2.4$ eV), works at about 1700 K.

**Field.** A sharp tip concentrates the electric field. At several volts per nanometre the barrier becomes so thin that electrons tunnel through it, even at room temperature. This is **cold field emission**. A **Schottky** source combines both: a zirconium-oxide coated tungsten tip at about 1800 K, with a field that lowers the barrier while most electrons still pass over it.

| Source | Temperature (K) | Source size | Brightness at 100 kV (A m$^{-2}$ sr$^{-1}$) | Energy spread (eV) | Vacuum (Pa) |
|---|---|---|---|---|---|
| Tungsten filament | 2700 | > 100 µm | $10^{10}$ | 3 | $10^{-2}$ |
| LaB$_6$ | 1700 | 10 µm | $5\times10^{11}$ | 1.5 | $10^{-4}$ |
| Schottky | 1700 to 1800 | 15 nm | $5\times10^{12}$ | 0.7 | $10^{-6}$ |
| Cold field emission | 300 | 3 nm | $10^{13}$ | 0.3 | $10^{-9}$ |

The numbers are from Williams and Carter, Table 5.1. They are typical values. Other sources quote brightness up to ten times lower, partly because definitions differ, so use the ratios with more confidence than the absolute numbers.

A cold tip gives the narrowest energy spread, because it samples electrons only from near the Fermi level. Adsorbed gas slowly reduces its emission, so it needs the best vacuum and a regular short heating, the *flash*. A monochromator can reduce the spread further, to about 0.1 eV or in special instruments to below 10 meV, by throwing away most of the current.

---

# 2. Brightness

A small source is only useful if its electrons also travel in nearly the same direction. **Brightness** counts both: current per area per solid angle. For a spot of diameter $d$ filled with rays up to a semi-angle $\alpha$,

$$
\boxed{\ B = \frac{I}{\left(\pi d^2/4\right)\left(\pi\alpha^2\right)} = \frac{4I}{\pi^2d^2\alpha^2}\ }
$$

A lens that demagnifies the spot by a factor $M$ increases the angles by the same factor, so $d\alpha$ stays the same. An aperture removes current and solid angle in proportion. Neither changes $B$. **At a fixed voltage, the brightness at the specimen is at best the brightness of the gun.** Acceleration does increase it, in proportion to $V^*$. The conserved quantity is $B/V^*$, the *reduced* brightness.

You may recognise this as Liouville's theorem, or as the conservation of étendue in light optics.

---

# 3. How much current fits in a probe?

Solving for the diameter gives the size of the source image:

$$
d_s = \frac{2}{\pi\alpha}\sqrt{\frac{I}{B}} .
$$

Three more contributions come from the lens: diffraction, $d_d = 0.61\lambda/\alpha$, spherical aberration, $d_a = \tfrac14 C_3\alpha^3$, measured at the best focus, and chromatic aberration, $d_c = 0.34\,C_c\,\alpha\,\Delta E/E$. (For fast electrons, $d_c$ also carries a relativistic factor, 1.16 at 200 kV.) As a planning estimate, add the four in quadrature. The first two become smaller with a larger angle and the last two become larger, so there is a best angle.

These four terms do not measure size in the same way. $0.61\lambda/\alpha$ is the *radius* of the first dark ring, and $\tfrac14C_3\alpha^3$ is the *radius* of the disc of least confusion. Both are close to the width at half maximum that a probe really has. The full diameters, $1.22\lambda/\alpha$ and $\tfrac12C_3\alpha^3$, are twice as large, and some textbooks add those instead. Compare probe sizes only when they use the same definition.

For 200 kV and $C_3 = C_c = 1.2$ mm, the smallest probes are:

| Source | Probe at 50 pA | Probe at 1 nA | Limited at 50 pA by |
|---|---|---|---|
| Tungsten | 2.3 nm | 7.0 nm | source image |
| LaB$_6$ | 0.55 nm | 1.6 nm | source image |
| Schottky | 0.30 nm | 0.69 nm | diffraction, with the source image close behind |
| Cold field emission | 0.27 nm | 0.55 nm | diffraction |

Atomic-resolution imaging uses tens of picoamperes, and X-ray mapping prefers hundreds. The table shows why both became routine on the same microscope only with field emission. In the table, chromatic aberration is the smallest term in every case at 50 pA except tungsten, where diffraction is slightly smaller.

A corrector changes the balance. With $C_3$ reduced to 1 µm, the Schottky source reaches 0.08 nm at 50 pA, at an angle near 34 mrad. The larger angle helps twice, because $d_s$ also falls as $1/\alpha$. Chromatic aberration is now the largest term, so a smaller energy spread pays off: the cold field emission source reaches 0.06 nm.

**Interactive.** The [Illumination Lab](../widgets/illumination-lab.html) shows the four contributions, the probe, and a scanned image with the correct counting noise. Reproduce one row of the table, then increase the current.

---

# 4. Coherent or incoherent?

Compare the source image with the diffraction limit.

- If $d_s \ll d_d$, the source looks like a point and the whole aperture is filled with one coherent wave. High-resolution STEM, holography and ptychography need this.
- If $d_s \gg d_d$, the probe is a sum of many shifted, independent probes. Current is high, and interference is lost.

At $d_s\approx d_d$ the current is of the order of $B\lambda^2$. This **coherent current** depends only on the source and the voltage. For a Schottky source at 200 kV, $B\approx1.1\times10^{13}$ and $B\lambda^2\approx 70$ pA. You cannot buy a larger coherent current with better lenses.

---

# 5. The condenser system

The gun gives a crossover, and the condenser lenses transfer it to the specimen. Most instruments have at least two.

- **First condenser (C1), "spot size".** It demagnifies the crossover. A stronger C1 gives a smaller source image, and also throws away more current at the aperture below it.
- **Second condenser (C2), "intensity" or "brightness" knob.** It spreads or focuses the beam on the specimen.
- **Condenser aperture.** It limits the angle, and so the current and the coherence.
- **Upper objective field.** In a modern objective the specimen sits inside the field. The part above it acts as one more strong condenser lens. It makes small probes possible.

A third condenser lens lets you change the illuminated area while keeping the beam parallel. With two lenses, the beam is parallel at only one setting for each spot size.

![Parallel and convergent illumination](figures/illumination-modes.svg)

| | Parallel beam | Convergent beam |
|---|---|---|
| Convergence semi-angle | below about 0.5 mrad | 1 to 50 mrad |
| Illuminated area | 100 nm to many µm | below 1 nm up to some nm |
| Diffraction pattern | sharp spots | discs of radius $\alpha$ |
| Used for | TEM images, selected-area diffraction | STEM, spectroscopy, CBED, 4D-STEM |

---

# 6. Dose

The specimen feels electrons per area. For a current $I$ spread over an area $A$, the dose rate is $I/(eA)$. With 1 nA over a disc of 1 µm diameter, this is $80$ e Å$^{-2}$ s$^{-1}$. With 50 pA in a 0.1 nm probe, it is close to $4\times10^{8}$ e Å$^{-2}$ s$^{-1}$, but each point is exposed only for microseconds. Know this number for your experiment before you look at the image. Chapter 04 shows what it does to a specimen.

---

# Recitation / self-check questions

1. Use Richardson's law without the prefactor to estimate the ratio of emission between LaB$_6$ at 1700 K and tungsten at 1700 K.
2. You halve the C2 aperture diameter without changing the lenses. What happens to current, angle, source-image size and brightness?
3. Show that a thin lens with magnification $M$ leaves $d\alpha$ unchanged for small angles.
4. An EDX map needs 500 pA and a resolution of 1 nm at 200 kV. Use the Illumination Lab to find which sources can do it.
5. Why does a diffraction pattern become sharper when you spread the beam with C2?

---

# Further reading

- D. B. Williams and C. B. Carter, *Transmission Electron Microscopy*, 2nd ed. (Springer, 2009), chapters 5 and 9.
- L. Reimer and H. Kohl, *Transmission Electron Microscopy*, 5th ed. (Springer, 2008), chapter 4.
- P. W. Hawkes and E. Kasper, *Principles of Electron Optics*, vol. 2 (Academic Press), on gun theory.

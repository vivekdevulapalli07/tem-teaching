---
title: "Lecture 2 — Orientation, Phase and Strain Mapping"
subtitle: "4D-STEM and Orientation Mapping"
---

# Learning objectives

By the end of this lecture you should be able to:

1. Describe template matching and its score.
2. Judge an orientation map by its reliability, not only its colours.
3. Explain with the two-beam formula why precession helps.
4. Convert disc shifts into strain, and list what limits the precision.

---

# 1. One pattern, one orientation

A crystal orientation needs three numbers. In TEM it is natural to split them into two for the **zone axis** along the beam and one for the **in-plane rotation**. In-plane rotation only turns the pattern. The zone axis decides which spots exist.

From Chapter 02, a reflection $\mathbf g$ is seen when its excitation error is small:

$$
s_{\mathbf g} \approx \mathbf g\cdot\hat{\mathbf z} - \frac{\lambda g^2}{2}, \qquad |s_{\mathbf g}| \lesssim \frac1t .
$$

Here $\hat{\mathbf z}$ is the zone axis, pointing up towards the electron source, and $s_{\mathbf g}$ is positive when $\mathbf g$ lies inside the Ewald sphere. For each possible zone axis this gives a list of spots with positions and expected intensities, a **template**. Crystal symmetry limits the zone axes to one triangle, for cubic crystals between [001], [101] and [111]. At 1° spacing that is roughly a thousand templates.

---

# 2. Matching

Rotate template $T$ by $\varphi$, lay it on the measured pattern $P$, and compute the normalised correlation

$$
\boxed{\ Q(\hat{\mathbf z},\varphi) = \frac{\sum_i P(\mathbf x_i^{\varphi})\,T_i}{\sqrt{\sum_{\mathbf x} P(\mathbf x)^2}\ \sqrt{\sum_i T_i^2}}\ }
$$

The orientation with the highest $Q$ wins. In polar coordinates the search over $\varphi$ becomes a one-dimensional correlation that a Fourier transform does in one step, which is how modern codes index hundreds of patterns per second.

Two practical points:

- **Compress the intensities.** Taking the square root, or a similar power, stops one very bright spot from deciding everything.
- **A map is always produced.** An amorphous region, a hole or a grain boundary also has a highest score. You must decide which answers to believe.

For that, compare the winner with its strongest rival that has a clearly different orientation:

$$
R = 100\left(1-\frac{Q_2}{Q_1}\right).
$$

A low **reliability** $R$ means that two orientations explain the pattern about equally well. It drops at grain boundaries, where patterns overlap, and so draws them for you. Always show the reliability map next to the orientation map.

**Interactive.** Open the [Orientation Matching Lab](../widgets/orientation-matching-lab.html). Match one pattern by hand, then compare with the full search.

---

# 3. Why precession helps

Templates use kinematical intensities. Real ones follow the two-beam formula of Chapter 02, Lecture 6:

$$
I_g(s,t) = \frac{1}{1+(s\xi_g)^2}\,\sin^2\!\left(\pi t\sqrt{s^2+1/\xi_g^2}\right).
$$

A strong reflection can vanish at an unlucky thickness, and a weak one can shine. The template then finds bright spots where it expects dim ones.

**Precession** tilts the beam by a small angle $\phi$, 0.3° to 1°, and rotates it around a cone while a second set of coils brings the pattern back to rest. Each reflection is recorded with its excitation error swept through a range $\pm\phi g$, and the pattern is the average over it. This does two things:

1. **More spots.** Reflections that were just missed are now swept through the Ewald sphere.
2. **Calmer intensities.** The $\sin^2$ term is averaged over many values of its argument and loses most of its dependence on thickness and exact orientation.

In the lab, with 40 nm of CeO$_2$, switching on 0.8° of precession raises the correctly indexed fraction of the test map from about 60% to nearly 100%. The price is a larger effective probe, since the aberrations of the lens move the beam as it precesses, and a longer dwell time.

---

# 4. What the map does not tell you

- **180° ambiguity.** A pattern from one zone-axis plane has an inversion centre (Friedel's law), so spots alone cannot distinguish some pairs of orientations. Tilting, higher-order Laue zones or precession data can.
- **Precision.** Spot patterns change slowly as the crystal tilts, so typical precision is a few tenths of a degree to 1°. Kikuchi lines, which are fixed to the crystal, do far better in thicker foils.
- **Overlap.** Two grains on top of each other give two patterns added together. Subtract the first match and search again, or make the foil thinner than the grain size, so that most columns contain a single grain.
- **Pseudosymmetry.** Two phases with nearly the same lattice spacings will be confused. Include every phase you suspect, and check the reliability of the phase as well as of the orientation.

Compared with EBSD in the SEM, the spatial resolution is one to two orders of magnitude better, and the angular precision usually worse.

---

# 5. Strain

Strain changes lattice spacings, so it shifts diffraction discs. For a reflection $\mathbf g$ measured against a reference $\mathbf g_0$,

$$
\varepsilon = \frac{d-d_0}{d_0} \approx -\frac{g-g_0}{g_0}.
$$

Two non-parallel reflections give the full in-plane tensor. Put $\mathbf g_1,\mathbf g_2$ into the columns of a matrix $\mathbf G$, and find the $\mathbf A$ that maps the reference onto the measurement, $\mathbf G=\mathbf A\,\mathbf G_0$. For small deformations the symmetric part of $\mathbf A-\mathbf 1$ is minus the strain, and the antisymmetric part is the lattice rotation.

Precision depends on how well each disc is located. Typical values are a few $10^{-4}$ to $10^{-3}$. What helps:

- a larger camera length, so that a given strain moves the disc by more pixels;
- higher-order reflections, since $\Delta g=\varepsilon g$;
- an evenly filled disc. Dynamical contrast inside a disc shifts its apparent centre. Precession evens it out, and so does a patterned probe aperture that gives the disc sharp inner edges;
- a good reference region in the same scan, because the camera length is rarely known to better than 1%.

A thin foil is also partly relaxed. What you measure is the strain in the foil, not in the device from which it was cut.

---

# Recitation / self-check questions

1. How many templates are needed to cover the cubic triangle, which is 1/48 of the sphere, at 1° spacing? And at 0.5°?
2. In the lab, index the map at 0° and at 0.8° precession and compare. Which grains fail without precession, and what do their zone axes have in common?
3. Precession by $\phi=0.8°$ sweeps $s$ by $\pm\phi g$. Compare this with $1/t$ for $g=5\ \mathrm{nm^{-1}}$ and $t=40$ nm.
4. A disc has a radius of 10 pixels and lies 100 pixels from the centre. How precisely must you locate it to measure a strain of $5\times10^{-4}$?
5. The reliability is low along a line through one grain that has uniform colour. Suggest two explanations.

# Further reading

- E. F. Rauch, M. Véron, "Automated crystal orientation and phase mapping in TEM", *Materials Characterization* **98**, 1 (2014).
- C. Ophus et al., "Automated crystal orientation mapping in py4DSTEM using sparse correlation matching", *Microscopy and Microanalysis* **28**, 390 (2022).
- R. Vincent, P. A. Midgley, "Double conical beam-rocking system for measurement of integrated electron diffraction intensities", *Ultramicroscopy* **53**, 271 (1994).

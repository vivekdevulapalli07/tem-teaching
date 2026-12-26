---
title: "Lecture 3 — Magnetic Lenses and the Column"
subtitle: "Describing the Instrument"
---

# Learning objectives

By the end of this lecture you should be able to:

1. Explain how an axially symmetric magnetic field focuses electrons and why it rotates the image.
2. Estimate the focal length of a magnetic lens from its field.
3. Name the parts of the column in order and state the job of each.
4. Trace the two principal rays through a lens and locate its back focal plane and image plane.
5. Distinguish depth of field from depth of focus and give typical numbers.

---

# 1. How a magnetic field focuses

The force on an electron is $\mathbf F = -e(\mathbf E + \mathbf v\times\mathbf B)$. Magnetic fields do no work, so a magnetic lens changes direction but not energy. At 200 kV a field of 1 T bends as strongly as an electric field of $vB \approx 2\times10^{8}$ V/m, which would cause a breakdown. That is why the main lenses are magnetic.

Consider an electron that travels parallel to the axis at a distance $r$ through a coil. Focusing takes two steps.

1. At the entrance the field lines converge and have a radial part $B_r$. The force $v_zB_r$ is azimuthal, so the electron starts to rotate about the axis.
2. The rotation velocity $v_\theta$ now crosses the axial field $B_z$. This force points towards the axis.

The first step is proportional to $B$ and to $r$. The second is proportional to $B$ again. The inward force is therefore proportional to $B^2r$. A force proportional to $r$ is just what a lens needs. In the frame that rotates with the electron the result is the **paraxial ray equation**

$$
\frac{d^2r}{dz^2} = -\frac{e B_z^2(z)}{8m_0V^*}\,r .
$$

If the field region is short, $r$ hardly changes inside it. Integrating once gives

$$
\boxed{\ \frac1f = \frac{e}{8m_0V^*}\int B_z^2\,dz\ } \qquad
\phi_{rot} = \sqrt{\frac{e}{8m_0V^*}}\int B_z\,dz .
$$

Four properties follow directly.

- **The lens always converges.** $B^2$ is positive for either direction of the current. There is no round concave magnetic lens. This is why aberrations cannot be cancelled as in glass optics (Chapter 03, Lecture 1).
- **The focal length is set by a current.** Changing magnification or focus means turning a knob, with no moving parts.
- **The image rotates** when the lens current changes. Many instruments compensate with a lens pair of opposite polarity. Otherwise the rotation between image and diffraction pattern must be calibrated.
- **Higher voltage weakens the lens** through $V^*$.

*Example.* A bell-shaped field $B_z = B_0/(1+z^2/a^2)$ has $\int B_z^2dz = \pi aB_0^2/2$. For $B_0=2$ T, $a = 1$ mm and 200 kV, the formula gives $f = 1.7$ mm and a rotation of 109°. A real objective lens has a focal length of 1 to 3 mm. The lens is then as thick as its focal length, so the thin-lens formula is only an estimate. The exact solution for this field gives 2.3 mm.

---

# 2. Lens equation and special planes

For drawing rays, a magnetic lens behaves like a thin glass lens:

$$
\frac1u+\frac1v = \frac1f, \qquad M = \frac vu .
$$

Two planes below the lens matter more than any others.

- **Back focal plane**, at distance $f$. All rays that left the specimen in the *same direction* meet at one point.
- **Image plane**, at distance $v$. All rays that left the *same point* meet at one point.

The two statements describe the same rays, sorted in two ways. Lecture 4 is built on this pair.

For an objective with $f=2$ mm and $M=50$, the object distance $u$ is only 2 % larger than $f$. Focusing changes $u$ by nanometres, or $f$ by parts per million. The lens current must be stable to about one part in a million.

**Interactive.** The [Column Ray Lab](../widgets/column-ray-lab.html) draws the rays through an objective and an intermediate lens. Use *Colour by origin* to switch between the two ways of sorting the rays.

---

# 3. The column from top to bottom

![The parts of a TEM column](figures/column.svg)

| Part | Job | What you adjust |
|---|---|---|
| Gun and accelerator | make a bright beam at voltage $V$ | extraction, gun lens, gun tilt and shift |
| Condenser lenses | set probe size, illuminated area and convergence | spot size, intensity |
| Condenser aperture | limit the angle and current | size, centring |
| Beam deflectors | shift and tilt the beam, scan it in STEM | beam shift, beam tilt, scan field |
| Specimen stage | hold, move and tilt the specimen | position, height, $\alpha$ and $\beta$ tilt |
| Objective lens | form the first diffraction pattern and first image | focus |
| Objective aperture | select beams in the back focal plane | size, position |
| Selected-area aperture | select an area in the first image plane | size, position |
| Intermediate lens | choose image or diffraction pattern | mode, magnification, camera length |
| Projector lenses | magnify onto the detector | magnification, camera length |
| Detectors and spectrometer | record | exposure, collection angles |

**Magnification** is the product of the stages. For example, $50\times 5\times 50\times 80 = 10^6$. Only the first stage decides the resolution. Its lens receives the largest angles. After a magnification of 50 the angles are 50 times smaller, and an aberration that grows as $\alpha^3$ is $125\,000$ times smaller.

**Vacuum** has two jobs. It stops electrons from being scattered by gas, for which $10^{-3}$ Pa would do. It also protects the source and keeps the specimen clean, which need much more. The gun is separated from the column by small apertures and its own pumps.

---

# 4. Lens errors you correct every day

- **Defocus.** The lens is slightly too strong or too weak. It is also your most useful source of phase contrast.
- **Two-fold astigmatism.** The lens is stronger in one direction than in the other, because of small imperfections, or dirt on an aperture. You correct it with a **stigmator**, a weak quadrupole that adds the opposite error. Each lens group has its own: condenser, objective and diffraction.
- **Misalignment.** A beam that does not pass along the lens axis moves when the focus changes, and causes coma. You correct it with the deflectors.
- **Hysteresis.** The iron pole pieces remember earlier currents. Approach important settings from the same side, or use the normalise function.

Spherical and chromatic aberration are not in this list. They are not faults of construction, and no stigmator removes them.

---

# 5. Depth of field and depth of focus

Because the angles are small, a point stays sharp over a long distance. If $d$ is the detail you want to keep, then at the specimen

$$
D_{ob} \approx \frac{d}{\alpha}, \qquad D_{im} \approx M^2 D_{ob} .
$$

The first is the **depth of field**. For $d=0.2$ nm and $\alpha = 10$ mrad it is 20 nm, so most of a thin specimen is in focus at once. A TEM image is therefore a *projection*. It does not tell you at which height a feature sits. With a corrector and $\alpha=30$ mrad, for $d = 0.1$ nm, the depth of field drops to about 3 nm, and focus becomes a tool for depth.

The second is the **depth of focus**. At $M = 500\,000$ it is 5 km. The viewing screen and a camera half a metre lower are both in focus.

---

# 6. The stage

The specimen sits in a gap of a few millimetres between the pole pieces. A narrow gap gives a short focal length and small aberrations. A wide gap leaves space for tilting, X-ray detectors and in-situ holders. Every instrument is a compromise between the two.

Set the specimen to the **eucentric height** first. This is the height at which a tilt does not move the image sideways. The objective current then has its standard value. Magnification, camera length and rotation are calibrated only there.

---

# Recitation / self-check questions

1. Reverse the current in an objective lens. What happens to the focal length and to the rotation?
2. By what factor must $B_0$ change to keep the same thin-lens focal length when you go from 200 to 300 kV?
3. Draw the rays for $u = 1.5f$. Mark the back focal plane and the image plane, and find $M$.
4. The image stretches in one direction when you underfocus and in the perpendicular direction when you overfocus. What is wrong, and what do you use to correct it?
5. Two particles overlap in the image. How could you find out which is on top?

---

# Further reading

- D. B. Williams and C. B. Carter, *Transmission Electron Microscopy*, 2nd ed. (Springer, 2009), chapters 6, 8 and 9.
- L. Reimer and H. Kohl, *Transmission Electron Microscopy*, 5th ed. (Springer, 2008), chapter 2.
- H. H. Rose, *Geometrical Charged-Particle Optics*, 2nd ed. (Springer, 2012).

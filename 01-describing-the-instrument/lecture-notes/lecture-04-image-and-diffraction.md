---
title: "Lecture 4 — Image and Diffraction Pattern"
subtitle: "Describing the Instrument"
---

# Learning objectives

By the end of this lecture you should be able to:

1. Explain why the back focal plane of the objective contains the diffraction pattern.
2. Describe image formation as two Fourier transforms with an aperture between them.
3. Measure a lattice spacing from a diffraction pattern using the camera length.
4. Set up selected-area diffraction, bright-field and dark-field imaging, and say what limits each.
5. Explain how lattice images and phase contrast arise.

---

# 1. Direction becomes position

A lens brings parallel rays to one point in its back focal plane. A ray leaving the specimen at a small angle $\theta$ arrives there at the distance

$$
r = f\,\theta .
$$

It does not matter where on the specimen the ray started. **The back focal plane is a map of directions.** That is the definition of a diffraction pattern.

In wave language, let $\psi(\mathbf r)$ be the wave that leaves the specimen. Waves travelling at angle $\theta$ correspond to the spatial frequency $g = \theta/\lambda$, a fringe spacing of $d=1/g=\lambda/\theta$. The amplitude in the back focal plane is the Fourier transform

$$
\Psi(\mathbf g) = \int \psi(\mathbf r)\,e^{-2\pi i\mathbf g\cdot\mathbf r}\,d^2r ,
$$

and what you record is $|\Psi|^2$. The lens then transforms once more, and the image wave is

$$
\boxed{\ \psi_{im}(\mathbf r) = \mathcal F^{-1}\big[\,A(\mathbf g)\,e^{-i\chi(\mathbf g)}\,\Psi(\mathbf g)\,\big]\ }
$$

$A$ is 1 inside the objective aperture and 0 outside it. $\chi$ is the phase error of the lens, which includes defocus. This is Abbe's theory of the microscope, from 1873. All TEM image simulation ends with this step.

*A note on conventions.* Here $g=1/d$. Chapter 02 uses wave vectors with $k=2\pi/\lambda$, so there $|\mathbf G|=2\pi/d$. The geometry is the same.

---

# 2. Two modes, one lens

The first image is a few centimetres to decimetres below the back focal plane. The intermediate lens can be focused on either.

- Focused on the **image plane**: the screen shows an image.
- Focused on the **back focal plane**: the screen shows the diffraction pattern.

Nothing changes at the specimen. The same electrons are projected in another way.

**Interactive.** In the [Column Ray Lab](../widgets/column-ray-lab.html), move the intermediate lens slowly from one mode to the other. In between you see several displaced images, one for each beam. This is what you see on a real screen when a diffraction pattern is out of focus.

---

# 3. Camera length

The later lenses magnify the pattern. We describe the total effect by an imaginary distance $L$, the **camera length**, over which the pattern would grow to the same size without lenses. A spacing $d$ appears at the distance

$$
R = L\tan2\theta_B \approx \frac{\lambda L}{d}
\qquad\Rightarrow\qquad
\boxed{\ Rd = \lambda L\ }
$$

*Example.* Aluminium (111) planes have $d=0.234$ nm. At 200 kV and $L=1$ m, $R = 2.51\ \text{pm}\times1\ \text{m}/0.234\ \text{nm} = 10.7$ mm.

The displayed camera length can be wrong by several per cent, because it depends on lens currents and specimen height. For accurate work, calibrate with a known crystal under identical conditions. Ratios and angles in the same pattern do not depend on $L$, so use them first when you index.

---

# 4. Two apertures

| | Objective aperture | Selected-area aperture |
|---|---|---|
| Plane | back focal plane | first image plane |
| Selects | directions | an area |
| Used in | image mode, for contrast | diffraction mode, for the region |

## Selected-area diffraction

An aperture in the first image plane acts like a virtual aperture on the specimen, smaller by the magnification $M\approx50$. A 10 µm hole selects 200 nm. Smaller holes do not help much on an uncorrected lens. Spherical aberration shifts the image carried by a beam at angle $\theta$ by $C_3\theta^3$. With $C_3=1.2$ mm and $\theta=20$ mrad this is 10 nm. For $\theta=40$ mrad it is 77 nm. High-order spots then come from a neighbouring region. To study smaller areas, make the *beam* small instead (Lecture 6).

## Bright field and dark field

Put the objective aperture around the direct beam and you get a **bright-field** image. Regions that scatter strongly appear dark. Put it around a diffracted beam and you get a **dark-field** image. Only regions that diffract into that beam appear bright. In practice you tilt the incident beam, so that the diffracted beam travels along the axis, where aberrations are smallest.

With one beam in the aperture the image has no lattice, whatever the magnification. Its resolution is about $0.61\lambda/\alpha$, where $\alpha$ is the small semi-angle of the aperture. Its contrast is a map of how strongly each region feeds that beam. This is **diffraction contrast**. Chapter 02, Lecture 6 calculates it.

---

# 5. Two beams make a lattice

Let the direct beam, with amplitude 1, and one diffracted beam, with small amplitude $a$ and phase $\eta$, both pass the aperture:

$$
|1+a\,e^{i(2\pi gx+\eta)}|^2 = 1+a^2+2a\cos(2\pi gx+\eta).
$$

Fringes appear with the spacing $1/g=d$. The contrast is proportional to the amplitude $a$, not to the intensity $a^2$, so weak beams give visible fringes. The *position* of the fringes depends on $\eta$, which includes the lens phase $\chi$. Bright fringes are therefore not automatically atomic planes.

**Interactive.** The [Back Focal Plane Lab](../widgets/back-focal-plane-lab.html) lets you choose which beams form the image. Reduce the aperture until the lattice disappears, and check that this happens when the first spots are cut off, at $\alpha=\lambda/d$.

---

# 6. Contrast from a phase object

A thin specimen changes the phase of the wave: $\psi\approx1+i\phi(\mathbf r)$ for small $\phi$. In focus, the intensity is $1+\phi^2\approx1$. The scattered wave is a quarter period out of step with the direct wave and does not interfere with it in first order.

Any extra phase $\chi$ between the two changes this. For a weak phase object,

$$
\mathcal F\lbrack I\rbrack(\mathbf g) = \delta(\mathbf g) + 2\,\Phi(\mathbf g)\,\sin\chi(g),
\qquad \chi(g) = \pi\lambda C_1g^2+\tfrac12\pi\lambda^3C_3g^4 .
$$

$\Phi$ is the Fourier transform of $\phi$, and $C_1$ is the defocus (negative for underfocus). The function $\sin\chi$ is the **contrast transfer function**. Where it is zero, that spacing is missing from the image. Where it changes sign, contrast is reversed. The rings in the Fourier transform of an image of amorphous carbon show it directly. They are called Thon rings, and microscopists use them to measure defocus and astigmatism.

With $C_3=0$ and $C_1=-60$ nm at 200 kV, the first zero is at $g=1/\sqrt{\lambda|C_1|}=2.6$ nm$^{-1}$, or $d=0.39$ nm. In the widget, choose *Amorphous film* and *Phase object* and set this defocus. A fine speckle appears. It is phase contrast from a film without any grains, and a bright speckle is not an atom. Then tick *Show the Fourier transform of the image* and find the dark ring at this spacing. Before you interpret any high-resolution image, ask which spacings the transfer function has removed or reversed.

---

# Recitation / self-check questions

1. Two identical grains are 1 µm apart. Where in the back focal plane do their (111) beams arrive?
2. At 300 kV and $L=0.8$ m you measure $R=7.7$ mm. What is $d$? Suggest a material.
3. You want to see 0.2 nm fringes at 200 kV. What is the smallest objective aperture, in mrad?
4. Why does tilted-beam dark field give a sharper image than a displaced aperture?
5. A bright-field image of a polycrystalline film shows some dark grains. You tilt by 2° and other grains become dark. Which contrast mechanism is it?
6. Underfocus gives Thon rings. Which change tells you that astigmatism is present?

---

# Further reading

- D. B. Williams and C. B. Carter, *Transmission Electron Microscopy*, 2nd ed. (Springer, 2009), chapters 9, 11, 22 and 28.
- J. C. H. Spence, *High-Resolution Electron Microscopy*, 4th ed. (Oxford University Press, 2013).
- E. J. Kirkland, *Advanced Computing in Electron Microscopy*, 3rd ed. (Springer, 2020), chapters 2 and 3.

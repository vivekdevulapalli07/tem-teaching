---
title: "Lecture 1 — The Electron as a Probe"
subtitle: "Describing the Instrument"
---

# Learning objectives

By the end of this lecture you should be able to:

1. Derive the relativistic wavelength of an electron from its accelerating voltage.
2. Explain why the wavelength alone does not set the resolution of an electron microscope.
3. Describe a thin specimen as a phase shift, using the interaction constant $\sigma$.
4. Say what is meant by temporal and transverse coherence, and estimate both.
5. Give reasons for choosing a high or a low voltage.

---

# 1. Why electrons?

A microscope cannot resolve much below the wavelength it uses. For green light that is a few hundred nanometres, about a thousand atoms. To see atoms you need a wavelength below 0.1 nm and something that can be focused.

| Probe | Wavelength at a typical energy | Can it be focused to an atom? | Interaction with matter |
|---|---|---|---|
| Visible light | 400 to 700 nm | no | weak to strong |
| X-rays | 0.1 nm at 12.4 keV | difficult, lenses are weak | weak |
| Neutrons | 0.18 nm at 25 meV | no | very weak |
| Electrons | 0.0025 nm at 200 keV | yes, with magnetic lenses | very strong |

Electrons carry charge. That one property explains most of this course:

- Fields can bend them, so lenses, scanning coils and correctors are possible.
- Nuclei and electrons in the specimen scatter them strongly, so a single atom gives a visible signal.
- The same strong scattering forces us to use thin specimens and high vacuum, and makes the simplest scattering theory fail within tens of nanometres. Chapter 02 is about that failure and how to handle it.

---

# 2. From voltage to wavelength

An electron that falls through a potential $V$ gains the kinetic energy $eV$. Its total energy is then $E = eV + m_0c^2$. Special relativity links energy and momentum by $E^2 = p^2c^2 + m_0^2c^4$, so

$$
p^2c^2 = (eV + m_0c^2)^2 - m_0^2c^4 = 2m_0c^2\,eV\left(1+\frac{eV}{2m_0c^2}\right).
$$

De Broglie's relation $\lambda = h/p$ gives

$$
\boxed{\ \lambda = \frac{h}{\sqrt{2m_0eV\left(1+\dfrac{eV}{2m_0c^2}\right)}}\ }
$$

This is exact. The factor in brackets is often called a relativistic correction, but nothing has been approximated. It is convenient to absorb it in a corrected voltage $V^* = V(1+eV/2m_0c^2)$, so that $\lambda = h/\sqrt{2m_0eV^*}$ looks like the classical formula. $V^*$ comes back in every lens equation.

The rest energy $m_0c^2$ is 511 keV, so a 200 kV electron is truly relativistic:

| Voltage (kV) | $\lambda$ without relativity (pm) | $\lambda$ (pm) | $v/c$ | $m/m_0$ | $V^*$ (kV) |
|---|---|---|---|---|---|
| 60 | 5.01 | 4.87 | 0.45 | 1.12 | 63.5 |
| 80 | 4.34 | 4.18 | 0.50 | 1.16 | 86.3 |
| 100 | 3.88 | 3.70 | 0.55 | 1.20 | 109.8 |
| 200 | 2.74 | 2.51 | 0.70 | 1.39 | 239.1 |
| 300 | 2.24 | 1.97 | 0.78 | 1.59 | 388.1 |

Ignoring relativity at 300 kV gives a wavelength that is 14 % too long. Every diffraction pattern would then be indexed with the wrong lattice parameter.

**Notebook.** [Electron wavelength vs. potential](../electron-wavelength-vs-potential.ipynb) computes both formulas and their difference. Run it before Chapter 02, which uses $k = 2\pi/\lambda$ throughout.

---

# 3. Small wavelength, small angles

A crystal plane spacing $d$ deflects the beam by about $2\theta_B \approx \lambda/d$. For $d = 0.2$ nm at 200 kV this is 12.5 mrad, or 0.7°. X-ray diffraction from the same planes happens at tens of degrees. Three things follow.

- Small-angle approximations, $\sin\theta\approx\theta$, are nearly always good enough.
- The electrons travel mostly forward. The "paraxial" and "forward scattering" approximations of later chapters rest on this.
- The Ewald sphere, with radius $k=2\pi/\lambda$, is almost flat, so many diffracted beams are excited at once.

The Rayleigh limit for a lens that accepts a cone of semi-angle $\alpha$ is $0.61\lambda/\alpha$. A light microscope can use $\alpha$ close to 90°. A round magnetic lens is restricted to roughly 10 mrad by its aberrations. At 200 kV this gives

$$
\frac{0.61 \times 2.51\ \text{pm}}{0.010} = 153\ \text{pm},
$$

which is 60 times the wavelength. **The lens, not the wavelength, limits an electron microscope.** Lecture 6 returns to this, and Chapter 03 shows how to correct it.

---

# 4. A thin specimen shifts the phase

Inside the specimen the electron is attracted by the nuclei, which are only partly screened. The electrostatic potential $\varphi(\mathbf r)$, averaged over the volume, is around 10 to 20 V for most solids. It is tiny compared with 200 kV, but it slightly raises the momentum and so shortens the wavelength.

For kinetic energy $eV$, a small extra potential $\varphi$ changes $p$ by $\delta p = e\varphi/v$. The phase gained over a path $dz$ relative to vacuum is $\delta p\,dz/\hbar$. Adding this up through a thin specimen,

$$
\phi(x,y) = \sigma\int \varphi(x,y,z)\,dz, \qquad
\boxed{\ \sigma = \frac{e}{\hbar v} = \frac{2\pi m e\lambda}{h^2}\ }
$$

with $m$ the relativistic mass. The **interaction constant** $\sigma$ is 7.29 mrad V$^{-1}$ nm$^{-1}$ at 200 kV and 6.53 at 300 kV.

*Example.* A 10 nm film with a mean potential of 12 V shifts the phase by $0.00729\times12\times10 = 0.87$ rad. That is already close to one radian, for only about 40 atomic layers. A "weak phase object", with phase much less than 1, must therefore be only a few nanometres thick, or made of light atoms.

The exit wave of a thin specimen is $\psi = e^{i\sigma\varphi_p(x,y)}$, where $\varphi_p$ is the projected potential. Its intensity is $|\psi|^2=1$ everywhere. A perfect microscope in perfect focus would show nothing. Producing contrast from phase is a recurring task, first in Lecture 4.

---

# 5. One electron at a time

At 100 pA, a beam contains $6\times10^{8}$ electrons per second. A 200 kV electron travels at $0.70c$, so the average distance between two of them is 33 cm. The specimen is about 100 nm thick. Two electrons are almost never in it together.

Interference patterns still form. Each electron interferes with itself, and the pattern appears as the sum of many single arrivals. Tonomura and co-workers recorded this build-up in 1989. For microscopy it has two practical meanings:

- We may calculate one electron wave and square it. We then add the intensities for different energies and directions.
- The image is a counting experiment. With $N$ electrons in a pixel the noise is $\sqrt N$, whatever the lens quality. Chapters 04 and 06 build on this.

---

# 6. Coherence

A real source emits a range of energies and has a finite size. Both limit interference.

**Temporal coherence** comes from the energy spread $\Delta E$. The wave trains have a length of about

$$
L_c \approx \frac{vh}{\Delta E},
$$

which is 1.2 µm for $\Delta E = 0.7$ eV at 200 kV. That is much longer than any path difference in a specimen. The energy spread matters for another reason: lenses focus different energies at different heights (chromatic aberration).

**Transverse coherence** comes from the source size. If the source is seen from the specimen under a semi-angle $\beta$, two points of the specimen are illuminated coherently when they are closer than about

$$
X_c \approx \frac{\lambda}{2\pi\beta}.
$$

For $\beta = 0.1$ mrad at 200 kV, $X_c \approx 4$ nm. To see interference between beams from a large unit cell, or phase contrast from a defocused image, $\beta$ must be small. That costs intensity, and how much it costs depends on the source. This is the subject of Lecture 2.

---

# 7. Choosing the voltage

| Higher voltage | Lower voltage |
|---|---|
| shorter wavelength | stronger scattering, more contrast from light atoms |
| longer mean free path, thicker specimens | thinner specimens required |
| smaller effect of chromatic aberration | larger effect of chromatic aberration |
| less ionisation damage per electron | more ionisation damage per electron |
| more knock-on damage | little or no knock-on damage |

Knock-on damage is a direct collision with a nucleus of mass $M$. The largest energy it can receive is

$$
T_{max} = \frac{2E(E+2m_0c^2)}{Mc^2}, \qquad E = eV .
$$

For carbon this is 44 eV at 200 kV and 16 eV at 80 kV. Removing an atom from graphene takes a little over 20 eV. This is why graphene and carbon nanotubes are usually studied at 80 kV or below, and metals usually at 200 or 300 kV.

---

# Recitation / self-check questions

1. Derive the wavelength formula starting from $E^2=p^2c^2+m_0^2c^4$. At which voltage does the classical formula become wrong by 1 %?
2. Your calibration file assumes 200 kV, but the microscope was at 80 kV. By what factor are your measured lattice spacings wrong?
3. How thick can a film with a mean potential of 12 V be at 300 kV before its average phase shift reaches $\pi/2$?
4. Does a constant phase shift change the image? Which part of $\varphi_p(x,y)$ matters?
5. A colleague says that a beam of 1 nA is noisy because the electrons repel each other in the specimen. Estimate the distance between electrons and reply.

---

# Further reading

- D. B. Williams and C. B. Carter, *Transmission Electron Microscopy*, 2nd ed. (Springer, 2009), chapters 1 to 4.
- L. Reimer and H. Kohl, *Transmission Electron Microscopy*, 5th ed. (Springer, 2008), chapters 2 and 3.
- A. Tonomura, J. Endo, T. Matsuda, T. Kawasaki and H. Ezawa, "Demonstration of single-electron buildup of an interference pattern", *Am. J. Phys.* **57**, 117 (1989).
- J. C. Meyer *et al.*, "Accurate measurement of electron beam induced displacement cross sections for single-layer graphene", *Phys. Rev. Lett.* **108**, 196102 (2012).

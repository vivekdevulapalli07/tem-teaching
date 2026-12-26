---
title: "Lecture 5 — Electrons Meet the Specimen"
subtitle: "Describing the Instrument"
---

# Learning objectives

By the end of this lecture you should be able to:

1. Distinguish elastic from inelastic, and coherent from incoherent scattering.
2. Use cross-sections and mean free paths to estimate how much of the beam scatters.
3. Name the signals that leave the specimen and the information each one carries.
4. Identify the main contrast mechanisms.
5. Decide how thin a specimen must be, and describe how the beam damages it.

---

# 1. What can happen to an electron

A beam electron can meet a nucleus or an electron of the specimen.

**Elastic scattering** is deflection by the nucleus, whose charge is partly screened by the electron cloud. The nucleus is so heavy that almost no energy is transferred at these small angles. (A rare collision that throws the electron almost straight back can transfer tens of eV to a light atom. That is knock-on damage, Section 7.) Angles range from a few milliradians to 100 mrad and more.

**Inelastic scattering** transfers energy, mostly to other electrons. The angles are small, typically below a few milliradians.

| Process | Energy loss | Typical angle | Gives you |
|---|---|---|---|
| Elastic | below 1 eV | 1 to 100 mrad | images, diffraction |
| Phonons | about 0.01 to 0.1 eV | 5 to 100 mrad | diffuse background, heating |
| Plasmons | 5 to 30 eV | below 1 mrad | thickness, electron density |
| Inner-shell ionisation | 50 eV to many keV | a few mrad | EELS edges, X-rays |

A second distinction is **coherent** or **incoherent**. Waves scattered coherently by different atoms have a fixed phase relation, so we add amplitudes. In a crystal they concentrate in Bragg beams. For incoherent scattering we add intensities. Elastic scattering at low angles is mostly coherent. At high angles, thermal vibration destroys the phase relation between atoms, and the scattering is close to incoherent.

---

# 2. Cross-section and mean free path

An atom presents a target area, the cross-section $\sigma_{at}$, to the beam. (It has nothing to do with the interaction constant $\sigma$ of Lecture 1.) With $n$ atoms per volume, the average distance between two events is the **mean free path**

$$
\Lambda = \frac{1}{n\,\sigma_{at}} = \frac{A}{N_A\,\rho\,\sigma_{at}} .
$$

The number of events in a thickness $t$ follows a Poisson distribution with mean $t/\Lambda$, so the fraction that is not scattered is

$$
\boxed{\ \frac{I_0}{I_t} = e^{-t/\Lambda}\ }
$$

Rutherford's formula, with screening, describes the elastic part. For one atom,

$$
\frac{d\sigma_{at}}{d\Omega} \propto \frac{Z^2}{(\theta^2+\theta_0^2)^2},
$$

where $\theta_0$, about 10 to 40 mrad, describes the screening. At high angles, $\theta\gg\theta_0$, the signal follows $Z^2$. Integrated over all angles, the dependence is closer to $Z^{4/3}$.

Some values at 200 kV, from the model used in the widget below:

| | Elastic $\Lambda$ (nm) | Inelastic $\Lambda$ (nm) | Not scattered at 20 nm | Not scattered at 100 nm |
|---|---|---|---|---|
| Carbon | 280 | 140 | 81 % | 35 % |
| Silicon | 180 | 110 | 75 % | 24 % |
| Copper | 41 | 89 | 50 % | 3 % |
| Gold | 16 | 66 | 20 % | below 0.1 % |

These are values for an amorphous material, accurate to perhaps 20 or 30 %. For silicon, a measured inelastic mean free path is $142\pm5$ nm (Iakoubovskii *et al.*, 2008), longer than the model gives. In a crystal, the elastic scattering depends strongly on orientation.

**Interactive.** The [Scattering Lab](../widgets/scattering-lab.html) follows single electrons through a foil. Compare carbon and gold at the same thickness, then watch the bright-field signal.

---

# 3. Why "single scattering" fails so quickly

At 20 nm of copper, half the electrons have scattered at least once and many of them more than once. In a crystal it is worse. The atoms scatter in phase, and a strong Bragg beam can take all the intensity from the direct beam within 10 to 50 nm. It then scatters back.

So for nearly every real specimen the assumption behind X-ray crystallography, that each particle scatters at most once, is wrong for electrons. This is the reason for the structure of Chapter 02. It starts from the wave equation, uses single scattering (the Born approximation) where it holds, and then replaces it with Bloch waves and the Howie–Whelan equations.

---

# 4. Signals

- **Direct and diffracted electrons**: images and diffraction patterns.
- **High-angle scattered electrons**: atomic-number contrast in STEM.
- **Electrons that lost energy (EELS)**: the energy of an ionisation edge identifies the element. Its fine structure shows bonding and oxidation state. The method is strong for light elements and needs thin specimens.
- **X-rays (EDX)**: an ionised atom relaxes and emits an X-ray with an energy characteristic of the element. The spectra are easy to read, and the method is strong for heavier elements. Light atoms emit few X-rays, and only a part of all X-rays reaches the detector.
- **Secondary electrons, visible light (cathodoluminescence), induced current**: surface shape, optical and electrical properties.

EELS also measures the **thickness**. If $I_0$ is the zero-loss intensity and $I_t$ the total spectrum, then $t = \Lambda_{in}\ln(I_t/I_0)$. A ratio $t/\Lambda_{in}$ below about 0.5 is good for EELS and for high-resolution work.

---

# 5. Contrast

Contrast is a relative difference in intensity, $C = \Delta I/I$. It has to come from somewhere.

| Contrast | Origin | Where you see it |
|---|---|---|
| Mass–thickness | more atoms, or heavier ones, scatter more electrons outside the aperture | amorphous and biological material |
| Diffraction | local orientation or strain changes the Bragg beams | grains, dislocations, stacking faults |
| Phase | several beams interfere | lattice images, thin light materials |
| Atomic number ($Z$) | incoherent high-angle scattering | HAADF-STEM |

Most images contain more than one. The usual test is to change one parameter. Tilt changes diffraction contrast strongly and mass–thickness contrast hardly. Defocus changes phase contrast.

HAADF looks like a simple measure of mass, but only for thin specimens. In the widget, the gold signal no longer increases in proportion to thickness beyond some tens of nanometres. In very thick material it falls again, because electrons are scattered beyond the detector. In crystals aligned with the beam, channelling changes it further.

---

# 6. How thin?

| Aim | Useful thickness at 200 to 300 kV |
|---|---|
| Atomic-resolution phase contrast | below 10 nm |
| Atomic-resolution HAADF, EELS | 20 to 50 nm |
| EDX | 50 to 100 nm |
| Dislocations by diffraction contrast | 100 to 200 nm |

These are guide values for materials of medium atomic number. Preparation methods include electropolishing (metals), ion milling (most hard materials), focused ion beam lift-out (a chosen site), ultramicrotomy (polymers and biology), and drop casting (particles). Each leaves its own traces: amorphous surface layers, implanted ions, deformation, or solvent residue. Before you interpret a feature, ask whether the preparation could have made it.

---

# 7. Damage

- **Knock-on**: atoms are displaced by collision. It has a threshold voltage (Lecture 1). Lower the voltage.
- **Radiolysis**: ionisation breaks bonds. It is severe in polymers, biological material, zeolites and halides, and weak in metals. *Higher* voltage and cooling help, and above all a lower dose.
- **Heating**: usually small in good conductors, but not in isolated particles or thin insulating films.
- **Contamination**: hydrocarbons on the surface are polymerised by the beam. Clean the specimen and holder.

A good habit is to record the region once at low dose, work, then record it again. If the two images differ, the beam has become part of the experiment. Chapter 04 makes this quantitative.

---

# Recitation / self-check questions

1. Which thickness of gold leaves as many electrons unscattered as 100 nm of carbon at 200 kV? Use the table with $1/\Lambda=1/\Lambda_{el}+1/\Lambda_{in}$.
2. A spectrum has 70 % of its intensity in the zero-loss peak. What is $t/\Lambda_{in}$?
3. In the Scattering Lab, compare the HAADF signals of aluminium and gold at 5 nm and at 100 nm. When is a $Z^2$ rule reasonable?
4. An unknown film shows dark patches in bright field. Plan two quick tests that separate a thickness change from a grain orientation.
5. Your polymer shrinks under the beam. Why might going from 300 to 80 kV make it worse?

---

# Further reading

- D. B. Williams and C. B. Carter, *Transmission Electron Microscopy*, 2nd ed. (Springer, 2009), chapters 2 to 4, 10, 22, 32 and 37.
- R. F. Egerton, *Electron Energy-Loss Spectroscopy in the Electron Microscope*, 3rd ed. (Springer, 2011).
- K. Iakoubovskii, K. Mitsuishi, Y. Nakayama and K. Furuya, "Thickness measurements with electron energy loss spectroscopy", *Microsc. Res. Tech.* **71**, 626 (2008).
- D. C. Joy, *Monte Carlo Modeling for Electron Microscopy and Microanalysis* (Oxford University Press, 1995).

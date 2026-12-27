---
title: "Lecture 1 — Stimulus and Specimen: What a Holder Really Measures"
subtitle: "In-Situ Electron Microscopy"
---

# Learning objectives

By the end of this lecture you should be able to:

1. Choose between heating, biasing, straining, liquid and gas experiments for a given question.
2. Separate what the controller displays from what the specimen experiences.
3. Estimate how much the electron beam heats a specimen, and the radiation dose it delivers to a liquid.
4. List the control experiments that an in-situ claim needs.

---

# 1. The three questions

Every in-situ experiment applies a stimulus and watches a response. Before booking the microscope, answer three questions:

1. **Is the stimulus known?** The set-point belongs to the holder. The value at the grain you are looking at is a separate quantity, and often has to be measured on its own.
2. **Is the thin foil representative?** A lamella 100 nm thick has two free surfaces within 50 nm of every atom.
3. **Is the beam a bystander?** Electrons deposit energy, displace atoms and split molecules. Sometimes the beam is the real stimulus.

The rest of this lecture goes through the main holder types with these questions in mind.

---

# 2. Heating

**Furnace holders** heat the whole specimen cup. They reach equilibrium slowly and drift for minutes after each step, but the temperature is uniform and a thermocouple sits near the specimen. **MEMS chips** heat a membrane a few hundred micrometres across. They settle in milliseconds and drift far less, because so little material expands.

What to watch for:

- **Temperature.** Chip calibrations rely on the resistance of the heater. A lamella that touches the membrane only at its welds can be cooler than the chip. Check with an internal standard: a known melting point, a phase transition, or lattice expansion measured by diffraction.
- **Gas changes everything.** Gas carries heat away. A calibration of temperature against heater current or power, made in vacuum, therefore fails in a gas cell. Feedback on the heater resistance still holds the *heater* at the set temperature, but the temperature map changes, and the specimen can be cooler than the heater.
- **Surfaces.** Evaporation and surface diffusion speed up in vacuum. Small precipitates near a surface can dissolve or coarsen in ways the bulk never shows.
- **Quench rate.** Fast cooling is one of the best reasons to use a chip: you can freeze a state and examine it without time pressure.

---

# 3. Biasing and straining

**Electrical biasing** chips carry a current or field through a lamella. The applied voltage is accurate. The local field is not, because it depends on contacts, on leakage along ion-beam damaged and re-deposited surfaces, and on the geometry of the thin section. Measure the current at the same time, compare it with a bulk device, and map the field directly where possible (centre-of-mass imaging in Chapter 05, or holography).

**Straining** holders range from simple tensile stages, which give a displacement but no local stress, to push-to-pull devices with a force sensor. Even without a sensor, the specimen carries its own gauge. A dislocation segment bowed to a radius $R$ under shear stress satisfies

$$
\tau \approx \frac{\mu b}{R}
$$

to within a factor set by the line tension. With $\mu=26$ GPa and $b=0.286$ nm (Al), a radius of 150 nm means about 50 MPa.

In a thin foil, dislocations feel image forces that pull them to the surfaces. Pile-ups still form, for example at grain boundaries, but the free surfaces screen their long-range stress, so the back stress differs from bulk. Mechanisms such as cross-slip, pinning and source operation can be observed directly. Bulk flow stresses should not be read off a foil.

---

# 4. Liquids and gases

There are two ways to keep a fluid in the column vacuum:

- **Environmental TEM** uses differential pumping. The specimen area is open, resolution is good, and the pressure is limited to roughly the ten-millibar range.
- **Closed cells** trap the fluid between two electron-transparent windows, usually silicon nitride a few tens of nanometres thick. They reach atmospheric pressure or hold a liquid, at the cost of extra scattering.

In a liquid cell the windows often bulge outwards under the pressure difference, so the liquid in the middle is thicker than the spacer suggests. Scattering in the windows and liquid lowers contrast. In TEM it also adds an energy spread that couples to $C_c$. In STEM the beam broadens on its way down, so objects near the **top** window are sharpest. In TEM it is objects near the bottom.

## Radiolysis

High-energy electrons split water into hydrated electrons, H, OH, H$_2$O$_2$, H$_2$ and H$^+$. The absorbed dose follows from the electron fluence and the stopping power $S$:

$$
\text{dose (J/kg)} = S\ [\mathrm{J\,m^2/kg}]\times\text{fluence}\ [\mathrm{m^{-2}}]
\quad\Rightarrow\quad
1\ e^-/\text{Å}^2 \approx 3.8\ \text{MGy in water at 300 kV}
$$

using $S\approx2.35\ \mathrm{MeV\,cm^2/g}$. For comparison, a dose of a few grays is lethal to a person. The radiolysis products reach a steady state within milliseconds to seconds at a concentration set by the **dose rate**, and they change the pH and the redox potential. Many published "growth" movies show metal ions being reduced by hydrated electrons. That is a valid experiment, provided it is described as one.

---

# 5. How hot does the beam make it?

Balance the heat deposited in a disc of diameter $d$ against conduction through the foil to a heat sink at radius $R_0$:

$$
\boxed{\ \Delta T = \frac{I\,(\Delta E/t)}{4\pi\kappa}\left[0.58 + 2\ln\frac{2R_0}{d}\right]\ }
$$

$I$ is the beam current in amperes and $\Delta E/t$ the mean energy loss per unit length in eV/m. The foil thickness cancels, since a thicker foil absorbs more and conducts more.

**Worked example.** $I=1$ nA, $\Delta E/t=0.6$ eV/nm, $d=100$ nm, $R_0=50$ µm. The bracket is 14.4. For silicon ($\kappa=150$ W/m K) the rise is a few millikelvin. For a polymer ($\kappa=0.2$) it is about 3 K. For an isolated nanoparticle with a poor contact it can be much larger, because the formula assumes a continuous foil.

Beam heating is therefore usually small. Knock-on damage, radiolysis and charging are usually not.

---

# 6. The control experiments

1. **Beam off.** Apply the same stimulus with the beam blanked, then look once.
2. **Beam only.** Illuminate at the same dose rate without the stimulus.
3. **Dose-rate series.** If the rate of the process follows the dose rate, the beam drives it.
4. **Fresh area.** Compare the area you watched with one you did not.
5. **Bulk comparison.** Check at least one number (a transition temperature, a rate) against a bulk measurement.

A paper that reports the first and the fourth is already more convincing than most.

---

# Recitation / self-check questions

1. You see precipitates dissolve at a displayed 480 °C, but the phase diagram gives 520 °C. List three explanations and one test for each.
2. Your lamella is 100 nm thick with 20 nm of ion-beam damaged material on each side. If the damaged layer conducts ten times better than the crystal, what fraction of the current passes through the crystal?
3. Estimate the dose rate in Gy/s for a liquid-cell movie at 30 e⁻/Å²/s and 300 kV.
4. Why does the beam-heating formula depend on the beam diameter only logarithmically?
5. For your own research problem, write down the stimulus, the independent measurement of it, and the two most important controls.

# Further reading

- M. L. Taheri et al., "Current status and future directions for in situ transmission electron microscopy", *Ultramicroscopy* **170**, 86 (2016). [doi:10.1016/j.ultramic.2016.08.007](https://doi.org/10.1016/j.ultramic.2016.08.007)
- N. de Jonge, F. M. Ross, "Electron microscopy of specimens in liquid", *Nature Nanotechnology* **6**, 695 (2011).
- N. M. Schneider et al., "Electron–water interactions and implications for liquid cell electron microscopy", *Journal of Physical Chemistry C* **118**, 22373 (2014).
- R. F. Egerton, P. Li, M. Malac, "Radiation damage in the TEM and SEM", *Micron* **35**, 399 (2004).

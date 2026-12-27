---
title: "Lecture 3 — Phase from 4D-STEM: Centre of Mass and Ptychography"
subtitle: "4D-STEM and Orientation Mapping"
---

# Learning objectives

By the end of this lecture you should be able to:

1. Derive the link between the centre of mass of a pattern and the electric field.
2. Explain what iCoM and dCoM images show.
3. Describe why overlapping probe positions make the phase recoverable.
4. Choose between ADF, CoM and ptychography for a given specimen.

---

# 1. Contrast from a phase object

A thin specimen barely changes the amplitude of the electron wave. It changes its phase (Chapter 02, Lecture 6):

$$
\psi_{\rm exit}(\mathbf r) = \psi_{\rm probe}(\mathbf r-\mathbf r_p)\,e^{i\sigma V_p(\mathbf r)},
$$

where $V_p$ is the projected potential and $\sigma$ the interaction constant, $6.5\times10^{-4}$ rad/(V Å) at 300 kV. An annular dark-field detector responds mainly to the strong scattering close to heavy nuclei, so oxygen next to strontium is nearly invisible. The phase contains both.

---

# 2. The centre of mass measures the field

Take the mean transverse wavevector of the pattern, its **centre of mass**:

$$
\langle\mathbf k\rangle = \sum_{\mathbf k} \mathbf k\, I(\mathbf r_p,\mathbf k).
$$

$I$ is normalised to 1. In quantum mechanics this is the expectation value of the momentum operator, $\langle\mathbf k\rangle=\frac{1}{2\pi i}\int\psi^*\nabla\psi\,d^2r$. Insert the exit wave. The gradient acts on the probe and on the phase factor. The first part is the centre of mass of the pattern without a specimen. It vanishes when the aperture is evenly filled and centred, whatever the aberrations of the probe. The second gives

$$
\boxed{\ \langle\mathbf k\rangle(\mathbf r_p) = \frac{\sigma}{2\pi}\int |\psi_{\rm probe}(\mathbf r-\mathbf r_p)|^2\,\nabla V_p(\mathbf r)\,d^2r\ }
$$

The shift of the pattern is the **gradient of the projected potential, averaged over the probe intensity**. Since $\mathbf E=-\nabla V$, it is a map of the electric field. Electrons are attracted to nuclei, so the pattern leans towards the nearest atom.

The older picture says that the whole disc moves as a rigid body. That holds only when the field is uniform across the probe, as for a p–n junction seen with a nanometre probe. At atomic resolution the disc hardly moves. Instead the intensity inside it is redistributed, and only the centre of mass keeps a simple meaning.

**Differential phase contrast (DPC)** with a detector split into four segments estimates the same quantity from the differences between opposite segments. It is fast and needs no camera, but it is approximate.

---

# 3. Integrate or differentiate

The vector map $\langle\mathbf k\rangle$ can be processed in two directions:

- **iCoM**: integrate it, by dividing by $\mathbf k$ in Fourier space. The result is the projected potential itself, blurred by the probe. It is roughly linear in atomic number, so light and heavy atoms are visible together. Dividing by $|\mathbf k|$ suppresses noise at high frequency, and amplifies it at low frequency, where slow background variations appear.
- **dCoM**: take the divergence. By Poisson's equation $\nabla\cdot\mathbf E=\rho/\varepsilon_0$, this is the projected charge density: positive nuclei surrounded by negative electrons. Differentiation amplifies noise, so it needs far more dose.

**Interactive.** Open the [Centre-of-Mass Lab](../widgets/centre-of-mass-lab.html), a simulated 4D-STEM scan of SrTiO$_3$. Lower the dose and note the order in which the four images fail.

Its limits follow from the derivation. It assumed a single multiplication by a phase factor, so the probe must not spread or channel inside the specimen. In practice this means a few nanometres. In thicker crystals the pattern still shifts, but the shift is no longer proportional to the field, and contrast can even reverse.

---

# 4. Ptychography

The centre of mass uses two numbers from each pattern. **Ptychography** uses all of them. The probe positions are chosen so that neighbouring illuminated areas overlap. Each piece of the specimen is then measured several times, with different parts of the probe, and only one object and one probe are consistent with all patterns together.

An iterative reconstruction goes round this loop:

1. Guess the object $O(\mathbf r)$ and the probe $P(\mathbf r)$.
2. Compute the exit wave $P(\mathbf r-\mathbf r_p)\,O(\mathbf r)$ and propagate it to the detector.
3. Keep the calculated phase and replace the amplitude by the measured $\sqrt{I}$.
4. Propagate back, and update $O$ and $P$ to reduce the mismatch.
5. Move to the next position. Repeat until nothing changes.

This has remarkable consequences:

- **The lens no longer sets the resolution.** The limit is the largest angle at which electrons are detected above noise, not the aperture. That is how ptychography at 80 kV overtook the lens-limited resolution of the same microscope.
- **Aberrations are solved for.** The probe is an output, including its defocus. A defocused probe is even useful, because it covers more area and allows larger scan steps.
- **Thickness can be included.** Multislice ptychography represents the object by several slices with propagation between them, the algorithm of Chapter 02 run backwards. It has reached a resolution limited by the thermal vibration of the atoms themselves.

The price is a dataset with enough overlap and known positions, a long computation, and results that depend on regularisation. Always check that a feature survives a change of reconstruction parameters.

---

# 5. Choosing a method

| | ADF | CoM / iCoM | Ptychography |
|---|---|---|---|
| Signal | high-angle scattering | first moment of the pattern | the whole pattern |
| Light atoms | poor | good | very good |
| Dose efficiency | low | good | best |
| Thickness | tens of nm | a few nm | tens of nm, with multislice |
| Live view | yes | yes | becoming possible |
| Fails when | light atoms, low dose | thick or strongly tilted specimens | positions unknown, too little overlap |

---

# Recitation / self-check questions

1. Carry out the derivation of Section 2. Where do you use that the aperture is centred? Show that coma adds nothing to $\langle\mathbf k\rangle$ in vacuum. What does it change in the boxed formula?
2. A uniform field $E$ over a thickness $t$ deflects the beam by an angle of about $\lambda\sigma Et/2\pi$. Evaluate it for a p–n junction with 1 V across 50 nm in a 100 nm foil at 300 kV. Is it larger or smaller than a typical convergence angle?
3. In the lab, place the probe on a Sr column. Why is the centre of mass zero even though the field near the nucleus is enormous?
4. At which dose does oxygen disappear from ADF, from iCoM and from dCoM? Relate the order to Section 3.
5. The scan step is 0.4 Å and the probe is 0.5 Å in diameter. How would you change the experiment so that a step of 2 Å still gives enough overlap for ptychography?

# Further reading

- K. Müller et al., "Atomic electric fields revealed by a quantum mechanical approach to electron picodiffraction", *Nature Communications* **5**, 5653 (2014). [doi:10.1038/ncomms6653](https://doi.org/10.1038/ncomms6653)
- I. Lazić, E. G. T. Bosch, S. Lazar, "Phase contrast STEM for thin samples: integrated differential phase contrast", *Ultramicroscopy* **160**, 265 (2016). [doi:10.1016/j.ultramic.2015.10.011](https://doi.org/10.1016/j.ultramic.2015.10.011)
- Y. Jiang et al., "Electron ptychography of 2D materials to deep sub-ångström resolution", *Nature* **559**, 343 (2018).
- Z. Chen et al., "Electron ptychography achieves atomic-resolution limits set by lattice vibrations", *Science* **372**, 826 (2021).

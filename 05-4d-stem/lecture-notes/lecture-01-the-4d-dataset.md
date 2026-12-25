---
title: "Lecture 1 — The 4D Dataset and Virtual Detectors"
subtitle: "4D-STEM and Orientation Mapping"
---

# Learning objectives

By the end of this lecture you should be able to:

1. Describe a 4D-STEM dataset and estimate its size and acquisition time.
2. Choose a convergence angle for a given question.
3. Construct bright-field, dark-field and annular images after the experiment.
4. Find weak or rare features with mean and maximum patterns.

---

# 1. Keep everything

A conventional STEM detector adds up all electrons that fall on it and records one number per probe position. Which electrons it collects is fixed by hardware before the scan starts. **4D-STEM** replaces it with a camera. At every probe position $\mathbf r_p=(x,y)$ it stores the whole diffraction pattern over $\mathbf k=(k_x,k_y)$, giving a function of four variables:

$$
I(x, y, k_x, k_y).
$$

Every STEM image is a sum over part of this dataset. If $D(\mathbf k)$ is a detector (1 inside, 0 outside), then

$$
\boxed{\ V(\mathbf r_p) = \sum_{\mathbf k} D(\mathbf k)\, I(\mathbf r_p,\mathbf k)\ }
$$

is the image that detector would have recorded. You choose $D$ after the experiment and can change it as often as you like. This is a **virtual detector**.

**Interactive.** Open the [Virtual Detector Lab](../widgets/virtual-detector-lab.html). Drag the probe to read patterns, and drag the detector to build images.

---

# 2. Size and speed

The bill arrives in bytes and seconds:

$$
\text{size} = N_xN_yN_{k_x}N_{k_y}\times\text{bytes per pixel}, \qquad \text{time}=\frac{N_xN_y}{f_{\rm det}} .
$$

A $256\times256$ scan with a $256\times256$ detector at 16 bits is 8.6 GB. At 1000 patterns per second it takes 66 s, during which the specimen drifts. This is why detector speed (Chapter 06) decides what is practical, and why most analyses begin by binning the patterns, or by reducing them to a short list of measured disc positions.

---

# 3. The convergence angle decides the experiment

The convergence semi-angle $\alpha$ sets the probe size and the disc size together:

$$
d_{\rm probe} \approx 0.61\,\frac{\lambda}{\alpha}, \qquad \text{disc radius in reciprocal space} = \frac{\alpha}{\lambda}.
$$

They pull in opposite directions. Discs overlap once $2\alpha/\lambda$ exceeds the reciprocal lattice spacing $g$, which is the same as saying that the probe has become smaller than the lattice spacing. That separates two regimes:

| | Small $\alpha$ (0.5 to 3 mrad) | Large $\alpha$ (15 to 35 mrad) |
|---|---|---|
| Probe | 0.5 to several nm | below 0.1 nm |
| Pattern | separate spots or small discs | overlapping discs |
| Used for | orientation, phase, strain, amorphous order | centre of mass, ptychography |
| Lecture | 2 | 3 |

Two more parameters matter. The **camera length** has to fit the largest angle you need on the detector, with enough pixels across each disc for the smallest shift you want to measure. The **scan step** should be about the probe size: larger steps skip parts of the specimen, smaller ones repeat the dose.

---

# 4. A small zoo of virtual detectors

- **Virtual bright field:** a disc on the direct beam. Strong signal, so it is good for navigation. The contrast is that of Chapter 02: thickness, bending and strong diffraction.
- **Virtual dark field:** a disc on one reflection. It lights up every region that diffracts there. Unlike a conventional dark-field image, you can make one for each spot from a single exposure.
- **Annular:** a ring from $k_1$ to $k_2$. A ring on the amorphous halo maps amorphous material, and a ring at high angle gives mass–thickness contrast.
- **Superlattice mask:** a set of small discs on the ordered reflections only. The signal per disc is weak, but adding all symmetry-related discs recovers it.

A virtual detector needs separated features. If a matrix spot sits on top of the precipitate spot, no mask can split them and you need the fitting or matching methods of Lecture 2.

---

# 5. Look before you mask

You cannot look at 65 536 patterns. Two summaries help you to decide where to put a detector:

- The **mean pattern** shows what is common. It is the selected-area pattern of the scanned region.
- The **maximum pattern** takes, for every detector pixel, the largest value in the scan. It shows what is rare: a spot that appears in only ten positions is invisible in the mean but bright in the maximum.

The maximum also collects hot pixels and cosmic rays, so check that a feature covers more than one pixel. Clustering methods such as non-negative matrix factorisation extend the same idea. They propose a few representative patterns and a map of where each occurs. Treat their output as a suggestion of where to look, since nothing forces a component to be a physical phase.

---

# Recitation / self-check questions

1. Estimate file size and acquisition time for a $512\times512$ scan with a $128\times128$ detector at 16 bits and 10 000 patterns/s.
2. At 200 kV, for which $\alpha$ do the (000) and (111) discs of aluminium ($d=0.234$ nm) just touch? What is the probe size there?
3. In the lab, find the ordered precipitates. Which summary pattern shows their spots, and why?
4. Compare the virtual dark-field image of one {111} spot with a ring that covers all {111} spots. What does each say about a grain?
5. Why does a smaller virtual detector sometimes give a better signal-to-noise ratio than a larger one?

# Further reading

- C. Ophus, "Four-dimensional scanning transmission electron microscopy (4D-STEM): from scanning nanodiffraction to ptychography and beyond", *Microscopy and Microanalysis* **25**, 563 (2019). [doi:10.1017/S1431927619000497](https://doi.org/10.1017/S1431927619000497)
- B. H. Savitzky et al., "py4DSTEM: a software package for four-dimensional scanning transmission electron microscopy data analysis", *Microscopy and Microanalysis* **27**, 712 (2021).

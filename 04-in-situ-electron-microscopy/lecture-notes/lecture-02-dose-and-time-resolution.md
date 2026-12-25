---
title: "Lecture 2 — Dose, Speed and Visibility"
subtitle: "In-Situ Electron Microscopy"
---

# Learning objectives

By the end of this lecture you should be able to:

1. Use the Rose criterion to find the dose needed to see an object.
2. Combine visibility, motion blur and radiation damage into one operating map.
3. Decide from four numbers whether an experiment is possible at all.
4. Plan an in-situ 4D-STEM scan with realistic frame times.

---

# 1. How many electrons does it take to see something?

An object of diameter $d$ changes the local intensity by a fraction $C$, its contrast. If $N$ electrons fall on its area in one frame, the signal is $CN$ and the Poisson noise is $\sqrt N$, so

$$
\mathrm{SNR} = C\sqrt N .
$$

Rose found that a human observer needs an SNR of about 5 to pick out a feature reliably. Therefore

$$
\boxed{\ N \ge \frac{25}{C^2}\ }
$$

With $C=0.1$ this is 2500 electrons on the object, in every frame in which you want to see it. The number does not depend on magnification or pixel size. A smaller object needs the same number of electrons on a smaller area, so the **dose** rises as $1/d^2$.

---

# 2. Three limits, one map

Let $k$ be the dose rate, $\tau$ the frame time, $v$ the speed of the object, $T$ the length of the movie and $D_c$ the critical dose of the specimen. Three conditions must hold together:

| Limit | Condition | On a log–log map of $k$ against $\tau$ |
|---|---|---|
| Visibility | $k\tau\,\dfrac{\pi d^2}{4} \ge \dfrac{25}{C^2}$ | line of slope $-1$, stay above |
| Blur | $v\tau \le d/2$ | vertical line, stay to the left |
| Damage | $kT \le D_c$ | horizontal line, stay below |

These enclose a triangle. The best corner for a beam-sensitive specimen is at the lower right: the longest frame that blur allows, and the lowest dose rate that visibility allows. Put $\tau=d/2v$ into the first condition and compare with the third. The triangle exists only if

$$
\boxed{\ D_c \;>\; \frac{200}{\pi}\,\frac{vT}{C^2 d^3}\ }
$$

This one inequality decides feasibility. No detector setting changes it. Note the strong dependence on object size and contrast, and that $vT$ is simply the distance the object travels while you watch.

**Worked example.** A framework material with $D_c=20\ e^-/\text{Å}^2$; objects of 5 nm, 10% contrast, moving at 0.5 nm/s, to be watched for 2 minutes. The right-hand side is $(200/\pi)\times600\ \text{Å}/(0.01\times1.25\times10^5\ \text{Å}^3)\approx31\ e^-/\text{Å}^2$. The experiment is impossible as stated. Watch for one minute and it becomes possible, just.

**Interactive.** Open the [Dose Rate and Frame Time Lab](../widgets/dose-rate-lab.html). Its map draws exactly these three lines, and the movie next to it is simulated with real counting statistics.

---

# 3. Ways to enlarge the window

- **Raise the contrast.** Dose falls as $1/C^2$. A thinner liquid layer, an energy filter, or dark-field imaging can be worth more than a new camera.
- **Blank between frames.** If the process is slow, there is no reason to illuminate it all the time. Then $D=k\tau n_{\rm frames}$ replaces $D=kT$.
- **Average after recording, not before.** Record fast and sum later. With a counting detector nothing is lost, and you can choose the averaging time once you know what happened (Chapter 06). With a noisy detector, each extra frame adds read noise.
- **Use prior knowledge.** An object that follows a smooth path can be tracked at an SNR per frame well below 5, because the path combines many frames. The same holds for denoising by neural networks, with a warning: a network trained on simulated particles will find particles.
- **Use one short pulse.** For irreversible processes on the nanosecond scale, dynamic TEM puts all the electrons into one pulse. Resolution is then limited by how strongly electrons in the pulse repel each other.

---

# 4. Speed of scanned acquisition

In STEM a frame is built point by point, so the frame time is the number of points times the dwell time. For **4D-STEM** the dwell time cannot be shorter than one detector readout:

$$
\tau = \frac{N_x N_y}{f_{\rm det}} .
$$

| Scan | 1 000 patterns/s | 10 000 patterns/s | 100 000 patterns/s |
|---|---|---|---|
| $64\times64$ | 4.1 s | 0.41 s | 41 ms |
| $128\times128$ | 16 s | 1.6 s | 0.16 s |
| $256\times256$ | 66 s | 6.6 s | 0.66 s |

Two consequences:

- **Different parts of a frame are different times.** The top and bottom rows of a 16 s scan are 16 s apart. A transformation front that moves during the scan appears tilted or sheared. Convert each pixel to its own time before measuring a rate.
- **Choose what to give up.** Fewer scan points, a smaller detector region, or a line scan repeated quickly over a moving interface. A repeated line scan is a kymograph recorded directly, and for a moving boundary it is often the best experiment available.

In-situ 4D-STEM is worth its slower speed when the quantity of interest is orientation, phase or strain, which a bright-field movie shows only indirectly.

---

# Recitation / self-check questions

1. Derive the feasibility condition, and check that the numerical factor $200/\pi$ follows from an SNR of 5 and a blur of $d/2$.
2. A liquid cell halves your contrast. You may raise the dose rate, increase the frame time, or shorten the movie. Say what each does to the three limits.
3. In the lab, choose *Liquid cell* and find the lowest contrast at which a window remains. Compare with the formula.
4. A grain boundary moves at 20 nm/s. You want its position to 5 nm in a $128\times128$ 4D-STEM scan. What detector speed do you need? What if you use a 128-point line scan?
5. A detector with a DQE of 0.3 replaces an ideal one. How does the visibility line move?

# Further reading

- A. Rose, "The sensitivity performance of the human eye on an absolute scale", *Journal of the Optical Society of America* **38**, 196 (1948).
- R. F. Egerton, P. Li, M. Malac, "Radiation damage in the TEM and SEM", *Micron* **35**, 399 (2004).

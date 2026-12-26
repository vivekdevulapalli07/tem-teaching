---
title: "Lecture 3 — Reading Dynamic Data"
subtitle: "In-Situ Electron Microscopy"
---

# Learning objectives

By the end of this lecture you should be able to:

1. Turn a movie into a measured quantity with an error bar.
2. Derive the Avrami equation for a thin film and interpret its exponent.
3. Extract an apparent activation energy, and say what it averages over.
4. Recognise the common artefacts in kinetic analysis.

---

# 1. From movie to measurement

A movie persuades. It does not measure. The usual path to a number has four steps, and each one adds an error:

1. **Register.** Remove specimen drift by cross-correlating frames. Use a feature that is not part of the process, or you will subtract the very motion you want to see.
2. **Segment.** Decide which pixels belong to the new phase. Fix the rule before you look at the result, and repeat with a threshold 10% higher and lower to see how much it matters.
3. **Reduce.** Compute one quantity per frame: an area fraction, a radius, a position.
4. **Fit.** Compare with a model that could have failed.

## Kymographs

For a moving boundary, dislocation or reaction front, draw a line along the direction of motion and stack its intensity profile from every frame. The result is an image with distance on one axis and time on the other, a **kymograph**. The slope of a line in it is a velocity:

- a straight line means constant velocity, so the interface is reaction-controlled or driven at a constant rate;
- a parabola, $x\propto\sqrt t$, means that diffusion over a growing distance is in control;
- a staircase means pinning. The height of the steps is the obstacle spacing, and the length of the flats the waiting time.

A single average velocity hides the difference between these three.

---

# 2. Transformation kinetics: the Avrami equation

Let nuclei appear at random in a thin film at rate $I$ per area and time, and let each grow as a disc at constant speed $G$. What fraction $X(t)$ has transformed?

Counting real grains is hard because they collide. The trick of Kolmogorov, Johnson, Mehl and Avrami is to count **extended** area: let every disc grow through the others, and let nuclei appear in transformed regions too. At time $t$, a nucleus born at $t'$ has area $\pi G^2(t-t')^2$, so the extended area fraction is

$$
X_e(t) = \int_0^t I\,\pi G^2 (t-t')^2\,dt' = \frac{\pi}{3} I G^2 t^3 .
$$

A random point is untransformed if no disc covers it. For randomly placed nuclei, the number of discs covering a point is Poisson distributed with mean $X_e$, so that probability is $e^{-X_e}$:

$$
\boxed{\ X(t) = 1 - e^{-(kt)^n}\ }, \qquad n=3,\quad k^3=\tfrac{\pi}{3}IG^2 .
$$

If instead all nuclei are present at $t=0$ with density $N$, then $X_e=\pi N G^2t^2$ and $n=2$. The exponent carries the mechanism:

| Nucleation | Thin film, 2D growth | Bulk, 3D growth |
|---|---|---|
| all at the start | 2 | 3 |
| constant rate | 3 | 4 |
| growth limited by long-range diffusion | subtract $d/2$ for $d$ growth dimensions | subtract $d/2$ |

Taking logarithms twice gives the **Avrami plot**, a straight line of slope $n$:

$$
\ln\!\big[-\ln(1-X)\big] = n\ln t + n\ln k .
$$

Note that the foil itself changes the answer. A process with $n=4$ in the bulk becomes $n=3$ once the grains are larger than the foil thickness.

**Interactive.** Open the [Transformation Kinetics Lab](../widgets/transformation-kinetics-lab.html). It simulates the nuclei one by one, so you can test the equation against a specimen for which you know the truth.

---

# 3. What bends an Avrami plot

- **Wrong time zero.** The logarithm magnifies early times. If the true start was earlier than you think, $n$ comes out too small; if it was later, too large. An incubation time or a slow heating ramp does the same.
- **Too few grains.** With ten grains in the field of view, $n$ scatters by several tenths from one area to the next. Report the spread over areas. The standard error of a fit to one movie says nothing about it.
- **The ends of the curve.** Near $X=0$ and $X=1$ a small segmentation error becomes a large error in the double logarithm. Fit between a few per cent and about 95%.
- **Nuclei that are not random.** Nucleation along grain boundaries or in the illuminated area breaks the Poisson assumption.
- **Projection.** A grain that has not grown through the foil already covers its full projected area.

An exponent alone rarely proves a mechanism. Count the nuclei as well. The movie shows directly whether new ones keep appearing, which is precisely what an ex-situ experiment cannot do.

---

# 4. Activation energies

Repeat the experiment at several temperatures and plot $\ln k$ against $1/T$. The slope is $-Q/k_B$. For constant nucleation in a film,

$$
Q_{\rm app} = \frac{Q_N + 2Q_G}{3},
$$

a weighted average of nucleation and growth. In situ you can do better, because $G$ can be measured from single grains and $I$ by counting. Plot each separately and you obtain $Q_G$ and $Q_N$ themselves.

Four temperatures over a range of 40 K, with a few tens of grains in each run, leave an uncertainty of 5 to 10% in $Q$ even with perfect segmentation, because nucleation is random. A constant temperature offset $\delta T$ changes $Q$ only by about $2\,\delta T/T$, or 3% for 10 K at 400 °C. An error in the temperature *steps* enters in full: if a 40 K range is really 36 K, $Q$ is wrong by 10%. Before you trust a value, compare it with one for bulk material.

---

# 5. Dislocations

A diffraction-contrast movie gives position against time for single dislocations. Useful quantities are:

- **Free-flight velocity** between obstacles, and **waiting time** at them. The stress and temperature dependence of the waiting time measures the obstacle.
- **Local stress** from the curvature of a pinned segment (Lecture 1).
- **Strain rate** from the Orowan relation $\dot\varepsilon=\rho_m b\bar v$, which links the movie to a bulk deformation test through the mobile density $\rho_m$.

Remember invisibility: a dislocation with $\mathbf g\cdot\mathbf b=0$ can move through your field of view unseen, or with only weak residual contrast if it has edge character and $\mathbf g\cdot(\mathbf b\times\mathbf u)\neq0$. Record the diffraction condition of every movie, and repeat with a second $\mathbf g$ (Chapter 02).

---

# Recitation / self-check questions

1. Derive $X(t)$ for spherical grains in a bulk specimen with constant nucleation rate, and confirm $n=4$.
2. In the kinetics lab, set the start-time error to +10% and −10%. Explain the sign of the change in $n$.
3. Use the lab to measure how the scatter in $n$ depends on the field of view. Does it follow the inverse square root of the number of grains?
4. Record runs at five temperatures without beam effects and again with extra nucleation under the beam. Does the apparent activation energy change? Should it, if the extra nucleation is a constant multiple?
5. A kymograph shows a boundary moving in jumps of 40 nm with pauses of about 3 s. What do you conclude, and which frame time would have hidden it?

# Further reading

- M. Avrami, "Kinetics of phase change. I General theory", *Journal of Chemical Physics* **7**, 1103 (1939).
- M. J. Williamson et al., "Dynamic microscopy of nanoscale cluster growth at the solid–liquid interface", *Nature Materials* **2**, 532 (2003). A model of comparing movies quantitatively with theory.

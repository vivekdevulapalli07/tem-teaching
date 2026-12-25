# 03 — Aberration correction

Why electron lenses cannot be made perfect, how a corrector gets around it, and how to align and use one. Assumes Chapter 01 and Lecture 2 of Chapter 02.

| # | Lecture | Notes | Widget |
|---|---------|-------|--------|
| 1 | Why round lenses aberrate | [md](lecture-notes/lecture-01-why-round-lenses-aberrate.md) · [pdf](lecture-notes/lecture-01-why-round-lenses-aberrate.pdf) | [Aberration Explorer](widgets/aberration-explorer.html) |
| 2 | How correctors work | [md](lecture-notes/lecture-02-how-correctors-work.md) · [pdf](lecture-notes/lecture-02-how-correctors-work.pdf) | [Hexapole Corrector Lab](widgets/hexapole-corrector-lab.html) |
| 3 | Aligning and using a corrected microscope | [md](lecture-notes/lecture-03-aligning-and-using-a-corrected-microscope.md) · [pdf](lecture-notes/lecture-03-aligning-and-using-a-corrected-microscope.pdf) | [Zemlin Tableau Lab](widgets/zemlin-tableau-lab.html) |

## Widgets

All widgets are self-contained HTML. Open them directly in a browser, with no server or install needed. Each page ends with a short list of guided exercises.

- [Aberration Explorer](widgets/aberration-explorer.html): the aberration function χ(ω) and the probe it forms: defocus, two- and three-fold astigmatism, axial coma, C₃/C₅ and chromatic focal spread. Includes the π/4 criterion, Strehl ratio, the HRTEM transfer function and a simulated ADF image of Si ⟨110⟩ dumbbells
- [Hexapole Corrector Lab](widgets/hexapole-corrector-lab.html): trace rays through two hexapoles and a transfer doublet, and watch the three-fold distortion cancel while a negative C₃ remains
- [Zemlin Tableau Lab](widgets/zemlin-tableau-lab.html): diagnose a misaligned corrector from tilted-beam diffractograms, fix it by hand, then compare with the automatic fit

### About the Aberration Explorer

Adapted from the [aberration visualisation tool](https://vivekdevulapalli07.github.io/website/tools/aberration-visualisation) on the course author's website, which now runs this same widget. Compared with the original version:

- **The probe is the real point spread function.** It is computed as |F⁻¹[A(ω) e^(−iχ)]|² rather than with a phenomenological intensity formula.
- **The coefficients are in physical units.** Voltage, aperture and the aberrations are set in kV, mrad and nm/µm/mm, and the electron wavelength is relativistic.
- **New terms are included.** Defocus, C₅ and C<sub>c</sub> are added, along with C₁/C₃ balancing.
- **The coma description is corrected.** In the aberration function, coma is axial coma (C₂₁ = 3B₂), caused by beam tilt.
- **Missing example images are replaced.** A simulated Si ⟨110⟩ ADF image takes their place.

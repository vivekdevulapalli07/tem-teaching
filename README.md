# TEM Teaching

An open, interactive course on transmission electron microscopy — built from the ground up as worked notebooks, derivation-based lecture notes, and interactive widgets rather than slides. See [ROADMAP.md](ROADMAP.md) for the full chapter plan.

## How to use this repo

Each chapter is a numbered top-level folder, meant to be worked through in order. Inside a chapter you'll typically find:

- **Notebooks** (`.ipynb`) — run these yourself; most contain a slider or interactive plot you need to touch to get the result, not a pre-rendered figure.
- **Lecture notes** (`.md` + `.pdf`) — the same source rendered two ways: `.md` for reading on GitHub, `.pdf` for printing/offline use.
- **Widgets** (`.html`) — standalone interactive pages, no install required. Open the file directly in a browser.

## Chapters

| # | Chapter | Status | Contents |
|---|---------|--------|----------|
| 01 | [Describing the instrument](01-describing-the-instrument/) | Available | 6 lectures: the electron wave → source, lenses and column → image and diffraction → scattering → operating modes, with 4 interactive widgets and 2 notebooks |
| 02 | [Diffraction physics](02-diffraction-physics/) | Available | 6-lecture module: wave equation → Howie-Whelan/multislice, with 6 interactive widgets |
| 03 | [Aberration correction](03-aberration-correction/) | Available | 3 lectures: Scherzer's theorem → hexapole and quadrupole–octupole correctors → alignment, with 3 interactive widgets |
| 04 | [In-situ electron microscopy](04-in-situ-electron-microscopy/) | Available | 3 lectures: holders and controls → dose and time resolution → kinetics from movies, with 2 interactive widgets |
| 05 | [4D-STEM and orientation mapping](05-4d-stem/) | Available | 3 lectures: virtual detectors → orientation and strain → centre of mass and ptychography, with 3 interactive widgets |
| 06 | [Direct electron detectors](06-direct-electron-detectors/) | Available | 2 lectures: DQE → electron counting and dose fractionation, with 2 interactive widgets |

## Running the notebooks

```bash
pip install numpy scipy matplotlib ipywidgets jupyter
jupyter notebook
```

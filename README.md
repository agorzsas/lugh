# Lugh — Linear Unmixing GUI for Hyperspectral data

Lugh is a free desktop program for vibrational spectroscopic data — Raman,
infrared and O-PTIR: single spectra, series, 2D maps and 3D stacks. At its
core is multivariate curve resolution (MCR-ALS), with cleaning (cosmic rays,
noise), pre-processing, exploring and clustering, peak fitting, reference
matching, and multivariate models (PCA, PLS-DA, OPLS-DA, PLS regression,
SIMCA, ASCA, band tests). Several techniques measured on the same sample can
be analysed side by side and together.

It reads instrument files directly — Renishaw WiRE `.wdf`, Bruker OPUS and
PTIR Studio `.ptir` — as well as exported text, Excel, `.mat` and `.spc`
files. It runs on Windows, macOS and Linux.

## Download

**[Download the latest version](https://github.com/agorzsas/lugh/releases/latest)**
and choose the file for your computer:

| Computer | File |
|---|---|
| Windows 10/11 | `Lugh-<version>-Windows-Setup.exe` |
| Mac with Apple Silicon (M1 and later) | `Lugh-<version>-macOS-arm64.dmg` |
| Mac with an Intel processor | `Lugh-<version>-macOS-x86_64.dmg` |
| Linux (Ubuntu 22.04, Debian 12, Fedora 35, RHEL 9 and newer) | `Lugh-<version>-Linux-x86_64.AppImage` |

No Python or anything else is needed. Read `INSTALL.txt` (next to the
installers) first: the installers are not signed with a paid certificate,
so Windows and macOS warn the first time, and it says how to proceed.

The user manual is built in (Help › User manual, F1) and is also attached
to each release as a PDF. Example datasets with answer sheets come with the
program, for learning and teaching.

## Reference library

From version 3.7, Lugh can search the Lugh reference library: about 34,000
measured Raman, FTIR and NIR spectra of minerals, polymers, soils, pigments
and plant cell-wall materials, for non-commercial use (CC BY-NC 4.0). It is
a separate, optional download from Zenodo:
[doi:10.5281/zenodo.24925479](https://doi.org/10.5281/zenodo.24925479).
See section 9.5 of the manual.

## How to cite

If you use Lugh in published work, please cite it as:

> Gorzsás, A. Lugh: Linear Unmixing GUI for Hyperspectral data (version
> X.Y.Z). Zenodo. https://doi.org/10.5281/zenodo.24929781

This DOI covers all versions and always leads to the newest; each version
also has its own DOI, listed on the Zenodo page. GitHub's "Cite this
repository" button gives the same in APA and BibTeX.

## Your data stay on your computer

Lugh runs entirely on your own computer. It never sends your data, or
anything else, anywhere, and needs no internet connection once installed.

## Lugh is free

Lugh is free software under the GNU General Public License, version 3
(GPL-3.0-only); see `LICENSE`. The source code of each version is attached
to its release.

If Lugh has helped your work and you would like to give something back,
please make a gift to [Barncancerfonden](https://www.barncancerfonden.se),
the Swedish Childhood Cancer Fund, instead.

## Questions and problems

Help › Check this installation runs a self-test and shows a report. For
anything else, write to the author; the address is in Help › About and in
the manual.

## Author

András Gorzsás, Department of Chemistry, Umeå University, Sweden.

*Lugh* is the Irish god of light and of every skill — Samildánach, "skilled
in many arts".

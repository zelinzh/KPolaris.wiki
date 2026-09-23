# KPolaris User Manual

KPolaris produces polarized black-hole images from analytic plasma models and
GRMHD simulations. This manual covers setup, physical inputs, numerical controls,
diagnostics and interpretation of the saved results.

Run commands from the source directory unless stated otherwise. This English
manual is shipped with the code. A separate [Chinese guide](https://github.com/zelinzh/KPolaris/wiki/ZH-Home) is
available; parameter names and file formats are the same in both languages.

## Choose a workflow

| What you want to do | Start here | Then read |
| --- | --- | --- |
| Install and see a black-hole image | [Installation](https://github.com/zelinzh/KPolaris/wiki/Installation) | [M87* example and Stokes plots](https://github.com/zelinzh/KPolaris/wiki/First-image) |
| Use your own GRMHD snapshot | [Reader, units and run commands](https://github.com/zelinzh/KPolaris/wiki/Image-workflows) | [Parameter meanings](https://github.com/zelinzh/KPolaris/wiki/Parameter-reference), [plotting](https://github.com/zelinzh/KPolaris/wiki/Plotting) |
| Process an evolving simulation | [Slow light and observer-time batches](https://github.com/zelinzh/KPolaris/wiki/Slow-light) | [Integration and memory controls](https://github.com/zelinzh/KPolaris/wiki/Parameter-reference#slow-light-batching-and-ddc) |
| Study image formation and polarization | [Physical diagnostics](https://github.com/zelinzh/KPolaris/wiki/Physical-diagnostics) | [Polarization conventions](https://github.com/zelinzh/KPolaris/wiki/Polarization-conventions), [HDF5 fields](https://github.com/zelinzh/KPolaris/wiki/HDF5-format) |
| Automate runs or build on the code | [Command-line helper](https://github.com/zelinzh/KPolaris/wiki/Command-line-helper) | [Code organization](https://github.com/zelinzh/KPolaris/wiki/Code-organization) |

Start with the reader and features you need. The first CUDA compilation can
take tens of minutes; the resulting executable is reused for subsequent images.
The [selective-build guide](https://github.com/zelinzh/KPolaris/wiki/Installation#selective-builds-and-existing-dependencies)
explains how to limit compilation work.

## Getting started

- [Installation and first image](https://github.com/zelinzh/KPolaris/wiki/Installation)
- [Command-line helper: `scripts/kpolaris.py`](https://github.com/zelinzh/KPolaris/wiki/Command-line-helper)
- [GRMHD inputs, units and image workflows](https://github.com/zelinzh/KPolaris/wiki/Image-workflows)
- [M87* example: physical scales and interpretation](https://github.com/zelinzh/KPolaris/wiki/First-image)
- [Plotting and inspecting results](https://github.com/zelinzh/KPolaris/wiki/Plotting)

## Scientific use

- [Camera, Stokes and EVPA conventions](https://github.com/zelinzh/KPolaris/wiki/Polarization-conventions)
- [Electron distributions and supported coefficients](https://github.com/zelinzh/KPolaris/wiki/Electron-distributions)
- [Physical diagnostics and emission selection](https://github.com/zelinzh/KPolaris/wiki/Physical-diagnostics)
- [Slow light, batches and optional DDC input](https://github.com/zelinzh/KPolaris/wiki/Slow-light)
- [HDF5 output and trajectory schema](https://github.com/zelinzh/KPolaris/wiki/HDF5-format)

## Reference

- [Solver parameters: meanings, units, defaults and scope](https://github.com/zelinzh/KPolaris/wiki/Parameter-reference)
- [Code organization](https://github.com/zelinzh/KPolaris/wiki/Code-organization)
- [Versioned documentation and GitHub Wiki](https://github.com/zelinzh/KPolaris/wiki/Documentation)

Simulation data and optional external decoders are supplied separately. Use
the parameter templates shipped with your code version, set the physical units
for your simulation, and check convergence of the observables you intend to use.

## Citation

If you use KPolaris in your research, please cite the paper by Zhang and Chen (2026),
[arXiv:2609.26298](https://arxiv.org/abs/2609.26298), and the software version used.
For version 0.1.0, use
DOI [10.5281/zenodo.22879728](https://doi.org/10.5281/zenodo.22879728).
Author and software metadata are provided in [CITATION.cff](https://github.com/zelinzh/KPolaris/blob/main/CITATION.cff).
The [all-versions DOI](https://doi.org/10.5281/zenodo.22879727) identifies the software
across releases. BibTeX entries for the paper and software are in the
[repository citation section](https://github.com/zelinzh/KPolaris/blob/main/README.md#citation).

# HardeningLab

![Version](https://img.shields.io/badge/version-0.2-005b87)
[![License](https://img.shields.io/badge/license-MIT-397654)](LICENSE)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-005b87)](https://dajacruz.github.io/HardeningLab/)

**An interactive educational tool for exploring hardening models in metal plasticity.**

HardeningLab enables the visualization of yield surface evolution,
isotropic and kinematic hardening, load reversal and cyclic
stress–strain responses.

The application runs entirely in the browser, without installation,
external dependencies or server-side computation.


### [Launch HardeningLab](https://dajacruz.github.io/HardeningLab/)

Explore yield criteria and anisotropic material behaviour with
[YieldLab](https://dajacruz.github.io/YieldLab/).

## Available hardening models

### Isotropic hardening

| Model | Parameters |
|---|---|
| Perfectly plastic | σ₀ |
| Linear | σ₀, H |
| Swift | K, ε₀, n |
| Ludwik | σ₀, K, n |
| Voce | σ₀, Q, b |
| Voce + Linear | σ₀, Q, b, H |
| Voce + Swift | σ₀, Q, b, K, ε₀, n, α |

### Kinematic hardening

| Model | Parameters |
|---|---|
| Prager | σ₀, C |
| Armstrong–Frederick | σ₀, C, γ |

## Features

- Interactive two-dimensional yield locus.
- Three-dimensional yield surface evolution.
- Isotropic expansion and kinematic translation.
- Backstress evolution.
- Elastic loading and unloading.
- Reverse yielding and the Bauschinger effect.
- Stress–strain hysteresis.
- Interactive material parameters.
- Random material parameter generation.
- Animated loading paths.
- Cross-model comparison.
- CSV data export.
- PNG graphical export.

## Loading paths

The application supports strain-controlled uniaxial loading.

- Uniaxial tension.
- Uniaxial compression.
- Tension–compression.
- Compression–tension.
- Fully reversed cycle.

## Graphical representations

| Representation | Description |
|---|---|
| Yield locus | Evolution of the yield locus under plane stress. |
| 3D yield surface | Interactive visualization in normalized or physical stress space. |
| Hardening evolution | Evolution of the yield stress or backstress. |
| Stress–strain response | Uniaxial elastic-plastic response and loading reversal. |

### Graphical conventions

| Colour | Description |
|---|---|
| Blue | Active material |
| Orange | Reference material |
| Grey | Initial yield surface |
| Green | Yield surface centre |
| Red | Current stress state |

## Interactive controls

| Control | Function |
|---|---|
| Play / Pause | Animate or pause the loading history. |
| Reset path | Return to the initial loading state. |
| Randomize | Generate a new set of material parameters. |
| Compare | Store the current material as a reference. |
| Clear | Remove the reference material. |
| Reset material | Restore the default material parameters. |
| Click and drag | Rotate the three-dimensional surface. |
| Double-click | Restore the default viewing orientation. |

## Numerical formulation

HardeningLab uses the von Mises yield criterion and a small-strain
uniaxial constitutive formulation.

The application distinguishes between signed plastic strain and
accumulated equivalent plastic strain.

The Armstrong–Frederick backstress evolution is integrated using
the exponential solution over monotonic plastic increments.

Internal numerical consistency tests include

- Prager forward loading.
- Reverse yielding.
- Elastic unloading.
- Armstrong–Frederick backstress evolution.
- Recovery of Prager hardening when γ = 0.
- Constitutive consistency.
- Von Mises yield surface geometry.

Independent cross-validation against the UMMDp Fortran
implementation remains pending.

## Scope and limitations

The current version supports uniaxial strain-controlled loading
with plane-stress yield surface visualization.

Combined hardening and general multiaxial loading histories
are not currently implemented.

The application is intended for educational purposes and
constitutive model exploration.

## Getting started

### Offline

Download [index.html](index.html) and open it directly in a modern
web browser.

Alternatively, clone the repository.

    git clone https://github.com/DaJaCruz/HardeningLab.git
    cd HardeningLab

Open index.html in your preferred browser.

## Educational applications

HardeningLab can be used to investigate

- Differences between isotropic and kinematic hardening.
- Yield surface expansion and translation.
- Influence of constitutive parameters.
- Backstress saturation.
- Elastic unloading and reverse yielding.
- The Bauschinger effect.
- Cyclic plasticity and hysteresis.

## Version history

| Version | Main developments |
|---|---|
| v0.2 | Prager and Armstrong–Frederick hardening, loading reversal, backstress evolution and cyclic response. |
| v0.1 | Seven isotropic hardening laws, animated yield surfaces and interactive material comparison. |

## Related projects

- [YieldLab](https://github.com/DaJaCruz/YieldLab)
- [Unified Material Model Driver for Plasticity (UMMDp)](https://github.com/migueljgoliveira/unified-material-model-driver-for-plasticity)

## Author

**Daniel J. Cruz**  
University of Aveiro, Portugal  
[djcruz@ua.pt](mailto:djcruz@ua.pt)

## License

This project is distributed under the [MIT License](LICENSE).

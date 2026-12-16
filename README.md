# Incident X-ray Energy Spectra Reconstruction from Absorption Spectrometer Measurements

A central resource for research on the reconstruction of incident X-ray energy spectra from absorption spectrometer measurements, with a particular focus on diagnostics for high-repetition-rate laser-plasma experiments.

Our work encompasses spectrometer response modelling, measurement simulation, spectral reconstruction algorithms and the development of reusable scientific software.

## Publications

### Machine Learning-based High-order Spectral Reconstruction

[![Paper](https://img.shields.io/badge/Paper-Machine%20Learning:%20Science%20and%20Technology-blue)](https://doi.org/10.1088/2632-2153/ae9f15)
[![GitHub](https://img.shields.io/badge/GitHub-Latest-181717?logo=github)](https://github.com/brainthra/las-highorder-deconvolution)
[![Data](https://img.shields.io/badge/Data-STFC%20eData-orange)](https://doi.org/10.5286/edata/984)

**High-order spectral deconvolution of complex x-ray distributions using machine learning** (2026)

A machine learning-based framework for reconstructing  X-ray energy spectra from absorption spectrometer measurements without requiring explicit assumptions about the incident spectral form during inference. 
The framework incorporates realistic detector non-idealities and supports rapid spectral reconstruction (>10Hz).
Demonstrated on simple and complex multi-component spectra.

### Multi-Parameter Deconvolution

[![Paper](https://img.shields.io/badge/Paper-Review%20of%20Scientific%20Instruments-blue)](https://doi.org/10.1063/5.0057486)
[![Data](https://img.shields.io/badge/Data-STFC%20eData-orange)](https://doi.org/10.5286/edata/748)

**Deconvolution of multi-Boltzmann x-ray distribution from linear absorption spectrometer via analytical parameter reduction** (2021)

An optimisation-based spectral reconstruction method that analytically reduces the number of free parameters, enabling efficient reconstruction of multi-component X-ray energy spectra. The method is demonstrated using multi-Boltzmann distributions and is adaptable to other spectral forms.

## Libraries

### `MACR`

[![GitHub](https://img.shields.io/badge/GitHub-MACR-181717?logo=github)](https://github.com/cda24/MACR)

**Material Attenuation Calculator for Radiation**

A Python library for calculating material interaction cross-sections, radiation transmission and absorption through materials and multilayer configurations. It provides the underlying material interaction data required for modelling absorption spectrometer responses.

### `xrasim`

![Status](https://img.shields.io/badge/Status-Preparing%20Release-orange)
[![GitHub](https://img.shields.io/badge/GitHub-Research%20Implementation-181717?logo=github)](https://github.com/brainthra/las-highorder-deconvolution/tree/main/lasim)

A Python library for modelling X-ray absorption spectrometers, generating spectrometer responses and simulating detector measurements from incident X-ray energy spectra.

*Standalone release in preparation. The current research implementation is available as `lasim`.*

### `xraspectron`

![Status](https://img.shields.io/badge/Status-Preparing%20Release-orange)
[![GitHub](https://img.shields.io/badge/GitHub-Research%20Implementation-181717?logo=github)](https://github.com/brainthra/las-highorder-deconvolution/tree/main/laspectron)

A Python library for reconstructing incident X-ray energy spectra from absorption spectrometer measurements using the machine learning-based approach presented in *Brainthra et al. (2026)*.

*Standalone release in preparation. The current research implementation is available as `laspectron`.*

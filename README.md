# Permafrost-GPR-Connectivity
Research codes and reproducibility materials for evaluating electromagnetic observability, algorithmic recoverability, hydraulic significance and thermal sensitivity of subsurface connectivity in permafrost using ground-penetrating radar.
# Permafrost GPR Connectivity

## Overview

This repository contains the research codes, numerical modelling frameworks, processing workflows, statistical analyses and figure-generation scripts developed to investigate the capabilities and limitations of ground-penetrating radar (GPR) for characterising subsurface connectivity in permafrost environments.

The study integrates dual-frequency field GPR observations from the Yellow River source region of the Qinghai-Tibet Plateau with controlled electromagnetic simulations, connectivity recovery experiments, hydraulic modelling and conductive thermal simulations.

The central objective is to distinguish electromagnetic sensitivity, algorithmic recoverability and hydraulic significance, rather than assuming that radar-derived structural continuity directly represents hydraulically connected thaw pathways.

## Research components

- Dual-frequency GPR data processing and quality assessment.
- Electromagnetic velocity estimation and resolution analysis.
- Finite-difference time-domain (FDTD) electromagnetic simulations.
- Synthetic geometry generation and connectivity analysis.
- Waveform distinguishability and noise sensitivity experiments.
- Conventional and machine learning-based connectivity recovery.
- Geometry-independent classification and permutation testing.
- Spatially blocked field validation.
- Hydraulic conductivity modelling and boundary-condition sensitivity.
- Conductive thermal modelling and mesh-refinement experiments.
- Statistical uncertainty quantification and numerical verification.

## Repository structure

| Directory or file | Description |
|---|---|
| `original_project/` | Original scientific workflows, source codes, configurations, tests and numerical results |
| `analysis/` | Additional experiments, corrected analyses and independent numerical verification |
| `publication/` | Main and supplementary figure-generation scripts and table-generation workflows |
| `docs/` | Reproducibility instructions, validation reports and methodological documentation |
| `rebuild_publication.py` | Automated reconstruction of manuscript figures and tables |
| `requirements-publication.txt` | Dependencies for publication graphics and statistical analyses |
| `requirements-scientific.txt` | Dependencies for scientific computations |
| `verify_archive.py` | Source-code syntax and repository integrity verification |
| `MANIFEST.sha256` | File integrity checksums |
| `CITATION.cff` | Software citation metadata |

## Installation

Python 3.12 is recommended. The required dependencies can be installed using:

```bash
pip install -r requirements-scientific.txt
```

For figure generation and archived-data statistical analyses only:

```bash
pip install -r requirements-publication.txt
```

## Reproducing figures and tables

The revised manuscript figures and supplementary tables can be generated using:

```bash
python rebuild_publication.py --output build
```

Instructions for reproducing individual experiments and identifying their corresponding manuscript figures and tables are provided in the `docs/` directory.

## Scientific verification

The repository includes geometry-duplication audits, independent classification tests, permutation controls, hydraulic mesh-refinement checks and thermal statistical verification. Numerical results and diagnostic outputs are retained to facilitate independent assessment of the reported findings.

## Data availability and reproducibility limitations

The repository includes the available scientific source codes, model configurations, derived numerical results, statistical analyses and publication-generation scripts. Large raw GPR datasets, processed radar arrays, full electromagnetic wavefield caches and certain original benchmark outputs are not bundled.

The documented validation distinguishes reproduced numerical analyses from archived simulation outputs and full simulations that have not been independently rerun. Further details are provided in `docs/MISSING_INPUTS.md` and `docs/VALIDATION_REPORT.md`.

## Citation

If you use the codes, methodologies or numerical results provided in this repository, please cite the associated research article and the corresponding archived software release.

Citation metadata are provided in `CITATION.cff`. A permanent Zenodo DOI will be added following the official software release.

## Licence

The software licence will be specified following final author approval. Third-party materials remain subject to their respective licences and redistribution conditions.

## Correspondence

**Dr Ibrar Iqbal**  
College of Earth Sciences  
Guilin University of Technology, China

## Acknowledgements

This repository is maintained to promote scientific transparency, reproducibility and further research into geophysical characterisation of permafrost systems.

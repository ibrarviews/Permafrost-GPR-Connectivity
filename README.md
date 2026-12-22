# Permafrost GPR Connectivity

## Overview

This repository contains Python scripts used to generate the publication figures for a study investigating the electromagnetic observability, algorithmic recoverability and hydraulic significance of subsurface connectivity in permafrost environments.

The study integrates dual-frequency ground-penetrating radar (GPR) observations from the Yellow River source region of the Qinghai-Tibet Plateau with controlled electromagnetic simulations, connectivity recovery experiments, hydraulic modelling and conductive thermal simulations.

## Repository contents

The repository contains 18 Python scripts supporting the generation of 12 main figures and 14 supplementary figures covering:

- Study area, acquisition geometry and field GPR observations.
- Signal quality assessment and preprocessing.
- Electromagnetic velocity estimation and spatial resolution.
- Numerical model validation and grid convergence.
- Synthetic geometries and waveform distinguishability.
- Connectivity recovery and machine learning classification.
- Geometry-independent validation and permutation testing.
- Spatially blocked field analysis.
- Hydraulic conductivity and boundary-condition sensitivity.
- Thermal sensitivity and mesh-refinement experiments.

The scripts are organised according to the figure numbering of the accompanying manuscript.

## Software requirements

The figure-generation scripts primarily use Python and the following scientific libraries:

- NumPy
- SciPy
- Pandas
- Matplotlib
- Pillow

## Data and reproducibility

This repository is a publication figure-code archive. It contains the scripts used to construct and visualise the scientific results. Large raw GPR datasets, intermediate numerical outputs, simulation archives and external source files are not included.

Researchers interested in additional data, numerical modelling codes, input configurations, processing workflows or further methodological details are encouraged to contact the corresponding author. Additional materials may be provided upon reasonable request, subject to applicable data-sharing permissions.

## Citation

If you use these scripts or the associated methodologies in your research, please cite the accompanying research article and the corresponding Zenodo software release.

The permanent DOI will be provided following the official archival release.

## Contact

**Dr Ibrar Iqbal**  
Associate Professor  
College of Earth Sciences  
Guilin University of Technology, China

For any questions regarding the codes, datasets, experimental design, numerical implementations, reproducibility or potential research collaborations, please feel free to contact the author directly or open an issue through this GitHub repository.

## Research transparency

This repository has been established to promote scientific transparency, facilitate methodological evaluation and support further research into the geophysical characterisation of permafrost systems.

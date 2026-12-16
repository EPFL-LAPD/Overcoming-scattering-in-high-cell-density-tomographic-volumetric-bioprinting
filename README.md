# Overcoming Scattering in High-Cell-Density Tomographic Volumetric Bioprinting Using Computational Light Optimization

**Qianyi Zhang, Felix Wechsler, Viola Sgarminato, Christophe Moser, and Riccardo Rizzo**

Laboratory of Applied Photonics Devices (LAPD), EPFL, Switzerland

[![Paper](https://img.shields.io/badge/Paper-Advanced%20Science-blue)](https://doi.org/10.1002/advs.79326)
[![arXiv](https://img.shields.io/badge/arXiv-2608.05347-b31b1b.svg)](https://arxiv.org/abs/2608.05347)
[![Dr.TVAM](https://img.shields.io/badge/Software-Dr.TVAM-green)](https://github.com/rgl-epfl/drtvam)

![Overview of scattering-corrected tomographic volumetric bioprinting](image.png)

## About this repository

This repository contains the supplementary files associated with our publication:

**Overcoming Scattering in High-Cell-Density Tomographic Volumetric Bioprinting Using Computational Light Optimization**, Advanced Science (2026).

https://doi.org/10.1002/advs.79326

In this work, we employ physically based inverse rendering to compensate for light scattering in high-cell-density bioresins. By incorporating experimentally measured optical properties into the optimization of tomographic projection patterns, we improve printing fidelity in highly scattering media.

We demonstrate the fabrication of perfusable vascular channels at a density of 2 × 10⁷ live cells/mL. By combining computational scattering correction with refractive index matching, we further extend the printable cell density to 4.1 × 10⁷ cells/mL.

## Repository contents

The files provided in this repository support the reproduction of the computational pattern optimization presented in the paper.

- **Configuration files (`config.json`):** Parameters for the optimization of tomographic projection patterns, including the optical properties, printing geometry, and optimization settings.
- **Geometry files (`.ply`):** Three-dimensional meshes describing the target objects and printing geometry.
- **Projection patterns:** Tomographic projection patterns generated using the computational optimization framework.

## Pattern optimization using Dr.TVAM

We used [Dr.TVAM](https://github.com/rgl-epfl/drtvam), an open-source inverse rendering framework for tomographic volumetric additive manufacturing, to optimize the projection patterns.

Dr.TVAM is based on the [Mitsuba renderer](https://www.mitsuba-renderer.org/) and uses physically based differentiable rendering to account for light propagation, absorption, refraction, and scattering during pattern optimization.

The experimentally measured scattering coefficients and anisotropy factors of the cell-laden bioresins were incorporated into the forward light transport model.

### Installation

Dr.TVAM can be installed using:

```bash
pip install drtvam
```

### Running the optimization

To reproduce the pattern optimization, run Dr.TVAM with the configuration file corresponding to the desired experiment:

```bash
drtvam path/to/config.json
```

The optimization of projection patterns in highly scattering media is computationally demanding. A CUDA-compatible GPU is recommended.

For further information about installation, configuration parameters, and usage, please refer to the [Dr.TVAM repository](https://github.com/rgl-epfl/drtvam).

## Pattern upsampling

To reduce the computational cost of the optimization, we optimized the tomographic projection patterns at a lower spatial resolution and subsequently upsampled them to the resolution required by our experimental projection system.

**The patterns generated directly from the provided configuration files may therefore have a lower spatial resolution than the patterns used in the experiments.**

The upsampling was performed as a post-processing step after optimization. When reproducing the experiments, this step should be taken into account.

For each print, we used a set of 300 grayscale tomographic projection patterns, corresponding to an angular interval of 1.2° over a full rotation.

## Reproducibility

The provided configuration and geometry files allow users to reproduce the computational pattern optimization described in the publication.

When adapting the files to a different experimental setup, the optical properties of the resin, container geometry, projection system, and pattern resolution should be adjusted accordingly.

For further details on the experimental setup, optical characterization, bioresin preparation, and printing conditions, please refer to the published article and its Supporting Information.

## Citation

If you use the files provided in this repository or build upon this work, please cite our publication:

```bibtex
@article{zhang2026overcoming,
    title   = {Overcoming Scattering in High-Cell-Density
               Tomographic Volumetric Bioprinting Using
               Computational Light Optimization},
    author  = {Zhang, Qianyi and
               Wechsler, Felix and
               Sgarminato, Viola and
               Moser, Christophe and
               Rizzo, Riccardo},
    journal = {Advanced Science},
    year    = {2026},
    doi     = {10.1002/advs.79326},
    url     = {https://doi.org/10.1002/advs.79326}
}
```

Please also cite the original Dr.TVAM publication when using the optimization framework:

```bibtex
@article{nicolet2024inverse,
    title   = {Inverse Rendering for Tomographic
               Volumetric Additive Manufacturing},
    author  = {Nicolet, Baptiste and
               Wechsler, Felix and
               Madrid-Wolff, Jorge and
               Moser, Christophe and
               Jakob, Wenzel},
    journal = {ACM Transactions on Graphics},
    volume  = {43},
    number  = {6},
    year    = {2024},
    doi     = {10.1145/3687924}
}
```

## License

The provided configuration and geometry files are available for academic and non-commercial use. Please refer to the [LICENSE](https://github.com/rgl-epfl/drtvam/blob/main/LICENSE) file for details.

## Contact

For questions regarding the computational methods, experimental procedures, or provided files, please contact the authors or open an issue in this repository.

Laboratory of Applied Photonics Devices (LAPD)  
École Polytechnique Fédérale de Lausanne (EPFL)  
Lausanne, Switzerland

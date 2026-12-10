<!-- PROJECT LOGO -->
<br />
<p align="center">

  <h1 align="center"><a href="https://arxiv.org/abs/2608.05347">Overcoming Scattering in High-Cell-Density Tomographic Volumetric Bioprinting Using Computational Light Optimization</a></h1>

  <p align="center">
    <br />
    <strong>Qianyi Zhang</strong>
    ·
    <a href="https://www.felixwechsler.science/"><strong>Felix Wechsler</strong></a>
    ·
    <strong>Viola Sgarminato</strong>
    ·
    <a href="https://people.epfl.ch/christophe.moser"><strong>Christophe Moser</strong></a>
    ·
    <a href="https://www.linkedin.com/in/riccardo-rizzo-phd/"><strong>Riccardo Rizzo</strong></a>
  </p>

  <p align="center">
    Laboratory of Applied Photonics Devices (LAPD), EPFL, Lausanne, Switzerland
  </p>

  <p align="center">
    <a href="https://arxiv.org/abs/2608.05347">
      <img src="https://img.shields.io/badge/arXiv-2608.05347-b31b1b?style=flat-square" alt="arXiv">
    </a>
    <a href="https://arxiv.org/pdf/2608.05347">
      <img src="https://img.shields.io/badge/Paper-PDF-red?style=flat-square" alt="Paper PDF">
    </a>
    <a href="https://github.com/rgl-epfl/drtvam">
      <img src="https://img.shields.io/badge/Code-Dr.TVAM-blue?style=flat-square" alt="Dr.TVAM">
    </a>
  </p>
</p>

<!-- TODO: replace overview.jpg with your teaser/overview figure -->
<a href="">
  <img src="overview.jpg" alt="Overview" width="100%">
</a>

This repository contains the supplementary code and configuration files for the paper [*Overcoming Scattering in High-Cell-Density Tomographic Volumetric Bioprinting Using Computational Light Optimization*](https://arxiv.org/abs/2608.05347).

# Abstract

Tomographic volumetric additive manufacturing has emerged as a transformative 3D printing technology for rapidly fabricating complex geometries. It offers significant advantages for bioprinting due to its contactless and short process time (a few tens of seconds). However, the presence of high cell densities (>10<sup>7</sup> cells mL<sup>-1</sup>) in bioresins introduces substantial light scattering, which degrades printing resolution and fidelity, hindering the fabrication of biologically relevant microstructures such as vascular channels and cavities. To address this challenge, we utilize a computational patterning framework leveraging physically based inverse rendering to optimize light delivery in scattering environments. This method iteratively refines tomographic projections by simulating light-matter interactions in cell-laden hydrogels, enabling precise compensation for scattering effects. Experimental results demonstrate that our approach achieves 500 μm diameter vascular channels at 2×10<sup>7</sup> cells mL<sup>-1</sup>. Furthermore, we integrate this computational method with refractive index matching strategies, reducing scattering artifacts by minimizing optical mismatch between cells and the hydrogel matrix, enabling printing at 4.1×10<sup>7</sup> cells mL<sup>-1</sup>. The compatibility of these dual strategies enables unprecedented print fidelity in turbid bioresins. This advancement expands the scope of tomographic volumetric additive manufacturing for engineering functional tissues with intricate microarchitectures.

# Dr.TVAM

We used [Dr.TVAM](https://github.com/rgl-epfl/drtvam) (version X.X.X) to optimize the projection patterns in scattering bioresins. Dr.TVAM is a physically based inverse rendering framework for tomographic volumetric additive manufacturing. It is built on the Mitsuba renderer and supports printing in scattering media.

```bash
# install Dr.TVAM first (pin the version used in the paper)
pip install drtvam==X.X.X

# optimize patterns, e.g. for the vascular channels
drtvam vascular_channels/config.json
```

Dr.TVAM runs multi-threaded on the CPU and also uses your CUDA GPU (and RT cores, if available). For details on the configuration file format, see the [Dr.TVAM documentation](https://drtvam.readthedocs.io/en/latest/).

# Results

<!-- TODO: add figures -->
<p align="center">
  <img src="results.jpg" alt="Results placeholder" width="100%">
</p>

# Configuration files

<!-- TODO: update the folder structure to match the repository -->
| Folder | Description |
|---|---|
| `vascular_channels/` | Placeholder – vascular channels at 2×10<sup>7</sup> cells mL<sup>-1</sup> |
| `refractive_index_matching/` | Placeholder – printing at 4.1×10<sup>7</sup> cells mL<sup>-1</sup> with refractive index matching |
| `example_3/` | Placeholder – description |

Each folder contains a `config.json` and the corresponding `.ply` meshes (target, container, …).

# Citation

If you use this work, please cite:

```bibtex
@misc{zhang2026overcoming,
  title         = {Overcoming Scattering in High-Cell-Density Tomographic Volumetric Bioprinting Using Computational Light Optimization},
  author        = {Zhang, Qianyi and Wechsler, Felix and Sgarminato, Viola and Moser, Christophe and Rizzo, Riccardo},
  year          = {2026},
  eprint        = {2608.05347},
  archivePrefix = {arXiv},
  url           = {https://arxiv.org/abs/2608.05347}
}
```

Please also cite Dr.TVAM:

```bibtex
@article{nicolet2024inverse,
  author  = {Nicolet, Baptiste and Wechsler, Felix and Madrid-Wolff, Jorge and Moser, Christophe and Jakob, Wenzel},
  title   = {Inverse Rendering for Tomographic Volumetric Additive Manufacturing},
  journal = {Transactions on Graphics (Proceedings of SIGGRAPH Asia)},
  volume  = {43},
  number  = {6},
  year    = {2024},
  month   = {12},
  doi     = {10.1145/3687924}
}
```

# License

The configuration files are compatible with [Dr.TVAM](https://github.com/rgl-epfl/drtvam) and may be used for academic, non-commercial purposes only. See [LICENSE](LICENSE) for details.

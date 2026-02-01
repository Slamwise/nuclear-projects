# Nuclear Reactor Core Simulation

Monte Carlo neutron transport simulation of a TRISO-fueled hexagonal reactor core using OpenMC.

## Overview

This project models a prismatic high-temperature gas-cooled reactor (HTGR) from first principles:

1. **TRISO fuel particles** -- Spherical UO2 kernels (500 um) with four concentric coating layers (porous carbon buffer, inner pyrolytic carbon, silicon carbide, outer pyrolytic carbon), each serving a specific containment function.

2. **Fuel compacts** -- ~3,400 TRISO particles randomly dispersed in a graphite matrix within cylindrical pin cells, modeled using OpenMC's TRISO packing utilities.

3. **Hexagonal fuel assemblies** -- Pin cells arranged in a hexagonal lattice with helium coolant channels and burnable poison (B4C) rods for reactivity control.

4. **Core assembly** -- Multiple fuel assemblies stacked in a 3-ring hexagonal configuration surrounded by a graphite reflector.

The simulation runs 100 batches of 5,000 neutrons each to estimate k-effective (neutron multiplication factor) and flux distributions.

## Materials

| Material | Composition | Role |
|----------|-------------|------|
| UO2 | 19.1% enriched uranium dioxide | Fissile fuel kernel |
| Buffer | Porous carbon (1.0 g/cc) | Fission gas accommodation |
| IPyC | Pyrolytic carbon (1.9 g/cc) | Inner containment layer |
| SiC | Silicon carbide (3.2 g/cc) | Primary pressure boundary |
| OPyC | Pyrolytic carbon (1.9 g/cc) | Outer protective layer |
| Graphite | Nuclear-grade graphite (1.7 g/cc) | Moderator and matrix |
| Helium | He gas at operating conditions | Coolant |
| B4C | Boron carbide | Burnable absorber |

## Requirements

- Python 3.8+
- [OpenMC](https://docs.openmc.org/en/stable/quickinstall.html) (with nuclear data libraries)
- NumPy, Matplotlib

```bash
pip install openmc numpy matplotlib
```

OpenMC also requires cross-section data (e.g., ENDF/B-VII.1). See the [OpenMC data guide](https://docs.openmc.org/en/stable/usersguide/cross_sections.html).

## Usage

Open and run the Jupyter notebook:

```bash
jupyter notebook nuclear_core_simulation.ipynb
```

The notebook walks through geometry construction at each scale (particle, pin, assembly, core) with inline visualizations.

## Status

Work in progress -- core lattice geometry has a known indexing issue in the innermost hexagonal ring that needs resolution. TRISO particle and pin-cell stages are complete and verified.

## License

MIT

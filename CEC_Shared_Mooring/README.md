# CEC Shared Mooring System Design ("Hexagon")

This folder contains design files for the "Hexagon" shared mooring system developed for the California
Energy Commission (CEC) project *"Comprehensive Shared-Mooring Solutions to Minimize
the Cost, Risk, and Footprint of GW-Scale Floating Wind Farms."* (EPC-23-008)

The designs are [FAD-Toolset](https://github.com/NLRWindSystems/FAD-Toolset) v1.0.0
input files, written in YAML following the
[Floating Wind Array Ontology](https://github.com/IEAWindTask49/Ontology).

## Contents

| File | Description |
|------|-------------|
| [proj_hexa_cell_006.yaml](proj_hexa_cell_006.yaml) | Baseline unit cell: two platforms joined by one shared line, each with two anchored lines |
| [proj_hexa_cell_006_ilt_SOL.yaml](proj_hexa_cell_006_ilt_SOL.yaml) | Unit cell with an in-line tensioner (ILT) on the shared line, start-of-life (SOL) condition |
| [proj_hexa_cell_006_ilt_EOL.yaml](proj_hexa_cell_006_ilt_EOL.yaml) | Unit cell with an in-line tensioner (ILT) on the shared line, end-of-life (EOL) condition |
| [proj_hexa_array_006.yaml](proj_hexa_array_006.yaml) | Full 1 GW array: 67 platforms built from tiled baseline unit cells with shared anchors |
| [MoorProps_CEC.yaml](MoorProps_CEC.yaml) | Mooring line property coefficients ([MoorPy](https://github.com/NatLabRockies/MoorPy) format) |
| [humboldt_bathymetry_1000x1000_ne.txt](humboldt_bathymetry_1000x1000_ne.txt) | Site bathymetry, 1000 × 1000 grid ([MoorPy](https://github.com/NatLabRockies/MoorPy) bathymetry format) |
| [humboldt_soil_ne_1000x1000.txt](humboldt_soil_ne_1000x1000.txt) | Site seabed habitat / soil-type grid with soil property table (similar format) |

## Design Summary

- **Turbine:** IEA 15 MW reference wind turbine [1]
- **Platform:** UMaine VolturnUS-S semisubmersible [2]
- **Mooring lines:** chain and polyester rope
- **Anchors:** suction piles
- **Site:** Humboldt Wind Energy Area, lease OCS-P 0561, offshore northern California

<table>
  <tr>
    <th>Unit cell</th>
    <th>1 GW array</th>
  </tr>
  <tr>
    <td align="center"><img src="figures/unit_cell.png" alt="Hexagon unit cell: two platforms joined by a shared line, each with two anchored lines" width="500"></td>
    <td align="center"><img src="figures/array.png" alt="1 GW Hexagon shared mooring array layout within the lease boundary" width="300"></td>
  </tr>
</table>

## Start-of-Life vs. End-of-Life Conditions

| | SOL | EOL |
|---|---|---|
| Polyester stiffness | Upper bound | Lower bound |
| Corrosion | No | Yes |
| Creep | No | Yes |
| Marine growth | Yes | Yes |
| In-line tensioner | Yes | Yes |
| Retensioned chain segment length (originally 201.8 m) | 119.6 m | 41.7 m |

These conditions, and other mooring line property coefficients, are contained in [MoorProps_CEC.yaml](MoorProps_CEC.yaml).

## Usage

Install FAD-Toolset:

```bash
pip install fad-toolset==1.0.0
```

Load and plot a design:

```python
import matplotlib.pyplot as plt
from fad import Project

project = Project(file='proj_hexa_array_006.yaml', raft=0)
project.plot2d()
plt.show()
```

### Site Data

The design files use simplified seabed conditions (uniform 800 m depth and soft clay).
The Humboldt site bathymetry [3] and seabed habitat data [4] are provided as separate
files and can be loaded into any project:

```python
# plot bathymetry
project.loadBathymetry('humboldt_bathymetry_1000x1000_ne.txt')
project.plot2d(zoom_boundary=True, plot_bathymetry=True, plot_soil=False,
               depth_vmin=500, depth_vmax=1300)

# plot seabed habitats / soil types
project.loadSoil(filename='humboldt_soil_ne_1000x1000.txt')
project.plot2d(zoom_boundary=True, plot_bathymetry=False, plot_soil=True)
plt.show()
```

## Comments

- Loading site bathymetry and soil habitats are for visual purposes only; all designs assume a uniform 800 m water depth and uniform soft clay (`mud`) seabed.
- The designs include platforms, moorings, and anchors only; no array or export cables or substations were within scope.
- The unit cell designs were analyzed for extreme and fatigue loads, meeting all design criteria; a 4-unit cell (8 platform) design was analyzed for accidental loads.


## References

[1] E. Gaertner et al., *Definition of the IEA 15-Megawatt Offshore Reference Wind
Turbine*, NREL/TP-5000-75698, 2020.

[2] C. Allen et al., *Definition of the UMaine VolturnUS-S Reference Platform Developed
for the IEA Wind 15-Megawatt Offshore Reference Wind Turbine*, NREL/TP-5000-76773, 2020.

[3] GEBCO Bathymetric Compilation Group, *The GEBCO Grid – a continuous terrain model
for oceans and land at 15 arc-second intervals*. https://www.gebco.net

[4] C. Goldfinger, S. K. Henkel, C. Romsos, A. Havron, and B. Black, *Benthic Habitat
Characterization Offshore the Pacific Northwest, Volume 1: Evaluation of Continental
Shelf Geology*, OCS Study BOEM 2014-662, U.S. Dept. of the Interior, Bureau of Ocean
Energy Management, Pacific OCS Region, Camarillo, CA, 2014.
https://espis.boem.gov/final%20reports/5453.pdf






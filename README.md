# TP53–PRIMA-1 Molecular Dynamics Simulation

🚧 **Status: Work in Progress** — Docking, system preparation, and equilibration complete; production MD and analysis in progress.

## Overview

This project investigates the binding of **PRIMA-1** (a small-molecule reactivator of mutant p53) to the **p53 core domain**, using a full computational pipeline: docking, molecular dynamics simulation, and post-simulation analysis. The long-term goal is to characterize how PRIMA-1 interacts with the p53 DNA-binding domain and to evaluate its potential as a therapeutic reactivator in p53-mutant cancers.

## Pipeline Progress

- [x] **Structure preparation** — p53 core domain (PDB: 2OCJ, chain A); PRIMA-1 ligand built from SMILES using RDKit
- [x] **Blind docking** — AutoDock Vina 1.2.5; best predicted affinity −4.499 kcal/mol, binding pocket near THR102/GLN104/ARG110/LYS126
- [x] **Focused docking near Cys124/Cys277** — weaker binding scores, consistent with PRIMA-1's known covalent (Michael addition) mechanism at these cysteines
- [x] **Ligand force field parameterization** — GAFF via antechamber/acpype
- [x] **System setup** — GROMACS topology generation, solvation, ion addition/neutralization
- [x] **Energy minimization**
- [x] **NVT equilibration** — stable average temperature 299.9 K
- [x] **NPT equilibration** — completed, with custom index groups for thermostat coupling and `refcoord_scaling = com`
- [ ] **Production MD run**
- [ ] **Trajectory analysis** — RMSD, RMSF, hydrogen-bond analysis, MM-PBSA binding free energy, clustering
- [ ] **Covalent docking follow-up** (CovDock/Maestro or AutoDock4) to model the covalent binding mechanism directly

## Tools & Environment

| Component | Detail |
|---|---|
| Docking | AutoDock Vina 1.2.5 |
| Ligand prep | RDKit (SMILES → 3D structure) |
| Force field | GAFF (antechamber, acpype) |
| MD engine | GROMACS 2020.1 |
| Visualization | PyMOL |
| Environment | Conda (`tp53_md`, Python 3.10), conda-forge channel |
| Hardware | Ubuntu (WSL2), 32 GB RAM, NVIDIA GTX 960M (CUDA-enabled) |

## Repository Structure

```
├── structures/         # Prepared receptor and ligand files
├── docking/             # AutoDock Vina inputs/outputs (blind + focused runs)
├── topology/            # GROMACS topology and force field files
├── mdp/                 # .mdp parameter files (minim, nvt, npt, production)
├── analysis/            # Analysis scripts and results (to be added)
└── README.md
```

## Background

**PRIMA-1** (2,2-bis(hydroxymethyl)-3-quinuclidinone) is a small molecule known to restore transcriptional activity to mutant p53 by covalently modifying cysteine residues in the DNA-binding domain, promoting correct protein folding. This project uses classical MD simulation to complement docking predictions and better characterize the dynamic behavior of the PRIMA-1–p53 complex prior to attempting explicit covalent docking.

## Next Steps

Production MD will be followed by full trajectory analysis (RMSD/RMSF stability profiling, hydrogen-bond occupancy, MM-PBSA binding free energy estimation, and conformational clustering), and by a covalent docking pass targeting Cys124/Cys277 to model PRIMA-1's reactive mechanism more accurately.

## Author

Mahdieh Rojhannezhad, Ph.D. — Genetics researcher working at the intersection of functional genomics, CRISPR biology, and computational structural biology.
[GitHub](https://github.com/RojhanGenomics) | [LinkedIn](https://linkedin.com/in/mahdieh-rojhannezhad)

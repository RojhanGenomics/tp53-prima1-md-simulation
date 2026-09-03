# TP53–PRIMA-1 Molecular Dynamics Simulation

This repository contains scripts, molecular structures, topology files,
and analysis workflows for a computational study of PRIMA-1 binding to the
p53 DNA-binding domain (PDB 2OCJ), using an entirely open-source docking-
to-molecular-dynamics pipeline (AutoDock Vina, GROMACS, AmberTools, RDKit,
MDAnalysis).

See `CHANGELOG.md` for the full history of fixes and additional analyses
performed after initial submission.

## Contents

- `scripts/`: core pipeline scripts (protein/ligand prep, docking box
  calculation, index/topology utilities, trajectory analysis)
- `scripts/topology_rebuild/`: protein topology reconstruction and
  verification
- `scripts/zn_analysis/`: structural Zn2+ coordination/hydration analysis
- `scripts/negative_control/`: quinuclidine negative-control pipeline
- `scripts/cross_validation/`: independent-engine (Vina 1.1.2) docking
  cross-validation
- `scripts/mmpbsa_extra/`: Interaction Entropy and per-residue MM-PBSA
  decomposition parsers
- `structures/`: PDB structures (receptor, ligand, docked poses)
- `topology/`: GROMACS topology (.top/.itp) files, verified atom counts
- `archive/covalent_exploration/`: scripts/structures from an abandoned
  covalent MQ-Cys124 modeling attempt, kept for transparency (not part of
  the reported results)

## Software

- GROMACS 2020.1 (production) / 2018.1 (negative control, Run4)
- AutoDock Vina 1.2.5 (primary docking) and 1.1.2 (cross-validation)
- AmberTools (antechamber, tleap, parmchk2), ACPYPE
- RDKit, MDAnalysis, gmx_MMPBSA, Open Babel, Meeko, PyMOL

## Data Availability

All scripts and selected supporting files are available in this
repository. A permanently archived, citable snapshot is available via
Zenodo:

DOI: https://doi.org/10.5281/zenodo.21835098

Repository:
https://github.com/RojhanGenomics/tp53-prima1-md-simulation

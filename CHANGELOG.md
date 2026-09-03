# Changelog

## [Post-submission revision] - 2026-09

Following a desk rejection from JBSD (concerns: depth of analysis, novelty,
rationale clarity), the following additional analyses and fixes were made.

### Fixed
- **Protein topology (Leu289 truncation)**: `topology/topol_Protein_chain_A.itp`
  was found to be missing 11 atoms (CD1/CD2 side chain + backbone C/O) of the
  C-terminal residue Leu289, apparently truncated during unrelated covalent-
  adduct exploration. Rebuilt and atom-count-verified (194 residues, 3010
  atoms) directly from `structures/2OCJ_chainA_clean.pdb`
  (see `scripts/topology_rebuild/`). This truncation affected only auxiliary
  MM-PBSA/decomposition post-processing on Run1's already-completed
  trajectory, not the trajectories themselves (Run1-3 production used a
  correctly-built system, as independently confirmed from `md.tpr`).

### Added
- **Interaction Entropy** (Duan et al. 2016) computed for Run1's MM-PBSA
  trajectory: -T*dS = -3.87 kcal/mol; dG_eff (dH + IE) = -14.90 kcal/mol
  (see `scripts/mmpbsa_extra/interaction_entropy_from_csv.py`).
- **Per-residue MM-PBSA decomposition** for Run1, identifying Thr102,
  Gln104, Asn131, Asn268, Tyr126, and Leu111 as the principal favorable
  contributors, consistent with the blind-docking pocket
  (see `scripts/mmpbsa_extra/parse_decomp_from_mdout.py`).
- **DSSP secondary-structure analysis** across all three PRIMA-1 replicates:
  stable fold composition (~58-60% coil, ~33-35% beta-sheet, ~6.5-7% helix)
  independent of ligand retention/dissociation.
- **Structural Zn2+ coordination analysis**: the nonbonded Zn2+ ion is found
  to leave its crystallographic coordination site (Cys176/His179/Cys238/
  Cys242) within ~10 ps of NVT equilibration in all three replicates,
  settling into a standard 6-coordinate aqua complex by production
  (see `scripts/zn_analysis/`). This is a known limitation of nonbonded,
  non-polarizable Zn2+ force-field models and is documented as such in the
  revised manuscript's Limitations section; it is independent of and does
  not affect the PRIMA-1 replicate-dependence finding.
- **Negative-control simulation** (quinuclidine, the PRIMA-1 scaffold
  without its hydroxymethyl/ketone substituents): full docking-to-20ns-MD
  pipeline, run independently to test whether pocket dissociation is
  PRIMA-1-specific (see `scripts/negative_control/`).
- **Run4**: a fourth independent 20-ns PRIMA-1 replicate, to strengthen the
  replicate-dependence statistics beyond the original three runs.
- **Cross-engine docking validation**: blind docking repeated with an
  independent AutoDock Vina version (1.1.2, 2011 scoring function) on a
  separate machine, cross-validating the L1/S3 pocket identified with Vina
  1.2.5 (see `scripts/cross_validation/`). Top pose affinity matched exactly
  (-4.50 kcal/mol); 9/9 primary pocket residues independently recovered.

### Reorganized
- Scripts and structures from an abandoned covalent MQ-Cys124 MD attempt
  (not part of the reported results) moved to `archive/covalent_exploration/`
  for transparency, kept out of the main reproducible pipeline.

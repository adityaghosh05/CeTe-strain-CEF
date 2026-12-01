# Strain-induced crystal-field coupling in CeTe

Numerical companion to the single-ion analysis of the field-induced crossing in cubic Ce³⁺. The notebook generates the rock-salt ligand environment, calibrates the fourth-rank crystal field to the measured cubic splitting, and evaluates the strain response and its model sensitivity.

## Installation

The reference outputs were reproduced with Python 3.9 and PyCrystalField 2.4.1. Python and dependency versions are recorded on execution. PyCrystalField is distributed through its upstream Git repository; Git is required for installation.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
jupyter lab material_realization.ipynb
```

On Windows, activate with `.venv\Scripts\activate` instead. Run the cells in order from a fresh kernel. No LaTeX installation or external structure file is required.

The installation uses the upstream `master` branch, which is not immutable. To freeze the exact revision, use the commit ID recorded under `pycrystalfield_source.vcs_info.commit_id` in `results/run_metadata.json` after a successful run and replace `@master` in `requirements.txt` with that commit. Record a dependency snapshot using `python -m pip freeze > requirements-lock.txt` in the verified environment before archiving the repository. No commit or dependency lock has been fabricated here.

For noninteractive execution:

```bash
jupyter nbconvert --to notebook --execute material_realization.ipynb --output material_realization_executed.ipynb --ExecutePreprocessor.timeout=1800
```

## Inputs and methods

- Ce³⁺, J = 5/2; rock-salt lattice constant 6.361 Å; cubic splitting 32 K.
- Complete coordination shells through R/a = 4; tail average over R/a ≥ 3.
- Raw Te charge −1 and Ce-to-Te absolute charge ratios 0, 0.5, 1 and 1.5; common calibration to the experimental cubic splitting for each cluster.
- Symmetric Cartesian tensor shear, centered finite-difference step 5 × 10⁻⁵; fixed charges during deformation.
- Rank-two and rank-four projection, and independent rank-two rescaling with η in [0.5, 2] for the reported sensitivity bounds.

## Reference results

These values are from the supplied prior numerical run, not an execution of the distributed notebook. The notebook checks agreement against them.

| Charge ratio | Rank-two amplitude | Rank-four amplitude | Coupling | Rank-two weight (%) |
|---:|---:|---:|---:|---:|
| 0.0 | −17.96988 | 0.35506 | 17.61482 | 98.06 |
| 0.5 | −18.41202 | 0.46078 | 17.95124 | 97.56 |
| 1.0 | −18.82510 | 0.55956 | 18.26554 | 97.11 |
| 1.5 | −19.21189 | 0.65205 | 18.55984 | 96.72 |

Amplitudes and couplings are in meV per unit tensor strain. The nominal coupling is 18.10 meV, the crossing field is 35.47537 T, and the factor-of-two rank sensitivity range is 8.62988–37.77173 meV. For 0.2% tensor shear this gives a gap of 0.40058–1.75329 K. The sensitivity interval is conditional on the assumed rank rescaling, not a measured uncertainty.

## Generated files

Running the notebook writes `results/cluster_positions.csv`, `shell_results.csv`, `rank_summary.csv`, `rank_sensitivity.csv`, figures in PDF and PNG, and `run_metadata.json`. The positions and shell-dependent effective charges constitute the point-charge inputs. Outputs are regenerated locally rather than committed by default.

## Citation

Please cite the accompanying manuscript and A. Scheie, J. Appl. Cryst. **54**, 356–362 (2021), https://doi.org/10.1107/S160057672001554X. PyCrystalField is maintained independently at https://github.com/asche1/PyCrystalField.

## Scope

The calculation is a calibrated electrostatic single-ion model. It does not determine the many-body phase diagram, experimental coherence time, elastic relaxation, or a statistical confidence interval for the magnetoelastic coupling.

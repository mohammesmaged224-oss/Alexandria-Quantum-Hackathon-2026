# AQH 2026 – Quantum Simulation of Ethylene

## Project Overview

AQH 2026 is a quantum-computing project focused on simulating the electronic structure and photo-induced excitation of ethylene (C₂H₄). The main target is to study the π → π* electronic transition using quantum algorithms and compare the calculated energies with classical or exact active-space references.

The repository includes experiments for planar ethylene and a 90° twisted geometry, with different active-space sizes and Hamiltonian models.

## Project Objectives

- Model the electronic structure of ethylene.
- Identify and study the π and π* molecular orbitals.
- Reduce the molecular problem using active-space methods.
- Estimate the ground-state energy using the Variational Quantum Eigensolver (VQE).
- Investigate excited states and the π → π* transition using Quantum Subspace Expansion (QSE).
- Explore alternative ansätze, PPP modeling, and selected noise-mitigation experiments.

## Methods Used

- Hartree–Fock (HF) calculations for the molecular reference state.
- Active-space models, including CAS(2,2) and CAS(2,4).
- Second-quantized electronic Hamiltonians.
- Jordan–Wigner fermion-to-qubit mapping.
- VQE with UCCSD and hardware-efficient ansätze.
- Exact active-space diagonalization for comparison.
- Quantum Subspace Expansion (QSE) for low-lying excited-state analysis.
- Pariser–Parr–Pople (PPP) semi-empirical modeling in dedicated notebooks.
- Noise simulation and Zero-Noise Extrapolation (ZNE) experiments in selected notebooks.

## Repository Structure

### Main notebooks

| Notebook | Purpose |
|---|---|
| `VQE_2e_2o.ipynb` | Main ethylene workflow using a 2-electron, 2-orbital active space. |
| `VQE_2e_2o_fixed.ipynb` | Revised version of the 2e/2o workflow. |
| `VQE_2e_2o trail2.ipynb` | Additional 2e/2o experiment. |
| `VQE_2e_2o_method_comparison.ipynb` | Comparison of methods and ansätze. |
| `VQE_2e_2o trying other molc.ipynb` | Experimental notebook exploring another molecular setup. |
| `VQE_2e_4o.ipynb` | Extended active-space workflow using 2 electrons and 4 orbitals. |
| `VQE_2e_4o_fixed.ipynb` | Revised 2e/4o workflow. |
| `VQE_2e_4o_fixed_v2.ipynb` | Further revision of the 2e/4o workflow. |
| `vqe_2e_2o_twiseted.ipynb` | Twisted ethylene (90°) simulation with a 2e/2o active space. |
| `vqe_2e_4o_twisted.ipynb` | Twisted ethylene simulation with a 2e/4o active space. |
| `PPP_ethylene_setup.ipynb` | PPP Hamiltonian construction and exact reference calculations. |
| `VQE_2e_2o_trial1_PPP.ipynb` | VQE experiment using the PPP model. |
| `VQE_2e_2o_trial2_PPP.ipynb` | Additional PPP-based VQE experiment. |
| `VQE_2e_2o_trial3_PPP twiested.ipynb` | PPP-based twisted-geometry experiment. |

Some notebooks are alternative or experimental versions. They are included for development and comparison and are not necessarily intended to be executed in sequence.

### Molecular orbital data

The repository also includes molecular-orbital visualizations and volumetric cube files:

- `Ethylene_MO_7.png` and `Ethylene_MO_8.png`
- `Ethylene_Twisted_90_HOMO.png` and `Ethylene_Twisted_90_LUMO.png`
- `ethylene_MO7.cube` and `ethylene_MO8.cube`
- `ethylene_twisted_HOMO.cube` and `ethylene_twisted_LUMO.cube`

The cube files can be opened using compatible molecular visualization software.

## Computational Workflow

1. Define the molecular geometry of ethylene.
2. Perform classical molecular-orbital calculations where applicable.
3. Select the active orbitals relevant to the π → π* transition.
4. Construct the electronic Hamiltonian or PPP model Hamiltonian.
5. Map the fermionic Hamiltonian to qubits using Jordan–Wigner transformation.
6. Prepare a reference state and optimize the VQE ansatz.
7. Compare VQE energies with exact active-space results.
8. Apply QSE to investigate low-lying excited states.
9. Explore twisted geometry, alternative models, noise, and error mitigation in the corresponding notebooks.

## Requirements

The notebooks use Python and may require the following packages:

```bash
pip install numpy scipy matplotlib jupyter
pip install qiskit qiskit-nature pyscf
```

Some visualization or notebook-specific cells may require additional packages such as:

```bash
pip install pyvista trame pylatexenc
```

Package versions are not pinned in this repository. Compatible versions may be needed because Qiskit and Qiskit Nature APIs change over time.

## Running the Project

1. Download or clone the repository.
2. Install the required dependencies.
3. Launch Jupyter Lab:

   ```bash
   jupyter lab
   ```

4. Open the notebook relevant to the experiment.
5. Run its cells in order, from setup through the calculation and analysis sections.

For an initial overview, start with `VQE_2e_2o.ipynb`.

## Scope and Notes

The repository contains implementations and experiments for molecular-orbital analysis, active-space modeling, VQE ground-state estimation, QSE excited-state investigation, PPP modeling, twisted ethylene, and selected noise-mitigation workflows.

The presence of a method or task in a notebook does not necessarily mean that every experiment is complete or that all results have been fully benchmarked. Refer to the executed notebook outputs and the challenge specification (`Quantum simulation problem.pdf`) when evaluating individual results.

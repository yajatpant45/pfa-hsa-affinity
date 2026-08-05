# In-silico analysis of of PFCA length on human serum albumin binding affinity at Sudlow Site 1
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yajatpant45/pfa-hsa-affinity/blob/main/PFCA_binding_affinity.ipynb)

# Overview
This repository contains the computational pipeline used to evaluate how perfluorinated carbon chain length (C4 - C10) impacts the binding free energy (ΔG) of Perfluorocarboxylic Acids (PFCAs) to Human Serum Albumin at Sudlow Site I.

# Repository Contents
- `PFCA_binding_affinity.ipynb`: The main Google Colab notebook containing structure generation, AutoDock Vina execution, statistical T-tests, and figure creation.
- `.gitignore` & `LICENSE`: Python repository configuration and MIT License.

# Key Findings
- **Short-Chain Mean Binding Energy:** ~ -4.66 kcal/mol
- **Long-Chain Mean Binding Energy:** ~ -5.78 kcal/mol
- **Statistical Significance:** Independent two-sample T-test confirmed a statistically significant difference (P < 0.05) supporting the hypothesis that hydrophobic chain length increases binding persistence in human serum albumin.

## Core Software Dependencies
- **RDKit**: 3D ligand structure generation and energy minimization
- **AutoDock Vina**: Molecular docking simulation engine
- **OpenBabel**: File format conversions and partial charge assignments
- **SciPy**: Independent two-sample T-test calculations
- **Matplotlib**: Data visualization and plotting

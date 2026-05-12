# Multi-Circuit QESEM Trotter Tutorial

This repository contains a tutorial notebook for running QESEM with multi-circuit workflows for Trotter-type algorithms.

The main notebook is `multicirc_trotter.ipynb`.

## What This Tutorial Covers

- Building Trotter circuits for a transverse-field Ising model.
- Defining observables for mitigation and analysis.
- Transpiling circuits to backend-native gates and connectivity.
- Preparing `pubs` in multi-circuit format for QESEM.
- Running QESEM and parsing mitigation outputs.

## Why Multi-Circuit

QESEM mitigation has QPU-time overhead.  
When multiple circuits share the same unique layers, multi-circuit execution can reduce characterization and mitigation overhead.

This is especially useful for Trotter workflows, where circuits are often structurally similar across different step counts.

## Requirements

- Python `>=3.11,<3.14`
- IBM Quantum / Qiskit credentials configured for your environment
- Poetry (optional, for convenience)

Dependencies are defined in `pyproject.toml`.

Poetry is used in this tutorial for environment and dependency convenience.  
You can run the notebook with any equivalent Python environment manager.

## Setup

```bash
poetry env use python3.13
poetry install --with dev
```

Optional: register the Poetry environment as a notebook kernel.

```bash
poetry run python -m ipykernel install --user --name multi-circ-trotter --display-name "Python (multi-circ-trotter)"
```

Then select `Python (multi-circ-trotter)` as the kernel in `multicirc_trotter.ipynb`.

## Notes

- The notebook uses a fake backend in examples for reproducibility and debugging.
- For real hardware runs, set the appropriate backend and account/instance configuration.

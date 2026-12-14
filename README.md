# Introduction to Quantum Computing - CA2 Term Work

Semester III, Department of Computer Engineering, DBATU.

## Notebooks
- `Experiment_1_Single_Qubit.ipynb` — single-qubit circuits, statevectors, Bloch vectors, Z/X measurements and predicted-versus-observed table.
- `Experiment_2_Multi_Qubit.ipynb` — product state, Bell state, incoherent mixture, ZZ/XX measurements, comparison table and factorisation argument.

Both notebooks use Python, Qiskit, Matplotlib and the ideal `AerSimulator`. Standard measurement settings use 1,024 shots. For the incoherent mixture, each branch uses 512 shots and the counts are pooled.

## Run in Google Colab
1. Open https://colab.research.google.com/
2. Upload each `.ipynb` file and run cells from top to bottom.

## Run locally
```bash
pip install -r requirements.txt
jupyter notebook
```

## Submission reminder
Create a repository in your own GitHub account and share it with `awk@dbatu.ac.in` as required by the assignment. Check the assignment sheet for the deadline and viva date.

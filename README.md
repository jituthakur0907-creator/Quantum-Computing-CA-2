# Introduction to Quantum Computing - CA2 Term Work

**Semester III — Department of Computer Engineering, DBATU**

## Project notebooks

This repository contains two Jupyter notebooks:

1. **`Experiment_1_Single_Qubit.ipynb`** — single-qubit circuits, statevectors, Bloch vectors, and measurements in the Z and X bases.
2. **`Experiment_2_Multi_Qubit.ipynb`** — product states, Bell states, ZZ/XX measurements, an incoherent mixture, and comparison of measurement results.

## Requirements

- Python 3
- Jupyter Notebook
- Qiskit
- Qiskit Aer
- NumPy
- Matplotlib

## Run in Jupyter Notebook

### 1. Download the project

Download or clone this repository to your computer, then open the project folder in a terminal.

### 2. Install the required packages

Run:

```bash
pip install -r requirements.txt
```

### 3. Start Jupyter Notebook

Run:

```bash
jupyter notebook
```

Jupyter Notebook will open in your browser. Open either notebook:

- `Experiment_1_Single_Qubit.ipynb`
- `Experiment_2_Multi_Qubit.ipynb`

### 4. Run the notebooks

In each notebook, select **Kernel → Restart & Run All** (or use **Run All**) to execute the cells from top to bottom.

## Notes

- The notebooks use Qiskit and the Aer simulator.
- The standard measurement examples use 1,024 shots. The incoherent-mixture example combines two 512-shot branches.
- Some figures saved in the notebooks are illustrative previews. Run the notebook cells in Jupyter to generate the simulator results and plots from the code.

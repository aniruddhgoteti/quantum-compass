# A quantum compass in Python

Could two electrons help a migrating bird find its way? This notebook explores one proposed mechanism with NumPy and Matplotlib.

[Read the notebook](Quantum-compass.ipynb) · [Run it in Google Colab](https://colab.research.google.com/github/aniruddhgoteti/quantum-compass/blob/main/Quantum-compass.ipynb)

## The experiment

Rotate a magnetic field around a simulated radical pair. A quarter turn changes the fraction of reactions that form one product. A half turn restores the original result.

A function that always returns a constant would also pass the half-turn test. The notebook shows how to catch that error and how spin relaxation affects the directional response.

The model uses two electron spins, one nuclear spin and illustrative parameters. Its results describe a possible mechanism. They do not establish how a living robin navigates.

## Run locally

Use a Python 3 environment with JupyterLab, NumPy and Matplotlib. The notebook needs no external data or quantum hardware.

```bash
python -m pip install jupyterlab numpy matplotlib
jupyter lab Quantum-compass.ipynb
```

Run the cells in order. The notebook includes the plots and results from a reference run with Python 3.13.5, NumPy 2.4.6 and Matplotlib 3.10.3.

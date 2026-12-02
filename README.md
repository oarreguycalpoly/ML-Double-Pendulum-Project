# Coupled pendulum system identification

This project uses experimental data from two spring-coupled pendulums to identify their equations of motion. Two notebooks fit models to the same kind of oscilloscope measurements. SREINet learns equations using a neural network with weight pruning. SINDy uses sparse regression to select terms from a library of candidate functions.

## Repository contents

| File or folder | Purpose |
| --- | --- |
| `EXPERIMENTALPENDULUMFILE2(1).ipynb` | Trains SREINet, reconstructs the learned equations, and simulates the pendulum motion. |
| `SINDy_Coupled_Pendulums.ipynb` | Fits a SINDy model and compares its simulated motion with experimental trials. |
| `scope_outputs/` | Contains the 12 experimental trials, named `scope_0.csv` through `scope_11.csv`. |

## Set up SREINet

The SREINet notebook imports training, pruning, and equation-reconstruction utilities from [Siyuan Xing’s SREINet repository](https://github.com/siyuan-xing/SREINet). Clone that repository inside this project so the notebook can import its Python files locally. From the project root, run the following commands in your Python environment.

```bash
git clone https://github.com/siyuan-xing/SREINet.git SREINet
python -m pip install -r SREINet/requirements.txt
python -m pip install jupyterlab pandas scipy scikit-learn matplotlib
```

With both notebooks at the project root, replace the SREINet notebook’s `sys.path.append("../utilities")` line with the following code before running its imports.

```python
import sys
from pathlib import Path

sys.path.insert(0, str(Path("SREINet/code/utilities").resolve()))
```

## Run an experiment

1. Place the oscilloscope CSVs in `scope_outputs/`. The notebooks use the `x-axis` column for time and channels `1` and `3` for the two potentiometer voltages.
2. Launch `jupyter lab` from the project root and open either notebook using the environment where you installed the dependencies.
3. Set the training and test trial numbers before running the cells in order. For example, train on trials 3–11 and test on trials 0–2. Use the same whole-trial split in both notebooks to compare the methods.

The four states are the angular positions of pendulums 1 and 2 (`x1`, `x2`) and their respective angular velocities (`x3`, `x4`). The notebooks convert the measured voltages to angles and estimate derivatives from each trial’s time series. The resulting equations describe how the state changes over time, with `x1′ = x3` and `x2′ = x4` by definition.

For each held-out trial, the model is simulated from that trial’s initial state. The comparison plots show angular position and angular acceleration for both pendulums. Experimental acceleration in these plots is estimated from the measured motion.

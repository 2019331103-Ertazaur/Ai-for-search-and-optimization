# TSP: Simulated Annealing vs Evolutionary Algorithm

This project solves the Travelling Salesperson Problem (TSP) and compares Simulated Annealing (SA) with an Evolutionary Algorithm (EA). It also tests Hill Climbing (HC) and Tabu Search (TS) to help justify the choice of SA.

## Files

- `TSP_Solution.ipynb` – the notebook containing the code, experiments and graphs.
- `data/cities.csv` – the city coordinates used in the experiments.

## Setup

Install the required Python libraries:

```bash
pip install numpy pandas matplotlib scipy statsmodels jupyter
```

## Load the city data

Put `cities.csv` inside a folder named `data` in the project folder:

```text
project-folder/
├── TSP_Solution.ipynb
└── data/
    └── cities.csv
```

The CSV must contain at least 50 rows and these three columns:

- `City` – city name
- `X` – x-coordinate
- `Y` – y-coordinate

The notebook loads the file like this:

```python
import pandas as pd

cities = pd.read_csv("data/cities.csv")
coordinates = cities[["X", "Y"]].to_numpy(dtype=float)
```


## Run the project

1. Open `TSP_Solution.ipynb` in Jupyter Notebook or JupyterLab.
2. Make sure `data/cities.csv` is in the correct folder.
3. Run the notebook cells from top to bottom.
4. The notebook runs 30 trials for each algorithm and problem size.

The main comparison uses 10, 20, 30, 40 and 50 cities. The notebook also reports summary statistics and Welch's t-tests for SA and EA.

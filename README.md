# AI Search and Optimisation — Travelling Salesperson Problem

## Project Overview

This project solves the Travelling Salesperson Problem (TSP) using search and optimisation algorithms in Python.
The aim is to find a short route that visits every city exactly once and returns to the starting city.

The project has two stages:

Stage 1: Implement and compare Hill Climbing, Tabu Search and Simulated Annealing.

Stage 2: Implement a Genetic Algorithm and compare it with the selected Stage 1 algorithm.

The experiments use 10, 20, 30, 40 and 50 cities.

## Dataset

The dataset is stored in `Data/cities 2.csv`.

It contains 50 cities with X and Y coordinates. Euclidean distance is used to calculate distances between cities, including the return to the starting city.

## Algorithms Implemented

### Stage 1 — Search Algorithms

 Hill Climbing
- Simple Hill Climbing
- Steepest-Ascent Hill Climbing
- Random-Restart Hill Climbing
- Parameter tuning for patience and restarts

 Tabu Search
- Uses a tabu list to avoid repeating recent moves
- Parameter tuning for neighbourhood sample size and tabu tenure

 Simulated Annealing
- Sometimes accepts worse solutions to escape local optima
- Parameter tuning for initial temperature and cooling rate
- Selected as the Stage 1 algorithm for final comparison

Final parameter settings:

- Initial Temperature: 100
- Cooling rate: 0.9999

### Stage 2 — Genetic Algorithm

The Genetic Algorithm uses:

- Tournament selection
- Order crossover (OX)
- Inversion mutation
- Elitism

Final parameter settings:

- Population size: 40
- Tournament size: 3
- Crossover probability: 0.9
- Mutation probability: 0.3
- Stopping condition: 80 generations without improvement

## Project Files

| File | Description |
|---|---|
| `01_Hill_Climbing.ipynb` | Hill Climbing variants and parameter tuning |
| `02_Simulated_Annealing.ipynb` | Simulated Annealing and parameter tuning |
| `03_Tabu_Search.ipynb` | Tabu Search and parameter tuning |
| `04_Genetic_Algorithm.ipynb` | Genetic Algorithm implementation and tuning |
| `05_Stage1_Comparison.ipynb` | Stage 1 algorithm comparison |
| `06_Final_Comparison.ipynb` | Final comparison between Simulated Annealing and Genetic Algorithm |
| `Data/` | City dataset |
| `Results/` | CSV results, graphs and best routes |
| `Report/` | Technical report |

## Requirements and Setup

This project uses Python 3 and Jupyter Notebook.

Install the commonly used Python libraries with:

```bash
pip install numpy pandas matplotlib scipy notebook
```

Download or clone this repository and open a terminal in the project folder.

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open the notebooks in the order listed above.

Keep the `Data` folder in the project directory so the notebooks can load the dataset.

Run cells from top to bottom using **Shift + Enter** or Jupyter's **Run All Cells** option.

Some experiments perform 30 independent runs and may take several minutes. Previously generated results and figures are also available in the `Results` folder.

## Experimental Method

Each algorithm was tested using 10, 20, 30, 40 and 50 cities.

The final comparison used 30 independent runs per algorithm and problem size.

The evaluation considered:

- Best route distance
- Mean route distance
- Standard deviation
- Average runtime
- Convergence behaviour
- Scalability

Welch's t-test was used to assess the difference in mean route distances for the 50-city experiments.

## Final Results — 50 Cities

| Metric | Simulated Annealing | Genetic Algorithm |
|---|---:|---:|
| Best route distance | 576.326 | 577.214 |
| Mean route distance | 677.980 | 610.500 |
| Standard deviation | 52.499 | 21.336 |
| Mean runtime | 6.601 seconds | 9.978 seconds |

The Genetic Algorithm improved the mean route distance by approximately **9.95%** compared with Simulated Annealing.

Simulated Annealing found a slightly shorter best individual route and was faster. However, the Genetic Algorithm produced better average distances and more consistent results.

## Limitations

- Experiments used a single 50-city dataset and smaller subsets.
- The two final algorithms used different stopping conditions.
- Results can vary between random runs.
- Neither algorithm guarantees finding the globally shortest possible route.

## Conclusion

For these experiments, the Genetic Algorithm was the better choice when average route quality and consistency were more important than execution time.

Simulated Annealing remained useful when faster execution was preferred.

This project demonstrates how search strategies, evolutionary operators and parameter tuning affect optimisation performance.

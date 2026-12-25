# Assignment 1: Parameter Sensitivity Analysis of a Genetic Algorithm and Parallel Search Space Partitioning

## Overview

This assignment investigates the performance of a standard Genetic Algorithm (GA) for single-objective optimization problems.

The study consists of two main parts:

1. **Parameter Sensitivity Analysis:** Investigating the effects of problem dimensionality, population size, crossover probability, mutation probability, and encoding precision on GA performance.
2. **Parallel Search Space Partitioning:** Dividing the search domain into independent regions and running separate GA instances in each region.

The experimental results are also discussed in relation to Whitley's work on Genetic Algorithms.

## Part I: Baseline Genetic Algorithm

A canonical Genetic Algorithm (CGA) with binary encoding is implemented using:

- Binary chromosome representation
- Roulette wheel selection
- One-point crossover
- Bit-flip mutation
- Generational replacement

Ten benchmark functions are evaluated using a fixed budget of 10,000 objective function evaluations.

### Investigated Parameters

| Parameter | Tested Values |
|---|---|
| Problem dimensionality | 10, 30, 50 |
| Population size | 50, 100, 200 |
| Crossover probability | 0.6, 0.8, 0.95 |
| Mutation coefficient | 0.1, 1, 5, 20 |
| Bits per variable | 16, 24, 32 |

Each configuration is evaluated through 10 independent runs.

## Part II: Regional Genetic Algorithm

The search space is partitioned into multiple overlapping regions. Independent GA instances are executed in these regions without exchanging information.

Only the range of the first decision variable is partitioned.

The following configurations are investigated:

- K = 2
- K = 5

The results are compared with the baseline GA.

## Main Findings

- Smaller populations generally perform better on high-dimensional problems under a fixed evaluation budget.
- Excessively high mutation probabilities disrupt promising solutions.
- A mutation probability of approximately 1/L provides good performance across several benchmark functions.
- Increasing encoding precision beyond 16 bits does not consistently improve performance.
- Search space partitioning can be beneficial for low-dimensional problems but may reduce performance in high-dimensional problems.
- The regional GA achieves its most noticeable improvement on the low-dimensional benchmark F16.

## Files

| File | Description |
|---|---|
| `report.pdf` | Complete assignment report |
| `code.ipynb` | Python implementation and experiments |

## Technologies

- Python
- NumPy
- Matplotlib
- Jupyter Notebook
- LaTeX

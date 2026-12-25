# Assignment 0: Studying Population Evolution in a Binary Evolutionary Algorithm

## Overview

This assignment focuses on implementing an evolutionary algorithm and investigating population evolution across multiple generations.

The main objective is to study how chromosome length affects the algorithm's performance and its ability to explore the search space.

## Methodology

- Binary representation of chromosomes.
- Fitness evaluation based on the number of zero bits.
- Elimination of low-fitness individuals.
- Random elimination of individuals.
- Mutation of one randomly selected bit.
- Population evolution over 100 generations.

## Experimental Setup

Four different chromosome lengths are investigated:

- 8 bits
- 16 bits
- 32 bits
- 64 bits

The initial population size is 100.

## Results

The algorithm successfully finds the optimal solution for chromosome lengths of 8, 16, and 32 bits. For 64-bit chromosomes, it reaches a fitness value of 59 out of 64.

The experiments demonstrate that increasing chromosome length exponentially expands the search space, making it more difficult to find the optimal solution within a fixed number of generations.

## Files

| File | Description |
|---|---|
| `report.pdf` | Complete assignment report |
| `report.tex` | LaTeX source code |
| `code.ipynb` | Python implementation and experimental results |
| `results.png` | Visualization of initial and final populations |
| `fum.png` | University logo |

## Technologies

- Python
- NumPy
- Matplotlib
- Jupyter Notebook

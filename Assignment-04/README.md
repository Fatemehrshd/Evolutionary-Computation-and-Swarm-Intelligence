# Assignment 04: Multi-Objective Evolutionary Algorithms

## Overview

This assignment implements and compares three multi-objective evolutionary algorithms using the `pymoo` library: NSGA-II, MOEA/D, and SPEA2.



The study evaluates their performance on seven benchmark problems: ZDT1, ZDT2, ZDT3, ZDT4, ZDT6, Kursawe, and Schaffer.



It also investigates the effects of problem dimensionality, algorithm stability, convergence, and Pareto front coverage using multiple performance metrics.

## Topics Covered

- Multi-objective optimization.
- NSGA-II (Non-dominated Sorting Genetic Algorithm II).
- MOEA/D (Multi-Objective Evolutionary Algorithm Based on Decomposition).
- SPEA2 (Strength Pareto Evolutionary Algorithm 2).
- ZDT benchmark functions.
- Kursawe and Schaffer benchmark functions.
- Real-valued representation.
- Simulated Binary Crossover (SBX).
- Polynomial mutation.
- Tchebycheff decomposition in MOEA/D.
- Generational Distance (GD).
- Inverted Generational Distance (IGD).
- Hypervolume (HV).
- Effects of problem dimensionality.
- Pareto front convergence and diversity.
- Stability across independent runs.
- Non-dominated sorting, elitism, and crowding distance.

## Files

- `code.ipynb`: Implementation.
- `report.pdf`: Report.

## Main Findings

- NSGA-II and SPEA2 generally achieve better convergence and Pareto front coverage on ZDT1, ZDT2, and ZDT3.
- MOEA/D performs better on the more challenging multimodal problems, particularly ZDT4 and ZDT6, especially in higher dimensions.
- Increasing the number of decision variables generally reduces algorithm performance under a fixed evaluation budget.
- NSGA-II and SPEA2 show relatively stable performance across independent runs on ZDT1–ZDT3.
- MOEA/D exhibits greater variability on ZDT1–ZDT3 but performs more consistently on ZDT4 and ZDT6.
- No single algorithm performs best on all benchmark problems.
- Using GD, IGD, and HV together provides a more reliable comparison than relying on a single performance metric.

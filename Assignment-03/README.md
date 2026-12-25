
# Assignment 03: Real-Coded Genetic Algorithms

## Overview

This assignment implements a real-coded Genetic Algorithm (GA) and compares its performance with the binary-coded GA developed in the previous assignment.

The study investigates the effects of real-valued representation, tournament selection, Simulated Binary Crossover (SBX), and polynomial mutation on optimization performance.

It also examines the effects of algorithm parameters and separates the contributions of representation and selection.

## Topics Covered

- Real-valued chromosome representation.
- Tournament selection and selection pressure.
- Simulated Binary Crossover (SBX).
- Polynomial mutation.
- Effects of population size and problem dimension.
- Effects of crossover and mutation probabilities.
- Effects of the SBX distribution parameter.
- Effects of tournament size.
- Comparison between binary-coded and real-coded GAs.
- Separating the effects of representation and selection.
- Binary precision and Hamming cliffs.
- Genotype-to-phenotype mapping.

## Files

- `README.md`: Assignment description.
- `report.pdf`: Report.

## Main Findings

- The real-coded GA achieves lower errors than the binary-coded GA on all tested benchmark functions.
- Tournament selection performs better than roulette-wheel selection in the tested configurations.
- Larger tournament sizes increase selection pressure and generally improve convergence under the fixed evaluation budget.
- A mutation probability of approximately one mutation per individual performs well on several functions.
- The SBX parameter controls the distance between offspring and their parents.
- Both representation and selection contribute substantially to the improvement over the previous binary-coded GA.


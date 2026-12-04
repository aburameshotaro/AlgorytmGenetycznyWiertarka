# Genetic Algorithm - Drilling Optimization Problem

## Project Overview

This project presents an implementation of a **Genetic Algorithm (GA)** used to optimize the order of visiting points on a board. The problem is analogous to finding an efficient drilling sequence on a printed circuit board (PCB) and closely resembles the well-known **Traveling Salesman Problem (TSP)**.

The objective is to find the shortest possible route that:

- visits every point exactly once,
- returns to the starting point,
- minimizes the total travel distance.

The solution uses evolutionary mechanisms such as:

- selection,
- crossover,
- mutation,
- elitism.

---

## Problem Definition

The board has a size of **20 × 20**, resulting in:

```text
20 × 20 = 400 points
```

Each point is represented by a unique integer:

```python
0, 1, 2, ..., 399
```

An individual (chromosome) is a permutation of all points and represents the order in which they are visited.

Example chromosome:

```python
[15, 7, 123, 256, ..., 32]
```

---

## Algorithm Parameters

```python
POPULATION_SIZE = 400
BOARD_SIZE = (20, 20)
GENES = [i for i in range(BOARD_SIZE[0] * BOARD_SIZE[1])]
ITERATIONS = 500
```

| Parameter | Description |
|------------|-------------|
| `POPULATION_SIZE` | Number of individuals in the population |
| `BOARD_SIZE` | Size of the board |
| `GENES` | List of all points on the board |
| `ITERATIONS` | Number of generations |

---

## Individual Representation

Each individual contains:

```python
class Individual:
    chromosome
    fitness
```

### Chromosome

A permutation of all board points.

### Fitness

Represents the quality of the solution.

A lower fitness value indicates a shorter route and therefore a better solution.

---

## Fitness Function

The fitness function calculates the total length of a complete cycle through all points.

For every pair of consecutive points, the Euclidean distance is computed:

```python
distance = sqrt(
    (x1 - x2) ** 2 +
    (y1 - y2) ** 2
)
```

The algorithm sums all distances, including the return trip to the starting point.

Example path:

```text
A → B → C → D → A
```

Fitness value:

```text
AB + BC + CD + DA
```

The objective is to minimize this value.

---

## Initial Population

The initial population consists of:

- 2 predefined individuals,
- 398 randomly generated permutations.

```python
population = []
population.append(Individual(GENES))
population.append(Individual(GENES))

for _ in range(POPULATION_SIZE - 2):
    gnome = Individual.create_gnome()
    population.append(Individual(gnome))
```

Random initialization increases genetic diversity and improves exploration of the search space.

---

## Crossover

Crossover combines genetic material from two parents to create an offspring.

### Process

1. Select a segment from the first parent.
2. Copy the segment into the child chromosome.
3. Fill remaining positions using genes from the second parent.
4. Preserve a valid permutation without duplicates.

Example:

```text
Parent 1:
[1, 2, 3, 4, 5, 6]

Parent 2:
[4, 6, 2, 1, 5, 3]

Offspring:
[4, 2, 3, 1, 5, 6]
```

This operator allows beneficial traits from both parents to be inherited.

---

## Mutation

Mutation introduces randomness into the population and helps prevent premature convergence.

The implemented mutation swaps two randomly selected genes:

```python
gene1 = random.choice(range(len(GENES)))
gene2 = random.choice(range(len(GENES)))

new_chromosome[gene1], new_chromosome[gene2] = \
    new_chromosome[gene2], new_chromosome[gene1]
```

Example:

```text
Before:
[1, 2, 3, 4, 5]

After:
[1, 5, 3, 4, 2]
```

Mutation improves exploration and helps escape local optima.

---

## Selection and Elitism

At the beginning of each generation, individuals are sorted according to their fitness:

```python
population = sorted(
    population,
    key=lambda x: x.fitness
)
```

The best 50% of individuals are copied directly into the next generation:

```python
s = int((50 * POPULATION_SIZE) / 100)
new_generation.extend(population[:s])
```

This strategy is known as **elitism**.

Benefits:

- preserves high-quality solutions,
- accelerates convergence,
- prevents the loss of valuable genetic material.

---

## Generation Cycle

Each iteration performs the following steps:

1. Evaluate fitness.
2. Sort the population.
3. Preserve elite individuals.
4. Select parents from the best individuals.
5. Generate offspring using crossover.
6. Apply mutation.
7. Build a new generation.

Process diagram:

```text
Initial Population
        │
        ▼
 Fitness Evaluation
        │
        ▼
     Selection
        │
        ▼
     Crossover
        │
        ▼
      Mutation
        │
        ▼
 New Generation
        │
        ▼
    Repeat
```

---

## Computational Complexity

Given the current configuration:

```text
Points:      400
Population:  400
Generations: 500
```

Number of fitness evaluations:

```text
400 × 500 = 200,000
```

Each evaluation processes all points:

```text
O(400)
```

Overall time complexity:

```text
O(population × generations × genes)
```

Which corresponds approximately to:

```text
O(400 × 500 × 400)

≈ 80,000,000 operations
```

---

## Visualization

After the algorithm finishes, the best route found is visualized using Matplotlib.

```python
plt.plot(
    x_values,
    y_values,
    'bo',
    linestyle="--"
)
plt.show()
```

The generated chart shows:

- blue dots representing board positions,
- dashed lines indicating traversal order,
- a closed cycle connecting the last point back to the first.

---

## Requirements

- Python 3.9+
- Matplotlib

Install dependencies:

```bash
pip install matplotlib
```

---

## Running the Project

Execute:

```bash
python main.py
```

The program will output:

- the best chromosome in each generation,
- the corresponding fitness value,
- total execution time,
- a visualization of the final optimized path.

---

## Example Output

```text
Generation: 493
Fitness: 1156.27

Generation: 494
Fitness: 1152.89

Generation: 495
Fitness: 1149.35
```

Over time, the algorithm discovers significantly shorter routes compared to a randomly generated solution.

---

## Possible Improvements

The project can be extended with:

- Tournament Selection,
- Roulette Wheel Selection,
- adaptive mutation rates,
- Order Crossover (OX),
- Partially Mapped Crossover (PMX),
- Cycle Crossover (CX),
- parallel fitness evaluation,
- stagnation-based stopping criteria,
- fitness convergence charts,
- real-time evolution visualization.

---

## Conclusion

This project demonstrates how a Genetic Algorithm can be applied to solve a route optimization problem involving a large search space. By combining selection, elitism, crossover, and mutation, the algorithm gradually evolves better solutions without exhaustively evaluating all possible permutations.

The implementation serves as a practical example of evolutionary computing and heuristic optimization applied to drilling path planning and Traveling Salesman Problem–like scenarios.

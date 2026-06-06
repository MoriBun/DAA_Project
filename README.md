# Flexible Job Shop Scheduling Problem (FJSP) — Multi-Objective Optimization

A comparative study of multi-objective optimization algorithms applied to the Flexible Job Shop Scheduling Problem (FJSP). Three algorithms are implemented and benchmarked: **NSGA-II**, **MOPSO**, and **Traditional GA**.

## Problem Description

The Flexible Job Shop Scheduling Problem (FJSP) extends the classic Job Shop Scheduling Problem by allowing each operation to be processed on any machine from a given set. The goal is to simultaneously optimize four objectives:

| Objective | Description |
|---|---|
| **Makespan** | Total completion time of all jobs |
| **Earliness Penalty** | Penalty for completing jobs too early |
| **Tardiness Penalty** | Penalty for completing jobs past their due date |
| **Total Cost** | Total processing cost across all machines |

## Algorithms

### 1. NSGA-II (Non-dominated Sorting Genetic Algorithm II)
A well-known multi-objective evolutionary algorithm that uses non-dominated sorting and crowding distance to maintain a diverse Pareto front.

- Representation: (operation sequence, machine assignment)
- Crossover: Order Crossover (OX) + Single-Point Crossover
- Mutation: Swap mutation
- Parameters: `population_size=100`, `generations=50`, `crossover_prob=0.9`, `mutation_prob=0.1`

### 2. MOPSO (Multi-Objective Particle Swarm Optimization)
A swarm-based algorithm that maintains an external archive of non-dominated solutions and uses crowding distance for archive management.

- Particle encoding: continuous position decoded into discrete schedule
- Parameters: `n_particles=100`, `max_iter=50`, `archive_size=100`, `w_start=0.9`, `w_end=0.4`, `c1=1.5`, `c2=1.5`

### 3. Traditional GA (Weighted-Sum Genetic Algorithm)
A single-objective GA using a weighted sum to aggregate the four objectives into one fitness value.

- Weights: `[0.5, 0.1, 0.1, 0.3]` (makespan, earliness, tardiness, cost)
- Parameters: `population_size=100`, `generations=50`

## Datasets

Four benchmark instances of varying sizes are included in `Code/Data/`:

| File | Jobs × Operations | Machines |
|---|---|---|
| `data_6x6.json` | 6 jobs × 6 operations | — |
| `data_8x8.json` | 8 jobs × 8 operations | — |
| `data_10x10.json` | 10 jobs × 10 operations | — |
| `data_15x10.json` | 15 jobs × 10 operations | — |

Each JSON file contains:
- `processing_times`: 3D array `[job][operation][machine]` (use `Infinity` for unavailable machines)
- `processing_costs`: 3D array `[job][operation][machine]`
- `delivery_data`: due dates and penalty rates per job

## Evaluation Metrics

Multi-objective quality is measured using:

- **Hypervolume (HV)** — volume of objective space dominated by the Pareto front
- **Spacing (SP)** — uniformity of distribution along the Pareto front
- **Generational Distance (GD)** — average distance from Pareto front to reference front
- **Inverted Generational Distance (IGD)** — average distance from reference front to Pareto front
- **Coverage Indicator (CI)** — fraction of reference front dominated by the found front

## Project Structure

```
DAA/
├── Code/
│   ├── Code_Final.ipynb    # Main notebook with all algorithms
│   └── Data/
│       ├── data_6x6.json
│       ├── data_8x8.json
│       ├── data_10x10.json
│       └── data_15x10.json
└── Báo cáo.pdf             # Full project report (Vietnamese)
```

## Requirements

```bash
pip install numpy matplotlib pymoo scipy tabulate
```

## How to Run

1. Open `Code/Code_Final.ipynb` in Jupyter Notebook or VS Code.
2. Update `data_path` in the relevant cells to point to the `Code/Data/` directory on your machine.
3. Run all cells. Each algorithm section can be run independently.

Each algorithm is evaluated over **20 runs** and results are averaged for statistical reliability.

## Results Summary

Average runtime per dataset (50 generations / iterations):

| Algorithm | 6×6 | 8×8 | 10×10 | 15×10 |
|---|---|---|---|---|
| NSGA-II | 3.02 s | 2.56 s | 2.92 s | 4.84 s |
| MOPSO | 0.37 s | 0.42 s | 0.45 s | 1.36 s |
| Traditional GA | 0.06 s | 0.07 s | 0.09 s | 0.12 s |

> See `Báo cáo.pdf` for the full analysis including Pareto fronts, metric comparisons, and Gantt charts.

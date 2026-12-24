# Vehicle Routing Optimization
### A Comparative Study of Classical Heuristics, Metaheuristics, Neural Combinatorial Optimization, and Reinforcement Learning

<p align="center">
  **Module 02 of 05 · Supply Chain Optimization Research Initiative**
</p>

<p align="center">
  <a href="https://github.com/theshashi001/Supply-Chain-Optimization">Research Portfolio</a> ·
  <a href="#methodology">Methodology</a> ·
  <a href="#experimental-results">Experimental Results</a> ·
  <a href="#reproducibility">Reproducibility</a>
</p>

---


---

## Part of the Supply Chain Optimization Research Portfolio

This project is one of five interconnected research modules within the **Supply Chain Optimization: Benchmarks and Testbeds for Classical and Learning-Based Methods** initiative.

Explore all five research modules in the central repository:

**[← Back to the Central Supply Chain Optimization Repository](https://github.com/theshashi001/Supply-Chain-Optimization-Benchmarks-and-Testbeds-for-Classical-and-Learning-Based-Methods)**

---



## Abstract

Vehicle routing is a fundamental combinatorial optimization problem in transportation, logistics, and supply-chain management. Determining efficient delivery routes requires coordinating customer assignments, vehicle capacities, route distances, and operational constraints while minimising transportation cost.

This project develops a comparative experimental framework for two established vehicle-routing formulations: the **Capacitated Vehicle Routing Problem (CVRP)** and the **Vehicle Routing Problem with Time Windows (VRPTW)**.

The framework brings together multiple optimization paradigms within a common Python-based implementation, including constructive heuristics, local search, constraint programming, population-based metaheuristics, neural combinatorial optimization, and reinforcement learning.

Eight principal solver approaches are investigated:

1. Greedy Nearest Neighbour
2. Greedy + 2-opt
3. Google OR-Tools
4. Genetic Algorithm
5. Tabu Search
6. Ant Colony Optimization
7. Pointer Network
8. Proximal Policy Optimization (PPO), including PPO + 2-opt refinement

The experiments use benchmark instances from CVRPLIB XML100 and the Homberger VRPTW collection. The implementation includes benchmark loaders, distance-matrix construction, solver-specific modules, neural-model training, reinforcement-learning environments, result aggregation, and route visualisation.

The evaluated CVRP experiments show that OR-Tools achieves the lowest mean distance among the complete solutions in the four-instance comparison, outperforming the Greedy + 2-opt reference by approximately 2.7%. The learning-based implementations provide an additional experimental investigation into neural route construction and policy-based optimization, including the challenges of satisfying complete customer-coverage constraints.

The repository is intended as an implementation and comparative experimentation platform for studying classical and learning-based methods for vehicle-routing problems.

---

## Research Overview

| Attribute | Description |
|---|---|
| Research domain | Combinatorial Optimization |
| Application area | Transportation and Supply-Chain Logistics |
| Primary problems | CVRP and VRPTW |
| Classical methods | Greedy, 2-opt, OR-Tools |
| Metaheuristics | Genetic Algorithm, Tabu Search, ACO |
| Neural optimization | Pointer Network |
| Reinforcement learning | PPO |
| Hybrid approach | PPO + 2-opt |
| Programming language | Python |
| Deep-learning framework | PyTorch |
| Optimization framework | Google OR-Tools |
| RL framework | Stable-Baselines3 and Gymnasium |
| Benchmark sources | CVRPLIB XML100 and Homberger |

---

## 1. Research Problems

### 1.1 Capacitated Vehicle Routing Problem (CVRP)

The CVRP considers a central depot, a set of geographically distributed customers, and a fleet of vehicles with limited carrying capacity.

Each customer has a demand that must be fulfilled by exactly one vehicle. Every vehicle begins and ends its route at the depot.

The objective is to minimise the total distance travelled while satisfying customer-coverage and vehicle-capacity constraints.

Let:

- \(V\) denote the set of nodes, including the depot.
- \(K\) denote the vehicle set.
- \(d_{ij}\) denote the distance between nodes \(i\) and \(j\).
- \(q_i\) denote customer demand.
- \(Q\) denote vehicle capacity.
- \(x_{ijk}\) indicate whether vehicle \(k\) travels from node \(i\) to node \(j\).

The routing objective is:

\[
\min \sum_{k\in K}\sum_{i\in V}\sum_{j\in V}
d_{ij}x_{ijk}
\]

Subject to customer coverage:

\[
\sum_{k\in K}\sum_{j\in V}x_{ijk}=1
\qquad \forall i\in V\setminus\{0\}
\]

Vehicle-capacity constraints:

\[
\sum_{i\in V\setminus\{0\}}q_i
\sum_{j\in V}x_{ijk}\leq Q
\qquad \forall k\in K
\]

And route continuity, depot, and subtour-elimination requirements.

### 1.2 Vehicle Routing Problem with Time Windows (VRPTW)

VRPTW extends the routing problem by incorporating customer-specific service windows.

Each customer is associated with:

- Demand.
- Earliest permitted service time.
- Latest permitted service time.
- Service duration.

The objective remains to construct efficient routes while respecting vehicle capacity and temporal constraints.

For customer \(i\), the service-start time \(t_i\) must satisfy:

\[
a_i\leq t_i\leq b_i
\]

where \(a_i\) and \(b_i\) represent the earliest and latest service times.

The implementation uses a time dimension in the OR-Tools VRPTW solver to represent these temporal restrictions.

---

## 2. Research Methodology

The project investigates several optimization paradigms through separate solver implementations.

### 2.1 Classical constructive optimization

**Greedy Nearest Neighbour**

The algorithm starts at the depot and repeatedly selects the nearest unvisited customer whose demand can be accommodated by the remaining vehicle capacity.

A vehicle returns to the depot when no further customer can be added to its current route.

**2-opt Local Search**

The 2-opt algorithm improves a constructed route by reversing selected route segments and evaluating the resulting distance.

For a route segment containing edges \((i,j)\) and \((k,l)\), a 2-opt move replaces them with \((i,k)\) and \((j,l)\).

The procedure accepts distance-reducing moves until no further improvement is found.

### 2.2 Constraint-based optimization

**Google OR-Tools**

The OR-Tools implementation uses:

- RoutingIndexManager.
- RoutingModel.
- Distance-transit callbacks.
- Vehicle-capacity dimensions.
- Time-window dimensions for VRPTW.
- Path Cheapest Arc initialisation.
- Guided Local Search.

The saved experiment configuration uses a 30-second CVRP search budget and a 60-second VRPTW search budget.

### 2.3 Population-based metaheuristics

Three population- or neighbourhood-based optimization strategies are implemented.

| Algorithm | Core mechanism | Implementation |
|---|---|---|
| Genetic Algorithm | Selection, crossover, mutation, elitism | Permutation-based customer ordering |
| Tabu Search | Neighbourhood exploration and tabu memory | Swap, insertion, reversal |
| Ant Colony Optimization | Pheromone-guided probabilistic construction | Pheromone and distance heuristics |

**Genetic Algorithm**

The implementation uses permutation-based customer ordering, order crossover, mutation, tournament selection, and elitism.

**Tabu Search**

Candidate solutions are generated through swap, insertion, and reversal operations. A tabu list helps regulate repeated exploration of recently visited moves.

**Ant Colony Optimization**

Artificial ants construct customer sequences using pheromone information and inverse-distance heuristics. Pheromone evaporation and reinforcement guide subsequent iterations.

### 2.4 Neural combinatorial optimization

**Pointer Network**

The project implements a sequence-to-sequence Pointer Network with:

- LSTM encoder.
- Recurrent decoder.
- Attention-based pointer mechanism.
- Visited-node masking.
- Policy-gradient training using REINFORCE.

The network is trained on randomly generated Euclidean routing instances and subsequently evaluated on selected CVRP coordinates.

The current architecture predicts a single customer sequence rather than a complete capacity-constrained multi-vehicle routing solution.

### 2.5 Reinforcement learning

**Proximal Policy Optimization (PPO)**

A custom Gymnasium environment represents the CVRP as a sequential decision-making problem.

The state includes:

- Current vehicle position.
- Remaining vehicle capacity.
- Customer visitation indicators.

The action represents the next node selected by the agent, with the depot representing a return action.

The reward is based on negative travel distance, with penalties for invalid actions.

PPO is implemented using Stable-Baselines3 with an MLP policy.

### 2.6 Hybrid optimization

**PPO + 2-opt**

The hybrid approach combines learned route construction and local-search refinement.

The workflow is:

1. Train or load the PPO policy.
2. Generate candidate routes using the learned policy.
3. Select a candidate based on its reported distance.
4. Apply 2-opt to individual routes.
5. Calculate the refined route distance and execution time.

This experiment investigates the integration of reinforcement learning and classical local search within a common routing pipeline.

---

## 3. System Architecture

The framework follows a modular architecture that separates benchmark processing, solver implementations, experiment execution, and result analysis.

```mermaid
flowchart TD
    A["Benchmark Instances"] --> B["Data Loading"]
    B --> C["Distance Matrix and Problem Representation"]

    C --> D["Classical Optimization"]
    C --> E["Metaheuristic Optimization"]
    C --> F["Neural Optimization"]
    C --> G["Reinforcement Learning"]

    D --> D1["Greedy and 2-opt"]
    D --> D2["Google OR-Tools"]

    E --> E1["Genetic Algorithm"]
    E --> E2["Tabu Search"]
    E --> E3["Ant Colony Optimization"]

    F --> F1["Pointer Network"]

    G --> G1["PPO Environment"]
    G1 --> G2["PPO Agent"]
    G2 --> G3["PPO + 2-opt"]

    D1 --> H["Experimental Evaluation"]
    D2 --> H
    E1 --> H
    E2 --> H
    E3 --> H
    F1 --> H
    G2 --> H
    G3 --> H

    H --> I["Result Tables"]
    H --> J["Route Visualizations"]
    H --> K["Comparative Analysis"]
```

### Experimental workflow

```mermaid
flowchart LR
    A["Load Instance"] --> B["Construct Distance Matrix"]
    B --> C["Execute Solver"]
    C --> D["Extract Routes"]
    D --> E["Calculate Distance"]
    E --> F["Record Runtime and Vehicles"]
    F --> G["Generate Tables and Figures"]
```

---

## 4. Benchmark Datasets

The framework uses two established benchmark collections.

### 4.1 CVRPLIB XML100

Source: [CVRPLIB XML100 benchmark collection](https://galgos.inf.puc-rio.br/cvrplib/en/xml100)

The experimental sample contains five 100-customer instances:

| Instance | Problem | Customers |
|---|---|---:|
| XML100_1111_01 | CVRP | 100 |
| XML100_1111_02 | CVRP | 100 |
| XML100_1111_03 | CVRP | 100 |
| XML100_1111_04 | CVRP | 100 |
| XML100_1111_05 | CVRP | 100 |

The five selected files belong to the same XML100 instance group.

For four instances, the vehicle capacity is 4. For instance 04, it is 3. Since each customer has unit demand, the minimum number of routes is 25 for capacity-4 instances and 34 for the capacity-3 instance.

### 4.2 Homberger VRPTW

Source: Homberger and Gehring (1999).

The experimental sample contains:

| Instance | Problem | Customers |
|---|---|---:|
| C1_10_1 | VRPTW | 1,000 |
| C1_10_2 | VRPTW | 1,000 |
| C1_10_10 | VRPTW | 1,000 |

The instances provide customer coordinates, demands, service times, and time-window information.

---

## 5. Experimental Results

### 5.1 CVRP comparative evaluation

The following table presents the mean distance across the four instances for which OR-Tools returned a solution. The comparison includes methods that returned complete solutions in the saved experiment.

| Method | Mean Distance | Relative Difference |
|---|---:|---:|
| **OR-Tools** | **32,293** | **−2.7%** |
| Greedy + 2-opt | 33,178 | Reference |
| Greedy | 33,559 | +1.1% |
| Ant Colony Optimization | 34,186 | +3.0% |
| Tabu Search | 38,717 | +16.7% |
| Genetic Algorithm | 48,242 | +45.4% |

**Principal observation:** OR-Tools achieves the lowest mean distance among the evaluated complete solutions, with an approximately 2.7% reduction relative to Greedy + 2-opt.

The classical baseline also provides a useful reference for evaluating the metaheuristic implementations.

### 5.2 Learning-based experimental observations

The neural and reinforcement-learning experiments explore alternative approaches to sequential route construction.

| Approach | Experimental observation |
|---|---|
| Pointer Network | Produces a single customer tour without vehicle-capacity enforcement |
| PPO | Saved rollouts do not achieve complete customer coverage |
| PPO + 2-opt | Local refinement reduces reported route distance, but complete customer coverage is not achieved |

The reported learning-based route distances are therefore presented separately from the complete feasible CVRP comparison.

This distinction is important because a shorter route that leaves customers unserved is not a valid solution to the complete CVRP.

### 5.3 VRPTW experimental observations

The VRPTW experiment evaluates three 1,000-customer instances.

The saved mean-distance outputs are:

| Method | Mean Distance |
|---|---:|
| Greedy | 43,771 |
| Greedy + 2-opt | 43,261 |
| Ant Colony Optimization | 46,960 |
| OR-Tools | 48,799 |
| Tabu Search | 247,730 |
| Genetic Algorithm | 256,616 |

OR-Tools explicitly models time-window constraints in this implementation. The other listed methods do not consistently enforce equivalent temporal feasibility.

Consequently, these values describe the outputs of the respective implementations, not a directly comparable ranking of time-window-feasible solutions.

---

## 6. Visual Experimental Evidence

The repository contains generated route plots, solver-comparison visualisations, and neural-training outputs.

### 6.1 Classical route construction

The following figures are generated by the baseline experiment script.

<p align="center">
  <img src="results/figs/cvrp_greedy_routes.png" width="48%" alt="CVRP greedy route visualisation"/>
  <img src="results/figs/cvrp_2opt_routes.png" width="48%" alt="CVRP greedy plus 2-opt route visualisation"/>
</p>

*Greedy construction and 2-opt route refinement.*

### 6.2 Neural routing and training

<p align="center">
  <img src="results/figs/pointer_net_training.png" width="75%" alt="Pointer Network training curve"/>
</p>

*Pointer Network training history generated during the neural routing experiment.*

### 6.3 Hybrid route construction

The hybrid experiment generates per-instance route comparisons.

<p align="center">
  <img src="results/figs/XML100_1111_01_hybrid.png" width="75%" alt="PPO and hybrid route comparison for XML100 instance 01"/>
</p>

*Illustrative PPO and PPO + 2-opt route comparison.*

### 6.4 Comparative experiment outputs

The experiment aggregation script generates a consolidated comparison plot and a hybrid improvement plot.

<p align="center">
  <img src="results/figs/phase2_comparison.png" width="85%" alt="Comparative solver results"/>
</p>

<p align="center">
  <img src="results/figs/hybrid_improvement.png" width="75%" alt="PPO and 2-opt reported improvement"/>
</p>

The hybrid improvement plot is retained as an implementation output, not as evidence of improvement in feasible CVRP solution quality, because the underlying PPO routes do not consistently cover every customer.

---

## 7. Implementation Contributions

The main technical contributions of the project are:

**1. Modular solver framework**

Separate implementations of classical, constraint-based, metaheuristic, neural, and reinforcement-learning approaches.

**2. Benchmark processing**

Dedicated loaders for CVRPLIB `.vrp` instances and Homberger text-format instances.

**3. Distance-matrix construction**

Euclidean distance computation from customer coordinates to support route-cost evaluation.

**4. Classical optimization baselines**

Capacity-aware greedy construction and iterative 2-opt local search.

**5. Constraint-based routing**

Google OR-Tools implementations incorporating capacity and, for VRPTW, time dimensions.

**6. Metaheuristic implementations**

Genetic Algorithm, Tabu Search, and Ant Colony Optimization with distinct search mechanisms.

**7. Neural routing architecture**

An LSTM encoder-decoder Pointer Network with attention-based node selection.

**8. Reinforcement-learning environment**

A custom Gymnasium environment connected to a Stable-Baselines3 PPO agent.

**9. Hybrid optimization**

An experimental pipeline integrating PPO route construction with 2-opt local refinement.

**10. Experimental reporting**

CSV-based result aggregation, route visualisation, model-training outputs, and comparative plots.

---

## 8. Repository Structure

```text
Vehicle-Routing-A-Benchmark-of-Classical-Metaheuristic-and-Learning-Based-Solvers/
│
├── src/
│   ├── vrp_data_loader.py
│   ├── vrp_baseline.py
│   ├── vrp_ortools.py
│   ├── vrp_genetic.py
│   ├── vrp_tabu.py
│   ├── vrp_aco.py
│   ├── vrp_pointer_net.py
│   ├── vrp_rl_env.py
│   ├── vrp_rl_agent.py
│   ├── vrp_hybrid.py
│   └── vrp_compare.py
│
├── XML/
│   └── CVRPLIB benchmark instances
│
├── homberger_1000_customer_instances/
│   └── Homberger VRPTW instances
│
├── results/
│   ├── figs/
│   ├── model_scores/
│   ├── models/
│   └── audit/
│
├── README.md
├── requirements.txt
└── LICENSE
```

The source directory separates the principal algorithms into individual modules, while the results directory stores experiment outputs, visualisations, and model artefacts.

---

## 9. Technology Stack

| Technology | Application |
|---|---|
| Python | Core implementation |
| NumPy | Numerical operations and distance calculations |
| Pandas | Benchmark processing and experiment result aggregation |
| Matplotlib | Route and performance visualisation |
| Google OR-Tools | Constraint-based routing |
| PyTorch | Pointer Network |
| Stable-Baselines3 | PPO implementation |
| Gymnasium | Reinforcement-learning environment |

---

## 10. Reproducibility

### Environment setup

```bash
git clone https://github.com/theshashi001/Vehicle-Routing-A-Benchmark-of-Classical-Metaheuristic-and-Learning-Based-Solvers.git

cd Vehicle-Routing-A-Benchmark-of-Classical-Metaheuristic-and-Learning-Based-Solvers

python -m venv .venv
```

Activate the environment:

**macOS / Linux**

```bash
source .venv/bin/activate
```

**Windows**

```bash
.venv\Scripts\activate
```

Install the project dependencies:

```bash
pip install -r requirements.txt
```

### Experiment execution

The principal experiment modules are located under `src/`:

```bash
python vrp_baseline.py
python vrp_ortools.py
python vrp_genetic.py
python vrp_tabu.py
python vrp_aco.py
python vrp_pointer_net.py
python vrp_rl_agent.py
python vrp_hybrid.py
python vrp_compare.py
```

Run these commands from the source directory after configuring the benchmark and output paths used by the scripts.

The repository includes saved CSV results and figures from the completed experiments. Re-running stochastic learning and metaheuristic experiments may produce different outputs because random seeds are not standardised across all implementations.

---

## 11. Research Scope and Future Research

The project establishes an implementation and experimental foundation for comparative vehicle-routing optimization.

Potential research extensions include:

- Evaluating a broader, stratified sample of CVRPLIB instances.
- Comparing solutions against published optimal and best-known values.
- Standardising computational budgets across optimization methods.
- Introducing repeated-seed experiments and statistical uncertainty analysis.
- Developing capacity-aware neural combinatorial optimization.
- Improving reinforcement-learning action masking and complete-route feasibility.
- Investigating generalisation across different customer distributions and problem sizes.
- Extending hybrid learning and local-search strategies.

These directions offer opportunities to investigate the relationship between solution quality, computational efficiency, feasibility, and generalisation across routing problem families.

---

## 12. References

1. Queiroga, E., Sadykov, R., Uchoa, E., & Vidal, T. (2021). *10,000 optimal CVRP solutions for testing machine learning based heuristics*. [arXiv:2109.13983](https://arxiv.org/abs/2109.13983).
2. Homberger, J., & Gehring, H. (1999). Two evolutionary metaheuristics for the vehicle routing problem with time windows. *INFOR*, 37(3).
3. Vinyals, O., Fortunato, M., & Jaitly, N. (2015). Pointer Networks. *Advances in Neural Information Processing Systems*.
4. Kool, W., van Hoof, H., & Welling, M. (2019). Attention, Learn to Solve Routing Problems! *International Conference on Learning Representations*.
5. Schulman, J., et al. (2017). Proximal Policy Optimization Algorithms. [arXiv:1707.06347](https://arxiv.org/abs/1707.06347).
6. [Google OR-Tools Documentation](https://developers.google.com/optimization).
7. [CVRPLIB](https://galgos.inf.puc-rio.br/cvrplib/en/xml100).

---

## Author

**Shashi Tiwari**  
B.Tech, Computer Science and Engineering, 2026

GitHub: [@theshashi001](https://github.com/theshashi001)


---

<p align="center">
  *Investigating the intersection of combinatorial optimization, intelligent decision-making, and learning-based algorithms for transportation and supply-chain systems.*
</p>

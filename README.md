# MAB-VEC: Multi-Armed Bandit-Based Vehicular Edge Computing

A Python and SUMO-based simulation framework for intelligent Roadside Unit (RSU) selection in Vehicular Edge Computing (VEC) using the Upper Confidence Bound Multi-Armed Bandit (UCB-MAB) algorithm.

The project investigates adaptive RSU selection for vehicular task offloading, considering transmission delay, computation delay, queueing delay, and task deadline constraints. It evaluates the proposed UCB-MAB approach against MIN-DELAY and RANDOM baseline strategies.

## 1. Project Overview

Vehicular Edge Computing enables vehicles to offload computationally intensive tasks to nearby Roadside Units (RSUs), reducing the burden on onboard computing resources.

However, selecting an appropriate RSU is challenging because of changing vehicle mobility, RSU availability, computational workloads, and network conditions.

This project implements a Multi-Armed Bandit-based decision-making approach to support adaptive RSU selection in a simulated vehicular environment.

**Key objectives:**
- Develop an adaptive RSU selection mechanism using UCB-MAB.
- Model transmission, computation, and queueing delays.
- Evaluate task execution performance under different RSU selection strategies.
- Investigate algorithm convergence and learning behavior.
- Analyze performance across multiple random seeds and workload conditions.
- Perform statistical comparisons between the evaluated strategies.

## 2. System Architecture

The framework integrates vehicular mobility simulation with an edge-computing task management model.

**Main components:**

1. **SUMO Mobility Simulation:** Simulates vehicle movement and traffic scenarios.
2. **RSU Infrastructure:** Models multiple RSUs with defined coverage, computing capacity, and communication bandwidth.
3. **Task Generation:** Generates computational tasks with data size, CPU-cycle requirements, and deadlines.
4. **Delay Estimation:** Calculates transmission, computation, and queueing delays.
5. **RSU Selection:** Selects an appropriate RSU using UCB-MAB or baseline strategies.
6. **Performance Evaluation:** Measures delay, reward, deadline performance, convergence, and statistical results.

## 3. Algorithms and Baselines

The project evaluates three RSU selection strategies:

| Strategy | Description |
|---|---|
| UCB-MAB | Adaptive RSU selection using the Upper Confidence Bound Multi-Armed Bandit algorithm. |
| MIN-DELAY | Selects the candidate RSU with the minimum estimated delay. |
| RANDOM | Selects a candidate RSU randomly. |

The UCB-MAB strategy balances exploration and exploitation to learn from previous RSU selection outcomes.

## 4. Delay Model

The total task execution delay is modeled as:

**Total Delay = Transmission Delay + Queueing Delay + Computation Delay**

Where:

- Transmission Delay represents the time required to transfer task data to an RSU.
- Queueing Delay represents the estimated waiting time caused by existing workloads.
- Computation Delay represents the time required by the RSU to execute the task.

The implementation considers RSU bandwidth, CPU capacity, and queued computational workloads.

## 5. Experimental Evaluation

The repository includes experiment scripts and previously generated results for:

- Multi-seed performance evaluation.
- UCB convergence analysis.
- Early-versus-final learning performance comparison.
- Workload-based performance evaluation.
- Statistical analysis and pairwise comparisons.
- Performance visualization.

**Evaluation metrics include:**

- Average task execution delay.
- Average reward.
- Deadline success rate.
- Deadline violation.
- RSU selection frequency.
- UCB learning and convergence behavior.

The `results/` directory contains exported experimental data, CSV summaries, Excel workbooks, and visualization figures.

## 6. Project Structure

```text
MAB_VEC/
│
├── src/
│   ├── main.py
│   ├── mab.py
│   ├── rsu.py
│   ├── task.py
│   ├── delay_model.py
│   ├── experiment.py
│   ├── multi_seed_experiment.py
│   ├── ucb_convergence_experiment.py
│   ├── workload_experiment.py
│   ├── statistical_analysis.py
│   ├── analyze_convergence.py
│   ├── plot_convergence.py
│   ├── plot_early_final.py
│   └── plot_overall_comparison.py
│
├── sumo/
│   ├── network.net.xml
│   ├── routes.rou.xml
│   ├── routes.rou.alt.xml
│   ├── trips.trips.xml
│   └── simulation.sumocfg
│
├── results/
│   ├── Experimental CSV Files
│   ├── Statistical Analysis
│   ├── Excel Workbooks
│   └── Performance Graphs
│
├── requirements.txt
├── .gitignore
├── README.md
└── overview.jpeg
```

## 7. Technologies Used

- **Programming Language:** Python
- **Traffic Simulation:** Eclipse SUMO
- **Simulation Interface:** TraCI
- **Algorithm:** Upper Confidence Bound Multi-Armed Bandit
- **Data Analysis:** Pandas, NumPy, SciPy
- **Visualization:** Matplotlib
- **Experimental Data:** CSV and Excel

## 8. Installation and Setup

### Prerequisites

- Python 3.10 or later.
- Eclipse SUMO.
- SUMO Python TraCI module.
- Git (optional).

### Step 1: Clone the repository

```bash
git clone https://github.com/annay16/MAB-VEC.git
cd MAB-VEC
```

### Step 2: Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**Windows:**
```bash
.venv\Scripts\activate
```

**Linux/macOS:**
```bash
source .venv/bin/activate
```

### Step 3: Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### Step 4: Install and configure SUMO

Install Eclipse SUMO separately and configure the `SUMO_HOME` environment variable.

Ensure that the SUMO executable and Python TraCI module are accessible.

**Important:** Update the SUMO installation path in the relevant Python scripts to match your local environment. The current main simulation script contains a Windows-specific SUMO path.

## 9. Running the Simulation

Navigate to the source directory:

```bash
cd src
```

Run the main simulation:

```bash
python main.py
```

Other experimental scripts include:

```bash
python experiment.py
python multi_seed_experiment.py
python ucb_convergence_experiment.py
python workload_experiment.py
python statistical_analysis.py
python analyze_convergence.py
```

Plotting scripts are also provided in the `src/` directory.

**Note:** Some analysis and plotting scripts depend on previously generated experimental result files. Check their configured input paths before execution.

## 10. Experimental Results

The `results/` directory provides experimental outputs and visualizations, including:

- Average delay comparison.
- Average reward comparison.
- Deadline success rate.
- Deadline violation analysis.
- UCB convergence plots.
- RSU selection frequency.
- Multi-seed statistical comparisons.
- Workload experiment results.

These files represent the experimental outputs included in the repository. Re-run the experiments to reproduce the results in your own environment.

## 11. Reproducibility

For reproducible experimentation:

- Record the Python and SUMO versions.
- Maintain consistent simulation configurations.
- Record the random seeds used in each experiment.
- Preserve the experimental parameters.
- Compare results using the same evaluation metrics.

## 12. Future Work

Potential extensions include:

- Deep Reinforcement Learning-based RSU selection.
- Contextual Multi-Armed Bandit approaches.
- Dynamic vehicle mobility and network conditions.
- Energy-aware task offloading.
- Federated learning for distributed edge intelligence.
- Scalability evaluation with larger vehicular networks.

## 13. License

No license has been assigned to this repository yet. A suitable open-source license should be added before allowing public reuse, modification, or redistribution.

## 14. Acknowledgment

This project explores the application of Multi-Armed Bandit learning for intelligent decision-making in Vehicular Edge Computing environments.

---

**Repository:** MAB-VEC  
**Domain:** Vehicular Edge Computing | Multi-Armed Bandits | Intelligent Task Offloading | Edge Computing

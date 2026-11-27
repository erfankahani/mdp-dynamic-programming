# Markov Decision Processes — Policy Iteration & Value Iteration

**Artificial Intelligence course · Homework 6 · Erfan Kahani**

Two projects that solve **Markov Decision Processes (MDPs)** with **dynamic programming**. Each part has its own notebook, explanations, experiments and results.

| Part | Problem | Algorithm | Highlights |
|---|---|---|---|
| [**01 — Gridworld**](01-gridworld-policy-iteration/) | Robot on a 4 × 4 grid: reach the goal and avoid the trap | **Policy Iteration** | Random vs. optimal agent, effect of γ and the step cost, convergence threshold θ |
| [**02 — Mars Rover**](02-mars-rover-value-iteration/) | Rover balancing science rewards against battery survival, with stochastic dust storms | **Value Iteration** | Bellman equations, myopic vs. far-sighted agents, reward shaping, robustness to model mismatch |

<p align="center">
  <img src="01-gridworld-policy-iteration/images/optimal_policy.png" width="45%">
  <img src="02-mars-rover-value-iteration/images/model_mismatch.png" width="50%">
</p>

## Repository Structure

```
├── 01-gridworld-policy-iteration/
│   ├── gridworld_policy_iteration.ipynb
│   ├── images/
│   └── README.md
├── 02-mars-rover-value-iteration/
│   ├── mars_rover_value_iteration.ipynb
│   ├── images/
│   └── README.md
├── requirements.txt
└── README.md
```

## Concepts Covered
- MDP formulation: states, actions, transition model, rewards and the discount factor γ
- The **Bellman expectation** and **Bellman optimality** equations
- **Policy Iteration** (policy evaluation followed by improvement) and **Value Iteration**
- Convergence: stopping threshold θ and the effect of γ on convergence speed
- Reward design: step costs, death penalties and reward shaping
- Robustness: planning with a wrong model, checked with Monte Carlo simulation

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook
```

Open either notebook and run all cells. Each part works on its own, and the results are reproducible because the random seeds are fixed.

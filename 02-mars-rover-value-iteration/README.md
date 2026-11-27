# Part 2 — Mars Rover MDP with Value Iteration

A solar-powered **Mars rover** must trade off **science** (Drill, Transmit) against **survival** (Harvest solar energy, which can fail because of dust storms). The mission is modeled as a **stochastic MDP** and solved with **Value Iteration**. The notebook then tests the discount factor, reward shaping and **robustness to a wrong model**.

📓 **Notebook:** [`mars_rover_value_iteration.ipynb`](mars_rover_value_iteration.ipynb)

## The MDP

| Element | Definition |
|---|---|
| States | Battery 0, 10, …, 100 %. **0 = rover dead** (terminal) |
| Harvest | +20 % battery with probability 1 − p_storm, otherwise nothing. Reward 0 |
| Drill | −30 % battery, reward **+10** |
| Transmit | −10 % battery, reward **+5** |
| Not enough battery | State doesn't change, reward **−1** |
| Defaults | p_storm = 0.2, γ = 0.9 |

The notebook also covers the theory: the **Bellman expectation vs. optimality equations** and a manual Q-value calculation, $Q(10, \text{Drill}) = 9.18$.

## Optimal policy (γ = 0.9)

| Battery % | 10 | 20 | 30 | 40 | 50–100 |
|---|---|---|---|---|---|
| **Action** | Harvest | Harvest | Harvest | Drill | Drill |

**Recharge at 30% or below, drill at 40% or above.** The rover never empties its battery.

![Convergence](images/convergence.png)

## Experiments

### Myopic (γ = 0.1) vs. far-sighted (γ = 0.99)

| Battery % | 10 | 20 | 30 | 40+ |
|---|---|---|---|---|
| Myopic | Transmit | Transmit | Drill | Drill |
| Far-sighted | Harvest | Harvest | Harvest | Drill |

Both agents Drill at 40%. At low battery, though, the **myopic rover drains itself to 0** for one last small reward, while the far-sighted rover recharges. A larger γ also makes convergence much slower:

![Gamma convergence](images/gamma_convergence.png)

### Reward shaping: −100 penalty for an empty battery

- **γ = 0.9:** the policy doesn't change. The rover was already safe.
- **γ = 0.1:** the myopic rover becomes safe. It Harvests at 10% and Transmits at 20–30%, and never dies.

Reward shaping helps most when the agent's horizon is short.

### Robustness: plan with 10% storms, run with 50% storms

| Discounted return from 100% battery | Value |
|---|---|
| Expected by the planner (storm 10%) | 51.36 |
| Actual, Monte Carlo over 1,000 runs (storm 50%) | 42.35 |
| Actual, exact policy evaluation | 42.33 |
| Best possible with the correct model | 43.90 |

![Model mismatch](images/model_mismatch.png)

The planner is **overconfident by about 18%**, but the policy itself holds up: it is only 1.57 below the best policy for the real world. **A policy can be robust while its value estimates are not.**

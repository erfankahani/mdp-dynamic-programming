# Part 1 — Gridworld MDP with Policy Iteration

A robot on a **4 × 4 grid** has to reach the **goal (+1)**, stay away from the **trap (−1)**, and pay a small **cost for every step**. The problem is modeled as a **Markov Decision Process** and solved with **Policy Iteration** (policy evaluation followed by greedy policy improvement, repeated).

📓 **Notebook:** [`gridworld_policy_iteration.ipynb`](gridworld_policy_iteration.ipynb)

## Environment

| | col 0 | col 1 | col 2 | col 3 |
|---|---|---|---|---|
| **row 0** | Start | | | 🏁 Goal **+1** |
| **row 1** | | | | 💀 Trap **−1** |
| **row 2** | | | | |
| **row 3** | | | | |

- **Actions:** Up / Down / Left / Right. Moves are deterministic, and a move into a wall leaves the robot in place.
- **Reward on entering a square:** +1 for the goal, −1 for the trap, and the step cost (−0.1) for any other square.
- **Discount factor:** γ = 0.99

## Optimal policy

![Optimal value function and policy](images/optimal_policy.png)

The agent takes the shortest path to the goal and **goes around the trap**: from the square under it, it moves left instead of up.

## Experiments

### Random vs. optimal agent (200 episodes, start at (0, 0))

| Agent | Avg. reward | Avg. steps | Success rate |
|---|---|---|---|
| Random | −2.98 | 29.3 | 41.5% |
| **Optimal (Policy Iteration)** | **0.80** | **3.0** | **100%** |

![Agent comparison](images/agent_comparison.png)

### Effect of the discount factor γ

![Gamma comparison](images/gamma_comparison.png)

With **γ = 0.1** the agent is **myopic**: the +1 reward is almost invisible from more than one or two squares away, so most values stay around −0.1.

### Effect of the step cost

![Step cost −2.0](images/step_cost.png)

With a step cost of **−2.0**, ending the episode in the trap (−1) is **cheaper than walking around it**, so the agent deliberately walks into the trap. When living costs too much, the best behavior is to finish as fast as possible.

### Convergence threshold θ

| θ | Evaluation sweeps (full PI) | Same optimal policy | Error when evaluating the random policy |
|---|---|---|---|
| 1e-1 | 59 | ✅ | 1.4 |
| 1e-2 | 271 | ✅ | 0.14 |
| 1e-4 | 729 | ✅ | 0.0013 |
| 1e-6 | 1187 | ✅ | 0.000014 |

A smaller θ means more accurate values but more computation. The greedy policy is robust even when θ is rough.

## Key ideas
- **Policy Evaluation** uses the Bellman *expectation* equation. **Policy Improvement** makes the policy greedy with respect to $V^\pi$.
- Terminal squares have $V = 0$, because their reward is collected when the robot enters them.

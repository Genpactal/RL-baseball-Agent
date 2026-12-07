# Laboratory 2 — REINFORCE and DQN

**Environment:** CartPole-v1  |  **Seeds:** 42, 123, 2026  |  **Runtime:** Python 3.14.7, PyTorch 2.15.0+cpu, Gymnasium 1.4.0, NumPy 2.5.4, Matplotlib 3.11.2

## Results

Each value below is the mean episode return over that seed’s final 20 training episodes. The across-seed mean is the arithmetic mean of the three per-seed means.

| Seed | REINFORCE | DQN |
|---:|---:|---:|
| 42 | 56.85 | 247.80 |
| 123 | 93.60 | 390.30 |
| 2026 | 219.10 | 421.10 |
| **Mean across seeds** | **123.18** | **353.07** |

![Episode returns and 20-episode rolling means for REINFORCE and DQN](RL_Lab_2_training_curves.png)

*Faint lines show individual episode returns; solid lines show the 20-episode rolling mean. CartPole-v1 caps an episode at 500 steps.*

## Analysis

DQN had the higher final-20 mean in all three seeds. Its three-seed mean was 353.07, compared with 123.18 for REINFORCE, a difference of about 230 points. DQN’s seed results ranged from 247.80 to 421.10, while REINFORCE ranged from 56.85 to 219.10. The DQN results indicate that replayed one-step updates and a target network learned a stronger balancing policy in these runs. They do not establish that DQN is always better: there are only three seeds, and the results depend on initialization and exploration.

REINFORCE showed a wider relative spread and lower final means. Its stochastic policy samples actions and applies episode-level discounted returns after an episode ends. This makes its update a Monte Carlo estimate with higher variance: a whole trajectory’s outcome affects the action log probabilities along that trajectory. DQN instead learns action values from mini-batches of stored transitions. Its target uses the reward plus discounted next-state value, except at termination where the target is just the immediate reward. Replay reuses past transitions, and periodic target-network copies stabilize those learning targets.

The graph should be read as a learning trace, not only as a final score. Individual returns vary because actions are exploratory and training is stochastic; the rolling mean makes the broad trend easier to see. The 500-step environment limit also means scores near 500 are ceiling-limited, so differences among strong runs are compressed. These experiments used the handout’s 250 REINFORCE and 350 DQN episodes per seed, with γ=0.99. No hyperparameter tuning or separate evaluation episodes were used, so final-20 training returns are not an unbiased estimate of final policy performance.

## Reflection

- The REINFORCE network outputs action probabilities; the DQN network outputs two Q-values.
- REINFORCE uses a complete episode’s discounted returns. DQN bootstraps from a next-state value.
- DQN uses replay memory and a target network; REINFORCE does not.
- A terminal DQN transition is masked from bootstrapping, leaving the immediate reward as its target.

The notebook with implementations, assertions, training code, versions, results, and plots is [RL_Lab_2.ipynb](RL_Lab_2.ipynb).

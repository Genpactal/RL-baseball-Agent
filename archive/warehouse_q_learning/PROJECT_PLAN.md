# Preliminary project plan

## Topic proposal for the next lecture

I propose a warehouse delivery simulation in which a robot learns to collect a package and return to a depot. I will use tabular Q-learning and compare it with a random policy, a shortest-distance planner, and a cost-aware planner. I will evaluate five independently trained agents and show their behavior in an animated grid. My analysis will examine delivery success, route efficiency, and whether the learned policy avoids a costly floor zone when doing so is worthwhile.

Individual project: Ospanov Dayan, student ID 23B030308 (from the existing repository README). No other student collaborators.

## Environment specification

Initial scope: a fixed 8 by 8 grid with shelves, one depot, one package location, and a marked floor zone. Finalize and save the exact map before the main experiment. The package and depot must be reachable, and the layout must offer both a shorter costly route and a longer lower-cost route.

| Component | Proposed definition |
| --- | --- |
| State | `(row, column, carrying_package)`; at most 128 combinations before excluding shelves and terminal states |
| Actions | Up, down, left, right |
| Transitions | Deterministic movement; walls and shelves leave the robot in place; entering the package cell automatically picks it up |
| Step reward | -1 for every action |
| Collision penalty | Additional -4 for an invalid move |
| Floor-zone penalty | Additional cost on each valid entry into a marked cell; default 5 |
| Delivery reward | Additional +50 when the robot enters the depot carrying the package |
| Termination | Successful delivery |
| Truncation | Stop collection after 200 actions without delivery |
| Reset | Robot at depot, package at its saved location, not carrying |

Rewards are additive. Pickup happens before the delivery condition is checked; the depot and package occupy different cells. Keep the initial environment deterministic to isolate learning and avoid unnecessary complexity.

Use position plus carrying status so future transitions and rewards depend on the current state and action. Treat the time limit as an external truncation, rather than a terminal delivery state. The initial depot state is not a successful delivery.

## Algorithm

Use tabular Q-learning with epsilon-greedy exploration:

`Q(s,a) <- Q(s,a) + alpha * [r + gamma * max_a' Q(s',a') - Q(s,a)]`

On successful delivery, the target is just `r`; do not bootstrap from a terminal state. On an external time-limit truncation, bootstrap from the observed next state. Reset the environment before collecting another episode. Explain this distinction in the report.

Provisional settings: zero-initialized Q table, learning rate 0.1, discount 0.99, and epsilon decreasing linearly from 1.0 to 0.05 over the first 80% of training. Start with 10,000 episodes per seed and log progress every 250 episodes. Pilot runs may change this budget before the main configuration is frozen. Evaluation uses epsilon 0 and a documented action tie-breaking rule.

## Baselines

1. **Uniform random policy:** a basic learning sanity check.
2. **Shortest-distance planner:** breadth-first search to the package, then the depot; respects shelves but ignores the extra floor cost. This tests whether the agent improves on a sensible distance-only strategy.
3. **Cost-aware planner:** Dijkstra's algorithm on `(row, column, carrying_package)` with the same movement and floor costs. This provides a reference for minimum undiscounted route cost. It is not necessarily the exact optimum for the discounted Q-learning objective, so label it accurately.

Fix each planner's tie-breaking order and save its routes. Run all policies under the same environment and termination rules. Do not assume Q-learning will beat the cost-aware planner.

## Experiments and saved evidence

- Main experiment: independent training seeds **42, 123, 456, 789, 2026**. Each starts from a new Q table and independent random generator state. Never select only the best seed.
- Record episode return, episode length, delivery success, collisions, and floor-zone entries during training.
- Evaluate each final greedy policy from the fixed depot. In this deterministic environment, one rollout per trained seed is sufficient; repeated identical rollouts do not provide independent evidence.
- Report all five seed outcomes and mean plus sample standard deviation across training seeds. A deterministic planner has a fixed result; repeated executions must not be presented as variability.
- Include training return curves, a final comparison table, and example route plots with package, depot, shelves, and floor zone labeled. Identify which seed each example uses.
- Secondary experiment, if time permits: repeat training with floor costs 0, 2, 5, and 10, using the same five seed identifiers per setting. Examine when the preferred route changes. Keep this separate from the main result.
- Save configuration, dependency versions, seed identifiers, per-episode logs, per-seed evaluation, Q tables, and figures. Measure runtime and record the machine/software setup.

Run a small pilot to validate feasibility and rewards. Freeze the main map, hyperparameters, training budget, and evaluation protocol before running all five seeds. Disclose pilot-driven changes. Report poor or inconclusive results honestly.

## Implemented structure

```text
warehouse_q_learning.ipynb  all implementation, checks, experiments, discussion, and demo
requirements.txt   pinned notebook dependencies
results/           configuration, logs, Q tables, evaluation tables
figures/           learning curves and route comparisons
demo/              standalone interactive HTML demonstration
```

The user requested one notebook, so the earlier proposed multi-file implementation was replaced by this structure. Run the notebook top to bottom; see the README. A separate final report export and backup screen recording remain submission tasks. The optional floor-cost sweep has not been performed.

## Correctness checks

- Robot cannot move through shelves or beyond the map.
- Pickup changes carrying status exactly once per episode.
- Visiting the depot without the package does not terminate.
- Delivery terminates and awards the bonus once.
- Reward calculations match valid moves, collisions, and floor entries.
- A known transition produces the expected Q-learning update, including terminal handling.
- The saved map is reachable and baseline routes execute successfully.
- A small seeded run reproduces its Q table and metrics with the same software and configuration.

## Visual demonstration and defense

The notebook exports an HTML demo with policy switching, play/pause, reset, and single stepping. It shows robot carrying state, steps, return, floor entries, and delivery status. Open the exported demo for presentation without running training.

For the individual defense, I should explain the state representation, reward tradeoff, Q update, exploration schedule, planner comparison, independent seeds, and limitations. Prepare a short recording of this flow as a backup.

## Limitations

The fixed small map and deterministic movements simplify the task. Performance on this map does not establish generalization to new layouts or real robots. The carrying bit increases the state space, and larger maps would make tabular learning less practical. Reward design and discounting can affect learned routes. Potential extensions include randomized starts, stochastic movement, multiple packages, or evaluating a second algorithm, but these are outside the initial scope.

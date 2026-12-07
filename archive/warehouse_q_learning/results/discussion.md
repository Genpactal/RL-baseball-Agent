### Observed results

Across five independently trained agents, greedy evaluation return was
**36.00 ± 0.00** (sample standard deviation).
Delivery success was **100.0%**, averaged across the five deterministic seed outcomes.
**5/5** agents matched the cost-aware planner's undiscounted return of **36**.
The distance-only planner returned **20** in **10** steps,
while the cost-aware planner used **14** steps and avoided costly floor entries.
This comparison measures whether extra travel can be justified by lower floor cost.
The measured training/evaluation runtime on this machine was **26.96 seconds**.

The table includes every seed, including any failed or suboptimal policies. These results apply to the saved
map, reward function, training budget, and fixed starting point. They do not demonstrate generalization.

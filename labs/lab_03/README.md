# Laboratory 3 — Improving DQN

**Target networks, Double DQN, and prioritized replay**

**Runtime:** Python 3.14.7 · PyTorch 2.15.0+cpu · NumPy 2.5.4

**Simulation:** 3,000 samples; γ = 0.9; two actions with true Q = 5 and independent Gaussian estimation noise (σ = 1.5).

## Results

For reward 1, online next-state values [8, 6], and target values [5, 9], standard DQN returns **9.1** because it takes the maximum target value. Double DQN selects action 0 using the online values and evaluates it with target value 5, giving **5.5**. Both targets are **1.0** for a terminal transition because future value is masked.

With old target parameters [0, 2], online parameters [10, 6], and τ = 0.1, hard synchronization gives [10, 6] and soft synchronization gives [1, 2.4]. For priorities [1, 2, 3], α = 0 gives uniform probabilities [0.333, 0.333, 0.333]; α = 1 gives [0.167, 0.333, 0.500]. At α = 1 and β = 0.5, normalized importance weights are [1.000, 0.707, 0.577]. Transition 3 is sampled most often and receives the smallest correction weight.

![Histogram comparison of standard DQN and Double DQN targets](RL_Lab_3_target_distributions.png)

*The dashed line marks the true discounted value, γQ = 4.5.*

## Analysis

In the noisy-value simulation, the standard DQN mean target was **5.2587**, above the true discounted value of 4.5. Taking the maximum favors whichever estimate has the largest positive noise, so this positive bias is expected. Double DQN’s mean was **4.4856**, close to 4.5: its action choice uses online noise while evaluation uses independent target noise, reducing the link between selection and overestimated evaluation. The small difference below 4.5 is sampling variation from a finite 3,000 draws, not evidence of systematic underestimation.

The other calculations illustrate the complementary roles of the improvements. A target network slows movement in the bootstrap values and can reduce feedback instability; hard copies change the target periodically, while soft updates move it gradually. Double DQN specifically reduces maximization bias. PER allocates more samples to larger-priority transitions and uses importance weights to counter the resulting sampling bias, at the cost of maintaining priorities and tuning α and β.

This is a controlled synthetic demonstration, not a CartPole benchmark: it has no environment transitions, reward sequence, learned network, replay buffer, or optimizer. The figures show target estimates under a deliberately simple equal-value setup and should not be interpreted as evidence that a complete Double DQN agent will achieve a particular score. For a small task or baseline, ordinary DQN may be preferable when simpler implementation and fewer tuning choices matter more than reducing these additional sources of error.

The executed notebook includes the implementations, assertions, calculation outputs, simulation plot, and 195-word reflection: [RL_Lab_3_Completed.ipynb](RL_Lab_3_Completed.ipynb).

PDF report: [RL_Lab_3_Report.pdf](RL_Lab_3_Report.pdf).

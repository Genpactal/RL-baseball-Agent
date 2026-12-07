# Lunar Lander with PPO

Individual project: **Ospanov Dayan - 23B030308**.

All project implementation and experiments are in **`lunar_lander_ppo.ipynb`**. The main experiment uses **five independent training seeds: 42, 123, 456, 789, and 2026**. Models and experiment outputs are directly in this project; there is no separate `experiments` folder.

## Run

Open the notebook, select **Lunar Lander PPO (Python 3.13)**, restart the kernel, and Run All. Keep **`TRAIN = False`** to load the five supplied models and regenerate evaluation, figures, and the demo without retraining.

The correct interpreter on this machine is `lunar_lander_ppo/.venv/Scripts/python.exe`. The repository-root `.venv` is a different environment and lacks Box2D. If the named kernel is missing in VS Code, choose another Python environment and enter the correct interpreter path.

For a fresh installation, use **Python 3.13** and run these commands from this folder:

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -m ipykernel install --user --name lunar-lander-ppo --display-name "Lunar Lander PPO (Python 3.13)"
```

Use VS Code's Python/Jupyter extensions or your existing Jupyter installation. All code is in the notebook; no external dataset is needed. Set `TRAIN = True` to reproduce all five seeds from scratch. This overwrites the current models/logs; preserve a copy before changing settings. Training takes several minutes per seed, depending on hardware. Timings and software versions are saved in `results/`.

## Project contents

Share the clean `dist/lunar_lander_ppo.zip` from the repository root. The generated `dist/` folder is not committed. It excludes the local `.venv` installation and temporary worker files; dependencies can be recreated from `requirements.txt`. Keep the installed environment locally for running the notebook.

```text
lunar_lander_ppo.ipynb     complete implementation, experiments, report text, and demo
requirements.txt          pinned dependencies
models/                   five current PPO models and original 300k reference models
results/                  configuration, logs, episode results, tables, and versions
figures/results.png       five learning curves and final policy comparison
demo/ppo_demo.gif         predetermined PPO episode playback
```

Files prefixed `original_300k_` retain the earlier experiment for the before/after comparison. Its notebook snapshot is saved as `results/original_300k_notebook.ipynb`; the main notebook above is the current project. Current files use ordinary names such as `results/summary.csv`, `results/fresh_evaluation.csv`, and `models/ppo_seed_789.zip`.

## Experiments and reproducibility

1. Train five PPO agents independently and compare every final model with Gymnasium's heuristic and uniform random actions on the same 20 comparison reset seeds.
2. Compare the original 300k-step, three-seed PPO experiment with the revised 1m-step, five-seed experiment. The table explicitly records different training-seed counts. Because both budget and settings changed, this is not a controlled attribution to one hyperparameter.
3. Evaluate all five current agents and both baselines on 20 additional reset seeds per agent/baseline. These were reserved when the revised configuration was fixed, before its first evaluation. No checkpoints are selected using either set.

The original 20 comparison seeds informed the PPO revision and are no longer untouched test data. All five current seeds are retained, including any failures. The existing three improved models were reused without modification; seeds 789 and 2026 were added with identical frozen settings and fresh initialization. Included runs used independent single-threaded processes in two batches; the notebook reproduces training sequentially for simplicity. Reported per-seed elapsed times must not be added and described as parallel wall time.

PPO uses 16 environment copies, 1 million requested timesteps per seed (1,015,808 actual, rounded to full rollouts), gamma=0.999, GAE lambda=0.98, learning rate=0.0003, 1,024 rollout steps per environment, batch size 64, four update epochs, and entropy coefficient 0.01. Settings follow the [RL Zoo Lunar Lander configuration](https://github.com/DLR-RM/rl-baselines3-zoo/blob/master/hyperparams/ppo.yml). Gymnasium provides physics and the heuristic; Stable-Baselines3 implements PPO.

## Results

| Experiment | Training seeds | Mean return | Sample SD across seed means |
| --- | ---: | ---: | ---: |
| Original PPO, 300k steps | 3 | 8.5 | 99.3 |
| Current PPO, comparison reset seeds | 5 | 254.5 | 7.8 |
| Current PPO, additional reset seeds | 5 | 259.2 | 8.5 |

The heuristic's comparison mean return is 267.0; random actions average -223.0. Baseline variability is across test episodes, rather than training seeds, and is labeled separately in the notebook.

Across the 200 current PPO evaluation episodes, 200 came to rest, 199 scored at least 200, and 0 timed out. Coming to rest does not precisely identify landing inside the pad. These finite tests do not establish perfect reliability or generalization to wind or other environments. The per-seed tables and all raw episodes are included.

The notebook is executed and includes tables, plots, and an animated demo. Saved-model reloads reproduce all 280 comparison/additional evaluation rows exactly. The GIF uses the first training seed and a reset seed chosen in advance; change `DEMO_POLICY` to `Heuristic` to show the baseline. Rerun the demo cell from a saved model for a fresh simulation.

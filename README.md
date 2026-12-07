# Reinforcement Learning Coursework

**Ospanov Dayan | 23B030308 | CSCI3235**

The active Endterm and Final project is **Lunar Lander with PPO**. It includes one executed notebook, five independently trained models, baseline comparisons, saved results, plots, and an animated demonstration.

| Work | Location |
| --- | --- |
| Endterm / Final: Lunar Lander PPO | [Instructions](lunar_lander_ppo/README.md), [Notebook](lunar_lander_ppo/lunar_lander_ppo.ipynb) |
| Midterm: Baseball SARSA | [Instructions](baseball_sarsa/README.md), [Notebook](baseball_sarsa/baseball_agent.ipynb), [Report](baseball_sarsa/report.pdf) |
| Laboratory 2: REINFORCE and DQN | [Instructions and results](labs/lab_02/README.md), [Notebook](labs/lab_02/RL_Lab_2.ipynb) |
| Laboratory 3: Improving DQN | [Instructions and results](labs/lab_03/README.md), [Notebook](labs/lab_03/RL_Lab_3_Completed.ipynb), [Report](labs/lab_03/RL_Lab_3_Report.pdf) |
| Earlier warehouse project idea | [Archived project](archive/warehouse_q_learning/README.md) |

## Run the current project

Open `lunar_lander_ppo/lunar_lander_ppo.ipynb` and select **Lunar Lander PPO (Python 3.13)**. Keep `TRAIN = False` to use the saved five-seed models, then Run All. Installation and training instructions are in the [project README](lunar_lander_ppo/README.md).

Each project has its own dependencies. The root `requirements.txt` points to the active Lunar Lander project; the existing repository-root `.venv` is an older environment and is not its kernel.

## Layout

```text
lunar_lander_ppo/               active Endterm / Final project and experiment outputs
baseball_sarsa/                 midterm notebook, report, and dependencies
labs/                          numbered laboratory notebooks, figures, and reports
archive/warehouse_q_learning/  earlier project idea and saved results
dist/                          local submission ZIPs (not committed)
tmp/                           local tooling/runtime caches (not committed)
```

The local shareable package is `dist/lunar_lander_ppo.zip`; it excludes installed Python environments and caches. Models in project `models/` folders are intentionally versioned. Project notebooks and READMEs record their AI assistance and contribution details.

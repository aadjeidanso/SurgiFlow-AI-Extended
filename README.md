# SurgiFlow AI — Extended

> **About this repository.** This is my individual extension of
> [SurgiFlow AI](https://github.com/Shashankmore20/SurgiFlow-AI), a CS 5100 (Northeastern, Fall 2026)
> team project by Zaiba Amla, Shashank More and Emmanuel Adjei Danso, used here with the team's
> agreement under the MIT license. Everything up to tag `v1-team` is the team's work and results.
> Work after that tag (stress scenarios, reliability modelling, neural RL, real road travel times and
> the web dashboard) is my own. This is a research simulator with synthetic patients, not a clinical tool.

SurgiFlow simulates a day of planned and emergency surgery across a network of hospitals
(7 real Boston hospitals, synthetic patients) and compares methods for two decisions: which hospital
each emergency patient goes to, and in what order surgeries happen. The team's final results
(200 test days) are in [`docs/results.md`](docs/results.md).

## Setup

We use the course conda environment (Python 3.14).

```bash
conda create -n FAI python=3.14 -c conda-forge   # skip if you already have it
conda activate FAI
pip install -r requirements.txt
pip install -e .      # makes `import surgiflow` work everywhere
```

## Evaluate

Compare methods on the same seeded days:

```bash
python scripts/evaluate.py                        # all methods, 50 days, all CPU cores
python scripts/evaluate.py --seeds 200
python scripts/evaluate.py --methods fifo+nearest urgency+nearest
```

Prints a summary table and saves `results/eval_<timestamp>/` (per-day results, summary, head-to-head comparison, run info). Add new methods in `src/surgiflow/evaluation/methods.py`.

```bash
python scripts/verify.py        # audits every method on 50 Boston days; all checks pass, fingerprint hash 947d00e4fcc8ce9a
python scripts/make_results.py --run   # final table + figures (docs/results.md, docs/images/boston_*.png)
```

## Search methods (part 3)

```bash
python scripts/tune_search.py --config configs/base.json --days 12      # SA/GA settings (tuning days only)
python scripts/tune_replan.py --config configs/boston.json --days 20    # replanning settings (tuning days only)
python scripts/convergence.py --config configs/base.json --days 12      # SA vs GA figure -> results/figures/
python scripts/evaluate.py --config configs/boston.json --methods urgency+capacity sa+urgency+capacity ga+urgency+capacity --reference urgency+capacity
python scripts/evaluate.py --config configs/boston.json --methods urgency+capacity+transfer lookahead+urgency+transfer replan+capacity+transfer --reference urgency+capacity+transfer
```

## Demo

Replay a simulated day: ORs, ambulances, queues and beds, animated.

```bash
python scripts/demo.py                                   # interactive window
python scripts/demo.py --seed 12 --method urgency+nearest
python scripts/demo.py --save results/demo.gif           # export for slides (~2 min)
python scripts/demo.py --save results/demo.mp4           # or as a video (needs ffmpeg)
```

Controls: space = play/pause, right/left = faster/slower, home = restart, drag the slider to jump in time.

![SurgiFlow demo: one simulated day on the Boston network](docs/images/demo.gif)

_One full day on the Boston network (seed 1) under the best rule, urgency-first + capacity-aware + transfers._

<sub>Made with `python scripts/demo.py --config configs/boston.json --seed 1 --method urgency+capacity+transfer --save demo.gif`.</sub>

## Boston network

Real Boston hospitals and neighbourhoods, synthetic patients (details: `docs/boston_network.md`).

```bash
python scripts/build_boston_config.py                     # rebuild configs from data/boston/
python scripts/evaluate.py --config configs/boston.json
python scripts/demo.py --config configs/boston.json --seed 1 --method urgency+capacity
python scripts/compare_configs.py configs/boston.json configs/boston_with_carney.json
```

## Repository structure

```
configs/               simulation parameters (hospitals, ORs, beds, arrival rates)
src/surgiflow/sim/     simulator: hospitals, patients, events, environment
src/surgiflow/agents/  baselines, search (SA/GA), RL (Q-learning/SARSA)
src/surgiflow/evaluation/  metrics and plots
scripts/               entry points: experiments, training, cluster jobs
tests/                 tests
report/                LaTeX writeup
results/               experiment outputs (not committed)
```

## Workflow

- `main` holds working, tested code; new work goes on a branch (`feature/<name>`) and is merged with a pull request.
- Run `python -m pytest -q` before every merge; all tests must pass.
- Team results are frozen at tag `v1-team`; every new result is compared against it.
- To pull in later fixes from the team repository: `git fetch team && git merge team/main`.

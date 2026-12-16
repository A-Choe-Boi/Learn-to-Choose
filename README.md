# Learning to Choose
### A Reinforcement Learning Agent for Budget-Aware RL Algorithm Selection

You have 4,096 moves to teach an agent to cross a slippery lake. Do you give every move to one algorithm or try several and continue with the most promising one? This study compares Q-learning, SARSA, Expected SARSA and Monte Carlo control. Every trial uses part of the same training budget.

[Read the paper](Paper.pdf) · [Presentation notes](Presentation_Notes.md) · [Source](choose/) · [Tests](tests/)

## Run the assignment

Open a terminal in the folder containing this README. Use Python 3.12 with a virtual environment. On Windows PowerShell, use `py -3.12 -m venv .venv` and then `.\.venv\Scripts\Activate.ps1`. On macOS or Linux, use `python3.12 -m venv .venv` and then `source .venv/bin/activate`.

```sh
python -m pip install -r requirements.txt
python run_tests.py quick
```

Look for **Passed: quick**. This runs 11 unit tests, checks submitted scores, trains a small benchmark and exercises the demo. It takes seconds on the development machine. The smaller budget can produce a different recommendation from the full study.

| To do this | Run |
|---|---|
| Try the saved recommender | `python run_tests.py demo` |
| Check the implementation | `python run_tests.py unit` |
| Check saved results without training | `python run_tests.py audit` |
| Train a small example | `python run_tests.py smoke` |
| Reproduce the main experiment | `python run_tests.py core` |
| Compare pilot strategies at 4,096 moves | `python run_tests.py allocation` |
| Replay the lake and chain failure cases | `python run_tests.py failures` |
| Compare with LinUCB on 32 new configurations | `python run_tests.py literature` |
| Run all seven test suites | `python run_tests.py all --workers 2` |
| Inspect every saved file and optional experiment | `python run_tests.py expand` |

Try `cliff-4-0`, `8192` and `return` in the demo. The full suite can take several minutes. Use `--workers 1` on a small laptop. Each training job gets a unique folder under `runs/`. Failures return a nonzero exit code. GitHub Actions runs the quick check on Linux and Windows.

## What to review

- **Main comparison.** See [task definitions](choose/tasks.py), [algorithm updates](choose/bench.py), [selectors](choose/selection.py), [evaluation](choose/evaluation.py) and [seeded configurations](configs/). Compare raw returns within a task and normalized returns across tasks.
- **Trial costs.** [Allocation code](choose/follow_up.py) charges every trial against the budget. Fixed Monte Carlo led the three probing strategies at 4,096 moves. In the sparse-reward audit all four candidates earned zero reward in their first block on 140 of 160 task-and-seed pairs.
- **Published-method comparison.** The [LinUCB experiment](choose/literature_benchmark.py) uses the submitted comparison models and refits LinUCB. At 8,192 moves the balanced supervised ranker led on average across four development budgets. At 1,024 development outcomes the tuned one-arm selector and LinUCB scored 0.6087 and 0.6048. The paired interval included zero.
- **Tests.** The four test modules cover split integrity, budget accounting, feedback isolation, pilot elimination, bootstrap pairing, tie handling and instrumentation. Run them directly with `python -m unittest discover -s tests -v`.

## Saved evidence and advanced reproduction

Keep `evidence.zip` in the repository. It contains original data, model weights, supporting scripts, protocols, figures and companion reports. The runner automatically combines these with the visible code in a temporary workspace. New results persist in `runs/`. The archived scores retain their original precision. Timing measurements vary by machine.

Use `expand` once to create an editable copy under `expanded/`. It refuses to overwrite an existing copy. From that directory, see `CORE_BENCHMARK.md`, `follow_up/README.md` and `diagnostics/README.md` for optional studies and PDF rebuilding. The runner always reads the repository source and archive, so run advanced modules from inside the expanded copy to use edits there.

| Saved file inside the expanded copy | Contents |
|---|---|
| outputs/per_task.csv | Raw and normalized scores |
| outputs/run_scores.csv | Individual decisions, budgets, regret and timings |
| follow_up/outputs/test.csv | Allocation results |
| diagnostics/outputs/case_curves.csv | Failure-case learning traces |
| diagnostics/outputs/literature_summary.json | Table 3 means and uncertainty |

For GitHub, commit the extracted repository contents including the archive, hidden workflow and ignore file. Local runs, virtual environments and expanded copies are excluded automatically.

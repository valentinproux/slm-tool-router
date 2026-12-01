# SLM tool router

A small open model that picks and sequences tools, scored on a deterministic desk it has not memorized, with an explicit stagnation metric.

The sandbox, the gold tasks, the baselines and a QLoRA run of Qwen3-1.7B live here.

## Status

Experiment complete (November 2026). Transfer split, 8 tasks that use tools never seen in training ([full report](docs/REPORT.md)):

| method | exact match | stagnation | tool errors | calls per task |
|---|---|---|---|---|
| keyword baseline | 1.000 | 0.000 | 0.000 | 3.38 |
| QLoRA Qwen3-1.7B (greedy) | 0.000 | 0.500 | 6.125 | 6.62 |

A keyword baseline solves every transfer task, so this split is too easy to separate methods. The short QLoRA run (24 steps) does not transfer and repeats failed calls. Harder transfer tasks are the natural next step.

## Run the checks

```bash
python3 -m venv .venv
.venv/bin/pip install -e '.[dev]'
.venv/bin/pytest -q
.venv/bin/python -m toolrouter check
```

`check` replays every gold trajectory and exits non-zero if one fails.

## What is in the box

Seven tools over a fixed world of customers, orders, and two refund policies. A trajectory is an exact match when its tool names and arguments equal the gold sequence. It is stagnant when the same call is repeated immediately, or when a call that already failed is issued again. Success requires an exact match, no stagnation, and no tool error.

Train tasks name the customer. They never call `lookup_customer_by_email`, `quote_refund`, or `escalate`. Transfer tasks do.

Instructions and gold are separate files. `data/instructions.jsonl` has no answers. Blind evaluation uses that file, the catalog, and `python -m toolrouter episode`.

Decisions are in [docs/DECISIONS.md](docs/DECISIONS.md). Progress is [STATUS.md](STATUS.md) and [logs/latest.md](logs/latest.md). Commits use `scripts/commit.sh`, which keeps the author in `config/author`.

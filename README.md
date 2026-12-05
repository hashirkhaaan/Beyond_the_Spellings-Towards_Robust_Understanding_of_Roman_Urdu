# Beyond the Spellings
## Towards Robust Understanding of Roman Urdu

**Project type:** Semester ML/NLP project  
**Primary question:** Can a Roman Urdu spelling normalizer improve sentiment classification, especially when the input contains spelling variants that were not seen while training the normalizer?

This repository is a project-planning and agent-handoff pack. It is intentionally not a completed implementation. The coding agent should implement the project in small, reviewable phases and keep this documentation updated.

## Start here

1. Read [`AGENTS.md`](AGENTS.md) completely.
2. Read [`docs/PROJECT_CONTEXT.md`](docs/PROJECT_CONTEXT.md), [`docs/PRD.md`](docs/PRD.md), and [`docs/DECISIONS.md`](docs/DECISIONS.md).
3. Follow [`docs/IMPLEMENTATION_PLAN.md`](docs/IMPLEMENTATION_PLAN.md) in order. Do not skip the dataset inspection gate.
4. Use [`docs/EXPERIMENT_PROTOCOL.md`](docs/EXPERIMENT_PROTOCOL.md) for leakage-safe experiments.
5. Use [`docs/HUMAN_TASKS.md`](docs/HUMAN_TASKS.md) to see what the student must personally do and approve.

## Repository layout

```text
.
├── AGENTS.md
├── README.md
├── docs/
│   ├── PRD.md
│   ├── PROJECT_CONTEXT.md
│   ├── ARCHITECTURE.md
│   ├── DECISIONS.md
│   ├── IMPLEMENTATION_PLAN.md
│   ├── EXPERIMENT_PROTOCOL.md
│   ├── DATA_CARD.md
│   ├── HUMAN_TASKS.md
│   ├── RESEARCH_NOTES.md
│   └── CHANGELOG.md
├── data/
│   ├── raw/          # downloaded originals; never modify or commit
│   └── processed/    # reproducible derived datasets; normally git-ignored
├── notebooks/        # exploratory work only; production logic belongs in src/
├── src/              # reusable implementation
├── tests/            # unit/integration tests
├── models/           # generated model artifacts; normally git-ignored
├── reports/
│   ├── figures/
│   └── results/
└── app/              # Streamlit demo
```

## Dataset sources

- RUWV-NSR, Mendeley Data, Version 5: <https://data.mendeley.com/datasets/v5jfhsvtmd/5>
- UCI Roman Urdu Data Set: <https://archive.ics.uci.edu/dataset/458/roman+urdu+data+set>

Read `docs/DATA_CARD.md` before using either source. The agent must inspect the downloaded files and must not assume filenames, sheet names, column names, or row order.

## Important project rule

The core contribution is an empirical evaluation of **unseen spelling-variant generalization** and **downstream sentiment robustness**. Do not claim that Roman Urdu normalization itself is a new idea. Do not invent model scores, manual labels, downloaded files, or experiment outcomes.

## How to run

The exact commands will be added by the coding agent after inspecting the environment and implementation. Until then, use the phase-specific commands in `docs/IMPLEMENTATION_PLAN.md`. Keep a clean Python environment and record package versions.

## Attribution

The project must cite both datasets in the report and application where appropriate, following their CC BY 4.0 terms. Full source details are in `docs/DATA_CARD.md` and `docs/RESEARCH_NOTES.md`.

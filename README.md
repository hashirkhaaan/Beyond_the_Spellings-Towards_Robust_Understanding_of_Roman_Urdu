# Beyond the Spellings
## Towards Robust Understanding of Roman Urdu

**Project type:** Semester Machine Learning / NLP research project  
**Status:** Planning and implementation in progress  
**Primary research question:** Does Roman Urdu spelling normalization improve downstream sentiment classification, particularly when reviews contain spelling variants that were not seen during normalizer training?

> This repository is a research project, not just a text-conversion app. Every reported result must come from a reproducible experiment. Do not invent scores, dataset properties, manual annotations, or conclusions.

## 1. Project overview

Roman Urdu has no universally enforced spelling standard. The same intended word can appear in several forms, such as `bohat`, `bohot`, and `bht`. This project investigates whether a lightweight, CPU-friendly normalizer can map spelling variants to canonical forms and whether that normalization helps a sentiment classifier generalize to spelling variation.

### Main objectives

1. Inspect and document the actual structure of two public Roman Urdu datasets.
2. Build transparent normalization baselines.
3. Build and evaluate a character-based ML normalizer.
4. Compare sentiment classification on raw and normalized text using identical data splits.
5. Evaluate robustness under held-out and controlled spelling variations.
6. Keep **all project implementation code inside Jupyter notebooks (`.ipynb`)** and provide a notebook-based interactive demonstration.

### Scope boundaries

The MVP is **not** a translator, Urdu-script transliterator, grammar corrector, semantic paraphraser, or general-purpose language model. Unknown words, English code-mixed tokens, names, numbers, URLs, hashtags, emoji, punctuation, and negation must be preserved unless a tested and documented rule says otherwise.

**Notebook-only implementation rule:** Do not create standalone project `.py` source files, Python scripts, a `src/` package, a `tests/` package, or a Streamlit `app.py`. Put Python implementation in clearly organized notebook code cells. Use Markdown cells to explain each stage. Use assertions and validation cells inside notebooks instead of a separate test suite. Supporting non-code files such as `requirements.txt`, CSV/JSON manifests, model artifacts, plots, and Markdown documentation are allowed.

## 2. Research contribution

Roman Urdu normalization has been studied before. The project must not claim to invent the task. Its intended contribution is a careful, reproducible evaluation of:

- generalization to spelling variants withheld from normalizer training while retaining other variants of the same canonical target in training; and
- the effect of normalization on downstream sentiment classification, including controlled spelling-corruption tests.

Keep natural-data results separate from synthetic-corruption results. Report limitations and negative results as well as improvements.

## 3. Dataset sources

The project plans to inspect these sources:

- **RUWV-NSR, Mendeley Data, Version 5:** <https://data.mendeley.com/datasets/v5jfhsvtmd/5>
- **UCI Roman Urdu Data Set:** <https://archive.ics.uci.edu/dataset/458/roman+urdu+data+set>

Read [`docs/DATA_CARD.md`](docs/DATA_CARD.md) before using either dataset. Dataset descriptions are not a substitute for inspecting the downloaded files. Confirm actual filenames, sheets, columns, labels, nulls, duplicates, and row counts.

Keep original downloads unchanged in `data/raw/`. Do not commit source datasets or derived datasets to Git by default. Record source URL, retrieval date, version, license, filename, SHA-256 checksum, and observed schema in a data manifest. Follow the applicable attribution terms in the final report.

## 4. Repository structure

```text
.
├── AGENTS.md                    # Mandatory instructions for coding agents
├── README.md                    # Project overview and setup
├── START_HERE_AGENT_PROMPT.md   # Initial prompt for the coding agent
├── docs/                        # Research, design, and implementation documentation
├── data/
│   ├── raw/                     # Local original downloads; never edit/commit
│   └── processed/               # Reproducibly generated data; normally ignored
├── notebooks/
│   ├── 00_environment_and_data_audit.ipynb
│   ├── 01_preprocessing_and_lexicon.ipynb
│   ├── 02_lexical_splits_and_baselines.ipynb
│   ├── 03_character_tfidf_knn_normalizer.ipynb
│   ├── 04_sentiment_classification.ipynb
│   ├── 05_robustness_experiments.ipynb
│   └── 06_interactive_demo.ipynb
├── models/                      # Locally generated model artifacts
└── reports/
    ├── figures/                 # Curated report figures may be committed
    └── results/                 # Machine-generated experiment outputs
```

The numbered notebooks are the implementation source of truth. Execute each notebook from top to bottom using **Restart Kernel and Run All**. Do not rely on variables left over from a previous interactive session. Persist intermediate outputs in documented files under `data/processed/`, `models/`, or `reports/` so later notebooks can run independently after their prerequisites have been executed.

Markdown documentation is intentional and should normally be committed. Do **not** add a blanket `*.md` rule to `.gitignore`.

## 5. Setup

### Prerequisites

- Python 3.10 or newer (confirm the installed version before choosing dependencies).
- JupyterLab or Jupyter Notebook.
- Git.
- A virtual environment.
- No GPU, paid API, or cloud account is required for the MVP.

### Windows PowerShell

```powershell
# From the repository root
py --version
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

If PowerShell blocks activation, use Command Prompt:

```bat
.venv\Scripts\activate.bat
```

### Install dependencies and launch Jupyter

The implementation agent must create and maintain `requirements.txt` after checking compatibility. Once it exists:

```powershell
python -m pip install -r requirements.txt
python -m pip install jupyterlab
jupyter lab
```

Do not install speculative or unused packages. Keep the dependency list minimal and record the Python/package versions used for final experiments.

## 6. Data placement

After downloading the datasets, place the original files under `data/raw/`. Keep their original filenames. Do not rename, edit, or overwrite source files unless a separate copy is made and the change is documented.

The agent must inspect the actual files and produce a data manifest before writing assumptions about their schemas into notebook code. The manifest should contain source, retrieval date, version, license, filename, checksum, observed shape, sheet/column names, dtypes, missing-value counts, duplicate counts, and label values where applicable.

## 7. Implementation workflow

Follow [`docs/IMPLEMENTATION_PLAN.md`](docs/IMPLEMENTATION_PLAN.md) in order. Work in small tasks and stop at human approval gates.

1. Repository and environment audit.
2. Dataset audit and data manifest.
3. EDA and preprocessing.
4. Dictionary and edit-distance baselines.
5. Character-based ML normalizer.
6. Raw and normalized sentiment classifiers.
7. Held-out spelling and corruption robustness experiments.
8. Notebook-based interactive demonstration, validation cells, and final documentation.

The coding agent must explain each completed task: what changed, why, where it changed, commands run, checks/results, limitations, and what the student should do next. See `AGENTS.md`.

## 8. Reproducibility and research integrity

- Use fixed, documented random seeds.
- Keep train/validation/test splits leakage-safe.
- Fit vectorizers on training data only.
- Use identical sentiment split indices for raw and normalized comparisons.
- Do not tune thresholds or hyperparameters against the final test set.
- Preserve ambiguous mappings for review or exclude/report them explicitly; do not silently choose a target.
- Record configurations, dataset hashes, Git commit, and metrics for each experiment.
- Never fabricate metrics or claim that a model improved without measured evidence.
- Run every notebook from a clean kernel before treating its outputs as final evidence.

See [`docs/EXPERIMENT_PROTOCOL.md`](docs/EXPERIMENT_PROTOCOL.md) for the full protocol.

## 9. Running the project

The exact notebook execution order and package setup will be documented after the notebooks exist and have been verified. The expected workflow is to launch JupyterLab, open the numbered notebook, select the correct kernel, and use **Restart Kernel and Run All**. Do not claim a notebook is reproducible until it has been run successfully from a clean kernel with the documented inputs.

## 10. Git guidance

Commit notebooks, Markdown documentation, configuration, requirements, and curated report assets. Do not commit virtual environments, secrets, raw datasets, processed data, caches, or locally generated model binaries by default. Review notebook diffs carefully because outputs can contain large data samples or local paths; clear unnecessary outputs before committing.

Suggested initial commit after reviewing the starter pack:

```bash
git status
git add README.md .gitignore AGENTS.md START_HERE_AGENT_PROMPT.md docs/
git commit -m "docs: add project plan and agent instructions"
```

Then commit notebook implementation in small, meaningful units, for example:

```bash
git add notebooks/ requirements.txt
git commit -m "feat: add notebook-based dataset audit"
```

Only stage paths you have reviewed. Before every commit, inspect `git status` and `git diff --staged`.

## 11. Key documentation

- [`AGENTS.md`](AGENTS.md): rules and boundaries for coding agents.
- [`docs/PRD.md`](docs/PRD.md): product requirements and acceptance criteria.
- [`docs/PROJECT_CONTEXT.md`](docs/PROJECT_CONTEXT.md): problem, goals, and context.
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md): intended notebook and ML structure.
- [`docs/DECISIONS.md`](docs/DECISIONS.md): recorded technical and research decisions.
- [`docs/IMPLEMENTATION_PLAN.md`](docs/IMPLEMENTATION_PLAN.md): ordered implementation tasks.
- [`docs/EXPERIMENT_PROTOCOL.md`](docs/EXPERIMENT_PROTOCOL.md): splits, metrics, and leakage controls.
- [`docs/DATA_CARD.md`](docs/DATA_CARD.md): dataset provenance, license, and known caveats.
- [`docs/HUMAN_TASKS.md`](docs/HUMAN_TASKS.md): work and approvals that belong to the student.
- [`docs/RESEARCH_NOTES.md`](docs/RESEARCH_NOTES.md): prior work and research positioning.
- [`docs/CHANGELOG.md`](docs/CHANGELOG.md): meaningful project changes.

## 12. Current status

This repository starts as a documented project scaffold. Dataset inspection and implementation results are **not complete** until the files have been downloaded, inspected, and the corresponding tasks have passed their acceptance criteria.

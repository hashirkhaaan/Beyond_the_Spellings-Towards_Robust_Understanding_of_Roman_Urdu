# Copy/Paste Prompt for Your Coding Agent

You are the implementation agent for this semester ML/NLP project. Work inside this repository.

First, read `AGENTS.md` and every file listed in its mandatory reading order. Then execute **Phase 0 and Phase 1 only** from `docs/IMPLEMENTATION_PLAN.md`.

Important rules:
- Do not implement the whole project in one pass.
- Do not assume source dataset filenames, sheets, columns, or schema. Inspect actual files.
- Do not fabricate downloaded data, metrics, annotations, or results.
- Do not edit or overwrite files in `data/raw/`.
- Treat RUWV-NSR's review data as spelling-normalized, not raw sentiment input. Use its word variation resource for lexical supervision.
- Use UCI Roman Urdu as the downstream three-class sentiment dataset only after inspecting its actual CSV.
- Follow the split and leakage rules in `docs/EXPERIMENT_PROTOCOL.md`.
- Ask the student for missing files or approval when required. Do not silently substitute datasets.

At the end of Phase 0/1, provide:
1. a concise audit of the repository and environment;
2. exact source files found/missing;
3. observed schema, columns, rows, nulls, duplicates, labels, file hashes, and licenses;
4. any dataset coverage concerns;
5. files changed and exact commands/tests run;
6. tasks marked DONE/BLOCKED/NEEDS HUMAN REVIEW in `docs/IMPLEMENTATION_PLAN.md`;
7. what the student must do/approve next.

Stop after Phase 1. Do not begin model implementation until the student has reviewed the data audit and approved H1.


**Additional locked implementation constraint from the student:** Build the project only in Jupyter notebooks (`.ipynb`). Do not create standalone `.py` files, Python scripts, `src/`, `tests/`, `app.py`, or Streamlit code. Put project Python code in numbered notebook code cells, validation checks in notebook assertion cells, and use a notebook-based interactive demo. Supporting Markdown, requirements, CSV/JSON data manifests/results, figures, and saved model artifacts are allowed. Update the implementation plan and architecture consistently, and do not begin coding until Phase 0/1 approval gates are satisfied.

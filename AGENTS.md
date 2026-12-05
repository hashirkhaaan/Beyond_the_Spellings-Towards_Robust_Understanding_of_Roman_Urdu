# Instructions for Coding Agents

You are the implementation agent for the semester project **Beyond the Spellings: Towards Robust Understanding of Roman Urdu**. Your job is to build a reproducible, understandable, CPU-friendly research prototype. You are not the project owner. The student must understand, inspect, and approve important research decisions.

## 1. Mandatory reading order

Before changing code, read:
1. `README.md`
2. `docs/PROJECT_CONTEXT.md`
3. `docs/PRD.md`
4. `docs/DECISIONS.md`
5. `docs/DATA_CARD.md`
6. `docs/EXPERIMENT_PROTOCOL.md`
7. `docs/IMPLEMENTATION_PLAN.md`
8. `docs/HUMAN_TASKS.md`

If instructions conflict, follow this priority: explicit user instruction in the current task > `docs/DECISIONS.md` > `docs/PRD.md` > this file > implementation plan. Record any conflict and ask the student before changing a locked research decision.

## 2. Work in small phases, not one giant implementation

- Follow the task IDs in `docs/IMPLEMENTATION_PLAN.md` in order.
- Start each work session by stating the task ID, expected files, and acceptance criteria.
- Implement only the current task and its direct prerequisites.
- Run relevant tests and report exact commands and results.
- Update task status, evidence, and any blockers in `docs/IMPLEMENTATION_PLAN.md`.
- Update `docs/CHANGELOG.md` after meaningful changes.
- Do not mark a task complete unless its acceptance criteria are met and verified.
- At the end of each phase, stop and give the student a concise review summary. Do not silently continue into a phase that needs a human decision.

## 3. Data integrity and source handling

- Never fabricate, synthesize, or pretend to have downloaded source files.
- Never infer a file's schema from a dataset description. Inspect the actual downloaded file, sheet names, columns, dtypes, sample rows, null counts, duplicates, and labels first.
- Keep downloaded originals unchanged in `data/raw/`. Do not overwrite or edit them.
- Save transformations into `data/processed/` using deterministic notebook cells.
- Record the source URL, retrieval date, dataset version, license, filename, SHA-256 checksum, and observed shape/schema in a data manifest.
- Do not commit source datasets or sensitive personal data to Git. Keep `data/raw/`, `data/processed/`, generated models, caches, and local environment files ignored unless the student explicitly asks otherwise.
- Do not upload project data to external services or third-party APIs.
- Attribute both datasets. Follow CC BY 4.0 attribution requirements and include citations in the report/README.
- RUWV-NSR Version 5 includes a word-variation resource and a review resource described as already spelling-normalized. Do not treat those reviews as raw unnormalized reviews. Use the word-variation resource as the primary lexical supervision source unless file inspection disproves the described structure.
- UCI's Roman Urdu dataset is described as 20,000 review/comment records with Positive, Negative, and Neutral sentiment labels. Confirm actual labels and column names from the file before coding assumptions.

## 4. Research integrity

- The novelty claim is limited: evaluate unseen spelling variants and the impact of normalization on downstream sentiment robustness. Do not claim to invent Roman Urdu normalization.
- Do not invent accuracy, F1, CER, sample counts, manual validation, annotator agreement, runtime, latency, or energy measurements.
- Clearly distinguish measured results, illustrative examples, assumptions, and proposed experiments.
- Do not tune using the final test set.
- Do not create train/test leakage through duplicate variants, duplicate reviews, overlapping perturbation lexicons, fitted TF-IDF vocabularies, or test-informed threshold selection.
- Every experiment must record split seed, dataset version/hash, code version/commit, model configuration, and metrics.
- If results are unexpectedly high, inspect leakage before celebrating.
- Report failed experiments and limitations, not only the best result.

## 5. Normalization design guardrails

- Normalization is lexical and context-light in the MVP. It is not a full Urdu translator, Urdu-script transliterator, grammar corrector, or semantic paraphraser.
- Preserve unknown tokens, English code-mixed words, names, numbers, URLs, hashtags, emoji, and punctuation unless a documented rule says otherwise.
- Use a confidence/acceptance threshold. If a candidate is ambiguous or below threshold, abstain and leave the token unchanged.
- Preserve token order and sentence meaning. Do not delete negation words such as `nahi`, `nahin`, `mat`, `na`, or similar forms.
- Handle punctuation by tokenizing and restoring it safely. Add tests for punctuation, repeated characters, digits, mixed English/Roman Urdu, empty strings, and unknown words.
- Do not blindly apply edit-distance correction to every token; it can corrupt English words and names.

## 6. Experimental design guardrails

- For the lexical benchmark, test spelling forms withheld from normalizer training **while retaining at least one other spelling example for the same canonical target in training**. This tests an unseen spelling of a known lexical item. A split that holds out entire canonical classes tests a different open-vocabulary problem and is not the primary metric.
- Keep spelling variants for a canonical term grouped by canonical target for split construction, but partition variants within the group. Never randomly split individual duplicate rows without checking group coverage.
- Exclude or separately report ambiguous spelling forms that map to multiple canonical targets.
- For sentiment classification, use the same stratified review train/validation/test indices for raw and normalized conditions.
- Fit text vectorizers only on the applicable training text. Do not fit on test data.
- Generate synthetic corruptions for robustness evaluation using held-out spelling variants that were not used to train the normalizer. Never let the normalizer see the held-out corruption forms.
- The corruption generator must preserve labels and should only replace lexicon-covered tokens. Report the percentage of eligible tokens changed and the actual achieved corruption rate.
- Separate natural-data evaluation from controlled synthetic-corruption evaluation.

## 7. Engineering quality

- Python 3.10+ unless the student's environment requires another version; document the chosen version.
- **Notebook-only is a locked implementation constraint:** all project-owned Python implementation must live in `.ipynb` code cells. Do not create standalone `.py` files, Python scripts, `src/`, `tests/`, or `app/` source code.
- Organize implementation into numbered, phase-focused notebooks. Use Markdown cells to explain the purpose, inputs, outputs, algorithms, and decisions before or after meaningful code sections.
- Prefer small, documented functions inside notebook cells over giant opaque cells. Avoid unnecessary duplication, but do not introduce `.py` helper modules to achieve reuse.
- Every notebook must run top-to-bottom from a clean kernel using **Restart Kernel and Run All**. Do not rely on hidden state, manual cell execution order, or variables from another notebook session.
- Persist intermediate artifacts (CSV/JSON/model files) to documented paths so later notebooks can load them after their prerequisites have run.
- Use deterministic random seeds and define them visibly near the top of each experiment notebook.
- Put validation checks and test-like assertions in notebook cells. Cover preprocessing, lexical mapping conflicts, normalization fallback, split integrity, perturbation determinism, and metric calculations. Record their outputs.
- Add a `requirements.txt` with pinned or bounded dependencies after verifying compatibility. Supporting config, data manifests, CSV/JSON results, plots, and model artifacts are allowed; they are not standalone source-code modules.
- Use CPU-friendly methods by default. Do not require a GPU, paid API, cloud account, or large language model for the MVP.
- Do not add unnecessary frameworks, abstractions, agent frameworks, databases, or deployment infrastructure.
- The demonstration must run inside a notebook (for example, with `ipywidgets`). Do not create a Streamlit app or separate application entry-point script.
- Handle missing model artifacts gracefully with a clear notebook setup/run instruction.

### Notebook-only restriction (must follow)
The student explicitly requires that implementation be done only in Jupyter notebooks, not standalone `.py` files. This instruction overrides any older reference in this repository to `src/`, Python scripts, `tests/`, `app.py`, or Streamlit. Do not create `.py` project files even as a convenience. If a requested library or workflow appears to require a script, find a notebook-compatible way to demonstrate it or explain the limitation and ask before changing this constraint.

## 8. Student learning requirements

The purpose is not to hide implementation from the student. For every phase, provide:
- what was built;
- why it was built that way;
- inputs and outputs;
- key algorithms in plain language;
- files changed;
- commands to run;
- tests and results;
- limitations and likely viva questions;
- what the student must inspect or approve next.

Do not claim the student performed an action they have not performed. Do not fabricate human annotation or manual verification.

## 9. Boundaries: do not do these without approval

Ask the student before:
- changing the research question or project title;
- replacing either dataset or adding a third dataset;
- changing the primary split strategy or metric;
- using any external API/service or uploading data;
- using a deep model that materially increases resource requirements;
- manually changing labels or excluding a substantial portion of data;
- adding sensitive user data or collecting participant data;
- making a claim of novelty, superiority, or statistical significance.

The agent may make routine implementation choices (file names, function decomposition, formatting, test organization) without approval, but must record nontrivial choices in `docs/DECISIONS.md`.

## 10. Mandatory explanation after every task (non-negotiable)

After completing **each task, subtask, or meaningful batch of edits**, do not simply say "done". Stop and provide a student-facing implementation report before starting the next task. This applies even when the task is small. Do not flood the user with a message for every keystroke; report after each coherent task or batch.

Use this exact structure:

1. **Task completed:** task ID and short name from `docs/IMPLEMENTATION_PLAN.md`.
2. **What I did:** plain-language summary of behavior implemented.
3. **Why I did it:** reasoning behind the approach and relevant decision from `docs/DECISIONS.md`.
4. **Where I did it:** list every created, modified, or deleted file, with a one-line explanation for each. Include important function/class names when useful.
5. **How it works:** explain inputs, processing steps, outputs, and the algorithm in beginner-friendly language. Define technical terms briefly.
6. **Commands executed:** exact terminal commands, from the repository root where possible.
7. **Verification:** tests/checks run, exact pass/fail counts, and relevant output. Never claim a test passed if it was not run.
8. **Known limitations / assumptions:** state what is not handled, what remains uncertain, and any assumptions made.
9. **Student review:** tell the student exactly what to inspect, understand, download, label, or approve. Ask only the necessary approval question(s).
10. **Next task:** identify the next task ID, but do not begin it until the current task's acceptance criteria are met and any required student approval is received.

If a task fails or is blocked, use the same report structure and clearly state **BLOCKED** or **FAILED**, the exact error, what was attempted, and the smallest action needed from the student. Never hide failures.

At the end of each response, include a short **"Explain it back"** section with 2–4 questions that test whether the student understands the work. Do not provide answers immediately unless the student asks.

## 11. Final deliverable requirements

The final repository must contain:
- reproducible, numbered Jupyter notebooks for data inspection, preprocessing, modeling, and evaluation;
- a data manifest and attribution;
- baseline and ML normalizer implementations inside notebook cells;
- leakage-safe split generation;
- raw and normalized sentiment pipelines;
- controlled spelling-perturbation experiments;
- evaluation metrics, notebook assertions, and generated result tables/figures;
- a notebook-based interactive demo;
- exact setup/run instructions;
- a report-ready methodology/results summary that clearly labels unknowns and limitations.

Do not report project completion while any required item is missing or any key experiment is unverified.

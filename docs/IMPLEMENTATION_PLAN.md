# Step-by-Step Implementation Plan

This is the agent's execution backlog. Work in order. Keep statuses current and attach evidence (file paths, test outputs, metric files, or commands). Suggested timeline: about 8 weeks, but prioritize deliverables over calendar promises.

**Status values:** `NOT STARTED`, `IN PROGRESS`, `BLOCKED`, `DONE`, `NEEDS HUMAN REVIEW`.

## Phase 0 — Repository and environment audit

### T0.1 Read the project specification
- Read all mandatory docs in `AGENTS.md`.
- Summarize project scope, fixed decisions, open questions, and risks.
- Do not code yet.
- **Deliverable:** `reports/results/agent_startup_audit.md`
- **Acceptance:** The summary correctly states dataset roles, research question, no-leakage split, and student approval boundaries.
- **Status:** NOT STARTED

### T0.2 Inspect local runtime
- Check OS, Python version, available RAM/CPU if practical, Git status, existing files.
- Do not install large packages until needed.
- **Deliverable:** environment section in `reports/results/environment.md` and dependency file.
- **Acceptance:** Python/runtime requirements and exact setup commands documented.
- **Status:** NOT STARTED

## Phase 1 — Dataset acquisition and inspection

### T1.1 Confirm source files exist
- Check for RUWV-NSR Version 5 original download in `data/raw/`.
- Check for UCI Roman Urdu CSV in `data/raw/`.
- If missing, tell the student exactly which official page/file is needed. Do not pretend to have access.
- **Deliverable:** dataset presence report.
- **Acceptance:** Each source file is present or explicitly marked BLOCKED with a student action.
- **Status:** NOT STARTED

### T1.2 Build dataset inspector
- Support CSV and Excel files, including multiple Excel sheets.
- Print/export filenames, sheets, shape, headers, dtypes, null counts, duplicates, small safe sample, and label distribution where applicable.
- Avoid printing full datasets.
- **Deliverable:** `notebooks/00_environment_and_data_audit.ipynb`, `reports/results/data_audit.json`.
- **Acceptance:** Inspector runs on both source datasets and records observed schemas without hardcoded assumptions.
- **Status:** NOT STARTED

### T1.3 Create data manifest and coverage report
- Record source URL, dataset version, local filenames, retrieval date, SHA-256, license, shapes, and observed schemas.
- Calculate UCI token coverage against unambiguous RUWV canonical vocabulary after a documented tokenizer is available.
- **Deliverable:** `data/manifest.json` and coverage summary.
- **Acceptance:** Source provenance and actual file details are traceable. Low coverage is reported, not hidden.
- **Status:** NOT STARTED

### Human gate H1
Student confirms the files and observed columns are the intended dataset versions. Do not proceed with transformations if source identity or schema is unclear.
- **Status:** NEEDS HUMAN REVIEW

## Phase 2 — Data preprocessing and lexical pair building

### T2.1 Implement safe text utilities
- Unicode normalization policy; lowercasing for lexicon matching; strip outer whitespace.
- Preserve meaningful characters, numbers, punctuation, URLs, emoji, and code-mixed words in sentence processing.
- Separate token-level matching normalization from original display text.
- **Deliverable:** preprocessing functions and assertion cells in `notebooks/01_preprocessing_and_lexicon.ipynb`.
- **Acceptance:** Notebook assertion cells cover empty strings, punctuation, repeated characters, English words, numeric strings, URLs, and unknown tokens.
- **Status:** NOT STARTED

### T2.2 Build lexical variant pairs
- Read the actual RUWV word table.
- Convert observed variation columns into `(variant, canonical)` rows.
- Remove nulls and exact duplicate pairs; preserve traceability.
- **Deliverables:** lexical-pair construction cells in `notebooks/01_preprocessing_and_lexicon.ipynb`, `data/processed/lexical_pairs.csv`.
- **Acceptance:** Output row counts reconcile with source values after documented filtering.
- **Status:** NOT STARTED

### T2.3 Detect mapping conflicts and produce lexicon audit
- Find variants mapped to multiple canonical targets.
- Report duplicates, one-variant target groups, empty targets, and suspicious mappings.
- Keep ambiguous items out of normal supervised correction unless explicitly evaluated as abstention cases.
- **Deliverable:** `reports/results/lexicon_audit.json`, `reports/results/lexicon_conflicts.csv`.
- **Acceptance:** All conflict counts and policies are explicit; no silent arbitrary mapping.
- **Status:** NOT STARTED

### Human gate H2
Student reviews a small sample of pair mappings and conflicts, especially common words and suspicious examples.
- **Status:** NEEDS HUMAN REVIEW

## Phase 3 — Splits and normalization baselines

### T3.1 Build lexical split manifest
- Split spelling variants within canonical groups.
- Keep at least one training variant for each canonical target represented in test.
- Hold out at least one distinct variant for test where group size permits; validation only where group size permits.
- Exclude/flag ambiguous forms.
- Save deterministic IDs and verify zero exact variant overlap.
- **Deliverable:** split-generation cells in `notebooks/02_lexical_splits_and_baselines.ipynb`, `reports/results/lexical_split_manifest.json`.
- **Acceptance:** Notebook assertions prove no input-variant leakage and every lexical test target has training support.
- **Status:** NOT STARTED

### T3.2 Implement dictionary baseline
- Lookup training variants; leave unknown forms unchanged.
- **Deliverable:** dictionary baseline cells in `notebooks/02_lexical_splits_and_baselines.ipynb` and metrics.
- **Acceptance:** Notebook fixture assertions pass; unknown words are preserved.
- **Status:** NOT STARTED

### T3.3 Implement edit-distance baseline
- Search available canonical candidates; use acceptance threshold and best-versus-second-best margin; abstain when uncertain.
- Evaluate threshold on validation only.
- **Deliverable:** edit-distance baseline cells in `notebooks/02_lexical_splits_and_baselines.ipynb` and metrics.
- **Acceptance:** No test-set threshold tuning; false corrections and coverage are reported.
- **Status:** NOT STARTED

### T3.4 Implement baseline comparison
- Evaluate dictionary and edit-distance on identical lexical test examples.
- Save exact match, CER, coverage, selective accuracy, confusion/error examples.
- **Deliverable:** `reports/results/normalization_baselines.csv` and initial report figure.
- **Acceptance:** Same test set and common metrics for both methods.
- **Status:** NOT STARTED

## Phase 4 — Main learned normalizer

### T4.1 Implement character n-gram TF-IDF KNN
- Fit character n-gram vectorizer on training spelling examples only.
- Retrieve nearest training examples by cosine similarity and vote/rank canonical labels.
- Add confidence threshold and abstention.
- Record similarity score; do not call it calibrated probability.
- **Deliverable:** normalizer implementation cells in `notebooks/03_character_tfidf_knn_normalizer.ipynb`.
- **Acceptance:** Model can fit, predict, abstain, serialize, reload, and pass the notebook validation/assertion cells.
- **Status:** NOT STARTED

### T4.2 Tune only on validation
- Compare suitable n-gram ranges, neighbour counts, weighting, and thresholds on validation data.
- Do not use final test outcomes to choose settings.
- **Deliverable:** experiment config and tuning report.
- **Acceptance:** Selected configuration and rationale are documented before final test evaluation.
- **Status:** NOT STARTED

### T4.3 Final lexical evaluation
- Evaluate all methods on exactly the same held-out lexical test set.
- Report exact match, CER, coverage, selective accuracy, and error categories.
- **Deliverable:** `reports/results/normalization_metrics.csv`, plots, and `reports/results/normalization_error_audit.csv`.
- **Acceptance:** Results are reproducible by rerunning the notebook from a clean kernel with the saved split manifest.
- **Status:** NOT STARTED

### Human gate H3
Student and/or Roman Urdu-fluent reviewer checks a disclosed sample of normalization outputs and false corrections.
- **Status:** NEEDS HUMAN REVIEW

## Phase 5 — Sentiment baselines and paired raw/normalized experiments

### T5.1 Prepare UCI sentiment data
- Confirm exact labels and fields from actual file.
- Audit duplicates and conflicting labels; document any filtering.
- Produce deterministic stratified train/validation/test indices.
- **Deliverable:** processed dataset and split manifest.
- **Acceptance:** All sentiment labels in the official file are understood; same split IDs reused across conditions.
- **Status:** NOT STARTED

### T5.2 Train raw-text baselines
- Word TF-IDF + Logistic Regression and Linear SVM.
- Fit vectorizers on training set only.
- Save model configs and metrics.
- **Deliverable:** sentiment model cells in `notebooks/04_sentiment_classification.ipynb`, raw metrics.
- **Acceptance:** Clean-kernel notebook execution reproduces training/evaluation with macro-F1 and confusion matrix.
- **Status:** NOT STARTED

### T5.3 Train normalized-text models
- Apply fitted normalizer independently to the same review splits.
- Train the same classifier families with same initial hyperparameters.
- Compare paired results against raw condition.
- **Deliverable:** normalized metrics and raw-vs-normalized plot.
- **Acceptance:** Split indices and classifier settings are matched; no test leakage.
- **Status:** NOT STARTED

### T5.4 Measure lexicon coverage and abstention effect
- Report review/token coverage, changed tokens, abstentions, and false-correction audit.
- **Deliverable:** coverage report.
- **Acceptance:** Sentiment results are interpreted in light of lexical coverage.
- **Status:** NOT STARTED

## Phase 6 — Controlled robustness experiments

### T6.1 Build perturbation generator
- Use only spelling forms held out from normalizer training.
- Replace eligible occurrences in test reviews at reproducible nominal levels (e.g. 10%, 30%, 50%).
- Preserve labels, punctuation, and sentence structure.
- Record actual change rates and eligible token counts.
- **Deliverable:** perturbation-generator cells in `notebooks/05_robustness_experiments.ipynb`, synthetic test manifests.
- **Acceptance:** Notebook assertion cells prove determinism, correct eligible-token handling, and no leakage of corruption forms into normalizer training.
- **Status:** NOT STARTED

### T6.2 Run robustness matrix
- Evaluate raw-trained and normalized-trained models on original and corrupted test data according to `EXPERIMENT_PROTOCOL.md`.
- **Deliverable:** `reports/results/robustness_metrics.csv` and plots.
- **Acceptance:** Same test rows/labels across conditions; actual corruption rate reported; no fabricated numbers.
- **Status:** NOT STARTED

### T6.3 Error analysis
- Compare failures by corruption level, review length, class, and normalization decision.
- Student manually reviews a sample; agent provides a template but must not claim human validation independently.
- **Deliverable:** error analysis and limitations notes.
- **Acceptance:** Include both improvements and regressions.
- **Status:** NOT STARTED

## Phase 7 — Notebook-based interactive demonstration

### T7.1 Build local UI
- Input Roman Urdu sentence.
- Show normalized output and token-level decisions.
- Show sentiment label and model output; show uncertainty disclaimer.
- Keep inputs local; no logging/storage by default.
- **Deliverable:** interactive demo cells in `notebooks/06_interactive_demo.ipynb` and run instructions.
- **Acceptance:** notebook UI loads the saved trained artifacts, reuses clearly documented notebook logic, stays local by default, and does not require a separate `.py` entry point.
- **Status:** NOT STARTED

### T7.2 Demo validation cells
- Test empty input, ordinary text, English/code-mixed text, unknown token, punctuation, and missing model files with notebook assertions.
- **Acceptance:** No crash or misleading certainty; all checks and outputs are documented.
- **Status:** NOT STARTED

## Phase 8 — Reproducibility, report, and viva package

### T8.1 Finalize reproducibility
- Save requirements, seeds, configs, data manifest, split manifests, exact notebook execution order, clean-kernel run outcomes, and assertion results.
- **Acceptance:** A fresh environment can reproduce the core experiment by running the numbered notebooks in order using documented local data, without any standalone project `.py` files.
- **Status:** NOT STARTED

### T8.2 Create report-ready results
- Generate tables/plots and methodology summary from saved results.
- Separate actual measured values from illustrative examples.
- **Acceptance:** No result appears unless backed by a saved artifact.
- **Status:** NOT STARTED

### T8.3 Prepare final documentation
- Update README, CHANGELOG, DATA_CARD, limitations, citations, and known issues.
- **Acceptance:** A reviewer can understand, run, and audit the project.
- **Status:** NOT STARTED

### T8.4 Prepare viva learning guide
- Explain data, supervised learning, normalization methods, TF-IDF, cosine similarity, KNN, train/test leakage, macro-F1, CER, robustness experiment, and limitations in plain language.
- Include likely questions and evidence-backed answers.
- **Acceptance:** Student has personally reviewed and can explain every major experiment.
- **Status:** NOT STARTED

## Notebook execution and validation standard

Each notebook must have a short purpose/scope section, required input files, expected output files, fixed random seed where relevant, and a final validation/status section. Run it using Restart Kernel and Run All before marking it DONE. Keep outputs concise and never embed entire datasets in notebook outputs.

## Definition of phase completion

A phase is complete only when:
- all acceptance criteria are met;
- notebook execution checks have been run and recorded;
- files and outputs are listed;
- decisions/limitations are documented;
- any human gate is explicitly reviewed by the student.

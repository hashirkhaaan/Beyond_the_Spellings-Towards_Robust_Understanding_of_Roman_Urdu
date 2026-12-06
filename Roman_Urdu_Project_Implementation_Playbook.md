# Roman Urdu Research Project — Implementation Playbook

**Project:** *Beyond the Spellings: Towards Robust Understanding of Roman Urdu*  
**Purpose:** Phase-by-phase AI coding-agent prompts, the reasoning behind each phase, expected outputs, and independent verification checks.  
**Implementation constraint:** All ML/data implementation must live in Jupyter notebooks (`.ipynb`). Markdown documentation and configuration files are allowed. Do not create standalone `.py` source files or a Streamlit application.

---

## 1. How to use this playbook

Use the prompts **one phase at a time**. Paste the relevant phase prompt into the coding agent while it has the project repository open. Do not ask the agent to execute all phases in one request. Each prompt tells the agent where to stop and what it must report.

The goal is to finish the project without sacrificing research validity. You do not need to write every prompt yourself now. Your responsibility is to understand what the agent built, inspect the evidence, run the notebooks, and approve the checkpoints.

### Before every phase

1. Open the existing project repository; do not create a second project folder.
2. Check `git status --short --branch`. Preserve unrelated or user-created changes.
3. Ensure the preceding phase has passed its review and, preferably, has been committed.
4. Paste only the prompt for the next phase.
5. Read the agent's completion report. Do not treat “the code ran” as proof that the research is correct.

### Universal instructions for the coding agent

These rules apply to every phase:

- Read `AGENTS.md` and the relevant project documents before editing. At minimum, respect `docs/PRD.md`, `docs/PROJECT_CONTEXT.md`, `docs/ARCHITECTURE.md`, `docs/DECISIONS.md`, `docs/IMPLEMENTATION_PLAN.md`, and `docs/EXPERIMENT_PROTOCOL.md`.
- Work only on the requested phase and its listed task IDs. Do not begin later phases “for convenience.”
- All data processing, model training, evaluation, and demo implementation must be in notebooks. No `.py` implementation modules, no `src/` implementation directory, and no Streamlit app.
- Do not fabricate dataset rows, schemas, metrics, file names, download dates, or experimental results. Distinguish observed facts from assumptions.
- Do not silently overwrite existing files or remove user work. Inspect Git status and diffs first.
- Keep raw datasets, large generated artifacts, and model binaries out of Git according to the existing `.gitignore` policy. Keep notebooks and relevant Markdown documentation tracked. Do not weaken ignore rules without explaining why.
- Use a fixed random seed and record it. Make paths relative to the repository root and make notebooks runnable from a clean kernel.
- Every notebook must explain its purpose, inputs, outputs, important decisions, and limitations. Include assertions/checks where useful.
- Do not use the test set for fitting vectorizers, choosing thresholds, tuning hyperparameters, or making design decisions.
- Report commands actually run, their real outcomes, failed checks, and checks not run. Never claim a check passed if it was not executed.
- Update task statuses in `docs/IMPLEMENTATION_PLAN.md` and add a concise entry to `docs/CHANGELOG.md` only when the task is genuinely complete.
- At the end, stop and provide the completion report format described in `AGENTS.md`, plus 2–4 viva questions. Wait for human review before moving to a phase with an approval gate.

### Research facts the agent must preserve

1. **RUWV-NSR Version 5** is the lexical spelling-variation resource. The project notes describe 5,244 unique words and 19,527 spelling variants, but the agent must verify actual downloaded files and counts rather than copy these figures blindly.
2. **UCI Roman Urdu Data Set** is the sentiment-classification resource. The project notes describe 20,000 review/comment records with sentiment labels; verify its actual files, schema, row count, and label distribution.
3. The RUWV-NSR review resource is described in the project notes as already spelling-normalized. Do **not** silently treat it as raw, naturally noisy sentiment text. Use the UCI review data for the main raw-text sentiment comparison unless inspection and the written research protocol establish otherwise.
4. The main research question is about whether spelling normalization improves downstream sentiment classification, particularly for spelling variants that were not seen during normalizer training.
5. The primary lexical test setting holds out spelling variants while retaining at least one other spelling of the same canonical target in training. Holding out every variant of a canonical word is a separate open-vocabulary experiment and must not be mixed into the primary score.
6. Similarity from TF-IDF/cosine matching is a similarity score, **not** a calibrated probability.
7. Preserve unknown tokens, English/code-mixed words, names, numbers, URLs, hashtags, emoji, punctuation, and negation unless a documented experiment explicitly tests a different policy.

---

## 2. Phase 0 — Project and environment audit

**Status:** Already completed according to the Phase 0 agent report. Do not rerun the phase unless the environment or repository has materially changed.

### What this phase establishes

It verifies that the project scaffold, repository state, Python environment, dependencies, and implementation constraints are understood before data work starts. It prevents the agent from casually changing the architecture or adding disallowed source files.

### Reported outputs to review

- `reports/results/agent_startup_audit.md`
- `reports/results/environment.md`
- `requirements.txt`
- `.gitignore`
- updates to `README.md`, `docs/IMPLEMENTATION_PLAN.md`, and `docs/CHANGELOG.md`

### Your verification

- Confirm the Phase 0 report matches the repository as it exists now.
- Confirm the `.venv` is the intended environment and that package installation has not been confused with the earlier `pip --dry-run` dependency-resolution check.
- Confirm the `main.py` file was intentionally deleted by you; it is not an outstanding agent deletion.
- Run `git status --short --branch` and inspect `git diff` before committing.

**Do not** recreate `main.py`. It is not part of the approved notebook-only architecture.

---

## 3. Phase 1 — Dataset acquisition and inspection

### Why this phase matters

Research results are only as trustworthy as the data being used. A dataset title or webpage description does not tell us the actual column names, encoding, sheet structure, missing values, duplicates, or label distribution. This phase establishes exactly what is in the downloaded files before any cleaning or modelling begins.

### Expected outputs

- `notebooks/00_environment_and_data_audit.ipynb`
- A dataset manifest under `data/processed/` or `reports/results/` (use the existing project convention)
- `reports/results/phase_1_data_audit.md`
- Updated task statuses and changelog entry

### Agent prompt — copy and paste

```text
You are implementing Phase 1 only: Dataset Acquisition and Inspection.

First read AGENTS.md and the project documents, especially DATA_CARD.md, EXPERIMENT_PROTOCOL.md, IMPLEMENTATION_PLAN.md, and PROJECT_CONTEXT.md. Inspect the current Git status and repository structure before changing anything. Preserve existing user work.

OBJECTIVE
Verify and inspect the two approved datasets using their actual downloaded files:
1. RUWV-NSR Version 5: https://data.mendeley.com/datasets/v5jfhsvtmd/5
2. UCI Roman Urdu Data Set: https://archive.ics.uci.edu/dataset/458/roman+urdu+data+set

TASKS
T1.1 — Locate the datasets. Recursively inspect data/raw/ and report the exact file names, extensions, sizes, and folder paths. Do not assume the filenames or formats from the dataset webpages. If an official downloadable file is directly accessible and unambiguous, you may download it from the official source and record the retrieval date. If access requires a manual browser step, login, or licence acceptance, do not bypass it: give the user exact download and placement instructions and stop the affected dataset inspection. Never invent a file or substitute a different dataset.

T1.2 — Set up/verify the project environment using the existing .venv. The earlier pip dry-run was not an installation. Install only the dependencies already justified by requirements.txt, or propose a minimal documented change if a required package is missing. Do not use a different global Python installation if the project venv is available. Verify imports and versions for the packages needed by this notebook.

T1.3 — Create notebooks/00_environment_and_data_audit.ipynb. All implementation must be inside this notebook; do not create .py scripts. The notebook must run from a clean kernel and use repository-relative paths. Inspect every actual CSV/TSV/Excel file and every Excel sheet. Detect encoding/delimiter where needed. For each file/sheet report: shape, column names, dtypes, null counts and percentages, duplicate-row counts, representative safe samples, and any parse warnings. For sentiment data, inspect the actual label values and distribution. For lexical data, identify candidate canonical-word and spelling-variant fields only after inspecting the schema. Do not perform normalization or destructive cleaning in this phase.

T1.4 — Create a factual data manifest containing: dataset name, official source URL, version/release, exact local filenames, retrieval date (only if known), licence as stated by the source, file sizes, SHA-256 hashes, actual shapes, actual column names/dtypes, and inspection notes. Clearly mark anything that could not be verified. Do not infer an exact retrieval date from file metadata.

T1.5 — Create reports/results/phase_1_data_audit.md summarizing what was actually inspected, what is missing, data-quality concerns, and any ambiguity requiring the user's decision. Update README only if a factual correction is necessary. Update IMPLEMENTATION_PLAN.md and CHANGELOG.md for completed tasks only.

RESEARCH GUARDRAILS
- The project notes describe RUWV-NSR as the lexical spelling-variation resource and its review resource as already spelling-normalized. Do not treat those reviews as naturally raw/noisy sentiment examples.
- The UCI Roman Urdu dataset is the intended main sentiment dataset, but verify its real schema and labels.
- Do not preprocess, build the final lexicon, split the data, train a normalizer, train a sentiment classifier, or calculate research performance metrics in Phase 1.
- Do not claim the dataset description's published counts as observed counts unless your notebook confirms them from the actual files.

HUMAN APPROVAL GATE H1
Stop after the audit. Present the exact file names, source/version evidence, actual schemas, row counts, labels, missingness/duplicates, and unresolved issues. Ask the user to confirm the dataset versions and identified columns before Phase 2. Do not begin Phase 2 in this run.

VERIFICATION
Run the notebook from a clean kernel (Restart Kernel → Run All). Include assertions that each discovered file can be read and that reported shapes match the loaded data. Record the actual command and outcome. If a dataset is missing, clearly identify which parts of the notebook were not run; do not mark Phase 1 fully complete.

FINAL REPORT
Follow the completion-report format in AGENTS.md. List all changed files, commands run, actual verification results, limitations, and 2–4 viva questions. Stop for human review.
```

### Your independent audit

1. Open the notebook and use **Restart Kernel → Run All**. A notebook that only works because old variables remain in memory has failed.
2. Compare the manifest's filenames and hashes with the files actually present in `data/raw/`.
3. Look at the displayed samples yourself. Check whether the supposed text field actually contains Roman Urdu and whether labels make sense.
4. Check that the agent did not normalize text, remove records, or train models in Phase 1.
5. Confirm whether RUWV-NSR's review material is normalized before accepting any claim that it represents raw noisy input.

**H1 approval condition:** You understand which real files and columns will be used, and you explicitly approve them. No approval means no Phase 2.

---

## 4. Phase 2 — Preprocessing and lexical-pair construction

### Why this phase matters

The spelling normalizer learns from pairs of spelling variants and canonical forms. If the pairs are extracted incorrectly, ambiguous mappings are silently accepted, or preprocessing destroys meaningful information, later model scores become misleading. This phase must create a transparent, auditable lexical resource rather than aggressively “cleaning” the data.

### Expected outputs

- `notebooks/01_preprocessing_and_lexicon.ipynb`
- A processed lexical-pair file or compact artifact in `data/processed/`
- A conflict/ambiguity report and a manually reviewable sample
- `reports/results/phase_2_lexicon_audit.md`

### Agent prompt — copy and paste

```text
You are implementing Phase 2 only: Preprocessing and Lexical-Pair Construction.

Read AGENTS.md and the approved Phase 1 audit/manifest. Check Git status. Proceed only using the dataset files and field mappings approved at H1. If H1 has not been approved or the actual schema is still ambiguous, stop and request the missing decision rather than guessing.

OBJECTIVE
Build a clean, traceable set of Roman Urdu spelling-variant → canonical-form pairs from RUWV-NSR Version 5. Also define conservative text-preservation utilities that later sentiment notebooks can reuse conceptually or through saved notebook artifacts. Keep implementation in notebooks only.

TASKS
T2.1 — Create notebooks/01_preprocessing_and_lexicon.ipynb. Load the exact approved source files and fields from the Phase 1 manifest. Do not hardcode a guessed schema.

T2.2 — Inspect raw values before transforming them. Document whitespace, casing, Unicode, punctuation, blank entries, duplicates, and malformed records. Apply only justified normalization to lexical lookup keys (for example, consistent Unicode handling, trimming, and case policy). Preserve original raw strings alongside transformed values so every pair can be traced to its source.

T2.3 — Construct candidate variant/canonical pairs. Remove exact duplicate pairs while preserving counts. Identify spelling variants that map to more than one canonical target, canonical forms that have inconsistent representations, empty values, self-pairs, and suspicious records. Do not silently choose one target for an ambiguous variant. Exclude ambiguous mappings from the unambiguous supervised set, but save a separate conflict table with reasons and counts.

T2.4 — Produce an auditable sample: at least 50 randomly selected pairs (or all pairs if fewer), plus examples from conflicts and excluded records. Use a fixed seed. Include original source values and the final pair side by side. Make the sample easy for the human reviewer to inspect.

T2.5 — Add assertions for non-empty strings, unique pairs, and one-to-one variant mapping in the accepted unambiguous set. Report counts at every stage: raw rows, usable rows, duplicate pairs removed, conflicts detected, records excluded, final unique canonical forms, and final unique variants. Counts must come from the actual loaded data.

T2.6 — Save the accepted lexical pairs, conflict records, and preprocessing metadata using the project's existing artifact/path conventions. Keep large/raw data out of Git. Create reports/results/phase_2_lexicon_audit.md and update task status/changelog only for completed work.

PREPROCESSING POLICY
- Do not translate Roman Urdu into Urdu script or English.
- Do not perform grammar correction, semantic paraphrasing, or general-purpose spelling correction.
- Do not discard all punctuation or special tokens from sentiment text. Later sentiment preprocessing must preserve negation and meaningful code-mixed content.
- Unknown tokens must remain unchanged at inference time.

HUMAN APPROVAL GATE H2
Stop and show the reviewer the pair-building logic, counts, 50-pair sample, ambiguous mappings, and exclusions. Ask for approval of the lexical-pair construction before building splits or training baselines. Do not begin Phase 3.

VERIFICATION
Run this notebook from a clean kernel. Re-load saved artifacts in a fresh kernel/session and verify row counts, uniqueness constraints, and hashes/metadata where applicable. Record all actual results and failures.

FINAL REPORT
Follow AGENTS.md. Include files/cells, pair-extraction logic, conflict policy, real counts, commands, verification results, limitations, and 2–4 viva questions. Stop for human review.
```

### Your independent audit

- Manually inspect the 50-pair sample. Are the variant and canonical target genuinely equivalent spellings?
- Inspect all or a representative sample of ambiguous mappings. Confirm they were not silently forced to one target.
- Check whether the transformation is conservative. It must not translate or rewrite meaning.
- Reconcile the count table: every exclusion/removal should have a reason and the arithmetic should make sense.
- Confirm the saved artifact can be loaded independently of notebook memory.

**H2 approval condition:** The accepted mapping policy and sample pairs make linguistic sense. If many pairs are questionable, fix the lexicon before continuing.

---

## 5. Phase 3 — Leakage-safe lexical splits and baselines

### Why this phase matters

A random split of all spelling pairs can put the same spelling in both training and test, making the task artificially easy. The core experiment must test spellings the normalizer did not see, while ensuring the target word itself is represented by another spelling in training. This phase also establishes simple baselines that the learned model must beat.

### Expected outputs

- `notebooks/02_lexical_splits_and_baselines.ipynb`
- Saved train/validation/test split metadata or indices
- Dictionary and edit-distance baseline results
- `reports/results/phase_3_lexical_baselines.md`

### Agent prompt — copy and paste

```text
You are implementing Phase 3 only: Leakage-Safe Lexical Splits and Baselines.

Read AGENTS.md, the approved Phase 2 lexicon audit, and EXPERIMENT_PROTOCOL.md. Check Git status. Use only the approved unambiguous lexical pairs. Do not alter the accepted lexicon without documenting the reason and obtaining review.

OBJECTIVE
Create a reproducible lexical evaluation split that measures generalization to unseen spelling variants of known canonical words, then evaluate simple baselines.

TASKS
T3.1 — Create notebooks/02_lexical_splits_and_baselines.ipynb. Load the saved approved lexical-pair artifact; do not rely on variables from Notebook 01.

T3.2 — Define the primary split at the spelling-variant level within canonical targets: each evaluated canonical target must retain at least one distinct spelling variant in training, while its held-out test spelling itself must not appear in training. Create train, validation, and test partitions with a fixed seed. Ensure that exact variant strings and duplicate pairs cannot leak across partitions. Save explicit split indices/records and metadata.

T3.3 — Report split counts by pairs, distinct variants, and canonical targets. Add assertions that there is no exact variant overlap across train/validation/test and that every primary test target has at least one training variant. If a target has too few variants to support the split, exclude it from the primary test with a documented reason.

T3.4 — Keep a separate optional exploratory split for canonical targets completely absent from training only if the data supports it. Label it clearly as an open-vocabulary setting. Never combine it with the primary unseen-spelling-of-known-word score.

T3.5 — Implement two baselines in the notebook:
(a) dictionary/exact lookup over training variants, with an explicit abstain/unknown result for unseen spellings;
(b) a simple edit-distance nearest-candidate baseline using training variants, mapping the selected training variant to its canonical target. If computationally necessary, use a transparent candidate restriction and document it.

T3.6 — Evaluate exact-match accuracy, character error rate (CER) where meaningful, coverage, and selective accuracy. Define each metric in notebook Markdown. For abstaining predictions, report both coverage and accuracy among covered predictions; do not hide abstentions. Tune any edit-distance threshold on validation only, never test.

T3.7 — Save split metadata and baseline result tables. Produce a report explaining the split construction, leakage checks, baseline behavior, and limitations. Update task status/changelog only for completed tasks.

GUARDRAILS
- The primary task is unseen spelling variants of canonical targets that are still known through other training variants.
- A random pair split without spelling-level leakage checks is not acceptable.
- Never use test results to choose thresholds or alter the split.
- Similarity/distance values are not calibrated probabilities.

VERIFICATION
Run the notebook from a clean kernel. Assert split disjointness, training representation of every primary test canonical target, deterministic split reproduction under the fixed seed, and successful reload of saved split metadata. Record actual results.

STOP after Phase 3. Do not train the character TF-IDF KNN model yet.

FINAL REPORT
Follow AGENTS.md. Include split logic, leakage assertions, baseline definitions, actual scores, files/cells, verification, limitations, and 2–4 viva questions.
```

### Your independent audit

- Confirm a test spelling does not occur in training.
- Confirm each primary test canonical target has at least one different training spelling.
- Ensure a canonical target with only one variant is not somehow scored as an unseen spelling of a known target.
- Verify the dictionary baseline abstains on unseen spellings instead of pretending it normalized them.
- Check that validation, not test, was used for threshold selection.

---

## 6. Phase 4 — Main character n-gram TF-IDF KNN normalizer

### Why this phase matters

This is the main learned spelling normalizer. Character n-grams can capture subword spelling patterns such as repeated letters, alternate vowel sequences, and phonetic-like spelling differences without requiring a GPU or a large language model. Nearest-neighbour matching provides a simple and inspectable method: find the closest training spelling, then return its canonical target. A confidence threshold allows the system to abstain when it is unsure.

### Expected outputs

- `notebooks/03_character_tfidf_knn_normalizer.ipynb`
- Saved vectorizer/model artifacts or a reproducible saved representation
- Validation-selected threshold and test evaluation
- Error-analysis table and `reports/results/phase_4_normalizer.md`

### Agent prompt — copy and paste

```text
You are implementing Phase 4 only: the Main Character n-gram TF-IDF + KNN Normalizer.

Read AGENTS.md, the approved lexical split/baseline results, and EXPERIMENT_PROTOCOL.md. Check Git status. Use the exact Phase 3 train/validation/test split. Do not rebuild or change the test split.

OBJECTIVE
Train and evaluate a CPU-friendly character n-gram TF-IDF nearest-neighbour normalizer for unseen spelling variants of known canonical words.

TASKS
T4.1 — Create notebooks/03_character_tfidf_knn_normalizer.ipynb. Load the approved lexical pairs and saved split metadata from disk. The notebook must work from a clean kernel.

T4.2 — Fit the character TF-IDF vectorizer using training spelling variants only. A documented initial configuration such as char analyzer with n-grams in the 2–5 range is acceptable; any alternatives must be chosen using training/validation evidence. Never fit the vectorizer on test spellings.

T4.3 — For an input spelling, retrieve its nearest training spelling by cosine similarity and return that candidate's canonical target. Handle ties deterministically. Preserve the top similarity score for analysis, but label it “similarity,” not “probability” or “confidence probability.”

T4.4 — Choose an abstention threshold using validation only. Below the threshold, return the original input unchanged or a clearly represented abstention, according to the documented inference contract. Report coverage and selective accuracy at the selected threshold. Do not tune the threshold on test.

T4.5 — Evaluate once on the untouched primary test set. Report exact-match accuracy, CER (with its definition), coverage, selective accuracy, and comparison with the Phase 3 baselines. Keep open-vocabulary results separate if present.

T4.6 — Perform error analysis. Include correct cases, false corrections, missed normalizations, ambiguous/near-tie cases, and abstentions. Provide at least 30 manually inspectable examples where the test set is large enough. Do not selectively show only good predictions.

T4.7 — Save the fitted vectorizer/model and all metadata needed to reproduce inference, including vocabulary/configuration, training split identity, selected threshold, random seed, package versions, and target mapping. Keep model binaries out of Git if the project policy says so. Document how to reload them.

T4.8 — Create reports/results/phase_4_normalizer.md. Update task status/changelog only when tests and clean-kernel execution pass.

GUARDRAILS
- Only training variants may fit the vectorizer and neighbour index.
- Validation selects configuration and abstention threshold.
- Test is final evaluation only.
- Never map an unknown token to a plausible-looking canonical word without adequate evidence; abstention is allowed and desirable.
- Do not call cosine similarity a calibrated probability.

VERIFICATION
Run the notebook from a clean kernel. Add assertions for train-only vectorizer fitting, no test-vectorizer fitting, correct target lookup, deterministic tie handling, and reloadable artifacts. Re-run a small set of known examples after reloading the saved artifacts and compare results.

STOP after Phase 4. Do not begin sentiment classification.

FINAL REPORT
Follow AGENTS.md. Explain the model pipeline in plain language, list hyperparameters and threshold selection, report actual scores, show representative errors, list verification and limitations, and add 2–4 viva questions.
```

### Your independent audit

- Verify the vectorizer was fitted only on training spelling variants.
- Choose 10–20 test examples and manually follow: test spelling → nearest training spelling → mapped canonical target.
- Inspect false corrections carefully. A high score is not enough if the system confidently changes unrelated English words or names.
- Check that low-similarity inputs can be left unchanged/abstained.
- Reload the saved artifact and verify it returns the same output as the notebook's in-memory model.

---

## 7. Phase 5 — Sentiment classification: raw vs normalized

### Why this phase matters

A normalizer is not useful merely because it can standardize words. The research question asks whether normalization helps a downstream task. This phase measures that effect using the same sentiment records and the same train/validation/test indices for both conditions: original text and normalized text.

### Expected outputs

- `notebooks/04_sentiment_classification.ipynb`
- Saved sentiment split indices and metrics
- Logistic Regression and Linear SVM results for raw and normalized text
- Confusion matrices and `reports/results/phase_5_sentiment.md`

### Agent prompt — copy and paste

```text
You are implementing Phase 5 only: Sentiment Classification — Original Text vs Normalized Text.

Read AGENTS.md, the approved Phase 1 data audit, Phase 4 normalizer report, and EXPERIMENT_PROTOCOL.md. Check Git status. Use the approved UCI Roman Urdu sentiment file and the saved Phase 4 normalizer artifact. Do not substitute RUWV-NSR's already-normalized review material as raw text.

OBJECTIVE
Test whether applying the spelling normalizer improves sentiment classification on the UCI Roman Urdu dataset, using identical review splits for the original and normalized conditions.

TASKS
T5.1 — Create notebooks/04_sentiment_classification.ipynb. Load the sentiment data and normalizer artifact from disk. Verify actual text and label columns against the Phase 1 manifest. Do not guess column names.

T5.2 — Inspect labels, class balance, missing text, duplicate records, and empty reviews. Document a conservative policy for unusable records. Keep record IDs or stable row indices so paired comparisons use exactly the same reviews.

T5.3 — Create one reproducible stratified train/validation/test split with a fixed seed. Save the split indices. Use the exact same rows in the original-text and normalized-text conditions. Add assertions proving their index sets match and that no record crosses splits.

T5.4 — Create two text conditions:
(a) original UCI text, with only the minimal, documented representation cleanup needed for the vectorizer;
(b) the same text passed through the approved normalizer. Unknown tokens must remain unchanged. Preserve English/code-mixed tokens, negation, names, numbers, URLs, hashtags, emoji, and punctuation unless a documented rule justifies a change. Do not delete negation words.

T5.5 — Train two CPU-friendly classifiers for each text condition:
- word-level TF-IDF + Logistic Regression;
- word-level TF-IDF + Linear SVM.
Fit each vectorizer on its respective training text only. Tune hyperparameters on validation only. Do not inspect test performance during selection. Keep preprocessing and classifier settings comparable across conditions.

T5.6 — Evaluate the final selected models on the untouched test set. Use macro-F1 as the primary metric because the classes may be imbalanced. Also report per-class precision/recall/F1, accuracy, and confusion matrices. Show original vs normalized results side by side, with the same test review indices.

T5.7 — Include examples where normalization changes a token and show whether the sentiment prediction changes. Include a brief error analysis, especially for negation, code-mixing, short reviews, and neutral sentiment.

T5.8 — Save split metadata and compact metrics/results artifacts. Create reports/results/phase_5_sentiment.md. Update task status/changelog only after clean-kernel verification.

GUARDRAILS
- The same review indices must be used for original and normalized comparisons.
- Fit TF-IDF only on training data for each condition.
- The normalizer must be trained only on the approved lexical training pairs; do not use sentiment test labels to modify it.
- Test data is not for tuning.
- Do not claim normalization improves performance unless the actual held-out metrics support that claim. A neutral or negative result is valid research evidence.

VERIFICATION
Run the notebook from a clean kernel. Assert identical train/validation/test review indices across both conditions, train-only vectorizer fitting, valid label encoding, and consistent test record counts. Record actual results and failures.

STOP after Phase 5. Do not create synthetic corruption experiments yet.

FINAL REPORT
Follow AGENTS.md. Explain the paired comparison, model choices, actual test metrics, per-class behavior, error analysis, leakage checks, limitations, and 2–4 viva questions.
```

### Your independent audit

- Confirm the exact same review IDs appear in raw and normalized test evaluation.
- Check that the TF-IDF vectorizer is not fitted on validation/test text.
- Inspect examples involving negation (for example, a phrase equivalent to “not good”). Confirm preprocessing has not removed or reversed the negation.
- Compare macro-F1, not only accuracy. Inspect per-class scores and confusion matrices.
- Be prepared for the result that normalization does not improve sentiment performance; do not ask the agent to alter the experiment to force a positive result.

---

## 8. Phase 6 — Robustness under synthetic spelling corruption

### Why this phase matters

The central research claim concerns unseen spelling variants. This phase stress-tests sentiment classification by injecting spelling variants that were withheld from normalizer training. It checks whether the normalizer helps when spelling noise is deliberately increased, while recording how much corruption was actually applied.

### Expected outputs

- `notebooks/05_robustness_experiments.ipynb`
- Reproducible corruption configuration and seeds
- Results at nominal 10%, 30%, and 50% corruption levels, with actual achieved rates
- Robustness plots and `reports/results/phase_6_robustness.md`

### Agent prompt — copy and paste

```text
You are implementing Phase 6 only: Robustness Experiments with Synthetic Unseen Spelling Variants.

Read AGENTS.md, EXPERIMENT_PROTOCOL.md, Phase 3 split metadata, Phase 4 normalizer report, and Phase 5 sentiment results. Check Git status. Reuse approved splits and model artifacts; do not alter them to improve scores.

OBJECTIVE
Measure sentiment robustness when sentiment reviews are corrupted using spelling variants withheld from normalizer training, and assess whether normalization recovers some of the lost performance.

TASKS
T6.1 — Create notebooks/05_robustness_experiments.ipynb. Load the approved sentiment split, lexical split, normalizer, and sentiment model artifacts from disk.

T6.2 — Define eligible token positions using a documented, reproducible rule. Create a corruption mapping only from valid lexical pairs whose spelling variants were withheld from normalizer training and are appropriate for the canonical token being replaced. Do not inject arbitrary random character noise and call it the project's unseen-variant experiment.

T6.3 — For nominal corruption levels 10%, 30%, and 50%, replace the corresponding proportion of eligible token positions without replacement. Use fixed seeds and record the number of eligible positions, number actually changed, and actual achieved corruption rate. If a nominal level cannot be reached because the corpus has too few eligible positions, report the limitation rather than pretending it was achieved.

T6.4 — Preserve sentiment labels and stable review IDs. Apply corruption only to text, not labels. Do not use test labels to select corruption patterns or tune the normalizer.

T6.5 — Evaluate a clearly labelled set of conditions on the same test reviews:
(a) original UCI text;
(b) synthetically corrupted text;
(c) corrupted text after normalization.
Where useful, also report normalized original text, but keep the main comparison unambiguous. Reuse the approved sentiment classifiers and avoid retuning them on test results.

T6.6 — Report macro-F1 as primary, along with accuracy and per-class metrics. Plot performance against both nominal and actual corruption rate. Explain whether normalization recovers performance, has no effect, or causes harm. Include examples of successful recovery and harmful false corrections.

T6.7 — Add assertions that all conditions use the same review IDs and labels, that only eligible positions were changed, that injected variants were withheld from normalizer training, and that actual corruption rates are computed from counts rather than copied from nominal targets.

T6.8 — Create reports/results/phase_6_robustness.md and save compact results/configuration artifacts. Update task status/changelog only after verification.

GUARDRAILS
- Corruption variants must be unseen by the normalizer during training.
- Report the actual achieved corruption rate, not just the requested percentage.
- Never change labels or select settings using test performance.
- Keep the corruption process deterministic and inspectable.
- Do not describe synthetic corruption as naturally occurring user data; label it synthetic.

VERIFICATION
Run the notebook from a clean kernel. Reproduce the same corrupted output under the same seed. Assert held-out variant membership, stable IDs/labels, and correct corruption-rate arithmetic. Record actual commands and outcomes.

STOP after Phase 6. Do not build the interactive demo yet.

FINAL REPORT
Follow AGENTS.md. Include corruption design, eligible-token definition, actual rates, all test results, plots, assertions, failure cases, limitations, and 2–4 viva questions.
```

### Your independent audit

- Check that injected variants really were withheld from normalizer training.
- Recalculate one actual corruption rate manually: `changed eligible positions / total eligible positions`.
- Confirm the label and review ID have not changed.
- Inspect several corrupted sentences and their normalized outputs. The result should still express the same sentiment.
- Check the graph uses actual corruption rates or clearly distinguishes nominal from achieved rates.

---

## 9. Phase 7 — Interactive notebook demonstration

### Why this phase matters

A small interactive demo makes the completed pipeline easier to explain in a viva and helps reveal obvious inference failures. It is a demonstration of the trained artifacts, not a separate product or a substitute for evaluation.

### Expected outputs

- `notebooks/06_interactive_demo.ipynb`
- A local `ipywidgets` interface
- Example inputs and documented limitations
- `reports/results/phase_7_demo.md`

### Agent prompt — copy and paste

```text
You are implementing Phase 7 only: Interactive Notebook Demonstration.

Read AGENTS.md, ARCHITECTURE.md, Phase 4 normalizer report, Phase 5 sentiment report, and Phase 6 robustness report. Check Git status. Load only approved saved artifacts. Do not retrain models in the demo notebook unless the artifact is genuinely missing and you stop to report that blocker.

OBJECTIVE
Create a compact local interactive demonstration of Roman Urdu normalization and sentiment prediction inside Jupyter Notebook using ipywidgets.

TASKS
T7.1 — Create notebooks/06_interactive_demo.ipynb. No Streamlit, web server, API service, or standalone .py implementation.

T7.2 — Provide a text input area and a clearly labelled action/control. Display:
- original user-entered text;
- normalized text;
- token-level changes or a concise change summary;
- similarity/abstention information where available, correctly labelled as similarity rather than probability;
- sentiment prediction from the approved trained classifier.

T7.3 — Preserve unknown words and code-mixed text. The demo must not crash on empty input, punctuation-only input, emoji, URLs, or very short text. Add a clear message when the model abstains or when the input has no usable tokens.

T7.4 — Load saved model/vectorizer artifacts from documented project-relative paths. Do not duplicate training code or silently fit a new model inside the demo.

T7.5 — Add a small set of representative examples: ordinary spelling variation, an unseen/abstained word, code-mixed text, and a negation-containing review. Label these as examples, not as evidence of model accuracy.

T7.6 — Document setup and execution instructions. Ensure the notebook runs from a clean kernel in the project's Jupyter environment. Create reports/results/phase_7_demo.md and update task status/changelog only after verification.

GUARDRAILS
- Notebook-only interface using ipywidgets.
- No external API calls or paid services.
- No claim that a demo prediction is guaranteed correct.
- Do not modify approved model artifacts or evaluation results in this phase.

VERIFICATION
Run from a clean kernel. Test normal input, blank input, punctuation/emoji, code-mixed input, and a negation example. Record which widget interactions were actually tested and any environment limitation.

STOP after Phase 7. Do not write the final report until the demo has been reviewed.

FINAL REPORT
Follow AGENTS.md. List artifact paths, user interaction flow, tested edge cases, clean-kernel result, known limitations, and 2–4 viva questions.
```

### Your independent audit

- Restart the kernel and run all cells before testing widgets.
- Try your own Roman Urdu sentence, not just the agent's hand-picked examples.
- Check that unknown words remain unchanged and the interface does not crash on blank input.
- Confirm the demo loads the saved model rather than training a different model behind the scenes.

---

## 10. Phase 8 — Reproducibility, final report, and viva readiness

### Why this phase matters

The final deliverable must be more than a collection of notebooks. Another person should be able to understand the research question, reproduce the experiments, trace results back to saved artifacts, and see the limitations. This phase consolidates evidence; it must not manufacture a better story than the results support.

### Expected outputs

- All project notebooks complete and ordered
- `reports/` containing compact results, figures, and the final research report
- Updated `README.md`, data card, experiment protocol, and changelog as needed
- A final reproducibility/audit report

### Agent prompt — copy and paste

```text
You are implementing Phase 8 only: Reproducibility, Final Reporting, and Viva Readiness.

Read all project documents, all phase reports, all notebooks, and the current Git history/status. Do not alter experimental methodology or model settings merely to improve the narrative. Preserve user work.

OBJECTIVE
Consolidate the completed research into a reproducible, honest, well-documented submission and verify that the project can be rerun from a clean environment using the documented steps.

TASKS
T8.1 — Audit the full notebook sequence:
00_environment_and_data_audit.ipynb
01_preprocessing_and_lexicon.ipynb
02_lexical_splits_and_baselines.ipynb
03_character_tfidf_knn_normalizer.ipynb
04_sentiment_classification.ipynb
05_robustness_experiments.ipynb
06_interactive_demo.ipynb
Verify that each notebook loads required artifacts from disk and does not depend on variables from another notebook's live kernel.

T8.2 — Run every notebook from a clean kernel in the correct order. Record the environment, commands, execution outcome, run time if measured, and any failed/not-run cells. Do not mark the project reproducible if a notebook was not run successfully.

T8.3 — Audit research validity:
- lexical train/validation/test variant leakage;
- train-only fitting of the lexical vectorizer;
- validation-only threshold/hyperparameter selection;
- identical sentiment split IDs for original and normalized comparisons;
- train-only fitting of sentiment TF-IDF vectorizers;
- no use of test labels for tuning;
- withheld variants used in robustness corruption;
- actual corruption rates reported;
- every metric traceable to saved predictions/results.

T8.4 — Consolidate actual results into clear tables and figures. Include lexical baselines vs learned normalizer, raw vs normalized sentiment, and robustness across actual corruption rates. Use only metrics generated by the notebooks. If results are missing or inconsistent, report the gap and fix the upstream notebook rather than typing an assumed number.

T8.5 — Write the final report with: problem statement, research question, motivation, datasets and licenses, preprocessing/lexicon construction, split design, baselines, proposed normalizer, sentiment models, robustness protocol, metrics, results, error analysis, limitations, ethical/data considerations, conclusion, and future work. Keep claims proportional to evidence. State negative or inconclusive results honestly.

T8.6 — Update README.md with the actual project status, environment setup, dataset placement instructions, notebook execution order, artifact locations, and reproducibility instructions. Do not retain placeholder claims or unverified performance numbers.

T8.7 — Check .gitignore and Git contents. Raw datasets and large model binaries should not be accidentally committed. Keep the notebooks, source documentation, and appropriate compact reports/results under version control according to project policy. Do not delete user files.

T8.8 — Create reports/results/final_reproducibility_audit.md and update IMPLEMENTATION_PLAN.md and CHANGELOG.md. Include a final list of limitations and unresolved issues.

T8.9 — Prepare viva material: concise explanation of the research question, why the split is designed this way, how character n-gram TF-IDF + KNN works, why similarity is not probability, why macro-F1 is used, how leakage was prevented, and what the results do and do not establish.

VERIFICATION
Run the complete notebook sequence from clean kernels. Reconcile every figure/table with the underlying saved results. Run git diff --check and inspect git status/diff. Report all checks honestly; do not commit unless explicitly asked by the user.

FINAL REPORT
Follow AGENTS.md. Provide the final file inventory, exact run commands, reproducibility result, research-validity audit, actual findings, limitations, remaining risks, and at least 5 likely viva questions with concise answer outlines. Stop for human review.
```

### Your independent audit

- Start with a clean kernel and run all notebooks in order. Record any notebook that fails.
- Pick one number from each main results table and trace it back to the saved prediction/result file.
- Read the final report's claims and compare them with actual plots/tables. Remove unsupported claims.
- Confirm raw datasets and large model files are not accidentally included in Git.
- Ask yourself whether you can explain the split design and data leakage prevention without reading the notebook.

---

## 11. What you should understand at each checkpoint

You do not need to master every line of code before moving forward. You do need to understand the following minimum concepts:

| Checkpoint | You should be able to explain |
|---|---|
| Phase 1 | Which dataset is used for what, and what the actual files/columns contain |
| Phase 2 | What a variant–canonical pair is, and why ambiguous mappings are excluded |
| Phase 3 | What an unseen spelling variant means, and how the split prevents leakage |
| Phase 4 | Character n-grams, TF-IDF, cosine similarity, nearest neighbour, and abstention |
| Phase 5 | TF-IDF classification, Logistic Regression, Linear SVM, macro-F1, and paired test indices |
| Phase 6 | Synthetic corruption, held-out variants, and actual corruption rate |
| Phase 7 | How saved model artifacts are loaded for inference |
| Phase 8 | Which results support the research question and what the limitations are |

For each phase, read the agent's explanation and ask about concepts you cannot explain. You can ask me to translate any technical section into easy Roman Urdu with a small example. Do not simply accept a technical explanation because it sounds sophisticated.

## 12. A practical rule for deciding whether a phase is complete

A phase is complete only when all four conditions hold:

1. **Implementation:** The expected notebook/artifacts exist and follow the project constraints.
2. **Execution:** The notebook runs from a clean kernel, or any blocker is explicitly documented.
3. **Research audit:** The phase-specific leakage/data-quality/logic checks pass.
4. **Human understanding:** You can explain the phase's purpose, inputs, outputs, and at least its central technical idea.

If the first three pass but you do not yet understand the concepts, the implementation can be technically ready while your learning review remains open. Ask questions before the final viva preparation. Do not let the agent mark a phase complete merely because it generated files.

---

## 13. One-line phase sequence

**Audit environment → inspect real datasets → build and audit lexical pairs → create leakage-safe splits and baselines → train the character n-gram normalizer → compare raw and normalized sentiment → stress-test unseen spelling corruption → build the notebook demo → reproduce and report the research honestly.**

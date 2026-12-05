# Product Requirements Document (PRD)

**Product:** Beyond the Spellings — Roman Urdu Normalization and Sentiment Robustness Demo  
**Status:** Approved project direction; detailed implementation is pending dataset inspection.  
**Primary users:** Student, supervisor, viva evaluators, and demo users.

## 1. Problem statement

Roman Urdu has no universally enforced spelling standard. The same word can appear in multiple Latin-script forms. Text classification models may treat these forms as different features, reducing consistency and robustness. The project will test whether a carefully designed normalizer improves sentiment classification and robustness to previously unseen spelling variants.

## 2. Goals

- Build a reproducible word-level Roman Urdu normalization pipeline.
- Compare a dictionary baseline, edit-distance baseline, and at least one learned character-level method.
- Preserve unknown/ambiguous words instead of forcing unsafe corrections.
- Train comparable sentiment classifiers on raw and normalized UCI reviews.
- Test robustness under controlled spelling corruption with held-out variants.
- Produce report-ready metrics, error examples, and a local demo.
- Keep the full MVP runnable on CPU.

## 3. Non-goals

- Universal Roman Urdu spell-checking.
- Full contextual language understanding.
- Translation into Urdu script.
- Grammar correction or semantic rewriting.
- Commercial-grade moderation or sentiment decisions.
- Proving normalization always improves classification.

## 4. Functional requirements

### FR-01: Dataset inspection
The system must inspect downloaded source files and report filenames, sheets, dimensions, columns, dtypes, missing values, duplicate rows, and label distributions.

### FR-02: Reproducible preprocessing
The system must transform the RUWV-NSR word variation table into deduplicated `(variant, canonical)` pairs and record conflicts. It must retain a traceable mapping from processed rows to source rows where feasible.

### FR-03: Leakage-safe lexical split
The system must create train/validation/test variant splits within canonical target groups. Every evaluated canonical target must have at least one independent spelling example in training. Test variants must not appear in normalizer training.

### FR-04: Baseline normalizers
Implement:
- exact dictionary lookup;
- edit-distance nearest-canonical lookup with a configurable acceptance threshold and abstention;
- a character n-gram learned/exemplar baseline, preferably TF-IDF + cosine nearest-neighbour/KNN.

### FR-05: Conservative sentence normalization
Normalize token by token while preserving punctuation, token order, and unknown tokens. Record original token, proposed token, confidence/score, and decision (changed/unchanged/abstained).

### FR-06: Sentiment pipeline
Train at least Logistic Regression and Linear SVM on the official UCI sentiment corpus, subject to file verification. Use identical stratified data indices in raw and normalized conditions.

### FR-07: Controlled robustness evaluation
Create corrupted copies of test reviews using held-out variant forms. Evaluate raw and normalized pipelines at multiple achieved corruption levels, preserving sentiment labels.

### FR-08: Metrics and reporting
Report normalization exact-match accuracy and CER; sentiment accuracy, macro precision, macro recall, macro-F1, per-class F1, and confusion matrices. Report coverage/abstention rates for normalization.

### FR-09: Demo
Provide an interactive local Jupyter notebook demonstration with text input, original/normalized comparison, token-level changes, sentiment output, and a clear uncertainty disclaimer.

### FR-10: Reproducibility
Provide setup/run commands, seeds, package versions, dataset manifest, experiment configuration, saved metrics, and a README.

## 5. Non-functional requirements

- CPU-first; no GPU is mandatory.
- No external paid API or remote inference service.
- No user input is stored or transmitted by the demo unless explicitly approved.
- Deterministic results where practical via fixed seeds.
- Raw datasets must remain untouched and excluded from version control.
- All project-owned Python implementation must live in numbered Jupyter notebooks; do not create standalone `.py` files or `src/`, `tests/`, or `app/` code directories.
- Important data and normalization edge cases must be covered by validation/assertion cells inside the relevant notebooks. Each notebook must pass Restart Kernel and Run All.

## 6. MVP acceptance criteria

The MVP is accepted only when all are true:

1. Both source datasets have been downloaded or imported, and actual schemas are documented.
2. RUWV word pairs are generated with duplicate/conflict reports.
3. A lexical test split contains unseen variants of canonical words present in training; exact input leakage is zero.
4. Dictionary, edit-distance, and character n-gram methods run on the same lexical test set.
5. Unknown/ambiguous tokens can be left unchanged.
6. UCI raw and normalized sentiment experiments use identical review split indices.
7. Controlled corruption uses variants withheld from normalizer training.
8. Metrics and confusion matrices are saved to files, not only printed.
9. Notebook validation/assertion cells pass, and each notebook runs from a clean kernel.
10. Notebook-based interactive demo runs locally without a separate `.py` entry point.
11. Data attribution and limitations are documented.
12. No fabricated or unverified results appear in the report.

## 7. Prioritization

### Must have
Data inspection, lexical pair construction, leakage-safe splits, baseline normalizers, one learned normalizer, raw/normalized sentiment comparison, controlled robustness test, metrics, README, notebook validation/assertion cells.

### Should have
Notebook-based interactive demo, token-level explanations, confidence/abstention analysis, manual error audit.

### Could have
BiLSTM/seq2seq normalizer, confidence calibration, bootstrap confidence intervals, additional sentiment model, optional comparison with a contextual transformer.

### Won't have in MVP
Cloud hosting, large transformer fine-tuning, mobile app, API integration, live social-media scraping, user accounts, database.

## 8. Key risks and mitigations

| Risk | Mitigation |
|---|---|
| Lexicon coverage low on UCI text | Measure coverage before committing to downstream claims; use controlled perturbation to test the normalizer independently. |
| Many ambiguous mappings | Flag conflicts; exclude them from supervised evaluation or require abstention. |
| Too few variants per canonical word | Report eligible group counts; only include groups with enough forms in unseen-variant testing. |
| Normalizer damages English/code-mixed words | Preserve unknown tokens; add code-mixed and punctuation tests. |
| Leakage inflates scores | Follow `EXPERIMENT_PROTOCOL.md`; test split integrity in code. |
| No measurable sentiment improvement | Report honestly and analyze coverage/error categories. |
| Advanced model exceeds time/hardware | Classical ML MVP is sufficient; deep model is optional. |

## 9. Definition of done

A project is done when the MVP acceptance criteria are met, experiments can be rerun from documented commands, the student has reviewed all key claims, and the final report distinguishes measured evidence from limitations and future work.

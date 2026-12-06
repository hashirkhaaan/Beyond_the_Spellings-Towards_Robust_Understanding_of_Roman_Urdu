# Phase 0 — Project and Specification Audit

**Audit scope:** T0.1, project specification and scope  
**Reviewed:** 5 December 2026  
**Sources:** `AGENTS.md`, `README.md`, and the project documents listed below. This audit records what those documents specify; it does not claim that datasets, schemas, labels, or experimental results have been verified.

## Research problem and question

Roman Urdu has spelling variation in Latin script: the same intended word can have multiple written forms. That variation can fragment text features used by sentiment models. The primary question is whether lexical normalization improves downstream sentiment classification, especially when test text contains spelling variants not seen during normalizer training.

The narrower research contribution is a transparent evaluation of held-out spellings of known lexical targets, paired raw-versus-normalized sentiment experiments, and controlled spelling-corruption robustness tests. The project must acknowledge prior Roman Urdu normalization and sentiment research; it must not claim to invent normalization, be the first system, or guarantee an improvement.

## Intended datasets and roles

| Source described in project documentation | Intended role | What remains unverified |
|---|---|---|
| RUWV-NSR, Mendeley Data Version 5 ([source](https://data.mendeley.com/datasets/v5jfhsvtmd/5), DOI `10.17632/v5jfhsvtmd.5`) | Primary source of spelling-variant-to-canonical lexical supervision. Its separate review resource is described as already spelling-normalized and is not the raw sentiment evaluation source. | File identity/version, actual headers/sheets, contents, schema, license metadata, counts, duplicates, ambiguity and checksum. |
| UCI Roman Urdu Data Set ([source](https://archive.ics.uci.edu/dataset/458/roman+urdu+data+set), DOI `10.24432/C58325`) | Downstream sentiment corpus, documented as review/comment text and Positive/Negative/Neutral labels. | Actual file identity, columns, labels, missing values, duplicates, class counts and checksum. |

Repository listing revealed candidate files under `data/raw/` by filename only. No dataset file was opened, parsed, hashed, or transformed for this task. Dataset descriptions in the project docs are plans/source-page descriptions, not observed local-file facts. Confirm both source versions and schemas at Phase 1's H1 gate before implementation.

## Proposed methods and experiment design

### Normalization

The intended normalizer is conservative, lexical, and context-light; it is not translation, Urdu-script transliteration, grammar correction, or semantic rewriting. Planned comparisons are:

1. Exact dictionary lookup from training spellings.
2. Edit-distance matching with an acceptance threshold/margin and abstention.
3. The primary learned method: character n-gram TF-IDF with cosine nearest-neighbour/KNN over training spellings. Similarity must not be presented as a calibrated probability.

Unknown, ambiguous, English/code-mixed, named, numeric, URL, hashtag, emoji, punctuation, and uncertain tokens should generally remain unchanged. Preserve token order, punctuation and negation. Thresholds are selected on validation data, not the final test set.

### Lexical evaluation and leakage controls

The primary lexical test withholds distinct spelling forms within canonical groups, while retaining at least one different training spelling for every tested canonical target. This tests an unseen spelling of a known item, not an unseen target class. Ambiguous inputs are excluded from ordinary supervised evaluation or separately reported. Train/validation/test inputs must not overlap, and each tested target must have training support.

Report exact-match accuracy, character error rate (CER), coverage, selective accuracy, abstention and error examples. Avoid reporting accuracy alone.

### Sentiment and robustness

The planned sentiment baselines are word-level TF-IDF with Logistic Regression and Linear SVM, implemented with training-only vectorizer fitting. Raw and normalized conditions reuse identical deterministic stratified review indices and initially matched model settings.

Natural-data results are separate from synthetic-corruption results. Controlled test corruptions use spelling forms held out from normalizer training, preserve labels, and report eligible-token counts and achieved (not just nominal) corruption rates. Sentiment reporting includes accuracy, macro precision/recall/F1, per-class results and confusion matrices. No test-set tuning or unsupported improvement claim is allowed.

## Locked scope, implementation and resource limits

- **Notebook-only implementation:** all project-owned Python implementation belongs in numbered `.ipynb` notebooks. Do not add standalone Python source, `src/`, `tests/`, `app.py`, or Streamlit. Supporting Markdown, configuration, data manifests and experiment outputs are allowed.
- **CPU-first:** classical ML is the MVP. No GPU, paid API, cloud account or large language model is required. Deep learning is optional and requires student approval if it materially adds cost or setup.
- **Data handling:** raw originals stay unchanged; do not upload them or commit them by default. Inspect actual files before assuming schemas. Record provenance, license, checksum and observed schema in the manifest.
- **Reproducibility:** fixed seeds, persisted split manifests, dataset/code/config provenance, train-only fitting, clean-kernel notebook execution, validation assertions and saved metrics are required.
- **Research integrity:** distinguish measurements from assumptions/examples; report failures and limitations; do not fabricate results, human review, annotations or statistical significance.

## Decisions requiring student approval

The accepted decisions in `docs/DECISIONS.md` lock the title/scope, limited contribution, dataset roles (subject to file inspection), character TF-IDF/cosine KNN as the main MVP learned baseline, within-canonical held-out-variant split, shared sentiment splits, held-out corruption source, CPU-first scope, conservative abstention, and notebook-only implementation.

Ask the student before changing the research question/title, replacing or adding datasets, changing the primary split or metric, using external services/uploading data, making substantial label edits/exclusions, adding a materially more expensive model, or claiming novelty, superiority or statistical significance. H1 requires student confirmation of source identity and observed schema; H2 and H3 require human review as described in the plan. Human annotation/review must not be attributed to the student or a reviewer without their confirmation.

## Open questions, risks and prerequisites

- Verify local files correspond to the intended releases; collect retrieval dates, licenses, checksums and actual observed schemas.
- Determine actual lexical conflicts, duplicate rates, groups with enough distinct variants, and whether validation/test partitions are feasible.
- Confirm actual UCI fields and sentiment labels before coding assumptions.
- Measure lexical coverage and eligible corruption rates; limited coverage may limit downstream claims.
- A nearest-neighbour method can make false corrections, especially on code-mixed English, names and short forms; abstention and error review are important.
- Duplicate spellings/reviews, ambiguous mappings, split overlap, vectorizer fitting on test data, and corruption-lexicon leakage can inflate results.
- The observed computer has a 4-core CPU, about 13.92 GiB reported installed memory, and 14.35 GiB free on C:. Keep processing and generated artifacts modest; do not infer runtime performance before measuring.
- Before experiments, install the documented dependencies into the existing virtual environment, inspect datasets in the planned audit notebook, and receive H1 approval. None of those Phase 1 activities was started here.

## Phase 0 outcome

The specification and scope are documented from the project sources. Dataset contents and experiment outcomes remain unverified. T0.1 and T0.2 evidence is recorded in `docs/IMPLEMENTATION_PLAN.md`; Phase 1 remains not started and awaits its defined prerequisites and human gate.

# Technical Architecture

## 1. High-level pipeline

```text
RUWV-NSR word variations                 UCI Roman Urdu sentiment reviews
          |                                               |
          v                                               v
  Dataset inspection                                Dataset inspection
          |                                               |
          v                                               v
  Variant/canonical pairs                           Review cleaning
          |                                               |
          v                                               |
  Conflict analysis                                      |
          |                                               |
          v                                               |
  Variant-level split                                    |
          |                                               |
          v                                               |
  +-------------------------------+                       |
  | Dictionary baseline            |                       |
  | Edit-distance baseline         |                       |
  | Character TF-IDF + cosine KNN  |                       |
  +-------------------------------+                       |
          |                                               |
          v                                               |
  Token normalizer --------------------------------------+
                                                          |
                           +------------------------------+
                           |
                  Raw vs normalized text
                           |
                           v
              TF-IDF + Logistic Regression / Linear SVM
                           |
                           v
                 Sentiment metrics and errors
                           ^
                           |
      Held-out spelling corruption generator (test only)
```

## 2. Notebook organization (locked constraint)

All project-owned Python code must live in Jupyter notebook (`.ipynb`) code cells. Do not create standalone `.py` files, `src/`, `tests/`, `app.py`, or a Streamlit application. The numbered notebooks are the implementation source of truth:

- `notebooks/00_environment_and_data_audit.ipynb`: environment checks, CSV/Excel inspection, schema and data-quality audit, manifest generation.
- `notebooks/01_preprocessing_and_lexicon.ipynb`: safe text handling, lexical pair construction, duplicate and ambiguity analysis.
- `notebooks/02_lexical_splits_and_baselines.ipynb`: deterministic split construction, dictionary baseline, edit-distance baseline, shared metrics.
- `notebooks/03_character_tfidf_knn_normalizer.ipynb`: learned character n-gram TF-IDF + cosine KNN normalizer, validation tuning, final lexical evaluation.
- `notebooks/04_sentiment_classification.ipynb`: raw and normalized word-TF-IDF sentiment classifiers with paired splits.
- `notebooks/05_robustness_experiments.ipynb`: held-out spelling corruption and robustness matrix.
- `notebooks/06_interactive_demo.ipynb`: local notebook-based input, normalization, token decisions, and sentiment demonstration (for example using `ipywidgets`).

Each notebook should define its own small, documented functions where needed and save outputs to explicit paths under `data/processed/`, `models/`, or `reports/`. Later notebooks should consume those saved artifacts rather than rely on hidden in-memory variables from a previous kernel. Avoid needless code duplication, but do not create Python modules to share code.

Run each notebook top-to-bottom from a clean kernel using **Restart Kernel and Run All**. Put test-like checks and assertions in notebook cells and record their results. Do not rely on a user manually executing cells in a special order.

Supporting non-code files are allowed: `requirements.txt`, Markdown documentation, CSV/JSON manifests and results, plots, and saved model artifacts.

## 3. Normalizer interface

A useful interface is:

```python
normalize_token(token: str) -> TokenDecision
normalize_text(text: str) -> NormalizationResult
```

`TokenDecision` should include:
- `original_token`
- `normalized_token`
- `changed: bool`
- `accepted: bool` or a clear decision status
- `score: float | None`
- `method: str`
- `reason: str | None`

`NormalizationResult` should include:
- original text;
- normalized text;
- token decisions;
- changed-token count;
- abstained-token count;
- coverage/acceptance summary.

A model must be able to abstain and preserve the original token. Do not make confidence scores from edit-distance or cosine similarity look like calibrated probabilities. Name them `score` or `similarity`, unless calibration has been evaluated.

## 4. Primary learned method choice

Start with **character n-gram TF-IDF + cosine nearest-neighbour/KNN over training spelling examples**. This is CPU-friendly and can rank known canonical targets using spelling similarity. It is an exemplar-based supervised method: each training variant has its canonical target label.

Why not make multiclass Linear SVM the sole required method? The lexicon has relatively few variants per canonical target and a large number of possible canonical targets. A fixed multiclass classifier can be brittle for sparse classes. It may be added as an optional comparison after verifying class counts and split feasibility.

The implementation agent must evaluate this method against dictionary and edit-distance baselines; it must not assume it will win.

## 5. Sentence-level normalization

- Use a tokenizer that can preserve punctuation and the original separators, or write a tested tokenizer/restorer.
- Apply normalization only to candidate tokens that meet the configured rules.
- Preserve tokens outside the known Roman Urdu candidate space.
- Preserve negation and common function words unless a validated lexicon mapping explicitly supports them.
- Record every modification for auditability.

## 6. Sentiment model architecture

Use scikit-learn `Pipeline` objects so vectorizer fitting happens only on training text. Suggested baselines:
- word-level TF-IDF + Logistic Regression;
- word-level TF-IDF + Linear SVM;
- optionally combine word and character features after a basic baseline is working.

Use the same review split indices in raw and normalized conditions. Use the same model hyperparameters initially so the comparison isolates the impact of normalization. If tuning is required, tune each condition only on training/validation data and report the procedure.

## 7. Experiment artifacts

Store machine-readable outputs such as:
- `reports/results/data_audit.json`
- `reports/results/lexicon_conflicts.csv`
- `reports/results/lexical_split_manifest.json`
- `reports/results/normalization_metrics.csv`
- `reports/results/sentiment_metrics.csv`
- `reports/results/robustness_metrics.csv`
- `reports/results/error_audit.csv`
- `reports/figures/*.png`

Store dataset filenames, versions, checksums, random seeds, and model configurations alongside experiment results.

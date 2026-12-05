# Architecture Decision Record (ADR) Log

This file records research and technical decisions. New decisions should be appended with date, status, rationale, and consequences. Do not silently reverse an accepted decision.

## ADR-001 — Project title and scope

- **Status:** Accepted
- **Decision:** Use the title “Beyond the Spellings: Towards Robust Understanding of Roman Urdu”. Technical subtitle: “Machine Learning-Based Text Normalization and Its Impact on Sentiment Classification”.
- **Rationale:** Memorable title while retaining a clear academic description.
- **Consequence:** The project must focus on lexical normalization and measurable downstream NLP effects.

## ADR-002 — Primary research contribution

- **Status:** Accepted
- **Decision:** Focus on held-out spelling-variant generalization and the effect of normalization on sentiment robustness, not on claiming a first Roman Urdu normalizer.
- **Rationale:** Prior work already studies Roman Urdu/Hindi normalization and sentiment analysis.
- **Consequence:** Literature review must acknowledge prior normalization/sentiment work. Evaluation protocol is the distinguishing contribution.

## ADR-003 — Dataset roles

- **Status:** Accepted, subject to file inspection
- **Decision:** Use RUWV-NSR Version 5 word variation resource for lexical supervision and UCI Roman Urdu Data Set for downstream three-class sentiment evaluation.
- **Rationale:** The RUWV-NSR page describes a word-variation table and a separately normalized review resource; UCI describes 20,000 raw comments/reviews tagged Positive, Negative, Neutral.
- **Consequence:** Do not treat RUWV-NSR's normalized reviews as raw text. Inspect actual files before setting filenames or columns.

## ADR-004 — Main learned normalizer

- **Status:** Accepted for MVP, may be revisited after inspecting class counts
- **Decision:** Primary learned baseline is character n-gram TF-IDF + cosine nearest-neighbour/KNN over training spelling forms. Dictionary and edit-distance are required baselines. Linear SVM and character seq2seq/BiLSTM are optional extensions.
- **Rationale:** CPU-friendly and suitable for an exemplar-based mapping problem with a large number of target words and few examples per target.
- **Consequence:** Report similarity as a score, not a calibrated probability. Use an acceptance threshold and abstention.

## ADR-005 — Lexical split strategy

- **Status:** Accepted
- **Decision:** Hold out spelling variants within each eligible canonical-word group while retaining at least one other spelling example for that canonical target in training.
- **Rationale:** The primary task is to generalize to an unseen spelling of a known lexical item. Holding out entire canonical classes would make a fixed-vocabulary normalizer unable to predict those labels and would test a different open-vocabulary problem.
- **Consequence:** Groups with too few distinct variants cannot contribute to the held-out-variant test. Report eligible group and token counts. Ambiguous mappings are excluded or separately tested.

## ADR-006 — Downstream sentiment split

- **Status:** Accepted
- **Decision:** Use one deterministic, stratified review split and reuse the exact same indices for raw and normalized conditions.
- **Rationale:** A paired comparison is needed to attribute differences to preprocessing rather than split composition.
- **Consequence:** Fit TF-IDF only on each condition's training text. Do not tune on the final test set.

## ADR-007 — Robustness corruption source

- **Status:** Accepted
- **Decision:** Build controlled corrupted test reviews by replacing eligible canonical tokens with spelling variants withheld from normalizer training.
- **Rationale:** This isolates the impact of spelling variation and prevents the normalizer from memorizing the test corruptions.
- **Consequence:** Use a fixed random seed and report both requested and achieved corruption rates. The corruption generator must not change labels.

## ADR-008 — CPU-first implementation

- **Status:** Accepted
- **Decision:** No GPU or paid API is required for the MVP. Build classical ML first; deep learning is optional.
- **Rationale:** Keep the project feasible and reproducible on a student laptop.
- **Consequence:** Do not introduce large models or unnecessary infrastructure before the MVP works.

## ADR-009 — Conservative normalization

- **Status:** Accepted
- **Decision:** Unknown, ambiguous, English, named-entity, URL, numeric, and uncertain tokens should generally remain unchanged. The system must support abstention.
- **Rationale:** A normalizer that changes every token can damage code-mixed text and meaning.
- **Consequence:** Measure normalization coverage and inspect false corrections, not accuracy alone.

## ADR-010 — Student approval boundaries

- **Status:** Accepted
- **Decision:** Dataset replacement, research-question changes, external API use, substantial label edits/exclusions, expensive model additions, and novelty/statistical claims require student approval.
- **Rationale:** The student owns the project and must be able to defend it.
- **Consequence:** The agent may make routine engineering choices but must record nontrivial decisions.


## ADR-011 — Notebook-only implementation

- **Status:** Accepted
- **Decision:** All project-owned Python implementation must be written in Jupyter notebooks (`.ipynb`). Do not create standalone `.py` files, Python scripts, a `src/` package, a separate `tests/` package, or an `app.py`/Streamlit app.
- **Rationale:** The student wants the entire ML/NLP implementation to remain visible, executable, and explainable in notebooks as part of the academic learning process.
- **Consequence:** Organize the work into numbered phase notebooks; explain code in Markdown cells; add validation/assertion cells; run every notebook from a clean kernel using Restart Kernel and Run All; persist intermediate results as documented CSV/JSON/model artifacts. The interactive demo must also run in a notebook. This trades some modularity and conventional software packaging for transparency and a notebook-centered workflow.

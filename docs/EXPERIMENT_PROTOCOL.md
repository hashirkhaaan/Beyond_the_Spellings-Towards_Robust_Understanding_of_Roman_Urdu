# Experiment Protocol

This is the source of truth for splits, comparisons, metrics, and leakage prevention. If the agent proposes a different protocol, it must explain why and obtain student approval before implementing it.

## 1. Research hypotheses

- **H1 (normalization):** A learned character-level method can normalize some held-out spelling variants more accurately than the simple baselines.
- **H2 (downstream):** Normalization may improve sentiment macro-F1 on the UCI dataset; the direction and size of the effect must be measured, not assumed.
- **H3 (robustness):** Controlled spelling corruption may reduce raw sentiment performance, and a normalizer may recover some performance when the corruption variants were not used to train it.
- **H4 (trade-off):** Aggressive normalization may increase coverage but also produce false corrections; abstention thresholds create a coverage-versus-error trade-off.

## 2. Lexical-pair construction

1. Inspect the actual RUWV file and identify the `Var-*` and canonical/common fields from observed headers, not assumed names.
2. For each non-empty variant cell, create a pair `(variant, canonical)`.
3. Normalize only safe representation details such as Unicode normalization, trim, and case policy. Do not remove meaningful letters/digits or collapse repeated letters without an explicit experiment.
4. Deduplicate exact `(variant, canonical)` pairs.
5. Detect cases where one normalized input variant maps to more than one canonical target.
6. Mark ambiguous inputs. Do not use them as ordinary supervised examples or ordinary held-out test cases unless the task explicitly evaluates ambiguity/abstention.
7. Keep a source-row identifier or traceability reference where possible.

## 3. Primary lexical split: unseen variants of known words

The primary generalization question is: can the model map a spelling form it did not train on to a canonical word for which it has seen at least one other spelling example?

Procedure:
1. Group pairs by canonical target.
2. Within each group, identify distinct, unambiguous input variants.
3. Only groups with at least two usable variants are eligible for an unseen-variant test.
4. Reserve at least one variant for training in every evaluated canonical group.
5. Hold out one or more distinct variants for test; if enough variants exist, reserve a validation form too. The exact per-group rule must be deterministic and documented.
6. Verify zero exact input-variant overlap between normalizer train/validation/test.
7. Verify each lexical test target has at least one training example.
8. Report groups/variants excluded due to one-example groups, conflicts, or data quality.

Do not split by canonical group for the primary test. That would make the target class unseen and measure open-vocabulary transfer, not unseen spelling of a known word. An optional open-vocabulary abstention experiment can be reported separately.

## 4. Normalization methods

### Baseline A: exact dictionary
Build lookup from training variants only. Unknown forms remain unchanged.

### Baseline B: edit distance
Search among canonical candidates available from training. Use a configurable distance/similarity threshold and a margin between best and second-best candidate. If confidence is inadequate, abstain. Do not blindly replace all unknown tokens.

### Main learned baseline: character n-gram TF-IDF + cosine nearest-neighbour/KNN
Fit character n-gram vectorizer on training spelling examples only. Use cosine similarity to retrieve candidate training forms and vote/rank canonical labels. Candidate score is not a calibrated probability. Tune acceptance threshold on validation only.

### Optional extensions
- Linear SVM only if data support and class distribution permit meaningful fitting/evaluation.
- Character-level BiLSTM/seq2seq only after the full MVP is stable and the student approves the added complexity.

## 5. Normalization metrics

Report:
- exact-match accuracy on held-out spelling variants;
- character error rate (CER) between prediction and canonical target;
- accepted/changed/abstained token counts;
- coverage (fraction accepted for normalization);
- accuracy on accepted tokens (selective accuracy);
- false-correction examples, especially English/code-mixed tokens.

Do not report only accuracy: a system that abstains on nearly everything could appear accurate on the tiny subset it changes.

## 6. UCI sentiment dataset preparation

1. Inspect exact columns and observed labels.
2. Remove or resolve exact duplicate rows only after reporting counts and checking label conflicts.
3. Preserve the original review text in a separate column.
4. Create a deterministic stratified train/validation/test split (suggested 70/15/15) and save row IDs/indices.
5. Use the same split IDs across raw and normalized conditions.
6. Fit all TF-IDF vectorizers only on each condition's training split.
7. Keep the test split untouched until final evaluation.

## 7. Paired sentiment experiments

Use the same classifier family and initial hyperparameters for both conditions.

- **S0 Raw:** train classifier on raw training reviews; test on raw test reviews.
- **S1 Normalized:** normalize train/validation/test using the fitted normalizer; train classifier on normalized training reviews; test on normalized test reviews.

Report the difference in macro-F1 and per-class metrics. A secondary fixed-model experiment may apply a normalizer only at inference, but it must be labeled separately because train/test preprocessing mismatch is not the primary comparison.

## 8. Controlled robustness experiment

1. Use only the held-out lexical spelling variants from the lexical test partition as corruption forms.
2. Identify canonical-token occurrences in the UCI sentiment test reviews that have an eligible held-out variant.
3. Replace a reproducible subset of eligible occurrences at nominal levels such as 10%, 30%, and 50%.
4. Record the actual percentage of eligible token occurrences changed; it may differ from nominal if not enough eligible tokens exist.
5. Keep labels unchanged because the intended transformation is spelling-only. Manually inspect a small sample to ensure meaning is retained.
6. Do not expose these held-out variants to the normalizer's fit/training data or threshold tuning.
7. Compare raw and normalized sentiment pipelines on original and corrupted test data.

The core matrix:
- raw-trained classifier on original raw test;
- raw-trained classifier on corrupted raw test;
- normalized-trained classifier on normalized original test;
- normalized-trained classifier on normalized corrupted test.

Optionally evaluate corrupted raw input after normalization against the normalized-trained sentiment classifier.

## 9. Sentiment metrics

Required:
- accuracy;
- macro precision;
- macro recall;
- macro-F1;
- per-class precision/recall/F1;
- confusion matrix.

Optional:
- weighted-F1;
- bootstrap confidence intervals for paired macro-F1 differences;
- error slice analysis by review length and corruption level.

## 10. Error analysis

Manually inspect a modest, disclosed sample (for example 100 token decisions and 50 sentence predictions) with a Roman Urdu-fluent reviewer. The student must perform or arrange this review; the agent must not claim that a human reviewed anything unless the student confirms it.

Categories to record:
- correct normalization;
- wrong canonical target;
- ambiguous word;
- English/code-mixed word changed incorrectly;
- named entity changed incorrectly;
- negation/function word changed;
- unknown word appropriately preserved;
- sentiment error caused by normalization;
- sentiment error unrelated to normalization.

## 11. Reproducibility record

For every experiment, save:
- dataset source/version/file hash;
- row counts after each filtering stage;
- random seed;
- split manifest;
- normalizer type and hyperparameters;
- threshold selected on validation;
- sentiment vectorizer/classifier settings;
- package versions;
- command used;
- metrics and output filenames.

## 12. Claims policy

Do not say normalization “improves” sentiment classification unless the measured results support that claim. If improvement is absent or limited, say so and analyze possible causes such as lexical coverage, class imbalance, token ambiguity, or domain differences.

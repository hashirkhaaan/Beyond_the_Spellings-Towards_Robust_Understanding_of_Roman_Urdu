# Project Context

## Identity

**Poetic title:** Beyond the Spellings: Towards Robust Understanding of Roman Urdu  
**Technical subtitle:** Machine Learning-Based Text Normalization and Its Impact on Sentiment Classification

## One-paragraph context

Roman Urdu users write the same intended word in multiple Latin-script forms. For example, one user may write `bohat`, another `bohot`, and another `bht`. This variation can fragment lexical features in traditional NLP pipelines. The project builds and evaluates a conservative Roman Urdu lexical normalizer, then measures whether normalization improves sentiment classification and robustness to spelling variants not used to train the normalizer.

## Core question

Does a learned Roman Urdu spelling normalizer improve downstream sentiment classification, particularly under controlled spelling variation that is unseen during normalizer training?

## Sub-questions

1. How well do dictionary, edit-distance, and character n-gram methods normalize held-out variants of known canonical words?
2. Does normalization improve sentiment macro-F1 on the UCI Roman Urdu sentiment dataset?
3. How much does spelling corruption reduce sentiment performance?
4. Can a normalizer trained without seeing the corruption variants recover some of that lost performance?
5. What types of words should the system abstain from normalizing?

## Project boundaries

In scope:
- Latin-script Roman Urdu lexical spelling normalization.
- Conservative word-level normalization with an abstention option.
- Three-class sentiment classification using the UCI dataset, if schema and labels match its official description.
- Controlled spelling corruption using held-out variations from RUWV-NSR.
- CPU-friendly classical ML and optional small neural extension.
- Reproducible notebook-based experiments and a local interactive Jupyter notebook demonstration.

Out of scope for the MVP:
- Urdu script transliteration.
- English-to-Urdu translation or general-purpose translation.
- Full grammar correction or paraphrasing.
- Sarcasm detection, toxicity detection, fake news detection, or chatbot features.
- Claims of universal Roman Urdu standardization.
- Production deployment or handling real personal user data.

## Dataset roles

### RUWV-NSR (Mendeley Data, Version 5)
Use the word-variation resource as the primary source of spelling-variant-to-common-form pairs. The dataset page describes 5,244 unique Roman Urdu words and 19,527 spellings/variants across the resource. Its review resource contains 28,090 reviews whose spellings are described as normalized; therefore, those reviews are not the main source of raw downstream sentiment text.

### UCI Roman Urdu Data Set
Use this as the downstream review/comment sentiment corpus. The official page describes 20,000 text records, two string values per record (review/comment and sentiment), Positive/Negative/Neutral labels, no missing values, and CC BY 4.0 licensing. Verify actual downloaded file columns and labels.

## Research gap / contribution positioning

Roman Urdu normalization and Roman Urdu sentiment classification already have prior research. The project must not claim to be the first normalizer or first normalization-plus-sentiment study. The defensible semester contribution is a transparent, reproducible evaluation focusing on:
- held-out spelling variants of known canonical words;
- an explicit abstention policy for uncertain/unknown tokens;
- paired raw-versus-normalized sentiment experiments;
- controlled test-time spelling corruption using variants never shown to the normalizer;
- error analysis showing when normalization helps and when it harms.

## Intended user experience

A user enters a Roman Urdu sentence. The application displays:
1. original input;
2. normalized sentence;
3. token-level changes and abstentions;
4. predicted sentiment and model confidence/probability;
5. a short note that the system is a research prototype and may leave uncertain words unchanged.

## Hardware and execution assumptions

Default target is a regular student laptop with CPU-only execution. No paid APIs, GPU, cloud platform, or hosted LLM is required. Optional neural models must not block the classical-ML MVP.

## Success philosophy

A scientifically honest result where normalization yields small improvement, no improvement, or even harms some examples is still a valid project if the experiment is controlled and the explanation is sound. The goal is not to force a positive result; it is to measure the effect accurately.

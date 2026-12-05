# Research Notes and References

## Positioning

Roman Urdu text normalization and sentiment analysis are not new research areas. Prior work has proposed normalization schemes for Roman Hindi/Urdu and evaluated their effects on sentiment classification. Later research has also explored Roman Urdu sentiment classification, including neural architectures. The project's defensible contribution is narrower: a transparent and leakage-aware evaluation of held-out spelling variants and controlled downstream sentiment robustness using two publicly documented datasets.

## Key references and sources

1. **RUWV-NSR dataset, Version 5** — Mudasar Ahmed, Mendeley Data, published 7 October 2024, DOI: 10.17632/v5jfhsvtmd.5. Describes 5,244 unique words, 19,527 spelling variants, and 28,090 spelling-normalized sentiment reviews across five classes. License: CC BY 4.0.  
   <https://data.mendeley.com/datasets/v5jfhsvtmd/5>

2. **Dataset article: “A dataset of Roman Urdu text with spelling variations for sentence level sentiment analysis”** — Data in Brief, Volume 57, December 2024, article 111170, DOI: 10.1016/j.dib.2024.111170. Describes the dataset collection and expert sentiment annotation.  
   <https://www.sciencedirect.com/science/article/pii/S2352340924011326>

3. **UCI Roman Urdu Data Set** — Zareen Sharf (2017), UCI Machine Learning Repository, DOI: 10.24432/C58325. UCI describes 20,000 records, review/comment text and sentiment, Positive/Negative/Neutral classes, and CC BY 4.0.  
   <https://archive.ics.uci.edu/dataset/458/roman+urdu+data+set>

4. **“An unsupervised lexical normalization for Roman Hindi and Urdu sentiment analysis”** — Information Processing & Management. Describes TERUN, lexical normalization, and downstream sentiment classification. This establishes that normalization plus sentiment analysis has prior art.  
   <https://www.sciencedirect.com/science/article/pii/S0306457320308633>

5. **“Attention-Based RU-BiLSTM Sentiment Analysis Model for Roman Urdu”** — Applied Sciences, 2022. Discusses Roman Urdu spelling variability and sentiment classification.  
   <https://www.mdpi.com/2076-3417/12/7/3641>

## What not to claim

Do not claim:
- “first Roman Urdu normalizer”;
- “first normalization and sentiment system”;
- “universal Roman Urdu spelling standard”;
- “works for every dialect, domain, or code-mixed sentence”;
- “normalization improves sentiment accuracy” before results are measured.

## Safe contribution wording

“This project evaluates character-level lexical normalization for Roman Urdu under held-out spelling variation and measures its downstream effect on three-class sentiment classification, including robustness tests with controlled spelling corruption.”

## Literature review checklist

- Summarize at least 3–5 directly relevant papers/dataset articles.
- Compare each paper's task, data, method, evaluation, and limitation.
- Identify what is already established and what this project will test differently.
- Use the original paper rather than relying solely on abstracts/snippets.
- Verify complete bibliographic details before final submission.

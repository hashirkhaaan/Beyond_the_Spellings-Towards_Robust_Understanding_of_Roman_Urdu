# Data Card and Source Instructions

**Verification date:** 15 November 2026  
**Important:** Public dataset pages were checked, but the downloadable files have not yet been inspected in this project workspace. The implementation agent/student must verify the actual file contents before relying on any filename or schema.

## Dataset A — RUWV-NSR (Mendeley Data, Version 5)

- **Official page:** <https://data.mendeley.com/datasets/v5jfhsvtmd/5>
- **DOI:** `10.17632/v5jfhsvtmd.5`
- **Published:** 7 October 2024 (Version 5)
- **Contributor:** Mudasar Ahmed
- **License shown on page:** CC BY 4.0
- **Page description:** An Excel resource with columns `Var-1` through `Var-5` and `common`; 5,244 unique Roman Urdu words and 19,527 word spellings/variants. A second review resource contains 28,090 sentiment-labelled reviews in five classes and is described as spelling-normalized.
- **Primary project use:** Word-variation pairs for lexical normalizer training/evaluation.
- **Do not assume:** Exact downloadable filename, sheet name, column capitalization, missing value representation, or whether every row has all five variants.
- **Do not use normalized review resource as raw review input.** It may be used for descriptive context or an explicitly separate supplementary experiment, but not as evidence of raw-text normalization impact.

### Download instructions
1. Open the official Mendeley page.
2. Select “Download All” and download Version 5.
3. Extract the archive into a temporary location.
4. Put the original archive and extracted source files into `data/raw/` (keep originals unchanged).
5. Run the dataset-inspection task before selecting file/sheet names in code.
6. Record retrieval date and SHA-256 checksum.

## Dataset B — UCI Roman Urdu Data Set

- **Official page:** <https://archive.ics.uci.edu/dataset/458/roman+urdu+data+set>
- **DOI:** `10.24432/C58325`
- **Creator:** Zareen Sharf
- **Dataset citation shown by UCI:** Sharf, Z. (2017). Roman Urdu Data Set. UCI Machine Learning Repository.
- **License shown by UCI:** CC BY 4.0
- **Official description:** 20,000 records; two string values per record (comment/review and sentiment); Positive, Negative, and Neutral labels; no missing values reported; CSV file described as 1.6 MB.
- **Primary project use:** Downstream three-class sentiment classification.
- **Do not assume:** Exact column labels or that all records remain perfectly clean after download. Inspect the actual CSV.

### Download options

Option A: Download the CSV using the official UCI dataset page.

Option B: Use the official `ucimlrepo` interface:

```python
from ucimlrepo import fetch_ucirepo

roman_urdu = fetch_ucirepo(id=458)
X = roman_urdu.data.features
y = roman_urdu.data.targets
print(roman_urdu.metadata)
print(roman_urdu.variables)
print(X.head())
print(y.head())
```

The student/agent must save an unchanged local source copy and record its checksum before preprocessing.

## Compatibility and coverage gate

Before committing to downstream impact claims, calculate:
- token-level coverage of UCI reviews by the unambiguous RUWV canonical vocabulary;
- percentage of review tokens eligible for controlled corruption;
- percentage of review records containing at least one eligible token;
- English/code-mixed token rate if measurable.

If lexical coverage is low, do not hide it. Keep the lexical normalization benchmark as a valid core result and limit sentiment conclusions to covered cases or the controlled corruption experiment. Ask the student before replacing the sentiment corpus or broadening the project.

## Attribution

Include attribution and links to both datasets in the final report and repository README. Check the official pages at submission time for any license/version changes. Do not strip dataset metadata or attribution notices.

## Sources checked

- RUWV-NSR Version 5: <https://data.mendeley.com/datasets/v5jfhsvtmd/5>
- UCI Roman Urdu Data Set: <https://archive.ics.uci.edu/dataset/458/roman+urdu+data+set>

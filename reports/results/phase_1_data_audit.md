# Phase 1 — Dataset Acquisition and Inspection

**Audit date:** 2026-12-06  
**Status:** Phase 1 audit and documentation complete; H1 conditionally approved by the student on 2026-12-06. The RUWV local provenance/completeness caveat remains open for final research reporting. No preprocessing or Phase 2 implementation has started.

## Scope and method

The audit recursively inventoried `data/raw/` and inspected every local CSV file. No TSV or Excel workbook was present, so there were no Excel sheets to enumerate. The three source files were already present; no download was attempted. Original files were not edited.

The clean-kernel notebook uses the existing `.venv`, detects CSV encoding and delimiter, checks header evidence against actual records, reports shapes/columns/dtypes/nulls/duplicates, shows small clipped/redacted samples, and records parse warnings. It does not clean or normalize rows, build a lexicon, split data, train models, or calculate research performance metrics. The machine-readable observations and hashes are in [`data/manifest.json`](../../data/manifest.json); the executable audit is [`notebooks/00_environment_and_data_audit.ipynb`](../../notebooks/00_environment_and_data_audit.ipynb).

## Files found under `data/raw/`

| Exact relative path | Filename | Extension | Size |
|---|---|---:|---:|
| `data/raw/.gitkeep` | `.gitkeep` | none | 0 bytes |
| `data/raw/ruvw_nar/Roman Urdu reviews Dataset with English translation.csv` | `Roman Urdu reviews Dataset with English translation.csv` | `.csv` | 4,634,827 bytes |
| `data/raw/ruvw_nar/Roman Urdu words and English Translation with spelling variation.csv` | `Roman Urdu words and English Translation with spelling variation.csv` | `.csv` | 210,192 bytes |
| `data/raw/uci/Roman Urdu DataSet.csv` | `Roman Urdu DataSet.csv` | `.csv` | 1,628,349 bytes |

SHA-256 hashes for all files are recorded in the manifest. No source download receipt or retrieval date was available; retrieval dates are therefore marked unknown, not inferred from file timestamps.

## Official source and version evidence

### RUWV-NSR

The [official Mendeley Version 5 page](https://data.mendeley.com/datasets/v5jfhsvtmd/5) identifies RUWV-NSR Version 5, DOI `10.17632/v5jfhsvtmd.5`. Its published description reports 5,244 unique Roman Urdu words, 19,527 spelling forms, and 28,090 sentiment reviews; it describes a five-variation/common-word resource and a separate review resource described as spelling-normalized. The student confirms that the official Version 5 record states **CC BY 4.0**. The student's review also identifies the associated 2024 article, [“A dataset of Roman Urdu text with spelling variations for sentence level sentiment analysis”](https://www.sciencedirect.com/science/article/pii/S2352340924011326), as confirming the seven-column lexical schema.

The student accepts the two files under `data/raw/ruvw_nar/` as the intended RUWV-NSR candidates. Their **exact local-file provenance and completeness are not independently verified** without a retained download receipt or direct comparison with the official Version 5 archive. The official page describes the lexical resource as Excel-based, while the local lexical file is CSV; it has **5,219 rows**, compared with **5,244 unique words** in the published description. This 25-row discrepancy remains unresolved. Do not invent or recover missing rows without the official source archive. The review file has 28,090 rows, matching the published count, but row-count agreement alone does not prove provenance.

The user-confirmed field roles are `Common` = canonical/common Roman Urdu spelling, `var-1` through `var-5` = spelling variants, and `English Translated` = English gloss. The review fields are `ROMAN URDU REVIEWS`, `TRANSLATED IN ENGLISH `, and `SENTIMENT`; this resource is already spelling-normalized and is not naturally raw/noisy sentiment input. Per the student's review, the five sentiment-category counts correspond to the published distribution after accounting for capitalization and the single `Neative` typo. Original field names, label forms, and raw values remain unchanged.

### UCI Roman Urdu Data Set

The [official UCI dataset page](https://archive.ics.uci.edu/dataset/458/roman+urdu+data+set) identifies dataset 458, DOI `10.24432/C58325`, cites Sharf (2017), gives a donated date of 2018-08-28, names `Roman Urdu DataSet.csv`, and states CC BY 4.0. The student accepts the local file as the intended UCI candidate. The official metadata describes two string values per record and no missing values; these descriptions differ from the actual local file observations below.

## Observed local schemas

### RUWV review resource candidate

File: `data/raw/ruvw_nar/Roman Urdu reviews Dataset with English translation.csv`  
Observed shape: **28,090 rows × 3 columns**. All columns have pandas dtype `str`; null counts are zero in all three columns. Exact duplicate-row count: **1,268**.

| Column | Dtype | Nulls |
|---|---|---:|
| `ROMAN URDU REVIEWS` | `str` | 0 |
| `TRANSLATED IN ENGLISH ` | `str` | 0 |
| `SENTIMENT` | `str` | 0 |

Observed `SENTIMENT` values (exact spelling/case retained):

| Value | Rows |
|---|---:|
| `neutral` | 6,445 |
| `very positive` | 5,008 |
| `Positive` | 4,548 |
| `very negative` | 4,313 |
| `Negative` | 3,975 |
| `negative` | 2,060 |
| `positive` | 1,740 |
| `Neative` | 1 |

This is the RUWV review resource described by the source as spelling-normalized; it must not be represented as naturally raw/noisy sentiment input.

### RUWV word-variation resource candidate

File: `data/raw/ruvw_nar/Roman Urdu words and English Translation with spelling variation.csv`  
Observed shape: **5,219 rows × 7 columns**. All columns have pandas dtype `str`. Exact duplicate-row count: **0**.

| Column | Nulls | Null percentage |
|---|---:|---:|
| `var-1` | 0 | 0.0000% |
| `var-2` | 376 | 7.2044% |
| `var-3` | 1,965 | 37.6509% |
| `var-4` | 3,405 | 65.2424% |
| `var-5` | 4,275 | 81.9122% |
| `Common` | 1 | 0.0192% |
| `English Translated` | 1 | 0.0192% |

Student-confirmed field roles: `Common` is the canonical/common-word field; `var-1` through `var-5` are spelling-variant fields. `English Translated` is an English gloss, not a Roman Urdu variant field. This approval does not resolve the local-versus-published row-count discrepancy or exact local-file provenance.

### UCI sentiment resource candidate

File: `data/raw/uci/Roman Urdu DataSet.csv`  
Observed shape: **20,229 rows × 3 fields**. The file has no header row; the first record contains a review and the value `Positive`, which repeats in the same field in following records. The notebook therefore retains the first record as data despite `csv.Sniffer` suggesting a header.

| Observed field position | Dtype | Nulls | Inspection candidate |
|---|---|---:|---|
| `0` | `str` | 1 | Review/comment text, based on long, high-cardinality values |
| `1` | `str` | 0 | Sentiment label, based on observed values |
| `2` | `str` | 20,222 (99.9654%) | Legacy `unknown` field, identified from the cited literature; this is a positional interpretation, not a header observed in the local CSV |

Exact duplicate-row count: **543**. The seven non-null values in field `2` are dash-only strings (safe samples recorded in the manifest); their meaning is not known. The cited literature identifies the original column's role, not what these seven local cell values represent.

Observed field `1` label values:

| Value | Rows |
|---|---:|
| `Neutral` | 8,929 |
| `Positive` | 6,013 |
| `Negative` | 5,286 |
| `Neative` | 1 |

The observed row count is 20,229 rather than the official page's stated 20,000 instances. The UCI page describes two string values per record and no missing values, but the inspected file has three fields, one missing review/comment value, and 20,222 nulls in the mostly-empty third field. The publisher-hosted Aziz et al. PDF confirms the legacy column role: on page 173, the original dataset is described as having `tweet`, `sentiment`, and `unknown` columns; on page 174, the authors state that `unknown` was removed during preprocessing. The bibliography uses the PDF title-page author order and publication details: Sameen Aziz, Saleem Ullah, Faheem Mushtaq, Bushra Mughal, and Sabih Zahra (2020), “Roman Urdu sentiment analysis using Machine Learning with best parameters and comparative study of Machine Learning algorithms,” *Pakistan Journal of Engineering and Technology*, Volume SI, Number 01, 172–177. [DOI: 10.51846/vol3iss2pp172-177](https://doi.org/10.51846/vol3iss2pp172-177). The journal landing page displays Volume 3, Issue 2, while the PDF header displays Volume SI, Number 01; this discrepancy is recorded without reconciliation, and the bibliography follows the PDF. This Aziz et al. paper is distinct from Irfan Qutab, Khawar Iqbal Malik, and Hira Arooj (2020), “Sentiment Analysis for Roman Urdu Text over Social Media, a Comparative Study” ([arXiv:2010.16408](https://arxiv.org/abs/2010.16408)), which is a different publication. The local CSV is headerless, so `unknown` is a literature-supported interpretation of positional field 2, not an observed column header. The field remains unchanged in this audit. The exact meaning of the seven dash-only values in the local file remains unknown. The file also has one `Neative` label; no values were corrected or removed.

## Parse and data-quality notes

- All three files were comma-delimited CSVs. The RUWV review CSV decoded as `latin-1`; the lexical CSV and UCI CSV decoded as `utf-8-sig`.
- Header detection required evidence beyond `csv.Sniffer`: recognizable header labels were retained as headers for the two RUWV CSVs, while the UCI first row was retained as data because its `Positive` value repeated in the same position. These decisions and warnings are recorded in the notebook and manifest.
- No malformed-width records or blank CSV records were observed. The UCI third field is mostly null with seven dash-only values.
- Label spellings/case are reported exactly. In particular, `Neative` occurs once in each of the two review-labelled files; no label consolidation or correction was performed.
- The raw source files remain unchanged; their SHA-256 hashes were rechecked after inspection.

## H1 — Conditional student approval recorded

On 2026-12-06, the student accepted the local RUWV-NSR files and UCI CSV as the intended research-data candidates, confirmed the field interpretations described above, and confirmed CC BY 4.0 on the official Mendeley Version 5 record. The signed decision is also recorded in [`docs/HUMAN_TASKS.md`](../../docs/HUMAN_TASKS.md) and [`data/manifest.json`](../../data/manifest.json).

The approval retains these unresolved caveats:

1. RUWV exact local-file provenance is not independently verified without a retained receipt or direct comparison with the official Version 5 archive.
2. The local lexical CSV has 5,219 rows versus 5,244 unique words in the published description. The missing 25 entries are not inferred or fabricated.
3. UCI metadata describes two string values and no missing values, while the local file has three fields and substantial missingness. Field 2 is identified as the legacy `unknown` field based on the cited 2020 study, but is preserved unchanged in this audit.
4. Retrieval dates remain unknown because no receipt or reliable retrieval record was retained. SHA-256 values are file-integrity identifiers, not proof of source provenance.

No preprocessing, label correction/consolidation, duplicate removal, or Phase 2 work was authorized or performed.

## Execution and validation

From the repository root, the notebook was run from a fresh kernel using the project-specific `.venv` kernel:

```powershell
.\.venv\Scripts\jupyter.exe nbconvert --to notebook --execute --inplace --ExecutePreprocessor.kernel_name=roman-urdu-project --ExecutePreprocessor.timeout=300 notebooks\00_environment_and_data_audit.ipynb
```

It inspected **3 tabular files / 3 file-sheet records** and completed its file-read, schema/shape, duplicate-count, and source-hash assertions. `nbformat` validation passed; there were **0 notebook execution errors**. The kernel emitted Windows ZeroMQ/Proactor transport warnings, which did not prevent execution and are not dataset parse warnings.

Environment: Python 3.13.7; NumPy 2.5.5; pandas 3.1.2; scikit-learn 1.9.1; matplotlib 3.11.2; openpyxl 3.1.5; JupyterLab 4.6.7; ipykernel 7.4.0; ipywidgets 8.1.9.

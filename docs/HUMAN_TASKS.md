# Student Responsibilities and Approval Gates

The coding agent can accelerate implementation, but the student remains the researcher and project owner. You need to do the following so you can defend the work in your viva.

## A. What you must do yourself

### Before implementation
1. Create/open a Git repository and place this project pack at its root.
2. Download RUWV-NSR Version 5 from <https://data.mendeley.com/datasets/v5jfhsvtmd/5>.
3. Download UCI Roman Urdu Data Set from <https://archive.ics.uci.edu/dataset/458/roman+urdu+data+set> or use the official `ucimlrepo` method.
4. Put unchanged original files in `data/raw/`. Do not rename columns or edit source files.
5. Tell the agent the exact local filenames if it cannot see the files.

### After dataset inspection
6. Open the agent's data audit report and confirm the correct files/columns were selected.
7. Review a sample of RUWV variant-to-common mappings. Flag incorrect or ambiguous pairs.
8. Check the UCI sentiment labels and class distribution. Confirm that the task is three-class sentiment.

### During experiments
9. Keep a copy of the split manifests and experiment result CSVs.
10. Review the normalizer's false corrections, especially English terms, names, negation, numbers, and code-mixed sentences.
11. Manually inspect a disclosed sample (suggested: 100 token decisions and 50 sentence predictions) with someone fluent in Roman Urdu if possible. Record who reviewed it, how it was sampled, and the outcomes. If no fluent second reviewer is available, state that limitation rather than inventing inter-annotator agreement.
12. Do not change the final test data or thresholds after viewing test results.

### Before submission/viva
13. Run the complete documented pipeline yourself at least once.
14. Understand every model and metric used. Ask the agent for a plain-language explanation where needed.
15. Verify dataset citations, licenses, source versions, and attribution.
16. Read the limitations and ensure the report does not exaggerate results.
17. Be able to explain why some words are left unchanged and why normalization can sometimes hurt sentiment classification.

## B. Decisions requiring your approval

Approve or reject these explicitly:
- source dataset files and versions;
- any change to the research question/title;
- any replacement/additional dataset;
- any major exclusion or manual relabeling;
- any external API or upload of data;
- any GPU/deep learning extension that adds substantial time or setup;
- final split strategy and evaluation metrics if the agent proposes changing this protocol;
- final novelty claims and conclusions.

## C. What the agent should do

- Inspect files, write code, build tests, run experiments, generate figures/tables, and document results.
- Keep the backlog updated.
- Explain technical choices and likely viva questions after every phase.
- Ask you only for information or approval that cannot be inferred safely.
- Never claim you personally downloaded, reviewed, annotated, or approved something unless you did.

## D. Weekly review routine

At the end of each week, ask the agent for:
1. completed task IDs and evidence;
2. pending/blocked tasks;
3. exact commands and test output;
4. important files changed;
5. decisions requiring your approval;
6. five viva questions from the week's work.

## E. How you can learn from the agent's implementation

After each phase:
1. Ask it to explain the code path from input to output.
2. Re-implement one small function yourself without copying.
3. Change one safe parameter and observe the impact.
4. Explain one failure case in your own words.
5. Do not move to the next phase until you can describe what the current phase achieved.

## F. Human sign-off log

The agent should add date, reviewed artifact, decision, and student notes below when you approve a gate.

| Gate | What you reviewed | Status | Date/notes |
|---|---|---|---|
| H1 | Dataset identity and observed schema | Conditionally approved | 2026-12-06 — Student accepted the local RUWV-NSR and UCI files as intended candidates and confirmed the field interpretations. RUWV exact local provenance/completeness and the 5,219-vs-5,244 lexical count remain unresolved. UCI field 2 is identified as the legacy `unknown` field based on Aziz et al. (2020), distinct from arXiv:2010.16408, and remains preserved unchanged. See `reports/results/phase_1_data_audit.md`. |
| H2 | Lexical pairs and conflicts | Pending | |
| H3 | Sample normalization outputs | Pending | |
| H4 | Final research claims and report | Pending | |

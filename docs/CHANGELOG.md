# Changelog

All meaningful repository changes should be recorded here.

## 2026-12-06 — Final Phase 1 literature review

- Updated the UCI field-2 interpretation based on the publisher-hosted Aziz et al. (2020) PDF: page 173 identifies the original `tweet`, `sentiment`, and `unknown` columns; page 174 says the authors removed `unknown` during preprocessing.
- Recorded the PDF title-page author order, DOI, pages, and its Volume SI, Number 01 header. The journal landing page displays Volume 3, Issue 2; the discrepancy is preserved, with PDF details preferred in the bibliography. The Aziz et al. paper is distinct from Qutab et al., arXiv:2010.16408.
- Kept the interpretation of the original third-column role separate from the unknown meaning of the seven dash-only values in the local CSV.
- Kept field 2 unchanged and preserved the UCI-versus-local metadata discrepancy.
- Reaffirmed Phase 1 audit/documentation completion and conditional H1 approval. RUWV exact local provenance and lexical completeness (5,219 observed rows versus 5,244 published unique words) remain open caveats for final reporting; no preprocessing or Phase 2 work was started.

## 2026-12-06 — H1 review and Phase 1 provenance corrections

- Recorded the student's conditional H1 approval for the observed RUWV-NSR and UCI candidates and field interpretations.
- Updated the RUWV-NSR license to CC BY 4.0 based on the student's confirmation of the official Mendeley Version 5 record; retrieval date remains unknown and exact local-file provenance remains unverified.
- Documented the unresolved 5,219-local-row versus 5,244-published-word discrepancy and the UCI two-field/no-missing metadata versus the local three-field file, noting that field 2's interpretation was tentative at that review and was later updated with the citation recorded above.
- Recorded the associated RUWV lexical/review field roles and the student's note on review sentiment-count correspondence without changing raw values or files.
- Updated the notebook's manifest-generation metadata, manifest, audit report, implementation evidence, and H1 sign-off log. No preprocessing or Phase 2 work was started.

## 2026-12-06 — Phase 1 dataset and environment audit

- Installed the dependencies already declared in `requirements.txt` into the existing `.venv` and registered the `roman-urdu-project` Jupyter kernel.
- Added and clean-kernel-ran `notebooks/00_environment_and_data_audit.ipynb`; it inspected all three local CSVs, applied explicit header detection, and recorded schema, missingness, duplicate rows, safe samples, labels, warnings, and assertions.
- Created `data/manifest.json` with official source references, local file hashes/sizes, observed schemas, package versions, and explicit unknowns. Retrieval dates remain unverified; RUWV-NSR local Version 5 identity and its source-stated license remain unresolved.
- Added `reports/results/phase_1_data_audit.md` and allowed this human-maintained report through `.gitignore`.
- Updated Phase 1 task evidence and statuses in `docs/IMPLEMENTATION_PLAN.md`; H1 remains pending student confirmation. No preprocessing, modeling, research metrics, or Phase 2 work was performed.

## 2026-12-05 — Phase 0 project and environment audit

- Recorded the specification, research design, fixed decisions, approval gates, risks, and unverified dataset assumptions in `reports/results/agent_startup_audit.md`.
- Recorded observed local Windows/Python/Git/hardware/Jupyter findings and existing-environment setup instructions in `reports/results/environment.md`.
- Added bounded CPU-first notebook/analysis dependencies in `requirements.txt`; did not install packages.
- Updated setup instructions and allowed the two human-maintained Phase 0 reports to be version-controlled.
- Marked T0.1 and T0.2 complete with evidence; Phase 1 remains not started.

## 2026-11-15 — Initial project handoff pack

- Added project context, PRD, architecture, decisions, experiment protocol, data card, implementation backlog, student responsibilities, and research notes.
- Verified official dataset descriptions and licenses for RUWV-NSR Version 5 and UCI Roman Urdu Data Set.
- Clarified that RUWV-NSR's review resource is described as spelling-normalized and should not be treated as raw review text.
- Locked primary lexical split to held-out variants within canonical groups, retaining training support for each tested canonical target.
- Locked the CPU-first MVP and conservative normalization with abstention.

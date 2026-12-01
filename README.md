# ADR Identification Basics

**Trainee:** Samuel Enrique C. Patoc  
**Program:** Workora Pharmacovigilance Internship  
**Submission Proof (PDF Placeholder):** [Download ADR Identification Basics Report (PDF)](./reports/ADR_Identification_Basics_Report.pdf) *(Placeholder — attach exported PDF report here)*

---

## Objective
Analyze the 18 synthetic clinical intake records provided in the **Workora Synthetic Pharmacovigilance Training Pack** (`case_scenarios.csv` and `field_guide.csv`) to verify minimum valid Individual Case Safety Report (ICSR) elements, correlate medication intake timelines with symptom onset dates, differentiate suspect products from concomitant medicines, evaluate severity versus regulatory seriousness, and compile a structured ADR identification summary table[cite: 1, 2, 3].

## Repository Structure
* `README.md` – Project overview, pharmacovigilance governance rules, minimum valid case framework, and PDF report link placeholder.
* `case_scenarios.md` – Complete de-identified dataset reference (`SYN-PV-001` through `SYN-PV-018`) and completed **Minimum Valid Case Field Guide** (`field_guide.csv`) mapping source evidence[cite: 2, 3].
* `adr_identification_analysis.md` – Case-by-case timeline correlation, suspect vs. co-medication evaluation, pharmacological mechanism classification, severity vs. regulatory seriousness assessment, rationale/limitations, and the structured ADR Identification Summary Table[cite: 1, 2].
* `reports/ADR_Identification_Basics_Report.pdf` – *(Placeholder path for final PDF submission proof)*.

## Core Pharmacovigilance Governance & Rules Applied
In accordance with the **Workora Synthetic Pharmacovigilance Training Pack** (`README.txt`) and standard ICH E2D / WHO-UMC principles[cite: 1]:
1. **Educational & De-Identified Scope:** Every case (`SYN-PV-001` to `SYN-PV-018`) is fictional and de-identified for educational analysis only, not clinical care or regulatory submission[cite: 1, 2].
2. **Minimum Valid Case Verification (`field_guide.csv`):** All 18 cases are evaluated against the four mandatory validity criteria (**Identifiable patient**, **Identifiable reporter**, **Suspect product**, and **Adverse event**) plus the three supporting fields (**Chronology**, **Seriousness**, and **Outcome**)[cite: 2, 3].
3. **Preserve Unknown Facts as Unknown:** Missing clinical details (e.g., `Sex = Unknown`, `Dechallenge = Unknown`, `ConcomitantMedicines = None reported`, unrecorded medical history) are explicitly retained as `Unknown` rather than assumed[cite: 1, 2].
4. **Do Not Infer Causation from Reporting Frequency:** Each case is assessed individually on pharmacological mechanism, temporal onset, and dechallenge/rechallenge evidence rather than raw counts in the training pack[cite: 1, 2].
5. **Distinguish Clinical Severity from Regulatory Seriousness:** Evaluates clinical intensity/limitations separately from regulatory seriousness tiers (`Not serious`, `Medically important`, and `Hospitalisation`)[cite: 1, 2].
6. **Document Rationale & Limitations:** Explicitly notes synthetic dataset anomalies (such as atypical dose–indication pairings or conflicting dechallenge/rechallenge/outcome entries) as analytical limitations rather than altering source data[cite: 1, 2].

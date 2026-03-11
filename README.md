# Systematic Review and Meta-Analysis: History-Taking and Symptom Assessment in Interstitial Lung Diseases (ILD)

**Status:** Setup & Protocol Phase  
**PROSPERO Registration:** [Insert Link/Registration Number Here Once Approved]  
**Primary Investigator:** [Your Name]  
**Collaborators:** [Add Team Members]  

---

## 📋 Project Overview
Interstitial Lung Diseases (ILDs), such as Idiopathic Pulmonary Fibrosis (IPF), Hypersensitivity Pneumonitis (HP), and occupational pneumoconiosis, present significant diagnostic challenges. While High-Resolution Computed Tomography (HRCT) and pathology are standard diagnostic pillars, the initial clinical interview is critical for identifying environmental exposures, occupational hazards, and systemic autoimmune triggers. 

This systematic review and meta-analysis evaluates the diagnostic accuracy, reliability, and clinical utility of various history-taking modalities (structured questionnaires, digital triage, occupational exposure checklists, and clinical algorithms) compared to standard diagnostic benchmarks in adult ILD patients.

## 🎯 PICO Framework
* **Population (P):** Adults (≥ 18 years) evaluated for suspected or confirmed ILD (including IPF, HP, sarcoidosis, pneumoconiosis, and CTD-ILD) in outpatient, specialized ILD, or occupational health settings.
* **Index Test (I):** Standardized history-taking tools, structured symptom questionnaires (e.g., K-BILD, UCSD SOBQ), occupational exposure checklists, AI-assisted digital triage, or specific clinical interview algorithms.
* **Comparison (C):** Multidisciplinary Team (MDT) consensus diagnosis, HRCT findings, surgical lung biopsy, or standard unstructured clinical interviews.
* **Outcomes (O):** Diagnostic accuracy (Sensitivity, Specificity, PPV, NPV, AUC), test reliability (test-retest), validity (correlation coefficients), and operational efficiency (time to completion).

## 🔬 Methodology
This review is conducted in accordance with the **PRISMA** (Preferred Reporting Items for Systematic Reviews and Meta-Analyses) guidelines.

1.  **Search Strategy:** Comprehensive searches across PubMed/MEDLINE, Embase, and the Cochrane Central Register of Controlled Trials (CENTRAL). 
2.  **Screening:** Conducted independently by two reviewers using [Rayyan / Covidence]. Disagreements resolved by a third reviewer.
3.  **Data Extraction:** Standardized extraction of study characteristics, patient demographics, index test details, and 2x2 contingency table data.
4.  **Risk of Bias:** Quality of included diagnostic studies will be assessed using the **QUADAS-2** tool.
5.  **Statistical Analysis:** Pooled sensitivity, specificity, and Summary Receiver Operating Characteristic (sROC) curves will be generated using [R / RevMan]. Heterogeneity assessed via the I-squared statistic.

## 📂 Repository Structure
*Keep your project files organized by placing them in the following folders:*

```text
├── 01_Protocol/
│   ├── PROSPERO_Registration_Draft.pdf
│   └── PRISMA_Checklist.pdf
├── 02_Search_Strategies/
│   ├── PubMed_Search_String.txt
│   ├── Embase_Search_String.txt
│   └── Cochrane_Search_String.txt
├── 03_Screening/
│   ├── Inclusion_Exclusion_Criteria.md
│   └── Raw_Exported_Results/
├── 04_Data_Extraction/
│   ├── Data_Extraction_Template.xlsx
│   └── QUADAS2_Risk_of_Bias_Template.xlsx
├── 05_Analysis/
│   ├── R_scripts/
│   └── Forest_Plots/
└── 06_Manuscript/
    ├── Drafts/
    └── Figures_and_Tables/

# Cancer Care Intelligence: EHR Analytics – REAL DATA PACKAGE

This repository is built **entirely from the provided dataset** (`cancer_diagnosis_data.csv`). No synthetic records are included. Data has been cleaned and standardized for Power BI analysis.

## Deliverables
- **Data/ehr_cancer_patients_clean.csv** – cleaned, standardized, analysis-ready dataset (units normalized: mm assumed)
- **Docs/insights_kpis.csv** – KPIs from the real data (total patients, malignant %, avg tumor size in mm, survival %)
- **Docs/project_summary.pdf** – one-page executive summary
- **Docs/screenshots/** – charts generated from the real data for quick review
- **PowerBI/** – add your `.pbix` after importing the clean CSV

## Quickstart (Power BI Desktop)
1. Get Data → Text/CSV → `Data/ehr_cancer_patients_clean.csv`
2. Create visuals similar to `Docs/screenshots`
3. Save as `Cancer_Insights.pbix` in `PowerBI/`

> Source fields detected from your file and mapped to the model: Patient_ID<-Patient_ID, Age<-Age, Gender<-Gender, Biopsy_Result<-Biopsy_Result, Treatment<-Treatment, Response_to_Treatment<-Response_to_Treatment, Survival_Status<-Survival_Status.

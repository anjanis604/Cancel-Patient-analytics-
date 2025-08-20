# Power BI DAX Measures – Cancer Insights (from real data)

Below are example measures you can add in Power BI once you load `ehr_cancer_patients_clean.csv`:

```DAX
Total Patients = COUNTROWS('ehr_cancer_patients_clean')

Malignant % = 
DIVIDE(
    CALCULATE(COUNTROWS('ehr_cancer_patients_clean'), 'ehr_cancer_patients_clean'[Biopsy_Result] = "Malignant"),
    [Total Patients]
)

Average Tumor Size (mm) = AVERAGE('ehr_cancer_patients_clean'[Tumor_size_mm])

Overall Survival % = 
DIVIDE(
    CALCULATE(COUNTROWS('ehr_cancer_patients_clean'), 'ehr_cancer_patients_clean'[Survival_Status] = "Alive"),
    [Total Patients]
)
```

You can also create slicers for Gender, Age_Band, and Tumor_Size_Category to filter these KPIs dynamically.

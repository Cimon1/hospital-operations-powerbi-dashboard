# Hospital Operations Analysis & Business Intelligence Dashboard

An end-to-end healthcare operations analytics project built with **Microsoft Excel**, **Power Query**, **Power BI Desktop**, and **DAX**. Using a synthetic hospital operations dataset (`120,000` rows, `40` fields) under the fictional hospital label **NorthStar Multispeciality Hospital**, this project covers data quality auditing, cleaning, star-schema dimensional modeling, and a four-page interactive Power BI dashboard.

> **Disclaimer:** All data in this repository is **synthetic and illustrative** for educational and portfolio purposes. It does not represent real patient records or actual hospital performance.

---

## Dashboard Pages

1. **Hospital Overview**
   - Executive KPIs: Total Admissions, Total Patients, Total Revenue (INR), and Average Length of Stay (LOS)
   - Monthly admission trend, department-wise admission volume, and admission-type breakdown (*Elective*, *Urgent*, *Emergency*, *Referral*)
   - Interactive slicers for Gender, Department, and Year/Month

2. **Patient Demographics & Geography**
   - Patient counts, Average Age, Female vs. Male breakdown, Gender distribution (*Female*, *Male*, *Other*, *Not Recorded*)
   - Age-group distribution (`0–18`, `19–30`, `31–45`, `46–60`, `61–75`, `75+`)
   - Geographic distribution by State (map) and Top 10 Patient Cities

3. **Clinical & Doctor Analysis**
   - Total Doctors, Average Satisfaction Score, Average Consultation Fee (INR), and 30-Day Readmission Rate
   - Top 5 Doctors by Admission, Diagnosis Category distribution, Doctor Specialization performance table, and Emergency Severity breakdown

4. **Surgery & Financial Analysis**
   - Total Surgeries, Total Surgery Cost, Average Surgery Cost, and Average Bill Amount
   - Monthly surgery trend, Surgery Cost by Department, Bill Amount by Insurance Type, and Top 10 Surgery Procedures treemap

---

## Data Pipeline & Star Schema

```text
Raw CSV (120,000 rows × 40 columns)
  └─► Excel Inspection & Quality Checks (duplicates, blanks, category standardization)
        └─► Power Query Transformations
              └─► Star Schema Model in Power BI
                    ├── Fact_Admission (Admission_ID, Patient_ID, Doctor_ID, dates, financial & clinical measures)
                    ├── Dim_Patient
                    ├── Dim_Doctor
                    ├── Dim_Department
                    ├── Dim_Hospital
                    ├── Dim_Diagnosis
                    ├── Dim_Medical_Condition
                    └── Dim_Date
```

### Sample DAX Measures

```dax
Total Admissions = DISTINCTCOUNT(Fact_Admission[Admission_ID])

Total Patients = DISTINCTCOUNT(Fact_Admission[Patient_ID])

Total Doctors = DISTINCTCOUNT(Fact_Admission[Doctor_ID])

Avg LOS = AVERAGE(Fact_Admission[Length_of_Stay_Days])

Total Surgeries =
CALCULATE(
    DISTINCTCOUNT(Fact_Admission[Admission_ID]),
    Fact_Admission[Surgery_Required] = "Yes"
)

30-Day Readmission Rate =
DIVIDE(
    CALCULATE(
        DISTINCTCOUNT(Fact_Admission[Admission_ID]),
        Fact_Admission[Readmitted_30D] = "Yes"
    ),
    DISTINCTCOUNT(Fact_Admission[Admission_ID]),
    0
)
```

---

## Repository Contents

| File | Description |
| :--- | :--- |
| `Hospital_Operation_Dashboard.pbix` | Interactive 4-page Power BI Desktop dashboard & data model |
| `Hospital_Operation_DataCleanedFile.xlsx` | Cleaned Excel workbook and quality review sheets |
| `Hospital_Operations_Dataset (Uncleaned).csv` | Original synthetic source dataset (120,000 rows, 40 columns) |
| `Hospital_Operations_Presentation.pptx` | Executive presentation deck summarizing findings |
| `Hospital_Operations_Report.pdf` | Full institutional project report (methodology, model, KPIs, DAX, limitations) |
| `Hospital_Operations_Report (1).docx` | Editable Word version of the project report |

---

## Tools & Technologies

- **Microsoft Power BI Desktop** — Data modeling, DAX measures, interactive visuals, slicers, and cross-filtering
- **Power Query** — ETL transformations and dimension/fact table preparation
- **Microsoft Excel** — Data inspection, cleaning, formula checks (`COUNTBLANK`, `TRIM`, `LOWER`, `EXACT`, etc.), and quality reconciliation
- **DAX** — Distinct counts, averages, conditional surgery counts, and readmission rate calculations

---

## How to Explore

1. **View the Report / Slides:** Open `Hospital_Operations_Report.pdf` or `Hospital_Operations_Presentation.pptx` directly.
2. **Explore the Interactive Dashboard:** Download `Hospital_Operation_Dashboard.pbix` and open it with [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/).

---

## Author

**Cimon** — Data Analytics Portfolio Project  
GitHub: [@Cimon1](https://github.com/Cimon1)

# Smoking & Patient Health Analysis Dashboard

## 1. Project Overview

This project focuses on analyzing patient demographics, smoking patterns, and health indicators using Microsoft Power BI.

The objective is to develop an interactive dashboard that helps explore the relationship between smoking habits, age groups, blood pressure categories, cholesterol levels, and recorded health conditions.

The dashboard presents key patient health metrics through KPI cards, charts, and calculated DAX fields.

## 2. Dataset

- **Dataset:** Smoking_Health_Analysis.csv
- **Total Records:** 10,000
- **Total Columns:** 15
- **Date Range:** January 2021 – September 2026

### Dataset Fields

The dataset includes:

- Patient ID
- Age
- Gender
- Region
- Diagnosis Date
- Smoking Status
- Cigarettes Per Day
- Years Smoking
- Diagnosed Organ
- Health Condition
- Total Cholesterol
- Systolic Blood Pressure
- Diastolic Blood Pressure
- BMI
- Resting Heart Rate

## 3. Data Preparation

Data preparation and transformation were performed using Power BI and DAX.

### Data Quality Checks

- Checked for missing values.
- Checked for duplicate records.
- Verified column data types.
- Reviewed categorical values.
- Checked patient ID uniqueness.

### Calculated Columns Created

1. **Age Group:** Categorized patients into 18–29, 30–44, 45–59, and 60+ age groups.
2. **BP Risk Category:** Classified patients into Lower Range, Elevated, and High categories using systolic and diastolic blood pressure readings.
3. **Estimated Pack Years:** Estimated smoking exposure using cigarettes consumed per day and years of smoking.
4. **Smoking Exposure Group:** Categorized estimated exposure into Low, Moderate, and High groups, while keeping never smokers and former smokers separate.

Former smokers were not assigned estimated pack-years because historical daily cigarette consumption was not available in the dataset.

## 4. KPI Definitions

The following DAX measures were used:

- **Total Patients:** DISTINCTCOUNT of Patient_ID.
- **Current Smokers:** Distinct patient count filtered by Current Smoker status.
- **Patients with Recorded Organ:** Distinct patient count excluding No Recorded Organ Condition.
- **Patients with Health Condition:** Distinct patient count excluding No Diagnosed Condition.
- **Average Cigarettes Per Day:** Average of Cigarettes_Per_Day.
- **Average Cholesterol:** Average of Total_Cholesterol_mg_dL.

## 5. Dashboard Preview

![Smoking and Patient Health Dashboard](smoking-health-analysis-dashboard/screenshots/dashboard)

## 6. Key Findings

1. The dataset contains 10,000 patients, of whom 3,015 (30.15%) are current smokers.
2. Patients aged 60 and above represent the largest age group, with 3,734 patients.
3. The 60+ age group has the highest number of current smokers, with 1,124 patients.
4. Current smokers consume an average of approximately 17.11 cigarettes per day.
5. Patients in the High BP Risk Category have the highest average cholesterol level at approximately 197.81 mg/dL.

## 7. Recommendations

1. **Age-based health monitoring:** The 60+ age group has the highest number of current smokers. Further investigation and targeted smoking-cessation support may be useful.
2. **Smoking exposure analysis:** Healthcare analysts can examine recorded health conditions across estimated smoking exposure groups to identify patterns requiring further investigation.
3. **Integrated health monitoring:** Blood pressure and cholesterol indicators can be monitored together to identify patients who may benefit from further clinical assessment.

These recommendations are exploratory and should not be interpreted as medical diagnoses or proof of causation.

## 8. How to Use the Dashboard

The dashboard contains four main KPI cards and six visualizations.

The visualizations cover:

- Average cigarettes consumed per day by smoking status.
- Organ-wise health condition distribution.
- Smoking status distribution.
- Average cholesterol across BP risk categories.
- Current smokers across age groups.
- Health condition distribution across estimated smoking exposure groups.

Users can interact with the available filters and visual elements to explore different patient groups.

## 9. Limitations

- The dataset contains limited historical information about former smokers.
- Estimated pack-years are not available for former smokers.
- The BP risk categories use simplified analytical thresholds and are not clinical diagnoses.
- The analysis identifies associations and distributions, not causal relationships.
- Findings are based on the supplied dataset and may not represent the wider population.

## 10. Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- CSV Dataset
- GitHub


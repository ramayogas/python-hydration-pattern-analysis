# Hydration Pattern Analysis

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3776AB?style=flat&logo=matplotlib&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-3776AB?style=flat&logo=seaborn&logoColor=white)
![Status](https://img.shields.io/badge/Status-Finished-brightgreen?style=flat)

**Tool:** Python (Pandas · Matplotlib · Seaborn)  
**Domain:** Health & Wellness  
**Dataset:** [Daily Water Intake & Hydration Patterns Dataset — Sonal Shinde (Kaggle)](https://www.kaggle.com/datasets/sonalshinde123/daily-water-intake-and-hydration-patterns-dataset)

---

## Overview

This project uses Python to explore hydration behavior through exploratory data analysis (EDA) — identifying patterns, distributions, and potential correlations in daily water consumption.

---

## Key Findings

| Finding | Insight |
|---|---|
| **Daily intake distribution** | The 50% of data is concentrated within the range of ~2.2 to ~3.4 L, with a significant decrease in observations after 4.0 L |
| **Age & demographic pattern** | The 50% of observations fall between 2.0–3.6 L, while the median daily water intake across age groups remains between 2.5–3.0 L |
| **Activity, weight & intake relationship** | Weight has a strong positive correlation with daily water intake |

---

## Analysis Questions

1. What does the distribution of daily water intake look like across the dataset?
2. Are there differences in hydration patterns across demographic groups (age, gender)?
3. Is there a relationship between physical activity level, body weight, and daily water intake?

---

## Visualizations

> 📸 *Output charts can be found at `reports/dashboard snapshot` and `powerbi/python-hydration-pattern-analysis.pbix`*
<img width="1274" height="717" alt="Screenshot 2026-08-23 230604" src="https://github.com/user-attachments/assets/b0754ec6-4cc7-4e1c-8df1-c8bf5738b58d" />

---

## Process

**1. Data Loading & Inspection**
```python
import pandas as pd
df = pd.read_csv('data/hydration_data.csv')
df.info()
df.describe()
```
- Understanding data distribution
- Checked for missing values, duplicates, and potential outliers

**2. Data Cleaning**
- 338 duplicate records were removed

**3. EDA**
- Univariate analysis: Data Distribution
- Bivariate analysis: Water Consumption Distribution based on Age
- Multivariate analysis: Water Consumption Distribution based on Physical Activities divided by Gender
- Correlation analysis: Correlation Matrix Heatmap
 
**4. Visualization**
- Used Matplotlib and Seaborn for all charts

**5. Dashboard**
- Created an interactive dashboard in Power BI to summarize the analysis findings

---

## Repo Structure

```
python-hydration-pattern-analysis/
├── data/
│   └── raw_Daily_Water_Intake.csv          # Dataset
│   └── clean_Daily_Water_Intake.csv          # Dataset
│   └── feature_Daily_Water_Intake.csv          # Dataset
├── notebooks/
│   └── 01_data_understanding.ipynb
│   └── 02_data_cleaning.ipynb     
│   └── 03_eda.ipynb     
│   └── 04_feature_engineering.ipynb     
│   └── 05_hydration_pattern_analysis.ipynb     
│   └── 06_conclusion.ipynb     
├── powerbi/
│   └── python-hydration-pattern-analysis.pbix
├── reports/
│   │
│   ├── figure/
│   │      └── age_weight_water_distribution.png
│   │      └── correlation_activity_weight_waterintake.png
│   │      └── correlation_matrix_heatmap.png
│   │      └── daily_Water_intake_accros_dataset.png
│   │      └── overall_distribution_of_daily_water_intake.png
│   │      └── water_consumption_based_age.png
│   │      └── water_consumption_based_on_activities_gender.png
│   │      └── water_distribution_by_agegroup_gender.png
│   ├── dashboard snapshot/
│   │      └── page 1.png
│   │      └── page 2.png
│   │      └── page 3.png
│
└── .gitignore
└── README.md
└── requirements.txt
```

---

## Requirements

```
pandas
matplotlib
seaborn
jupyter
```

Install with:
```bash
pip install pandas matplotlib seaborn jupyter
```

---

## Tools Used

`Python` `Pandas` `Matplotlib` `Seaborn` `Jupyter Notebook` `Power BI`

---

## Notes

- This is a purely exploratory analysis — no predictive model is built
- All findings are descriptive; causal claims require controlled study design
- Correlation does not imply causation

---

*Part of my [data portfolio](https://github.com/ramayogas/data-portofolio) — Rama Yogaswara*

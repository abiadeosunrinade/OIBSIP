# Level 1 - Task 3: Cleaning Data

**Oasis Infobyte Data Analytics Internship (OIB-SIP)**
**Author:** Abiade K. Osunrinade

## Objective
Clean a messy real-world dataset by handling missing values, duplicates, inconsistent formatting, incorrect data types and outliers.

## Dataset
Titanic passenger dataset, 891 records. Files: `messy_dataset.csv` (original) and `cleaned_dataset.csv` (final).

## Cleaning Steps
- Dropped `Cabin` column (over 77% missing)
- Filled 177 missing ages with median age per class and sex
- Filled 2 missing embarkation ports with the mode
- Standardised text formatting for `Sex` and `Embarked`
- Checked duplicates: none found
- Capped Fare outliers above 65.63 using the IQR method
- Converted Age, Survived and Pclass to integer types

## Result
Final dataset: 891 rows, 11 columns, zero missing values, ready for analysis.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook
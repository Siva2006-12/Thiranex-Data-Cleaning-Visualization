# Data Cleaning and Visualization Project

## Overview
This project demonstrates an end-to-end data cleaning and visualization workflow using Python on an employee dataset.

## Tools and libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Workflow
1. Load and inspect the employee CSV dataset.
2. Identify missing values.
3. Impute missing Age values using the median and Salary values using the mean.
4. Standardize text fields and remove exact duplicate rows.
5. Detect salary outliers using the 1.5 × IQR rule and filter them as shown in the tutorial.
6. Convert Join_Date to datetime.
7. One-hot encode Department.
8. Export the cleaned dataset.
9. Visualize department distribution, salary distribution, and Age vs Salary.

## Results
- Original dataset: 43 rows and 5 columns.
- Missing values: 4 in Age and 7 in Salary (11 total).
- Exact duplicate rows removed: 1.
- Salary outliers identified and filtered: 3.
- Final cleaned dataset: 39 rows and 7 columns.
- Missing values after cleaning: 0.
- Exact duplicates after cleaning: 0.

## Repository contents
```text
Thiranex-Data-Cleaning-Visualization/
├── Data_Cleaning_Visualization.ipynb
├── README.md
├── PROJECT_RESULTS.txt
├── sample_data_cleaning_project.csv
├── cleaned_data.csv
├── department_distribution.png
├── salary_distribution.png
└── age_vs_salary.png
```

## How to run
Install the dependencies:
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

Open `Data_Cleaning_Visualization.ipynb` in Jupyter Notebook and run all cells from top to bottom. The notebook reads the original CSV and writes the cleaned CSV and chart images in the same project folder.

## Data handling notes
- The original CSV is retained unchanged.
- Duplicate removal is based on exact duplicate rows, not on Name alone, because different records can share the same name.
- The IQR method is used to flag and filter unusual salary values to match the supplied tutorial. In a real-world analysis, flagged records should be validated with business/domain context before removal.

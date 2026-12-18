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

## Project workflow
1. Load and inspect the CSV dataset.
2. Identify missing values.
3. Impute missing Age values using the median and Salary values using the mean.
4. Standardize text fields and remove exact duplicate rows.
5. Detect and filter Salary outliers using the IQR method.
6. Convert Join_Date to datetime.
7. One-hot encode Department.
8. Export the cleaned dataset.
9. Visualize department distribution, salary distribution, and Age vs Salary.

## Folder structure
```text
Thiranex_Data_Cleaning_Project/
├── Data_Cleaning_Visualization.ipynb
├── README.md
├── data/
│   ├── sample_data_cleaning_project.csv
│   └── cleaned_data.csv
└── visualizations/
    ├── department_distribution.png
    ├── salary_distribution.png
    └── age_vs_salary.png
```

## How to run
1. Install dependencies:
   `pip install pandas numpy matplotlib seaborn jupyter`
2. Open the project folder in Jupyter Notebook.
3. Open `Data_Cleaning_Visualization.ipynb`.
4. Run all cells from top to bottom.

## Notes
- The raw dataset is preserved unchanged.
- Duplicate removal is based on exact duplicate rows, not name alone.
- Outliers flagged by IQR are removed to follow the supplied tutorial. In real projects, unusual values should be validated with domain knowledge before removal.

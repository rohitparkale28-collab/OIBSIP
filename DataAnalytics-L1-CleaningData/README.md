# OIBSIP Data Analytics – Level 1 Task 3
## Data Cleaning and Preprocessing

### Project Overview
This project focuses on cleaning and preprocessing the Titanic dataset using Python and Pandas.

### Dataset
- Dataset: Titanic Training Dataset
- Original records: 891
- Original columns: 12

### Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

### Data Cleaning Steps
1. Loaded and inspected the dataset.
2. Generated an initial data quality report.
3. Handled missing values:
   - Age: Median imputation.
   - Cabin: Removed due to excessive missing values.
   - Embarked: Mode imputation.
4. Checked and removed duplicate records.
5. Standardized text formatting.
6. Detected outliers using the IQR method.
7. Corrected data types.
8. Generated before-and-after comparison.
9. Exported the cleaned dataset.

### Final Results

| Metric | Before Cleaning | After Cleaning |
|---|---:|---:|
| Rows | 891 | 891 |
| Columns | 12 | 11 |
| Missing Values | 866 | 0 |
| Duplicate Records | 0 | 0 |

### Output Files
- `output/initial_quality_report.csv`
- `output/outlier_report.csv`
- `output/before_after_comparison.csv`
- `output/cleaned_titanic.csv`

### Conclusion
The Titanic dataset was successfully cleaned and prepared for further data analysis. All missing values were handled, data types were corrected, and outliers were identified and retained where considered valid.

**Internship:** Oasis Infobyte – Data Analytics  
**Task:** Level 1 – Task 3
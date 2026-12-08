https://roadmap.sh/projects/clean-csv

# Employee Data Cleaning Using Python & Pandas

## 📌 Project Overview

This project focuses on cleaning and preprocessing a messy synthetic employee dataset using Python and Pandas.

The dataset contains several data quality issues, including missing values, inconsistent categorical values, incorrect data types, date formatting issues, extra whitespace, and phone number inconsistencies.

The main objective is to build a structured and repeatable data cleaning workflow to improve data quality and prepare the dataset for further analysis.

## 🎯 Project Objectives

- Load and inspect the employee dataset.
- Handle CSV encoding and delimiter issues.
- Identify and handle missing values.
- Convert columns into appropriate data types.
- Standardize categorical columns.
- Convert date columns into datetime format.
- Identify and remove duplicate records.
- Export the cleaned dataset.
- Perform a final data quality audit.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Jupyter Notebook

## 📂 Dataset Information

The original dataset contains **1,020 rows and 12 columns**.

| Column Name | Description |
|---|---|
| Employee_ID | Unique employee identifier |
| First_Name | Employee first name |
| Last_Name | Employee last name |
| Age | Employee age |
| Department_Region | Department and region |
| Status | Employee status |
| Join_Date | Employee joining date |
| Salary | Employee salary |
| Email | Employee email address |
| Phone | Employee phone number |
| Performance_Score | Employee performance rating |
| Remote_Work | Remote working status |

## 🔄 Data Cleaning Process

### 1. Data Loading and Inspection
- Imported the dataset using Pandas.
- Checked dataset dimensions, column names, and data types.
- Identified missing values and duplicate records.

### 2. Handling Encoding and Whitespace
- Handled CSV encoding and delimiter issues.
- Removed unnecessary leading and trailing spaces.

### 3. Data Type Conversion
- Converted Age into integer format.
- Converted Salary into numeric format.
- Converted Phone into string format.
- Converted Remote_Work into Boolean format.

### 4. Date Conversion
- Converted Join_Date into datetime format.
- Used `errors='coerce'` to handle invalid date values.

### 5. Categorical Data Standardization
- Standardized employee names.
- Corrected capitalization in Status and Performance_Score.
- Converted email addresses into lowercase.
- Standardized department and region names.

### 6. Duplicate Handling
- Identified duplicate records.
- Removed exact duplicate rows.

### 7. Data Export
- Exported the cleaned dataset into CSV format.
- Performed a final data quality audit.

## 📊 Project Results

| Metric | Result |
|---|---:|
| Original Records | 1,020 |
| Original Columns | 12 |
| Missing Age Values | 211 |
| Missing Salary Values | 24 |
| Duplicate Rows Removed | 0 |
| Invalid Dates | 0 |
| Duplicate Employee IDs | 0 |
| Final Records | 1,020 |

**Note:** Missing Age and Salary values were preserved for further investigation. All phone values were negative and flagged for manual review rather than being automatically modified.

## 📁 Project Structure

```text
Employee-Data-Cleaning/
│
├── Messy_Employee_dataset.csv
├── Employee_Data_Cleaning.ipynb
├── Cleaned_Employee_Dataset.csv
├── Employee_Cleaning_Audit.txt
└── README.md
```

## 💡 Key Learnings

- Practical experience with Pandas data cleaning.
- Handling missing and inconsistent data.
- Working with different data types.
- Standardizing categorical values.
- Converting date columns.
- Building a repeatable data cleaning workflow.
- Performing data quality checks.

## 👨‍💻 Author

**Vikas**

Aspiring Data Analyst | Python | Pandas | Excel | Power BI | SQL

---

⭐ If you find this project useful, feel free to explore the repository!

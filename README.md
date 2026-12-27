# Retail Sales Data Cleaning & Preprocessing Pipeline

## Project Overview
Raw retail sales data often contains missing entries, inconsistent formatting, and duplicate records that can lead to inaccurate business decisions. In this project, I built a complete data cleaning pipeline using Python to transform messy sales data into a clean, analysis-ready dataset.

## Tools & Libraries Used
* **Python**
* **Pandas** (Data merging, filtering, type conversion, and imputation)
* **NumPy** (Handling NaN values and numerical operations)
* **Google Colab / Jupyter Notebook**

## Key Data Cleaning Steps Performed
1. **Data Consolidation:** Merged multiple raw monthly CSV files into a single master DataFrame.
2. **Removing Noise & Duplicates:** Identified and dropped completely blank rows, duplicate entries, and repeated column headers within the data.
3. **Data Type Standardization:** Converted string-formatted numbers and currency symbols into proper numeric types (`pd.to_numeric`) and standardized timestamps (`pd.to_datetime`).
4. **Handling Missing & Invalid Values:** Replaced invalid entries with `NaN` and applied median imputation to preserve dataset integrity.

## Files in This Repository
* `messy_data_cleaning_practice.ipynb` – Complete Python notebook with step-by-step data cleaning code.

# Pandas — Day 1 to Day 4

This folder contains the daily Pandas practice notebooks and concept notes.

## Day 1 — Introduction to Pandas
- Pandas library and its role in data analysis
- Series (1D) and DataFrame (2D)
- Creating a Series from a list
- Creating a DataFrame from a dictionary
- Reading Excel files
- Inspecting data types and checking missing values

## Day 2 — Data Handling and Manipulation
- Creating and identifying Series and DataFrames
- Importing Excel, CSV, TSV, and text files with read_excel(), read_csv(), and read_table()
- Inspecting data with head(), tail(), columns, and dtypes
- Detecting missing values with isna() and isna().sum()
- Detecting duplicate rows with duplicated()
- Cleaning values and converting data types with str.replace() and astype()
- Removing missing rows with dropna()
- Removing duplicate rows with drop_duplicates()
- Selecting single and multiple columns
- Inserting, updating, and deleting DataFrame columns

## Day 3 — Filtering, Unique Values, and Renaming
- Filtering rows with comparison operators and combined AND/OR conditions
- Selecting values with isin() and numeric ranges with between()
- Finding unique values with unique() and counting them with nunique()
- Counting occurrences with value_counts()
- Inspecting unique values across columns
- Renaming columns with rename()

## Day 4 — DataFrame Slicing with iloc and loc
- Selecting rows and columns by integer position with iloc[]
- Selecting rows and columns by labels with loc[]
- Using start, stop, and step slicing
- Selecting first/last rows and columns, regular intervals, and specific positions
- Reversing row and column order

## Files
- Day-1.ipynb — Pandas fundamentals and introductory examples
- Day-2.ipynb — Data inspection, cleaning, selection, and manipulation practice
- Day-3.ipynb — Filtering, unique values, counts, and column renaming
- Day-3-README.md — Day 3 concept notes
- Day-4.ipynb — DataFrame slicing with iloc[] and loc[]
- Day-4-README.md — Day 4 concept notes

## Requirements
Install the required packages and Jupyter:

    pip install pandas openpyxl jupyter

Note: The notebooks use local example data-file paths. Update those paths to your own files before running the relevant cells. The external example datasets are not stored in this folder.

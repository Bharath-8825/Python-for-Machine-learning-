# Pandas – Day 1

## Concepts Covered

- **Pandas introduction:** Using Pandas for data manipulation and data transformation.
- **Series (1D):** Creating a one-dimensional Pandas Series from a Python list. A Series has row labels (index).
- **DataFrame (2D):** Creating a two-dimensional table from a dictionary containing employee IDs, names, and salaries. A DataFrame has row and column labels.
- **Python data structures:** Creating lists and dictionaries and checking their types with `type()`.
- **Importing data:**
  - `pd.read_excel()` – read an Excel file.
  - `pd.read_csv()` – read a CSV file and a tab-separated file using `sep="\\t"`.
  - `pd.read_table()` – read a tabular text file.
- **Previewing rows:** `head(30)`, `head(50)`, and `tail(30)`.
- **Inspecting a DataFrame:** `columns` to view column names and `dtypes` to view column data types.
- **Missing-value checks:** `isna()` to identify missing values and `isna().sum()` to count them by column.
- **Data types discussed:** integer, float, and object/string.

## Libraries Mentioned

The notebook also introduces NumPy, Matplotlib, Seaborn, Plotly, scikit-learn, Keras, TensorFlow, and PyTorch as tools used in data analysis, visualization, machine learning, and deep learning.

## Notebook

[Pandas-Day1.ipynb](Pandas-Day1.ipynb)

## Note

The data-loading examples use file paths from the original computer. Update those paths to match the location of your own Excel, CSV, TSV, and text files before running those cells.

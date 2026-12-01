# Pandas — Day 1

This folder contains the first Pandas practice notebook.

## Concepts and tools used

- **Pandas library** — imported using `import pandas as pd`.
- **Series (1D data)** — creating a Series from a Python list and checking its type.
- **DataFrame (2D data)** — creating a DataFrame from a Python dictionary.
- **Python data structures** — working with lists and dictionaries as input data.
- **Reading Excel files** — using `pd.read_excel()` to load spreadsheet data.
- **Inspecting data types** — checking object and column data types with `.dtypes`.
- **Missing-value checks** — using `.isna()` and `.isna().sum()` to identify and count null values.
- **Column selection / indexing** — selecting columns from a DataFrame (including a column list with `.columns`).

## Files

- `Day-1.ipynb` — original Pandas Day 1 notebook with notes, code examples, and outputs.

## Requirement

Install Pandas and an environment that can run Jupyter notebooks:

```bash
pip install pandas openpyxl jupyter
```

> Note: The notebook includes an Excel-reading example that refers to a local file path on the original computer. Update that path to the location of your own Excel file before running that cell.

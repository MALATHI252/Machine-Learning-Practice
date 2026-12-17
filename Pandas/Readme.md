# Pandas – Data Manipulation and Analysis

## Overview
This notebook contains practical exercises on Pandas, a Python library used for data manipulation and analysis. It covers Series, DataFrames, data selection, statistical operations, missing data handling and CSV file processing.

## Topics Covered

### 1. Pandas Series
- Creating Series from Python lists.
- Creating Series with custom index labels.
- Creating Series using dictionaries.
- Accessing Series values using indexes and labels.
- Performing arithmetic operations on Series.
- Statistical functions:
  - `max()`, `min()`
  - `mean()`, `median()`, `mode()`
  - `value_counts()`, `describe()`
- Sorting Series using `sort_values()`.

### 2. Pandas DataFrame
- Understanding two-dimensional DataFrames.
- Converting NumPy arrays into DataFrames.
- Creating DataFrames from Pandas Series.
- Creating DataFrames using dictionaries.
- Assigning custom row and column indexes.
- Converting Series into DataFrames using `to_frame()`.
- Combining Series using `pd.concat()`.

### 3. DataFrame Operations
- Accessing rows, columns and individual elements.
- Using `iloc[]` for integer-based indexing.
- Using `loc[]` for label-based indexing.
- Using `at[]` and `iat[]` for accessing individual values.
- Transposing DataFrames using `transpose()`.
- Calculating row-wise and column-wise statistics.
- Using `sum()`, `min()` and `idxmin()`.
- Deleting rows and columns using `drop()`.

### 4. Data Selection and Filtering
- Selecting specific rows and columns.
- Filtering records based on conditions.
- Extracting data using row and column indexes.
- Selecting values based on examination marks.

### 5. Missing Data Management
- Filtering DataFrame values based on conditions.
- Identifying missing values represented by NaN.
- Removing columns containing only missing values using `dropna()`.

### 6. Sorting Data
- Sorting DataFrames using `sort_values()`.
- Sorting in ascending

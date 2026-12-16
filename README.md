# Machine-Learning-Practice
# Pandas – Iris Dataset Analysis

## Overview

This assignment focuses on learning and implementing Python Pandas operations using the Iris flower dataset.

The practical explores how to load, inspect, select, filter, analyze, sort, clean, and transform dataset information using Pandas and NumPy.

## Objective

To understand and practice data manipulation and exploratory data analysis (EDA) using Python.

## Technologies Used

- Python
- Google Colab
- NumPy
- Pandas

## Dataset

**Iris Flower Dataset**

The dataset contains flower measurements and species information.

Features:
- Sepal Length
- Sepal Width
- Petal Length
- Petal Width
- Variety (Species)

The original dataset contains 150 records and 5 columns.

## Topics Implemented

### 1. Understanding the Dataset
- Loading CSV files using `read_csv()`
- Displaying first and last records using `head()` and `tail()`
- Checking dataset dimensions using `shape`
- Identifying column names and data types
- Generating statistical summaries using `describe()`

### 2. Indexing and Selection
- Selecting specific columns
- Accessing records using `iloc`
- Selecting values using `loc`
- Filtering records by flower species

### 3. Filtering and Conditional Selection
- Filtering flowers based on sepal and petal measurements
- Applying comparison conditions
- Counting records belonging to each species

### 4. Aggregation and Statistics
- Calculating mean, median, and standard deviation
- Grouping data using `groupby()`
- Calculating average petal measurements for each species
- Identifying species with the highest average petal width

### 5. Sorting and Ranking
- Sorting values in ascending and descending order
- Finding the top 10 flowers based on petal length

### 6. Missing Value Handling
- Identifying missing values using `isnull()`
- Simulating missing values
- Removing missing records using `dropna()`
- Practicing missing value replacement using `fillna()`

### 7. Data Transformation
- Creating new columns for sepal area and petal area
- Filtering records based on average sepal area
- Removing unnecessary columns

### 8. Final Analysis
- Identifying the most frequent flower species
- Comparing average sepal area across species
- Comparing average petal area across species

## Key Observations

- The original Iris dataset contains 150 records.
- Five missing values were introduced in the sepal length column.
- Removing rows containing missing values reduced the dataset to 145 records.
- Virginica showed the highest average sepal area and petal area in the final dataset.

## Learning Outcomes

Through this assignment, I practiced:
- Loading and exploring datasets.
- Selecting and filtering DataFrame records.
- Performing statistical calculations.
- Grouping and aggregating data.
- Handling missing values.
- Creating new features through data transformation.

## Files

- `Assi_Pandas.ipynb` – Jupyter Notebook containing the practical implementation.
- `iris.csv` – Dataset used for the assignment.

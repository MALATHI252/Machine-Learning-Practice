# Titanic Dataset - Exploratory Data Analysis (EDA)

## Project Overview

This project performs Exploratory Data Analysis (EDA) on the Titanic dataset using Python and Pandas.

The main objective is to understand the dataset, explore passenger information, identify missing values, perform data filtering, and calculate statistical measures.

## Technologies Used

- Python
- Pandas
- Google Colab
- Jupyter Notebook

## Dataset

The Titanic dataset contains passenger information, including:

- Passenger Name
- Age
- Sex
- Passenger Class (Pclass)
- Fare

The dataset is downloaded using Google Drive and loaded into a Pandas DataFrame.

## Exploratory Data Analysis

The following operations are performed:

1. Loading the Titanic dataset.
2. Viewing the first and last records using `head()` and `tail()`.
3. Generating statistical summaries using `describe()`.
4. Checking column data types using `dtypes`.
5. Exploring column names using `columns`.
6. Selecting individual and multiple columns.
7. Extracting rows using `loc` and `iloc`.
8. Finding unique values using `unique()`.
9. Calculating mean values using `mean()`.
10. Applying conditional filtering.
11. Identifying missing and non-missing values using `isnull()` and `notnull()`.
12. Combining multiple conditions using AND (`&`) and OR (`|`) operators.

## Project Structure

```text
Titanic-EDA/
│
├── Titanic.ipynb
└── README.md
```

## How to Run

1. Clone the repository:

   ```bash
   git clone YOUR_REPOSITORY_URL
   ```

2. Open `Titanic.ipynb` using Google Colab or Jupyter Notebook.

3. Install the required libraries:

   ```bash
   pip install pandas gdown
   ```

4. Run the notebook cells sequentially.

## Learning Outcomes

- Understanding Pandas DataFrames.
- Performing basic data exploration.
- Selecting and slicing rows and columns.
- Working with missing values.
- Applying conditional filtering.
- Performing basic statistical calculations.

## Conclusion

This project demonstrates fundamental Exploratory Data Analysis techniques using Python and Pandas to understand and explore the Titanic dataset.

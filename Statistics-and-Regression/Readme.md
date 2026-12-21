# Statistics and Regression Using Python

## Project Overview

This project explores basic statistical concepts and different regression techniques using Python.

It demonstrates how to calculate statistical measurements, analyze relationships between variables, visualize data, build regression models, and make predictions.

## Topics Covered

### 1. Statistical Analysis
- Variance using NumPy `var()`.
- Standard Deviation using NumPy `std()`.

### 2. Simple Linear Regression
- Understanding independent and dependent variables.
- Linear regression using SciPy `linregress()`.
- Finding slope and intercept.
- Prediction using the equation `y = mx + b`.
- Visualizing actual and predicted values.
- Scatter plots and fitted regression lines.

### 3. Polynomial Regression
- Understanding polynomial relationships.
- Creating a polynomial model using NumPy `polyfit()`.
- Using `poly1d()` to construct the regression equation.
- Predicting values using the polynomial model.
- Evaluating model performance using R² score.
- Visualizing polynomial regression curves.

### 4. Multiple Linear Regression
- Understanding multiple independent variables.
- Loading datasets using Pandas.
- Separating independent and dependent variables.
- Creating a model using Scikit-learn `LinearRegression()`.
- Training the model using `fit()`.
- Predicting values using `predict()`.

## Technologies and Libraries Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| NumPy | Statistical and numerical calculations |
| Pandas | Data handling |
| SciPy | Statistical analysis and linear regression |
| Matplotlib | Data visualization |
| Scikit-learn | Regression models and evaluation |
| Google Colab | Development environment |

## Dataset

The notebook uses:
- Heart rate values for statistical calculations.
- Machine age and production capacity data for simple linear regression.
- Hour and internet speed data for polynomial regression.
- `internet.csv` containing Hour, Users, and Speed columns for multiple linear regression.

## Project Structure

```text
Statistics-and-Regression/
│
├── June26_Statistics.ipynb
├── README.md
└── internet.csv
```

## Installation

Install the required Python libraries:

```bash
pip install numpy pandas scipy matplotlib scikit-learn
```

## How to Run

1. Download the Jupyter Notebook.
2. Open it using Google Colab.
3. Upload the required `internet.csv` dataset to Google Drive.
4. Update the dataset path if necessary.
5. Run the notebook cells sequentially.

## Learning Outcomes

- Understanding basic statistical measurements.
- Calculating variance and standard deviation.
- Understanding simple linear regression.
- Implementing polynomial regression.
- Understanding multiple linear regression.
- Visualizing relationships between variables.
- Evaluating regression models using R² score.
- Making predictions using trained regression models.

## Conclusion

This project provides practical experience with statistical analysis and regression techniques using Python. It demonstrates how mathematical and statistical concepts can be implemented to analyze data, identify relationships, and make predictions.

## Author

Malathi Sreekumar

# Simple Linear Regression – Sales Prediction

## Project Overview
This project demonstrates Simple Linear Regression using Python and Machine Learning. It uses the Sample Superstore dataset to predict sales based on the quantity of products ordered.

## Objective
To build a Simple Linear Regression model that understands the relationship between product quantity and sales and predicts sales values.

## Dataset
- **Dataset Name:** Sample - Superstore.csv
- **Independent Variable (X):** Quantity
- **Dependent Variable (Y):** Sales

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- Scikit-learn
- Matplotlib

## Project Workflow
1. Import the required libraries.
2. Load the Sample Superstore dataset.
3. Explore the dataset using `info()`, `describe()` and `shape`.
4. Check missing values and data types.
5. Select Quantity as the independent variable and Sales as the dependent variable.
6. Split the dataset into training and testing data.
7. Build a Linear Regression model.
8. Train the model using `fit()`.
9. Predict sales using the test data.
10. Evaluate the model using MAE and R² Score.
11. Visualize actual and predicted sales using Matplotlib.

## Model Evaluation
The model is evaluated using:
- **Mean Absolute Error (MAE):** Measures the average prediction error.
- **R² Score:** Measures how well the model explains the variation in sales.

## Visualization
A scatter plot is used to represent actual sales, while a line plot represents predicted sales.

## How to Run
1. Clone or download this repository.
2. Open Jupyter Notebook.
3. Install the required libraries:

```bash
pip install pandas scikit-learn matplotlib
```

4. Open `SLR.ipynb`.
5. Run all the cells to execute the project.

## Conclusion
This project demonstrates how Simple Linear Regression can be used to predict sales based on product quantity. It provides practical experience in data preprocessing, model training, prediction, evaluation and visualization.


# UK Home Improvement Cost Prediction Using Random Forest Regression

## Project Overview
This project uses Machine Learning to predict the typical cost of home improvement jobs in the United Kingdom using the Random Forest Regression algorithm.

The model uses job details, geographical regions, regional cost multipliers, and estimated cost ranges to predict the typical project cost in GBP (£).

## Problem Statement
To develop a Machine Learning model using Random Forest Regression that predicts the typical cost of UK home improvement jobs based on job characteristics and regional information.

## Dataset Description
The dataset contains information about UK home improvement jobs.

**Main Features:**
- `slug` – Unique identifier for the job
- `job` – Home improvement job name
- `region` – Geographical region
- `region_multiplier` – Regional cost adjustment factor
- `from_gbp` – Minimum estimated cost
- `typical_gbp` – Typical estimated cost (Target Variable)
- `up_to_gbp` – Maximum estimated cost
- `unit` – Unit of measurement

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Random Forest Regressor

## Project Workflow
1. Load and understand the dataset.
2. Perform Exploratory Data Analysis (EDA).
3. Check missing values and duplicate records.
4. Clean and preprocess the dataset.
5. Visualize home improvement costs across jobs and regions.
6. Encode categorical variables using One-Hot Encoding.
7. Split the dataset into training and testing sets.
8. Train the Random Forest Regression model.
9. Evaluate the model using MAE, MSE, RMSE, and R² Score.
10. Analyze feature importance.
11. Predict the typical cost of a new home improvement job.

## New Job Prediction
The trained model is used to predict the typical cost of the following new job:

- **Job:** Kitchen Renovation
- **Region:** London
- **Region Multiplier:** 1.20
- **Minimum Cost:** £8,000
- **Maximum Cost:** £25,000
- **Unit:** For the room

The model predicts the typical cost based on the provided job and regional information.

## Model Evaluation
The model is evaluated using the following regression metrics:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

## Conclusion
A Random Forest Regression model was developed to predict the typical cost of home improvement jobs in the UK. The dataset was explored and preprocessed before model training. Categorical variables were encoded using One-Hot Encoding. The model was evaluated using regression metrics, and feature importance was analyzed to identify influential features. Finally, the trained model was used to predict the typical cost of a new home improvement job.


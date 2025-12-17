# Heart-Disease-Prediction
Heart Disease Prediction with Ridge Logistic Regression (R)
This project builds a ridge‑penalized logistic regression model in R to predict the presence of heart disease using clinical and demographic features.​

Project Overview
The notebook walks through the full workflow for binary classification on a heart disease dataset, including data loading, exploratory analysis, model training with regularization, and performance evaluation using ROC and AUC.​

Features and Methods
Uses clinical features such as age, sex, chest pain type (cp), resting blood pressure (trestbps), cholesterol (chol), fasting blood sugar (fbs), resting ECG results (restecg), maximum heart rate (thalach), exercise‑induced angina (exang), ST depression (oldpeak), slope, number of major vessels (ca), and thalassemia status (thal) to predict the target variable (presence of heart disease).​

Applies ridge logistic regression via the glmnet package, including cross‑validation to select the optimal penalty parameter (lambda.min).​

Evaluates model performance using ROC curves and AUC with the pROC package.​

Uses tidyverse and ggplot2 for data wrangling and visualization.​

Tech Stack
Language: R​

Key libraries:

glmnet for ridge logistic regression​

pROC for ROC and AUC computation​

tidyverse, dplyr, ggplot2, readr, boot for data handling and plotting​

Getting Started
Clone this repository and open the .ipynb file in R‑enabled Jupyter or Google Colab (R kernel).​

Install required packages (if not already installed):

r
install.packages("glmnet")
install.packages("pROC")
install.packages("tidyverse")
install.packages("ggplot2")
install.packages("boot")
Run the notebook cells in order to:

Load the heart disease dataset

Perform exploratory analysis

Fit ridge logistic regression with cross‑validation

Plot ROC curve and compute AUC​

Results
The notebook reports the cross‑validated optimal lambda (lambda.min) and corresponding model coefficients, and visualizes classification performance via ROC curve and AUC to quantify how well the model distinguishes patients with and without heart disease.​

Future Improvements
Add hyperparameter tuning comparisons between ridge, lasso, and elastic net.

Implement additional evaluation metrics such as confusion matrix, accuracy, precision, recall, and F1‑score.

Wrap the model into a simple API or Shiny app for interactive prediction.

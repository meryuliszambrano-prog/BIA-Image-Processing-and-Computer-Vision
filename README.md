# Lesson 11 Lab – Image Classification using scikit-learn

**Course:** Introduction to AI – Diploma in Business Intelligence Analyst (BIA), Willis College
**Student:** Meryulis Zambrano

## Description
This notebook classifies images into 5 categories (pizza, dalmatian, sunflower, soccer ball, dollar bill) and compares 6 machine learning classifiers: SVM, Random Forest, KNN, Logistic Regression, Decision Tree and Naive Bayes.

Images come from: https://github.com/Abhishek-Arora/Image-Classification-Using-SVM

## Contents
| File | Description |
|---|---|
| `Lesson_11_Lab_Image_Classification.ipynb` | Notebook with code, explanations and outputs |
| `Lesson_11_Lab_Image_Classification.pdf` | PDF export of the notebook with outputs |

## Steps covered
1. Load images from folders (one folder per category) and convert them to a sklearn-style dataset
2. EDA: class balance, sample images, average image per category
3. Stratified train/test split (70/30) and scaling with `StandardScaler`
4. SVM hyperparameter tuning with `GridSearchCV`
5. Training and evaluation of 6 classifiers (accuracy, precision, recall, F1)
6. Model comparison: test-set results and 5-fold cross-validation
7. Confusion matrix and misclassified images for the best model
8. Saving and loading the model with `joblib`, and predicting a single new image

## Main result
SVM (rbf kernel, C=10) had the best cross-validation accuracy (≈ 0.78). Logistic Regression, SVM and Random Forest were close on the single test split (≈ 0.72–0.73).

## How to run
1. Open the notebook in Google Colab (or Jupyter).
2. Run all cells (`Runtime > Run all`). The first cells install `gitpython` and `scikit-image` and clone the image repository automatically.

Requirements: Python 3, numpy, pandas, matplotlib, scikit-learn, scikit-image, gitpython, joblib.

## AI use disclosure
AI tools (Claude) were used to support code development, code review, visualizations and report writing.
